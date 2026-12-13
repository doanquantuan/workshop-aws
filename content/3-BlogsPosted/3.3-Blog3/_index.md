---
title: "Blog 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# COMBINING AMAZON DYNAMODB AND AMAZON OPENSEARCH SERVICE: BUILDING A SCALABLE SEARCH SYSTEM ON AWS

## 1. Introduction
Modern applications often require both high-throughput data storage and flexible search capabilities (full-text, fuzzy matching, multi-criteria filtering). Rather than forcing a single database to handle everything, combining **Amazon DynamoDB** (primary business storage) with **Amazon OpenSearch Service** (search & analytics) leverages each service's strengths for better performance and scalability.

---

## 2. Role of Each Service

* **Amazon DynamoDB (Primary Source of Truth):** A fully managed NoSQL (Key-Value & Document) database offering low latency and automatic scaling. Ideal for predictable access patterns via Partition Keys, Sort Keys, and Secondary Indexes, though not designed for full-text search.
* **Amazon OpenSearch Service (Search & Analytics Engine):** Provides **Full-text Search**, **Fuzzy Search**, **Filtering**, **Relevance Scoring**, and **Aggregations**. OpenSearch returns matching document IDs, which the application then uses to fetch full records from DynamoDB.

---

## 3. Event-Driven Data Synchronization Architecture

To keep the search index updated whenever source data changes, **DynamoDB Streams** is paired with **AWS Lambda**:

1. The backend creates, updates, or deletes items in **DynamoDB**.
2. **DynamoDB Streams** captures the change events.
3. An *idempotent* **AWS Lambda** function processes the stream, transforms the payload, and updates the **OpenSearch Index**.

> **Note:** Synchronization is asynchronous (**Eventual Consistency**), meaning OpenSearch may lag slightly behind DynamoDB.

---

## 4. Practical Example & Key Considerations

* **Job Search Platform Example:** New job postings are saved in DynamoDB and synced to OpenSearch. Candidates query OpenSearch by keyword (`Backend Developer`), location, skills, salary range, and `ACTIVE` status; the backend uses the returned `JobId` list to retrieve full details from DynamoDB.
* **Key Considerations:**
  * **Sync & Consistency:** Account for sync latency, implement retries/error handling, and always treat DynamoDB as the primary source of truth.
  * **Design & Cost:** Index only search-relevant fields in OpenSearch to optimize storage, shard count, and operational costs.

---

## 5. Conclusion

Combining DynamoDB and OpenSearch via DynamoDB Streams and AWS Lambda is an effective pattern for workloads requiring both fast NoSQL storage and advanced search, enabling loose coupling and seamless scalability on AWS.

---

## 6. Images & Reference Links

* **Images:**

![Blog 3](/images/3-BlogsPosted/blog3.png)

* **Blog Link:** <https://www.facebook.com/share/p/1E9ykWosgu/>
