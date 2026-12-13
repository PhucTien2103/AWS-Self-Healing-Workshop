---
title: "Báo cáo thực tập"
date: 2026-12-13
weight: 1
chapter: false
---

# Báo cáo thực tập — AWS Self-Healing Agent

### Thông tin sinh viên

- **Họ và tên:** Phạm Phúc Tiến
- **Số điện thoại:** `0795865240`
- **Email:** `23110339@student.hcmute.edu.vn`
- **Trường:** Trường Đại học Công Nghệ Kỹ Thuật TP.HCM (HCMUTE)
- **Chuyên ngành:** Công nghệ phần mềm
- **Đơn vị thực tập:** Amazon Web Services Vietnam LLC — First Cloud AI Journey (FCAJ)
- **Vị trí thực tập:** FCJ Cloud Intern
- **Thời gian thực tập:** `01/10/2026 – 01/01/2027`
- **Địa điểm thực tập:** Tầng 26, Tòa nhà Bitexco, số 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
- **Quản lý chương trình (Program Manager):** Lữ Hoàn Thiện

---

### Tóm tắt dự án

**AWS Self-Healing Agent** là hệ thống **Serverless hướng sự kiện** triển khai trên AWS (`us-east-1`) và quản lý hoàn toàn bằng Terraform. Khi hàm Lambda được giám sát phát sinh lỗi cấu hình, hệ thống tự động thu thập log CloudWatch đã lọc thông tin nhạy cảm cùng các tệp allowlist trên GitHub, gọi **Amazon Bedrock (`amazon.nova-lite-v1:0`)** đề xuất bản vá tối thiểu, kiểm duyệt chặt chẽ qua các lớp bảo mật và mở **Pull Request trên GitHub chờ con người phê duyệt** — tuyệt đối không tự động merge hay triển khai trực tiếp vào production.

---

### Nội dung báo cáo

1. [Nhật ký công việc (Worklog)](1-worklog/)
2. [Bản đề xuất (Proposal)](2-proposal/)
3. [Các bài blogs đã đăng](3-blogsposted/)
4. [Các sự kiện đã tham gia](4-eventparticipated/)
5. [**Workshop: Hệ thống AWS Self-Healing Agent**](5-workshop/) *(Hướng dẫn thực hành song ngữ kèm bằng chứng triển khai thực tế trên AWS, Amazon Bedrock & GitHub)*
6. [Tự đánh giá](6-self-evaluation/)
7. [Chia sẻ và đóng góp ý kiến](7-feedback/)
