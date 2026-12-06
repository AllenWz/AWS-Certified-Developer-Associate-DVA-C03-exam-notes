---
tags: [aws, dva-c02, domain-2, security, encryption, flashcard]
domain: Security (26%)
---

# AWS KMS (Key Management Service)

## 1. Core Exam Mechanics (The 20%)
- **Envelope Encryption:** KMS keys (max **4 KB** direct encryption limit) never leave KMS unencrypted. To encrypt large files:
  1. Call `kms:GenerateDataKey` -> returns a **Plaintext Data Key** and an **Encrypted Data Key**.
  2. Encrypt the large payload locally using the Plaintext Data Key, then wipe the plaintext key from memory.
  3. Store the Encrypted Data Key alongside the encrypted payload.
  4. To decrypt: send the Encrypted Data Key to `kms:Decrypt` -> receive Plaintext Data Key -> decrypt payload.
- **Key Types & Rotation:**
  - *AWS Managed Keys (`aws/service`):* Free, rotated automatically every **1 year** (cannot modify key policy).
  - *Customer Managed Keys (CMK):* Full control over Key Policy, cross-account sharing, and optional automatic rotation (**1 year**, or custom 90–2560 days).
- **Key Policies:** Every KMS key **must** have a Key Policy. Unlike standard IAM resources, an IAM policy alone grants *zero* access to a KMS key unless the KMS Key Policy explicitly delegates trust to the root account (`"Principal": {"AWS": "arn:aws:iam::ACCOUNT-ID:root"}`).
- **Encryption Context:** Optional key-value map passed during `Encrypt`/`Decrypt` logged in [[AWS-CloudTrail]] and verified for integrity (Additional Authenticated Data).

## 2. High-Yield Flashcards (SRS)
- Q: Why does AWS KMS use Envelope Encryption for payloads larger than 4 KB?
  - A: Direct KMS `Encrypt` API calls have a 4 KB payload limit; Envelope Encryption uses a locally generated data key to encrypt large data efficiently while protecting the data key with the KMS master key.
- Q: What is required for an IAM user policy to grant access to a Customer Managed KMS Key?
  - A: The KMS Key Policy must explicitly enable IAM policies by granting permissions to the account root (`arn:aws:iam::<account-id>:root`).
