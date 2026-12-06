---
tags: [aws, dva-c02, domain-1, storage, flashcard]
domain: Development with AWS Services (32%)
---

# Amazon S3

## 1. Core Exam Mechanics (The 20%)
- **Consistency Model:** **Strong read-after-write consistency** for all `PUT` (new and overwrite) and `DELETE` operations across all regions.
- **Presigned URLs:** Temporary URLs signed with the creator's credentials (IAM user/role) allowing unauthenticated users to upload (`PUT`) or download (`GET`) private objects for a limited duration. Expiration cannot exceed the signer's credential lifetime (e.g., STS temporary credentials).
- **Multipart Upload:** Recommended for files > **100 MB**; mandatory for files > **5 GB** (max object size is **5 TB**). Improves throughput and allows resuming failed parts.
- **S3 Select / Glacier Select:** Uses SQL expressions to filter and retrieve only a subset of data from an object, reducing network transfer and latency.

## 2. Security, Encryption & Events
- **Encryption Options:**
  - `SSE-S3` (`AES256`): S3 manages keys automatically (now default on all buckets).
  - `SSE-KMS` (`aws:kms`): Uses [[AWS-KMS]] keys; provides CloudTrail audit trail and key rotation control (requires `kms:GenerateDataKey` / `kms:Decrypt` IAM permissions).
  - `SSE-C`: Customer provides encryption key with every HTTPS request.
- **Access Control:** Bucket Policies (JSON resource policies for cross-account/public access) vs. IAM Policies (user/role permissions). Block Public Access overrides policies.
- **Event Notifications:** Triggers [[AWS-Lambda]], [[Amazon-SQS]], [[Amazon-SNS]], or [[Amazon-EventBridge]] on `s3:ObjectCreated:*` or `s3:ObjectRemoved:*`.

## 3. High-Yield Flashcards (SRS)
- Q: What is the minimum file size for which S3 Multipart Upload is mandatory, and what is the maximum single object size in S3?
  - A: Mandatory above 5 GB (recommended above 100 MB); maximum single object size is 5 TB.
- Q: Why might an S3 Presigned URL expire earlier than its configured `ExpiresIn` duration?
  - A: If it was generated using temporary credentials (such as an IAM Role via AWS STS), the URL expires as soon as those underlying temporary credentials expire.
