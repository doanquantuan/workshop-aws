---
title: "Blog 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# ONE IAM POLICY FOR HUNDREDS OF LAMBDA FUNCTIONS: SCALING AWS PERMISSIONS WITH ATTRIBUTE-BASED ACCESS CONTROL (ABAC)

## 1. Introduction

As the number of AWS Lambda functions grows, managing IAM permissions using static ARN lists becomes difficult to maintain and error-prone: every new function requires updating the policy. **Attribute-Based Access Control (ABAC)** solves this by controlling access based on **tags** attached to IAM principals (users/roles) and resources. A single shared policy can match tags dynamically without maintaining separate policies per function.

---

## 2. How It Works

In this example, a single tag key `Project` is used with two sample projects: `falcon` and `eagle`. Developer IAM Roles and Lambda functions belonging to the same project carry the same `Project` tag value. When a developer performs an action, IAM compares the calling role's tag against the target function's tag; `${aws:PrincipalTag/Project}` in the policy is dynamically resolved at evaluation time.

**Common ABAC Condition Keys:**
* `aws:PrincipalTag`: Tags attached to the calling IAM user or role.
* `aws:ResourceTag`: Tags attached to the target resource being accessed.
* `aws:RequestTag`: Tags passed in the request when creating or updating a resource.
* `aws:TagKeys`: List of tag keys present in the request, used to restrict allowed keys.

> **Note:** `StringEquals` compares tag values case-sensitively (`falcon` differs from `Falcon`). Establish a consistent naming convention early (e.g., always lowercase).

---

## 3. Implementing ABAC

### 3.1. Tagging IAM Roles and Lambda Functions
* **Falcon Project IAM Role:** `Project=falcon`
* **Eagle Project IAM Role:** `Project=eagle`
* **Lambda `falcon-order-handler`:** `Project=falcon`, `Environment=development`
* **Lambda `eagle-payment-handler`:** `Project=eagle`, `Environment=development`

Tag the IAM Role (`falcon-developer`) and Lambda function (`falcon-order-handler`) via AWS CLI or Console.

### 3.2. Shared Policy
* `lambda:ListFunctions` is a general listing action not targeting a specific function, so it cannot be filtered by resource tags and requires `Resource: "*"`.
* The second statement allows actions only when the function's `Project` tag matches the calling role's `Project` tag. The Falcon role can manage Falcon functions but cannot access Eagle functions.
* New functions only need the appropriate `Project` tag—no ARN list updates are required.

### 3.3. Controlling Tags During Function Creation
To prevent developers from creating functions with another project's tag, use `aws:RequestTag`. Creating a function with tags requires both `lambda:CreateFunction` and `lambda:TagResource` (plus `iam:PassRole` if assigning an execution role).

`ForAllValues:StringEquals` on `aws:TagKeys` restricts tagging to only `Project` and `Environment`, preventing arbitrary tag keys. Always verify supported condition keys per API action in the *AWS Service Authorization Reference*.

---

## 4. Testing Permissions

Test both allowed and denied scenarios using the Falcon role:
* Calling `GetFunction` on `falcon-order-handler`: **Succeeds**.
* Calling `GetFunction` on `eagle-payment-handler`: **Fails (`AccessDeniedException`)**.

The second command is denied via **implicit deny** (no matching `Allow` statement, rather than an explicit `Deny`). You can also use **IAM Policy Simulator** before rolling out policies. Always test both directions: verifying authorized access within the project and confirming cross-project access is blocked.

---

## 5. Security and Tag Protection

ABAC is only secure when tags are strictly protected. If developers can modify the `Project` tag on a function or on their own IAM role, they could escalate privileges and access another project's resources.

**Protection Measures:**
* Restrict `lambda:TagResource`, `lambda:UntagResource`, `iam:TagRole`, and `iam:UntagRole`.
* Use **Permissions Boundaries** or **Service Control Policies (SCPs)** as additional guardrails.
* Separate developer Lambda management permissions from Lambda execution role permissions.

Additionally, apply a policy denying modifications or removal of the `Project` tag on existing tagged functions (using a `Null` condition set to `"false"` so initial tagging during function creation remains allowed) and on IAM roles. Re-test function creation with tags across Console, CLI, and IaC, as API call behavior may vary.

---

## 6. Conclusion

ABAC enables scalable AWS Lambda permission management without updating policies per ARN. Combining `aws:PrincipalTag`, `aws:ResourceTag`, `aws:RequestTag`, and `aws:TagKeys` provides a single shared policy that enforces project-level isolation automatically. Maintaining **Least Privilege** requires consistent tag conventions from the start and strict protection over tag modification permissions.

---

## 7. References & Images

* **Images:** blog2.png
* **Blog Link:** https://www.facebook.com/share/p/19Xgo3yP25/
