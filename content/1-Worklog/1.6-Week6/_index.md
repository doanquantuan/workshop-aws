---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Study and practice AWS access management using IAM Users, IAM Groups, IAM Roles, and IAM Policies based on the Principle of Least Privilege. Integrate IAM Identity Center and AWS Organizations to centrally manage identities, permissions, and access control across multiple AWS accounts.
* Study the IAM Permission Boundary mechanism to define maximum permission limits for identities, ensure secure delegated administration, and prevent Privilege Escalation.
* Study IAM Role configurations and conditions to enforce strict access control based on source IP addresses and permitted time windows.
* Explore AWS Security Hub and implement centralized security monitoring, compliance assessments against security standards (CIS, AWS Foundational Security Best Practices), and automated risk detection across AWS environments.
* Study AWS WAF (Web Application Firewall) and implement web application protection against common vulnerabilities using AWS Managed Rules and custom rules.
* Explore AWS KMS and practice encrypting data at rest in Amazon S3, integrating AWS CloudTrail and Amazon Athena to record, query, and audit data decryption and access activities.

### Tasks to Be Carried Out This Week:

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - **Centralized Identity Management with AWS IAM Identity Center & AWS Organizations:** <br>&emsp; + Study the Multi-Account management architecture and Single Sign-On (SSO) on AWS. <br>&emsp; + Configure AWS Organizations, enable IAM Identity Center, centrally manage Users/Groups, and define Permission Sets. <br>&emsp; + Grant cross-account access to AWS resources following the Principle of Least Privilege. | 02/11/2026 | 02/11/2026 | <https://000012.awsfcaj.com/> |
| 3 | - **Maximum Privilege Restriction with IAM Permission Boundary:** <br>&emsp; + Study the operating principles and use cases of Permission Boundaries in delegated administration. <br>&emsp; + Practice creating and applying Managed Policies as permission boundaries for IAM Users/Roles. <br>&emsp; + Test and validate the Privilege Escalation prevention mechanism when users attempt to create new roles or policies. | 03/11/2026 | 03/11/2026 | <https://000030.awsfcaj.com/> |
| 4 | - **Advanced Access Control with IAM Role & Condition:** <br>&emsp; + Study the use of Condition Elements in IAM Policies (IP Address Conditions, Date/Time Conditions). <br>&emsp; + Configure AssumeRole Policies and IAM Policies to restrict access to valid IP address ranges and predefined working hours. <br>&emsp; + Test role switching and verify resource access when conditions are satisfied or violated. | 04/11/2026 | 04/11/2026 | <https://000044.awsfcaj.com/> |
| 5 | - **Centralized Security Monitoring and Compliance Assessment with AWS Security Hub:** <br>&emsp; + Study AWS Security Hub and its security standards (AWS Foundational Security Best Practices, CIS AWS Foundations Benchmark). <br>&emsp; + Enable Security Hub, integrate and aggregate findings from other security services (GuardDuty, Inspector, IAM Access Analyzer). <br>&emsp; + Evaluate compliance scores, analyze security findings and risks, and implement remediation measures. | 05/11/2026 | 05/11/2026 | <https://000018.awsfcaj.com/> |
| 6 | - **Web Application Protection with AWS WAF (Web Application Firewall):** <br>&emsp; + Study common web application security threats (SQLi, XSS, application-layer DDoS) and AWS WAF architecture. <br>&emsp; + Create a Web ACL and associate it with an Application Load Balancer or Amazon CloudFront for protection. <br>&emsp; + Configure AWS Managed Rules and custom rules (Rate-based Rules, IP Sets), then test their ability to block malicious requests. | 06/11/2026 | 06/11/2026 | <https://000026.awsfcaj.com/> |
| 7 | - **Data Encryption at Rest with AWS KMS, CloudTrail, and Athena:** <br>&emsp; + Study the Envelope Encryption model and Customer Managed Key management in AWS KMS. <br>&emsp; + Practice creating KMS Keys, configuring Key Policies, and enabling default encryption for Amazon S3 buckets. <br>&emsp; + Enable AWS CloudTrail to record logs of decryption events and S3 object retrieval activities. <br>&emsp; + Use Amazon Athena to create tables and execute queries against CloudTrail logs for auditing and monitoring data access. | 07/11/2026 | 07/11/2026 | <https://000033.awsfcaj.com/> |

