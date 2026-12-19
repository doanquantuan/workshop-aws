---
title : "CloudWatch Alarm for DLQ"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.5.3 </b> "
---

#### Alert When Messages Enter the DLQ
This belongs to the monitoring layer, but setting it up right now keeps things tidy and ensures failed tickets never go unnoticed:
1. Open **CloudWatch**, choose **Alarms**, select **Create alarm**, and click **Select metric**.

![CloudWatch Create alarm page with Select metric button](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-alarm.png)

2. Choose **SQS**, then **Queue Metrics**. Locate the row where QueueName is `ticketing-ticket-issuance-dlq` and the metric is **ApproximateNumberOfMessagesVisible**, then choose **Select metric**.

![Selecting the ApproximateNumberOfMessagesVisible metric for the SQS DLQ](/images/5-Workshop/5.5-SQS-DLQ-SNS/queue-metric.png)

3. Set Statistic to **Maximum**, Period to **1 minute**, and the condition to **Greater than 0**, then choose **Next**.

![Configuring CloudWatch alarm metric threshold to Greater than 0](/images/5-Workshop/5.5-SQS-DLQ-SNS/alarm-metric.png)

4. Under **Notification**, select **In alarm**, choose **Select an existing SNS topic**, and select `ticketing-ops-alerts`.

![Configuring CloudWatch alarm notification to publish to ticketing-ops-alerts](/images/5-Workshop/5.5-SQS-DLQ-SNS/notification.png)

5. Name the alarm `ticketing-dlq-not-empty` and create it.

![Naming and creating the ticketing-dlq-not-empty CloudWatch alarm](/images/5-Workshop/5.5-SQS-DLQ-SNS/name-alarm.png)

To test the alarm, send a test message to the DLQ using `aws sqs send-message --queue-url <DLQ_URL> ...` and wait a few minutes. You will receive an alert email. Once verified, purge the DLQ again.

![CloudWatch alarm notification email received when a message enters the DLQ](/images/5-Workshop/5.5-SQS-DLQ-SNS/noti-email.png)
