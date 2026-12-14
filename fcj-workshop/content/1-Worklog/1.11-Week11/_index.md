---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Bilingual Workshop Documentation, Clean-Up & Submission (14/12/2026 – 18/12/2026)

### Week 11 Objectives

- Finalize and publish the bilingual (EN/VI) Hugo Workshop documentation site via GitHub Actions.
- Complete the AWS Well-Architected 5 Pillars alignment, AWS Pricing Calculator breakdown, and sanitized AWS Console/Terraform screenshots.
- Execute safe Terraform resource clean-up (`27 destroyed`), verify zero remaining billable resources, and submit the Workshop link on FCAJ Portal.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Finalize bilingual Hugo Workshop site (`fcj-workshop`) and cross-check Proposal, 3 Blogs, 3 Events, and Cost tables<br>- Complete full Terraform `plan`, `apply`, and `destroy` screenshot walkthrough with 12-digit Account IDs redacted<br>- Execute safe Terraform clean-up and confirm zero active billable resources | 14/12/2026 | 14/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |
| 3 | - Verify AWS Billing & Cost Explorer after clean-up to confirm $0.00 ongoing charges | 15/12/2026 | 15/12/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| 4 | - Audit temporary IAM access keys and GitHub test tokens | 16/12/2026 | 16/12/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| 5 | - Review live GitHub Pages site rendering, embedded Demo video, and bilingual links | 17/12/2026 | 17/12/2026 | https://docs.github.com/en/pages |
| 6 | - Submit personal hosted Workshop link on FCAJ Portal and finalize team submission package (`summary.md`, `my_aws_architecture.xml`) | 18/12/2026 | 18/12/2026 | https://hcm-portal.awsfcaj.com/ |

### Week 11 Achievements

- Published the complete bilingual Workshop site with sanitized AWS Console/Terraform screenshots, cost breakdown, and embedded Demo video.
- Completed safe AWS resource decommissioning (`27/27 resources destroyed`) with `$0.00` observed AWS spend and submitted the completed Workshop on FCAJ Portal.

### References

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