### Week 6 Achievements:

* **Centralized Identity Management with AWS IAM Identity Center & AWS Organizations:**
  * Gained a solid understanding of the Multi-Account architecture and how AWS Organizations groups member accounts through Organizational Units (OUs).
  * Successfully enabled and configured AWS IAM Identity Center, establishing a centralized directory for managing Users and Groups instead of creating separate IAM Users in each member account.
  * Created and assigned Permission Sets combining AWS Managed Policies and Customer Managed Policies to target accounts, supporting access through both the AWS Management Console and AWS CLI v2.
  * Gained a thorough understanding of Time-based Access Control and how to use Identity Store APIs to automate identity management.

* **Permission Boundary Management with IAM Permission Boundary:**
  * Developed an in-depth understanding of Delegated Administration, allowing administrators to delegate permissions to Leads/Developers who can create their own IAM Users/Roles without being able to grant themselves Administrator privileges.
  * Understood the mathematical principle of "Intersection of Permissions": an action is permitted only when it is explicitly ALLOWED by both the Identity-based Policy AND the Permissions Boundary Policy.
  * Successfully created a Permissions Boundary Managed Policy to define maximum permission limits and enforce the requirement that every newly created User/Role must have this Boundary attached.

* **Advanced Security Delegation with IAM Role & Condition:**
  * Gained a thorough understanding of temporary authorization through STS (Security Token Service), eliminating the need to share static credentials (Access Key / Secret Key).
  * Effectively applied Condition Blocks in Trust Policies and Identity Policies using the following context keys:
    * aws:SourceIp: Restricted AssumeRole actions and resource operations to trusted corporate network/VPN IP addresses.
    * aws:CurrentTime: Established valid access time windows.
  * Successfully configured and performed Switch Role in the AWS Management Console. Tested real-world scenarios involving access attempts from unfamiliar IP addresses or outside permitted hours to ensure that the system correctly denied access according to the defined policies.

* **Security Monitoring and Compliance Assessment with AWS Security Hub:**
  * Gained a thorough understanding of AWS Security Hub's role as a centralized security management service, continuously monitoring and aggregating security assessment results across the AWS environment.
  * Successfully enabled leading security standards, including AWS Foundational Security Best Practices (FSBP) and CIS AWS Foundations Benchmark.
  * Understood how to calculate and monitor security scores, as well as analyze Findings based on severity levels (Critical, High, Medium, Low).
  * Learned the process of identifying root causes and implementing Remediation measures for resources that violate security standards (such as publicly accessible S3 buckets, IAM Root accounts with access keys, and Security Groups exposing sensitive ports).

* **Enhancing Web Application Security with AWS WAF:**
  * Gained a clear understanding of HTTP/HTTPS filtering mechanisms at the application layer (Layer 7) and how AWS WAF integrates with distribution and load-balancing services (ALB, CloudFront).
  * Successfully deployed a Web ACL and integrated AWS Managed Rules to protect applications against common OWASP Top 10 vulnerabilities, including SQL Injection and Cross-Site Scripting.
  * Designed and implemented advanced Custom Rules:
    * Created IP Match Conditions / IP Sets to proactively Allow or Block potentially malicious IP address ranges.
    * Configured Rate-based Rules to limit the number of requests from a single IP address within a specified time window, helping prevent HTTP Flood, Brute-force, and application-layer DoS attacks.

* **Data Encryption and Access Auditing with AWS KMS, S3, CloudTrail & Athena:**
  * Gained a thorough understanding of the Envelope Encryption model and the differences between AWS Managed Keys and Customer Managed Keys (CMKs).
  * Successfully created a Symmetric KMS Key and configured Key Policies to clearly separate Key Administrator permissions from Key User permissions for encryption and decryption operations.
  * Enabled default SSE-KMS encryption for Amazon S3 buckets, ensuring that all stored data is automatically protected using a CMK.
  * Configured AWS CloudTrail to record all Data Events and Management Events related to S3 and KMS operations.
  * Successfully integrated Amazon Athena to automatically map the structure of CloudTrail logs stored in S3 into database tables and execute SQL queries for immediate auditing. This enabled precise identification of who accessed sensitive files, when the access occurred, and from which IP address decryption and data retrieval operations were performed.
