---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Week 7: Core Orchestrator Tests & AWS Student Community Day 2026 (`16/11/2026 – 21/11/2026`)

### Week 7 Objectives

- Review all 13 Python modules in `lambda/orchestrator/` and run the full 225-test `pytest` suite.
- Build deterministic Lambda ZIP packages (`demo_lambda.zip`, `orchestrator_lambda.zip`) and record SHA-256 hashes.
- Attend Event #1: **AWS Student Community Day Vietnam 2026** on November 21 at Bitexco 26F.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Day 1 | Inspect `lambda/orchestrator/` modules: `redaction.py`, `prompt.py`, `response_validation.py`, and `patch_validation.py`. | 16/11/2026 | 16/11/2026 | [Python unittest / pytest](https://docs.pytest.org/en/stable/) |
| Day 2 | Run `pytest` across all 19 test modules (`225/225 passed`) and verify `terraform fmt -check` & `validate`. | 17/11/2026 | 17/11/2026 | [Terraform Validate](https://developer.hashicorp.com/terraform/cli/commands/validate) |
| Day 3 | Run `scripts/build_lambda_packages.py` to generate deterministic Lambda ZIPs and verify SHA-256 checksums. | 18/11/2026 | 18/11/2026 | [AWS Lambda Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html) |
| Day 4 | Review the team deployment handoff runbooks (`docs/team-deployment-handoff/`) and prepare evidence checklist. | 19/11/2026 | 19/11/2026 | [AWS Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html) |
| Day 5 | Attend **AWS Student Community Day Vietnam 2026** at Bitexco 26F (enterprise cloud security talks & builder sessions). | 21/11/2026 | 21/11/2026 | [Event 1 Report](/4-eventparticipated/4.1-event1/) |

### Week 7 Achievements

- Verified 225/225 offline unit/contract tests and collected Milestone 1 offline evidence (`H-OFF-01`, `H-OFF-02`, `H-PKG-01`).
- Completed Event #1 attendance and collected check-in proof at Bitexco 26F.

### References

- [pytest Official Documentation](https://docs.pytest.org/en/stable/)
- [AWS Lambda Python Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform Validate CLI Reference](https://developer.hashicorp.com/terraform/cli/commands/validate)
