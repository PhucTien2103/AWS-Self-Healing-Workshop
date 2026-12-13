---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Bilingual Workshop Documentation, Cost Review & Clean-Up (14/12/2026 – 18/12/2026)

### Week 11 Objectives

- Build and publish the bilingual (EN/VI) Hugo Workshop documentation site via GitHub Actions.
- Complete the AWS Well-Architected 5 Pillars alignment, AWS Pricing Calculator breakdown, and sanitized AWS Console evidence.
- Execute safe Terraform resource clean-up and verify zero remaining billable resources.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Build bilingual Hugo Workshop site using the official FCJ template<br>- Configure automated GitHub Actions deployment to GitHub Pages | 14/12/2026 | 14/12/2026 | https://gohugo.io/documentation/ |
| 3 | - Write step-by-step Terraform deployment and live testing instructions<br>- Sanitize AWS Console screenshots (redacting 12-digit Account IDs) and embed Demo video | 15/12/2026 | 15/12/2026 | https://github.com/thienluhoan/fcj-workshop-template |
| 4 | - Review architecture alignment across all 5 AWS Well-Architected Pillars<br>- Finalize itemized monthly cost breakdown using AWS Pricing Calculator | 16/12/2026 | 16/12/2026 | https://calculator.aws/ |
| 5 | - Document incident recovery procedures (dual SQS DLQs, DynamoDB leases, patch guardrails)<br>- Finalize technical project summary and architecture XML package | 17/12/2026 | 17/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| 6 | - Execute Terraform clean-up checklist to remove demo AWS resources safely<br>- Confirm zero active billable resources across Lambda, DynamoDB, SQS, and S3 | 18/12/2026 | 18/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |

### Week 11 Achievements

- Published the complete bilingual Workshop documentation site with zero broken links.
- Completed safe AWS resource decommissioning with zero residual cloud costs.

### References

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
