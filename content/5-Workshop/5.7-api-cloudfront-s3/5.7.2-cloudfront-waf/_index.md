---
title: "CloudFront & WAF"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 5.7.2 </b> "
---

### Part 2: Configure CloudFront and WAF

#### Two Key Points for CloudFront and WAF
- AWS WAF cannot be attached directly to an HTTP API. AWS WAF only supports REST APIs and CloudFront, so placing WAF in front of CloudFront matches the architecture.
- The API Gateway Invoke URL can still be called directly, bypassing CloudFront and WAF. After setting up CloudFront, we need to close that direct path. A simple approach for this project is to have CloudFront inject a secret header and have Lambda verify that header before processing any request.

This section covers two tasks: placing CloudFront as the single entry point to the API, and attaching WAF to CloudFront.

> **Cost note:** AWS offers flat-rate pricing plans for CloudFront with WAF included. According to AWS documentation, the Free plan costs $0/month, includes 1 million requests and 100 GB per month, supports up to 5 security rules, and allows up to 3 Free plans per account. Legacy Free Tier trial accounts cannot use flat-rate plans; if unavailable, choose pay-as-you-go and create a separate Web ACL. The console wizard UI may vary slightly from the descriptions below—follow the section names.

#### Step 0: Generate a Secret String and Store It in Parameter Store

1. Open **CloudShell** and run the following command to generate a random 64-character hex secret:

```bash
openssl rand -hex 32
```

2. Open **Systems Manager** in the **Singapore (ap-southeast-1)** Region, select **Parameter Store**, and select **Create parameter**.
   ![Systems Manager Parameter Store console](/images/5-Workshop/5.7-CloudFront/ssm-1.png)
3. Fill in the parameter details:
   - **Name:** `/ticketing/origin-verify-secret`
   - **Tier:** Standard
   - **Type:** SecureString
   - **Value:** paste the secret string generated in step 1.
   ![Create Parameter Store SecureString parameter](/images/5-Workshop/5.7-CloudFront/ssm-2.png)
4. Select **Create parameter**. This secret will be used in both CloudFront and Lambda.

#### Step 1: Create a CloudFront Distribution

1. Open **CloudFront** and select **Create distribution**.
   ![Create CloudFront distribution](/images/5-Workshop/5.7-CloudFront/cf-1.png)
2. Under pricing plan selection, choose **Free (flat-rate)**.
   ![Select CloudFront Free flat-rate plan](/images/5-Workshop/5.7-CloudFront/cf-2.png)
3. Enter `ticketing-cdn` as the distribution name and select **Next**.
   ![Name the CloudFront distribution ticketing-cdn](/images/5-Workshop/5.7-CloudFront/cf-3.png)
4. Configure the origin:
   - Choose **Other (custom origin)**.
   - **Origin domain:** enter the API Gateway domain without `https://` and without a trailing `/`, for example `abc123def4.execute-api.ap-southeast-1.amazonaws.com`.
   - Leave **Origin path** empty (the `$default` stage has no prefix). Select **Next**.
   ![Configure custom API Gateway origin](/images/5-Workshop/5.7-CloudFront/cf-4.png)
5. For WAF, select **Rate limiting**, select **Next**, and then **Create distribution**.
   ![Enable WAF rate limiting in wizard](/images/5-Workshop/5.7-CloudFront/cf-5.png)
   ![Review and create CloudFront distribution](/images/5-Workshop/5.7-CloudFront/cf-6.png)
6. Wait a few minutes for the status to change from Deploying to a last-modified timestamp. Record the **Distribution domain name** (in the format `dxxxxxxxx.cloudfront.net`).

Because the wizard does not expose every setting, review and update the distribution after creation:

- **Origin:** Open the **Origins** tab, select the origin, and choose **Edit**:
  ![Edit CloudFront origin settings](/images/5-Workshop/5.7-CloudFront/cf-7.png)
  - **Protocol:** HTTPS only, HTTPS port `443`, Minimum origin SSL protocol TLSv1.2.
  ![Set origin protocol to HTTPS only with TLSv1.2](/images/5-Workshop/5.7-CloudFront/cf-8.png)
  - Under **Add custom header**, set Header name to `X-Origin-Verify` and Value to `<ORIGIN_SECRET>`.
  - Select **Save changes**.
  ![Add X-Origin-Verify custom header and save](/images/5-Workshop/5.7-CloudFront/cf-9.png)
