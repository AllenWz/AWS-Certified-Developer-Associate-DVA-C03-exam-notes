---
tags:
- aws/dva-c02
- aws/service
- flashcard
domain: "Development with AWS Services (32%)"
status: 🔴 Learning
last_reviewed: 2026-12-06
---

# ☁️ Amazon API Gateway

## 📖 Service Overview
Amazon API Gateway is a fully managed service that enables developers to create, publish, maintain, monitor, and secure APIs at any scale. It acts as the robust "front door" for applications to access data, business logic, or functionality from backend services, such as AWS Lambda functions, Amazon EC2 instances, or external HTTP endpoints. API Gateway handles all the operational complexity of accepting and processing hundreds of thousands of concurrent API calls—including traffic management, CORS support, authorization and access control, throttling, response caching, and API versioning—freeing you from managing underlying infrastructure.

```mermaid
graph LR
    A[Upstream Clients / CloudFront] -->|HTTP / REST / WebSocket| B([Amazon API Gateway])
    B -->|Lambda Proxy / VTL| C[Downstream / AWS Lambda]
```

> [!abstract] Feynman Elevator Pitch
> **One-Sentence Summary**: A fully managed front door that creates, secures, caches, and routes HTTP, REST, and WebSocket API requests to AWS backend services like Lambda or EC2.
> **Analogy**: Like a hotel concierge desk that checks every guest's ID (Authorizers), answers common questions from memory (Caching), and directs valid requests to the right back-office department (Integrations).

---

## ⚡ 1. The 80/20 Core Mechanics

> [!danger] Hard Limits (Exam Eliminators)
> - **Max Execution / Timeout**: **29 seconds** hard maximum integration timeout (cannot be increased).
> - **Payload / Item Size**: **10 MB** maximum payload size.
> - **Environment / Config Limit**: Default stage cache TTL is **300 seconds** (configurable from **0 to 3,600 seconds**); clients invalidate cache with `Cache-Control: max-age=0`.

### Operational Model
- **Pricing**: Pay-per-use based on API calls received and data transferred out (HTTP APIs are up to **70% cheaper** than REST APIs; stage caching is billed hourly by cache memory size).
- **Invocation / Access Patterns**:
  - **REST API**: Full feature set (API keys, usage plans, request validation, response caching, WAF, X-Ray, VTL mapping).
  - **HTTP API**: Low-latency, cost-optimized proxy; supports native OIDC/OAuth2 JWT authorizers and CORS, but lacks caching, API keys, and VTL transformations.
  - **WebSocket API**: Bidirectional, full-duplex communication for real-time apps (chat, live dashboards).
  - **Integration Types**: `LAMBDA_PROXY` forwards the raw HTTP request directly to [[AWS-Lambda]] (Lambda must return `{statusCode, headers, body}`); `LAMBDA` (Custom) uses VTL (Velocity Template Language) templates to transform payloads.
- **State Behavior**: **Stateless** for REST and HTTP APIs; **Stateful** for WebSocket APIs (identifies clients via persistent `connectionId` tracked externally in [[Amazon-DynamoDB]]).

---

## 🔗 2. Integrations & Security

- **Upstream Producers**: Web/mobile clients, external third-party consumers, internal AWS services (via SigV4), and [[Amazon-CloudFront]] (for Edge-Optimized endpoints).
- **Downstream Consumers**: [[AWS-Lambda]], HTTP/HTTPS backends, ALB/NLB (via VPC Link), [[Amazon-SQS]], [[Amazon-SNS]], [[Amazon-Kinesis]], and [[AWS-Step-Functions]].
- **Security & IAM**:
  - **IAM Authorization**: Uses AWS SigV4 signatures; ideal for internal AWS users, roles, and cross-account service callers.
  - **Cognito User Pools**: Native JWT token validation for end-user authentication via [[Amazon-Cognito]].
  - **Lambda Authorizer (Custom)**: Executes a dedicated Lambda function that validates bearer tokens/request parameters and returns an IAM policy (cached up to 3,600s).
  - **Resource Policies**: JSON policies controlling access by AWS account, source IP range, or VPC Endpoint (mandatory for **Private APIs**).
  - **CORS**: Browser preflight `OPTIONS` requests are handled by API Gateway, while actual `GET`/`POST` responses in `LAMBDA_PROXY` must include `Access-Control-Allow-Origin` headers returned by the Lambda function itself.

