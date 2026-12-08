---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---


### Week 9 Objectives:

* Learn long-term AWS cost optimization models using Savings Plans, Reserved Instances (RI), and Reserved DB Instances.
* Master Amazon EC2 right-sizing best practices to optimize both performance and cost.
* Use AWS Cost Explorer to visualize, monitor, and analyze AWS service spending.
* Practice in-depth cost and performance analysis using AWS Glue and Amazon Athena.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Savings Plans, Reserved Instances, and Reserved DB Instances:** <br>&emsp; + Understand the differences between On-Demand, Savings Plans (Compute / EC2 Instance), and Reserved Instances (Standard / Convertible). <br>&emsp; + Analyze payment options (All Upfront, Partial Upfront, No Upfront) and commitment terms (1-year / 3-year). <br>&emsp; + Learn how to apply Reserved DB Instances for Amazon RDS to reduce database costs. | 23/11/2026 | 23/11/2026 | <https://000042.awsfcaj.com/> |
| Tue | - **Choose the Correct EC2 Size (Right-sizing):** <br>&emsp; + Understand EC2 Instance Families (General Purpose, Compute Optimized, Memory Optimized, Storage Optimized). <br>&emsp; + Analyze CPU, RAM, Network, and Disk I/O utilization metrics via CloudWatch / AWS Compute Optimizer. <br>&emsp; + Apply right-sizing best practices to downsize or switch instance types to match actual workloads. | 24/11/2026 | 24/11/2026 | <https://000032.awsfcaj.com/> |
| Wed | - **Cost Visualization with AWS Cost Explorer:** <br>&emsp; + Explore the AWS Cost Explorer interface and filters by Service, Linked Account, Region, and Tag. <br>&emsp; + Create custom cost reports and spending trend charts. <br>&emsp; + Analyze cost forecasting and detect spending anomalies. | 25/11/2026 | 25/11/2026 | <https://000034.awsfcaj.com/> |
| Fri | - **Cost and Performance Analysis with AWS Glue and Amazon Athena:** <br>&emsp; + Configure AWS Cost and Usage Report (CUR) to deliver detailed billing data to Amazon S3. <br>&emsp; + Use AWS Glue Crawler to scan CUR data and build a Data Catalog. <br>&emsp; + Write SQL queries in Amazon Athena to analyze costs by service, resource, and usage performance. | 27/11/2026 | 27/11/2026 | <https://000040.awsfcaj.com/> |

### Week 9 Achievements:

* **Optimizing Cost Commitments with Savings Plans & Reserved Instances:**
  * Clearly distinguished the pros and cons of Savings Plans versus Reserved Instances / Reserved DB Instances to choose the right commitment model for each workload.
  * Learned how to leverage AWS Recommendations to maximize cost savings.

* **Optimizing Compute Resources (EC2 Right-sizing):**
  * Mastered the process of evaluating actual EC2 performance through monitoring metrics.
  * Effectively applied right-sizing to eliminate idle capacity waste while maintaining stable operational performance.

* **In-Depth Cost Monitoring and Analysis:**
  * Proficiently used AWS Cost Explorer to track costs, allocate spending by Tags/projects, and forecast budgets.
  * Successfully deployed a large-scale cost data analysis pipeline using S3 + AWS Glue + Amazon Athena for flexible SQL querying and granular cost optimization insights.
