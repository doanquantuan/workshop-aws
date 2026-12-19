---
title: "Amazon CloudWatch – Logs, Alarms & Dashboard"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 5.8.3 </b> "
---

### Step 1: Set Log Retention

Open **CloudWatch**, go to **Log Management**, and select **Log groups**. For all four `/aws/lambda/ticketing-...` log groups, select them individually or all at once, choose **Actions** → **Edit retention setting(s)**, and set retention to **1 month**.

![Select Lambda log groups in CloudWatch](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-37.png)
![Set log group retention to 1 month](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-38.png)

---

### Step 2: Create Alarms for Lambda and SQS (via CloudShell)

Set the environment variables, replacing the placeholder with your real value (without `< >`):

```bash
REGION=ap-southeast-1
OPS_TOPIC=<TICKETING_OPS_ALERTS_ARN>
```

Create error alarms for all four Lambda functions:

```bash
for f in booking ticket checkin notification; do
  aws cloudwatch put-metric-alarm \
    --alarm-name "ticketing-lambda-errors-$f" \
    --namespace AWS/Lambda --metric-name Errors \
    --dimensions Name=FunctionName,Value="ticketing-$f" \
    --statistic Sum --period 300 --evaluation-periods 1 \
    --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$OPS_TOPIC" --region "$REGION"
done
```

Create a Lambda throttle alarm for booking and a queue backlog alarm for SQS:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name ticketing-lambda-throttles-booking \
  --namespace AWS/Lambda --metric-name Throttles \
  --dimensions Name=FunctionName,Value=ticketing-booking \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$OPS_TOPIC" --region "$REGION"

aws cloudwatch put-metric-alarm \
  --alarm-name ticketing-sqs-oldest-message \
  --namespace AWS/SQS --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=ticketing-ticket-issuance \
  --statistic Maximum --period 300 --evaluation-periods 1 \
  --threshold 300 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$OPS_TOPIC" --region "$REGION"
```

**Important nuances about these alarms:**
- The Lambda Errors metric only counts unhandled exceptions escaping the function. Booking Lambda returns 503 `TRY_AGAIN` under contention, and Ticket Lambda handles per-message failures via `batchItemFailures`, so neither increments the Errors metric.
- Ticket Lambda failures surface through two other alarms: the age of the oldest message in the queue (`ticketing-sqs-oldest-message`) and messages landing in the DLQ (`ticketing-dlq-not-empty`, created during the SQS step).
- Booking 503 responses surface through the API Gateway 5xx alarm configured next.

---

### Step 3: Create Alarms for API Gateway (via Console)

This step is performed in the Console because HTTP API metrics have multiple dimension combinations, making it safer to pick directly from the metric list.

1. Open **CloudWatch** → **Alarms** → **Create alarm** → **Select metric**.
   ![Open CloudWatch Alarms and click Create alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-39.png)
   ![Click Select metric for the new alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-40.png)
2. Select **ApiGateway**, open the group containing **ApiId**, and check the row matching your API (identified by API ID) for the **5xx** metric. If two rows appear (one with only ApiId and another with Stage), select the one showing data. Click **Select metric**.
   ![Choose ApiGateway metric namespace](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-41.png)
   ![Browse ApiId metric group](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-42.png)
   ![Select 5xx metric for ticketing-api](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-43.png)
3. Set **Statistic** to Sum, **Period** to 5 minutes, condition Static, Greater/Equal, threshold `10`. Under **Additional configuration**, set **Missing data treatment** to Treat missing data as good. Select **Next**.
   ![Configure 5xx alarm statistic and period](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-44.png)
   ![Set static threshold greater than or equal to 10](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-45.png)
   ![Configure missing data treatment as good](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-46.png)
   ![Select ticketing-ops-alerts SNS notification topic](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-47.png)
4. **Notification:** for In alarm, choose the `ticketing-ops-alerts` topic. Select **Next**.
5. **Name and description:** enter `ticketing-api-5xx` as the alarm name. Select **Next**.
   ![Name the alarm ticketing-api-5xx](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-48.png)
6. Review the settings and click **Create alarm**.
   ![Review and create ticketing-api-5xx alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-49.png)
7. Create one more alarm for the **Latency** metric: Statistic p95, Period 5 minutes, Greater than threshold `3000` (milliseconds), same notification configuration, named `ticketing-api-latency-p95`.
   ![Configure ticketing-api-latency-p95 alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-50.png)

> A threshold of 10 5xx errors per 5 minutes is only a starting point. Because 503 `TRY_AGAIN` is an intentional response during high contention on the same event, this alarm may fire during peak ticket sales without indicating an outage—tune it based on real traffic.
> In total, you have 4 + 1 + 1 + 2 alarms plus the DLQ alarm from earlier, making **9 alarms**—within the current CloudWatch free tier (10 standard alarms), though you should confirm on the pricing page.

---

### Step 4: Test an Alarm to Verify Email Delivery

```bash
aws cloudwatch set-alarm-state --alarm-name ticketing-lambda-errors-booking \
  --state-value ALARM --state-reason "test" --region "$REGION"
```

Within a few minutes, an alert email should arrive in your inbox (check Spam if needed). The alarm will automatically return to OK on the next evaluation cycle. This also verifies end-to-end delivery from CloudWatch to your KMS-encrypted SNS topic. If no email arrives, check the `AllowCloudWatchAlarmsToUseKey` statement from section 5.8.1 first.

---

### Step 5: Create a CloudWatch Dashboard

1. Open **CloudWatch** → **Dashboards** → **Create dashboard**, and name it `ticketing-ops`.
   ![Open CloudWatch Dashboards and create a new dashboard](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-51.png)
   ![Name the dashboard ticketing-ops](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-52.png)
2. Add the following widgets using **Add widget** (Line type unless noted otherwise):
   ![Add widget to CloudWatch dashboard](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-53.png)
   ![Choose Line widget type](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-54.png)

| Widget | Content |
| :--- | :--- |
| **Alarm status** | Select all `ticketing-*` alarms for an overall health view |
| **Lambda Errors** | `AWS/Lambda`, Errors (Sum), all four functions |
| **Lambda Duration** | Duration (p95) for booking and ticket |
| **API** | `AWS/ApiGateway`, Count, 4xx, 5xx, Latency (p95) for your API |
| **SQS** | ApproximateNumberOfMessagesVisible for both the main queue and DLQ |
| **DynamoDB** | ConsumedWriteCapacityUnits for `ticketing-events` (tracks peak write load during ticket drops) |

   ![Configure Alarm status widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-55.png)
   ![Add ticketing alarms to Alarm status widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-56.png)
   - **Lambda (FunctionName):**
     ![Configure Lambda Errors widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-57.png)
     ![Configure Lambda Duration p95 widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-58.png)
   - **API:**
     ![Configure API Gateway metrics widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-59.png)
   - **SQS:**
     ![Configure SQS visible messages widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-60.png)
   - **DynamoDB:**
     ![Select DynamoDB ConsumedWriteCapacityUnits metric](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-61.png)
     ![Add DynamoDB write capacity widget to dashboard](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-62.png)

3. Be sure to click **Save dashboard** when finished, otherwise your widgets will be lost.
   ![Save the ticketing-ops CloudWatch dashboard](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-63.png)

> CloudFront and WAF metrics reside in the us-east-1 Region and are already visible on the distribution's **Security** tab, so they do not need to be added to this dashboard.

---

### Record Values
- The list of alarms and the alert recipient email address.
