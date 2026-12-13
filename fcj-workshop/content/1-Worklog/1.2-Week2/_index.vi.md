---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Tuần 2: Mạng AWS (VPC) & Nền tảng EC2/ALB (`12/10/2026 – 16/10/2026`)

### Mục tiêu Tuần 2

- Nắm vững thiết kế CIDR của Amazon VPC, Public/Private Subnet, Route Table, IGW và NAT Gateway.
- Phân biệt Security Group (stateful) và Network ACL (stateless, bao gồm ephemeral ports).
- Triển khai ứng dụng web trên EC2 sau Application Load Balancer và kiểm tra Target Group health check.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Tạo custom VPC gồm 2 Public Subnet và 2 Private Subnet trải trên 2 Availability Zones. | 12/10/2026 | 12/10/2026 | [Amazon VPC Guide](https://docs.aws.amazon.com/vpc/latest/userguide/) |
| Ngày 2 | Cấu hình Route Table, Internet Gateway, tham chiếu Security Group và luật NACL hai chiều. | 13/10/2026 | 13/10/2026 | [Security Groups & NACLs](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |
| Ngày 3 | Khởi chạy EC2 và kết nối quản trị qua AWS Systems Manager Session Manager (không mở SSH công khai). | 14/10/2026 | 14/10/2026 | [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Ngày 4 | Cấu hình Application Load Balancer, Target Group health check và thử nghiệm tình huống lỗi HTTP 502/504. | 15/10/2026 | 15/10/2026 | [ALB Troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html) |
| Ngày 5 | Dọn dẹp tài nguyên EC2/ALB thực hành và tổng hợp ghi chú chẩn đoán từ ngoài vào trong làm tư liệu viết Blog. | 16/10/2026 | 16/10/2026 | [ALB CloudWatch Metrics](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html) |

### Kết quả đạt được Tuần 2

- Triển khai và chẩn đoán thành công mô hình Multi-AZ VPC + ALB + EC2 kết hợp SSM Session Manager.
- Nắm chắc phương pháp phân biệt lỗi 502/504 từ ALB với lỗi 5xx phát sinh từ ứng dụng đích.

### Tài liệu tham khảo

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
- [Troubleshoot Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
