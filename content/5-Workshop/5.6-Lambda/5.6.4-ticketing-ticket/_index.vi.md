---
title : "Ticket Lambda"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.6.4 </b> "
---
### Thực hiện tương tự Booking Lambda
#### General Configuration
1. Thực hiện tạo `ticketing-booking` lambda theo các bước chung đã trình bày.
2. Sau khi tạo xong vào tab **Configuration**, **General Configuration**. Chọn **Edit**.

![booking-lambda-config](/images/5-Workshop/5.6-Lambda/booking-lambda-config.png)

3. Memory `256 MB`, Timeout `30 giây` (khớp với visibility timeout 180 giây đã đặt). **Save**.

#### Environment variables
1. Trong tab **Configuration**, chọn **Environment variables**. Chọn **Edit**.

![env-variables](/images/5-Workshop/5.6-Lambda/env-variables.png)

2. Chọn **Add environment variables**.

![add-env-variables](/images/5-Workshop/5.6-Lambda/add-env-variables.png)

Tạo các biến sau:
- `BOOKINGS_TABLE=ticketing-bookings`
- `TICKETS_TABLE=ticketing-tickets`
- `TOPIC_ARN=<ARN topic ticketing-ticket-issued>`

3. Chọn **Save**.

#### Permissions
1. Trong tab **Configuration**, chọn **Permissions**. Chọn role name.
2. Trang role của lambda mở ra, trong tab **Permissions**, trong Permissions Policies, chọn **Add permissions**, **Attach policies**.

![add-permissions](/images/5-Workshop/5.6-Lambda/add-permissions.png)

3. Trong Specify permissions, chọn **JSON** và dán policy này vào (thay các tham số trong dấu `<>` đúng với giá trị của bạn):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow",
     "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
     "Resource": "<QUEUE_ARN>"},
    {"Effect": "Allow", "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
     "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/ticketing-bookings"},
    {"Effect": "Allow", "Action": "dynamodb:PutItem",
     "Resource": "arn:aws:dynamodb:ap-southeast-1:<ACCOUNT_ID>:table/ticketing-tickets"},
    {"Effect": "Allow", "Action": "sns:Publish", "Resource": "<TOPIC_ARN>"}
  ]
}
```
Transaction không có quyền riêng, chỉ cần quyền trên từng thao tác con (`UpdateItem` và `PutItem`).

Sau khi dán xong thì chọn **Create policy**.

#### Code cho hàm ticketing-booking lambda
Dán đoạn code sau vào và **Deploy**:
```python
import json, os, datetime
import boto3
from botocore.exceptions import ClientError

ddb = boto3.client("dynamodb")
sns = boto3.client("sns")

BOOKINGS_TABLE = os.environ["BOOKINGS_TABLE"]
TICKETS_TABLE = os.environ["TICKETS_TABLE"]
TOPIC_ARN = os.environ["TOPIC_ARN"]


def process(booking_id):
    item = ddb.get_item(TableName=BOOKINGS_TABLE,
                        Key={"bookingId": {"S": booking_id}},
                        ConsistentRead=True).get("Item")
    if not item:
        raise RuntimeError(f"booking {booking_id} not found")
    if item["status"]["S"] != "PENDING":
        return  # CONFIRMED: đã xong từ lần trước; CANCELLED: bỏ qua

    qty = int(item["quantity"]["N"])
    now = datetime.datetime.now(datetime.timezone.utc).isoformat()
    ticket_ids = []
    for i in range(1, qty + 1):
        tid = f"{booking_id}-{i}"
        ticket_ids.append(tid)
        try:
            ddb.put_item(
                TableName=TICKETS_TABLE,
                Item={"ticketId": {"S": tid},
                      "bookingId": {"S": booking_id},
                      "eventId": item["eventId"],
                      "userId": item["userId"],
                      "status": {"S": "ISSUED"},
                      "issuedAt": {"S": now}},
                ConditionExpression="attribute_not_exists(ticketId)")
        except ClientError as e:
            if e.response["Error"]["Code"] != "ConditionalCheckFailedException":
                raise  # vé đã tồn tại (xử lý lần trước) thì bỏ qua

    sns.publish(TopicArn=TOPIC_ARN, Message=json.dumps({
        "bookingId": booking_id,
        "eventId": item["eventId"]["S"],
        "email": item.get("email", {}).get("S", ""),
        "ticketIds": ticket_ids}))

    try:
        ddb.update_item(
            TableName=BOOKINGS_TABLE,
            Key={"bookingId": {"S": booking_id}},
            UpdateExpression="SET #s = :c",
            ConditionExpression="#s = :p",
            ExpressionAttributeNames={"#s": "status"},
            ExpressionAttributeValues={":c": {"S": "CONFIRMED"}, ":p": {"S": "PENDING"}})
    except ClientError as e:
        if e.response["Error"]["Code"] != "ConditionalCheckFailedException":
            raise


def lambda_handler(event, context):
    failures = []
    for rec in event["Records"]:
        try:
            process(json.loads(rec["body"])["bookingId"])
        except Exception as e:
            print("ERROR", rec["messageId"], repr(e))
            failures.append({"itemIdentifier": rec["messageId"]})
    return {"batchItemFailures": failures}
```
Chọn **Deploy**.
Thứ tự trong `process` là tạo vé, rồi publish SNS, rồi mới đánh dấu `CONFIRMED`. Nếu lỗi giữa chừng, message được xử lý lại. Hệ thống chấp nhận có thể gửi trùng một email, nhưng không bao giờ mất thông báo. Hàm trả về danh sách `batchItemFailures` nên chỉ message lỗi mới bị thử lại, các message thành công trong cùng lô không bị xử lý lại.

#### Gắn trigger SQS
1. Trong hàm, chọn **Add trigger**,

![add-trigger](/images/5-Workshop/5.6-Lambda/add-trigger.png)

2. Nguồn **SQS**, chọn `ticketing-ticket-issuance`. Cấu hình Batch size `10`.

![trigger-sqs](/images/5-Workshop/5.6-Lambda/trigger-sqs.png)

3. Maximum concurrency `5` để bảo vệ DynamoDB, bật **Report batch item failures** (bắt buộc, nếu thiếu thì tính năng trả `batchItemFailures` ở code không có tác dụng) và rồi **Add**. Nếu Console tự gắn thêm policy `AWSLambdaSQSQueueExecutionRole` vào role, bạn có thể gỡ, vì inline policy ở trên đã đủ quyền và hẹp hơn.

![add-trigger-sqs](/images/5-Workshop/5.6-Lambda/add-trigger-sqs.png)

Message đang nằm sẵn trong hàng đợi từ test trước sẽ được xử lý ngay. Kiểm tra: bảng `ticketing-tickets` có 2 vé `ISSUED`, và booking chuyển `CONFIRMED` (email có thể chưa gửi vì Notification Lambda chưa tạo).
