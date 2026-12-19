---
title : "Tạo các hàm Lambda"
date : 2026-12-18
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---
Bước này tạo bốn hàm Lambda. Tôi đã quyết định ba điều, vì chúng ảnh hưởng đến code:
- API Gateway sẽ dùng HTTP API (rẻ hơn, có sẵn JWT authorizer cho Cognito). Code đọc thông tin người dùng theo định dạng của HTTP API, và client sẽ gửi ID token (vì chỉ ID token có email).
- Message SQS chỉ mang `bookingId`, sửa lại so với bước trước. Ticket Lambda đọc lại booking từ DynamoDB nên không tin dữ liệu trong hàng đợi, và message gọn hơn.
- Hàng đợi tự chữa lành. Nếu gửi SQS lỗi, booking vẫn ở `PENDING`. Khi client gửi lại cùng `bookingId`, Booking Lambda gửi lại message. Việc gửi trùng là an toàn vì Ticket Lambda idempotent.

Trước khi bắt đầu, trong bảng `ticketing-events` đảm bảo `evt-001` có `availableTickets = 20`, và bảng `ticketing-bookings` đã được xóa sạch dữ liệu test.

#### Chuẩn bị SES để gửi email
1. Mở **Amazon SES** (Region Singapore), chọn **Identities**, **Create identity**.

![create-identities](/images/5-Workshop/5.6-Lambda/create-identities.png)

2. Chọn **Email address**, nhập email của bạn (đây là địa chỉ gửi), rồi **Create identity**. Mở email xác minh và bấm link.

![email-address](/images/5-Workshop/5.6-Lambda/email-address.png)

Kết quả sau khi xác thực:

![email-verified](/images/5-Workshop/5.6-Lambda/email-verified.png)

3. Tạo thêm một identity cho email người nhận thử nghiệm (có thể là chính email đó). SES mới tạo ở chế độ sandbox, chỉ gửi được tới địa chỉ đã xác minh, vì vậy đủ cho giai đoạn test.

#### Cách tạo một hàm Lambda (áp dụng cho cả 4 hàm)
1. Mở **Lambda**, chọn **Create Event function**.

![create-lambda](/images/5-Workshop/5.6-Lambda/create-lambda.png)

2. Chọn **Author from scratch**, Điền tên hàm, Runtime **Python 3.15** (hoặc bản Python mới hơn đang được hỗ trợ).

![name-lambda](/images/5-Workshop/5.6-Lambda/name-lambda.png)

3. Architecture `arm64`, **Create function**.

![arm64](/images/5-Workshop/5.6-Lambda/arm64.png)

4. Tab **Code**: xóa nội dung `lambda_function.py`, dán code, chọn **Deploy**.
5. Tab **Configuration**:
   - General configuration: đặt Memory và Timeout theo từng hàm.
   - Environment variables: thêm các biến.
   - Permissions: bấm tên role, mở IAM, chọn **Add permissions**, **Create inline policy**, tab **JSON**, dán policy, đặt tên rồi tạo.
6. Sau lần chạy đầu tiên, vào **Monitor**, **View CloudWatch logs**, mở log group, chọn **Actions**, **Edit retention setting(s)** và đặt **1 month**. Mặc định log giữ vô hạn nên tốn tiền dần.

Trong các policy dưới đây, thay `<ACCOUNT_ID>` bằng ID tài khoản 12 chữ số, và `<QUEUE_ARN>`, `<TOPIC_ARN>` bằng ARN đã ghi ở bước trước.

Như vậy chúng ta đã nắm sơ lược về cách tạo hàm lambda, tiếp theo chúng ta đi chi tiết về cấu hình từng hàm.
