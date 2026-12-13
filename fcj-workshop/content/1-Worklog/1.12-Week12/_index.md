---
title: "Week 12 Worklog"
date: 2026-12-13
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Week 12: Post-Deployment Audit, Technical Review & Internship Wrap-Up (21/12/2026 – 01/01/2027)

### Week 12 Objectives

- Perform final AWS billing and IAM credential audit after resource decommissioning.
- Review key architectural decisions, security guardrails, and cost optimization lessons learned.
- Complete final report verification and internship wrap-up.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | - Review AWS Billing & Cost Explorer after clean-up to confirm $0.00 ongoing charges<br>- Audit and revoke temporary IAM access keys and test tokens | 21/12/2026 | 21/12/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| 3 | - Cross-check consistency across Proposal, Architecture Diagram, Workshop steps, and Cost tables<br>- Verify all external documentation links and bilingual formatting | 23/12/2026 | 24/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| 4 | - Review and document key architectural lessons learned:<br>&emsp; + Least-privilege IAM and SSM SecureString design<br>&emsp; + DynamoDB idempotency leases and dual SQS DLQs<br>&emsp; + Python patch validation and Human-in-the-Loop PR workflow | 28/12/2026 | 29/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |
| 5 | - Conduct final end-to-end review of the hosted GitHub Pages Workshop site<br>- Verify all screenshots, embedded Demo video, and event records display cleanly | 30/12/2026 | 30/12/2026 | https://docs.github.com/en/pages |
| 6 | - Submit hosted Workshop link on FCAJ Portal<br>- Complete final internship handover and wrap-up | 01/01/2027 | 01/01/2027 | https://hcm-portal.awsfcaj.com/ |

### Week 12 Achievements

- Verified clean AWS account billing posture and revoked temporary credentials.
- Delivered a complete, well-documented bilingual FCAJ internship report and Workshop.

### References

- [AWS Cost Explorer User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
