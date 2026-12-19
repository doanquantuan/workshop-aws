---
title: "AWS KMS – Mã hóa dữ liệu"
date: 2026-12-19
weight: 1
chapter: false
pre: " <b> 5.8.1 </b> "
---

### Bước 0: Test nền trước khi đổi gì

Chạy một lượt đặt vé qua CloudFront (lấy lại token nếu quá 1 giờ):

```bash
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"
```

Phải ra **202**, booking về **CONFIRMED** và có email. Nếu chưa được thì sửa xong phần đó rồi mới sang các bước dưới. Làm vậy nếu hỏng sau khi bật mã hóa, ta biết chắc nguyên nhân nằm ở KMS.

---

### Bước 1: Tạo khóa KMS

1. Mở **Key Management Service (KMS)**, kiểm tra Region là **Singapore (ap-southeast-1)**, chọn **Customer managed keys**, rồi **Create key**.
   ![Create KMS key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-1.png)
2. Cấu hình khóa:
   - **Key type:** Symmetric
   - **Key usage:** Encrypt and decrypt
   - **Advanced options:** Key material origin KMS, Regionality Single-Region key. Chọn **Next**.
   ![Key type configuration](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-2.png)
   ![Advanced options](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-3.png)
   ![Single-Region key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-4.png)
3. **Alias:** `ticketing-key`, thêm mô tả.
   ![Alias ticketing-key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-5.png)
4. Chọn **Add tag**, thêm tag `Project = ticketing`. Chọn **Next**.
   ![Add tag](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-6.png)
5. **Key administrators:** chọn user **admin-dev**. Giữ nguyên các mặc định khác. Chọn **Next**.
   ![Key administrators 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-7.png)
   ![Key administrators 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-8.png)
6. **Key users** (quyền dùng khóa): chọn ba role của Lambda, lọc theo `ticketing` cho dễ thấy:
   - ticketing-booking-role-...
   - ticketing-ticket-role-...
   - ticketing-checkin-role-...
   ![Key users](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-9.png)

   Notification Lambda không cần quyền này, vì SNS tự giao tin cho nó. Wizard sẽ tự ghi các quyền mã hóa, giải mã và sinh khóa dữ liệu cho ba role vào chính sách khóa, nên bạn không phải sửa policy IAM từng role. Chọn **Next**, kiểm tra rồi **Finish**.
   ![Review and Finish 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-10.png)
   ![Review and Finish 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-11.png)
   ![Review and Finish 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-12.png)

7. Mở khóa vừa tạo, tab **Key material and rotations**, trong **Automatic key rotation**, chọn **Edit**.
   ![Edit Automatic key rotation](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-13.png)
8. Chọn **Enable**, rồi **Save**. Ghi lại **Key ARN**.
   ![Enable rotation](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-14.png)

9. **Thêm quyền cho CloudWatch alarm:** Vẫn trong khóa đó, tab **Key policy**, chọn **Policy View (JSON)**, chọn **Edit**. Thêm statement sau vào mảng Statement (nhớ dấu phẩy ngăn cách với statement phía trên), thay ACCOUNT_ID bằng ID tài khoản 12 chữ số:

```json
{
  "Sid": "AllowCloudWatchAlarmsToUseKey",
  "Effect": "Allow",
  "Principal": {"Service": "cloudwatch.amazonaws.com"},
  "Action": ["kms:Decrypt", "kms:GenerateDataKey*"],
  "Resource": "*",
  "Condition": {"StringEquals": {"aws:SourceAccount": "ACCOUNT_ID"}}
}
```

   ![Key policy JSON](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-15.png)

   Chọn **Save changes**. Nếu về sau email cảnh báo (ở mục 5.8.3) không tới, hãy thử xóa khối Condition này trước tiên, vì đó là chỗ dễ lệch nhất.

---

### Bước 2: Bật mã hóa cho SNS, SQS, DynamoDB

Đã có quyền ở Bước 1 nên làm lần lượt như sau:

- **SNS (2 topic):** Mở topic, chọn **Edit**, mục **Encryption** chọn **Enable encryption**, chọn khóa **ticketing-key** từ danh sách, rồi **Save changes**. Làm cho cả **ticketing-ticket-issued** và **ticketing-ops-alerts**.
  ![SNS Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-16.png)
  ![SNS Encryption 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-17.png)
  ![SNS Encryption 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-18.png)

- **SQS (2 hàng đợi):** Mở hàng đợi, chọn **Edit**, mục **Encryption** chọn **Enabled**, loại khóa **SSE-KMS**, chọn khóa của tôi (**ticketing-key**), giữ **Data key reuse period** là 5 minutes, rồi **Save**. Làm cho **ticketing-ticket-issuance** và **ticketing-ticket-issuance-dlq**. Dùng cùng một khóa cho cả hai để việc chuyển message sang DLQ không gặp trở ngại.
  ![SQS Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-19.png)
  ![SQS Encryption 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-20.png)
  ![SQS Encryption 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-21.png)

- **DynamoDB (3 bảng):** Mở bảng, tab **Additional settings**, mục **Encryption**, chọn **Manage encryption**, rồi **Customer managed key**, chọn **ticketing-key** và **Save changes**. Làm cho **ticketing-events**, **ticketing-bookings**, **ticketing-tickets**. Bảng vẫn ở trạng thái Active trong lúc đổi khóa, nhưng thay đổi có thể mất vài phút mới hoàn tất.
  ![DynamoDB Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-22.png)

**Kiểm tra sau khi bật mã hóa:** Chạy lại đúng bài test ở Bước 0 với BID mới. Kết quả phải giống hệt: **202**, booking **CONFIRMED**, có email, hai hàng đợi trống. Đợi tới 5 phút nếu thấy lỗi thoáng qua, vì khóa dữ liệu đang được đệm.

| Lỗi trong log | Nguyên nhân | Cách xử lý |
| :--- | :--- | :--- |
| AccessDeniedException nhắc tới kms: ở Lambda | Role chưa là key user | KMS → khóa → tab **Key policy**, xem role có trong danh sách key users không, nếu thiếu thì thêm |
| Booking PENDING mãi, không có ticket | Ticket Lambda không giải mã được hàng đợi | Kiểm tra role ticket có trong key users |
| Lỗi tương tự khi đọc bảng ở Console | Quyền của user bạn đang đăng nhập | Admin đã có AdministratorAccess nên thường không gặp |

> Nếu bí, quay lại tắt mã hóa KMS ở từng dịch vụ cũng được, hệ thống tiếp tục chạy như cũ.

---

### Ghi lại
- Key ARN của **ticketing-key** và nơi lưu chính sách khóa.
