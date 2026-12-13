---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Tuần 7: Kiểm thử Orchestrator (225 pytest) & AWS Student Community Day 2026 (`16/11/2026 – 21/11/2026`)

### Mục tiêu Tuần 7

- Đọc hiểu toàn bộ 13 module Python trong `lambda/orchestrator/` và chạy bộ 225 bài kiểm thử `pytest`.
- Đóng gói tệp ZIP Lambda xác định (`demo_lambda.zip`, `orchestrator_lambda.zip`) và ghi nhận mã băm SHA-256.
- Tham dự Sự kiện 1: **AWS Student Community Day Vietnam 2026** ngày `21/11` tại tầng 26 Bitexco.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Đọc kỹ các module bảo mật của `lambda/orchestrator/`: `redaction.py`, `prompt.py`, `response_validation.py`, `patch_validation.py`. | 16/11/2026 | 16/11/2026 | [Tài liệu pytest](https://docs.pytest.org/en/stable/) |
| Ngày 2 | Chạy toàn bộ bộ kiểm thử `pytest` (`225/225` đạt) và kiểm tra `terraform fmt -check`, `terraform validate`. | 17/11/2026 | 17/11/2026 | [Terraform Validate](https://developer.hashicorp.com/terraform/cli/commands/validate) |
| Ngày 3 | Chạy `scripts/build_lambda_packages.py` tạo gói ZIP Lambda xác định và đối chiếu mã băm SHA-256. | 18/11/2026 | 18/11/2026 | [AWS Lambda Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html) |
| Ngày 4 | Đọc bộ 11 runbook bàn giao triển khai (`docs/team-deployment-handoff/`) và lập danh sách bằng chứng cần chụp. | 19/11/2026 | 19/11/2026 | [AWS Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html) |
| Ngày 5 | Tham dự sự kiện **AWS Student Community Day Vietnam 2026** tại tầng 26 Bitexco (chuyên đề bảo mật Cloud & cộng đồng Builder). | 21/11/2026 | 21/11/2026 | [Báo cáo Sự kiện 1](/vi/4-eventparticipated/4.1-event1/) |

### Kết quả đạt được Tuần 7

- Xác minh 225/225 bài kiểm thử offline đạt 100% và thu thập bộ bằng chứng Mốc 1 (`H-OFF-01`, `H-OFF-02`, `H-PKG-01`).
- Hoàn thành tham dự Sự kiện 1 và lưu ảnh check-in tại tầng 26 Bitexco.

### Tài liệu tham khảo

- [pytest Official Documentation](https://docs.pytest.org/en/stable/)
- [AWS Lambda Python Deployment Packages](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)
- [Terraform Validate CLI Reference](https://developer.hashicorp.com/terraform/cli/commands/validate)
