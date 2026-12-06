---
tags:
- aws/dva-c02
- aws/service
- flashcard
domain: "Development with AWS Services (32%)"
status: 🔴 Learning
last_reviewed: 2026-12-06
---
# ☁️ Amazon DynamoDB

## 📖 Service Overview

Amazon DynamoDB is a fully managed, serverless NoSQL key-value and document database designed for high-performance applications at any scale. It delivers consistent, single-digit millisecond latency at any scale by automatically distributing data and traffic across SSD partitions. DynamoDB eliminates the administrative burden of operating relational databases—such as manual hardware provisioning, setup, configuration, patching, and cluster scaling—while providing built-in high availability, data durability across multiple Availability Zones, encryption at rest, and support for ACID transactions.

```mermaid
graph LR
    A[Upstream Clients / App] -->|Query / PutItem| B([Amazon DynamoDB])
    B -->|DynamoDB Streams| C[Downstream / AWS Lambda]
```

> [!abstract] Feynman Elevator Pitch
> **One-Sentence Summary**: A serverless, hyper-fast key-value NoSQL database that automatically scales to handle millions of requests per second with predictable single-digit millisecond latency.
> **Analogy**: Like a massive, infinitely expanding wall of secure locker boxes where every item has an exact address (Partition Key), allowing you to retrieve or store packages instantly without waiting in line.

---

## ⚡ 1. The 80/20 Core Mechanics

> [!danger] Hard Limits (Exam Eliminators)
> - **Max Execution / Timeout**: Not applicable (database service); API calls timeout per SDK/HTTP limits.
> - **Payload / Item Size**: **400 KB** maximum item size (including attribute names and values).
> - **Environment / Config Limit**: Secondary Indexes limit (max **5 LSIs** and max **20 GSIs** per table by default).

### Operational Model

- **Pricing**: Provisioned Capacity Mode (RCUs/WCUs) or On-Demand Mode (pay-per-request).
- **Invocation / Access Patterns**: Key-value lookups, high-speed range queries (`Query`), full table scans (`Scan`), and transactional API calls (`TransactGetItems`, `TransactWriteItems`).
- **State Behavior**: **Stateful** persistent storage layer; highly distributed across 3 Availability Zones per region with optional global replication via Global Tables.

---

## 🔗 2. Integrations & Security

- **Upstream Producers**: [[Amazon-API-Gateway]], [[AWS-Lambda]], application servers, mobile clients (via [[Amazon-Cognito]] Identity Pools).
- **Downstream Consumers**: [[DynamoDB-Streams]] triggering [[AWS-Lambda]], [[Amazon-Kinesis]], and analytics pipelines.
- **Security & IAM**: 
  - IAM fine-grained access control (condition keys like `dynamodb:LeadingKeys` for user-specific partitions).
  - Encryption at rest managed via [[AWS-KMS]] customer-managed keys (CMKs).
  - Optimistic locking using conditional writes (`ConditionExpression`).

---

## 🎯 3. Exam Tellers & Distractor Triggers

- **Keyword Triggers**: `ProvisionedThroughputExceededException`, `hot partition`, `Global Secondary Index throttling`, `DynamoDB Streams`, `ConditionalCheckFailedException`, `DAX cache`.
- **Common Distractor Traps**: 
  - ❌ *Wrong*: Creating or deleting a Local Secondary Index (LSI) on an existing DynamoDB table via the AWS Console → ✅ *Why*: LSIs can *only* be created at table creation time; only GSIs can be created or deleted anytime after table creation.
  - ❌ *Wrong*: Using DynamoDB Accelerator (DAX) to accelerate strongly consistent reads and transactional write bursts → ✅ *Why*: DAX only caches eventually consistent read operations; it does not accelerate strongly consistent reads or write performance.
  - ❌ *Wrong*: Assuming a GSI can throttle independently without affecting the base table → ✅ *Why*: If a GSI runs out of write capacity units (WCUs), write operations to the base table are also throttled.

---

## 🎴 4. Spaced Repetition Flashcards #flashcards/aws/dynamodb

How many RCUs are required for 10 strongly consistent reads per second of 6 KB items in DynamoDB? :: 20 RCUs (6 KB rounds up to two 4 KB blocks = 2 RCUs per read × 10 reads/sec).
What happens to base table writes if a DynamoDB Global Secondary Index (GSI) runs out of write capacity? :: Both the GSI update and the base table write are throttled, throwing a `ProvisionedThroughputExceededException`.
When must a Local Secondary Index (LSI) be created in DynamoDB? :: Only at the time of table creation; LSIs cannot be added or removed after the table is created.
What exception is thrown when an optimistic locking conditional write check fails in DynamoDB? :: `ConditionalCheckFailedException`.
What is the maximum allowed size of a single item in an Amazon DynamoDB table? :: 400 KB (including both attribute names and attribute values).
Does DynamoDB Accelerator (DAX) accelerate strongly consistent reads? :: No, DAX only caches and accelerates eventually consistent read operations.

---

## 🛠️ 5. Practical Lab Log

- [ ] **CLI / SDK Command**: `aws dynamodb put-item --table-name GameScores --item '{"UserID": {"S": "u-123"}, "GameScore": {"N": "1500"}}'`
- [ ] **Lab Goal**: Create a DynamoDB table with a composite primary key, configure a Global Secondary Index (GSI), and enable DynamoDB Streams integrated with an AWS Lambda function.

---

## 📝 6. Summary

Amazon DynamoDB is the premier serverless NoSQL database for high-throughput, low-latency applications on AWS. When designing architectures for the exam, remember that **LSIs must be created at table creation time**, **GSI throttling blocks base table writes**, and **item size cannot exceed 400 KB**. Choose DynamoDB when you need predictable single-digit millisecond latency at any scale without managing relational database servers.