---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8: GitHub Security Guardrails, SSM Secrets & IAM Setup (23/11/2026 – 27/11/2026)

### Week 8 Objectives

- Set up an isolated GitHub test repository with strict branch protection on the base branch.
- Provision a least-privilege fine-grained GitHub Personal Access Token and store it encrypted in SSM Parameter Store.
- Configure a dedicated IAM deployment user and local Terraform variable files.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Prepare isolated GitHub test repository for live PR verification<br>- Enable branch protection rules on main (require Pull Request + 1 approving review) | 23/11/2026 | 23/11/2026 | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches |
| 3 | - Create fine-grained GitHub PAT scoped strictly to the single test repository:<br>&emsp; + Contents (Read and write)<br>&emsp; + Pull requests (Read and write)<br>&emsp; + Metadata (Read-only) | 24/11/2026 | 24/11/2026 | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens |
| 4 | - Create dedicated IAM deployer user in AWS and verify CLI authentication in us-east-1<br>- Review least-privilege IAM policies for Demo and Orchestrator Lambda roles | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html |
| 5 | - Provision encrypted SSM Parameter Store SecureString for the GitHub token<br>- Verify AWS SSM reserved naming rules and test parameter metadata retrieval | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html |
| 6 | - Prepare local bootstrap and application Terraform variable files (excluded from Git)<br>- Perform pre-deployment security checklist review | 27/11/2026 | 27/11/2026 | https://developer.hashicorp.com/terraform/language/values/variables |

### Week 8 Achievements

- Established strict GitHub and AWS secret-management guardrails with zero hardcoded credentials.
- Verified all pre-deployment security prerequisites ready for live Terraform provisioning.

### References

- [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Fine-Grained PATs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [AWS SSM Parameter Store Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html)
