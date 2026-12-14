---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Hoàn thiện Workshop song ngữ, Dọn tài nguyên & Nộp báo cáo (14/12/2026 – 18/12/2026)

### Mục tiêu Tuần 11

- Hoàn thiện và xuất bản trang tài liệu Workshop song ngữ (EN/VI) bằng Hugo và GitHub Actions.
- Hoàn tất đối chiếu 5 trụ cột AWS Well-Architected, bảng dự toán chi phí và bộ ảnh minh chứng AWS Console/Terraform đã che Account ID.
- Thực hiện dọn dẹp tài nguyên an toàn bằng Terraform (`27 destroyed`), xác nhận không còn tài nguyên phát sinh phí và nộp liên kết Workshop trên FCAJ Portal.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Hoàn thiện website Workshop song ngữ (`fcj-workshop`), đối chiếu tính đồng nhất Đề xuất, 3 bài Blog, 3 sự kiện và Bảng chi phí<br>- Bổ sung đầy đủ chuỗi ảnh Terraform `plan`, `apply`, `destroy` kèm diễn giải kỹ thuật và che Account ID 12 số<br>- Thực hiện dọn dẹp tài nguyên (Clean-up) và xác nhận không còn tài nguyên phát sinh phí | 14/12/2026 | 14/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |
| Thứ 3 | - Kiểm tra AWS Billing & Cost Explorer sau khi dọn dẹp để xác nhận không phát sinh chi phí ($0.00) | 15/12/2026 | 15/12/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| Thứ 4 | - Rà soát các khóa truy cập IAM tạm thời và GitHub token thử nghiệm | 16/12/2026 | 16/12/2026 | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Thứ 5 | - Rà soát hiển thị lần cuối trên GitHub Pages, Video Demo nhúng và toàn bộ liên kết song ngữ | 17/12/2026 | 17/12/2026 | https://docs.github.com/en/pages |
| Thứ 6 | - Nộp liên kết website Workshop cá nhân trên FCAJ Portal và hoàn tất bộ nộp nhóm (`summary.md`, `my_aws_architecture.xml`) | 18/12/2026 | 18/12/2026 | https://hcm-portal.awsfcaj.com/ |

### Kết quả đạt được Tuần 11

- Xuất bản hoàn chỉnh website Workshop song ngữ với đầy đủ hình ảnh đã che Account ID, dự toán chi phí và Video Demo.
- Hoàn tất dọn dẹp hạ tầng thực hành an toàn (`27/27 tài nguyên đã xóa`), chi phí thực tế ghi nhận `$0.00` và hoàn tất nộp Workshop trên FCAJ Portal.

### Tài liệu tham khảo

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
