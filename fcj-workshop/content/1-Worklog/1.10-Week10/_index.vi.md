---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Tuần 10: Kiểm chứng Amazon Bedrock thực tế, Video Demo & Sự kiện CloudOps (07/12/2026 – 12/12/2026)

### Mục tiêu Tuần 10

- Kiểm chứng đầu-cuối quy trình phát hiện lỗi, chuyển trạng thái CloudWatch Alarm, định tuyến EventBridge và cô lập SQS DLQ.
- Kiểm tra hạn mức Amazon Bedrock và xác minh Amazon Nova Lite chạy thật tự mở GitHub Pull Request.
- Quay Video Demo vận hành thực tế và tham dự sự kiện Cloud Mastery x FCAJ (CloudOps).

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Kích hoạt Demo Lambda tạo sự cố KeyError có kiểm soát<br>- Xác minh CloudWatch Alarm chuyển trạng thái (OK sang ALARM) và EventBridge điều phối | 07/12/2026 | 07/12/2026 | https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html |
| Thứ 3 | - Kiểm tra hạn mức dịch vụ Amazon Bedrock trên AWS Service Quotas tại us-east-1<br>- Kiểm thử gọi trực tiếp API Bedrock Converse với mô hình Amazon Nova Lite | 09/12/2026 | 09/12/2026 | https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html |
| Thứ 4 | - Chạy kiểm chứng toàn bộ chuỗi xử lý sự cố với Amazon Bedrock thực tế:<br>&emsp; + Đối chiếu nhật ký kiểm toán JSON trên CloudWatch Logs<br>&emsp; + Xác minh GitHub Pull Request tự động (diff +1/-1) và trạng thái Review required | 10/12/2026 | 11/12/2026 | https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html |
| Thứ 5 | - Tham dự Sự kiện 3: Cloud Mastery x FCAJ — CloudOps thực chiến (Tầng 26 Bitexco)<br>- Tiếp thu kiến thức về Shift-Left Security, Autonomous CloudOps, Transit Gateway và ARC Zonal Shift | 12/12/2026 | 12/12/2026 | /vi/4-eventparticipated/4.3-event3/ |
| Thứ 6 | - Quay Video Demo chạy thực tế liền mạch (kích hoạt lỗi, Alarm, log Bedrock, GitHub PR)<br>- Đăng tải Video Demo kèm mốc thời gian từng giai đoạn lên YouTube | 12/12/2026 | 12/12/2026 | https://youtu.be/ckeLggEkzhs |

### Kết quả đạt được Tuần 10

- Kiểm chứng thành công 100% Amazon Bedrock Nova Lite chạy thực tế và tự mở Pull Request trên GitHub.
- Xuất bản Video Demo thực tế và hoàn thành đủ 03 sự kiện cộng đồng theo yêu cầu FCAJ.

### Tài liệu tham khảo

- [Quotas for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [Amazon Bedrock Model IDs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html)
- [Live End-to-End Demo Video](https://youtu.be/ckeLggEkzhs)
