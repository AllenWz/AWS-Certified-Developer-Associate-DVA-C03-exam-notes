---
tags: [aws, dva-c02, domain-3, cicd, deployment, flashcard]
domain: Deployment (24%)
---

# AWS CodeBuild

## 1. Core Exam Mechanics (The 20%)
- **Managed Build & Test Service:** Compiles source code, runs unit tests, and produces deployable packages inside ephemeral Docker containers.
- **`buildspec.yml` Structure:** Must be placed in the root of the repository (unless overridden).
  - `version: 0.2`
  - `env`: Define plaintext `variables`, `parameter-store` ([[AWS-Secrets-Manager|SSM Parameter Store]]), and `secrets-manager` credentials.
  - `phases`: `install`, `pre_build`, `build`, `post_build`.
  - `artifacts`: Files to package and upload to S3.
  - `cache`: Cache dependencies (Maven `.m2`, `node_modules`) in S3 to speed up subsequent builds.
- **VPC & Local Testing:** Can run inside a custom VPC to access private RDS databases or internal endpoints during integration tests. Can be tested locally using the **CodeBuild Agent** + Docker.

## 2. High-Yield Flashcards (SRS)
- Q: What are the four lifecycle phases defined inside a `buildspec.yml` file for AWS CodeBuild?
  - A: `install`, `pre_build`, `build`, and `post_build`.
- Q: How do you securely inject database credentials into an AWS CodeBuild environment without hardcoding them in `buildspec.yml`?
  - A: Reference them under the `env.parameter-store` or `env.secrets-manager` blocks in `buildspec.yml` and grant the CodeBuild service role read permissions.
