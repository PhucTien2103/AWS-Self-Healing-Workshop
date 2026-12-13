---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3: Amazon S3 Security & CloudWatch Observability (`19/10/2026 – 23/10/2026`)

### Week 3 Objectives

- Master Amazon S3 bucket hardening: Versioning, SSE-S3 (AES256), Public Access Block, and TLS-only bucket policies.
- Configure Amazon CloudWatch Logs retention policies, Metric Alarms, and SNS email notifications.
- Practice AWS Systems Manager Parameter Store (`SecureString`) for encrypted secret retrieval.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Create S3 buckets with Versioning, AES256 encryption, and all 4 Public Access Block settings enabled. | 19/10/2026 | 19/10/2026 | [Amazon S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) |
| Day 2 | Author and verify a bucket policy enforcing `aws:SecureTransport = true` (TLS-only). | 20/10/2026 | 20/10/2026 | [S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| Day 3 | Explore CloudWatch Log Groups, structured JSON logging, retention policies (7 days), and `FilterLogEvents`. | 21/10/2026 | 21/10/2026 | [CloudWatch Logs Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |
| Day 4 | Create CloudWatch Metric Alarms wired to an Amazon SNS email topic and confirm email subscriptions. | 22/10/2026 | 22/10/2026 | [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| Day 5 | Test SSM Parameter Store `SecureString` parameters and learn AWS reserved naming prefixes (`/aws`, `/ssm`). | 23/10/2026 | 23/10/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |

### Week 3 Achievements

- Mastered S3 security controls later applied directly to our Terraform remote state bucket.
- Verified end-to-end CloudWatch Alarm → SNS email delivery and SSM `SecureString` retrieval.

### References

- [Amazon S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
