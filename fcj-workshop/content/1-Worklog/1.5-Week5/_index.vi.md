---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Tuần 5: Terraform Infrastructure-as-Code & S3 Remote State (`02/11/2026 – 06/11/2026`)

### Mục tiêu Tuần 5

- Cài đặt Terraform `>= 1.10` và nắm vững cú pháp HCL, biến, outputs cùng quy trình `fmt/validate/plan`.
- Triển khai S3 remote state backend kết hợp khóa gốc `use_lockfile = true` và mã hóa AES256.
- Áp dụng lớp bảo vệ `prevent_destroy = true` và `force_destroy = false` cho các tài nguyên lưu trạng thái.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Cài đặt Terraform CLI và thực hành vòng đời khởi tạo provider AWS, `plan` và `apply`. | 02/11/2026 | 02/11/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| Ngày 2 | Tìm hiểu cấu hình S3 remote backend với `encrypt = true` và khóa gốc `use_lockfile = true` của Terraform 1.10+. | 03/11/2026 | 03/11/2026 | [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| Ngày 3 | Thực hành tách riêng `terraform/bootstrap/` khỏi stack ứng dụng chính nhằm tránh phụ thuộc vòng. | 04/11/2026 | 04/11/2026 | [Terraform State Best Practices](https://developer.hashicorp.com/terraform/language/state) |
| Ngày 4 | Thiết lập `.gitignore` và `.git/info/exclude` để tuyệt đối không đưa `.tfvars`, `.tfplan`, `.tfstate` lên Git. | 05/11/2026 | 05/11/2026 | [Terraform Security](https://developer.hashicorp.com/terraform/language/state/sensitive-data) |
| Ngày 5 | Thực hành quy trình kiểm duyệt bản `plan -out` trước khi `apply` và các quy tắc bảo vệ `prevent_destroy`. | 06/11/2026 | 06/11/2026 | [Terraform Lifecycle Rules](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) |

### Kết quả đạt được Tuần 5

- Thành thạo quy trình Terraform bootstrap và kiểm duyệt `tfplan` sạch bí mật.
- Sẵn sàng nền tảng IaC để triển khai toàn bộ 27 tài nguyên cho dự án AWS Self-Healing Agent.

### Tài liệu tham khảo

- [Terraform S3 Backend Documentation](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform Lifecycle Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [HashiCorp AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
