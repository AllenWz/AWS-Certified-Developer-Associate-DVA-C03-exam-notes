---
tags: [aws, dva-c02, domain-4, tracing, troubleshooting, flashcard]
domain: Troubleshooting and Optimization (18%)
---

# AWS X-Ray

## 1. Core Exam Mechanics (The 20%)
- **Distributed Tracing:** Visualizes end-to-end request flows across microservices ([[Amazon-API-Gateway]], [[AWS-Lambda]], [[Amazon-ECS]], EC2, [[Amazon-DynamoDB]], [[Amazon-SQS]]) via a **Service Map** to pinpoint latency bottlenecks and error rates.
- **Core Concepts:**
  - **Segments & Subsegments:** Each service sends a *Segment*; granular calls inside a service (e.g., a specific DynamoDB query or HTTP call) are recorded as *Subsegments*.
  - **Annotations:** Indexed key-value pairs used to **filter and search traces** in the X-Ray console (e.g., `UserId`, `OrderStatus`).
  - **Metadata:** Non-indexed arbitrary JSON payloads stored for debugging context (cannot be used to filter traces).
  - **Sampling Rules:** Controls the percentage of requests traced (default: 1st request/sec + 5% of additional requests) to manage overhead and cost.
- **Setup Requirements:**
  - *AWS Lambda:* Enable **Active Tracing** in function configuration + grant `AWSXRayDaemonWriteAccess` IAM permissions + instrument SDK calls with the X-Ray SDK.
  - *EC2 / ECS:* Run the **AWS X-Ray Daemon** (sidecar container on ECS) to buffer and relay UDP port `2000` trace data to the X-Ray API.

## 2. High-Yield Flashcards (SRS)
- Q: In AWS X-Ray, what is the difference between Annotations and Metadata?
  - A: Annotations are indexed key-value pairs that can be used to filter and query traces; Metadata are non-indexed key-value pairs used solely to attach extra debugging context.
- Q: What three steps are required to trace outbound DynamoDB calls from an AWS Lambda function using X-Ray?
  - A: Enable Active Tracing on the Lambda function, ensure its execution role has X-Ray write permissions (`xray:PutTraceSegments`), and wrap/patch the AWS SDK client with the X-Ray SDK.
