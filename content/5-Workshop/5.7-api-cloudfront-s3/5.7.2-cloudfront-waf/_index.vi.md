---
title: "CloudFront & WAF"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 5.7.2 </b> "
---
### Phần 2: Cấu hình CloudFront và WAF

#### Hai điểm cần xử lý ở bước CloudFront và WAF
- AWS WAF không gắn trực tiếp được vào HTTP API. AWS WAF chỉ hỗ trợ REST API và CloudFront, nên đặt WAF vào CloudFront như sơ đồ là đúng.
- Invoke URL hiện vẫn gọi thẳng được, bỏ qua CloudFront và WAF. Sau khi dựng CloudFront, ta phải đóng đường này. Một cách đơn giản cho giai đoạn đồ án là CloudFront gửi một header bí mật và Lambda kiểm tra header đó trước khi xử lý.

Bước này có hai việc: dựng CloudFront làm cửa duy nhất vào API, rồi gắn WAF vào CloudFront.

> **Về chi phí:** AWS hiện có gói giá cố định cho CloudFront (flat-rate) kèm WAF. Theo tài liệu AWS, gói Free giá 0 USD, gồm 1 triệu request và 100 GB mỗi tháng, tối đa 5 security rule, và mỗi tài khoản được tạo tối đa 3 gói Free. Tài khoản thuộc diện "Free Tier" (tài khoản dùng thử cũ) không dùng được gói giá cố định; nếu không dùng được, chọn pay-as-you-go và tạo Web ACL riêng. Giao diện wizard có thể khác đôi chút so với mô tả dưới đây, hãy bám theo tên mục.

#### Bước 0: Tạo chuỗi bí mật và lưu vào Parameter Store
1. Mở **CloudShell** và chạy lệnh sau để tạo chuỗi bí mật ngẫu nhiên (64 ký tự):

```bash
openssl rand -hex 32
```

2. Mở **Systems Manager** (Region Singapore ap-southeast-1), chọn **Parameter Store**, rồi chọn **Create parameter**.
   ![Parameter Store](/images/5-Workshop/5.7-CloudFront/ssm-1.png)
3. Điền thông tin tham số:
   - **Name:** `/ticketing/origin-verify-secret`
   - **Tier:** Standard
   - **Type:** SecureString
   - **Value:** dán chuỗi bí mật vừa tạo ở bước 1.
   ![Create parameter](/images/5-Workshop/5.7-CloudFront/ssm-2.png)
4. Chọn **Create parameter**. Chuỗi này sẽ được dùng để cấu hình ở cả CloudFront và Lambda.

#### Bước 1: Tạo CloudFront distribution
1. Mở **CloudFront**, chọn **Create distribution**.
   ![Create distribution](/images/5-Workshop/5.7-CloudFront/cf-1.png)
2. Ở phần chọn gói giá, chọn **Free (flat-rate)**.
   ![Chọn gói Free](/images/5-Workshop/5.7-CloudFront/cf-2.png)
3. Đặt tên distribution: `ticketing-cdn`. Chọn **Next**.
   ![Đặt tên distribution](/images/5-Workshop/5.7-CloudFront/cf-3.png)
4. Ở phần origin:
   - Chọn loại **Other (custom origin)**.
   - **Origin domain**: nhập đúng tên miền API, không có `https://` và không có dấu `/` ở cuối, ví dụ: `abc123def4.execute-api.ap-southeast-1.amazonaws.com`.
   - Giữ **Origin path** để trống (stage `$default` không có tiền tố). Chọn **Next**.
   ![Cấu hình Origin](/images/5-Workshop/5.7-CloudFront/cf-4.png)
5. Với phần WAF, chọn **Rate limiting**, chọn **Next**, rồi **Create distribution**.
   ![Chọn Rate limiting WAF](/images/5-Workshop/5.7-CloudFront/cf-5.png)
   ![Create distribution](/images/5-Workshop/5.7-CloudFront/cf-6.png)
6. Đợi trạng thái chuyển từ `Deploying` sang thời gian cập nhật (vài phút). Ghi lại **Distribution domain name** (dạng `dxxxxxxxx.cloudfront.net`).

Wizard thường không có đủ tùy chọn, nên kiểm tra và chỉnh tiếp sau khi tạo:

- **Origin:** Tab **Origins**, chọn origin, **Edit**:
  ![Edit Origin](/images/5-Workshop/5.7-CloudFront/cf-7.png)
  - **Protocol:** `HTTPS only`, HTTPS port `443`, Minimum origin SSL protocol `TLSv1.2`.
  ![Origin Protocol](/images/5-Workshop/5.7-CloudFront/cf-8.png)
  - Mục **Add custom header**: Header name `X-Origin-Verify`, Value là `<ORIGIN_SECRET>`.
  - **Save changes**.
  ![Save Origin changes](/images/5-Workshop/5.7-CloudFront/cf-9.png)
