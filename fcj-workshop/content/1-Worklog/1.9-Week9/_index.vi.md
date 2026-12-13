---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Tuần 9: Triển khai 27 tài nguyên AWS & AWS re:Invent Watch Party (`30/11/2026 – 05/12/2026`)

### Mục tiêu Tuần 9

- Khởi tạo S3 remote state bucket (6 tài nguyên) và kết nối Terraform S3 backend với `use_lockfile = true`.
- Triển khai đủ 27 tài nguyên AWS Serverless tại `us-east-1`, xác nhận SNS email và chụp bằng chứng AWS Console.
- Tham dự Sự kiện 2: **AWS re:Invent 2026 Watch & Build Party — TP.HCM** ngày `05/12`.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Chạy `terraform/bootstrap/` (6 tài nguyên S3 bảo mật), xử lý lỗi dấu chấm PowerShell 5.1 và dùng `-plugin-dir` cục bộ. | 30/11/2026 | 30/11/2026 | [Terraform Init Options](https://developer.hashicorp.com/terraform/cli/commands/init) |
| Ngày 2 | Kết nối stack chính với S3 backend (`encrypt=true`, `use_lockfile=true`) và kiểm duyệt tệp `deployment-lab.tfplan` (`27 to add`). | 01/12/2026 | 01/12/2026 | [Terraform Plan Out](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Ngày 3 | Thực thi `terraform apply` (`27 added, 0 changed, 0 destroyed`) và bấm xác nhận đăng ký email SNS. | 02/12/2026 | 02/12/2026 | [Amazon SNS Subscriptions](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html) |
| Ngày 4 | Kiểm tra và chụp bằng chứng AWS Console (Lambda, IAM Roles, S3, DynamoDB, SQS, EventBridge, CloudWatch, Budgets). | 03/12/2026 | 03/12/2026 | [AWS Management Console](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html) |
| Ngày 5 | Tham dự **AWS re:Invent 2026 Watch & Build Party** tại tầng 26 Bitexco và thi Mini-Hackathon 90 phút cùng Kiro AI-SDLC. | 05/12/2026 | 05/12/2026 | [Báo cáo Sự kiện 2](/vi/4-eventparticipated/4.2-event2/) |

### Kết quả đạt được Tuần 9

- Triển khai thành công 6 tài nguyên bootstrap + 27 tài nguyên ứng dụng tại `us-east-1` với chi phí thực tế `$0.00`.
- Hoàn thành tham dự Sự kiện 2 (Mini-Hackathon Kiro AI-SDLC) tại tầng 26 Bitexco.

### Tài liệu tham khảo

- [Terraform Plan & Apply Workflow](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Amazon SNS Email Notifications](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AWS CloudWatch Metric Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
