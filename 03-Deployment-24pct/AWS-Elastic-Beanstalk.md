---
tags: [aws, dva-c02, domain-3, paas, deployment, flashcard]
domain: Deployment (24%)
---

# AWS Elastic Beanstalk

## 1. Core Exam Mechanics (The 20%)
- **Managed PaaS:** Automatically handles EC2 provisioning, Load Balancing, Auto Scaling, and health monitoring while retaining full control over underlying resources.
- **Deployment Policies (Know the Trade-offs!):**
  - *All at once:* Fastest, deploys to all instances simultaneously, **causes downtime**.
  - *Rolling:* Deploys in batches; reduces capacity by one batch size, zero downtime, mixed versions during rollout.
  - *Rolling with additional batch:* Launches a new batch first so **100% capacity is maintained**, zero downtime.
  - *Immutable:* Launches a completely new Auto Scaling Group with new instances; swaps traffic once healthy, **zero downtime, zero capacity loss, fastest rollback**.
  - *Traffic Splitting:* Canary testing—routes a percentage of traffic to a new ASG for a configured duration before full cutover.
- **Customization & Configuration:**
  - `.ebextensions/*.config`: YAML/JSON files in source bundle to customize AWS resources and OS packages.
  - `Saved Configurations`: Save environment settings to S3 to clone environments (`dev` -> `staging`).
  - **Worker Environments:** Decoupled background processing using a local daemon pulling messages from [[Amazon-SQS]] and `POST`ing them to `http://localhost/`.

## 2. High-Yield Flashcards (SRS)
- Q: Which Elastic Beanstalk deployment policy guarantees 100% full capacity during deployment, zero downtime, and instant rollback without modifying existing instances?
  - A: Immutable deployment (or Traffic Splitting, which also provisions a new Auto Scaling Group).
- Q: How does an Elastic Beanstalk Worker Environment process asynchronous tasks?
  - A: An installed SQS daemon polls an Amazon SQS queue and sends each message via HTTP POST to the local web application on `localhost`.
