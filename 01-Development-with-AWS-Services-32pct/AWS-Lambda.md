tags:
- aws/dva-c02
- aws/service
- flashcard
domain: "Development with AWS Services (32%)"
status: 🔴 Learning
last_reviewed: 2026-12-06

# ☁️ AWS Lambda

## 📖 Service Overview
AWS Lambda is a serverless, event-driven Function-as-a-Service (FaaS) compute platform that lets you run code without provisioning, patching, or managing servers. It automatically scales execution environments up and down in response to incoming events—from a few requests per day to thousands per second—charging only for the exact compute time and memory consumed. Primary use cases include serverless REST/HTTP API backends, asynchronous file and stream processing, scheduled cron jobs, and event-driven microservice orchestration.

```mermaid
graph LR
    A[Upstream / API Gateway, S3, SQS] -->|Sync / Async / Poll| B([AWS Lambda])
    B -->|SDK Calls / Destinations| C[Downstream / DynamoDB, SNS, DLQ]
```

> [!abstract] Feynman Elevator Pitch
> **One-Sentence Summary**: A serverless compute service that runs your code automatically in response to events and bills strictly by the millisecond of execution.
> **Analogy**: Like an on-demand taxi that only appears and charges the meter the exact second a passenger hails it, rather than buying and maintaining a fleet of parked cars 24/7.

---

## ⚡ 1. The 80/20 Core Mechanics

> [!danger] Hard Limits (Exam Eliminators)
> - **Max Execution / Timeout**: **15 minutes (900 seconds)** hard maximum timeout per invocation.
> - **Payload / Item Size**: **6 MB** synchronous payload limit; **256 KB** asynchronous event payload limit; **250 MB** max unzipped deployment package (code + up to **5 Lambda Layers**); **10 GB** container image limit.
> - **Environment / Config Limit**: **128 MB to 10 GB** memory (vCPU scales proportionally; 1 full vCPU at 1,769 MB); `/tmp` ephemeral storage up to **10 GB**; **1,000** default regional concurrent executions.

### Operational Model
- **Pricing**: Pay-per-use based on total request count and execution duration (billed per **1 ms**), scaled by allocated memory size (plus optional Provisioned Concurrency duration charges).
- **Invocation / Access Patterns**:
  - **Synchronous** ([[Amazon-API-Gateway]], ALB, SDK/CLI): Caller waits for immediate response; caller is responsible for retries.
  - **Asynchronous** ([[Amazon-S3]], [[Amazon-SNS]], [[Amazon-EventBridge]]): Events enter an internal queue; Lambda automatically retries **2 times** (at 0s, 1m, 2m) on failure before routing to a **Dead Letter Queue (DLQ)** or **Lambda Destination** (code must be idempotent).
  - **Event Source Mapping** ([[Amazon-SQS]], [[Amazon-Kinesis]], DynamoDB Streams): Lambda polls the source synchronously in batches and invokes the function.
- **State Behavior**: **Stateless** across invocations. Initialize database connections and AWS SDK clients *outside* the handler function in the global init phase to reuse across warm execution environments, and externalize persistent state to [[Amazon-DynamoDB]] or [[Amazon-S3]].

---

## 🔗 2. Integrations & Security

- **Upstream Producers**: [[Amazon-API-Gateway]], [[Amazon-S3]], [[Amazon-SQS]], [[Amazon-SNS]], [[Amazon-EventBridge]], [[Amazon-Kinesis]], DynamoDB Streams, ALB, and [[AWS-Step-Functions]].
- **Downstream Consumers**: [[Amazon-DynamoDB]], [[Amazon-S3]], [[Amazon-SQS]] / [[Amazon-SNS]] (via DLQs or Destinations), [[Amazon-CloudWatch]] Logs, and [[AWS-X-Ray]].
- **Security & IAM**:
  - **Execution Role ([[AWS-IAM]])**: Grants the Lambda function temporary credentials to interact with downstream AWS services (e.g., CloudWatch Logs, DynamoDB, KMS).
  - **Resource-Based Policy**: Grants external AWS services (like S3 or EventBridge) or cross-account principals permission to *invoke* the function.
  - **VPC Networking**: Functions attached to a VPC require an Elastic Network Interface (ENI) via AWS Hyperplane; outbound internet access requires a **NAT Gateway** in a public subnet, while private AWS API calls use **VPC Endpoints**.
  - **Environment Variables**: Encrypted at rest by default using an AWS-managed KMS key or a Customer Managed Key (CMK) via [[AWS-KMS]].