---

## 🎯 3. Exam Tellers & Distractor Triggers

- **Keyword Triggers**: `29-second timeout`, `LAMBDA_PROXY`, `VTL mapping templates`, `Usage Plans & API Keys`, `Stage Variables`, `Canary Release`, `Cache-Control: max-age=0`, `OIDC/JWT low-cost API`.
- **Common Distractor Traps**: 
  - ❌ *Wrong*: Enabling CORS in the API Gateway console automatically fixes CORS errors for a `LAMBDA_PROXY` integration → ✅ *Why*: Console CORS setup only configures the `OPTIONS` mock preflight; the Lambda function itself must return CORS headers in its response payload.
  - ❌ *Wrong*: Choosing HTTP API when the requirement asks for API keys, per-client throttling usage plans, or response caching → ✅ *Why*: HTTP APIs do not support API keys, usage plans, or response caching—always choose **REST API** for those features.
  - ❌ *Wrong*: Increasing API Gateway integration timeout to 60 seconds to support a long-running Lambda function → ✅ *Why*: 29 seconds is a hard limit; offload long tasks asynchronously using [[Amazon-SQS]] or [[AWS-Step-Functions]].

---

## 🎴 4. Spaced Repetition Flashcards #flashcards/aws/api-gateway

What is the hard maximum integration timeout for Amazon API Gateway, and how do you handle backend tasks that exceed it? :: 29 seconds (hard limit). Offload long-running tasks asynchronously (e.g., return `202 Accepted` and process via SQS, SNS, or Step Functions).
In API Gateway with `LAMBDA_PROXY` integration, where must CORS headers be returned for successful requests? :: Inside the Lambda function's response object (`headers`), because API Gateway's CORS configuration only handles the `OPTIONS` preflight method.
When should you choose an API Gateway REST API over an HTTP API? :: When you need API keys, usage plans, response caching, request validation, AWS WAF integration, or VTL request/response payload transformations.
What is the default TTL for API Gateway stage caching, and how can an authorized client bypass the cache? :: Default TTL is 300 seconds (range: 0–3,600s); clients can bypass it by sending the `Cache-Control: max-age=0` HTTP header.
How do you route a small percentage of live API traffic to a new Lambda deployment in API Gateway for testing? :: Configure a Canary release deployment on the API stage (or combine stage variables with weighted Lambda aliases).
Which API Gateway authorizer should you choose for internal AWS microservices calling an API using IAM roles? :: IAM Authorization (which authenticates requests using AWS Signature Version 4 / SigV4).

---

## 🛠️ 5. Practical Lab Log

- [ ] **CLI / SDK Command**: `aws apigateway get-rest-apis && aws apigateway test-invoke-method --rest-api-id <api-id> --resource-id <res-id> --http-method GET`
- [ ] **Lab Goal**: Deploy a REST API with `LAMBDA_PROXY` integration, enable stage caching (300s TTL), configure a Cognito User Pool authorizer, and verify `Cache-Control: max-age=0` invalidation behavior.

---

## 📝 6. Summary
Amazon API Gateway is an essential serverless edge service for exposing backend workloads securely. Choose **HTTP APIs** when you require a lightweight, low-latency, and cost-effective proxy leveraging native OIDC/JWT authorizers without enterprise management overhead. Choose **REST APIs** when your architecture demands API keys, usage plans for throttling, response caching, request validation, WAF security integration, or complex payload transformations via VTL. Always design around the strict **29-second integration timeout** by decoupling long-running requests into asynchronous message pipelines.