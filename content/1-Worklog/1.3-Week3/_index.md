---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Learn about Amazon S3 and its access control mechanisms through IAM Policies, Bucket Policies, and Access Control Lists (ACLs).
* Learn about Amazon CloudFront and how content is delivered through a Content Delivery Network (CDN).
* Learn about Amazon RDS, its supported database engines, deployment models, and database management features.
* Understand the role of Amazon CloudWatch in monitoring, tracking, and evaluating the operational status of AWS resources.

### Tasks to be carried out this week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| 2 | - Get familiar with Amazon S3 (Simple Storage Service) and how to manage resource access permissions using IAM Policies. <br> - Practice creating S3 buckets, uploading data, and configuring data access permissions using Bucket Policies. <br> - Store and deploy a static website on S3 while controlling access using ACLs (Access Control Lists). <br> - Configure access control through CloudFront for the static website hosted on S3. CloudFront delivers content while allowing the bucket and its objects to remain private (non-public), thereby enhancing security. <br> - Learn how CloudFront delivers content with low latency and high transfer speeds by caching content at Edge Locations closest to end users. | 12/10/2026 | 12/10/2026 | 1. <https://000057.awsfcaj.com/> 2. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> 3. <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 3 | - Learn about Amazon RDS, its components, and the operating principles of relational databases on AWS. <br> - Research and understand the network infrastructure architecture required for connectivity between Amazon RDS and Amazon EC2. <br> - Set up the necessary network resources, including VPC, Public/Private Subnets, Security Groups, and DB Subnet Groups. <br> - Practice creating and configuring an RDS Instance, setting up access permissions, and connecting from EC2 to the database. <br> - Deploy an application on EC2, configure the connection details to Amazon RDS, and verify the application's functionality. | 14/10/2026 | 14/10/2026 | <https://000005.awsfcaj.com/> |
| 4 | - Learn about Amazon CloudWatch and AWS CloudFormation, and understand their roles in monitoring and managing AWS infrastructure. <br> - Learn the meaning of and how to monitor metrics such as CPU Utilization, Network In/Out, Disk Read/Write, and EC2 instance status. <br> - Practice collecting, managing, and monitoring system logs through CloudWatch Logs. <br> - Learn about and configure CloudWatch Alarms to trigger alerts when metrics exceed predefined thresholds. <br> - Get familiar with the AWS CloudFormation Dashboard and practice managing and deploying infrastructure resources through Stacks. | 16/10/2026 | 16/10/2026 | <https://000008.awsfcaj.com/> |

### Week 3 Achievements:

* **Amazon S3:**
  * Understood the differences between IAM Policies, Bucket Policies, and ACLs, as well as how to apply each mechanism for access control.
  * Understood why S3 Buckets should not be publicly accessible in production environments and the benefits of using CloudFront with Origin Access Control (OAC).
  * Understood the deployment process and successfully deployed a static website on S3 using CloudFront for content delivery.
  * Understood how CDN works through Edge Locations and how caching reduces latency and minimizes the number of direct requests to the origin server.
* **Amazon RDS:**
  * Understood why application servers (EC2) and database servers (RDS) should be separated to improve system security, manageability, and scalability.
  * Understood the roles of VPC, Public Subnets, and Private Subnets, as well as how to organize networks to protect internal resources. Also understood how Security Groups work and how to configure access rules between EC2 and RDS.
  * Successfully deployed an application on EC2 and configured its connection to Amazon RDS.
* **Amazon CloudWatch:**
  * Understood the importance of resource monitoring in detecting performance issues and system operational problems at an early stage.
  * Distinguished between Metrics, Logs, and Alarms, and understood the role of each component in the monitoring process.
  * Understood how to use alert thresholds to detect resource utilization exceeding predefined limits.
  * Understood why Infrastructure as Code (IaC) should be used and the benefits of AWS CloudFormation in automating infrastructure deployment, management, and reuse.
  * Understood the concept of a Stack and the relationship between CloudFormation Templates and the AWS resources provisioned through them.
