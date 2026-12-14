---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Tuần 7: Xây dựng Orchestrator, Kiểm thử tự động & AWS Student Community Day (16/11/2026 – 21/11/2026)

### Mục tiêu Tuần 7

- Kiểm tra các module bảo mật của Orchestrator Lambda (lọc bí mật, chống prompt injection, kiểm duyệt bản vá).
- Chạy bộ kiểm thử tự động offline và đóng gói các tệp ZIP triển khai Lambda xác định.
- Tham dự sự kiện AWS Student Community Day Vietnam 2026 tại tầng 26 Bitexco.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Nghiên cứu kiến trúc bảo mật của hàm Orchestrator Lambda:<br>&emsp; + Tự động lọc thông tin bí mật trước khi gửi LLM và ghi log<br>&emsp; + Tách ranh giới chỉ thị hệ thống với dữ liệu sự cố | 16/11/2026 | 16/11/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |
| Thứ 3 | - Tìm hiểu bộ kiểm duyệt JSON schema và rào chắn allowlist bản vá Terraform<br>- Kiểm tra cơ chế bắt buộc con người duyệt và chống tạo Pull Request trùng lặp | 17/11/2026 | 17/11/2026 | https://docs.pytest.org/en/stable/ |
| Thứ 4 | - Thực thi trọn bộ kiểm thử đơn vị và kiểm thử hợp đồng offline<br>- Kiểm tra tính hợp lệ và định dạng mã Terraform cho cả bootstrap và ứng dụng | 18/11/2026 | 18/11/2026 | https://developer.hashicorp.com/terraform/cli/commands/validate |
| Thứ 5 | - Đóng gói tệp ZIP triển khai xác định cho Demo Lambda và Orchestrator Lambda<br>- Đối chiếu mã băm SHA-256 và rà soát tài liệu hướng dẫn triển khai | 19/11/2026 | 20/11/2026 | https://docs.aws.amazon.com/lambda/latest/dg/python-package.html |
| Thứ 7 | - Tham dự Sự kiện 1: AWS Student Community Day Vietnam 2026 (Tầng 26 Bitexco)<br>- Tiếp thu kinh nghiệm bảo mật Cloud doanh nghiệp và giao lưu cộng đồng Builder | 21/11/2026 | 21/11/2026 | [Sự kiện 1 — AWS Student Community Day 2026](/vi/4-eventparticipated/4.1-event1/) |

### Kết quả đạt được Tuần 7

- Xác minh toàn bộ bộ kiểm thử offline đạt 100% và đóng gói xong các tệp ZIP Lambda.
- Hoàn tất tham dự Sự kiện 1 tại AWS Student Community Day Vietnam 2026.

### Tài liệu tham khảo

- [pytest Official Documentation](https://docs.pytest.org/en/stable/)
- [AWS Lambda Python Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform Validate Reference](https://developer.hashicorp.com/terraform/cli/commands/validate)
