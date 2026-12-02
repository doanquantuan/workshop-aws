---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Learn about AWS Lambda and automate operational tasks using AWS Lambda.
* Learn how to implement system monitoring using Amazon CloudWatch and Grafana.
* Organize and manage AWS resources using Tags and Resource Groups.
* Manage and operate remote servers using AWS Systems Manager and Session Manager.

### Tasks to Be Carried Out This Week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| 2 | - Learn about Serverless Computing and the **AWS Lambda** service, including event-driven architecture, execution roles, and triggers. <br> - Practice writing Lambda functions to automate operational administration tasks, such as automatically starting and stopping EC2 instances on a schedule or cleaning up unused resources to optimize costs. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 4 | - Enhance monitoring capabilities with **Amazon CloudWatch** by configuring the CloudWatch Agent to collect application logs and advanced custom metrics (Memory, Disk). <br> - Learn about and deploy **Grafana**, connecting it to Amazon CloudWatch as a data source. <br> - Design and build Grafana Dashboards to visualize system performance and resource utilization in real time. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html> <br> <https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/> |
| 6 | - Learn about **AWS Tags** strategies and how to organize resources using **AWS Resource Groups**. <br> - Explore **AWS Systems Manager (SSM)**, including how the SSM Agent works and how to configure IAM Roles for EC2 instances. <br> - Practice securely managing remote servers without opening SSH/RDP ports through **Session Manager**, and executing commands across multiple instances using **Run Command**. | 30/10/2026 | 30/10/2026 | <https://000058.awsfcaj.com> <br> <https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html> <br> <https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html> |

### Week 5 Achievements:

* **AWS Lambda & Operational Automation:**
  * Gained a solid understanding of the Serverless model and the event-driven execution mechanism of AWS Lambda.
  * Successfully developed and deployed Lambda functions to automate infrastructure administration processes, helping reduce operational costs and time.
* **Advanced Monitoring with CloudWatch & Grafana:**
  * Successfully installed and configured the CloudWatch Agent to collect detailed operating system-level metrics (RAM, Disk Usage).
  * Successfully integrated Amazon CloudWatch with Grafana and built Dashboards to visualize real-time system health monitoring data.
* **Resource Organization & Remote Management with AWS Systems Manager:**
  * Applied consistent Tagging standards and organized resources systematically using AWS Resource Groups.
  * Successfully used AWS Systems Manager and Session Manager to securely manage and access servers without publicly opening SSH/RDP ports or storing Key Pairs.
  * Leveraged Run Command to automate maintenance tasks and execute commands simultaneously across multiple EC2 instances.
