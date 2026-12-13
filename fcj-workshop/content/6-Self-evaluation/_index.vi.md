---
title: "Tự đánh giá"
date: 2026-12-13
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Tự đánh giá quá trình thực tập

Sau 3 tháng thực tập (`01/10/2026 – 01/01/2027`) tại chương trình **AWS First Cloud AI Journey (FCAJ)**, tôi tự đánh giá trung thực quá trình làm việc của bản thân theo đúng **08 tiêu chí đánh giá của FCAJ**:

| STT | Tiêu chí đánh giá | Mức đánh giá | Nhận xét chi tiết |
|---|---|---|---|
| 1 | **Kiến thức chuyên môn** | **Tốt** | Nắm vững và triển khai thực tế 10 dịch vụ AWS cốt lõi (Lambda, CloudWatch, EventBridge, DynamoDB, SQS, SNS, SSM Parameter Store, Amazon Bedrock, S3, AWS Budgets) cùng Terraform IaC với S3 remote state (`use_lockfile = true`). Viết và đăng tải Blog kỹ thuật số 2 về chẩn đoán lỗi EC2/ALB 502–504. |
| 2 | **Khả năng tự học & nghiên cứu** | **Tốt** | Chủ động tra cứu tài liệu chính thức AWS về Service Quotas, quy tắc tiền tố dự trữ SSM (`/aws`), API Bedrock Converse (`amazon.nova-lite-v1:0`), triển khai Hugo Workshop bằng GitHub Actions và 5 trụ cột AWS Well-Architected Framework. |
| 3 | **Tính chủ động trong công việc** | **Tốt** | Chủ động tạo kho lưu trữ GitHub thử nghiệm cô lập (`PhucTien2103/AWS-Self-Healing`), bật bảo vệ nhánh `main`, tìm giải pháp xử lý triệt để rào cản hạn mức Bedrock để chạy thật 100%, tự quay Video Demo đầu-cuối và thực hiện dọn dẹp tài nguyên an toàn trên cả 2 tài khoản AWS. |
| 4 | **Kỷ luật & tuân thủ quy định** | **Tốt** | Tuân thủ nghiêm túc nội quy văn phòng FCAJ tại Bitexco, tham gia đầy đủ các buổi lên văn phòng và 03 sự kiện cộng đồng; tuân thủ kỷ luật bảo mật (che toàn bộ Account ID 12 số trên 29 ảnh bằng chứng, không đưa `.tfvars`/`.tfstate`/token lên Git). |
| 5 | **Kỹ năng giao tiếp** | **Khá** | Trao đổi rõ ràng với trưởng nhóm, thành viên và mentor về tiến độ triển khai, lỗi phát sinh và bàn giao tài liệu; cần tiếp tục rèn luyện thêm khả năng thuyết trình kỹ thuật trực tiếp và phản xạ tiếng Anh chuyên ngành. |
| 6 | **Làm việc nhóm (Teamwork)** | **Tốt** | Phối hợp chặt chẽ cùng các thành viên nhóm (`Chau Võ Minh Danh`, `Nguyễn Huỳnh Tự`) trong việc thống nhất sơ đồ kiến trúc, hoàn thiện Proposal 8 mục, đăng đủ 03 bài Blog trên AWS Study Group và đóng gói báo cáo bàn giao chung. |
| 7 | **Năng lực giải quyết vấn đề** | **Tốt** | Xử lý có hệ thống nhiều lỗi thực tế trong quá trình triển khai: lỗi refspec Git, tách tham số trên Windows PowerShell 5.1, lỗi tải provider Terraform qua IPv6, giới hạn tên tham số `/aws` của SSM và xử lý hạn mức Amazon Bedrock. |
| 8 | **Đóng góp cho Workshop** | **Tốt** | Trực tiếp thực thi triển khai 27 tài nguyên Terraform lên AWS, thu thập và xử lý che thông tin nhạy cảm cho 29 ảnh bằng chứng AWS Console/GitHub, xác minh luồng Amazon Bedrock thật mở PR #2/#3, quay Video Demo và xuất bản trang Workshop song ngữ. |

---

### Tổng kết và định hướng cải thiện
- **Điểm mạnh:** Khả năng thực hành triển khai thực tế tốt với AWS Serverless, Terraform IaC, tư duy bảo mật kỹ lưỡng và kiên trì xử lý sự cố hạ tầng.
- **Điểm cần cải thiện:** Tiếp tục đào sâu kiến trúc đa tài khoản (AWS Organizations, Transit Gateway), quản trị container trên Amazon EKS và kiểm thử độ bền hệ thống bằng Chaos Engineering (AWS FIS).
