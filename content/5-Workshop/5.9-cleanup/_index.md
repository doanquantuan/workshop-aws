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

### 1. Disable and Delete CloudFront Distribution and AWS WAF

1. Open **Amazon CloudFront**, select the `ticketing-cdn` distribution, and click **Disable**.
   ![Disable CloudFront distribution](/images/5-Workshop/5.9-Clean-up/disable-distribution.png)
2. In the **Disable distribution?** confirmation dialog, click **Disable** and wait a few minutes until the status changes to **Disabled**.
   ![Confirm disable CloudFront distribution](/images/5-Workshop/5.9-Clean-up/disable-distribution-2.png)
3. Delete the distribution and AWS WAF depending on the pricing model you selected:
   - **If using Pay-as-you-go:**
     - Once the distribution is **Disabled**, select it again and click **Delete**.
     - If you created a standalone Web ACL in **AWS WAF** (**Global / CloudFront** Region), open **WAF & Shield → Web ACLs**, select the Web ACL, and click **Delete**.
   - **If using a CloudFront Flat-rate Free Plan (with included WAF):**
     - AWS does not allow deleting a distribution while it is subscribed to a flat-rate pricing plan, and the bundled WAF cannot be removed separately.
     - Open the distribution's **Pricing plan** section (or **Plans / Pricing plans** in the navigation menu) and choose **Cancel plan**.
     - The cancellation takes effect at the **end of the current billing cycle**. Once the plan ends, return to the **Disabled** distribution and click **Delete**.

> **Note:** On the **Free Plan**, since the distribution is **Disabled** and the bundled WAF is included at no additional charge, **no extra costs will be incurred** while waiting for the billing cycle to end. You can proceed immediately with the remaining cleanup steps below.

---

### 2. Delete API Gateway and Lambda Functions

1. **API Gateway:**
   - Open **API Gateway**, select the `ticketing-api` HTTP API, and click **Delete**.
     ![Delete API Gateway](/images/5-Workshop/5.9-Clean-up/delete-api.png)
   - Type `confirm` in the confirmation box and click **Delete**.
     ![Confirm delete API Gateway](/images/5-Workshop/5.9-Clean-up/confirm-delete-api.png)

2. **AWS Lambda:**
   - Open **Lambda → Functions**, and delete the four functions:
     - `ticketing-booking`
     - `ticketing-ticket`
     - `ticketing-notification`
     - `ticketing-checkin`
     ![Delete Lambda functions](/images/5-Workshop/5.9-Clean-up/delete-lambda.png)
   - Type `confirm` in the confirmation box and click **Delete**.
     ![Confirm delete Lambda functions](/images/5-Workshop/5.9-Clean-up/confirm-delete-lambda.png)

---

### 3. Delete SQS Queues and SNS Topics

1. **Amazon SQS:**
   - Open **Amazon SQS → Queues**, and select each queue one by one:
     - `ticketing-ticket-issuance`
     - `ticketing-ticket-issuance-dlq`
   - Click **Delete**.
     ![Delete SQS queue](/images/5-Workshop/5.9-Clean-up/delete-sqs.png)
   - Type `confirm` in the confirmation box and click **Delete**.
     ![Confirm delete SQS queue](/images/5-Workshop/5.9-Clean-up/confirm-delete-sqs.png)

2. **Amazon SNS:**
   - **Delete Subscriptions:** Open **Amazon SNS → Subscriptions**, select the associated *Confirmed* subscriptions → click **Delete** → confirm **Delete**. *(Any subscriptions in Pending confirmation status expire automatically after 3 days at no cost.)*
   - **Delete Topics:** Go to **SNS → Topics**, and select each topic one by one:
     - `ticketing-ticket-issued`
     - `ticketing-ops-alerts`
   - Click **Delete**.
     ![Delete SNS topic](/images/5-Workshop/5.9-Clean-up/delete-sns.png)
   - Confirm deletion and click **Delete**.
     ![Confirm delete SNS topic](/images/5-Workshop/5.9-Clean-up/confirm-delete-sns.png)

---

### 4. Delete the Three DynamoDB Tables

Because **Deletion protection** was enabled in section 5.4, disable it before deleting each table:

1. Open **DynamoDB → Tables** and open each table in turn: `ticketing-events`, `ticketing-bookings`, and `ticketing-tickets`.
2. Go to the **Additional settings** tab → **Deletion protection** → click **Turn off**.
   ![Turn off DynamoDB deletion protection](/images/5-Workshop/5.9-Clean-up/turn-off.png)
3. Click **Confirm** to turn off deletion protection.
   ![Confirm turn off DynamoDB deletion protection](/images/5-Workshop/5.9-Clean-up/confirm-turn-off.png)
4. Return to the tables list, select the table, and click **Delete** (you can uncheck the on-demand backup option to avoid backup storage charges).
   ![Delete DynamoDB table](/images/5-Workshop/5.9-Clean-up/delete-table.png)
5. Type `confirm` in the confirmation box and click **Delete**.
   ![Confirm delete DynamoDB table](/images/5-Workshop/5.9-Clean-up/confirm-delete-table.png)

---

### 5. Delete Cognito User Pool, SSM Parameter Store, and SES

