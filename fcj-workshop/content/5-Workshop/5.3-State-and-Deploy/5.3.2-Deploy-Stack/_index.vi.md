---
title: "Kiểm duyệt Plan & Triển khai 27 tài nguyên AWS"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

#### 1. Tạo và kiểm duyệt bản kế hoạch Terraform Plan (`M-03`)

Tạo tệp kế hoạch thực thi `deployment-lab.tfplan` để kiểm duyệt trước khi áp dụng lên AWS:

```powershell
terraform -chdir=terraform plan -out="deployment-lab.tfplan"
```

Kiểm duyệt toàn bộ kế hoạch triển khai đủ 27 tài nguyên Serverless theo 5 nhóm kiến trúc dưới đây, xác nhận dòng tổng kết `Plan: 27 to add, 0 to change, 0 to destroy.` và không lộ giá trị bí mật trong phần đầu ra:

##### 1.1. Khởi tạo Data Sources, AWS Monthly Budget (`$10.00`) & EventBridge (Phần 1–2)
- Terraform đóng gói 2 tệp ZIP cho Lambda (`data.archive_file`), xác định AWS Account/Partition hiện tại và lập kế hoạch tạo `aws_budgets_budget.monthly_cost` (ngưỡng `$10.00 USD/tháng`, cảnh báo qua email tại mốc `80%` thực tế và `100%` dự báo).
- Tiếp theo là `aws_cloudwatch_event_rule.demo_alarm` (chỉ bắt đúng sự kiện alarm `aws-self-healing-agent-demo-errors` chuyển sang `ALARM`) và `aws_cloudwatch_event_target.orchestrator` gắn hàng đợi EventBridge DLQ.

![Terraform Plan 1/16 — Data Sources và AWS Monthly Budget](/images/5-workshop/H-PLAN-STEP-01.png)
![Terraform Plan 2/16 — EventBridge Alarm Rule và Target](/images/5-workshop/H-PLAN-STEP-02.png)

##### 1.2. CloudWatch Log Groups (lưu 7 ngày) & 8 Metric Alarms (Phần 3–7)
- Khai báo 2 CloudWatch Log Groups (`/aws/lambda/aws-self-healing-agent-demo` và `/aws/lambda/aws-self-healing-agent-orchestrator`) với chính sách lưu giữ `7 ngày` để tối ưu chi phí lưu trữ.
- Khai báo đủ **8 CloudWatch Metric Alarms** giám sát toàn diện: lỗi Demo Lambda, throttle bảng DynamoDB, lỗi chuyển tiếp EventBridge/DLQ, lỗi Lambda failure destination, lỗi bất đồng bộ và lỗi runtime của Orchestrator.

![Terraform Plan 3/16 — CloudWatch Log Groups và Alarm DynamoDB Throttles](/images/5-workshop/H-PLAN-STEP-03.png)
![Terraform Plan 4/16 — Alarm Demo Errors và EventBridge DLQ Delivery](/images/5-workshop/H-PLAN-STEP-04.png)
![Terraform Plan 5/16 — Alarm EventBridge DLQ Messages và Failed Invocations](/images/5-workshop/H-PLAN-STEP-05.png)
![Terraform Plan 6/16 — Alarm Lambda Destination Delivery Failures](/images/5-workshop/H-PLAN-STEP-06.png)
![Terraform Plan 7/16 — Alarm Orchestrator Async Failures và Runtime Errors](/images/5-workshop/H-PLAN-STEP-07.png)

##### 1.3. Bảng điều phối DynamoDB & Phân quyền IAM Least-Privilege (Phần 8–10)
- Khai báo bảng DynamoDB chế độ On-Demand (`PAY_PER_REQUEST`) tên `aws-self-healing-agent-incident-coordination` (khóa phân vùng `incident_id`, mã hóa SSE, TTL) nhằm cấp khóa chống chạy trùng sự cố.
- Khai báo 2 IAM Execution Role tách biệt hoàn toàn (`aws-self-healing-agent-demo-role` và `aws-self-healing-agent-orchestrator-role`) cùng 2 inline policy đặc quyền tối thiểu.

![Terraform Plan 8/16 — Bảng DynamoDB điều phối sự cố](/images/5-workshop/H-PLAN-STEP-08.png)
![Terraform Plan 9/16 — Hai IAM Role thực thi tách biệt cho Demo và Orchestrator](/images/5-workshop/H-PLAN-STEP-09.png)
![Terraform Plan 10/16 — Hai Inline IAM Policy phân quyền tối thiểu](/images/5-workshop/H-PLAN-STEP-10.png)

##### 1.4. Hai hàm Lambda Python 3.12, Async Invoke Config & SNS (Phần 11–13)
- Khai báo `aws_lambda_function.demo` (chứa biến môi trường cố ý viết sai `REQUIRED_BUKET` để tái lập lỗi `KeyError` có kiểm soát) và `aws_lambda_function.orchestrator` (`python3.12`).
- Khai báo `aws_lambda_function_event_invoke_config.orchestrator` (tối đa `2` lần thử lại, `maximum_event_age_in_seconds = 3600`, đích lỗi `on_failure`), quyền gọi `aws_lambda_permission.allow_eventbridge`, và SNS Topic cảnh báo vận hành (`aws-self-healing-agent-operations-alerts`).

