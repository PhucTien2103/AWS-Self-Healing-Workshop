---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4: Event-Driven Serverless (Lambda, EventBridge, DynamoDB, SQS) (`26/10/2026 – 30/10/2026`)

### Week 4 Objectives

- Develop Python 3.12 AWS Lambda functions using `boto3` with scoped IAM execution roles.
- Route CloudWatch Alarm state-change events via Amazon EventBridge rules to asynchronous Lambda targets.
- Design idempotent coordination using DynamoDB conditional expressions and isolate failures with SQS Dead-Letter Queues.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Build and test Python 3.12 Lambda functions locally and inspect execution logs in CloudWatch. | 26/10/2026 | 26/10/2026 | [AWS Lambda Python Guide](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) |
| Day 2 | Create an EventBridge rule matching `aws.cloudwatch` Alarm State Change (`ALARM`) events. | 27/10/2026 | 27/10/2026 | [Amazon EventBridge Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Day 3 | Configure Lambda asynchronous invocation retries (`maximum_retry_attempts = 2`) and SQS on-failure destination. | 28/10/2026 | 28/10/2026 | [Lambda Async Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html) |
| Day 4 | Design a DynamoDB On-Demand (`PAY_PER_REQUEST`) table with TTL and conditional lease writes (`attribute_not_exists`). | 29/10/2026 | 29/10/2026 | [DynamoDB Conditional Writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) |
| Day 5 | Study Amazon Bedrock `converse` API request/response formats and structured JSON output prompting. | 30/10/2026 | 30/10/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |

### Week 4 Achievements

- Verified event-driven Alarm → EventBridge → Lambda → SQS DLQ mechanics.
- Established the serverless building blocks for the upcoming AWS Self-Healing Agent project.

### References

- [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
