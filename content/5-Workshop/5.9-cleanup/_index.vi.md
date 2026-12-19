---
title: "Dọn dẹp tài nguyên"
date: 2026-12-19
weight: 9
chapter: false
pre: " <b> 5.9 </b> "
---

Sau khi hoàn thành workshop và không còn nhu cầu sử dụng hệ thống, bạn nên xóa toàn bộ tài nguyên đã tạo để tránh phát sinh chi phí ngoài ý muốn (đặc biệt là khóa **AWS KMS Customer Managed Key** có phí cố định hằng tháng).

Thực hiện xóa theo đúng thứ tự dưới đây để tránh lỗi phụ thuộc giữa các dịch vụ. Tất cả tài nguyên nằm ở Region **Singapore (ap-southeast-1)**, ngoại trừ CloudFront và AWS WAF nằm ở **Global / us-east-1**.

---

### 1. Xóa CloudFront Distribution và AWS WAF

1. Mở **Amazon CloudFront**, chọn distribution **ticketing-cdn**, bấm **Disable** và đợi trạng thái chuyển sang **Disabled** (mất vài phút).
2. Khi đã ở trạng thái Disabled, chọn lại distribution đó và bấm **Delete**.
3. Nếu bạn có tạo Web ACL riêng trên **AWS WAF** (Region Global / CloudFront), mở **WAF & Shield → Web ACLs**, chọn Web ACL tương ứng và bấm **Delete**.

---

### 2. Xóa API Gateway và các hàm Lambda

1. **API Gateway:** Mở **API Gateway**, chọn HTTP API **ticketing-api** → **Delete**.
2. **AWS Lambda:** Mở **Lambda → Functions**, lần lượt chọn và xóa 4 hàm:
   - ticketing-booking
   - ticketing-ticket
   - ticketing-notification
   - ticketing-checkin

---

### 3. Xóa SQS và SNS

1. **Amazon SQS:** Mở **SQS → Queues**, xóa 2 hàng đợi:
   - ticketing-ticket-issuance
   - ticketing-ticket-issuance-dlq
2. **Amazon SNS:** Mở **SNS → Topics**, xóa 2 topic (và các subscription đi kèm trong tab **Subscriptions**):
   - ticketing-ticket-issued
   - ticketing-ops-alerts

---

### 4. Xóa 3 bảng DynamoDB

Do ở mục 5.4 bạn đã bật **Deletion protection**, cần tắt tính năng này trước khi xóa:

1. Mở **DynamoDB → Tables**, lần lượt vào từng bảng: **ticketing-events**, **ticketing-bookings**, **ticketing-tickets**.
2. Vào tab **Additional settings** → mục **Deletion protection** → chọn **Turn off** → **Save changes**.
3. Quay lại danh sách bảng, chọn bảng và bấm **Delete** (có thể bỏ chọn tạo bản sao lưu on-demand backup để không tốn phí lưu trữ).

---

### 5. Xóa Cognito User Pool, SSM Parameter Store và SES

1. **Amazon Cognito:**
   - Mở User Pool của ứng dụng **ticketing-web**.
   - Vào **Branding → Domain**, nếu đã tạo Cognito domain thì chọn **Delete Cognito domain** trước.
   - Quay lại trang chi tiết User Pool, tắt Deletion protection (nếu đang bật) rồi chọn **Delete**.
2. **SSM Parameter Store:** Mở **Systems Manager → Parameter Store**, chọn tham số `/ticketing/origin-verify-secret` và bấm **Delete**.
3. **Amazon SES:** Mở **SES → Identities**, xóa các địa chỉ email thử nghiệm nếu không còn dùng.

---

### 6. Xóa CloudTrail, các S3 Bucket và CloudWatch

1. **AWS CloudTrail:** Mở **CloudTrail → Trails**, chọn trail **ticketing-trail** và bấm **Delete**.
2. **Amazon S3:** Mở **S3 → Buckets**, với cả bucket frontend (**ticketing-web-...**) và bucket lưu log CloudTrail:
   - Chọn bucket → bấm **Empty** để xóa toàn bộ dữ liệu bên trong.
   - Sau khi bucket trống, chọn lại bucket → bấm **Delete**.
3. **Amazon CloudWatch:**
   - Vào **Dashboards**, xóa dashboard **ticketing-ops**.
   - Vào **Alarms → All alarms**, chọn toàn bộ 9 alarm có tiền tố **ticketing-** và xóa.
   - Vào **Log Management → Log groups**, xóa 4 log group của Lambda (`/aws/lambda/ticketing-...`).

---

### 7. Lên lịch xóa khóa AWS KMS

> **Quan trọng:** Khóa Customer Managed Key có phí cố định hằng tháng nên cần lên lịch xóa ngay sau khi đã xóa các dịch vụ dùng khóa (DynamoDB, SQS, SNS).

1. Mở **AWS KMS → Customer managed keys**, chọn khóa **ticketing-key**.
2. Chọn **Key actions → Schedule key deletion**.
3. Đặt **Waiting period** là **7** ngày (mức tối thiểu), tích xác nhận rồi chọn **Schedule deletion**.
4. Khi khóa chuyển sang trạng thái **Pending deletion**, AWS sẽ ngừng tính phí khóa này.

---

### 8. Dọn dẹp IAM Role và kiểm tra cuối cùng

1. **IAM Roles:** Mở **IAM → Roles**, lọc theo từ khóa `ticketing` và xóa 4 role thực thi của Lambda (ticketing-booking-role-..., ticketing-ticket-role-..., ticketing-notification-role-..., ticketing-checkin-role-...).
   - Bạn nên giữ lại **IAM User admin-dev**, **Role ticketing-admin** và **AWS Budget ticketing-monthly-cost-budget** nếu tiếp tục sử dụng tài khoản AWS cho các bài thực hành sau.
2. **Rà soát tài nguyên còn sót:** Mở **AWS Resource Groups & Tag Editor → Tag Editor**, tìm theo tag `Project = ticketing` ở cả Region Singapore (ap-southeast-1) và N. Virginia (us-east-1) để đảm bảo không còn tài nguyên nào tồn tại.
3. **Kiểm tra hóa đơn:** Sau 24 giờ, mở **Billing and Cost Management** để xác nhận không còn chi phí phát sinh thêm.
