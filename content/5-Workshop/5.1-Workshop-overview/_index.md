---
title : "Overview"
date : 2026-12-18
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### Workshop Overview

**Serverless Event Ticketing and Check-in System on AWS**

This workshop guides you through building a complete event ticketing and check-in system on AWS. The system focuses on solving three core challenges faced by every real-world online ticketing platform:

- **Preventing overselling:** When multiple users book tickets at the same time, the remaining ticket count is still decremented accurately using DynamoDB conditional updates.
- **Preventing duplicate ticket issuance (Idempotency):** Processing bookings and issuing tickets asynchronously through a queue guarantees that even if a user retries a request or the system retries delivery, each transaction generates only the exact number of valid tickets.
- **Single-use tickets at the event gate:** The check-in workflow validates and updates the ticket status atomically, preventing an already used ticket from being scanned again.

The entire system is designed with a **Serverless architecture** using AWS managed services, eliminating infrastructure management overhead, scaling automatically with traffic, and keeping costs near zero within the AWS Free Tier at workshop scale.

---

### Overall Architecture

![Overall Serverless Event Ticketing System Architecture Diagram](/images/5-Workshop/5.1-Workshop-overview/architecture1.png)

The system is organized into distinct layers, each with a clear responsibility:

| Layer | AWS Services | Role |
| :--- | :--- | :--- |
| **Client** | Web browser | Interfaces for Customers (booking tickets), Staff (check-in), and Administrators (managing events) |
| **Frontend & Edge** | Amazon S3, Amazon CloudFront, AWS WAF | Hosts and distributes the static website, serves as the single entry point for the API, blocks common attacks, and enforces rate limiting |
| **Identity & Authorization** | Amazon Cognito | Authenticates users and manages group-based authorization (customer, staff, admin) via JWT |
| **Application** | Amazon API Gateway (HTTP API), AWS Lambda | Validates JWTs, routes API requests, and runs 4 core functions: **booking**, **ticket** (issuance), **notification**, and **checkin** |
| **Data & Messaging** | Amazon DynamoDB, Amazon SQS (+ DLQ), Amazon SNS, Amazon SES | Stores events, bookings, and tickets; provides an asynchronous ticket issuance queue with a Dead-Letter Queue; coordinates events and sends confirmation emails |
| **Security & Monitoring** | AWS KMS, AWS CloudTrail, Amazon CloudWatch, AWS IAM | Encrypts data with a Customer Managed Key, records audit logs, provides monitoring alarms and dashboards, and enforces least-privilege permissions |

---

### Main Workflows

1. **Asynchronous booking & ticket issuance flow:**
   - The user signs in via **Cognito** to obtain an ID token and sends a booking request through **CloudFront + WAF** to **API Gateway**.
   - **API Gateway** validates the JWT and forwards the request to **Booking Lambda**.
   - **Booking Lambda** decrements the available ticket count in **DynamoDB**, saves the booking in **PENDING** status, pushes the booking ID (bookingId) to the **SQS** queue, and quickly returns a response to the user (202 Accepted).
   - **Ticket Lambda** reads messages from **SQS**, issues tickets idempotently, updates the booking status to **CONFIRMED**, and publishes an event to **SNS**. If processing fails past the configured retry limit, the message is moved to the **DLQ** to trigger an alert.
   - **Notification Lambda** receives the event from **SNS** and sends a ticket confirmation email to the customer via **Amazon SES**.

2. **Event gate check-in flow:**
   - Staff members (in the **staff** group) submit a ticket ID through **CloudFront + WAF** → **API Gateway** → **Check-in Lambda**.
   - **Check-in Lambda** verifies validity and atomically updates the ticket status to used in **DynamoDB**, ensuring each ticket can enter the venue only once.

---

### Workshop Outline

The workshop progresses step by step from the security foundation through each architectural layer (primarily in the **Singapore ap-southeast-1** Region, except AWS WAF for CloudFront which must be created in **us-east-1**):

1. **5.2 – Prerequisites:** Secure the root account, configure an IAM User/Role with MFA and least privilege, set up an AWS Budget, and establish resource naming conventions.
2. **5.3 – Amazon Cognito:** Create a User Pool, configure authorization groups, and test the sign-in flow to retrieve JWT tokens.
3. **5.4 – Amazon DynamoDB:** Design and create the core data tables (ticketing-events, ticketing-bookings, ticketing-tickets).
4. **5.5 – SQS, DLQ & SNS:** Set up the asynchronous ticket issuance queue, Dead-Letter Queue, notification topics, and operational alert topics.
5. **5.6 – AWS Lambda & SES:** Verify Amazon SES and deploy the 4 core Lambda functions (booking, ticket, notification, checkin).
6. **5.7 – API Gateway, CloudFront, WAF & S3:** Build an HTTP API with a Cognito JWT Authorizer, protect it with CloudFront + WAF (X-Origin-Verify, rate limiting), and deploy the static frontend on S3.
7. **5.8 – KMS, CloudTrail & CloudWatch:** Enable end-to-end KMS encryption for DynamoDB/SQS/SNS, configure CloudTrail audit logging, and set up CloudWatch Alarms and an operational Dashboard.
8. **5.9 – Resource Cleanup:** Delete all deployed resources in a safe order and schedule KMS key deletion to avoid ongoing charges.

---

### Learning Objectives

After completing this workshop, you will know how to:
- Design and deploy a complete **Serverless Event-Driven** application on AWS.
- Handle high concurrency, prevent overselling, and guarantee **idempotency** with DynamoDB and SQS.
- Apply defense-in-depth security: IAM Least Privilege, Cognito JWT, AWS WAF, CloudFront Origin Verification, and data encryption with AWS KMS.
- Build practical monitoring and auditing using CloudWatch Logs, Alarms, Dashboards, and CloudTrail.
