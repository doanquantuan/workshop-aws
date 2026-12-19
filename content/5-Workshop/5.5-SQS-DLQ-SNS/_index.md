---
title : "SQS, DLQ, and SNS"
date : 2026-12-18
weight : 5
chapter : false
pre : " <b> 5.5 </b> "
---

#### Messaging Layer Overview (SQS, DLQ & SNS)

In the event-driven architecture of the ticketing system, the messaging layer **decouples** booking intake from ticket issuance and confirmation email delivery. This allows the system to respond quickly to users as soon as ticket inventory is decremented, absorb traffic spikes during ticket launches, and prevent order loss when transient errors occur.

This section uses two fully managed AWS messaging services:

- **Amazon SQS (Simple Queue Service):** A message queue that stores and forwards asynchronous ticket issuance requests between Booking Lambda and Ticket Lambda (`ticketing-ticket-issuance`). We choose the **Standard** queue type for high throughput, since deduplication is already enforced at the DynamoDB layer.
- **Dead-Letter Queue (DLQ):** A dedicated queue (`ticketing-ticket-issuance-dlq`) that automatically receives messages that fail processing beyond the configured retry limit (maxReceiveCount = 5) and retains them for 14 days so the operations team can investigate, fix issues, and redrive them.
- **Amazon SNS (Simple Notification Service):** A pub/sub service for instant notification delivery, split into two separate topics so business notifications and operational alerts never mix:
  - **`ticketing-ticket-issued`:** Publishes events when tickets are successfully created to trigger Notification Lambda to email customers.
  - **`ticketing-ops-alerts`:** Sends operational email alerts to administrators when incidents occur (for example, when failed messages land in the DLQ).

#### Section Contents

In this section, you will complete three steps in order:

1. [Create SQS Queues and DLQ](5.5.1-sqs/): Create the DLQ (`ticketing-ticket-issuance-dlq`), create the main queue (`ticketing-ticket-issuance`) with a 180-second visibility timeout and 20-second long polling, attach the redrive policy, and test the DLQ failover path directly using AWS CloudShell.
2. [Create and Test SNS Topics](5.5.2-sns/): Create two Standard topics (`ticketing-ticket-issued` and `ticketing-ops-alerts`), subscribe your email to operational alerts, and verify notification delivery.
3. [CloudWatch Alarm for DLQ](5.5.3-cloudwatch/): Create a CloudWatch alarm (`ticketing-dlq-not-empty`) that monitors ApproximateNumberOfMessagesVisible > 0 on the DLQ and automatically sends alerts through the `ticketing-ops-alerts` topic.
