---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Tuần 4: Kiến trúc Serverless hướng sự kiện & Nền tảng Amazon Bedrock (26/10/2026 – 30/10/2026)

### Mục tiêu Tuần 4

- Xây dựng hàm AWS Lambda Python 3.12 kèm IAM execution role phân quyền tối thiểu.
- Kết nối sự kiện CloudWatch Alarm tới Lambda bất đồng bộ thông qua Amazon EventBridge và SQS DLQ.
- Nghiên cứu cơ chế ghi có điều kiện trên DynamoDB và API Amazon Bedrock Converse.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ 2 | - Tìm hiểu mô hình thực thi AWS Lambda, IAM role, timeout và biến môi trường<br>- Thực hành viết và gọi thử hàm Lambda chạy trên Python 3.12 | 26/10/2026 | 26/10/2026 | https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html |
| Thứ 3 | - Tìm hiểu Amazon EventBridge event pattern và cơ chế định tuyến đích<br>- Thực hành bắt sự kiện đổi trạng thái CloudWatch Alarm để kích hoạt Lambda | 27/10/2026 | 27/10/2026 | https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html |
| Thứ 4 | - Tìm hiểu cơ chế retry bất đồng bộ của Lambda và hàng đợi Amazon SQS DLQ<br>- Thực hành tách riêng lỗi chuyển tiếp EventBridge với lỗi thực thi trong Lambda | 28/10/2026 | 28/10/2026 | https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html |
| Thứ 5 | - Tìm hiểu Amazon DynamoDB chế độ On-Demand, TTL và ghi có điều kiện<br>- Thực hành thiết kế cơ chế khóa điều phối (lease) chống xử lý trùng lặp | 29/10/2026 | 29/10/2026 | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html |
| Thứ 6 | - Tìm hiểu cách gọi mô hình AI trên Amazon Bedrock qua API Converse<br>- Nghiên cứu thiết kế prompt trả về JSON có cấu trúc và cách tính chi phí token | 30/10/2026 | 30/10/2026 | https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html |

### Kết quả đạt được Tuần 4

- Nắm vững mô hình kiến trúc Serverless hướng sự kiện kết hợp Lambda, EventBridge, SQS và DynamoDB.
- Sẵn sàng nền tảng tích hợp Amazon Bedrock vào quy trình tự động hóa CloudOps.

### Tài liệu tham khảo

- [AWS Lambda Developer Guide (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
