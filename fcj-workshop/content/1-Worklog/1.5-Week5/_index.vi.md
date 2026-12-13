---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Tuần 5: Infrastructure-as-Code với Terraform & Remote State (02/11/2026 – 06/11/2026)

### Mục tiêu Tuần 5

- Nắm vững cú pháp Terraform HCL, provider AWS, biến đầu vào, outputs và quản lý state.
- Cấu hình S3 remote backend kết hợp mã hóa và khóa trạng thái gốc trên S3.
- Áp dụng quy trình IaC an toàn với tệp plan kiểm duyệt trước và quy tắc prevent_destroy.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Cài đặt Terraform CLI, tìm hiểu cấu trúc resource, biến và outputs trong HCL<br>- Thực hành khởi tạo provider AWS và kiểm tra định dạng bằng fmt/validate | 02/11/2026 | 02/11/2026 | https://registry.terraform.io/providers/hashicorp/aws/latest/docs |
| Thứ 3 | - Tìm hiểu kiến trúc Terraform remote state trên Amazon S3:<br>&emsp; + Mã hóa tệp state<br>&emsp; + Cơ chế khóa đồng thời bằng S3 lockfile | 03/11/2026 | 03/11/2026 | https://developer.hashicorp.com/terraform/language/backend/s3 |
| Thứ 4 | - Tìm hiểu mô hình tách riêng stack bootstrap (tạo S3 state) với stack ứng dụng chính<br>- Thực hành viết cấu hình Terraform cho Lambda, IAM và CloudWatch | 04/11/2026 | 04/11/2026 | https://developer.hashicorp.com/terraform/language/state |
| Thứ 5 | - Tìm hiểu nguyên tắc bảo mật trong Terraform:<br>&emsp; + Loại trừ tfvars, tfplan và tfstate khỏi Git<br>&emsp; + Chỉ tham chiếu đường dẫn SSM thay vì lưu secret trực tiếp | 05/11/2026 | 05/11/2026 | https://developer.hashicorp.com/terraform/language/values/variables |
| Thứ 6 | - Tìm hiểu quy trình duyệt bản plan trước khi apply và quy tắc bảo vệ prevent_destroy<br>- Thực hành trọn vòng đời plan, apply và destroy trên môi trường thử nghiệm | 06/11/2026 | 06/11/2026 | https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle |

### Kết quả đạt được Tuần 5

- Thành thạo triển khai hạ tầng bằng Terraform HCL, khóa state trên S3 và quy trình kiểm duyệt an toàn.
- Sẵn sàng chuyển từ giai đoạn học nền tảng sang triển khai dự án chính cùng nhóm.

### Tài liệu tham khảo

- [Terraform S3 Backend Documentation](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform Lifecycle Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [HashiCorp AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
