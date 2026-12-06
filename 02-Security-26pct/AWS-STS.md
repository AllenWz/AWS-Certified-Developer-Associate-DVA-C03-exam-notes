---
tags: [aws, dva-c02, domain-2, security, sts, flashcard]
domain: Security (26%)
---

# AWS STS (Security Token Service)

## 1. Core Exam Mechanics (The 20%)
- **Temporary Security Credentials:** Issues short-lived credentials consisting of an `AccessKeyId`, `SecretAccessKey`, and `SessionToken` (valid from 15 minutes up to 36 hours).
- **Key API Operations:**
  - `AssumeRole`: Used for cross-account access or granting an AWS service/user temporary permissions to perform privileged tasks.
  - `AssumeRoleWithWebIdentity`: Exchanges an OIDC token (Google, Facebook, [[Amazon-Cognito]] Identity Pool) for temporary AWS credentials (prefer Cognito Identity Pools in modern mobile/web apps).
  - `AssumeRoleWithSAML`: Used for corporate Active Directory / SAML 2.0 federation.
  - `GetSessionToken`: Used when enforcing MFA authentication on specific API calls.
- **ExternalId:** Used in cross-account `AssumeRole` trust policies when granting a third-party SaaS vendor access to your AWS account to prevent the **Confused Deputy Problem**.

## 2. High-Yield Flashcards (SRS)
- Q: What three components are returned when calling AWS STS `AssumeRole`?
  - A: `AccessKeyId`, `SecretAccessKey`, and `SessionToken`.
- Q: What is the purpose of the `ExternalId` condition in a cross-account IAM Role trust policy?
  - A: To prevent the Confused Deputy Problem when granting a third-party service access to your AWS resources.
