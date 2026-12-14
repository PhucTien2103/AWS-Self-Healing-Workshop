---
title: "Cost & Cleanup"
date: 2026-12-12
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

#### 1. Cost estimation (AWS Pricing Calculator — `us-east-1`)

The entire stack is **100% Serverless**—there are no EC2 instances, NAT Gateways, or idle Load Balancers—so idle cost stays near `$0.00/day`. The table below summarizes the estimated monthly cost based on AWS Pricing Calculator rates in `us-east-1` for a workshop/demo workload (~250 Lambda invocations, ~50 incident triage runs, < 0.2 GB logs, and < 5 MB S3 Terraform state):

| AWS Service | Monthly Usage Assumption | Pricing / Free Tier Basis (`us-east-1`) | Estimated Cost |
|---|---|---|---|
| **AWS Lambda** | 250 invocations, 256–512 MB RAM, ~3s avg | 1M requests & 400,000 GB-s/month Free Tier | **$0.00** |
| **Amazon CloudWatch Alarms** | 8 standard metric alarms | 10 standard metric alarms/month Free Tier | **$0.00** |
| **Amazon CloudWatch Logs** | < 0.2 GB ingested & stored (7-day retention) | 5 GB ingestion & 5 GB storage Free Tier | **$0.00** |
| **Amazon EventBridge** | ~50 AWS service state-change events | AWS service events are free | **$0.00** |
| **Amazon DynamoDB** | On-Demand, < 1,000 WCU/RCU, < 1 MB storage | 25 GB storage Free Tier; pay-per-request | **$0.00** |
| **Amazon SQS** | 2 standard queues (`eventbridge-dlq`, `async-failure-dlq`) | 1M requests/month Free Tier | **$0.00** |
| **Amazon SNS** | < 50 email alerts | 1,000 email notifications/month Free Tier | **$0.00** |
| **SSM Parameter Store** | 1 Standard `SecureString` parameter | Standard parameters are free | **$0.00** |
| **Amazon S3 (Remote State)** | < 5 MB versioned state files, < 200 requests | $0.023/GB-month (Standard) | **< $0.01** |
| **Amazon Bedrock (`Nova Lite`)** | ~50 triage calls (~2K input + 1K output tokens/call) | ~$0.06 / 1M input; ~$0.24 / 1M output tokens | **< $0.02** |
| **AWS Budgets** | 1 monthly cost budget (`$10.00` threshold) | First 2 action-free budgets are free | **$0.00** |
| **Total Monthly Estimate** | **Workshop & Demo Workload** | **Pay-per-use Serverless** | **~$0.03 / month** |

#### 2. Cost optimization & budget monitoring

+ **Short log retention:** Both CloudWatch Log Groups enforce a `7-day` retention period to prevent unbounded log storage growth.
+ **On-Demand DynamoDB:** Uses `PAY_PER_REQUEST` billing mode instead of provisioned capacity so idle tables incur zero compute charges.
+ **Proactive budget alerts:** An AWS Budget (`aws-self-healing-agent-monthly-cost`) caps expected spend at `$10.00/month` and sends SNS email alerts at `80%` actual spend and `100%` forecasted spend (alerts only; Budgets do not stop services automatically).

The screenshot below confirms the live AWS Budgets console showing `$0.00` spent out of the `$10.00` monthly ceiling (`Healthy` state):

![AWS Budgets Console Showing $10.00 Monthly Budget Healthy ($0.00 Spent)](/images/5-workshop/H-COST-01_M-19_aws-console-budget.png)

---

#### 3. Clean up resources safely

{{% notice warning %}}
The DynamoDB table (`aws-self-healing-agent-incident-coordination`), both SQS queues, and the S3 state bucket have `prevent_destroy = true` (and `force_destroy = false` on S3). Keep these protections enabled until all queue messages and open PRs are checked.
{{% /notice %}}

When you finish testing and grading:
1. Disable the EventBridge rule (`aws-self-healing-agent-demo-alarm-rule`) so no new Lambda runs are triggered.
2. Check any remaining messages in both SQS queues and close or disposition test Pull Requests on GitHub.
3. Revoke the temporary fine-grained GitHub PAT and delete `/self-healing-agent/github-token` in SSM Parameter Store.
4. Remove `prevent_destroy` in a reviewed change, run `terraform -chdir=terraform destroy`, audit the full destruction plan across all 27 resources (`Plan: 0 to add, 0 to change, 27 to destroy.`), and confirm zero residual resources remain:

##### 3.1. Destruction Plan — CloudWatch Log Groups & 8 Metric Alarms (Part 1–7)
- Reviews removal of the EventBridge target, both CloudWatch Log Groups (`demo`, `orchestrator`), and all 8 CloudWatch Metric Alarms (coordination throttles, demo errors, EventBridge DLQ/failed invocations, Lambda destination failures, and Orchestrator async/runtime errors).