- **Behavior:** Tab **Behaviors**, chọn behavior `Default (*)`, **Edit**:
  ![Edit Behavior](/images/5-Workshop/5.7-CloudFront/cf-10.png)
  - **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
  - **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` (bắt buộc, vì API dùng `POST`).
  ![Allowed HTTP methods](/images/5-Workshop/5.7-CloudFront/cf-11.png)
  - **Cache policy:** `CachingDisabled` (API động không được cache, nếu cache thì khách có thể nhận phản hồi của người khác).
  - **Origin request policy:** `AllViewerExceptHostHeader`. Chính sách này chuyển tiếp header `Authorization` (chứa JWT) và loại bỏ header `Host`. Việc loại `Host` là bắt buộc, vì API Gateway từ chối request nếu `Host` là tên miền CloudFront.
  ![Origin request policy](/images/5-Workshop/5.7-CloudFront/cf-12.png)
  - **Save changes**, rồi đợi `Deploying` xong.
  ![Save Behavior changes](/images/5-Workshop/5.7-CloudFront/cf-13.png)

#### Bước 2: WAF trong gói giá cố định
Mở distribution, tab **Security**. Bật các lớp bảo vệ có sẵn nếu chưa bật, và nếu có tùy chọn, bật các nhóm managed rule: **Core rule set**, **Known bad inputs**, **IP reputation**. Giới hạn 5 rule của gói Free tính chung cho cả rule tự tạo và managed rule, nên 3 nhóm managed cộng 1 rate rule (4 rule) vẫn vừa.

#### Bước 3: Bắt Lambda kiểm tra header bí mật (đọc từ SSM Parameter Store)
Với cả hai hàm **ticketing-booking** và **ticketing-checkin**:

1. **Cấp quyền đọc tham số SSM:** Vào **Configuration** → **Permissions**, bấm vào tên Role để mở IAM, chọn ticketing-booking-role → tab **JSON** và dán bổ sung policy sau (thay `<ACCOUNT_ID>` bằng ID tài khoản 12 chữ số):

```json
{
   "Effect": "Allow",
   "Action": "ssm:GetParameter",
   "Resource": "arn:aws:ssm:ap-southeast-1:<ACCOUNT_ID>:parameter/ticketing/origin-verify-secret"
}
```
ssm3.png

chọn **Next**, **Save changes**.

1. **Thêm biến môi trường lưu đường dẫn tham số:** Vào **Configuration** → **Environment variables**, thêm biến `ORIGIN_SECRET_PARAM` với giá trị `/ticketing/origin-verify-secret` (chỉ lưu tên tham số, không lưu chuỗi bí mật dạng văn bản thuần).

2. **Cập nhật mã nguồn:** Vào tab **Code**, thêm `import hmac` ở đầu file và thêm hàm đọc kèm bộ nhớ đệm (cache) ngay dưới phần khởi tạo client boto3. Mặc dù chỉ cần cập nhật bổ sung vài hàm nhưng tôi sẽ cho bạn toàn bộ code mới để copy vào:

ticketing-booking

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


ticketing-checking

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

1. Chọn **Deploy**.

> **Lưu ý:**
> - HTTP API tự động đổi tên header thành chữ thường nên khóa cần đọc là x-origin-verify. Hàm hmac.compare_digest so sánh theo thời gian hằng số để không lộ thông tin qua độ trễ phản hồi.
> - Chuỗi bí mật được mã hóa (SecureString) trong SSM Parameter Store và chỉ lưu đệm trong bộ nhớ của container Lambda (warm start), giúp tránh gọi SSM lặp lại ở từng request mà vẫn không để lộ secret trong cấu hình Environment variables.
> - Khi cần xoay vòng (rotate) chuỗi bí mật, hãy cập nhật giá trị mới tại SSM Parameter Store và CloudFront Origin Custom Header (Lambda sẽ tự nhận giá trị mới ở lần cold start kế tiếp).

#### Bước 4: Kiểm tra (Test)
Trước khi test cần dọn dữ liệu ở các bảng `booking`, `checkin`, và sửa `availableTickets` ở bảng `event` lại thành `20`.

**Kiểm tra chặn gọi thẳng API Gateway:**

```bash
CF=https://dxxxxxxxx.cloudfront.net
API=https://abc123def4.execute-api.ap-southeast-1.amazonaws.com
post() { curl -s -w ' [%{http_code}]' -X POST "$1$2" -H "Authorization: $3" \
  -H "Content-Type: application/json" -d "$4"; echo; }
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF  /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 202: qua CloudFront thì được
post $API /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 403 FORBIDDEN: gọi thẳng bị chặn
```

Kỳ vọng: gọi qua CloudFront vẫn thành công (`202`), còn gọi thẳng vào API trả `{"error": "FORBIDDEN"}` (`403`).

**Kiểm tra giới hạn tốc độ của WAF:**

![Kiểm tra WAF](/images/5-Workshop/5.7-CloudFront/cf-14.png)

Mở **WAF & Shield**, chọn Region **Global (CloudFront)**, mở Web ACL gắn với `ticketing-cdn`, tab **Rules**. Phải thấy một rate-based rule với action **Block**. Nếu action là **Count**, rule đang ở chế độ giám sát — hãy chuyển action thành **Block** và **Save**.

```bash
for i in $(seq 1 400); do
  curl -s -o /dev/null -w '%{http_code}\n' -X POST $CF/bookings \
    -H "Authorization: bad" -H "Content-Type: application/json" -d '{}' &
done | sort | uniq -c
```

Ban đầu bạn sẽ thấy mã `401` (token sai). Khi vượt ngưỡng, các request sau trả `403` từ WAF. WAF cần tới khoảng một phút để thống kê, nên nếu lần đầu chưa thấy `403`, đợi chút rồi chạy lại. IP của bạn tự mở khóa khi tốc độ giảm xuống. Phân biệt hai loại `403`: phản hồi của WAF là trang HTML, còn phản hồi của Lambda là JSON `{"error": "FORBIDDEN"}`.


