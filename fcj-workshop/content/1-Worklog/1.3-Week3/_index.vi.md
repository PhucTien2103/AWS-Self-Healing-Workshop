---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Tuần 3: Bảo mật Amazon S3, CloudWatch & SSM Parameter Store (19/10/2026 – 23/10/2026)

### Mục tiêu Tuần 3

- Áp dụng các tiêu chuẩn bảo mật Amazon S3 (Versioning, mã hóa AES256, Public Access Block, chính sách chỉ cho phép TLS).
- Xây dựng luồng giám sát bằng CloudWatch Logs, Metric Alarms và cảnh báo email qua Amazon SNS.
- Quản lý thông tin bí mật được mã hóa bằng AWS Systems Manager Parameter Store.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Tìm hiểu các lớp lưu trữ Amazon S3, Versioning và mã hóa phía máy chủ<br>- Thực hành tạo S3 bucket riêng tư bật Versioning và mã hóa AES256 | 19/10/2026 | 19/10/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html |
| Thứ 3 | - Tìm hiểu S3 Bucket Policy và Block Public Access<br>- Thực hành áp dụng chính sách bắt buộc truy cập qua HTTPS (SecureTransport) | 20/10/2026 | 20/10/2026 | https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html |
| Thứ 4 | - Tìm hiểu Amazon CloudWatch Logs:<br>&emsp; + Log Group và Log Stream<br>&emsp; + Chính sách lưu giữ log (7 ngày)<br>&emsp; + Truy vấn log lỗi bằng FilterLogEvents | 21/10/2026 | 21/10/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html |
| Thứ 5 | - Tìm hiểu CloudWatch Metric Alarm và Amazon SNS<br>- Thực hành:<br>&emsp; + Tạo SNS Topic và xác nhận đăng ký email<br>&emsp; + Kết nối CloudWatch Alarm gửi thông báo sự cố qua email | 22/10/2026 | 22/10/2026 | https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html |
| Thứ 6 | - Tìm hiểu AWS Systems Manager Parameter Store (Standard và SecureString)<br>- Thực hành lưu trữ và giải mã tham số bí mật thử nghiệm qua AWS CLI | 23/10/2026 | 23/10/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html |

### Kết quả đạt được Tuần 3

- Thành thạo cấu hình bảo mật S3 đạt chuẩn cho lưu trữ dữ liệu và Terraform remote state.
- Xác minh thành công cơ chế cảnh báo CloudWatch Alarm qua SNS và lưu trữ bí mật bằng SSM SecureString.

### Tài liệu tham khảo

- [Amazon S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
