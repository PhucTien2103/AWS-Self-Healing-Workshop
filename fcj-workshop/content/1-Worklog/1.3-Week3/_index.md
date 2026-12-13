---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3: Amazon S3 Hardening, CloudWatch & SSM Parameter Store (19/10/2026 – 23/10/2026)

### Week 3 Objectives

- Apply Amazon S3 security best practices (Versioning, AES256 encryption, Public Access Block, TLS-only policy).
- Build monitoring pipelines with CloudWatch Logs, Metric Alarms, and Amazon SNS email alerts.
- Manage encrypted application secrets using AWS Systems Manager Parameter Store.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Learn Amazon S3 storage classes, versioning, and server-side encryption<br>- Practice creating a private S3 bucket with Versioning and AES256 enabled | 19/10/2026 | 19/10/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| 3 | - Learn S3 Bucket Policies and Block Public Access<br>- Practice enforcing HTTPS-only access using SecureTransport condition | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html |
| 4 | - Learn Amazon CloudWatch Logs:<br>&emsp; + Log Groups and Log Streams<br>&emsp; + Retention policies (7-day retention)<br>&emsp; + Querying logs with FilterLogEvents | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html |
| 5 | - Learn CloudWatch Metric Alarms and Amazon SNS<br>- Practice:<br>&emsp; + Create SNS Topic and confirm email subscription<br>&emsp; + Wire a CloudWatch Alarm to send alert emails | 22/10/2026 | 22/10/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html |
| 6 | - Learn AWS Systems Manager Parameter Store (Standard vs. SecureString)<br>- Practice storing and decrypting a test secret via AWS CLI | 23/10/2026 | 23/10/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html |

### Week 3 Achievements

- Practiced production-grade S3 bucket hardening suitable for remote state storage.
- Verified end-to-end CloudWatch Alarm alerting via SNS and encrypted secret storage in SSM.

### References

- [Amazon S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
