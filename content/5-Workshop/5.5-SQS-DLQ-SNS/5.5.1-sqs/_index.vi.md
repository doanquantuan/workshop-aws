---
title : "Tạo hàng đợi SQS và DLQ"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---
Bước này gồm hai hàng đợi SQS (hàng đợi chính và DLQ) và hai topic SNS. Một topic là `ticketing-ticket-issued` để thông báo vé đã phát hành. Topic còn lại là `ticketing-ops-alerts` để báo cho quản trị viên khi có lỗi. Tách topic như vậy để thông báo của khách và cảnh báo vận hành không lẫn nhau.

**Thiết kế trước khi làm**

| Thành phần | Cấu hình | Lý do |
| :--- | :--- | :--- |
| `ticketing-ticket-issuance-dlq` | Standard, lưu 14 ngày | Giữ message lỗi đủ lâu để điều tra và đẩy lại |
| `ticketing-ticket-issuance` | Standard, visibility timeout 180 giây, `maxReceiveCount` 5 | Lambda phát vé tối đa 30 giây (sẽ đặt sau), mà AWS khuyến nghị visibility timeout gấp ít nhất 6 lần timeout của Lambda |
| `ticketing-ticket-issued` (SNS) | Standard | Topic FIFO không gửi được email hay SMS |
| `ticketing-ops-alerts` (SNS) | Standard, đăng ký email của bạn | Nhận cảnh báo khi DLQ có message |

Tôi chọn SQS Standard thay vì FIFO vì ở tầng Ticket Lambda ta đã chống trùng bằng khóa `ticketId` và điều kiện `attribute_not_exists`. FIFO không cần thiết và có giới hạn thông lượng thấp hơn.

#### Tạo DLQ
DLQ phải có sẵn để gắn vào hàng đợi chính.
1. Mở **Simple Queue Service**, kiểm tra Region là Singapore, chọn **Create queue**.

![create-dlq](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-dlq.png)

2. Điền:
   - Type: **Standard**.
   - Name: `ticketing-ticket-issuance-dlq`.
   - Message retention period: **14 days**.
   - Các mục còn lại giữ mặc định (Encryption mặc định là SSE-SQS đã bật, giữ nguyên).

![config-dlq](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-dlq.png)

   - Tags: `Project = ticketing`.

3. Chọn **Create queue**. Ghi lại **ARN** của DLQ.

![create-dlq-q](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-dlq-q.png)

#### Tạo hàng đợi chính
1. Chọn **Create queue** lần nữa:
   - Type: **Standard**.
   - Name: `ticketing-ticket-issuance`.

![config_sqs](/images/5-Workshop/5.5-SQS-DLQ-SNS/config_sqs.png)

   - Visibility timeout: **180 seconds**.
   - Message retention period: giữ **4 days**.
   - Receive message wait time: **20 seconds** (long polling, ít request rỗng).
   - Encryption: giữ mặc định.

![config-sqs-2](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-sqs-2.png)

2. Kéo xuống Dead-letter queue, chọn **Enabled**:
   - Choose queue: chọn `ticketing-ticket-issuance-dlq`.
   - Maximum receives: `5`.

![choose-dlq](/images/5-Workshop/5.5-SQS-DLQ-SNS/choose-dlq.png)

3. Access policy giữ mặc định (Basic, chỉ chủ tài khoản gửi và nhận). Booking Lambda và Ticket Lambda sẽ được cấp quyền bằng IAM role ở bước Lambda, không cần sửa policy của hàng đợi.
4. **Create queue**. Ghi lại URL và ARN.

#### Kiểm tra hàng đợi và đường chuyển sang DLQ
Mở CloudShell và chạy (thay `<QUEUE_URL>` và `<DLQ_URL>` bằng URL đã ghi lại):
```bash
aws sqs send-message --queue-url <QUEUE_URL> --region ap-southeast-1 \
  --message-body '{"bookingId":"test-1","eventId":"evt-001","userId":"u1","quantity":1}'

for i in 1 2 3 4 5 6; do
  echo "lần $i:"
  aws sqs receive-message --queue-url <QUEUE_URL> --visibility-timeout 0 \
    --wait-time-seconds 2 --region ap-southeast-1 --query 'Messages[0].Body'
done
```
Tham số `--visibility-timeout 0` làm message hiện lại ngay sau mỗi lần nhận, mô phỏng Lambda xử lý lỗi liên tục. Kết quả đúng là 5 lần đầu in ra nội dung message, lần thứ 6 trả về `null`.

![test-sqs](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-sqs.png)

Sau đó kiểm tra DLQ:
```bash
aws sqs receive-message --queue-url <DLQ_URL> --region ap-southeast-1 \
  --wait-time-seconds 5 --query 'Messages[0].Body'
```
Phải thấy đúng message test.

![test-dlq](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-dlq.png)

Vậy đường chuyển lỗi hoạt động. Dọn lại bằng lệnh `aws sqs purge-queue --queue-url <DLQ_URL> --region ap-southeast-1`.
