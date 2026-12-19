---
title : "Create SQS Queues and DLQ"
date : 2026-12-18
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---
This step sets up two SQS queues (the main queue and a DLQ) and two SNS topics. One topic, `ticketing-ticket-issued`, notifies when tickets have been issued. The other topic, `ticketing-ops-alerts`, alerts administrators when errors occur. Separating these topics ensures customer notifications and operational alerts do not get mixed together.

**Design Before Building**

| Component | Configuration | Rationale |
| :--- | :--- | :--- |
| `ticketing-ticket-issuance-dlq` | Standard, 14-day retention | Retains failed messages long enough to investigate and redrive |
| `ticketing-ticket-issuance` | Standard, 180-second visibility timeout, maxReceiveCount = 5 | Ticket Lambda has a 30-second timeout (configured later), and AWS recommends setting the visibility timeout to at least 6 times the Lambda timeout |
| `ticketing-ticket-issued` (SNS) | Standard | FIFO topics do not support email or SMS delivery |
| `ticketing-ops-alerts` (SNS) | Standard, subscribed to your email | Receives alerts whenever a message lands in the DLQ |

We choose SQS Standard over FIFO because deduplication is already handled in Ticket Lambda using the `ticketId` key and an attribute_not_exists condition. FIFO is unnecessary here and imposes a lower throughput limit.

#### Create the DLQ
The DLQ must exist first so it can be attached to the main queue.
1. Open **Simple Queue Service**, verify that the Region is Singapore, and choose **Create queue**.

![Amazon SQS console Create queue button](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-dlq.png)

2. Enter the following settings:
   - Type: **Standard**.
   - Name: `ticketing-ticket-issuance-dlq`.
   - Message retention period: **14 days**.
   - Leave all other settings at their defaults (Encryption defaults to SSE-SQS enabled; keep it as is).

![SQS dead-letter queue configuration settings](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-dlq.png)

   - Tags: `Project = ticketing`.

3. Choose **Create queue**. Record the **ARN** of the DLQ.

![Created SQS dead-letter queue details and ARN](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-dlq-q.png)

#### Create the Main Queue
1. Choose **Create queue** again:
   - Type: **Standard**.
   - Name: `ticketing-ticket-issuance`.

![Main SQS queue name and Standard type configuration](/images/5-Workshop/5.5-SQS-DLQ-SNS/config_sqs.png)

   - Visibility timeout: **180 seconds**.
   - Message retention period: keep **4 days**.
   - Receive message wait time: **20 seconds** (enables long polling to reduce empty receive requests).
   - Encryption: keep default.

![Main SQS queue visibility timeout and long polling configuration](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-sqs-2.png)

2. Scroll down to **Dead-letter queue** and select **Enabled**:
   - Choose queue: select `ticketing-ticket-issuance-dlq`.
   - Maximum receives: **5**.

![Enabling dead-letter queue redrive policy on the main SQS queue](/images/5-Workshop/5.5-SQS-DLQ-SNS/choose-dlq.png)

3. Keep the default **Access policy** (Basic, allowing only the queue owner to send and receive). Booking Lambda and Ticket Lambda will be granted permissions via IAM roles in the Lambda section, so no queue policy edits are needed.
4. Choose **Create queue**. Record the queue URL and ARN.

#### Test the Queue and DLQ Redrive Path
Open CloudShell and run the following commands (replace `<QUEUE_URL>` and `<DLQ_URL>` with the URLs you recorded):
```bash
aws sqs send-message --queue-url <QUEUE_URL> --region ap-southeast-1 \
  --message-body '{"bookingId":"test-1","eventId":"evt-001","userId":"u1","quantity":1}'

for i in 1 2 3 4 5 6; do
  echo "lần $i:"
  aws sqs receive-message --queue-url <QUEUE_URL> --visibility-timeout 0 \
    --wait-time-seconds 2 --region ap-southeast-1 --query 'Messages[0].Body'
done
```
The `--visibility-timeout 0` flag makes the message immediately visible again after each receive, simulating repeated Lambda processing failures. The expected result is that the first 5 attempts print the message body, and the 6th attempt returns null.

![CloudShell output showing five message receives followed by null on the sixth attempt](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-sqs.png)

Next, check the DLQ:
```bash
aws sqs receive-message --queue-url <DLQ_URL> --region ap-southeast-1 \
  --wait-time-seconds 5 --query 'Messages[0].Body'
```
You should see the exact test message.

![CloudShell output confirming the failed message arrived in the dead-letter queue](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-dlq.png)

This confirms the dead-letter redrive path works as expected. Clean up the DLQ by running `aws sqs purge-queue --queue-url <DLQ_URL> --region ap-southeast-1`.
