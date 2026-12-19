---
title: "Workshop"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Building a Serverless Event Ticketing and Check-in System on AWS

#### Overview

In this workshop, you will design and deploy a **complete event ticketing and check-in system** from scratch on AWS using a **Serverless Event-Driven architecture**. The system addresses the core challenges of real-world ticketing platforms: preventing overselling when many users book simultaneously at launch, ensuring idempotent ticket issuance through an asynchronous queue, and enforcing single-use check-in for every ticket at the event gate.

The entire infrastructure relies on AWS managed services (no server management required) with cost optimized to stay within the AWS Free Tier:
- **Identity & Edge Security:** Amazon Cognito (JWT & group-based authorization), Amazon CloudFront, AWS WAF, and Amazon S3 (static frontend).
- **Compute & Storage:** Amazon API Gateway (HTTP API), AWS Lambda, and Amazon DynamoDB (ACID transactions with TransactWriteItems).
- **Messaging & Notifications:** Amazon SQS with a Dead-Letter Queue (DLQ), Amazon SNS, and Amazon SES.
- **Encryption & Operational Monitoring:** AWS KMS, AWS CloudTrail, Amazon CloudWatch (Logs, Alarms, Dashboard), and AWS IAM (Least Privilege & MFA).

#### Contents

1. [Workshop Overview](5.1-Workshop-overview/)
2. [Prerequisites](5.2-Prerequiste/)
3. [User Authentication & Authorization (Amazon Cognito)](5.3-Cognito/)
4. [Event & Ticket Database Design (Amazon DynamoDB)](5.4-DynamoDB/)
5. [Asynchronous Queue & Notification Setup (SQS, DLQ & SNS)](5.5-SQS-DLQ-SNS/)
6. [Building Booking, Ticket Issuance & Check-in Logic (AWS Lambda & SES)](5.6-Lambda/)
7. [Deploying the API, Edge Protection & Frontend (API Gateway, CloudFront, WAF & S3)](5.7-api-cloudfront-s3/)
8. [Data Encryption, Auditing & Operational Monitoring (KMS, CloudTrail & CloudWatch)](5.8-kms-cloudtrail-cloudwatch/)
9. [Resource Cleanup](5.9-cleanup/)
