---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Tuần 11: Hoàn thiện Workshop song ngữ, Dọn tài nguyên & Nộp bài trước hạn (14/12/2026 – 18/12/2026)

### Mục tiêu Tuần 11

- Hoàn thiện và xuất bản trang tài liệu Workshop song ngữ (EN/VI) bằng Hugo và GitHub Actions trước hạn nộp **20/12/2026**.
- Hoàn tất đối chiếu 5 trụ cột AWS Well-Architected, bảng dự toán chi phí và bộ ảnh minh chứng AWS Console/Terraform đã che Account ID.
- Thực hiện dọn dẹp tài nguyên an toàn bằng Terraform (`27 destroyed`), xác nhận không còn tài nguyên phát sinh phí và nộp liên kết Workshop trên FCAJ Portal.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Hoàn thiện website Workshop song ngữ (`fcj-workshop`), đối chiếu tính đồng nhất Đề xuất, 3 bài Blog, 3 sự kiện và Bảng chi phí<br>- Bổ sung đầy đủ chuỗi ảnh Terraform `plan`, `apply`, `destroy` kèm diễn giải kỹ thuật và che Account ID 12 số<br>- Thực hiện dọn dẹp tài nguyên (Clean-up) và xác nhận không còn tài nguyên phát sinh phí | 14/12/2026 | 14/12/2026 | https://developer.hashicorp.com/terraform/cli/commands/destroy |
| Thứ 3 | - Nộp liên kết website Workshop cá nhân lên FCAJ Portal<br>- Phối hợp với trưởng nhóm rà soát bộ nộp nhóm (`summary.md` và `my_aws_architecture.xml`) | 15/12/2026 | Dự kiến | https://hcm-portal.awsfcaj.com/ |
| Thứ 4 | - Kiểm tra AWS Billing & Cost Explorer sau khi dọn dẹp để xác nhận không phát sinh chi phí ($0.00) | 16/12/2026 | Dự kiến | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| Thứ 5 | - Rà soát các khóa truy cập IAM tạm thời và GitHub token thử nghiệm | 17/12/2026 | Dự kiến | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html |
| Thứ 6 | - Rà soát hiển thị lần cuối trên GitHub Pages và xác nhận trạng thái nộp bài trước hạn | 18/12/2026 | Dự kiến | https://docs.github.com/en/pages |

### Kết quả đạt được Tuần 11 (tính đến 14/12/2026)

- Xuất bản hoàn chỉnh website Workshop song ngữ với đầy đủ hình ảnh đã che Account ID, dự toán chi phí và Video Demo.
- Hoàn tất dọn dẹp hạ tầng thực hành an toàn (`27/27 tài nguyên đã xóa`), chi phí thực tế ghi nhận `$0.00`.
- Sẵn sàng nộp báo cáo hoàn chỉnh trước hạn **20/12/2026**.

### Tài liệu tham khảo

- [Hugo Official Documentation](https://gohugo.io/documentation/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Terraform Destroy Reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)
