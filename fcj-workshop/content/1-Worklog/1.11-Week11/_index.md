---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11: Bilingual Hugo Workshop, Well-Architected Audit & AWS Clean-up (`14/12/2026 – 18/12/2026`)

### Week 11 Objectives

- Build and deploy the bilingual (`EN / VI`) Hugo Workshop site via GitHub Actions following `thienluhoan/fcj-workshop-template`.
- Embed all 29 redacted AWS Console/GitHub screenshots, 5 Well-Architected Pillars table, AWS Pricing Calculator cost breakdown, and YouTube Demo.
- Execute safe Terraform clean-up across both AWS test accounts and verify `0` remaining billable resources.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Scaffold `fcj-workshop/` with `hugo-theme-learn` (`themeVariant = workshop`), configure GitHub Actions (`gh-pages`), and verify `canonifyURLs`. | 14/12/2026 | 14/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/) |
| Day 2 | Redact all 12-digit AWS Account IDs across 29 screenshots, organize sections `5.1`–`5.6` with balanced sub-pages (`5.3.1–5.3.2`, `5.4.1–5.4.2`). | 15/12/2026 | 15/12/2026 | [FCJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template) |
| Day 3 | Add 8-section Proposal, 5 Well-Architected Pillars table (`5.1`), 4-layer AI guardrail breakdown (`5.5`), and AWS Pricing Calculator cost table (`5.6`). | 16/12/2026 | 16/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Day 4 | Update root `summary.md` to exact 5-section no-image FCAJ submission format paired with `my_aws_architecture.xml`. | 17/12/2026 | 17/12/2026 | [FCAJ Submission Guide](https://hcm-rules.awsfcaj.com/internship) |
| Day 5 | Execute Terraform clean-up (27 resources + SSM + S3 state) on both AWS accounts, restore `prevent_destroy = true`, and verify `0` leftover resources. | 18/12/2026 | 18/12/2026 | [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy) |

### Week 11 Achievements

- Published the complete bilingual team Workshop site with 0 broken links and embedded YouTube Demo.
- Verified `0` remaining AWS resources across both test accounts while preserving GitHub PR #2/#3 for grading.

### References

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [FCJ Workshop Template Repository](https://github.com/thienluhoan/fcj-workshop-template)
- [Terraform Destroy Documentation](https://developer.hashicorp.com/terraform/cli/commands/destroy)
