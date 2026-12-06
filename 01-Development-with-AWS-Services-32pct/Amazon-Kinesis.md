---
tags: [aws, dva-c02, domain-1, streaming, analytics, flashcard]
domain: Development with AWS Services (32%)
---

# Amazon Kinesis

## 1. Core Exam Mechanics (The 20%)
- **Kinesis Data Streams (KDS):** Real-time data streaming; data retained for **24 hours** (up to **365 days**).
  - *Shard Capacity:* Write = **1 MB/sec** or **1,000 records/sec** per shard. Read = **2 MB/sec** shared across all standard consumers (or 2 MB/sec *per consumer* with **Enhanced Fan-Out** via HTTP/2).
  - *Partition Key:* Determines which shard receives the record; preserves ordering *per shard*.
  - *Exceptions:* `ProvisionedThroughputExceededException` occurs when shard limits are exceeded (fix by adding shards, using a random partition key, or exponential backoff retries).
- **Kinesis Data Firehose:** Near real-time managed delivery stream (no shards to manage; auto-scales). Delivers directly to [[Amazon-S3]], Redshift, OpenSearch, or Splunk with optional inline [[AWS-Lambda]] transformation. Minimum buffer latency is **60 seconds**.

## 2. High-Yield Flashcards (SRS)
- Q: What are the ingestion write limits of a single shard in Amazon Kinesis Data Streams?
  - A: 1 MB per second or 1,000 records per second.
- Q: How can multiple consumer applications read from a Kinesis Data Stream simultaneously without competing for the 2 MB/sec shard read limit?
  - A: Enable Enhanced Fan-Out, which provides each registered consumer with a dedicated 2 MB/sec read throughput per shard over HTTP/2.
