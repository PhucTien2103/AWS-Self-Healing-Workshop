---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Tuần 4: Kiến trúc Serverless hướng sự kiện (Lambda, EventBridge, DynamoDB, SQS) (`26/10/2026 – 30/10/2026`)

### Mục tiêu Tuần 4

- Phát triển hàm AWS Lambda Python 3.12 bằng `boto3` kèm IAM execution role phân quyền tối thiểu.
- Định tuyến sự kiện chuyển trạng thái CloudWatch Alarm qua Amazon EventBridge tới Lambda bất đồng bộ.
- Thiết kế chống chạy trùng lặp bằng điều kiện ghi DynamoDB và cô lập lỗi với hàng đợi SQS DLQ.

### Nhật ký công việc trong tuần

| Ngày | Công việc thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| Ngày 1 | Xây dựng và chạy thử hàm AWS Lambda Python 3.12, đọc nhật ký thực thi trên CloudWatch Logs. | 26/10/2026 | 26/10/2026 | [AWS Lambda Python Guide](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) |
| Ngày 2 | Tạo EventBridge rule lọc chính xác sự kiện đổi trạng thái `ALARM` của CloudWatch Alarm. | 27/10/2026 | 27/10/2026 | [Amazon EventBridge Rules](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html) |
| Ngày 3 | Cấu hình retry bất đồng bộ của Lambda (`2` lần) và đích nhận lỗi `on_failure` về hàng đợi SQS. | 28/10/2026 | 28/10/2026 | [Lambda Async Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html) |
| Ngày 4 | Thiết kế bảng DynamoDB On-Demand (`PAY_PER_REQUEST`) bật TTL và ghi khóa điều kiện (`attribute_not_exists`). | 29/10/2026 | 29/10/2026 | [DynamoDB Conditional Writes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) |
| Ngày 5 | Nghiên cứu API `converse` của Amazon Bedrock và kỹ thuật ép đầu ra định dạng JSON có cấu trúc. | 30/10/2026 | 30/10/2026 | [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |

### Kết quả đạt được Tuần 4

- Nắm vững cơ chế hoạt động thực tế của chuỗi Alarm → EventBridge → Lambda → SQS DLQ.
- Sẵn sàng toàn bộ khối kiến trúc Serverless nền tảng cho dự án AWS Self-Healing Agent.

### Tài liệu tham khảo

- [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
