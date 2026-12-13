---
title: "Blog 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# BLOCKING CONTACT FORM BOTS AND SPAM WITH AWS WAF AND AWS LAMBDA

## 1. Problem Statement

Public contact forms on websites are frequent targets for automated bots, resulting in thousands of spam requests per week (gambling ads, suspicious links, or meaningless messages). Beyond polluting legitimate customer data, these requests degrade server performance and incur unnecessary compute costs.

The proposed solution combines **AWS WAF** to filter suspicious requests early at the edge before they reach the application, together with **AWS Lambda** for deeper content inspection on harder-to-detect cases—without forcing real users to solve CAPTCHAs on every submission.

**Key Requirements:**
* Block requests sent at abnormally high rates from a single IP address.
* Block requests exhibiting common bot signatures (e.g., missing `User-Agent`, known automated tools).
* Filter content containing suspicious links or common spam keywords.
* Minimize friction for legitimate users.

---

## 2. Architecture Overview

The contact form processing system follows a Serverless architecture on AWS:

1. **Users** submit the form to **Amazon API Gateway** (REST API).
2. **AWS WAF Web ACL** is associated with the API Gateway stage to inspect incoming HTTP requests.
3. Validated requests are forwarded to **AWS Lambda**.
4. **AWS Lambda** performs deeper content checks (honeypot, URLs, keywords), stores the data in **Amazon DynamoDB**, and sends notifications via **Amazon SES**.
5. **Amazon CloudWatch** records blocked requests for monitoring and rule tuning.

> **Core Principle:** Filter as early as possible. Malicious requests blocked at the WAF layer never invoke Lambda, reducing execution costs and protecting downstream resources.

---

## 3. Implementation Steps

### Step 1: Create a Web ACL in AWS WAF
Create a Web ACL and associate it with the API Gateway stage (or CloudFront if applicable), starting with **AWS Managed Rules**:
* **AWS Managed Rules – Common Rule Set:** Protects against common web exploits.
* **AWS Managed Rules – Known Bad Inputs:** Blocks request patterns known to be malicious.
* **AWS Managed Rules – Bot Control:** Identifies and blocks automated bots (incurs additional cost; evaluate before enabling).

### Step 2: Configure Rate Limiting
Create a **rate-based rule** to limit the number of requests from a single IP within a 5-minute window (e.g., 100 requests). When exceeded, WAF temporarily blocks that IP.
* Set the threshold high enough to avoid false positives for legitimate users sharing an IP (e.g., corporate offices).
* Start in **Count** mode for several days to observe real traffic metrics before switching to **Block**.

### Step 3: Inspect Content in AWS Lambda
For spam that bypasses IP/header rules, Lambda inspects the payload before persistence:
* Reject messages containing too many URLs (e.g., more than 2).
* Flag messages containing common spam keywords for manual review.
* Check a hidden **Honeypot** field (automated bots often fill all form fields). *Note: Honeypot is a supplementary technique and should not be used as the sole defense.*

```python
import re

def is_spam(body):
    # Check hidden Honeypot field
    if body.get("website"):
        return True

    message = body.get("message", "")
    if not isinstance(message, str):
        return True

    # Detect URLs in message
    urls = re.findall(
        r'https?://\S+|www\.\S+',
        message,
        re.IGNORECASE
    )
    if len(urls) > 2:
        return True

    return False
```

### Step 4: Storage and Notifications
* **Valid messages:** Stored in Amazon DynamoDB with timestamp and IP address, and an email notification is sent via Amazon SES.
* **Suspicious messages:** Stored separately or marked as `pending_review` for manual inspection to avoid losing legitimate inquiries, without triggering SES notifications.

### Step 5: Monitoring and Tuning
* Enable **WAF logging** to CloudWatch Logs or Amazon S3.
* Periodically review blocked requests to verify rule effectiveness and add exceptions or revert to `Count` mode if legitimate users are affected.
* Use Bot Control metrics (if enabled) for finer-grained classification and tuning.

---

## 4. Security and Cost Considerations

* **AWS WAF Pricing:** Billed based on the number of Web ACLs, rules, and processed requests (managed rule groups and Bot Control carry separate fees). Estimate costs beforehand using the AWS Pricing Calculator.
* **Defense in Depth:** Do not rely on a single layer; combining edge filtering (WAF) with application-level validation (Lambda) handles sophisticated bots more effectively.
* **Least Privilege IAM:** Restrict the Lambda execution role strictly to writing to DynamoDB and sending emails via SES.

---

## 5. Results

After deployment, spam traffic reaching the application dropped significantly, reducing Lambda invocations and lowering operational costs. The inbox now receives only high-confidence legitimate inquiries while retaining borderline submissions for manual review.

---

## 6. Images & Reference Links

* **Images:** `...Image...`
* **Blog Link:** `...Link...`
