---
title: "Blog 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AI Gateway và cơ chế Fallback với Amazon Bedrock — Kiểm soát Token, giảm Throttling

- **Cộng đồng đăng tải:** [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)
- **Tác giả (Tài khoản Facebook):** Nguyễn Huỳnh Tự
- **Liên kết bài đăng Facebook:** [Xem bài viết gốc trên AWS Study Group](https://www.facebook.com/share/p/1J6CsTP9JP/)

---

### Tổng quan
Khi tích hợp AI vào ứng dụng, cách đơn giản nhất là để backend gọi trực tiếp Amazon Bedrock. Tuy nhiên, khi hệ thống có nhiều người dùng hoặc nhiều ứng dụng cùng truy cập model, cách triển khai này có thể phát sinh nhiều vấn đề như vượt quota, bị throttling, khó kiểm soát token, khó theo dõi chi phí và phụ thuộc hoàn toàn vào một nhà cung cấp.

Một hướng tiếp cận phù hợp hơn là xây dựng lớp **AI Gateway** nằm giữa ứng dụng và các dịch vụ AI. Gateway có thể được triển khai trên **Amazon ECS** hoặc **Amazon EC2**, đóng vai trò tiếp nhận request, kiểm tra chính sách, giới hạn lưu lượng, định tuyến request đến Amazon Bedrock và chuyển sang nhà cung cấp AI khác khi tuyến chính gặp sự cố.

![Kiến trúc tham chiếu AI Gateway với cơ chế Amazon Bedrock Fallback](/images/3-blogs/blog3-ai-gateway-bedrock.png)

---

### Vì sao không nên gọi trực tiếp Amazon Bedrock?

#### 1. Phân tán logic tích hợp
- Nếu mỗi ứng dụng tự gọi Bedrock, từng hệ thống sẽ phải tự xử lý các vấn đề như xác thực, retry, timeout, rate limiting, chọn model và ghi log.
- Khi muốn thay đổi model hoặc chuyển sang nhà cung cấp khác, doanh nghiệp phải sửa nhiều ứng dụng cùng lúc.
- **AI Gateway** giúp tập trung toàn bộ các logic này vào một lớp duy nhất. Ứng dụng chỉ cần gọi một API thống nhất mà không cần biết request phía sau được xử lý bởi Bedrock hay một provider dự phòng khác.

#### 2. Kiểm soát Throttling và Service Quota
- Amazon Bedrock có các quota liên quan đến số request, số token mỗi phút và mức sử dụng của từng model. Khi lưu lượng tăng đột biến hoặc nhiều ứng dụng cùng gửi request, Bedrock có thể trả về lỗi `ThrottlingException`.
- Gateway giảm nguy cơ này bằng cách áp dụng:
  - Rate limiting theo user hoặc ứng dụng.
  - Giới hạn số request đồng thời.
  - Hàng đợi khi lưu lượng tăng cao.
  - Retry với exponential backoff.
  - Giới hạn token đầu vào và đầu ra.
  - Từ chối request khi đã vượt ngân sách.
- Thay vì để Bedrock từ chối request một cách bị động, Gateway giúp doanh nghiệp chủ động điều tiết lưu lượng trước khi request đến model.

#### 3. Kiểm soát chi phí token
- Trong hệ thống AI, số lượng request không phản ánh chính xác chi phí. Một request có prompt ngắn và một request chứa lịch sử hội thoại dài có thể tiêu thụ lượng token chênh lệch rất lớn.
- Gateway có thể theo dõi:
  - Số token đầu vào.
  - Số token đầu ra.
  - Model được sử dụng.
  - User hoặc ứng dụng tạo request.
  - Tổng ngân sách token theo ngày hoặc tháng.
- Ví dụ, doanh nghiệp có thể đặt chính sách:
  - Ứng dụng thử nghiệm: giới hạn token thấp.
  - Ứng dụng production: quota riêng.
  - Tác vụ đơn giản: dùng model tiết kiệm.
  - Tác vụ phức tạp: cho phép dùng model cao cấp.

---

### Cơ chế Fallback hoạt động như thế nào?
Trong kiến trúc này, **Amazon Bedrock** là tuyến chính. Khi Bedrock gặp lỗi tạm thời, timeout, throttling liên tục hoặc model không khả dụng, Gateway có thể chuyển request sang nhà cung cấp AI bên thứ ba.

Luồng xử lý có thể gồm các bước:
1. Ứng dụng gửi request đến AI Gateway.
2. Gateway xác thực và kiểm tra quota.
3. Gateway gửi request đến Amazon Bedrock.
4. Nếu Bedrock trả kết quả thành công, Gateway trả response về ứng dụng.
5. Nếu xảy ra lỗi có thể phục hồi, Gateway thực hiện retry có giới hạn.
6. Nếu lỗi tiếp tục xảy ra, Gateway chuyển request sang provider dự phòng.
7. Gateway chuẩn hóa response trước khi trả về ứng dụng.

**Lưu ý quan trọng:** Fallback không nên được kích hoạt cho mọi loại lỗi. Các lỗi như timeout, lỗi mạng hoặc throttling tạm thời có thể được retry hoặc chuyển sang provider dự phòng. Trong khi đó, lỗi do request sai định dạng, model không tồn tại hoặc người dùng không có quyền truy cập thì cần được xử lý trực tiếp, không nên chuyển tuyến một cách máy móc.

---

### Circuit Breaker giúp tránh gửi request vào tuyến đang lỗi
Nếu Bedrock liên tục trả lỗi, Gateway không nên tiếp tục gửi request vào tuyến chính vì điều này có thể làm tăng thời gian chờ và tạo thêm áp lực cho hệ thống.

Circuit breaker thường có ba trạng thái:
- **Closed:** Bedrock hoạt động bình thường.
- **Open:** Bedrock đang lỗi nhiều, Gateway tạm thời chuyển request sang provider dự phòng.
- **Half-Open:** Gateway thử một số request nhỏ để kiểm tra Bedrock đã phục hồi hay chưa.

Cơ chế này giúp hạn chế *retry storm* và cải thiện thời gian phản hồi khi tuyến chính gặp sự cố. Tuy nhiên, cần lưu ý rằng model của Bedrock và model bên thứ ba có thể khác nhau về chất lượng, context window, cách tính token và định dạng API. Vì vậy, Gateway thường cần có lớp **adapter** để chuyển đổi request và response về một format thống nhất.

Fallback giúp tăng tính sẵn sàng, nhưng không đảm bảo hai model sẽ trả về kết quả hoàn toàn giống nhau.

---

### AWS Secrets Manager dùng để bảo vệ API Key
Khi gọi nhà cung cấp AI bên thứ ba, Gateway thường cần API key. Key này không nên được viết trực tiếp trong source code, Docker image hoặc file cấu hình được commit lên Git.

**AWS Secrets Manager** có thể được sử dụng để lưu trữ và quản lý các thông tin nhạy cảm như:
- API key của provider dự phòng.
- Endpoint riêng của nhà cung cấp.
- Thông tin cấu hình bảo mật.
- Secret phục vụ quá trình xoay vòng credential.

Gateway trên ECS có thể sử dụng **IAM Task Role** để đọc secret. Nếu triển khai trên EC2, ứng dụng có thể sử dụng **IAM Instance Profile**. Luồng xác thực có thể được tách thành hai cơ chế:
- **Amazon Bedrock:** `Gateway → IAM Role → Bedrock`
- **Provider bên thứ ba:** `Gateway → Secrets Manager → API key → Provider`

---

### CloudWatch giúp theo dõi toàn bộ luồng request
AI Gateway có thể gửi log và metrics về **Amazon CloudWatch** để theo dõi tình trạng hoạt động của hệ thống.

Một log request có thể bao gồm:
- Request ID.
- Provider được sử dụng.
- Model được chọn.
- Thời gian phản hồi.
- Số token đầu vào và đầu ra.
- Trạng thái thành công hoặc thất bại.
- Lý do kích hoạt fallback.
- Số lần retry.

Các metric quan trọng gồm:
- Tỷ lệ request thành công.
- Tỷ lệ throttling.
- Tỷ lệ fallback.
- Latency trung bình và p95.
- Số token tiêu thụ.
- Số request bị từ chối do vượt quota.
- Số lỗi từ Bedrock hoặc provider dự phòng.

---

### Khi nào nên sử dụng AI Gateway?
AI Gateway đặc biệt phù hợp trong các trường hợp:
- Nhiều ứng dụng cùng sử dụng AI.
- Doanh nghiệp cần quản lý quota và chi phí tập trung.
- Hệ thống yêu cầu khả năng fallback.
- Cần thay đổi model mà không sửa ứng dụng client.
- Cần thống kê token theo user, phòng ban hoặc ứng dụng.
- Có yêu cầu kiểm soát dữ liệu và audit log.
- Ứng dụng cần một API thống nhất cho nhiều nhà cung cấp AI.

Tuy nhiên, với một ứng dụng nhỏ hoặc hệ thống thử nghiệm có lưu lượng thấp, gọi trực tiếp Bedrock có thể vẫn là lựa chọn đơn giản và phù hợp hơn. AI Gateway sẽ trở nên có giá trị khi hệ thống bắt đầu phát sinh nhu cầu về scale, kiểm soát chi phí, bảo mật và tính sẵn sàng.

---

### Kết luận
AI Gateway không chỉ là một proxy chuyển tiếp request đến Amazon Bedrock. Đây là lớp kiểm soát tập trung giúp doanh nghiệp quản lý lưu lượng, quota, token, chi phí, bảo mật và khả năng chuyển đổi giữa nhiều nhà cung cấp AI.

Trong mô hình đề xuất, Amazon Bedrock đảm nhiệm tuyến chính, provider bên thứ ba đóng vai trò fallback, AWS Secrets Manager bảo vệ API key và CloudWatch cung cấp khả năng quan sát hệ thống.

Cách tiếp cận này giúp ứng dụng không bị phụ thuộc trực tiếp vào một model hoặc một nhà cung cấp duy nhất. Tuy nhiên, trước khi triển khai production, doanh nghiệp vẫn cần đánh giá kỹ chi phí, chất lượng giữa các model, yêu cầu bảo mật dữ liệu và chính sách tuân thủ khi sử dụng provider bên thứ ba.

---

### Nguồn tham khảo
- [AWS — Quotas for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [AWS — How Amazon Bedrock Counts Tokens](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html)
- [AWS — Optimize Your Applications for Scale and Reliability on Amazon Bedrock](https://aws.amazon.com/vi/blogs/machine-learning/optimize-your-applications-for-scale-and-reliability-on-amazon-bedrock/)
- [AWS — Improve Operational Visibility for Inference Workloads on Amazon Bedrock](https://aws.amazon.com/vi/blogs/machine-learning/improve-operational-visibility-for-inference-workloads-on-amazon-bedrock-with-new-cloudwatch-metrics-for-ttft-and-estimated-quota-consumption/)
- [AWS — AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS — Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
