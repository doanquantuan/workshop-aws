---
title: "Resource Cleanup"
date: 2026-12-19
weight: 9
chapter: false
pre: " <b> 5.9 </b> "
---

After completing the workshop and when you no longer need the system, delete all created resources to avoid unexpected charges—especially the **AWS KMS Customer Managed Key**, which carries a fixed monthly fee.

Follow the deletion order below to avoid dependency errors between services. All resources are located in the **Singapore (ap-southeast-1)** Region, except CloudFront and AWS WAF which are in **Global / us-east-1**.

---

### 1. Delete CloudFront Distribution and AWS WAF

1. Open **Amazon CloudFront**, select the `ticketing-cdn` distribution, click **Disable**, and wait a few minutes for the status to change to **Disabled**.
2. Once disabled, select the distribution again and click **Delete**.
3. If you created a standalone Web ACL in **AWS WAF** (Global / CloudFront Region), open **WAF & Shield → Web ACLs**, select the Web ACL, and click **Delete**.

---

### 2. Delete API Gateway and Lambda Functions

1. **API Gateway:** Open **API Gateway**, select the `ticketing-api` HTTP API, and click **Delete**.
2. **AWS Lambda:** Open **Lambda → Functions**, and delete the four functions:
   - `ticketing-booking`
   - `ticketing-ticket`
   - `ticketing-notification`
   - `ticketing-checkin`

---

### 3. Delete SQS Queues and SNS Topics

1. **Amazon SQS:** Open **SQS → Queues** and delete both queues:
   - `ticketing-ticket-issuance`
   - `ticketing-ticket-issuance-dlq`
2. **Amazon SNS:** Open **SNS → Topics** and delete both topics (along with their associated subscriptions under the **Subscriptions** tab):
   - `ticketing-ticket-issued`
   - `ticketing-ops-alerts`

---

### 4. Delete the Three DynamoDB Tables

Because **Deletion protection** was enabled in section 5.4, disable it before deleting each table:

1. Open **DynamoDB → Tables** and open each table in turn: `ticketing-events`, `ticketing-bookings`, and `ticketing-tickets`.
2. Go to **Additional settings** → **Deletion protection** → select **Turn off** → **Save changes**.
3. Return to the tables list, select the table, and click **Delete** (you can uncheck the on-demand backup option to avoid backup storage charges).

---

### 5. Delete Cognito User Pool, SSM Parameter Store, and SES

1. **Amazon Cognito:**
   - Open the User Pool for `ticketing-web`.
   - Go to **Branding → Domain**; if you created a Cognito domain, select **Delete Cognito domain** first.
   - Return to the User Pool overview, disable Deletion protection if enabled, and select **Delete**.
2. **SSM Parameter Store:** Open **Systems Manager → Parameter Store**, select `/ticketing/origin-verify-secret`, and click **Delete**.
3. **Amazon SES:** Open **SES → Identities** and remove any test email addresses you no longer need.

---

### 6. Delete CloudTrail, S3 Buckets, and CloudWatch

1. **AWS CloudTrail:** Open **CloudTrail → Trails**, select `ticketing-trail`, and click **Delete**.
2. **Amazon S3:** Open **S3 → Buckets**; for both the frontend bucket (`ticketing-web-...`) and the CloudTrail log bucket:
   - Select the bucket and click **Empty** to remove all objects.
   - Once empty, select the bucket again and click **Delete**.
3. **Amazon CloudWatch:**
   - Go to **Dashboards** and delete `ticketing-ops`.
   - Go to **Alarms → All alarms**, select all 9 alarms with the `ticketing-` prefix, and delete them.
   - Go to **Log Management → Log groups** and delete the 4 Lambda log groups (`/aws/lambda/ticketing-...`).

---

### 7. Schedule Deletion of the AWS KMS Key

> **Important:** A Customer Managed Key incurs a fixed monthly fee, so schedule it for deletion right after removing the services that use it (DynamoDB, SQS, SNS).

1. Open **AWS KMS → Customer managed keys** and select `ticketing-key`.
2. Choose **Key actions → Schedule key deletion**.
3. Set **Waiting period** to `7` days (the minimum), check the confirmation box, and click **Schedule deletion**.
4. Once the key enters the **Pending deletion** state, AWS stops charging for it.

---

### 8. Clean Up IAM Roles and Perform a Final Check

1. **IAM Roles:** Open **IAM → Roles**, filter by `ticketing`, and delete the four Lambda execution roles (`ticketing-booking-role-...`, `ticketing-ticket-role-...`, `ticketing-notification-role-...`, `ticketing-checkin-role-...`).
   - Keep the `admin-dev` IAM User, `ticketing-admin` Role, and `ticketing-monthly-cost-budget` AWS Budget if you plan to continue using this AWS account for future labs.
2. **Check for leftover resources:** Open **AWS Resource Groups & Tag Editor → Tag Editor** and search for the tag `Project = ticketing` in both Singapore (ap-southeast-1) and N. Virginia (us-east-1) to verify no resources remain.
3. **Verify billing:** After 24 hours, open **Billing and Cost Management** to confirm no further charges are accruing.
