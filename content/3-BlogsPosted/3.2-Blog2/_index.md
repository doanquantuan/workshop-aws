---
title: "Blog 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# ONE IAM POLICY FOR HUNDREDS OF LAMBDA FUNCTIONS: SCALING AWS PERMISSIONS WITH ATTRIBUTE-BASED ACCESS CONTROL (ABAC)

## 1. Introduction
As the number of AWS Lambda functions grows, managing IAM policies with static ARN lists becomes cumbersome. **Attribute-Based Access Control (ABAC)** solves this by granting permissions based on **tags** attached to IAM principals and resources, enabling a single shared policy across many functions.

---

## 2. How It Works & Implementation
* **Tag Matching:** Developer IAM Roles and Lambda functions in the same project share a tag (e.g., `Project=falcon` or `Project=eagle`). The policy compares `${aws:PrincipalTag/Project}` against `aws:ResourceTag/Project` (case-sensitive).
* **Creation Controls:** Use `aws:RequestTag/Project` and `aws:TagKeys` (restricting keys to `Project`, `Environment`) alongside `lambda:CreateFunction` and `lambda:TagResource` to prevent creating resources with another project's tag.
* **Testing:** The Falcon role can access `falcon-order-handler` but receives `AccessDeniedException` (implicit deny) on `eagle-payment-handler`.

---

## 3. Security & Tag Protection
ABAC relies on strict tag governance:
* Restrict `lambda:TagResource`, `lambda:UntagResource`, `iam:TagRole`, and `iam:UntagRole` to prevent privilege escalation.
* Apply `Deny` policies to block modifying the `Project` tag on existing tagged functions (using `Null: false`) and on IAM roles, optionally reinforced with Permissions Boundaries or SCPs.

---

## 4. Conclusion
ABAC scales Lambda permissions without per-ARN policy updates, enforcing **Least Privilege** when tag conventions are standardized and tag modifications are strictly protected.

---


* **Images:**

![Blog 2](/images/3-BlogsPosted/blog2.png)

* **Blog Link:** <https://www.facebook.com/share/p/19Xgo3yP25/>
