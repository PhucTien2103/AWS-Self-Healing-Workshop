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

Verify the full execution plan across all 27 serverless resources grouped into five logical layers below, confirming `Plan: 27 to add, 0 to change, 0 to destroy.` and zero secret values in outputs:

##### 1.1. Data Sources, Monthly AWS Budget (`$10.00`) & EventBridge Routing (Part 1–2)
- Terraform first packages both Python Lambda ZIP artifacts (`data.archive_file`), resolves the active AWS account/partition, and plans `aws_budgets_budget.monthly_cost` (`$10.00 USD` cap with `80%` actual and `100%` forecasted email alerts).
- Next, it plans `aws_cloudwatch_event_rule.demo_alarm` (matching only `aws-self-healing-agent-demo-errors` transitioning to `ALARM`) and `aws_cloudwatch_event_target.orchestrator` attached to the EventBridge Dead-Letter Queue.

![Terraform Plan 1/16 — Data Sources & Monthly AWS Budget](/images/5-workshop/H-PLAN-STEP-01.png)
![Terraform Plan 2/16 — EventBridge Alarm Rule & Target](/images/5-workshop/H-PLAN-STEP-02.png)

##### 1.2. CloudWatch Log Groups (7-Day Retention) & 8 Metric Alarms (Part 3–7)
- Plans both CloudWatch Log Groups (`/aws/lambda/aws-self-healing-agent-demo` and `/aws/lambda/aws-self-healing-agent-orchestrator`) with a strict `7-day` retention policy to prevent unbounded storage cost.
- Plans all **8 CloudWatch Metric Alarms** covering Demo errors, DynamoDB coordination throttles, EventBridge delivery/DLQ failures, Lambda destination delivery failures, Orchestrator async failures, and Orchestrator runtime errors.

![Terraform Plan 3/16 — CloudWatch Log Groups & Coordination Throttle Alarm](/images/5-workshop/H-PLAN-STEP-03.png)
![Terraform Plan 4/16 — Demo Errors & EventBridge DLQ Delivery Alarms](/images/5-workshop/H-PLAN-STEP-04.png)
![Terraform Plan 5/16 — EventBridge DLQ Messages & Failed Invocations Alarms](/images/5-workshop/H-PLAN-STEP-05.png)
![Terraform Plan 6/16 — Lambda Destination Delivery Failure Alarm](/images/5-workshop/H-PLAN-STEP-06.png)
![Terraform Plan 7/16 — Orchestrator Async Failures & Runtime Error Alarms](/images/5-workshop/H-PLAN-STEP-07.png)

##### 1.3. DynamoDB Coordination Table & Least-Privilege IAM Roles (Part 8–10)
- Plans the On-Demand (`PAY_PER_REQUEST`) DynamoDB table `aws-self-healing-agent-incident-coordination` (partition key `incident_id`, server-side encryption, TTL) to enforce atomic incident deduplication leases.
- Plans two strictly isolated IAM execution roles (`aws-self-healing-agent-demo-role` and `aws-self-healing-agent-orchestrator-role`) and their scoped inline least-privilege policies.

![Terraform Plan 8/16 — DynamoDB Incident Coordination Table](/images/5-workshop/H-PLAN-STEP-08.png)
![Terraform Plan 9/16 — Isolated IAM Execution Roles for Demo and Orchestrator](/images/5-workshop/H-PLAN-STEP-09.png)
![Terraform Plan 10/16 — Least-Privilege Inline IAM Policies](/images/5-workshop/H-PLAN-STEP-10.png)

##### 1.4. Python 3.12 Lambda Functions, Async Invoke Config & SNS Alerts (Part 11–13)
- Plans `aws_lambda_function.demo` (intentionally configured with the misspelled `REQUIRED_BUKET` environment variable to trigger a controlled `KeyError`) and `aws_lambda_function.orchestrator` (`python3.12`).
- Plans `aws_lambda_function_event_invoke_config.orchestrator` (`maximum_retry_attempts = 2`, `maximum_event_age_in_seconds = 3600`, `on_failure` destination), `aws_lambda_permission.allow_eventbridge`, and the operations SNS alert topic (`aws-self-healing-agent-operations-alerts`).

