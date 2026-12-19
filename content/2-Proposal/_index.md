---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Serverless Ticketing Platform on AWS
## An AWS Serverless Solution for Event Ticketing and Real-Time Check-In

### 1. Executive Summary
The Ticketing Platform is designed for the *AWSolution* team to enhance ticket sales, issuance, and access control at events. The platform serves approximately 100 to 200 users at a workshop scale, with the ability to scale up to tens of thousands of bookings per month using AWS Serverless services. Customers book tickets and receive QR codes via email, staff check in attendees using a phone or laptop, and access is separated between Customer and Staff/Admin roles through Amazon Cognito.

### 2. Problem Statement
*Current Problem*
Small and medium-sized events often sell tickets using forms or spreadsheets and check in attendees with manual lists. This approach cannot control ticket inventory when multiple people book simultaneously, making it easy to oversell, difficult to detect reused or counterfeit tickets, and requiring manual information delivery to each customer. Third-party ticketing platforms typically charge per-ticket fees and are hard to customize.

*Solution*
The platform uses Amazon S3 and Amazon CloudFront (with AWS WAF) to serve the website, Amazon Cognito for authentication and authorization, Amazon API Gateway and AWS Lambda for business logic, and Amazon DynamoDB to store events, bookings, and tickets. Deducting ticket inventory and creating a booking are performed within a single conditional DynamoDB transaction, preventing overselling. Ticket issuance and notifications run asynchronously via Amazon SQS (with a dead-letter queue), Amazon SNS, and Amazon SES. Check-in uses conditional updates so each ticket can only be used once. Key features include concurrency-safe ticket booking, single-use QR tickets, confirmation emails, role-based access control, monitoring, and low operational costs.

*Benefits and Return on Investment (ROI)*
The solution establishes a foundation for extending into payments, event management, or multi-event support, while also serving as reusable workshop material for other teams. The platform reduces manual effort in ticket sales and check-in, preventing overselling and ticket reuse. Estimated monthly costs are around $1.2 to $1.5 USD, or approximately $15 to $18 USD for 12 months (initial estimate). There are no hardware costs since check-in uses existing phones or laptops. With no upfront investment, benefits are realized from the very first event.

### 3. Solution Architecture
The platform adopts a five-tier AWS Serverless architecture: Client, Frontend and Edge (with Cognito), Application, Data and Messaging, and Monitoring and Audit. Users sign in via Cognito, load the website from S3 through CloudFront, and call APIs through CloudFront as well. API Gateway validates the JWT and routes requests to Lambda; data is stored in DynamoDB, while ticket issuance and notifications run asynchronously via SQS and SNS.

![Ticketing Platform Architecture](/images/2-Proposal/architecture.jpg)


*AWS Services Used*
- *Amazon CloudFront*: Serves the website and routes `/bookings`, `/checkin` to the API (1 distribution).
- *AWS WAF*: Basic protection and rate limiting, attached to CloudFront.
- *Amazon S3*: Hosts the website (1 private bucket) and CloudTrail logs (1 bucket).
- *Amazon Cognito*: Sign-in, sign-up, and 3 groups: customer, staff, admin (1 user pool).
- *Amazon API Gateway*: HTTP API with a JWT authorizer (2 routes).
- *AWS Lambda*: Booking, Check-in, Ticket, and Notification (4 functions).
- *Amazon DynamoDB*: Events, Bookings, and Tickets (3 tables, on-demand).
- *Amazon SQS*: Ticket issuance queue and dead-letter queue (2 queues).
- *Amazon SNS*: Ticket issued notifications and operational alerts (2 topics).
- *Amazon SES*: Sends emails containing ticket codes.
- *AWS KMS*: Customer-managed key encrypting DynamoDB, SQS, SNS, and SSM (1 key).
- *AWS Systems Manager Parameter Store*: Stores the origin header secret (1 SecureString parameter).
- *Amazon CloudWatch*: 9 alarms and 1 dashboard.
- *AWS CloudTrail*: Records management API calls (1 trail).
- *AWS IAM*: Dedicated role per Lambda and an admin role with MFA.

*Component Design*
- *Client*: Customers and Staff/Admin use a browser-based web app (HTML, JavaScript).
- *Frontend and Edge*: CloudFront, WAF, and S3 serve and protect the website; Cognito operates separately for authentication.
- *API*: API Gateway validates JWTs and enforces rate limiting.
- *Business Logic*: Booking Lambda (ticket booking), Check-in Lambda (ticket validation), Ticket Lambda (ticket issuance), Notification Lambda (email delivery).
- *Data and Queues*: DynamoDB stores data; SQS handles ticket issuance; SNS distributes notifications; DLQ holds failed messages.
- *Shared*: KMS, SSM, CloudWatch, CloudTrail, IAM.

