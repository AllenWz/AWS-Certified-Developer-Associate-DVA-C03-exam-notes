---
tags: [aws, dva-c02, domain-2, security, iam, flashcard]
domain: Security (26%)
---

# AWS IAM (Identity and Access Management)

## 1. Core Exam Mechanics (The 20%)
- **Policy Evaluation Logic (Crucial Exam Rule):**
  1. By default, **all requests are implicitly denied**.
  2. An **explicit `Deny`** in *any* policy (SCP, Resource Policy, Permission Boundary, Session Policy, Identity Policy) **always overrides** any `Allow`.
  3. Within the *same account*, an `Allow` in either an Identity-based policy OR a Resource-based policy grants access.
  4. For *cross-account* access, **both** the trusted account's Identity Policy AND the trusting account's Resource Policy must explicitly `Allow` access (unless using `sts:AssumeRole`).
- **IAM Roles vs. Access Keys:** Never hardcode IAM user access keys in application code or EC2/Lambda environments. Always attach an **IAM Role** (Instance Profile for EC2, Execution Role for Lambda, Task Role for ECS).
- **Policy Variables & Conditions:** Use `${aws:username}` for dynamic per-user S3 prefixes and condition keys like `aws:SourceIp`, `aws:SecureTransport` (enforce HTTPS), or `aws:PrincipalTag`.

## 2. High-Yield Flashcards (SRS)
- Q: In AWS IAM policy evaluation, what happens if an identity-based policy explicitly allows `s3:GetObject`, but an S3 bucket policy explicitly denies it?
  - A: Access is denied. An explicit `Deny` in any applicable policy always overrides an explicit `Allow`.
- Q: For cross-account access to an Amazon S3 bucket without assuming a role, which policies must allow the action?
  - A: Both the IAM identity policy in the caller's account AND the S3 bucket resource policy in the target account must explicitly allow the action.
