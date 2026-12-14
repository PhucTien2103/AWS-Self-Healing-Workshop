---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Tuần 9: Triển khai hạ tầng AWS & AWS re:Invent Watch & Build Party (30/11/2026 – 05/12/2026)

### Mục tiêu Tuần 9

- Khởi tạo S3 bucket lưu remote state có versioning/mã hóa và kết nối Terraform S3 backend.
- Kiểm duyệt kế hoạch thực thi và triển khai toàn bộ 27 tài nguyên Serverless tại us-east-1.
- Tham dự sự kiện AWS re:Invent 2026 Watch & Build Party và thực chiến AI-SDLC với Kiro.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Khởi tạo S3 bucket lưu Terraform remote state (6 tài nguyên bảo mật)<br>- Kiểm tra Versioning, mã hóa AES256, Public Access Block và chính sách TLS trên AWS Console | 30/11/2026 | 30/11/2026 | https://developer.hashicorp.com/terraform/cli/commands/init |
| Thứ 3 | - Khởi tạo cấu hình ứng dụng Terraform kết nối S3 backend với khóa trạng thái gốc<br>- Tạo và rà soát tệp kế hoạch thực thi Terraform (27 tài nguyên) | 01/12/2026 | 01/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/plan |
| Thứ 4 | - Áp dụng kế hoạch Terraform đã kiểm duyệt để triển khai đủ 27 tài nguyên tại us-east-1<br>- Xác nhận đăng ký nhận email cảnh báo vận hành từ Amazon SNS | 02/12/2026 | 02/12/2026 | https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html |
| Thứ 5 | - Kiểm tra toàn bộ tài nguyên đã triển khai trên AWS Management Console:<br>&emsp; + Hàm Lambda và IAM Roles<br>&emsp; + Bảng DynamoDB, 2 hàng đợi SQS và EventBridge Rule<br>&emsp; + 8 CloudWatch Alarms, Log Groups và AWS Budgets | 03/12/2026 | 04/12/2026 | https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html |
| Thứ 7 | - Tham dự Sự kiện 2: AWS re:Invent 2026 Watch & Build Party (Tầng 26 Bitexco)<br>- Tham gia Mini-Hackathon 90 phút xây dựng ứng dụng với Kiro và AI-SDLC | 05/12/2026 | 05/12/2026 | [Sự kiện 2 — AWS re:Invent Watch & Build Party](/vi/4-eventparticipated/4.2-event2/) |

### Kết quả đạt được Tuần 9

- Triển khai thành công 6 tài nguyên bootstrap và 27 tài nguyên Serverless tại us-east-1 với chi phí $0.00.
- Hoàn thành Sự kiện 2 và trải nghiệm quy trình phát triển ứng dụng AI-SDLC cùng Kiro.

### Tài liệu tham khảo

- [Terraform Plan & Apply Reference](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Amazon SNS Email Notifications](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AWS Management Console Getting Started](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html)
