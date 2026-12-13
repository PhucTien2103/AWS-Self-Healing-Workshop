---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Tuần 8: Bảo mật GitHub, SSM SecureString & Phân quyền IAM (23/11/2026 – 27/11/2026)

### Mục tiêu Tuần 8

- Thiết lập kho lưu trữ GitHub thử nghiệm cô lập và bật khóa bảo vệ nhánh gốc.
- Tạo fine-grained GitHub PAT phân quyền tối thiểu và lưu mã hóa trên SSM Parameter Store.
- Cấu hình IAM user chuyên biệt cho triển khai và các tệp biến Terraform cục bộ.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Chuẩn bị kho GitHub thử nghiệm cô lập cho bài kiểm chứng tạo Pull Request thực tế<br>- Bật luật bảo vệ nhánh main (yêu cầu Pull Request và tối thiểu 1 người duyệt) | 23/11/2026 | 23/11/2026 | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches |
| Thứ 3 | - Tạo fine-grained GitHub PAT giới hạn chặt cho đúng 1 kho thử nghiệm:<br>&emsp; + Contents (Read and write)<br>&emsp; + Pull requests (Read and write)<br>&emsp; + Metadata (Read-only) | 24/11/2026 | 24/11/2026 | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens |
| Thứ 4 | - Tạo IAM user chuyên biệt để triển khai hạ tầng và xác minh xác thực AWS CLI tại us-east-1<br>- Rà soát chính sách IAM đặc quyền tối thiểu cho 2 hàm Lambda | 25/11/2026 | 25/11/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html |
| Thứ 5 | - Lưu trữ GitHub token dưới dạng mã hóa SecureString trên SSM Parameter Store<br>- Kiểm tra quy tắc đặt tên tham số SSM và xác minh trạng thái mã hóa | 26/11/2026 | 26/11/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html |
| Thứ 6 | - Chuẩn bị các tệp biến Terraform cục bộ (đảm bảo loại trừ khỏi Git)<br>- Rà soát danh mục kiểm tra bảo mật trước khi triển khai lên AWS | 27/11/2026 | 27/11/2026 | https://developer.hashicorp.com/terraform/language/values/variables |

### Kết quả đạt được Tuần 8

- Hoàn thiện các lớp bảo vệ GitHub và quản lý bí mật AWS an toàn, không lưu khóa trong mã nguồn.
- Sẵn sàng toàn bộ điều kiện bảo mật để triển khai hạ tầng thực tế bằng Terraform.

### Tài liệu tham khảo

- [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Fine-Grained PATs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [AWS SSM Parameter Store Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-paramstore-su-create.html)
