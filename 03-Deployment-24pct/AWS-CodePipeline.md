---
tags: [aws, dva-c02, domain-3, cicd, deployment, flashcard]
domain: Deployment (24%)
---

# AWS CodePipeline

## 1. Core Exam Mechanics (The 20%)
- **CI/CD Orchestrator:** Automates build, test, and deploy stages whenever code changes occur in a source repository (GitHub, CodeCommit, [[Amazon-S3]], ECR).
- **Artifacts Passing:** Each stage outputs encrypted build artifacts into an **S3 Artifact Bucket** (encrypted with [[AWS-KMS]]), which the next stage consumes as input.
- **Manual Approvals:** Insert a `Manual Approval` action between stages (e.g., before `Deploy-to-Prod`) that notifies reviewers via [[Amazon-SNS]].
- **Troubleshooting:** If a pipeline fails, check stage execution logs in [[AWS-CodeBuild]] / [[AWS-CodeDeploy]], verify the Pipeline Service Role has `s3:*` and `kms:*` permissions on the artifact bucket, or inspect CloudWatch Events / [[Amazon-EventBridge]] rules for trigger issues.

## 2. High-Yield Flashcards (SRS)
- Q: How does AWS CodePipeline pass files and build outputs from one stage to the next?
  - A: By storing encrypted artifact ZIP archives in a dedicated Amazon S3 artifact bucket encrypted with AWS KMS.
