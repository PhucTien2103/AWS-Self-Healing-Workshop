---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Website Workshop song ngữ, Rà soát Well-Architected & Clean-up AWS (`14/12/2026 – 18/12/2026`)

### Mục tiêu Tuần 11

- Xây dựng và triển khai trang Hugo Workshop song ngữ (`EN / VI`) qua GitHub Actions theo đúng mẫu `thienluhoan/fcj-workshop-template`.
- Nhúng đủ 29 ảnh AWS Console/GitHub đã che Account ID, bảng 5 Trụ cột Well-Architected, bảng chi phí AWS Pricing Calculator và Video Demo.
- Thực hiện dọn dẹp tài nguyên Terraform an toàn trên cả 2 tài khoản AWS và xác nhận còn `0` tài nguyên phát sinh phí.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Dựng `fcj-workshop/` với `hugo-theme-learn` (`themeVariant = workshop`), cấu hình GitHub Actions (`gh-pages`) và `canonifyURLs`. | 14/12/2026 | 14/12/2026 | [Tài liệu Hugo](https://gohugo.io/documentation/) |
| Ngày 2 | Che toàn bộ Account ID 12 số trên 29 ảnh bằng chứng, chia trang con cân đối (`5.3.1–5.3.2`, `5.4.1–5.4.2`). | 15/12/2026 | 15/12/2026 | [FCJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template) |
| Ngày 3 | Bổ sung Proposal đủ 8 mục, bảng 5 Trụ cột Well-Architected (`5.1`), 4 lớp bảo mật AI (`5.5`) và bảng giá AWS Pricing Calculator (`5.6`). | 16/12/2026 | 16/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| Ngày 4 | Cập nhật `summary.md` chuẩn 5 mục không ảnh kèm `my_aws_architecture.xml` cho cổng nộp Trưởng nhóm. | 17/12/2026 | 17/12/2026 | [Hướng dẫn nộp bài FCAJ](https://hcm-rules.awsfcaj.com/internship) |
| Ngày 5 | Thực hiện Clean-up toàn bộ tài nguyên (27 tài nguyên + SSM + S3 state) trên cả 2 tài khoản AWS, khôi phục `prevent_destroy = true` và xác nhận còn `0` tài nguyên. | 18/12/2026 | 18/12/2026 | [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy) |

### Kết quả đạt được Tuần 11

- Xuất bản hoàn chỉnh website Workshop song ngữ với 0 lỗi đường dẫn ảnh và tích hợp Video Demo YouTube.
- Xác nhận còn `0` tài nguyên phát sinh phí trên cả 2 tài khoản AWS, đồng thời giữ mở PR #2/#3 trên GitHub cho ban chấm điểm.

### Tài liệu tham khảo

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [FCJ Workshop Template Repository](https://github.com/thienluhoan/fcj-workshop-template)
- [Terraform Destroy Documentation](https://developer.hashicorp.com/terraform/cli/commands/destroy)
