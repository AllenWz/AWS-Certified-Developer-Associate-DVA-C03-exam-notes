---
tags: [aws, dva-c02, domain-3, serverless, iac, deployment, flashcard]
domain: Deployment (24%)
---

# AWS SAM (Serverless Application Model)

## 1. Core Exam Mechanics (The 20%)
- **CloudFormation Extension:** Uses `Transform: AWS::Serverless-2016-10-31` to expand concise serverless resource types (`AWS::Serverless::Function`, `AWS::Serverless::Api`, `AWS::Serverless::SimpleTable`) into full [[AWS-CloudFormation]] templates.
- **Core CLI Workflow:**
  1. `sam init`: Scaffolds a new serverless project.
  2. `sam build`: Compiles code and packages dependencies into `.aws-sam/build`.
  3. `sam local invoke` / `sam local start-api`: Runs Lambda functions and API Gateway locally inside Docker containers for testing.
  4. `sam package` & `sam deploy --guided`: Uploads artifacts to [[Amazon-S3]] and deploys the CloudFormation stack.
- **Gradual Deployments (`AutoPublishAlias` + `DeploymentPreference`):** Integrates natively with [[AWS-CodeDeploy]] to shift traffic gradually to new Lambda versions (`Canary10Percent5Minutes`, `Linear10PercentEvery1Minute`, `AllAtOnce`) with automatic rollback via [[Amazon-CloudWatch]] alarms and `PreTraffic`/`PostTraffic` validation hooks.

## 2. High-Yield Flashcards (SRS)
- Q: Which header line identifies a template as an AWS SAM template rather than a standard CloudFormation template?
  - A: `Transform: AWS::Serverless-2016-10-31`.
- Q: How does AWS SAM perform canary deployments with automatic rollback for Lambda functions?
  - A: By configuring `AutoPublishAlias` and `DeploymentPreference` (backed by AWS CodeDeploy) alongside CloudWatch alarms and `PreTraffic`/`PostTraffic` hook functions.
