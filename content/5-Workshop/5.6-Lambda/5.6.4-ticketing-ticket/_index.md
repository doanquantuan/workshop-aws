---
title : "Ticket Lambda"
date : 2026-12-18
weight : 4
chapter : false
pre : " <b> 5.6.4 </b> "
---
### Follow the Same Pattern as Booking Lambda
#### General Configuration
1. Create the `ticketing-ticket` Lambda function following the general steps outlined earlier.
2. Once created, open the **Configuration** tab, select **General configuration**, and choose **Edit**.

![Lambda Configuration tab and General configuration section](/images/5-Workshop/5.6-Lambda/booking-lambda-config.png)

3. Set Memory to **256 MB** and Timeout to **30 seconds** (matching the 180-second visibility timeout configured earlier), then choose **Save**.

#### Environment Variables
1. In the **Configuration** tab, select **Environment variables** and choose **Edit**.

![Lambda Environment variables section](/images/5-Workshop/5.6-Lambda/env-variables.png)

2. Choose **Add environment variable**.

![Adding environment variables in the Lambda console](/images/5-Workshop/5.6-Lambda/add-env-variables.png)

Add the following variables:
- `BOOKINGS_TABLE=ticketing-bookings`
- `TICKETS_TABLE=ticketing-tickets`
- `TOPIC_ARN=<ticketing-ticket-issued topic ARN>`

3. Choose **Save**.

#### Permissions
1. In the **Configuration** tab, select **Permissions** and click the execution role name.
2. On the IAM role page, open the **Permissions** tab, and under **Permissions policies**, choose **Add permissions** and then **Create inline policy** (or **Attach policies**).

![IAM role Permissions policies Add permissions dropdown menu](/images/5-Workshop/5.6-Lambda/add-permissions.png)

3. In **Specify permissions**, switch to **JSON** and paste the following policy (replacing the `<...>` placeholders with your actual values):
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
DynamoDB transactions do not have a separate IAM action; they only require permissions for each individual operation (UpdateItem and PutItem).

After pasting the policy, choose **Create policy**.

#### Code for the `ticketing-ticket` Lambda Function
Paste the following code into `lambda_function.py` and choose **Deploy**:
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
Choose **Deploy**.

The execution order inside process is: create tickets, publish to SNS, and then mark the booking as CONFIRMED. If an error occurs partway through, the message is retried. The system accepts the possibility of sending a duplicate email, but never drops a notification. The function returns a batchItemFailures list so only failed messages are retried, while successful messages in the same batch are not reprocessed.

#### Attach the SQS Trigger
1. In the Lambda function overview, choose **Add trigger**.

![Lambda Function overview Add trigger button](/images/5-Workshop/5.6-Lambda/add-trigger.png)

2. Select **SQS** as the source, choose `ticketing-ticket-issuance`, and set Batch size to **10**.

![Configuring SQS trigger source and batch size for Ticket Lambda](/images/5-Workshop/5.6-Lambda/trigger-sqs.png)

3. Set Maximum concurrency to **5** to protect DynamoDB, enable **Report batch item failures** (required—without this, returning batchItemFailures in the code has no effect), and choose **Add**. If the Console automatically attaches the `AWSLambdaSQSQueueExecutionRole` policy to the role, you can remove it since the inline policy above already provides tighter, sufficient permissions.

![Enabling maximum concurrency and Report batch item failures on the SQS trigger](/images/5-Workshop/5.6-Lambda/add-trigger-sqs.png)

The message still sitting in the queue from the previous test will be processed immediately. Verify that the `ticketing-tickets` table now contains 2 ISSUED tickets and the booking status has changed to CONFIRMED (no email is sent yet because Notification Lambda has not been created).
