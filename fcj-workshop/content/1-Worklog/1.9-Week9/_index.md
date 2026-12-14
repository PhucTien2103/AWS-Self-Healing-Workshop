---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Week 9: Live AWS Deployment & AWS re:Invent Watch & Build Party (30/11/2026 – 05/12/2026)

### Week 9 Objectives

- Bootstrap the versioned, encrypted S3 remote state bucket and connect Terraform S3 backend.
- Review and apply the Terraform execution plan to provision all 27 serverless AWS resources in us-east-1.
- Attend AWS re:Invent 2026 Watch & Build Party and practice AI-SDLC with Kiro.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Bootstrap Terraform remote state bucket on Amazon S3 (6 security resources)<br>- Verify Versioning, AES256 encryption, Public Access Block, and TLS-only policy in AWS Console | 30/11/2026 | 30/11/2026 | https://developer.hashicorp.com/terraform/cli/commands/init |
| 3 | - Initialize application Terraform root against S3 backend with native lockfile<br>- Generate and review saved Terraform execution plan (27 resources to add) | 01/12/2026 | 01/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/plan |
| 4 | - Apply reviewed Terraform plan to provision all 27 serverless resources in us-east-1<br>- Confirm Amazon SNS operations alert email subscription | 02/12/2026 | 02/12/2026 | https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html |
| 5 | - Verify deployed resources directly in AWS Management Console:<br>&emsp; + Lambda Functions and IAM Roles<br>&emsp; + DynamoDB Table, SQS Queues, and EventBridge Rule<br>&emsp; + 8 CloudWatch Alarms, Log Groups, and AWS Budgets | 03/12/2026 | 04/12/2026 | https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html |
| 7 | - Attend Event #2: AWS re:Invent 2026 Watch & Build Party (Bitexco 26F)<br>- Participate in the 90-minute Fullstack Mini-Hackathon using Kiro and AI-SDLC | 05/12/2026 | 05/12/2026 | [Event #2 — AWS re:Invent Watch & Build Party](/4-eventparticipated/4.2-event2/) |

### Week 9 Achievements

- Deployed all 6 bootstrap and 27 core serverless resources cleanly in us-east-1 with $0.00 spend.
- Completed Event #2 and gained hands-on AI-SDLC prototyping experience with Kiro.

### References

- [Terraform Plan & Apply Reference](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Amazon SNS Email Notifications](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AWS Management Console Getting Started](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html)
