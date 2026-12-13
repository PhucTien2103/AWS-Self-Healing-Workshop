---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Tuần 2: Amazon VPC, EC2 & Application Load Balancer (12/10/2026 – 16/10/2026)

### Mục tiêu Tuần 2

- Thiết kế Amazon VPC đa vùng (Multi-AZ) gồm Public/Private Subnet, Route Table và Internet Gateway.
- Phân biệt cơ chế hoạt động giữa Security Group (stateful) và Network ACL (stateless).
- Triển khai EC2 phía sau Application Load Balancer và thực hành chẩn đoán lỗi HTTP 502/504.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Tìm hiểu kiến thức nền tảng về mạng Amazon VPC:<br>&emsp; + Dải địa chỉ CIDR và chia subnet<br>&emsp; + Public Subnet và Private Subnet<br>&emsp; + Route Table và Internet Gateway | 12/10/2026 | 12/10/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/ |
| Thứ 3 | - Tìm hiểu lớp bảo mật mạng trên AWS:<br>&emsp; + Security Group (stateful)<br>&emsp; + Network ACL (stateless) và ephemeral ports<br>- Thực hành dựng custom VPC trên 2 Availability Zones | 13/10/2026 | 13/10/2026 | https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html |
| Thứ 4 | - Tìm hiểu cơ bản Amazon EC2 (Instance types, AMI, EBS) và AWS Systems Manager<br>- Thực hành:<br>&emsp; + Khởi chạy máy chủ web trên EC2<br>&emsp; + Kết nối quản trị an toàn qua SSM Session Manager không mở SSH công khai | 14/10/2026 | 14/10/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html |
| Thứ 5 | - Tìm hiểu Application Load Balancer, Target Group và Health Check<br>- Thực hành:<br>&emsp; + Điều hướng lưu lượng qua ALB tới EC2<br>&emsp; + Giả lập và phân biệt lỗi HTTP 502 với HTTP 504 | 15/10/2026 | 15/10/2026 | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html |
| Thứ 6 | - Phân tích các metric CloudWatch của ALB (ELB 5XX và Target 5XX)<br>- Dọn dẹp toàn bộ tài nguyên EC2 và ALB thực hành để tránh phát sinh phí | 16/10/2026 | 16/10/2026 | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html |

### Kết quả đạt được Tuần 2

- Dựng và kiểm thử thành công mô hình Multi-AZ VPC + EC2 + ALB kết hợp SSM Session Manager.
- Nắm chắc quy trình chẩn đoán lỗi HTTP 502 Bad Gateway và HTTP 504 Gateway Timeout từ ngoài vào trong.

### Tài liệu tham khảo

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [Troubleshoot Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
