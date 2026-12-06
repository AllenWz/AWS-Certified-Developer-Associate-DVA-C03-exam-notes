---
tags: [aws, dva-c02, domain-3, iac, deployment, flashcard]
domain: Deployment (24%)
---

# AWS CloudFormation

## 1. Core Exam Mechanics (The 20%)
- **Template Anatomy:** `AWSTemplateFormatVersion`, `Description`, `Parameters` (runtime inputs), `Mappings` (static lookup tables like region -> AMI ID), `Conditions`, `Resources` (**only mandatory section**), `Outputs` (export values via `Export` + `Fn::ImportValue` for cross-stack references).
- **Essential Intrinsic Functions:**
  - `!Ref`: Returns parameter value or physical ID of a resource.
  - `!GetAtt`: Returns a specific attribute of a resource (e.g., `!GetAtt MyBucket.Arn`).
  - `!FindInMap`: Retrieves values from the `Mappings` section.
  - `!Sub`: Substitutes variables into a string.
- **Stack Safety & Updates:**
  - **Change Sets:** Preview exactly how proposed template updates will add, modify, or replace (delete!) live resources before executing.
  - **Stack Policies:** JSON document protecting critical resources (like production RDS databases) from unintentional updates/deletes during stack updates.
  - **Drift Detection:** Identifies manual out-of-band configuration changes made via console/CLI.
  - **Custom Resources (`Custom::...`):** Uses [[AWS-Lambda]] or [[Amazon-SNS]] to provision unsupported resources or execute custom setup logic during stack lifecycle events.

## 2. High-Yield Flashcards (SRS)
- Q: Which top-level section is the ONLY mandatory section in an AWS CloudFormation template?
  - A: `Resources`.
- Q: How do you share an output value (such as a VPC ID) from one CloudFormation stack so another stack can reference it?
  - A: Declare an `Export` name in the first stack's `Outputs` section and reference it in the second stack using `Fn::ImportValue`.
