---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Tài liệu Workshop song ngữ, Phân tích chi phí & Dọn dẹp tài nguyên (14/12/2026 – 18/12/2026)

### Mục tiêu Tuần 11

- Xây dựng và xuất bản trang tài liệu Workshop song ngữ (EN/VI) bằng Hugo và GitHub Actions.
- Hoàn thiện đối chiếu 5 trụ cột AWS Well-Architected, bảng dự toán chi phí và bộ ảnh minh chứng đã che thông tin tài khoản.
- Thực hiện dọn dẹp tài nguyên thực hành an toàn bằng Terraform và kiểm tra không còn tài nguyên phát sinh phí.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Dựng trang tài liệu Workshop song ngữ bằng Hugo theo mẫu chuẩn FCAJ<br>- Cấu hình quy trình xuất bản tự động qua GitHub Actions lên GitHub Pages | 14/12/2026 | 14/12/2026 | https://gohugo.io/documentation/ |
| Thứ 3 | - Biên tập hướng dẫn triển khai Terraform và quy trình kiểm thử từng bước<br>- Kiểm tra che thông tin Account ID trên toàn bộ ảnh AWS Console và nhúng Video Demo | 15/12/2026 | 15/12/2026 | https://github.com/thienluhoan/fcj-workshop-template |
| Thứ 4 | - Rà soát đối chiếu kiến trúc dự án theo đầy đủ 5 trụ cột AWS Well-Architected<br>- Hoàn thiện bảng ước tính chi phí chi tiết từng dịch vụ theo AWS Pricing Calculator | 16/12/2026 | 16/12/2026 | https://calculator.aws/ |
| Thứ 5 | - Hoàn thiện tài liệu xử lý sự cố (2 hàng đợi SQS DLQ, khóa DynamoDB, kiểm duyệt bản vá)<br>- Rà soát tài liệu tóm tắt kỹ thuật và tệp sơ đồ kiến trúc chuẩn XML | 17/12/2026 | 17/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| Thứ 6 | - Thực hiện quy trình dọn dẹp tài nguyên (Clean-up) bằng Terraform theo hướng dẫn<br>- Kiểm tra xác nhận không còn tài nguyên phát sinh chi phí trên Lambda, DynamoDB, SQS và S3 | 18/12/2026 | 18/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |

### Kết quả đạt được Tuần 11

- Xuất bản hoàn chỉnh website Workshop song ngữ với đầy đủ hình ảnh, dự toán chi phí và Video Demo.
- Hoàn tất dọn dẹp hạ tầng thực hành an toàn, không phát sinh chi phí ngoài dự kiến.

### Tài liệu tham khảo

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
