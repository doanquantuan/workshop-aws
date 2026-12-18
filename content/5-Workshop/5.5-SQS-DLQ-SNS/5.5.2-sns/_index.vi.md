---
title : "Tạo topic SNS và kiểm thử"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---
#### Tạo topic SNS
Topic gửi thông báo vé:
1. Mở **Simple Notification Service**, chọn **Topics**, **Create topic**.

![create-sns](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sns.png)

2. Type: **Standard**. Name: `ticketing-ticket-issued`. Giữ mặc định các mục khác,

![config-sns](/images/5-Workshop/5.5-SQS-DLQ-SNS/config-sns.png)

3. Thêm tag `Project = ticketing`, rồi **Create topic**. Ghi lại ARN.

![create-sns-issued](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sns-issued.png)

#### Tạo topic cảnh báo vận hành
1. Tạo topic Standard thứ hai tên `ticketing-ops-alerts` tương tự như trên.
2. Trong topic đó, chọn **Create subscription**: Protocol **Email**, Endpoint là email của bạn.

![create-sub](/images/5-Workshop/5.5-SQS-DLQ-SNS/create-sub.png)

![sns-email](/images/5-Workshop/5.5-SQS-DLQ-SNS/sns-email.png)

3. Mở email nhận được và bấm **Confirm subscription**. Trạng thái trong Console phải chuyển sang **Confirmed**.

Không bật mã hóa (SSE) cho topic `ticketing-ops-alerts`. Nếu bật với khóa do AWS quản lý, CloudWatch alarm sẽ không publish được vào topic. Phần mã hóa bằng khóa KMS riêng sau, khi đó sửa policy khóa đồng thời.
Chưa tạo subscription cho Notification Lambda, vì Lambda chưa tồn tại. Khi tạo Lambda, ta thêm trigger SNS và Console sẽ tự cấp quyền.

#### Kiểm tra SNS
1. Trong topic `ticketing-ticket-issued`, chọn **Create subscription** với Protocol **Email** và email của bạn, rồi xác nhận qua email.
2. Chọn **Publish message**, nhập **Subject Test** và Body bất kỳ, chọn **Publish**.

![publish-message](/images/5-Workshop/5.5-SQS-DLQ-SNS/publish-message.png)

![test-sns](/images/5-Workshop/5.5-SQS-DLQ-SNS/test-sns.png)

3. Email phải về trong vài giây.
4. Xóa subscription test này sau khi thử xong (vào tab **Subscriptions**, chọn **Delete**), vì khách thật sẽ không nhận thông báo qua đường này.