![Terraform Destroy 1/21 — EventBridge Target, Log Groups & Coordination Throttle Alarm](/images/5-workshop/H-DESTROY-STEP-01.png)
![Terraform Destroy 2/21 — Demo Errors & EventBridge DLQ Delivery Alarms](/images/5-workshop/H-DESTROY-STEP-02.png)
![Terraform Destroy 3/21 — EventBridge DLQ Messages Alarm](/images/5-workshop/H-DESTROY-STEP-03.png)
![Terraform Destroy 4/21 — EventBridge Failed Invocations Alarm](/images/5-workshop/H-DESTROY-STEP-04.png)
![Terraform Destroy 5/21 — Lambda Destination Delivery Failure Alarm](/images/5-workshop/H-DESTROY-STEP-05.png)
![Terraform Destroy 6/21 — Orchestrator Async Failures & Runtime Error Alarms](/images/5-workshop/H-DESTROY-STEP-06.png)
![Terraform Destroy 7/21 — Completing CloudWatch Alarms Review](/images/5-workshop/H-DESTROY-STEP-07.png)

##### 3.2. Destruction Plan — DynamoDB Table & Scoped IAM Roles/Policies (Part 8–12)
- Reviews teardown of the On-Demand DynamoDB coordination table (`aws-self-healing-agent-incident-coordination`), both isolated IAM execution roles, and the least-privilege inline JSON policies (`logs:FilterLogEvents`, `ssm:GetParameter`, `dynamodb:*Item`, `sqs:SendMessage`, and `bedrock:InvokeModel` on `amazon.nova-lite-v1:0`).

![Terraform Destroy 8/21 — DynamoDB Incident Coordination Table](/images/5-workshop/H-DESTROY-STEP-08.png)
![Terraform Destroy 9/21 — Demo Lambda IAM Role](/images/5-workshop/H-DESTROY-STEP-09.png)
![Terraform Destroy 10/21 — Orchestrator IAM Role](/images/5-workshop/H-DESTROY-STEP-10.png)
![Terraform Destroy 11/21 — Demo Lambda Inline Policy](/images/5-workshop/H-DESTROY-STEP-11.png)
![Terraform Destroy 12/21 — Orchestrator Least-Privilege Inline Policy (Bedrock, SSM, DynamoDB, SQS)](/images/5-workshop/H-DESTROY-STEP-12.png)

##### 3.3. Destruction Plan — Lambda Functions, SNS Topic & Encrypted SQS DLQs (Part 13–18)
- Reviews teardown of both Python 3.12 Lambda functions, the async invoke config, EventBridge invoke permission, the operations SNS Topic and email subscription, and both encrypted SQS Dead-Letter Queues (`orchestrator-async-failure-dlq` and `orchestrator-eventbridge-dlq`).

![Terraform Destroy 13/21 — Demo Lambda Function](/images/5-workshop/H-DESTROY-STEP-13.png)
![Terraform Destroy 14/21 — Orchestrator Lambda Function](/images/5-workshop/H-DESTROY-STEP-14.png)
![Terraform Destroy 15/21 — Async Invoke Config & EventBridge Permission](/images/5-workshop/H-DESTROY-STEP-15.png)
![Terraform Destroy 16/21 — Operations SNS Topic](/images/5-workshop/H-DESTROY-STEP-16.png)
![Terraform Destroy 17/21 — SNS Email Subscription & Async Failure SQS DLQ](/images/5-workshop/H-DESTROY-STEP-17.png)
![Terraform Destroy 18/21 — EventBridge SQS DLQ](/images/5-workshop/H-DESTROY-STEP-18.png)

##### 3.4. Execution Summary & Verified Zero-Resource Teardown (Part 19–21)
- Confirms `Plan: 0 to add, 0 to change, 27 to destroy.`, executes dependency-ordered deletion across all 27 AWS resources, and concludes with **`Destroy complete! Resources: 27 destroyed.`** (all Account IDs redacted).

![Terraform Destroy 19/21 — SQS Queue Policy & 27-Resource Destroy Summary](/images/5-workshop/H-DESTROY-STEP-19.png)
![Terraform Destroy 20/21 — Live Destruction Progress Across All Services](/images/5-workshop/H-DESTROY-STEP-20.png)
![Terraform Destroy 21/21 — Destroy Complete: 27 Resources Destroyed](/images/5-workshop/H-DESTROY-STEP-21.png)

5. Back up or retain the S3 remote state bucket (`sh-tfstate-phuctien-us-east-1-2026`) before removing `terraform/bootstrap/`.
