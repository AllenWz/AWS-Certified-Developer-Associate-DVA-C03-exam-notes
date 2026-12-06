---
tags: [aws, dva-c02, domain-4, monitoring, logging, troubleshooting, flashcard]
domain: Troubleshooting and Optimization (18%)
---

# Amazon CloudWatch

## 1. Core Exam Mechanics (The 20%)
- **CloudWatch Metrics:**
  - Default EC2 metrics emit every **5 minutes** (Basic) or **1 minute** (Detailed Monitoring).
  - **Memory and Disk Space utilization are NOT collected by default** on EC2—install the **Unified CloudWatch Agent** to collect OS-level metrics and log files.
  - **Custom Metrics:** Published via `PutMetricData` API; supports **High-Resolution Metrics** down to **1-second** granularity (`StorageResolution = 1`).
  - **Embedded Metric Format (EMF):** Print structured JSON logs to `stdout` in [[AWS-Lambda]] or containers to asynchronously extract custom CloudWatch metrics without making synchronous `PutMetricData` API calls.
- **CloudWatch Logs:**
  - **Metric Filters:** Extract numerical metrics from log patterns (e.g., count `"ERROR"` occurrences) to trigger CloudWatch Alarms.
  - **Logs Insights:** Interactive SQL-like query engine to search and aggregate log groups rapidly.
  - **Subscription Filters:** Stream real-time log events to [[AWS-Lambda]], [[Amazon-Kinesis|Kinesis Data Streams]], or Firehose.

## 2. High-Yield Flashcards (SRS)
- Q: How can you monitor EC2 RAM (memory) utilization in Amazon CloudWatch?
  - A: Install and configure the Unified CloudWatch Agent on the EC2 instance to push custom memory metrics.
- Q: How can an AWS Lambda function emit custom CloudWatch metrics without adding API call latency to the execution path?
  - A: Use CloudWatch Embedded Metric Format (EMF) by logging structured JSON payloads to standard output (`stdout`).
