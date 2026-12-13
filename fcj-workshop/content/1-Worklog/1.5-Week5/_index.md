---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5: Infrastructure-as-Code with Terraform & Remote State (02/11/2026 – 06/11/2026)

### Week 5 Objectives

- Learn Terraform HCL syntax, providers, input variables, outputs, and state management.
- Configure S3 remote backend with encryption and native S3 lockfile.
- Apply safe IaC practices including saved execution plans and prevent_destroy lifecycle rules.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Install Terraform CLI and study HCL resource blocks, variables, and outputs<br>- Practice initializing the AWS provider and running fmt/validate | 02/11/2026 | 02/11/2026 | https://registry.terraform.io/providers/hashicorp/aws/latest/docs |
| 3 | - Learn Terraform remote state architecture on Amazon S3:<br>&emsp; + State encryption at rest<br>&emsp; + Native S3 lockfile concurrency control | 03/11/2026 | 03/11/2026 | https://developer.hashicorp.com/terraform/language/backend/s3 |
| 4 | - Learn bootstrap separation pattern (state bucket stack vs. application stack)<br>- Practice writing modular Terraform files for Lambda, IAM, and CloudWatch | 04/11/2026 | 04/11/2026 | https://developer.hashicorp.com/terraform/language/state |
| 5 | - Study Terraform security hygiene:<br>&emsp; + Excluding tfvars, tfplan, and tfstate from version control<br>&emsp; + Referencing SSM parameter paths instead of plaintext secrets | 05/11/2026 | 05/11/2026 | https://developer.hashicorp.com/terraform/language/values/variables |
| 6 | - Learn saved execution plan review and lifecycle prevent_destroy protections<br>- Practice full plan, apply, and clean destroy cycle in a sandbox | 06/11/2026 | 06/11/2026 | https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle |

### Week 5 Achievements

- Gained practical proficiency in Terraform HCL, S3 remote state locking, and safe deployment workflows.
- Ready to transition from foundational AWS labs into the team's capstone project.

### References

- [Terraform S3 Backend Documentation](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform Lifecycle Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [HashiCorp AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
