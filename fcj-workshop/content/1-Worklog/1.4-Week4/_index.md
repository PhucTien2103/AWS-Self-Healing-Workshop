---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4: Event-Driven Serverless & Amazon Bedrock Foundations (26/10/2026 – 30/10/2026)

### Week 4 Objectives

- Build Python 3.12 AWS Lambda functions with least-privilege IAM execution roles.
- Connect CloudWatch Alarms to Lambda asynchronously through Amazon EventBridge and SQS Dead-Letter Queues.
- Study DynamoDB conditional writes and Amazon Bedrock Converse API for structured JSON responses.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Learn AWS Lambda execution model, IAM roles, timeouts, and environment variables<br>- Practice writing and invoking a Python 3.12 Lambda function | 26/10/2026 | 26/10/2026 | https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html |
| 3 | - Learn Amazon EventBridge event patterns and targets<br>- Practice routing CloudWatch Alarm state-change events to Lambda | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html |
| 4 | - Learn Lambda asynchronous retries and Amazon SQS Dead-Letter Queues<br>- Practice separating EventBridge delivery failures from Lambda execution failures | 28/10/2026 | 28/10/2026 | https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html |
| 5 | - Learn Amazon DynamoDB On-Demand billing, TTL, and conditional writes<br>- Practice implementing an idempotency lease pattern to prevent duplicate runs | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html |
| 6 | - Learn Amazon Bedrock model invocation via Converse API<br>- Study prompt design for structured JSON outputs and token cost estimation | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html |

### Week 4 Achievements

- Built hands-on familiarity with event-driven serverless patterns across Lambda, EventBridge, SQS, and DynamoDB.
- Prepared technical readiness for integrating Amazon Bedrock into an automated CloudOps workflow.

### References

- [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