![Terraform Plan 11/16 — Demo Lambda Function (Intentional REQUIRED_BUKET Typo)](/images/5-workshop/H-PLAN-STEP-11.png)
![Terraform Plan 12/16 — Orchestrator Lambda Function Configuration](/images/5-workshop/H-PLAN-STEP-12.png)
![Terraform Plan 13/16 — Async Invoke Config, EventBridge Permission & SNS Topic](/images/5-workshop/H-PLAN-STEP-13.png)

##### 1.5. Encrypted SQS Dead-Letter Queues & Saved Plan Summary (Part 14–16)
- Plans the SNS email subscription and both SSE-SQS encrypted Dead-Letter Queues (`orchestrator-async-failure-dlq` and `orchestrator-eventbridge-dlq`, `14-day` retention) plus the scoped SQS queue policy restricting `sqs:SendMessage` to the exact EventBridge rule ARN.
- Confirms the final summary `Plan: 27 to add, 0 to change, 0 to destroy.` and saves `deployment-lab.tfplan` cleanly.

![Terraform Plan 14/16 — SNS Email Subscription & Async Failure SQS DLQ](/images/5-workshop/H-PLAN-STEP-14.png)
![Terraform Plan 15/16 — EventBridge SQS DLQ & Queue Policy](/images/5-workshop/H-PLAN-STEP-15.png)
![Terraform Plan 16/16 — 27-Resource Plan Summary & Outputs](/images/5-workshop/H-PLAN-STEP-16.png)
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

Confirm Terraform provisions all 27 serverless resources in parallel (Log Groups, IAM Roles/Policies, SQS DLQs, SNS Topic/Subscription, AWS Budget, DynamoDB, Demo & Orchestrator Lambdas, EventBridge Rule, and 8 CloudWatch Alarms), finishing cleanly with `Apply complete! Resources: 27 added, 0 changed, 0 destroyed.` and outputting all resource ARNs/names (with Account IDs redacted):

![Terraform Apply 1/2 — Provisioning 27 Serverless Resources (Account IDs Redacted)](/images/5-workshop/H-APPLY-STEP-01.png)
![Terraform Apply 2/2 — Apply Complete & Stack Outputs (Account IDs Redacted)](/images/5-workshop/H-APPLY-STEP-02.png)
![Terraform Apply Complete — 27 Resources Added (Account IDs Redacted)](/images/5-workshop/H-APPLY-01_terraform-apply.png)

---

#### 3. Confirm SNS alerts and verify resources in AWS Console (`M-03`, `M-04`, `M-19`)

1. Open your operations email inbox, locate **AWS Notification - Subscription Confirmation**, and click **Confirm subscription** until you see `Subscription confirmed!`:

![SNS Email Subscription Confirmed](/images/5-workshop/H-LIVE-19_M-19_sns-confirmed.png)

2. Open **AWS Console → Lambda → Functions (`us-east-1`)** and verify both Python 3.12 functions (`aws-self-healing-agent-demo` and `aws-self-healing-agent-orchestrator`) are deployed and active:

![AWS Lambda Console Showing Both Deployed Python 3.12 Functions](/images/5-workshop/H-LIVE-04_M-04_aws-console-lambdas.png)

3. Open **AWS Console → IAM → Roles** and confirm both least-privilege Lambda execution roles (`aws-self-healing-agent-demo-role` and `aws-self-healing-agent-orchestrator-role`) exist with `AWS Service: lambda` as trusted entity:

![AWS IAM Console Showing Demo and Orchestrator Execution Roles](/images/5-workshop/H-LIVE-03_M-03_aws-console-iam-roles.png)
