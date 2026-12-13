---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Tuần 10: Kiểm chứng Amazon Bedrock thật, Quay Video Demo & Sự kiện CloudOps (`07/12/2026 – 12/12/2026`)

### Mục tiêu Tuần 10

- Kiểm tra hạn mức Bedrock On-Demand bằng AWS Service Quotas và xác minh gọi thực tế `amazon.nova-lite-v1:0`.
- Kiểm chứng trọn vẹn 8 giai đoạn đầu-cuối (`Demo Lambda` → `Alarm` → `EventBridge` → `Bedrock` → `GitHub PR #2 / #3`).
- Quay Video Demo chạy thật và tham dự Sự kiện 3: **Cloud Mastery x FCAJ (CloudOps)** ngày `12/12`.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Kích hoạt lỗi `KeyError` trên `Demo Lambda`, kiểm chứng CloudWatch Alarm, EventBridge, SQS DLQ và email SNS. | 07/12/2026 | 07/12/2026 | [AWS Lambda Error Handling](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html) |
| Ngày 2 | Kiểm tra hạn mức Bedrock On-Demand bằng `aws service-quotas` và xác minh gọi thực tế `amazon.nova-lite-v1:0`. | 09/12/2026 | 09/12/2026 | [Amazon Bedrock Quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html) |
| Ngày 3 | Triển khai stack 27 tài nguyên lên tài khoản mở Bedrock và chạy thành công `MODEL_MODE = bedrock` (`11,5s`, mở PR #2). | 10/12/2026 | 10/12/2026 | [Amazon Bedrock Nova Models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html) |
| Ngày 4 | Tham dự **Cloud Mastery x FCAJ (CloudOps)** tại tầng 26 Bitexco (Shift-Left Security, Autonomous CloudOps, Transit Gateway, ARC Zonal Shift). | 12/12/2026 | 12/12/2026 | [Báo cáo Sự kiện 3](/vi/4-eventparticipated/4.3-event3/) |
| Ngày 5 | Quay Video Demo liền mạch (kích hoạt lỗi → Alarm đỏ → log Bedrock thật → PR #3 `Review required`) và tải lên YouTube. | 12/12/2026 | 12/12/2026 | [Video Live Demo](https://youtu.be/ckeLggEkzhs) |

### Kết quả đạt được Tuần 10

- Xác minh 100% Amazon Bedrock (`amazon.nova-lite-v1:0`) chạy thật tự mở GitHub PR #2 và PR #3 (diff `+1 -1`, `Review required`).
- Xuất bản Video Demo thực tế (`https://youtu.be/ckeLggEkzhs`) và hoàn thành Sự kiện 3 tại tầng 26 Bitexco.

### Tài liệu tham khảo

- [Quotas for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [Amazon Bedrock Model IDs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html)
- [Live End-to-End Demo Video](https://youtu.be/ckeLggEkzhs)