![Terraform Plan 11/16 — Hàm Demo Lambda (có lỗi biến REQUIRED_BUKET chủ đích)](/images/5-workshop/H-PLAN-STEP-11.png)
![Terraform Plan 12/16 — Cấu hình hàm Orchestrator Lambda](/images/5-workshop/H-PLAN-STEP-12.png)
![Terraform Plan 13/16 — Async Invoke Config, quyền EventBridge và SNS Topic](/images/5-workshop/H-PLAN-STEP-13.png)

##### 1.5. Hàng đợi SQS DLQ mã hóa SSE-SQS & Tổng kết Plan (Phần 14–16)
- Khai báo đăng ký email SNS và 2 hàng đợi SQS Dead-Letter Queues mã hóa SSE-SQS (`orchestrator-async-failure-dlq`, `orchestrator-eventbridge-dlq`, lưu giữ 14 ngày) kèm SQS Queue Policy chỉ cho phép đúng EventBridge Rule ARN gửi tin nhắn.
- Xác nhận dòng tổng kết `Plan: 27 to add, 0 to change, 0 to destroy.` và lưu tệp `deployment-lab.tfplan` thành công.

![Terraform Plan 14/16 — SNS Email Subscription và Async Failure SQS DLQ](/images/5-workshop/H-PLAN-STEP-14.png)
![Terraform Plan 15/16 — EventBridge SQS DLQ và Queue Policy](/images/5-workshop/H-PLAN-STEP-15.png)
![Terraform Plan 16/16 — Tổng kết 27 tài nguyên và Outputs](/images/5-workshop/H-PLAN-STEP-16.png)
![Bản kế hoạch Terraform Plan: 27 tài nguyên sẽ được tạo](/images/5-workshop/H-PLAN-01_M-03_terraform-plan.png)

---

#### 2. Triển khai đủ 27 tài nguyên Serverless (`H-APPLY-01`)

Áp dụng đúng tệp kế hoạch đã kiểm duyệt:

```powershell
terraform -chdir=terraform apply "deployment-lab.tfplan"
```

| Nhóm | Tài nguyên AWS đã triển khai |
|---|---|
| Compute & IAM | 2 hàm Lambda Python 3.12 (`demo`, `orchestrator`), 2 IAM role/policy, cấu hình retry bất đồng bộ (2 lần, 3600s), quyền gọi từ EventBridge |
| Giám sát & Chi phí | 2 CloudWatch Log Groups (lưu 7 ngày), 8 CloudWatch Alarms, 1 SNS Topic + đăng ký Email, 1 AWS Budget (`$10/tháng`) |
| Sự kiện & Hàng đợi | 1 EventBridge Rule + Target, 2 hàng đợi SQS có mã hóa (`eventbridge-dlq`, `async-failure-dlq`, bật `prevent_destroy`), SQS queue policy |
| Điều phối | 1 bảng DynamoDB on-demand (`aws-self-healing-agent-incident-coordination`, SSE, TTL, `prevent_destroy`) |

Xác nhận Terraform khởi tạo song song đủ 27 tài nguyên Serverless (Log Groups, IAM Roles/Policies, SQS DLQs, SNS Topic/Subscription, AWS Budget, DynamoDB, Demo & Orchestrator Lambdas, EventBridge Rule và 8 CloudWatch Alarms), kết thúc sạch với dòng `Apply complete! Resources: 27 added, 0 changed, 0 destroyed.` và in ra đầy đủ các Outputs (đã che Account ID):

![Terraform Apply 1/2 — Tiến trình khởi tạo 27 tài nguyên (đã che Account ID)](/images/5-workshop/H-APPLY-STEP-01.png)
![Terraform Apply 2/2 — Hoàn tất triển khai và Outputs (đã che Account ID)](/images/5-workshop/H-APPLY-STEP-02.png)
![Triển khai thành công 27/27 tài nguyên AWS (đã che Account ID)](/images/5-workshop/H-APPLY-01_terraform-apply.png)

---

#### 3. Xác nhận SNS và kiểm tra tài nguyên trên AWS Console (`M-03`, `M-04`, `M-19`)

1. Mở hộp thư vận hành, tìm email **AWS Notification - Subscription Confirmation** và chọn **Confirm subscription** đến khi hiển thị `Subscription confirmed!`:

![Xác nhận đăng ký nhận email cảnh báo SNS thành công](/images/5-workshop/H-LIVE-19_M-19_sns-confirmed.png)

2. Truy cập **AWS Console → Lambda → Functions (`us-east-1`)** để xác nhận cả 2 hàm Python 3.12 (`aws-self-healing-agent-demo` và `aws-self-healing-agent-orchestrator`) đã được triển khai thành công:

![Giao diện AWS Lambda Console hiển thị đủ 2 hàm Python 3.12](/images/5-workshop/H-LIVE-04_M-04_aws-console-lambdas.png)

3. Truy cập **AWS Console → IAM → Roles** và kiểm tra đủ 2 IAM Role phân quyền tối thiểu (`aws-self-healing-agent-demo-role` và `aws-self-healing-agent-orchestrator-role`) với trusted entity là `AWS Service: lambda`:

![Giao diện AWS IAM Console hiển thị đủ 2 Role thực thi của Demo và Orchestrator](/images/5-workshop/H-LIVE-03_M-03_aws-console-iam-roles.png)
