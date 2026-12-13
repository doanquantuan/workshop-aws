---
title: "Blog 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# BLOCKING CONTACT FORM BOTS AND SPAM WITH AWS WAF AND AWS LAMBDA

## 1. Problem Statement
Public contact forms are frequently targeted by automated bots sending thousands of spam requests weekly, polluting customer data and wasting compute resources. The solution combines **AWS WAF** for early edge filtering with **AWS Lambda** for deeper content inspection, avoiding CAPTCHA friction for legitimate users.

---

## 2. Architecture & Flow
1. Users submit the form to **Amazon API Gateway** (REST API).
2. **AWS WAF Web ACL** attached to the API stage inspects incoming requests and blocks malicious traffic before Lambda is invoked.
3. Valid requests reach **AWS Lambda** for content validation, storage in **Amazon DynamoDB**, and email notification via **Amazon SES**.
4. **Amazon CloudWatch** logs blocked requests for monitoring and tuning.

---

## 3. Key Protection Layers
* **AWS Managed Rules:** Use *Common Rule Set*, *Known Bad Inputs*, and *Bot Control* (evaluate cost) to block common web exploits and bots.
* **Rate Limiting:** Configure a rate-based rule per IP over a 5-minute window (e.g., 100 requests); start in `Count` mode before switching to `Block` to prevent false positives.
* **Content Inspection in Lambda:** Reject messages with excessive URLs (> 2), flag spam keywords, and check a hidden **Honeypot** field (supplementary layer only).
* **Storage & Monitoring:** Mark suspicious submissions as `pending_review` (without triggering SES) to avoid losing real inquiries; enable WAF logging to fine-tune rules.

---

## 4. Conclusion
Combining AWS WAF and AWS Lambda significantly reduces spam traffic, lowers Lambda execution costs, and keeps the inbox focused on legitimate inquiries.

---

## 5. Images & Reference Links

* **Images:**

![Blog 1](/images/3-BlogsPosted/blog1.png)

* **Blog Link:** <https://www.facebook.com/share/p/1HGwaeynTD/>
