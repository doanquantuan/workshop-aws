---
title: "KMS, CloudTrail & CloudWatch"
date: 2026-12-19
weight: 8
chapter: false
pre: " <b> 5.8 </b> "
---

#### Tổng quan về tầng Bảo mật, Kiểm toán & Giám sát

Phần này hoàn thiện lớp bảo vệ dữ liệu và khả năng quan sát vận hành (observability) cho toàn bộ hệ thống đặt vé bằng ba dịch vụ quản lý của AWS:

- **AWS KMS (Key Management Service):** Tạo khóa mã hóa do bạn tự quản lý (Customer Managed Key) với chế độ tự động xoay khóa, dùng để mã hóa dữ liệu tại chỗ cho SNS, SQS và DynamoDB.
- **AWS CloudTrail:** Ghi nhận toàn bộ lịch sử lệnh gọi API quản trị (management events) về S3 bucket kèm quy tắc hết hạn tự động để phục vụ kiểm toán và truy vết bảo mật.
- **Amazon CloudWatch:** Thiết lập thời hạn lưu log cho Lambda, cấu hình hệ thống cảnh báo (Alarms) cho Lambda/SQS/API Gateway gửi qua SNS, và dựng Dashboard vận hành tập trung.

> **Thứ tự thực hiện:** Làm lần lượt **KMS** → **CloudTrail** → **CloudWatch**. KMS phải đi trước vì CloudWatch alarm gửi cảnh báo qua topic SNS đã mã hóa và cần chính sách khóa cho phép. Vì vậy ở bước SNS trước đó chưa bật mã hóa topic ticketing-ops-alerts sớm.

> **Về chi phí:** Mỗi khóa KMS do bạn tự quản lý tốn một khoản cố định theo tháng, cộng phí theo số lần gọi (có hạn mức miễn phí). Số lần gọi tới KMS khá thấp vì DynamoDB lưu đệm khóa khoảng 5 phút mỗi lần. Hãy xem trang giá KMS, CloudTrail và CloudWatch hiện hành để có số chính xác.

#### Nội dung thực hiện

1. [AWS KMS – Mã hóa dữ liệu](5.8.1-kms/): Kiểm tra nền trước khi bật mã hóa, tạo khóa KMS ticketing-key, cấp quyền cho Lambda/CloudWatch và bật mã hóa cho SNS, SQS, DynamoDB.
2. [AWS CloudTrail – Nhật ký kiểm toán](5.8.2-cloudtrail/): Tạo trail ticketing-trail ghi nhận management events, cấu hình vòng đời S3 tự xóa log sau 90 ngày và kiểm tra Event history.
3. [Amazon CloudWatch – Log, Alarm & Dashboard](5.8.3-cloudwatch/): Giới hạn thời gian lưu log Lambda, tạo bộ CloudWatch Alarms cho Lambda/SQS/API Gateway, kiểm thử gửi email cảnh báo và dựng Dashboard ticketing-ops.
