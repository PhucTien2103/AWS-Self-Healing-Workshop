---
title: "Blog 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AI Gateway and Fallback Mechanisms with Amazon Bedrock — Token Control and Throttling Mitigation

- **Community:** [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- **Author (Facebook Account):** Nguyen Huynh Tu
- **Facebook Post Link:** [View original post on AWS Study Group](https://www.facebook.com/share/p/1J6CsTP9JP/)

---

### Overview
When integrating generative AI into an application, calling Amazon Bedrock directly from the backend is the simplest starting point. However, as multiple applications and users share model capacity, direct integration quickly exposes challenges: quota exhaustion, throttling, opaque token spend, fragmented retry logic, and single-provider lock-in.

A more resilient approach places a centralized **AI Gateway** (deployed on **Amazon ECS** or **Amazon EC2**) between client applications and AI providers—enforcing policies, shaping traffic, routing primary requests to Amazon Bedrock, and failing over cleanly when the primary route degrades.

![AI Gateway Reference Architecture with Amazon Bedrock Fallback](/images/3-blogs/blog3-ai-gateway-bedrock.png)

---

### Why Avoid Calling Amazon Bedrock Directly at Scale?

#### 1. Fragmented Integration Logic
- When every backend calls Bedrock independently, each service must re-implement authentication, retries, timeouts, rate limiting, model selection, and audit logging.
- Switching models or adding a secondary provider forces coordinated code changes across multiple services.
- An **AI Gateway** consolidates these cross-cutting concerns behind one unified API so client applications remain decoupled from underlying providers.

#### 2. Proactive Throttling and Service Quota Control
- Amazon Bedrock enforces per-model quotas on requests per minute and tokens per minute; sudden traffic bursts can trigger `ThrottlingException`.
- The Gateway mitigates throttling proactively through:
  - Per-user and per-application rate limiting.
  - Concurrency caps and request queueing during peaks.
  - Bounded retries with exponential backoff.
  - Input and output token limits.
  - Automatic request rejection once budgets are exceeded.

#### 3. Token-Level Cost Governance
- In AI systems, request counts alone do not accurately reflect cost—a short prompt and a request containing a long conversation history can consume vastly different token volumes.
- The Gateway can track:
  - Input token counts.
  - Output token counts.
  - Selected model ID.
  - User or application initiating the request.
  - Total daily or monthly token budgets.
- For example, organizations can enforce tiered policies:
  - Sandbox/testing applications: low token limits.
  - Production workloads: dedicated quotas.
  - Simple tasks: economical models.
  - Complex tasks: frontier models.

---

### How the Fallback Mechanism Works
With **Amazon Bedrock** as the primary route, transient errors, timeouts, sustained throttling, or regional model unavailability trigger controlled failover to a third-party AI provider:
1. Client sends a request to the AI Gateway.
2. Gateway authenticates the caller and validates quota/token budgets.
3. Gateway forwards the request to Amazon Bedrock.
4. On success, Gateway returns the response to the client.
5. On recoverable errors, Gateway executes bounded retries.
6. If failures persist, Gateway routes the request to a fallback third-party AI provider.
7. Gateway normalizes the response payload via an adapter before returning it to the client.

**Important distinction:** Fallback should not be triggered for every error type. Transient issues such as timeouts, network errors, or temporary throttling can be retried or routed to a fallback provider. In contrast, malformed requests, non-existent model IDs, or unauthorized requests must be handled directly rather than blindly failed over.

---

### Circuit Breaker Protection Against Retry Storms
When Bedrock experiences sustained errors, continuing to hammer the primary route increases latency and system pressure.

A **Circuit Breaker** typically operates in three states:
- **Closed:** Bedrock operates normally.
- **Open:** Sustained failures detected; Gateway temporarily routes traffic directly to the fallback provider.
- **Half-Open:** Gateway sends limited probe requests to verify whether Bedrock has recovered.

This mechanism mitigates *retry storms* and improves response times during primary route degradation. However, Bedrock models and third-party models can differ in output quality, context windows, token accounting, and API schemas. Therefore, the Gateway typically includes an **adapter layer** to normalize requests and responses into a unified format.

Fallback improves availability, but it does not guarantee that two different models will produce identical outputs.

---

### Protecting Credentials with AWS Secrets Manager
When calling a third-party AI provider, the Gateway typically requires an API key. This key must never be hardcoded in source code, Docker images, or Git-tracked configuration files.

**AWS Secrets Manager** can centrally store and manage sensitive credentials such as:
- Fallback provider API keys.
- Custom provider endpoints.
- Sensitive security configuration values.
- Secrets supporting automated credential rotation.

A Gateway running on ECS can use an **IAM Task Role** to read secrets, while an EC2 deployment can use an **IAM Instance Profile**. Authentication can be cleanly separated into two paths:
- **Amazon Bedrock:** `Gateway → IAM Role → Bedrock`
- **Third-Party Provider:** `Gateway → Secrets Manager → API Key → Provider`

---

### End-to-End Observability with Amazon CloudWatch
The AI Gateway can emit structured logs and metrics to **Amazon CloudWatch** to monitor overall system health.

Each request log entry can include:
- Request ID.
- Provider used.
- Selected model.
- Response latency.
- Input and output token counts.
- Success or failure status.
- Fallback trigger reason.
- Retry count.

Key operational metrics include:
- Request success rate.
- Throttling rate.
- Fallback rate.
- Average and p95 latency.
- Total token consumption.
- Requests rejected due to quota exhaustion.
- Error counts from Bedrock or fallback providers.

---

### When Should You Adopt an AI Gateway?
An AI Gateway is particularly well-suited when:
- Multiple applications share AI capabilities.
- Organizations need centralized quota and cost management.
- Systems require multi-provider fallback resilience.
- Teams need to switch models without modifying client applications.
- Token usage must be tracked by user, department, or application.
- Data governance and audit logging are required.
- Applications need a single unified API across multiple AI providers.

Conversely, for a small application or low-traffic prototype, calling Amazon Bedrock directly remains simpler and more practical. An AI Gateway delivers clear value once the system grows to require scale, cost governance, security isolation, and high availability.

---

### Conclusion
An AI Gateway is far more than a simple proxy forwarding requests to Amazon Bedrock. It serves as a centralized control plane enabling organizations to manage traffic, quotas, tokens, costs, security, and multi-provider routing.

In this architecture, Amazon Bedrock serves as the primary route, a third-party provider acts as the controlled fallback, AWS Secrets Manager protects sensitive API keys, and Amazon CloudWatch delivers end-to-end observability.

This approach prevents tight coupling to a single model or provider. Before deploying to production, however, organizations should carefully evaluate cost, cross-model output quality, data privacy requirements, and compliance policies when using third-party providers.

---

### References
- [AWS — Quotas for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [AWS — How Amazon Bedrock Counts Tokens](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html)
- [AWS — Optimize Your Applications for Scale and Reliability on Amazon Bedrock](https://aws.amazon.com/vi/blogs/machine-learning/optimize-your-applications-for-scale-and-reliability-on-amazon-bedrock/)
- [AWS — Improve Operational Visibility for Inference Workloads on Amazon Bedrock](https://aws.amazon.com/vi/blogs/machine-learning/improve-operational-visibility-for-inference-workloads-on-amazon-bedrock-with-new-cloudwatch-metrics-for-ttft-and-estimated-quota-consumption/)
- [AWS — AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS — Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
