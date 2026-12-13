---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2: Amazon VPC, EC2 & Application Load Balancer (12/10/2026 – 16/10/2026)

### Week 2 Objectives

- Design a Multi-AZ Amazon VPC with public/private subnets, Route Tables, and Internet Gateway.
- Understand stateful Security Groups versus stateless Network ACLs.
- Deploy EC2 instances behind an Application Load Balancer and practice outside-in HTTP 502/504 diagnosis.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Learn Amazon VPC networking fundamentals:<br>&emsp; + CIDR blocks and subnetting<br>&emsp; + Public vs. Private Subnets<br>&emsp; + Route Tables and Internet Gateway | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/ |
| 3 | - Learn AWS network security controls:<br>&emsp; + Stateful Security Groups<br>&emsp; + Stateless Network ACLs and ephemeral ports<br>- Practice creating a 2-AZ custom VPC | 13/10/2026 | 13/10/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html |
| 4 | - Learn Amazon EC2 basics (Instance types, AMI, EBS) and AWS Systems Manager<br>- Practice:<br>&emsp; + Launch an EC2 web server<br>&emsp; + Connect securely via SSM Session Manager without public SSH | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html |
| 5 | - Learn Application Load Balancer, Target Groups, and Health Checks<br>- Practice:<br>&emsp; + Configure ALB routing to EC2 target<br>&emsp; + Simulate and diagnose HTTP 502 and 504 failures | 15/10/2026 | 15/10/2026 | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html |
| 6 | - Review ALB CloudWatch metrics (ELB 5XX vs. Target 5XX)<br>- Clean up EC2 and ALB lab resources to avoid charges | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html |

### Week 2 Achievements

- Built and verified a Multi-AZ VPC + EC2 + ALB lab environment using SSM Session Manager.
- Mastered outside-in troubleshooting for HTTP 502 Bad Gateway and HTTP 504 Gateway Timeout.

### References

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [Troubleshoot Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
