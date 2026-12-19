---
title : "Booking Lambda"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.6.3 </b> "
---

#### General Configuration
1. Thực hiện tạo `ticketing-booking` lambda theo các bước chung đã trình bày.
2. Sau khi tạo xong vào tab **Configuration**, **General Configuration**. Chọn **Edit**.

![booking-lambda-config](/images/5-Workshop/5.6-Lambda/booking-lambda-config.png)

3. Memory `256 MB`, Timeout `10 giây`. **Save**.

![booking-lambda-config-edit](/images/5-Workshop/5.6-Lambda/booking-lambda-config-edit.png)

#### Environment variables
1. Trong tab **Configuration**, chọn **Environment variables**. Chọn **Edit**.

![env-variables](/images/5-Workshop/5.6-Lambda/env-variables.png)

2. Chọn **Add environment variables**.

![add-env-variables](/images/5-Workshop/5.6-Lambda/add-env-variables.png)

Tạo các biến sau:
- `EVENTS_TABLE=ticketing-events`
- `BOOKINGS_TABLE=ticketing-bookings`
- `QUEUE_URL=<URL hàng đợi chính>`
- `MAX_QTY=4`

![add-env](/images/5-Workshop/5.6-Lambda/add-env.png)

3. Chọn **Save**.

#### Permissions
1. Trong tab **Configuration**, chọn **Permissions**. Chọn role name.

![choose-role](/images/5-Workshop/5.6-Lambda/choose-role.png)

2. Trang role của lambda mở ra, trong tab **Permissions**, trong Permissions Policies, chọn **Add permissions**, **Attach policies**.

![add-permissions](/images/5-Workshop/5.6-Lambda/add-permissions.png)

3. Trong Specify permissions, chọn **JSON** và dán policy này vào (thay các tham số trong dấu `<>` đúng với giá trị của bạn):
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
Transaction không có quyền riêng, chỉ cần quyền trên từng thao tác con (`UpdateItem` và `PutItem`).

Sau khi dán xong thì chọn **Create policy**.

#### Code cho hàm ticketing-booking lambda
Dán đoạn code sau vào và **Deploy**:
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
Hai điểm đáng chú ý: khi cả hai điều kiện cùng thất bại, code ưu tiên coi là "gửi lại" (kiểm tra `reasons[1]` trước), để khách thử lại một booking đã thành công không bị báo nhầm là hết vé. Và nếu sự kiện không tồn tại, điều kiện `availableTickets >= :q` thất bại nên không tạo ra item rác.

Test. Tab Test, tạo event mới, dán:
json
{
  "requestContext": {"authorizer": {"jwt": {"claims": {
    "sub": "user-sub-123", "email": "<email người nhận đã xác minh>",
    "cognito:groups": "[customer]"}}}},
  "body": "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"3f1b6c1e-8f4a-4c55-9a7e-1b2c3d4e5f60\"}"
}
Chạy Test lần 1. Kết quả đúng là statusCode 202, availableTickets giảm xuống 18, có một booking PENDING. Vào SQS, mở ticketing-ticket-issuance, chọn Send and receive messages, Poll for messages để thấy message {"bookingId": ...}.
test1.png

Chạy Test lần 2 với cùng event: phải trả 200 (hoặc 202), availableTickets vẫn là 18. Vậy cơ chế chống đặt trùng hoạt động.
