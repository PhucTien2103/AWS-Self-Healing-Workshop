---
title: "Worklog Tuần 12"
date: 2026-12-13
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Tuần 12: Rà soát bảo mật, Tổng kết kỹ thuật & Hoàn tất thực tập (21/12/2026 – 01/01/2027)

### Mục tiêu Tuần 12

- Thực hiện rà soát lần cuối về chi phí AWS và thu hồi khóa truy cập IAM sau khi dọn dẹp tài nguyên.
- Hệ thống hóa các quyết định thiết kế kiến trúc, cơ chế bảo mật và bài học tối ưu chi phí.
- Hoàn tất rà soát tổng thể báo cáo và tổng kết kỳ thực tập 3 tháng.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Kiểm tra AWS Billing & Cost Explorer sau khi dọn dẹp để xác nhận không phát sinh chi phí ($0.00)<br>- Rà soát và thu hồi các khóa truy cập IAM tạm thời cùng token thử nghiệm | 21/12/2026 | 21/12/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html |
| Thứ 3 | - Đối chiếu tính đồng nhất giữa Đề xuất, Sơ đồ kiến trúc, các bước Workshop và Bảng chi phí<br>- Kiểm tra toàn bộ liên kết tài liệu tham khảo và trình bày song ngữ | 23/12/2026 | 24/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html |
| Thứ 4 | - Tổng hợp và hệ thống hóa các bài học kiến trúc trọng tâm:<br>&emsp; + Thiết kế IAM đặc quyền tối thiểu và SSM SecureString<br>&emsp; + Khóa chống trùng lặp DynamoDB và 2 hàng đợi SQS DLQ<br>&emsp; + Bộ kiểm duyệt bản vá Python và quy trình mở PR có con người duyệt | 28/12/2026 | 29/12/2026 | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html |
| Thứ 5 | - Rà soát tổng thể trang web Workshop đã xuất bản trên GitHub Pages<br>- Kiểm tra hiển thị toàn bộ hình ảnh, Video Demo nhúng và minh chứng sự kiện | 30/12/2026 | 30/12/2026 | https://docs.github.com/en/pages |
| Thứ 6 | - Nộp liên kết website Workshop hoàn chỉnh lên hệ thống FCAJ Portal<br>- Hoàn tất bàn giao và tổng kết kỳ thực tập 3 tháng | 01/01/2027 | 01/01/2027 | https://hcm-portal.awsfcaj.com/ |

### Kết quả đạt được Tuần 12

- Xác nhận tài khoản AWS an toàn, không phát sinh chi phí và đã thu hồi khóa tạm thời.
- Hoàn thiện báo cáo thực tập và Workshop song ngữ đạt chuẩn FCAJ.

### Tài liệu tham khảo

- [AWS Cost Explorer User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
