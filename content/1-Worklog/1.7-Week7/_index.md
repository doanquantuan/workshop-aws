---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Study and implement AWS Backup to centralize and automate data backup and recovery processes across multiple AWS services (Amazon EBS, EC2, RDS, DynamoDB, EFS, S3).
* Set up automated notifications through Amazon SNS to monitor the status of Backup Jobs and Restore Jobs, and test resource recovery procedures to ensure RTO/RPO objectives are met.
* Study network routing mechanisms between VPCs using VPC Peering.
* Explore and implement AWS Transit Gateway (TGW) to securely connect multiple VPCs, scale enterprise networks, and simplify centralized route table management.

### Tasks to Be Implemented During the Week:

| Day | Tasks | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - **Centralized Data Backup with AWS Backup:** <br>&emsp; + Study the core concepts: Backup Vault, Backup Plan, Backup Rules, and Lifecycle (transition to Cold Storage and retention periods). <br>&emsp; + Create a Backup Vault and configure a Backup Plan to automate resource backup schedules based on Tags or Resource IDs. <br>&emsp; + Integrate Amazon SNS to automatically send notifications when backup jobs are completed or encounter failures. <br>&emsp; + Practice data recovery from backups and verify data integrity after restoration. | 09/11/2026 | 09/11/2026 | <https://000013.awsfcaj.com/> |
| 4 | - **Establishing Peer-to-Peer Network Connectivity with VPC Peering:** <br>&emsp; + Study the operating principles of VPC Peering and its technical limitations (no support for Transitive Routing and no overlapping CIDR ranges). <br>&emsp; + Prepare a multi-VPC environment (create VPCs, Subnets, EC2 instances, and Security Groups in each network). <br>&emsp; + Create and accept a VPC Peering Connection. <br>&emsp; + Update Route Tables and Network ACLs in both VPCs to allow bidirectional traffic. <br>&emsp; + Configure DNS Hostnames and DNS Resolution to enable Private IP address resolution between VPCs (Cross-peered VPC Private DNS Resolution). | 11/11/2026 | 11/11/2026 | <https://000019.awsfcaj.com/> |
| 6 | - **Scaling Cloud Network Connectivity with AWS Transit Gateway:** <br>&emsp; + Study the Hub-and-Spoke architecture compared to the VPC Peering Mesh topology when managing multiple VPCs. <br>&emsp; + Create an AWS Transit Gateway (TGW) and establish TGW Attachments to connect the target VPCs. <br>&emsp; + Configure and manage TGW Route Tables, understanding the mechanisms of Association and Propagation. <br>&emsp; + Update VPC Route Tables to route network traffic through the TGW. <br>&emsp; + Test and verify bidirectional communication between multiple VPCs through the Transit Gateway. | 13/11/2026 | 13/11/2026 | <https://000020.awsfcaj.com/> |

### Week 7 Achievements:

* **Automated Backup and Recovery with AWS Backup:**
  * Gained a thorough understanding of the centralized architecture of AWS Backup, eliminating reliance on manually executed snapshot scripts for individual services.
  * Successfully configured a Backup Vault with KMS encryption and created a Backup Plan to automate scheduled backups using cron expressions, combined with storage lifecycle management (Lifecycle Rules).
  * Configured intelligent resource assignment through AWS Tags, ensuring that newly created resources with the required tags are automatically protected.
  * Successfully integrated Amazon Simple Notification Service (SNS) to receive real-time email alerts for backup events (Backup Job Started/Completed/Failed).
  * Tested the recovery process from recovery points, successfully restoring resources to normal operating conditions and meeting data protection objectives defined by RTO (Recovery Time Objective) and RPO (Recovery Point Objective).

* **Direct Network Connectivity with VPC Peering:**
  * Gained a clear understanding of Layer 3 connectivity between two VPCs over AWS's secure infrastructure, using private IP addresses without routing traffic through the public Internet.
  * Understood the prerequisites and limitations of VPC Peering: the two VPCs must not have overlapping IPv4 CIDR ranges, and transitive routing is not supported (Non-transitive).
  * Successfully established a VPC Peering Connection by creating and accepting the peering request.
  * Properly updated Route Tables on both VPCs and configured Network ACLs / Security Groups to securely allow the required ICMP/TCP traffic between networks.
  * Enabled DNS Resolution Support on the peering connection, allowing EC2 instances in different VPCs to resolve each other's Private DNS Names to Private IP addresses instead of Public IP addresses.

* **Centralized Network Architecture with AWS Transit Gateway:**
  * Understood the differences between the Full Mesh topology (which requires multiple VPC Peering connections and increases management complexity: $N(N-1)/2$ connections) and the centralized Hub-and-Spoke architecture using AWS Transit Gateway when scaling from dozens to hundreds of VPCs.
  * Successfully created an AWS Transit Gateway (TGW) and connected multiple networks through VPC Attachments.
  * Mastered the operating principles of TGW Route Tables, clearly distinguishing between Associations (determining which TGW Route Table an Attachment is associated with) and Propagations (advertising a VPC's CIDR range into a TGW Route Table).
  * Successfully configured network routing, enabling EC2 instances across independent VPCs to ping and communicate seamlessly through the Transit Gateway, establishing a solid foundation for future large-scale network infrastructure expansion.
