---
tags: [aws, dva-c02, domain-3, cicd, deployment, flashcard]
domain: Deployment (24%)
---

# AWS CodeDeploy

## 1. Core Exam Mechanics (The 20%)
- **Automated Deployment Engine:** Deploys applications to **EC2 / On-Premises**, **[[AWS-Lambda]]**, and **[[Amazon-ECS]]**.
- **`appspec.yml` Structure:**
  - *EC2/On-Premises:* `os`, `files` (source -> destination), `permissions`, `hooks`.
  - *Lambda / ECS:* `version`, `Resources` (target function/service + alias/load balancer), `Hooks` (`BeforeAllowTraffic`, `AfterAllowTraffic`).
- **EC2 Deployment Hook Execution Order (Frequent Exam Question!):**
  1. `ApplicationStop` (runs from *previous* successful deployment's `appspec.yml`)
  2. `DownloadBundle` (reserved by CodeDeploy)
  3. `BeforeInstall`
  4. `Install` (reserved by CodeDeploy)
  5. `AfterInstall`
  6. `ApplicationStart`
  7. `ValidateService` (critical final health check)
- **Deployment Strategies:**
  - *In-Place (EC2 only):* `AllAtOnce`, `HalfAtATime`, `OneAtATime` (causes brief capacity reduction).
  - *Blue/Green (EC2, Lambda, ECS):* Provisions new environment/revision and shifts traffic (`Canary`, `Linear`, `AllAtOnce`) for zero-downtime deployment and instant rollback.

## 2. High-Yield Flashcards (SRS)
- Q: In what order do the core lifecycle event hooks execute during an AWS CodeDeploy EC2 deployment?
  - A: `ApplicationStop` -> `BeforeInstall` -> `AfterInstall` -> `ApplicationStart` -> `ValidateService`.
- Q: Which deployment strategy is supported across all three AWS CodeDeploy compute platforms (EC2, Lambda, and ECS)?
  - A: Blue/Green deployments (In-Place deployments are only supported for EC2/On-Premises).
