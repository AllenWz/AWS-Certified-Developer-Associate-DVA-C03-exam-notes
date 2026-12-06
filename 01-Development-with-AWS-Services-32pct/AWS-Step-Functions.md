---
tags: [aws, dva-c02, domain-1, orchestration, serverless, flashcard]
domain: Development with AWS Services (32%)
---

# AWS Step Functions

## 1. Core Exam Mechanics (The 20%)
- **Serverless Workflow Orchestration:** Coordinates distributed microservices and [[AWS-Lambda]] functions as state machines defined in **ASL (Amazon States Language - JSON)**.
- **Workflow Types:**
  - *Standard Workflows:* Max duration **1 year**, exactly-once execution, full execution history visual audit (best for long-running business processes, human approvals).
  - *Express Workflows:* Max duration **5 minutes**, high-volume event processing (>100,000/sec), at-least-once execution (best for IoT data ingestion, streaming transformations).
- **Key States & Error Handling:**
  - States: `Task`, `Choice`, `Parallel`, `Map` (dynamic iteration), `Wait`, `Pass`, `Succeed`, `Fail`.
  - Built-in `Retry` (with `IntervalSeconds`, `MaxAttempts`, `BackoffRate`) and `Catch` blocks directly in ASL—eliminating custom retry boilerplate in Lambda code.
  - **Callback Pattern (`.waitForTaskToken`):** Pauses execution until an external system or human sends back the task token via `SendTaskSuccess` or `SendTaskFailure`.

## 2. High-Yield Flashcards (SRS)
- Q: How do you pause an AWS Step Functions workflow to wait for a manual human approval or an external asynchronous process?
  - A: Use the Callback pattern (`arn:aws:states:::sqs:sendMessage.waitForTaskToken` or Lambda `.waitForTaskToken`) and resume via `SendTaskSuccess` / `SendTaskFailure`.
- Q: What is the maximum execution duration of a Standard Step Functions workflow vs. an Express workflow?
  - A: Standard workflows run up to 1 year; Express workflows run up to 5 minutes.
