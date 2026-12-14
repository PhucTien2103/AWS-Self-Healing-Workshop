---
title: "Plan & Deploy 27 AWS Resources"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

#### 1. Generate and review the saved Terraform plan (`M-03`)

Create a saved execution plan for review before applying changes to AWS:

```powershell
terraform -chdir=terraform plan -out="deployment-lab.tfplan"
```

Verify the execution plan across each service layer—including the `$10.00` monthly AWS Budget, 8 CloudWatch Metric Alarms, both Lambda functions (`demo` with its intentional `REQUIRED_BUKET` typo and `orchestrator`), and the encrypted SQS Dead-Letter Queues—ending with `Plan: 27 to add, 0 to change, 0 to destroy.` and no secret values in outputs:

![Terraform Plan — Data Sources & Monthly AWS Budget](/images/5-workshop/H-PLAN-02_plan-budget-init.png)

![Terraform Plan — CloudWatch Metric Alarms](/images/5-workshop/H-PLAN-03_plan-alarms.png)

![Terraform Plan — Demo and Orchestrator Lambda Functions](/images/5-workshop/H-PLAN-04_plan-lambdas.png)

![Terraform Plan — Encrypted SQS DLQ & 27-Resource Summary](/images/5-workshop/H-PLAN-05_plan-sqs-summary.png)

![Saved Terraform Plan Summary (27 to add)](/images/5-workshop/H-PLAN-01_M-03_terraform-plan.png)

---

#### 2. Apply all 27 serverless resources (`H-APPLY-01`)

Apply the reviewed plan:

```powershell
terraform -chdir=terraform apply "deployment-lab.tfplan"
```

| Group | Deployed Resources |
|---|---|
| Compute & IAM | 2 Python 3.12 Lambdas (`demo`, `orchestrator`), 2 IAM roles/policies, async invoke config (2 retries, 3600s), EventBridge invoke permission |
| Monitoring & Cost | 2 CloudWatch Log Groups (7-day retention), 8 CloudWatch Metric Alarms, 1 SNS Topic + Email subscription, 1 Monthly AWS Budget (`$10`) |
| Events & Queues | 1 EventBridge Rule + Target, 2 encrypted SQS queues (`eventbridge-dlq`, `async-failure-dlq`, `prevent_destroy = true`), SQS queue policy |
| Coordination | 1 DynamoDB on-demand table (`aws-self-healing-agent-incident-coordination`, SSE, TTL, `prevent_destroy = true`) |

Confirm the terminal provisions all 27 resources cleanly and prints `Apply complete! Resources: 27 added, 0 changed, 0 destroyed.`:

![Terraform Apply — Provisioning 27 Serverless Resources (Account IDs Redacted)](/images/5-workshop/H-APPLY-02_apply-creating.png)

![Terraform Apply Complete — 27 Resources Added (Account IDs Redacted)](/images/5-workshop/H-APPLY-01_terraform-apply.png)

---

#### 3. Confirm SNS alerts and verify resources in AWS Console (`M-03`, `M-04`, `M-19`)

1. Open your operations email inbox, locate **AWS Notification - Subscription Confirmation**, and click **Confirm subscription** until you see `Subscription confirmed!`:

![SNS Email Subscription Confirmed](/images/5-workshop/H-LIVE-19_M-19_sns-confirmed.png)

2. Open **AWS Console → Lambda → Functions (`us-east-1`)** and verify both Python 3.12 functions (`aws-self-healing-agent-demo` and `aws-self-healing-agent-orchestrator`) are deployed and active:

![AWS Lambda Console Showing Both Deployed Python 3.12 Functions](/images/5-workshop/H-LIVE-04_M-04_aws-console-lambdas.png)

3. Open **AWS Console → IAM → Roles** and confirm both least-privilege Lambda execution roles (`aws-self-healing-agent-demo-role` and `aws-self-healing-agent-orchestrator-role`) exist with `AWS Service: lambda` as trusted entity:

![AWS IAM Console Showing Demo and Orchestrator Execution Roles](/images/5-workshop/H-LIVE-03_M-03_aws-console-iam-roles.png)
