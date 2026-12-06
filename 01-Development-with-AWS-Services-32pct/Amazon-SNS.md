---
tags: [aws, dva-c02, domain-1, messaging, event-driven, flashcard]
domain: Development with AWS Services (32%)
---

# Amazon SNS

## 1. Core Exam Mechanics (The 20%)
- **Pub/Sub Model:** Publishers send a message to an **SNS Topic**; SNS pushes the message to all active subscribers simultaneously (HTTP/S, Email, SMS, [[AWS-Lambda]], [[Amazon-SQS]], Mobile Push).
- **Fan-Out Pattern (SNS + SQS):** Publish once to an SNS topic, fan out to multiple independent SQS queues for durable, decoupled, parallel processing without message loss.
- **Message Filtering:** JSON filter policies attached to a subscription ensure subscribers only receive messages matching specific `MessageAttributes` (saves compute and filtering code).
- **SNS FIFO:** Supports strict ordering and deduplication; can *only* publish to **SQS FIFO** queues as subscribers.

## 2. High-Yield Flashcards (SRS)
- Q: Which architectural pattern guarantees that multiple independent microservices receive a copy of every event without losing messages if one service goes offline?
  - A: The SNS + SQS Fan-Out pattern (publish to an SNS topic subscribed to by separate SQS queues per microservice).
- Q: How can an SQS subscriber avoid receiving irrelevant messages published to an SNS topic?
  - A: Attach an SNS Subscription Filter Policy matching specific `MessageAttributes`.
