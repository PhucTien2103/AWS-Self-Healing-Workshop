---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Week 7: Orchestrator Modules, Automated Tests & AWS Student Community Day (16/11/2026 – 21/11/2026)

### Week 7 Objectives

- Review and verify Orchestrator Lambda security modules (log redaction, prompt separation, schema & patch validation).
- Execute the offline automated test suite and build deterministic Lambda deployment ZIP packages.
- Attend AWS Student Community Day Vietnam 2026 at Bitexco Financial Tower.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Study Orchestrator Lambda security architecture:<br>&emsp; + Secret redaction before LLM prompts and logs<br>&emsp; + System policy vs. untrusted incident data boundary | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |
| 3 | - Study response schema validation and Terraform patch allowlist guardrails<br>- Verify human-approval enforcement and duplicate-PR prevention logic | 17/11/2026 | 17/11/2026 | https://docs.pytest.org/en/stable/ |
| 4 | - Run full offline unit and contract test suite across all modules<br>- Validate Terraform syntax and formatting across bootstrap and app stacks | 18/11/2026 | 18/11/2026 | https://developer.hashicorp.com/terraform/cli/commands/validate |
| 5 | - Build deterministic Lambda deployment ZIP packages for Demo and Orchestrator functions<br>- Verify SHA-256 package checksums and deployment runbook readiness | 19/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/python-package.html |
| 7 | - Attend Event #1: AWS Student Community Day Vietnam 2026 (Bitexco 26F)<br>- Learn enterprise cloud security insights and network with university builder clubs | 21/11/2026 | 21/11/2026 | [Event #1 — AWS Student Community Day 2026](/4-eventparticipated/4.1-event1/) |

### Week 7 Achievements

- Verified 100% passing offline test suite and deterministic Lambda ZIP packages.
- Completed Event #1 attendance at AWS Student Community Day Vietnam 2026.

### References

- [pytest Official Documentation](https://docs.pytest.org/en/stable/)
- [AWS Lambda Python Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform Validate Reference](https://developer.hashicorp.com/terraform/cli/commands/validate)
