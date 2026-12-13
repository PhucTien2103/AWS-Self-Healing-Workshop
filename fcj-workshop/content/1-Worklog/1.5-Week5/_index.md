---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5: Terraform Infrastructure-as-Code & S3 Remote State (`02/11/2026 – 06/11/2026`)

### Week 5 Objectives

- Install Terraform `>= 1.10` and learn HCL resource graphs, variables, outputs, and `terraform fmt/validate/plan`.
- Implement S3 remote state backend with native S3 lockfile (`use_lockfile = true`) and AES256 encryption.
- Apply lifecycle protections (`prevent_destroy = true`, `force_destroy = false`) to stateful resources.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Install Terraform CLI and practice basic AWS provider initialization, plan, and apply workflows. | 02/11/2026 | 02/11/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| Day 2 | Study S3 remote backend configuration with `encrypt = true` and Terraform 1.10+ native `use_lockfile = true`. | 03/11/2026 | 03/11/2026 | [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| Day 3 | Practice separating `terraform/bootstrap/` from the main application stack to avoid circular state dependencies. | 04/11/2026 | 04/11/2026 | [Terraform State Best Practices](https://developer.hashicorp.com/terraform/language/state) |
| Day 4 | Configure `.gitignore` and `.git/info/exclude` to guarantee `.tfvars`, `.tfplan`, and `.tfstate` stay out of Git. | 05/11/2026 | 05/11/2026 | [Terraform Security](https://developer.hashicorp.com/terraform/language/state/sensitive-data) |
| Day 5 | Review saved-plan workflow (`plan -out` → inspect → `apply`) and `prevent_destroy` guardrails. | 06/11/2026 | 06/11/2026 | [Terraform Lifecycle Rules](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) |

### Week 5 Achievements

- Built repeatable Terraform bootstrap and saved-plan discipline with zero secrets committed to Git.
- Prepared the IaC foundation for provisioning all 27 resources of the team's AWS Self-Healing Agent.

### References

- [Terraform S3 Backend Documentation](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform Lifecycle Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [HashiCorp AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
