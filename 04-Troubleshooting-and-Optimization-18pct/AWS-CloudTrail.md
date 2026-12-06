---
tags: [aws, dva-c02, domain-4, auditing, security, troubleshooting, flashcard]
domain: Troubleshooting and Optimization (18%)
---

# AWS CloudTrail

## 1. Core Exam Mechanics (The 20%)
- **Governance & API Auditing:** Records **"Who did what, when, and from where"** for all AWS API calls (Management Console, CLI, SDKs, AWS services).
- **Event Types:**
  - *Management Events (Control Plane):* Enabled by default (90-day Event History); logs resource creation/modification (e.g., `CreateTable`, `TerminateInstances`).
  - *Data Events (Data Plane):* Disabled by default (high volume); logs object-level [[Amazon-S3]] (`GetObject`, `PutObject`) and [[AWS-Lambda]] (`Invoke`) executions.
  - *Insights Events:* Detects unusual spikes in API write/error activity.
- **Troubleshooting Rule:** If an engineer asks *"Who deleted an S3 bucket or modified an IAM policy 2 weeks ago?"*, the answer is **CloudTrail**. If they ask *"Why is my application throwing 500 errors or high CPU?"*, the answer is [[Amazon-CloudWatch]] / [[AWS-X-Ray]].

## 2. High-Yield Flashcards (SRS)
- Q: Which AWS service records control-plane API calls to determine which IAM user or role modified a security group or deleted a resource?
  - A: AWS CloudTrail (Management Events).
- Q: Are Amazon S3 object-level `GetObject` and `PutObject` API calls logged in AWS CloudTrail by default?
  - A: No, they are Data Events, which must be explicitly enabled on a CloudTrail trail.
