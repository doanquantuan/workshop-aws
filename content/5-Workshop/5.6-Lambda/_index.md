---
title : "Create Lambda Functions"
date : 2026-12-18
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---
This step creates four Lambda functions. Three design decisions directly shape the code:
- API Gateway uses an HTTP API (lower cost, with a built-in JWT authorizer for Cognito). The Lambda code reads user claims in the HTTP API format, and the client sends the ID token (since only the ID token includes the email claim).
- The SQS message carries only `bookingId`, simplified from the previous step. Ticket Lambda reads the booking record directly from DynamoDB rather than trusting queue payload data, keeping the message compact.
- The queue is self-healing. If sending to SQS fails, the booking remains in PENDING status. When the client retries with the same `bookingId`, Booking Lambda re-enqueues the message. Duplicate messages are safe because Ticket Lambda is idempotent.

Before starting, verify that `evt-001` in the `ticketing-events` table has `availableTickets` set to 20, and that any test records in the `ticketing-bookings` table have been cleared.

#### Prepare Amazon SES for Email Delivery
1. Open **Amazon SES** (Singapore Region), choose **Identities**, and select **Create identity**.

![Amazon SES console Identities page with Create identity button](/images/5-Workshop/5.6-Lambda/create-identities.png)

2. Choose **Email address**, enter your email address (this will be the sender address), and select **Create identity**. Open the verification email and click the link.

![Creating an email address identity in Amazon SES](/images/5-Workshop/5.6-Lambda/email-address.png)

Result after verification:

![Verified email identity status in Amazon SES](/images/5-Workshop/5.6-Lambda/email-verified.png)

3. Create another identity for the test recipient email address (you can use the same email address). A new SES account starts in sandbox mode and can only send to verified addresses, which is sufficient for testing.

#### General Steps to Create a Lambda Function (Applies to All 4 Functions)
1. Open **Lambda** and choose **Create Event function**.

![AWS Lambda console Create function button](/images/5-Workshop/5.6-Lambda/create-lambda.png)

2. Select **Author from scratch**, enter the function name, and choose Runtime **Python 3.15** (or a newer supported Python runtime).

![Configuring Lambda function name and Python runtime](/images/5-Workshop/5.6-Lambda/name-lambda.png)

3. Select Architecture `arm64` and choose **Create function**.

![Selecting arm64 architecture for the Lambda function](/images/5-Workshop/5.6-Lambda/arm64.png)

4. Open the **Code** tab: clear the contents of `lambda_function.py`, paste the code, and choose **Deploy**.
5. Open the **Configuration** tab:
   - **General configuration:** Set Memory and Timeout according to each function's specifications.
   - **Environment variables:** Add the required variables.
   - **Permissions:** Click the execution role name to open IAM, choose **Add permissions**, **Create inline policy**, switch to the **JSON** tab, paste the policy, name it, and create it.
6. After the first invocation, go to **Monitor**, **View CloudWatch logs**, open the log group, choose **Actions**, **Edit retention setting(s)**, and set it to **1 month**. By default, logs are retained indefinitely, which gradually increases storage costs.

In the policies below, replace `<ACCOUNT_ID>` with your 12-digit AWS account ID, and replace `<QUEUE_ARN>` and `<TOPIC_ARN>` with the ARNs you recorded in the previous section.

Now that you have the general workflow for creating Lambda functions, let's walk through the detailed configuration for each function.
