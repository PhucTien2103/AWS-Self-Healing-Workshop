---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Week 10: Live Amazon Bedrock PR Verification, Demo Video & CloudOps Event (`07/12/2026 – 12/12/2026`)

### Week 10 Objectives

- Diagnose Bedrock on-demand quotas via AWS Service Quotas and verify live `amazon.nova-lite-v1:0` Converse execution.
- Verify full 8-stage end-to-end remediation (`Demo Lambda` → `Alarm` → `EventBridge` → `Bedrock` → `GitHub PR #2 / #3`).
- Record the live end-to-end Demo video and attend Event #3: **Cloud Mastery x FCAJ (CloudOps)** on December 12.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Trigger synthetic `Demo Lambda` `KeyError` and verify CloudWatch Alarm, EventBridge, SQS DLQ, and SNS alert flow. | 07/12/2026 | 07/12/2026 | [AWS Lambda Error Handling](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html) |
| Day 2 | Audit Bedrock on-demand quotas across lab accounts via `aws service-quotas` and verify `amazon.nova-lite-v1:0` live access. | 09/12/2026 | 09/12/2026 | [Amazon Bedrock Quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html) |
| Day 3 | Deploy identical 27-resource Terraform stack to the Bedrock-enabled account and execute live `MODEL_MODE = bedrock` run (`11.5s`, PR #2). | 10/12/2026 | 10/12/2026 | [Amazon Bedrock Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html) |
| Day 4 | Attend **Cloud Mastery x FCAJ (CloudOps)** at Bitexco 26F (Shift-Left Security, Autonomous CloudOps, Transit Gateway, ARC Zonal Shift). | 12/12/2026 | 12/12/2026 | [Event 3 Report](/4-eventparticipated/4.3-event3/) |
| Day 5 | Record the live unedited Demo video (triggering Alarm → live Bedrock log → PR #3 + `Review required`) and publish on YouTube. | 12/12/2026 | 12/12/2026 | [Live Demo Video](https://youtu.be/ckeLggEkzhs) |

### Week 10 Achievements

- Proved 100% live Amazon Bedrock (`amazon.nova-lite-v1:0`) remediation opening GitHub PR #2 and PR #3 (`+1 -1` diff, `Review required`).
- Published verified live Demo video (`https://youtu.be/ckeLggEkzhs`) and completed Event #3 at Bitexco 26F.

### References

- [Quotas for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [Amazon Bedrock Model IDs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html)
- [Live End-to-End Demo Video](https://youtu.be/ckeLggEkzhs)
