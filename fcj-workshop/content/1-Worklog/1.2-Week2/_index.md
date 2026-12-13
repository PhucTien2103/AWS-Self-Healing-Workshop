---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2: AWS Networking (VPC) & EC2/ALB Fundamentals (`12/10/2026 – 16/10/2026`)

### Week 2 Objectives

- Understand Amazon VPC CIDR design, public/private subnets, Route Tables, Internet Gateways, and NAT Gateways.
- Differentiate stateful Security Groups from stateless Network ACLs (including ephemeral ports).
- Deploy an EC2 web workload behind an Application Load Balancer and inspect Target Group health checks.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Create a custom VPC with 2 public and 2 private subnets across 2 Availability Zones. | 12/10/2026 | 12/10/2026 | [Amazon VPC Guide](https://docs.aws.amazon.com/vpc/latest/userguide/) |
| Day 2 | Configure Route Tables, Internet Gateway, Security Group references, and stateless NACL rules. | 13/10/2026 | 13/10/2026 | [Security Groups & NACLs](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |
| Day 3 | Launch Amazon EC2 instances and connect securely via AWS Systems Manager Session Manager (no public SSH). | 14/10/2026 | 14/10/2026 | [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Day 4 | Attach an Application Load Balancer, configure Target Group health checks, and test HTTP 502/504 failure scenarios. | 15/10/2026 | 15/10/2026 | [ALB Troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html) |
| Day 5 | Clean up lab EC2/ALB resources and document outside-in troubleshooting notes for future blog writing. | 16/10/2026 | 16/10/2026 | [ALB CloudWatch Metrics](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html) |

### Week 2 Achievements

- Successfully deployed and troubleshot a multi-AZ VPC + ALB + EC2 topology using SSM Session Manager.
- Built a clear mental model for distinguishing ALB-generated 502/504 errors from target-generated 5xx errors.

### References

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [Troubleshoot Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