---

## 🎯 3. Exam Tellers & Distractor Triggers

- **Keyword Triggers**: `15-minute max timeout`, `Provisioned Concurrency`, `Event Source Mapping`, `Lambda Layers (250 MB unzipped)`, `Execution Role vs Resource-Based Policy`, `Lambda Destinations`, `warm start / global init`.
- **Common Distractor Traps**: 
  - ❌ *Wrong*: Configuring Provisioned Concurrency on the `$LATEST` version of a Lambda function → ✅ *Why*: Provisioned Concurrency cannot be applied to `$LATEST`; it requires an immutable published version or an alias pointing to a published version.
  - ❌ *Wrong*: Giving a Lambda function inside a VPC a public IP address so it can access the internet → ✅ *Why*: Lambda ENIs in a VPC never receive public IPs; internet access requires routing through a NAT Gateway in a public subnet.
  - ❌ *Wrong*: Updating the Lambda Execution Role to allow Amazon S3 to trigger the function → ✅ *Why*: Execution Roles grant permissions *to* Lambda; allowing S3 to invoke Lambda requires a **Resource-Based Policy** on the function.

---

## 🎴 4. Spaced Repetition Flashcards #flashcards/aws/lambda

What is the maximum execution timeout and maximum memory allocation for an AWS Lambda function? :: 15 minutes (900 seconds) maximum timeout and 10 GB (10,240 MB) maximum memory.
What happens when an asynchronous AWS Lambda invocation fails due to an unhandled exception? :: Lambda retries the event twice (3 attempts total), then routes the failed event to a configured Dead Letter Queue (SQS/SNS) or Lambda Destination.
Where should database connections and AWS SDK clients be initialized in a Lambda function, and why? :: Outside the handler function (in the global init phase) so they persist across warm execution environments and reduce cold start latency.
Why can't Provisioned Concurrency be configured on the `$LATEST` version of a Lambda function? :: Provisioned Concurrency requires an immutable published function version or an alias pointing to a published version.
What is the difference between a Lambda Execution Role and a Lambda Resource-Based Policy? :: The Execution Role grants Lambda permissions to access other AWS services; the Resource-Based Policy grants external AWS services or accounts permission to invoke the Lambda function.
How many Lambda Layers can be attached to a single function, and what is the total unzipped package size limit? :: Up to 5 layers per function, with a combined maximum unzipped deployment package size of 250 MB.
How does an AWS Lambda function running inside a private VPC subnet reach the public internet? :: By routing outbound traffic through a NAT Gateway deployed in a public subnet with an Internet Gateway.

---

## 🛠️ 5. Practical Lab Log

- [ ] **CLI / SDK Command**: `aws lambda invoke --function-name MyFunction --invocation-type Event --payload '{"key":"value"}' response.json`
- [ ] **Lab Goal**: Package shared dependencies into a Lambda Layer, publish an immutable function version with an alias, and configure an asynchronous Lambda Destination on failure.

---

## 📝 6. Summary
AWS Lambda is the foundational compute engine for serverless architectures on AWS. Choose Lambda whenever your workload is event-driven, spiky, or composed of short-lived tasks under **15 minutes** where you want zero server management and per-millisecond billing. If a workload requires execution longer than 15 minutes, persistent local state, or custom OS/kernel control, choose **Amazon ECS (Fargate)** or **Amazon EC2** instead.