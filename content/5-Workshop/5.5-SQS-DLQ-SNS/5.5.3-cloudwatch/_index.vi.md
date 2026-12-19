---
title : "Cảnh báo CloudWatch cho DLQ"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.5.3 </b> "
---

#### Cảnh báo khi DLQ có message
Việc này thuộc tầng giám sát nhưng làm ngay cho gọn, và nó giúp bạn khỏi bỏ sót vé lỗi:
1. Mở **CloudWatch**, chọn **Alarms**, **Create alarm**, **Select metric**.

![config-alarm](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-alarm.png)

2. Chọn **SQS**, **Queue Metrics**, tìm dòng có QueueName là `ticketing-ticket-issuance-dlq` và metric **ApproximateNumberOfMessagesVisible**, rồi **Select metric**.

![queue-metric](/images/5-Workshop/5.5-SQS-DLQ-SNS/queue-metric.png)

3. Cấu hình Statistic là **Maximum**, Period **1 minute**, điều kiện **Greater than 0**, rồi **Next**.

![alarm-metric](/images/5-Workshop/5.5-SQS-DLQ-SNS/alarm-metric.png)

4. Ở Notification, chọn **In alarm**, **Select an existing SNS topic**, và chọn `ticketing-ops-alerts`.

![notification](/images/5-Workshop/5.5-SQS-DLQ-SNS/notification.png)

5. Đặt tên alarm `ticketing-dlq-not-empty` và tạo.

![name-alarm](/images/5-Workshop/5.5-SQS-DLQ-SNS/name-alarm.png)

Để thử, gửi một message vào DLQ bằng `aws sqs send-message --queue-url <DLQ_URL> ...` và chờ vài phút. Email cảnh báo sẽ về. Xong thì purge DLQ lại.

![noti-email](/images/5-Workshop/5.5-SQS-DLQ-SNS/noti-email.png)
