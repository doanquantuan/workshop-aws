---
title : "Giới thiệu"
date : 2026-12-18
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

### Tổng quan về workshop

**Hệ thống đặt vé sự kiện và check-in trên AWS (Serverless)**

Workshop này hướng dẫn xây dựng một hệ thống đặt vé sự kiện và check-in hoàn chỉnh trên nền tảng AWS. Hệ thống tập trung giải quyết ba bài toán cốt lõi của mọi nền tảng bán vé trực tuyến trong thực tế:

- **Không bán quá số vé hiện có (Chống overselling):** Khi nhiều người dùng cùng đặt vé tại một thời điểm, số lượng vé còn lại vẫn được trừ chính xác nhờ cập nhật có điều kiện (conditional update) trên DynamoDB.
- **Không phát hành vé trùng lặp (Idempotency):** Việc xử lý đặt vé và phát vé bất đồng bộ qua hàng đợi đảm bảo ngay cả khi người dùng gửi lại yêu cầu hoặc hệ thống thử lại (retry), mỗi giao dịch chỉ tạo ra đúng số vé hợp lệ.
- **Mỗi vé chỉ sử dụng một lần tại cổng vào:** Quy trình check-in kiểm tra và cập nhật trạng thái vé nguyên tử, ngăn chặn việc quét lại vé đã sử dụng.

Toàn bộ hệ thống được thiết kế theo **kiến trúc Serverless (phi máy chủ)** sử dụng các dịch vụ quản lý của AWS, giúp loại bỏ gánh nặng vận hành hạ tầng, tự động mở rộng theo lưu lượng truy cập và tối ưu chi phí (gần như bằng 0 trong hạn mức Free Tier ở quy mô workshop).

---

### Kiến trúc tổng thể

![Sơ đồ kiến trúc tổng thể](/images/5-Workshop/5.1-Workshop-overview/architecture1.png)

Hệ thống được phân chia thành các tầng rõ ràng, mỗi tầng đảm nhiệm một vai trò riêng biệt:

| Tầng | Dịch vụ AWS | Vai trò |
| :--- | :--- | :--- |
| **Client** | Trình duyệt web | Giao diện cho Khách hàng (đặt vé), Nhân viên (check-in) và Quản trị viên (quản lý sự kiện) |
| **Frontend & Edge** | Amazon S3, Amazon CloudFront, AWS WAF | Lưu trữ và phân phối website tĩnh, làm điểm truy cập duy nhất cho API, chặn tấn công phổ biến và giới hạn tốc độ (rate limiting) |
| **Định danh & Phân quyền** | Amazon Cognito | Xác thực người dùng và phân quyền theo nhóm (customer, staff, admin) thông qua JWT |
| **Application** | Amazon API Gateway (HTTP API), AWS Lambda | Xác thực JWT, định tuyến API và chạy 4 hàm xử lý chính: **booking** (đặt vé), **ticket** (phát vé), **notification** (gửi thông báo), **checkin** (soát vé) |
| **Data & Messaging** | Amazon DynamoDB, Amazon SQS (+ DLQ), Amazon SNS, Amazon SES | Lưu trữ dữ liệu sự kiện/đơn hàng/vé, hàng đợi phát vé bất đồng bộ kèm Dead-Letter Queue, điều phối sự kiện và gửi email xác nhận |
| **Bảo mật & Giám sát** | AWS KMS, AWS CloudTrail, Amazon CloudWatch, AWS IAM | Mã hóa dữ liệu bằng Customer Managed Key, ghi nhật ký kiểm toán (audit), thiết lập alarm/dashboard giám sát và phân quyền tối thiểu (least privilege) |

---

### Luồng hoạt động chính

