---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Week 9: Live 27-Resource AWS Deployment & AWS re:Invent Watch Party (`30/11/2026 – 05/12/2026`)

### Week 9 Objectives

- Bootstrap S3 remote state bucket (6 resources) and initialize Terraform S3 backend with `use_lockfile = true`.
- Deploy all 27 serverless AWS resources in `us-east-1`, confirm SNS email subscription, and capture AWS Console screenshots.
- Attend Event #2: **AWS re:Invent 2026 Watch & Build Party — Ho Chi Minh City** on December 5.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Apply `terraform/bootstrap/` (6 S3 security resources) and resolve Windows PowerShell 5.1 argument quoting & IPv6 plugin cache. | 30/11/2026 | 30/11/2026 | [Terraform Init Options](https://developer.hashicorp.com/terraform/cli/commands/init) |
| Day 2 | Connect app root `terraform/` to S3 backend (`encrypt=true`, `use_lockfile=true`) and review saved `deployment-lab.tfplan` (`27 to add`). | 01/12/2026 | 01/12/2026 | [Terraform Plan Out](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Day 3 | Apply reviewed plan (`27 added, 0 changed, 0 destroyed`) and confirm SNS operations email subscription. | 02/12/2026 | 02/12/2026 | [Amazon SNS Subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |
| Day 4 | Inspect and capture AWS Console screenshots (Lambda, IAM Roles, S3, DynamoDB, SQS, EventBridge, CloudWatch Alarms & Logs, Budgets). | 03/12/2026 | 03/12/2026 | [AWS Management Console](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html) |
| Day 5 | Attend **AWS re:Invent 2026 Watch & Build Party** at Bitexco 26F and participate in the 90-minute Kiro AI-SDLC Mini-Hackathon. | 05/12/2026 | 05/12/2026 | [Event 2 Report](/4-eventparticipated/4.2-event2/) |

### Week 9 Achievements

- Successfully provisioned 6 bootstrap + 27 core serverless resources in `us-east-1` with `$0.00` actual spend.
- Completed Event #2 (Kiro AI-SDLC Mini-Hackathon) at Bitexco 26F.

### References

- [Terraform Plan & Apply Workflow](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Amazon SNS Email Notifications](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AWS CloudWatch Metric Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
