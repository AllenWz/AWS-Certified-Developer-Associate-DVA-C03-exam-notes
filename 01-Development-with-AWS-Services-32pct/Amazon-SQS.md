---
tags: [aws, dva-c02, domain-1, messaging, event-driven, flashcard]
domain: Development with AWS Services (32%)
---

# Amazon SQS

## 1. Core Exam Mechanics (The 20%)
- **Queue Types:**
  - *Standard Queue:* Unlimited throughput, **at-least-once delivery**, best-effort ordering (consumers must handle duplicate messages idempotently).
  - *FIFO Queue:* Strict first-in-first-out ordering, **exactly-once processing** (5-minute deduplication window using `MessageDeduplicationId` or content-based deduplication), requires `.fifo` suffix, `MessageGroupId` groups ordered messages.
- **Key Timeouts & Limits:**
  - **Max Message Size:** **256 KB** (use *SQS Extended Client Library* with [[Amazon-S3]] for payloads up to 2 GB).
  - **Visibility Timeout:** Default **30 seconds** (0s to 12 hours). Period during which a consumed message is hidden from other consumers. Call `ChangeMessageVisibility` if processing takes longer.
  - **Long Polling (`ReceiveMessageWaitTimeSeconds > 0`, up to 20s):** Reduces empty responses and API costs compared to Short Polling (`0s`).
  - **Retention Period:** Default **4 days** (min 60s, max **14 days**).

## 2. Error Handling & Scaling
- **Dead Letter Queue (DLQ):** Captures messages that exceed `maxReceiveCount` (Redrive Policy). DLQ type must match source queue type (Standard -> Standard, FIFO -> FIFO).
- **Lambda Integration:** [[AWS-Lambda]] polls SQS via Event Source Mapping; scales up to 1,000 concurrent executions (60 instances/min) for Standard queues. Return `batchItemFailures` to avoid reprocessing an entire successful batch.

## 3. High-Yield Flashcards (SRS)
- Q: How do you prevent duplicate message processing when a consumer takes longer than the SQS Visibility Timeout?
  - A: Increase the Visibility Timeout on the queue, or call the `ChangeMessageVisibility` API dynamically while processing the message.
- Q: Which two parameters are specific to Amazon SQS FIFO queues?
  - A: `MessageGroupId` (mandatory for ordering within a group) and `MessageDeduplicationId` (or enabling content-based deduplication).