- **Behavior:** Open the **Behaviors** tab, select `Default (*)`, and choose **Edit**:
  ![Edit Default cache behavior](/images/5-Workshop/5.7-CloudFront/cf-10.png)
  - **Viewer protocol policy:** Redirect HTTP to HTTPS.
  - **Allowed HTTP methods:** GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE (required because the API uses POST).
  ![Configure viewer protocol policy and allowed HTTP methods](/images/5-Workshop/5.7-CloudFront/cf-11.png)
  - **Cache policy:** CachingDisabled (dynamic API responses must not be cached, otherwise users could receive another user's response).
  - **Origin request policy:** AllViewerExceptHostHeader. This policy forwards the `Authorization` header (containing the JWT) while excluding the `Host` header. Excluding `Host` is required because API Gateway rejects requests whose `Host` header is the CloudFront domain.
  ![Configure Cache policy and Origin request policy](/images/5-Workshop/5.7-CloudFront/cf-12.png)
  - Select **Save changes** and wait for deployment to finish.
  ![Save CloudFront behavior changes](/images/5-Workshop/5.7-CloudFront/cf-13.png)

#### Step 2: Configure WAF in the Flat-Rate Plan

Open the distribution and go to the **Security** tab. Enable the built-in protections if not already active, and where available, enable the managed rule groups: **Core rule set**, **Known bad inputs**, and **IP reputation**. The 5-rule limit of the Free plan counts both custom and managed rules together, so 3 managed rule groups plus 1 rate-limiting rule (4 total) fits within the limit.

#### Step 3: Enforce Secret Header Verification in Lambda (via SSM Parameter Store)

Perform the following steps for both `ticketing-booking` and `ticketing-checkin`:

1. **Grant SSM read permission:** Go to **Configuration** → **Permissions**, click the Role name to open IAM, select the execution role (e.g., `ticketing-booking-role`), open the **JSON** tab, and add the following policy statement (replace `<ACCOUNT_ID>` with your 12-digit AWS account ID):

```json
{
   "Effect": "Allow",
   "Action": "ssm:GetParameter",
   "Resource": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/ticketing/origin-verify-secret"
}
```

   Select **Next**, then **Save changes**.

2. **Add an environment variable for the parameter path:** Go to **Configuration** → **Environment variables** and add `ORIGIN_SECRET_PARAM` with value `/ticketing/origin-verify-secret` (store only the parameter name, never the plaintext secret).

3. **Update the source code:** Open the **Code** tab, add `import hmac` at the top of the file, and add the cached secret-fetching helper right below the boto3 client initialization. Below is the complete updated code you can paste directly:

`ticketing-booking`:

```python
import hmac
import base64
import json, os, uuid, datetime
import boto3
from botocore.exceptions import ClientError
import time

ssm = boto3.client("ssm")
_cache = {"v": None, "t": 0}

ddb = boto3.client("dynamodb")
sqs = boto3.client("sqs")

EVENTS_TABLE = os.environ["EVENTS_TABLE"]
BOOKINGS_TABLE = os.environ["BOOKINGS_TABLE"]
QUEUE_URL = os.environ["QUEUE_URL"]
MAX_QTY = int(os.environ.get("MAX_QTY", "4"))


def resp(code, body):
    return {"statusCode": code,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps(body)}


def enqueue(booking_id):
    try:
        sqs.send_message(QueueUrl=QUEUE_URL,
                         MessageBody=json.dumps({"bookingId": booking_id}))
    except ClientError as e:
        print("ERROR enqueue", booking_id, repr(e))


def existing_booking(booking_id, user_id):
    item = ddb.get_item(TableName=BOOKINGS_TABLE,
                        Key={"bookingId": {"S": booking_id}},
                        ConsistentRead=True).get("Item")
    if not item or item["userId"]["S"] != user_id:
        return resp(409, {"error": "BOOKING_ID_CONFLICT"})
    status = item["status"]["S"]
    if status == "PENDING":
        enqueue(booking_id)  # gửi lại, Ticket Lambda idempotent
    return resp(200, {"bookingId": booking_id, "status": status})

def get_body(event):
    raw = event.get("body") or "{}"
    if event.get("isBase64Encoded"):
        raw = base64.b64decode(raw).decode("utf-8")
    return json.loads(raw)

def get_secret():
    if _cache["v"] is None or time.time() - _cache["t"] > 300:
        r = ssm.get_parameter(Name=os.environ["ORIGIN_SECRET_PARAM"], WithDecryption=True)
        _cache["v"], _cache["t"] = r["Parameter"]["Value"].strip(), time.time()
    return _cache["v"]

def origin_ok(event):
    sent = (event.get("headers") or {}).get("x-origin-verify", "")
    secret = get_secret()
    return bool(secret) and hmac.compare_digest(sent.encode(), secret.encode())

def lambda_handler(event, context):
    if not origin_ok(event):
        return resp(403, {"error": "FORBIDDEN"})

    claims = event["requestContext"]["authorizer"]["jwt"]["claims"]
    user_id = claims["sub"]
    email = claims.get("email", "")

    if not email:
        return resp(400, {"error": "ID_TOKEN_REQUIRED"})

    try:
        body = get_body(event)
        event_id = str(body["eventId"]).strip()
        qty = body["quantity"]

        if isinstance(qty, bool) or not isinstance(qty, int):
            raise ValueError("bad quantity")
        booking_id = str(uuid.UUID(str(body["bookingId"])))
        if not event_id or len(event_id) > 64 or not 1 <= qty <= MAX_QTY:
            raise ValueError("bad input")
    except (KeyError, ValueError, TypeError):
        return resp(400, {"error": "INVALID_REQUEST"})

    print(f"BOOK {booking_id} {user_id} {event_id} Q{qty}")

    now = datetime.datetime.now(datetime.timezone.utc).isoformat()
    try:
        ddb.transact_write_items(TransactItems=[
            {"Update": {
                "TableName": EVENTS_TABLE,
                "Key": {"eventId": {"S": event_id}},
                "UpdateExpression": "SET availableTickets = availableTickets - :q",
                "ConditionExpression": "availableTickets >= :q AND #s = :active",
                "ExpressionAttributeNames": {"#s": "status"},
                "ExpressionAttributeValues": {
                    ":q": {"N": str(qty)}, ":active": {"S": "ACTIVE"}}}},
            {"Put": {
                "TableName": BOOKINGS_TABLE,
                "Item": {
                    "bookingId": {"S": booking_id},
                    "eventId": {"S": event_id},
                    "userId": {"S": user_id},
                    "email": {"S": email},
                    "quantity": {"N": str(qty)},
                    "status": {"S": "PENDING"},
                    "createdAt": {"S": now}},
                "ConditionExpression": "attribute_not_exists(bookingId)"}},
        ])
    except ClientError as e:
        print("AWS ERROR RESPONSE:")
        print(json.dumps(e.response, default=str))

        reasons = e.response.get("CancellationReasons", [])
        print("CANCELLATION REASONS:")
        print(json.dumps(reasons, indent=2, default=str))

        if e.response["Error"]["Code"] != "TransactionCanceledException":
            return resp(503, {"error": "TRY_AGAIN"})

        if len(reasons) > 1 and reasons[1].get("Code") == "ConditionalCheckFailed":
            return existing_booking(booking_id, user_id)

        if reasons and reasons[0].get("Code") == "ConditionalCheckFailed":
            return resp(409, {"error": "SOLD_OUT_OR_UNAVAILABLE"})

        return resp(503, {"error": "TRY_AGAIN"})

    enqueue(booking_id)
    return resp(202, {"bookingId": booking_id, "status": "PENDING"})
```

`ticketing-checkin`:

```python
import hmac
import base64
import json, os, datetime
import boto3
from botocore.exceptions import ClientError
import re
import time

ssm = boto3.client("ssm")
_cache = {"v": None, "t": 0}


ddb = boto3.client("dynamodb")
TICKETS_TABLE = os.environ["TICKETS_TABLE"]
ALLOWED_GROUPS = {"staff", "admin"}

TID = re.compile(r"^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}-\d{1,2}$")


def resp(code, body):
    return {"statusCode": code,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps(body)}


def groups_of(claims):
    g = claims.get("cognito:groups", [])
    if isinstance(g, str):  # HTTP API trả dạng chuỗi "[staff admin]"
        g = g.strip("[]").replace(",", " ").split()
    return set(g)

def get_body(event):
    raw = event.get("body") or "{}"
    if event.get("isBase64Encoded"):
        raw = base64.b64decode(raw).decode("utf-8")
    return json.loads(raw)

def get_secret():
    if _cache["v"] is None or time.time() - _cache["t"] > 300:
        r = ssm.get_parameter(Name=os.environ["ORIGIN_SECRET_PARAM"], WithDecryption=True)
        _cache["v"], _cache["t"] = r["Parameter"]["Value"].strip(), time.time()
    return _cache["v"]

def origin_ok(event):
    sent = (event.get("headers") or {}).get("x-origin-verify", "")
    secret = get_secret()
    return bool(secret) and hmac.compare_digest(sent.encode(), secret.encode())

def lambda_handler(event, context):
    if not origin_ok(event):
        return resp(403, {"error": "FORBIDDEN"})

    claims = event["requestContext"]["authorizer"]["jwt"]["claims"]
    if not groups_of(claims) & ALLOWED_GROUPS:
        return resp(403, {"result": "FORBIDDEN"})

    try:
        body = get_body(event)
        ticket_id = str(body["ticketId"]).strip().lower()
        event_id = str(body["eventId"]).strip()
        if not TID.match(ticket_id) or not event_id or len(event_id) > 64:
            raise ValueError("bad input")
    except (KeyError, ValueError, TypeError):
        return resp(400, {"result": "INVALID_REQUEST"})

    now = datetime.datetime.now(datetime.timezone.utc).isoformat()
    try:
        ddb.update_item(
            TableName=TICKETS_TABLE,
            Key={"ticketId": {"S": ticket_id}},
            UpdateExpression="SET #s = :used, usedAt = :now, usedBy = :by",
            ConditionExpression="#s = :issued AND eventId = :eid",
            ExpressionAttributeNames={"#s": "status"},
            ExpressionAttributeValues={
                ":used": {"S": "USED"}, ":issued": {"S": "ISSUED"},
                ":eid": {"S": event_id}, ":now": {"S": now},
                ":by": {"S": claims["sub"]}})
        return resp(200, {"result": "VALID", "ticketId": ticket_id})
    except ClientError as e:
        if e.response["Error"]["Code"] != "ConditionalCheckFailedException":
            print("ERROR", repr(e))
            return resp(503, {"result": "TRY_AGAIN"})

    item = ddb.get_item(TableName=TICKETS_TABLE,
                        Key={"ticketId": {"S": ticket_id}},
                        ConsistentRead=True).get("Item")
    if not item or item["eventId"]["S"] != event_id:
        return resp(404, {"result": "INVALID"})
    if item["status"]["S"] == "USED":
        return resp(409, {"result": "ALREADY_USED",
                          "usedAt": item.get("usedAt", {}).get("S")})
    return resp(409, {"result": "INVALID"})
```

4. Select **Deploy**.

> **Notes:**
> - HTTP API automatically lowercases header names, so the key to read is `x-origin-verify`. Using `hmac.compare_digest` performs a constant-time comparison to avoid leaking timing information.
> - The secret is stored encrypted as a SecureString in SSM Parameter Store and cached in memory within the Lambda container across warm starts, avoiding repeated SSM calls on every request while keeping the secret out of plaintext environment variables.
> - When rotating the secret, update the new value in both SSM Parameter Store and the CloudFront Origin Custom Header (Lambda will pick up the new value after its cache expires or on the next cold start).

#### Step 4: Verification Tests

Before testing, clear the test records in the bookings and tickets tables, and reset `availableTickets` in the events table back to `20`.

**Verify that direct calls to API Gateway are blocked:**

```bash
CF=https://dxxxxxxxx.cloudfront.net
API=https://abc123def4.execute-api.ap-southeast-1.amazonaws.com
post() { curl -s -w ' [%{http_code}]' -X POST "$1$2" -H "Authorization: $3" \
  -H "Content-Type: application/json" -d "$4"; echo; }
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF  /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 202: qua CloudFront thì được
post $API /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 403 FORBIDDEN: gọi thẳng bị chặn
```

Expected result: requests through CloudFront succeed (202), while direct requests to API Gateway return `{"error": "FORBIDDEN"}` (403).

**Verify WAF rate limiting:**

![Inspect WAF rate-based rule in AWS WAF console](/images/5-Workshop/5.7-CloudFront/cf-14.png)

Open **WAF & Shield**, select Region **Global (CloudFront)**, open the Web ACL attached to `ticketing-cdn`, and go to the **Rules** tab. You should see a rate-based rule with action **Block**. If the action is **Count**, the rule is only in monitoring mode—switch it to **Block** and select **Save**.

```bash
for i in $(seq 1 400); do
  curl -s -o /dev/null -w '%{http_code}\n' -X POST $CF/bookings \
    -H "Authorization: bad" -H "Content-Type: application/json" -d '{}' &
done | sort | uniq -c
```

Initially you will see 401 responses (invalid token). Once the threshold is exceeded, subsequent requests return 403 from WAF. WAF can take up to a minute to aggregate counts, so if you do not see 403 on the first run, wait briefly and run it again. Your IP will be unblocked automatically once the request rate drops. To distinguish the two types of 403 responses: WAF returns an HTML page, whereas Lambda returns JSON `{"error": "FORBIDDEN"}`.
