---
title : "Booking Lambda"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.6.3 </b> "
---

#### General Configuration
1. Create the `ticketing-booking` Lambda function following the general steps outlined above.
2. Once created, open the **Configuration** tab, select **General configuration**, and choose **Edit**.

![Booking Lambda Configuration tab and General configuration section](/images/5-Workshop/5.6-Lambda/booking-lambda-config.png)

3. Set Memory to **256 MB** and Timeout to **10 seconds**, then choose **Save**.

![Editing Booking Lambda memory to 256 MB and timeout to 10 seconds](/images/5-Workshop/5.6-Lambda/booking-lambda-config-edit.png)

#### Environment Variables
1. In the **Configuration** tab, select **Environment variables** and choose **Edit**.

![Booking Lambda Environment variables section](/images/5-Workshop/5.6-Lambda/env-variables.png)

2. Choose **Add environment variable**.

![Adding environment variables in the Lambda console](/images/5-Workshop/5.6-Lambda/add-env-variables.png)

Add the following variables:
- `EVENTS_TABLE=ticketing-events`
- `BOOKINGS_TABLE=ticketing-bookings`
- `QUEUE_URL=<main queue URL>`
- `MAX_QTY=4`

![Configured environment variables for Booking Lambda](/images/5-Workshop/5.6-Lambda/add-env.png)

3. Choose **Save**.

#### Permissions
1. In the **Configuration** tab, select **Permissions** and click the execution role name.

![Booking Lambda Permissions tab showing the execution role link](/images/5-Workshop/5.6-Lambda/choose-role.png)

2. On the IAM role page, open the **Permissions** tab, and under **Permissions policies**, choose **Add permissions** and then **Create inline policy** (or **Attach policies** if reusing a managed policy).

![IAM role Permissions policies Add permissions dropdown menu](/images/5-Workshop/5.6-Lambda/add-permissions.png)

3. In **Specify permissions**, switch to **JSON** and paste the following policy (replacing the `<...>` placeholders with your actual values):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "dynamodb:UpdateItem",
     "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/ticketing-events"},
    {"Effect": "Allow", "Action": ["dynamodb:PutItem", "dynamodb:GetItem"],
     "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/ticketing-bookings"},
    {"Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "<QUEUE_ARN>"}
  ]
}
```
DynamoDB transactions do not have a separate IAM action; they only require permissions for each individual operation (UpdateItem and PutItem).

After pasting the policy, choose **Create policy**.

#### Code for the `ticketing-booking` Lambda Function
Paste the following code into `lambda_function.py` and choose **Deploy**:
```python

import base64
import json, os, uuid, datetime
import boto3
from botocore.exceptions import ClientError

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

def lambda_handler(event, context):
    claims = event["requestContext"]["authorizer"]["jwt"]["claims"]
    user_id = claims["sub"]
    email = claims.get("email", "")

    try:
        body = json.loads(event.get("body") or "{}")
        event_id = str(body["eventId"]).strip()
        qty = int(body["quantity"])
        booking_id = str(uuid.UUID(str(body["bookingId"])))
        if not event_id or len(event_id) > 64 or not 1 <= qty <= MAX_QTY:
            raise ValueError("bad input")
    except (KeyError, ValueError, TypeError):
        return resp(400, {"error": "INVALID_REQUEST"})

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
        if e.response["Error"]["Code"] != "TransactionCanceledException":
            print("ERROR", repr(e))
            return resp(503, {"error": "TRY_AGAIN"})
        reasons = [r.get("Code") for r in e.response.get("CancellationReasons", [])]
        if len(reasons) > 1 and reasons[1] == "ConditionalCheckFailed":
            return existing_booking(booking_id, user_id)   # gửi lại cùng bookingId
        if reasons and reasons[0] == "ConditionalCheckFailed":
            return resp(409, {"error": "SOLD_OUT_OR_UNAVAILABLE"})
        return resp(503, {"error": "TRY_AGAIN"})

    enqueue(booking_id)
    return resp(202, {"bookingId": booking_id, "status": "PENDING"})

```
Two important details to note: when both transaction conditions fail at the same time, the code prioritizes treating it as a duplicate submission (checking reasons[1] first) so a customer retrying an already-succeeded booking is not mistakenly told the event is sold out. Additionally, if the event does not exist, the `availableTickets >= :q` condition fails, preventing orphaned items from being created.

#### Test
Open the **Test** tab, create a new test event, and paste:
```json
{
  "requestContext": {"authorizer": {"jwt": {"claims": {
    "sub": "user-sub-123", "email": "<verified recipient email>",
    "cognito:groups": "[customer]"}}}},
  "body": "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"3f1b6c1e-8f4a-4c55-9a7e-1b2c3d4e5f60\"}"
}
```
Run **Test** the first time. The expected result is statusCode 202, `availableTickets` drops to 18, and one PENDING booking is created. Open SQS, select `ticketing-ticket-issuance`, choose **Send and receive messages**, and click **Poll for messages** to see the message containing `bookingId`.

Run **Test** a second time with the same event: it should return 200 (or 202), and `availableTickets` remains 18. This confirms the duplicate-booking protection works properly.
