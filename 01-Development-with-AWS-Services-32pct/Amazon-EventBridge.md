---
tags: [aws, dva-c02, domain-1, event-driven, serverless, flashcard]
domain: Development with AWS Services (32%)
---

# Amazon EventBridge

## 1. Core Exam Mechanics (The 20%)
- **Serverless Event Bus:** Routes events from AWS services, custom applications (`PutEvents`), and SaaS partners to targets ([[AWS-Lambda]], [[AWS-Step-Functions]], [[Amazon-SQS]], [[Amazon-SNS]], Kinesis) using JSON content-based rules.
- **Event Buses:**
  - *Default Event Bus:* Receives events from AWS services (e.g., EC2 state changes, S3 events, CodePipeline state changes).
  - *Custom Event Bus:* Receives events from your custom applications.
  - *Partner Event Bus:* Receives events from third-party SaaS apps (Datadog, Zendesk, Shopify).
- **Developer Superpowers:**
  - **Schema Registry:** Automatically discovers event structures and generates strongly-typed code bindings (Java, Python, TypeScript) for IDEs.
  - **Archive & Replay:** Archive events on a bus and replay them later for debugging or disaster recovery.
  - **Input Transformation:** Customize the JSON payload before sending it to a target.

## 2. High-Yield Flashcards (SRS)
- Q: When should you choose Amazon EventBridge over Amazon SNS for event routing?
  - A: When you need content-based filtering on the JSON event payload body, integration with SaaS partners, schema discovery, or event archive and replay capabilities.
