---
tags: [aws, dva-c02, domain-3, containers, deployment, flashcard]
domain: Deployment (24%)
---

# Amazon ECS (Elastic Container Service)

## 1. Core Exam Mechanics (The 20%)
- **Launch Types:**
  - *Fargate (Serverless):* No EC2 instances to manage; define CPU/memory at the **Task Definition** level; uses `awsvpc` network mode (each task gets its own ENI).
  - *EC2 Launch Type:* You manage underlying EC2 instances running the ECS Container Agent.
- **IAM Roles for ECS (Crucial Distinction!):**
  - **ECS Task Execution Role:** Used by the *ECS Agent / Fargate infrastructure* to pull container images from **Amazon ECR**, fetch secrets from [[AWS-Secrets-Manager]]/SSM, and push container logs to [[Amazon-CloudWatch]].
  - **ECS Task Role:** Used by *your application code inside the container* to call AWS services (e.g., read/write [[Amazon-S3]] or [[Amazon-DynamoDB]]).
- **Dynamic Host Port Mapping (EC2 Launch Type):** Set `hostPort` to `0` in the Task Definition so an Application Load Balancer (ALB) dynamically routes traffic to multiple instances of the same container on one EC2 host.

## 2. High-Yield Flashcards (SRS)
- Q: What is the difference between an ECS Task Execution Role and an ECS Task Role?
  - A: The Task Execution Role grants the ECS agent permission to pull ECR images, fetch secrets, and write CloudWatch logs; the Task Role grants the application container itself permissions to call AWS APIs (like S3 or DynamoDB).
- Q: How do you run multiple containers using the same container port (e.g., port 80) on a single EC2 instance in Amazon ECS?
  - A: Set the `hostPort` to `0` (dynamic port mapping) in the Task Definition and pair it with an Application Load Balancer (ALB).
