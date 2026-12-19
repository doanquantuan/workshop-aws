---
title : "SQS, DLQ và SNS"
date : 2026-12-18
weight : 5
chapter : false
pre : " <b> 5.5 </b> "
---

#### Tổng quan về tầng Messaging (SQS, DLQ & SNS)

Trong kiến trúc hướng sự kiện (event-driven) của hệ thống đặt vé, tầng Messaging giúp **tách rời (decouple)** bước tiếp nhận đơn đặt vé và bước phát hành vé/gửi email xác nhận. Nhờ đó, hệ thống phản hồi người dùng nhanh chóng ngay khi trừ vé thành công, hấp thụ tốt lưu lượng đột biến lúc mở bán và đảm bảo không thất lạc đơn hàng khi xảy ra lỗi tạm thời.

Phần này sử dụng hai dịch vụ nhắn tin được quản lý hoàn toàn của AWS:

- **Amazon SQS (Simple Queue Service):** Hàng đợi tin nhắn lưu trữ và chuyển tiếp yêu cầu phát vé bất đồng bộ giữa Booking Lambda và Ticket Lambda (ticketing-ticket-issuance). Chúng ta chọn loại **Standard** để đạt thông lượng cao (vì tính chống trùng đã được đảm bảo ở tầng DynamoDB).
- **Dead-Letter Queue (DLQ):** Hàng đợi chuyên biệt (ticketing-ticket-issuance-dlq) tự động tiếp nhận các message xử lý thất bại quá số lần thử lại quy định (maxReceiveCount = 5) và lưu giữ trong 14 ngày để đội vận hành điều tra, khắc phục và đẩy lại.
- **Amazon SNS (Simple Notification Service):** Dịch vụ pub/sub phân phối thông báo tức thời, được tách riêng thành 2 topic để không lẫn lộn giữa luồng nghiệp vụ và luồng vận hành:
  - **ticketing-ticket-issued:** Phát sự kiện khi vé đã được tạo thành công để kích hoạt Notification Lambda gửi email cho khách hàng.
  - **ticketing-ops-alerts:** Gửi cảnh báo vận hành qua email cho quản trị viên khi có sự cố (ví dụ khi DLQ xuất hiện message lỗi).

#### Nội dung thực hiện

Trong phần này, bạn sẽ lần lượt hoàn thành ba bước:

1. [Tạo hàng đợi SQS và DLQ](5.5.1-sqs/): Khởi tạo DLQ (ticketing-ticket-issuance-dlq), tạo hàng đợi chính (ticketing-ticket-issuance) với visibility timeout 180 giây, long polling 20 giây, gắn redrive policy và kiểm thử trực tiếp đường chuyển lỗi sang DLQ bằng AWS CloudShell.
2. [Tạo topic SNS và kiểm thử](5.5.2-sns/): Tạo hai topic Standard (ticketing-ticket-issued và ticketing-ops-alerts), đăng ký email nhận cảnh báo vận hành và kiểm tra luồng gửi thông báo.
3. [Cảnh báo CloudWatch cho DLQ](5.5.3-cloudwatch/): Tạo CloudWatch Alarm (ticketing-dlq-not-empty) theo dõi metric ApproximateNumberOfMessagesVisible > 0 trên DLQ và tự động gửi cảnh báo qua topic ticketing-ops-alerts.