*Core Processing Flows*
- Sign-in: The browser loads the website from CloudFront (reading from S3), redirects to Cognito Managed Login, receives an authorization code, and exchanges it for tokens using PKCE.
- Booking: The browser calls `POST /bookings` through CloudFront with a JWT. API Gateway validates the JWT, Booking Lambda writes to DynamoDB via a transaction (deducting tickets and creating the booking) and sends a message to SQS. Ticket Lambda creates the ticket and publishes to SNS, and Notification Lambda sends an email via SES. Messages that fail beyond the allowed retry count are moved to the DLQ.
- *Check-in*: Staff select an event, scan a QR code, or enter a ticket code. Check-in Lambda verifies the user's permission group and conditionally updates the ticket from `ISSUED` to `USED`, returning valid, already used, or invalid.

### 4. Technical Implementation
*Implementation Phases*
The project consists of 4 phases over 4 weeks:
1. *Research and Architecture Design (Week 1)*: Finalize requirements, design the data model (three tables, keys, indexes), draw the AWS architecture diagram, prepare the account (MFA, Budgets, Region), and set up Cognito. Use the AWS Pricing Calculator to estimate and adjust costs.
2. *Architecture Refinement for Cost and Solution Fit (Week 2)*: Choose HTTP API over REST API, omit VPC to avoid NAT Gateway and endpoint costs, and use SQS Standard with idempotent writes instead of FIFO.
3. *System Build and Integration (Week 3)*: Deploy AWS services including DynamoDB, SQS, SNS, SES, Lambda, API Gateway, CloudFront, WAF, S3, and KMS. Develop the website, implement business logic, integrate Cognito authentication, and connect components according to the designed architecture.
4. *Testing, Refinement, and Deployment (Week 4)*: Test end-to-end business flows, verify duplicate handling, authentication and authorization, security, and error handling. Set up CloudWatch and CloudTrail for system monitoring and auditing, evaluate actual costs, and finalize deployment documentation.

*Scope*
- *In Scope*: sign-in, ticket booking, QR code viewing, check-in, confirmation emails, security, monitoring, and documentation.
- *Out of Scope (Future Phases)*: payments, ticket refunds or cancellations, seat selection, event management UI, event listing and booking lookup APIs, custom domain and moving SES out of sandbox, VPC, multi-region, CI/CD.

*Technical Requirements*
- *Frontend*: HTML and JavaScript web pages, Cognito Managed Login with PKCE, QR code generation and camera-based QR scanning, token storage in `sessionStorage`, no password handling.
- *Backend*: AWS Lambda (Python, `arm64` architecture) using `boto3`; DynamoDB `TransactWriteItems` transactions; SQS Lambda trigger with per-message failure reporting (`batchItemFailures`); idempotency via conditional writes.
- *Security*: Least-privilege IAM per resource, MFA-enforced admin role; customer-managed KMS key; no hard-coded credentials (secrets stored in SSM SecureString, secret scanning before pushing to GitHub).
- *Tools*: AWS Management Console, CloudShell, and AWS CLI for deployment; GitHub (with secret scanning enabled) for source code hosting.

*Acceptance Criteria*
1. Concurrent booking requests exceeding remaining ticket count: tickets sold never exceed remaining inventory.
2. Resending the same `bookingId` does not deduct tickets a second time.
3. After booking, the ticket is created in DynamoDB and the customer receives an email with the ticket code.
4. Check-in: first scan is valid, second scan reports already used, wrong-event ticket reports invalid; customer accounts calling check-in are denied.
5. Direct calls to API Gateway (bypassing CloudFront) are rejected.
6. Failed messages are routed to the DLQ and an alarm sends an alert email.
7. No credentials remain in code or the repository; IAM Access Analyzer reports no overly permissive warnings.

### 5. Timeline & Milestones
- *Week 1*: Analysis, data and architecture design, account setup, Cognito and test user creation. Milestone M1: design approved, Cognito sign-in working.
- *Week 2*: Create DynamoDB and test transactions; SQS, DLQ, SNS, SES; four Lambda functions with least-privilege IAM roles. Milestone M2: booking, ticket issuance, and email working at the backend level.
- *Week 3*: API Gateway with JWT authorizer; S3, CloudFront, WAF; origin header and SSM; KMS; finalize website. Milestone M3: full flow runs through the website and CloudFront, API cannot be accessed directly.
- *Week 4*: CloudWatch alarms and dashboard; CloudTrail; concurrency testing; tighten IAM and MFA admin role; clean up test data; write documentation and prepare demo; recalculate costs with AWS Pricing Calculator. Milestone M4: acceptance criteria met, ready for demo.
- *Post-Deployment*: Clean up resources to avoid ongoing charges; explore extensions (payments, event management, custom domain).