1. **Luồng đặt vé & phát vé bất đồng bộ:**
   - Người dùng đăng nhập qua **Cognito** để nhận ID token và gửi yêu cầu đặt vé qua **CloudFront + WAF** tới **API Gateway**.
   - **API Gateway** xác thực JWT và chuyển yêu cầu đến **Booking Lambda**.
   - **Booking Lambda** trừ số lượng vé còn lại trong **DynamoDB**, lưu đơn hàng ở trạng thái **PENDING**, rồi đẩy mã đơn hàng (bookingId) vào hàng đợi **SQS** và trả phản hồi nhanh cho người dùng (202 Accepted).
   - **Ticket Lambda** đọc message từ **SQS**, phát hành vé một cách idempotent, cập nhật đơn hàng sang **CONFIRMED** và phát sự kiện tới **SNS**. Nếu xử lý lỗi quá số lần quy định, message sẽ chuyển sang **DLQ** để cảnh báo.
   - **Notification Lambda** nhận sự kiện từ **SNS** và gửi email xác nhận vé cho khách hàng qua **Amazon SES**.

2. **Luồng check-in tại cổng sự kiện:**
   - Nhân viên (nhóm **staff**) gửi mã vé qua **CloudFront + WAF** → **API Gateway** → **Check-in Lambda**.
   - **Check-in Lambda** xác minh tính hợp lệ và cập nhật trạng thái vé sang đã sử dụng trong **DynamoDB** trong một thao tác nguyên tử, đảm bảo mỗi vé chỉ qua cổng duy nhất một lần.

---

### Nội dung chính của workshop

Workshop được triển khai tuần tự từ nền tảng bảo mật đến từng tầng kiến trúc (chủ yếu tại Region **Singapore ap-southeast-1**, riêng AWS WAF cho CloudFront tại **us-east-1**):

1. **5.2 – Chuẩn bị:** Bảo vệ tài khoản root, thiết lập IAM User/Role với MFA & quyền tối thiểu, cấu hình AWS Budget và quy ước đặt tên tài nguyên.
2. **5.3 – Amazon Cognito:** Khởi tạo User Pool, nhóm phân quyền và kiểm thử luồng đăng nhập lấy JWT token.
3. **5.4 – Amazon DynamoDB:** Thiết kế và tạo các bảng dữ liệu (ticketing-events, ticketing-bookings, ticketing-tickets).
4. **5.5 – SQS, DLQ & SNS:** Thiết lập hàng đợi phát vé bất đồng bộ, Dead-Letter Queue, các SNS topic thông báo và cảnh báo vận hành.
5. **5.6 – AWS Lambda & SES:** Xác minh Amazon SES và triển khai 4 hàm Lambda cốt lõi (booking, ticket, notification, checkin).
6. **5.7 – API Gateway, CloudFront, WAF & S3:** Dựng HTTP API gắn Cognito JWT Authorizer, bảo vệ qua CloudFront + WAF (X-Origin-Verify, rate limiting) và triển khai giao diện tĩnh trên S3.
7. **5.8 – KMS, CloudTrail & CloudWatch:** Bật mã hóa đầu cuối bằng KMS cho DynamoDB/SQS/SNS, cấu hình CloudTrail audit log, thiết lập bộ CloudWatch Alarms và Dashboard vận hành.
8. **5.9 – Dọn dẹp tài nguyên:** Xóa toàn bộ tài nguyên đã triển khai theo đúng thứ tự an toàn và lên lịch xóa khóa KMS để tránh phát sinh chi phí.

---

### Mục tiêu đạt được

Sau khi hoàn thành workshop, bạn sẽ nắm vững cách:
- Thiết kế và triển khai một ứng dụng **Serverless Event-Driven** hoàn chỉnh trên AWS.
- Xử lý bài toán đồng thời cao (concurrency), chống overselling và đảm bảo tính **idempotent** với DynamoDB và SQS.
- Áp dụng bảo mật đa lớp: IAM Least Privilege, Cognito JWT, AWS WAF, CloudFront Origin Verification và mã hóa dữ liệu với AWS KMS.
- Xây dựng hệ thống giám sát và kiểm toán thực tế với CloudWatch Logs, Alarms, Dashboard và CloudTrail.
