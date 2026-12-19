---
title : "Create and Test SNS Topics"
date : 2026-12-18
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---
#### Create the Ticket Issued SNS Topic
To create the topic for ticket issuance notifications:
1. Open **Simple Notification Service**, choose **Topics**, and select **Create topic**.

![Amazon SNS console Create topic button](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sns.png)

2. Set Type to **Standard** and Name to `ticketing-ticket-issued`. Leave all other settings at their defaults.

![SNS topic configuration for ticketing-ticket-issued](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-sns.png)

3. Add the tag `Project = ticketing`, then choose **Create topic**. Record the topic ARN.

![Created ticketing-ticket-issued SNS topic details and ARN](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sns-issued.png)

#### Create the Operational Alerts SNS Topic
1. Create a second Standard topic named `ticketing-ops-alerts` in the same way.
2. Inside that topic, choose **Create subscription**: set Protocol to **Email** and Endpoint to your email address.

![Creating an email subscription for the ticketing-ops-alerts SNS topic](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sub.png)

![SNS email subscription confirmation message in inbox](/images/5-Workshop/5.5-SQS-DLQ-SNS/sns-email.png)

3. Open the confirmation email you receive and click **Confirm subscription**. The status in the Console should change to **Confirmed**.

Do not enable server-side encryption (SSE) on the `ticketing-ops-alerts` topic. If encrypted with an AWS managed key, CloudWatch alarms will not be able to publish to the topic. If you add custom KMS key encryption later, you must update the key policy accordingly at the same time.

Do not create a subscription for Notification Lambda yet, because the function does not exist yet. When you create the Lambda function, adding the SNS trigger in the Console will automatically grant the required permissions.

#### Test SNS Delivery
1. In the `ticketing-ticket-issued` topic, choose **Create subscription** with Protocol **Email** and your email address, then confirm it via email.
2. Choose **Publish message**, enter Subject **Test** and any message body, then choose **Publish**.

![Publishing a test message to the ticketing-ticket-issued SNS topic](/images/5-Workshop/5.5-SQS-DLQ-SNS/publish-message.png)

![Received test notification email from Amazon SNS](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-sns.png)

3. The email should arrive within a few seconds.
4. Delete this test subscription once verified (open the **Subscriptions** tab and choose **Delete**), since real customers will not receive notifications through this subscription.
