---
tags: [aws, dva-c02, domain-2, security, auth, flashcard]
domain: Security (26%)
---

# Amazon Cognito

## 1. Core Exam Mechanics (The 20%)
- **Cognito User Pools (Authentication - "Who are you?"):**
  - Serverless user directory handling sign-up, sign-in, MFA, password reset, and social/SAML federation.
  - Returns **JWTs** (`ID Token`, `Access Token`, `Refresh Token`).
  - Integrates directly with [[Amazon-API-Gateway]] Cognito Authorizers to protect REST/HTTP endpoints.
  - Supports **Lambda Triggers** for custom workflows (Pre Sign-up validation, Post Confirmation welcome email, Pre Token Generation custom claims).
- **Cognito Identity Pools / Federated Identities (Authorization - "What AWS resources can you access?"):**
  - Exchanges a User Pool JWT or third-party social token (Google, Apple, Facebook) for **temporary AWS credentials** via [[AWS-STS]].
  - Allows mobile/web clients to directly access [[Amazon-S3]] or [[Amazon-DynamoDB]] using mapped IAM Roles (authenticated vs. guest/unauthenticated roles).

## 2. High-Yield Flashcards (SRS)
- Q: What is the core difference between a Cognito User Pool and a Cognito Identity Pool?
  - A: User Pools authenticate users and issue JWTs; Identity Pools exchange authentication tokens for temporary AWS IAM credentials (via STS) to access AWS services directly.
- Q: How can you inject custom claims into a Cognito JWT before it is issued to a user?
  - A: Attach an AWS Lambda function to the Cognito User Pool's **Pre Token Generation** trigger.
