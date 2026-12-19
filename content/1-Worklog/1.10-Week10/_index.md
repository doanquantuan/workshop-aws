---
title: "Week 10 Worklog"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Week 10 Objectives:

* Understand the roadmap and strategies for migrating Monolithic applications to a Microservices architecture on AWS.
* Practice building and deploying an independent Microservice decoupled from the original Monolith system.
* Master asynchronous messaging and event-driven streaming patterns with Amazon Kinesis in a Microservices architecture.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference |
| --- | --- | --- | --- | --- |
| Mon | - **Migrating the Monolith:** <br>&emsp; + Understand the challenges of Monolithic architecture and the benefits of migrating to Microservices on AWS. <br>&emsp; + Analyze the sample application architecture and identify Bounded Contexts for service decomposition. <br>&emsp; + Learn the Strangler Fig Pattern for incrementally migrating components from a Monolith to the cloud. | 30/11/2026 | 30/11/2026 | <https://000050.awsfcaj.com/> |
| Wed | - **Create a Microservice (DevAx - Monoliths to Microservices):** <br>&emsp; + Design and deploy an independent Microservice using AWS services (AWS Lambda, Amazon API Gateway, Amazon DynamoDB). <br>&emsp; + Decouple data and business logic from the Monolith application to ensure encapsulation and independent scalability. <br>&emsp; + Test connectivity, API endpoints, and verify the behavior of the new Microservice. | 02/12/2026 | 02/12/2026 | <https://000052.awsfcaj.com/> |
| Fri | - **Messaging with Kinesis (Microservices for Messaging & Events):** <br>&emsp; + Understand the differences between Synchronous and Asynchronous communication across Microservices. <br>&emsp; + Configure Amazon Kinesis Data Streams to ingest and stream real-time events. <br>&emsp; + Build Producers/Consumers to process events from Kinesis, enabling loose coupling between services. | 04/12/2026 | 04/12/2026 | <https://000054.awsfcaj.com/> |

### Week 10 Achievements:

* **Monolith-to-Microservices Migration Strategy:**
  * Understood how to analyze a Monolith system and apply the Strangler Fig Pattern for safe, incremental migration without downtime.

* **Building and Deploying Microservices on AWS:**
  * Successfully deployed an independent Microservice using API Gateway, Lambda, and DynamoDB, fully decoupled from the Monolith's shared database.

* **Event-Driven Architecture with Amazon Kinesis:**
  * Gained hands-on experience using Amazon Kinesis Data Streams for asynchronous event streaming and processing, improving flexibility and fault tolerance across Microservices.