1. **Amazon Cognito:**
   - Open the User Pool for `ticketing-web`.
   - Go to **Branding → Domain**; if you created a Cognito domain, click **Delete** to remove the domain first.
     ![Delete Cognito domain](/images/5-Workshop/5.9-Clean-up/delete-domain.png)
   - Return to the **User pools** list, select your User Pool, and click **Delete**.
     ![Delete Cognito user pool](/images/5-Workshop/5.9-Clean-up/delete-user-pool.png)
   - Check both confirmation checkboxes, enter the User Pool name, and click **Delete**.
     ![Confirm delete Cognito user pool](/images/5-Workshop/5.9-Clean-up/confirm-delete-up.png)

2. **SSM Parameter Store:**
   - Open **Systems Manager → Parameter Store**, select `/ticketing/origin-verify-secret`, and click **Delete**.
     ![Delete SSM parameter](/images/5-Workshop/5.9-Clean-up/delete-ssm.png)
   - Confirm by clicking **Delete parameters**.
     ![Confirm delete SSM parameter](/images/5-Workshop/5.9-Clean-up/confirm-delete-ssm.png)

3. **Amazon SES:**
   - Open **SES → Identities**, select any test email addresses you no longer need, and click **Delete**.
     ![Delete SES identity](/images/5-Workshop/5.9-Clean-up/delete-email.png)
   - Click **Delete** to confirm.
     ![Confirm delete SES identity](/images/5-Workshop/5.9-Clean-up/confirm-delete-email.png)

---

### 6. Delete CloudTrail, S3 Buckets, and CloudWatch

1. **AWS CloudTrail:**
   - Open **CloudTrail → Trails**, select `ticketing-trail`, and click **Delete**.
     ![Delete CloudTrail trail](/images/5-Workshop/5.9-Clean-up/delete-cloudtrail.png)

2. **Amazon S3:**
   - Open **S3 → Buckets**; for both the frontend bucket (`ticketing-web-...`) and the CloudTrail log bucket:
     - Select the bucket and click **Empty** to remove all objects.
       ![Empty and delete S3 bucket](/images/5-Workshop/5.9-Clean-up/delete-s3.png)
     - Once empty, select the bucket again and click **Delete**.

3. **Amazon CloudWatch:**
   - **Dashboards:** Go to **Dashboards**, select `ticketing-ops`, and click **Delete**.
     ![Delete CloudWatch dashboard](/images/5-Workshop/5.9-Clean-up/delete-cloudwatch.png)
     Confirm deleting the dashboard.
     ![Confirm delete CloudWatch dashboard](/images/5-Workshop/5.9-Clean-up/confirm-delete-dashboard.png)
   - **Alarms:** Go to **Alarms → All alarms**, select all 9 alarms with the `ticketing-` prefix, and click **Delete**.
     ![Delete CloudWatch alarms](/images/5-Workshop/5.9-Clean-up/delete-alarm.png)
     Click **Delete** to confirm.
     ![Confirm delete CloudWatch alarms](/images/5-Workshop/5.9-Clean-up/confirm-delete-alarm.png)
   - **Log groups:** Go to **Log Management → Log groups**, select the 4 Lambda log groups (`/aws/lambda/ticketing-...`), and choose **Actions → Delete log group(s)**.
     ![Delete CloudWatch log groups](/images/5-Workshop/5.9-Clean-up/delete-log-groups.png)
     Confirm deleting the log groups.
     ![Confirm delete CloudWatch log groups](/images/5-Workshop/5.9-Clean-up/confirm-delete-log-groups.png)

---

### 7. Schedule Deletion of the AWS KMS Key

> **Important:** A Customer Managed Key incurs a fixed monthly fee, so schedule it for deletion right after removing the services that use it (DynamoDB, SQS, SNS).

1. Open **AWS KMS → Customer managed keys** and select `ticketing-key`.
2. Choose **Key actions → Schedule key deletion**.
   ![Schedule KMS key deletion](/images/5-Workshop/5.9-Clean-up/schedule-key-deletion.png)
3. Set **Waiting period** to `7` days (the minimum), check the confirmation box, and click **Schedule deletion**.
   ![Set KMS waiting period](/images/5-Workshop/5.9-Clean-up/waiting-period.png)
4. Once the key enters the **Pending deletion** state, AWS stops charging for it.
   ![KMS key pending deletion](/images/5-Workshop/5.9-Clean-up/pending-key.png)

---

### 8. Clean Up IAM Roles and Perform a Final Check

1. **IAM Roles:**
   - Open **IAM → Roles**, filter by `ticketing`, and delete the four Lambda execution roles (`ticketing-booking-role-...`, `ticketing-ticket-role-...`, `ticketing-notification-role-...`, `ticketing-checkin-role-...`).
     ![Delete IAM roles](/images/5-Workshop/5.9-Clean-up/delete-role.png)
   - Confirm deleting the selected roles.
     ![Confirm delete IAM roles](/images/5-Workshop/5.9-Clean-up/confirm-delete-role.png)
   - Keep the `admin-dev` IAM User, `ticketing-admin` Role, and `ticketing-monthly-cost-budget` AWS Budget if you plan to continue using this AWS account for future labs.

2. **Check for leftover resources:** Open **AWS Resource Groups & Tag Editor → Tag Editor** and search for the tag `Project = ticketing` in both **Singapore (ap-southeast-1)** and **N. Virginia (us-east-1)** to verify no resources remain.

3. **Verify billing:** After 24 hours, open **Billing and Cost Management** to confirm no further charges are accruing.
