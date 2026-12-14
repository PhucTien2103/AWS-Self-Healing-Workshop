---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Bilingual Workshop Documentation, Clean-Up & Pre-Deadline Submission (14/12/2026 – 19/12/2026)

### Week 11 Objectives

- Finalize and publish the bilingual (EN/VI) Hugo Workshop documentation site via GitHub Actions ahead of the **20/12/2026** submission deadline.
- Complete the AWS Well-Architected 5 Pillars alignment, AWS Pricing Calculator breakdown, and sanitized AWS Console/Terraform screenshots.
- Execute safe Terraform resource clean-up (`27 destroyed`), verify zero remaining billable resources, and submit the Workshop link on FCAJ Portal.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Finalize bilingual Hugo Workshop site (`fcj-workshop`) and GitHub Actions deployment<br>- Complete full Terraform `plan`, `apply`, and `destroy` screenshot walkthrough with 12-digit Account IDs redacted<br>- Execute safe Terraform clean-up and confirm zero active billable resources across Lambda, DynamoDB, SQS, and S3 | 14/12/2026 | 14/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |
| 3 | - Cross-check consistency across Proposal, Architecture XML, 3 Blogs, 3 Events, and Cost tables<br>- Verify all external documentation links, embedded Demo video, and bilingual formatting | 14/12/2026 | 14/12/2026 | https://github.com/thienluhoan/fcj-workshop-template |
| 4 | - Submit personal hosted Workshop link (`GitHub Pages`) on FCAJ Portal ahead of the 20/12/2026 deadline<br>- Coordinate with the team leader on the group submission (`summary.md` and `my_aws_architecture.xml`) | 14/12/2026 | Planned (before 20/12/2026) | https://hcm-portal.awsfcaj.com/ |
| 5 | - Verify AWS Billing & Cost Explorer after clean-up to confirm $0.00 ongoing charges<br>- Audit temporary IAM access keys and GitHub test tokens | 16/12/2026 | Planned (before 20/12/2026) | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| 6 | - Final pre-deadline check of live GitHub Pages site rendering and submission status on FCAJ Portal | 18/12/2026 | Planned (before 20/12/2026) | https://docs.github.com/en/pages |

### Week 11 Achievements (as of 14/12/2026)

- Published the complete bilingual Workshop site with sanitized AWS Console/Terraform screenshots, cost breakdown, and embedded Demo video.
- Completed safe AWS resource decommissioning (`27/27 resources destroyed`) with `$0.00` observed AWS spend.
- Ready for final Workshop submission ahead of the **20/12/2026** deadline.

### References

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
