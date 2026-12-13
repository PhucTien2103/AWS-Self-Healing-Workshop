---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Tuần 3: Bảo mật Amazon S3 & Giám sát CloudWatch (`19/10/2026 – 23/10/2026`)

### Mục tiêu Tuần 3

- Thành thạo cấu hình bảo mật S3: Versioning, SSE-S3 (AES256), Public Access Block và chính sách bắt buộc TLS.
- Cấu hình thời gian lưu trữ CloudWatch Logs, Metric Alarms và gửi cảnh báo email qua SNS.
- Thực hành lưu trữ và truy xuất bí mật mã hóa với SSM Parameter Store (`SecureString`).

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Khởi tạo S3 bucket bật Versioning, mã hóa AES256 và đầy đủ 4 tùy chọn Public Access Block. | 19/10/2026 | 19/10/2026 | [Amazon S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) |
| Ngày 2 | Viết và kiểm thử S3 Bucket Policy bắt buộc `aws:SecureTransport = true` (chỉ cho phép TLS). | 20/10/2026 | 20/10/2026 | [S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| Ngày 3 | Thực hành CloudWatch Log Groups, log JSON có cấu trúc, giới hạn lưu giữ 7 ngày và truy vấn `FilterLogEvents`. | 21/10/2026 | 21/10/2026 | [CloudWatch Logs Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |
| Ngày 4 | Tạo CloudWatch Metric Alarm nối với Amazon SNS Topic và xác nhận nhận email cảnh báo. | 22/10/2026 | 22/10/2026 | [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| Ngày 5 | Thử nghiệm tham số `SecureString` trên SSM Parameter Store và lưu ý các tiền tố dự trữ `/aws`, `/ssm`. | 23/10/2026 | 23/10/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |

### Kết quả đạt được Tuần 3

- Nắm vững bộ cấu hình bảo mật S3 để áp dụng trực tiếp cho bucket lưu Terraform remote state.
- Xác minh thành công luồng cảnh báo CloudWatch Alarm → SNS email và truy xuất SSM `SecureString`.

### Tài liệu tham khảo

- [Amazon S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
