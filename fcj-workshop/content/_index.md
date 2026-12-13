---
title: "Internship Report"
date: 2026-12-13
weight: 1
chapter: false
---

# Internship Report — AWS Self-Healing Agent

### Student Information:

![Pham Phuc Tien](/images/avatar.jpg?width=220px)

- **Full Name:** Pham Phuc Tien
- **Phone Number:** 0795865240
- **Email:** [23110339@student.hcmute.edu.vn](mailto:23110339@student.hcmute.edu.vn)
- **University:** Ho Chi Minh City University of Technology and Engineering (HCMUTE)
- **Major:** Software Engineering
- **Internship Company:** Amazon Web Services Viet Nam Company Limited
- **Internship Position:** Workforce Bootcamp - First Cloud AI Journey
- **Internship Duration:** From 01/10/2026 to 01/01/2027

---

### Project Overview

**AWS Self-Healing Agent** is an event-driven serverless architecture deployed on AWS (`us-east-1`) and managed via Terraform. When a monitored Lambda function fails due to a configuration defect, the pipeline automatically collects sanitized CloudWatch Logs and allowlisted GitHub files, invokes **Amazon Bedrock (`amazon.nova-lite-v1:0`)** to synthesize a minimal fix, validates the patch against strict security guardrails, and opens a **human-reviewed GitHub Pull Request**—never auto-merging or auto-applying changes to production.

---

### Report Contents

1. [Worklog](1-worklog/)
2. [Proposal](2-proposal/)
3. [Blogs Posted](3-blogsposted/)
4. [Events Participated](4-eventparticipated/)
5. [**Workshop: AWS Self-Healing Agent**](5-workshop/) *(Full bilingual hands-on lab with live AWS, Amazon Bedrock & GitHub PR evidence)*
6. [Self-Evaluation](6-self-evaluation/)
7. [Sharing and Feedback](7-feedback/)
