---
title: "Blogs Posted"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Below is the list of technical blogs posted to [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj):

### [Blog 1 - BLOCKING CONTACT FORM BOTS AND SPAM WITH AWS WAF AND AWS LAMBDA](3.1-Blog1/)
This blog demonstrates how to combine **AWS WAF** for early edge filtering (Managed Rules, Rate Limiting) with **AWS Lambda** for deeper content inspection (URLs, spam keywords, Honeypot), effectively reducing contact form spam without adding CAPTCHA friction for legitimate users.

### [Blog 2 - ONE IAM POLICY FOR HUNDREDS OF LAMBDA FUNCTIONS: SCALING AWS PERMISSIONS WITH ABAC](3.2-Blog2/)
This blog explains how to apply **Attribute-Based Access Control (ABAC)** using tags (`aws:PrincipalTag`, `aws:ResourceTag`, `aws:RequestTag`, `aws:TagKeys`) to manage permissions across many AWS Lambda functions with a single shared IAM policy, along with tag protection best practices to prevent privilege escalation.

### [Blog 3 - COMBINING AMAZON DYNAMODB AND AMAZON OPENSEARCH SERVICE: BUILDING A SCALABLE SEARCH SYSTEM ON AWS](3.3-Blog3/)
This blog introduces an architecture combining **Amazon DynamoDB** (primary business storage) and **Amazon OpenSearch Service** (full-text search, fuzzy matching, multi-criteria filtering), using **DynamoDB Streams** and **AWS Lambda** for event-driven data synchronization.
