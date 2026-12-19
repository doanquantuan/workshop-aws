---
title: "KMS, CloudTrail & CloudWatch"
date: 2026-12-19
weight: 8
chapter: false
pre: " <b> 5.8 </b> "
---

#### Security, Auditing & Observability Layer Overview

This section completes the data protection and operational observability layer for the ticketing system using three managed AWS services:

- **AWS KMS (Key Management Service):** Create a Customer Managed Key with automatic key rotation enabled to encrypt data at rest for SNS, SQS, and DynamoDB.
- **AWS CloudTrail:** Record all administrative API calls (management events) to an S3 bucket with an automatic lifecycle expiration rule for auditing and security traceability.
- **Amazon CloudWatch:** Configure log retention periods for Lambda, set up CloudWatch Alarms for Lambda, SQS, and API Gateway routed through SNS, and build a centralized operational Dashboard.

> **Execution order:** Complete **KMS** → **CloudTrail** → **CloudWatch** in sequence. KMS must come first because CloudWatch alarms publish notifications to an encrypted SNS topic and require key policy permissions. That is why encryption on the `ticketing-ops-alerts` topic was deferred until now.

> **Cost note:** Each Customer Managed Key incurs a fixed monthly fee plus per-request charges (with a free tier allowance). KMS request volume remains low because DynamoDB caches data keys for roughly 5 minutes. Check the current AWS pricing pages for KMS, CloudTrail, and CloudWatch for exact figures.

#### Contents

1. [AWS KMS – Data Encryption](5.8.1-kms/): Run a baseline test before enabling encryption, create the `ticketing-key` KMS key, grant permissions to Lambda and CloudWatch, and enable encryption on SNS, SQS, and DynamoDB.
2. [AWS CloudTrail – Audit Logging](5.8.2-cloudtrail/): Create `ticketing-trail` to log management events, configure an S3 lifecycle rule to expire logs after 90 days, and verify Event history.
3. [Amazon CloudWatch – Logs, Alarms & Dashboard](5.8.3-cloudwatch/): Set Lambda log retention, create CloudWatch Alarms for Lambda, SQS, and API Gateway, test alarm email delivery, and build the `ticketing-ops` Dashboard.
