---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8: GitHub Security Controls, SSM SecureString & IAM Deployer (`23/11/2026 – 27/11/2026`)

### Week 8 Objectives

- Fork isolated test repo `PhucTien2103/AWS-Self-Healing` and enable `main` branch protection (PR + 1 approval required).
- Generate a least-privilege fine-grained GitHub PAT scoped strictly to 1 repo (`Contents R/W`, `Pull requests R/W`, `Metadata R`).
- Provision encrypted SSM `SecureString` parameter (`/self-healing-agent/github-token`) and dedicated `terraform-deployer` IAM user.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Fork `PhucTien2103/AWS-Self-Healing` and configure GitHub branch protection rules on `main`. | 23/11/2026 | 23/11/2026 | [GitHub Branch Protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) |
| Day 2 | Create fine-grained GitHub PAT with minimal permissions and capture `H-LIVE-16` evidence screenshots. | 24/11/2026 | 24/11/2026 | [GitHub Fine-Grained PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) |
| Day 3 | Create dedicated IAM user `terraform-deployer` and verify AWS CLI identity (`H-LIVE-01`). | 25/11/2026 | 25/11/2026 | [AWS IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| Day 4 | Resolve AWS SSM reserved `/aws` prefix restriction by storing token at `/self-healing-agent/github-token` (`SecureString`). | 26/11/2026 | 26/11/2026 | [SSM Parameter Naming](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html) |
| Day 5 | Prepare local `bootstrap.tfvars` and `terraform.tfvars` (excluded from Git) and double-check secret hygiene. | 27/11/2026 | 27/11/2026 | [Terraform Input Variables](https://developer.hashicorp.com/terraform/language/values/variables) |

### Week 8 Achievements

- Completed all Milestone 2 security prerequisites (`H-LIVE-01`, `H-LIVE-16`, `H-GH-01`).
- Resolved the AWS SSM `/aws` reserved parameter prefix issue cleanly via `terraform.tfvars`.

### References

- [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Fine-Grained Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [AWS SSM Parameter Store Creation Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html)
