---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Tuần 8: Bảo mật GitHub, SSM SecureString & IAM Deployer (`23/11/2026 – 27/11/2026`)

### Mục tiêu Tuần 8

- Tạo kho thử nghiệm cô lập `PhucTien2103/AWS-Self-Healing` và bật bảo vệ nhánh `main` (yêu cầu PR + 1 người duyệt).
- Tạo fine-grained GitHub PAT giới hạn quyền tối thiểu cho đúng 1 repo (`Contents R/W`, `Pull requests R/W`, `Metadata R`).
- Khởi tạo tham số mã hóa SSM `SecureString` (`/self-healing-agent/github-token`) và IAM user `terraform-deployer`.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Fork kho `PhucTien2103/AWS-Self-Healing` và bật quy tắc bảo vệ nhánh `main` trên GitHub. | 23/11/2026 | 23/11/2026 | [GitHub Branch Protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) |
| Ngày 2 | Tạo fine-grained GitHub PAT với 3 quyền tối thiểu và lưu bằng chứng `H-LIVE-16`. | 24/11/2026 | 24/11/2026 | [GitHub Fine-Grained PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) |
| Ngày 3 | Tạo IAM user `terraform-deployer` riêng biệt và xác minh danh tính AWS CLI (`H-LIVE-01`). | 25/11/2026 | 25/11/2026 | [AWS IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| Ngày 4 | Xử lý giới hạn tiền tố dự trữ `/aws` của SSM bằng cách lưu token tại `/self-healing-agent/github-token` (`SecureString`). | 26/11/2026 | 26/11/2026 | [SSM Parameter Naming](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html) |
| Ngày 5 | Chuẩn bị `bootstrap.tfvars` và `terraform.tfvars` cục bộ (loại khỏi Git) và rà soát không lộ bí mật. | 27/11/2026 | 27/11/2026 | [Terraform Input Variables](https://developer.hashicorp.com/terraform/language/values/variables) |

### Kết quả đạt được Tuần 8

- Hoàn tất toàn bộ điều kiện bảo mật Mốc 2 (`H-LIVE-01`, `H-LIVE-16`, `H-GH-01`).
- Xử lý gọn lỗi tiền tố dự trữ `/aws` của SSM Parameter Store mà không cần sửa mã Terraform.

### Tài liệu tham khảo

- [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Fine-Grained Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [AWS SSM Parameter Store Creation Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html)
