---
tags: [aws, dva-c02, domain-2, security, secrets, flashcard]
domain: Security (26%)
---

# AWS Secrets Manager vs. SSM Parameter Store

## 1. Core Exam Mechanics (The 20%)
- **AWS Secrets Manager:**
  - Built specifically for confidential secrets (DB passwords, API keys, OAuth tokens).
  - **Automatic Secret Rotation:** Built-in integration with [[AWS-Lambda]] to automatically rotate credentials for RDS, Aurora, Redshift, and DocumentDB without application downtime.
  - Supports cross-region replication for multi-region disaster recovery.
- **AWS Systems Manager (SSM) Parameter Store:**
  - Hierarchical key-value configuration store (`/app/prod/db-url`, `/app/prod/api-key`).
  - *Standard Tier:* **Free**, up to 10,000 parameters, max **4 KB** value size.
  - *Advanced Tier:* Paid, up to 100,000 parameters, max **8 KB** value size, supports Parameter Policies (TTL expiration alerts).
  - Supports `SecureString` encrypted via [[AWS-KMS]], but has **no built-in automatic secret rotation** (requires custom EventBridge + Lambda).

## 2. High-Yield Flashcards (SRS)
- Q: When should you choose AWS Secrets Manager over SSM Parameter Store?
  - A: When you need built-in automatic credential rotation (especially for Amazon RDS databases) or cross-region secret replication.
- Q: What is the storage limit and cost of Standard tier parameters in AWS SSM Parameter Store?
  - A: Free of charge, up to 10,000 parameters, with a maximum size of 4 KB per parameter.