### 6. Budget Estimation
You can view the cost estimate on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=621f38b12a1ef026842ba2ddfe46ff936ed4ab01)
Or download the [budget estimation file](../attachments/budget_estimation.pdf).

*Infrastructure Costs (estimated at workshop scale: 100–200 users, Singapore ap-southeast-1)*
- AWS KMS (1 Customer Managed Key): $1.00/month (monthly key fee; API requests within the free tier).
- Amazon CloudFront & AWS WAF (Free flat-rate plan): $0.00/month (1M requests, 100 GB data transfer, up to 5 security rules).
- Amazon S3 (1 static website bucket + 1 CloudTrail logs bucket): ~$0.05/month (under 1 GB storage and a few thousand requests).
- Amazon Cognito (1 User Pool, Essentials tier): $0.00/month (free tier covers up to 10,000 MAUs/month).
- Amazon API Gateway (HTTP API): ~$0.01/month (a few thousand requests/month).
- AWS Lambda (4 Python arm64 functions): $0.00/month (within the 1M requests/month Free Tier).
- Amazon DynamoDB (3 tables, On-demand mode): ~$0.05/month (workshop-scale storage and read/write volume).
- Amazon SQS (2 queues) & Amazon SNS (2 topics): $0.00/month (within the 1M requests/month Free Tier).
- Amazon SES (ticket confirmation emails): ~$0.02/month (100–200 emails/month).
- AWS Systems Manager Parameter Store (1 Standard SecureString parameter): $0.00/month.
- Amazon CloudWatch (9 alarms, 1 dashboard, 1-month log retention): ~$0.10/month (alarms and dashboard within the Free Tier; minor log ingestion/storage cost).
- AWS CloudTrail (1 Management events trail): $0.00/month (first copy of management events is free; S3 storage counted above).

*Total*: ~$1.23/month (estimated $1.20–$1.50/month, or $15–$18/12 months).
- *Hardware*: $0 (no hardware investment required; staff check in using existing smartphones or laptops).

### 7. Risk Assessment
*Risk Matrix*
- Cost overrun: Medium impact, low probability.
- Credential exposure (origin header, test user passwords): High impact, low probability.
- Misconfigured IAM or KMS causing `AccessDenied` errors: Medium impact, medium probability.
- Loss of admin access when downgrading user permissions: High impact, low probability.
- Booking stuck in `PENDING` state when SQS send fails: Medium impact, low probability.
- Write contention during high-traffic sales (temporary 503 errors): Medium impact, medium probability.
- Emails landing in spam, SES in sandbox mode: Low impact, high probability.
- API attack or abuse, direct API calls bypassing WAF: Medium impact, low probability.
- Schedule delay due to single-person execution: Medium impact, medium probability.
Mitigation Strategies
- Cost: AWS Budgets alerts, rate limiting on WAF and API Gateway, log retention policies, resource cleanup after the workshop.
- Credentials: No hard-coding, secrets stored in SSM SecureString, no committing or screenshotting secret values, secret scanning before pushing to GitHub, periodic rotation, deleting or changing test user passwords.
- Permissions: Grant incrementally and test immediately, inspect CloudWatch logs, use IAM Access Analyzer; test the admin role before removing old permissions.
- Stuck bookings: Client retries with the same `bookingId`, SQS message age alarm, propose a periodic sweep Lambda in a later phase.
- Write contention: Retry with exponential backoff using the same `bookingId`; limit quantity per booking; if scaling further, shard ticket counters.
- Email: Verify sender and recipient addresses for the demo; for production, use a custom domain, DKIM, SPF, DMARC, and request production access.
- Attacks: WAF, throttling, JWT, origin header validation in Lambda; Shield Standard enabled automatically with CloudFront.
- Schedule: 4-week plan with buffer, prioritizing core flows before monitoring.
Contingency Plans
- Manual check-in using a ticket list exported from DynamoDB, or manual ticket code entry, if camera or network issues occur.
- Restore DynamoDB data using point-in-time recovery if buggy code writes incorrect data.
- Switch WAF to monitor mode if legitimate users are falsely blocked.
- Revert to previous IAM or KMS configurations if changes cause errors; use the MFA-protected root account as an emergency fallback.

### 8. Expected Outcomes
*Technical Improvements*: Automated booking and check-in flows with no overselling, no duplicate ticket issuance, and single-use ticket enforcement. The system can scale from workshop size to tens of thousands of bookings per month without architectural changes.
*Long-term Value*: A reusable platform and workshop documentation set that serves as a foundation for adding payments, event management, and multi-event support in future projects.
