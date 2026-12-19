---
title: "AWS CloudTrail – Nhật ký kiểm toán"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 5.8.2 </b> "
---

### Tạo CloudTrail để ghi nhật ký quản trị

1. Mở **CloudTrail**, chọn **Trails**, rồi **Create trail**.
2. **Trail name:** `ticketing-trail`. **Storage location:** Create new S3 bucket, giữ tên mặc định.
3. **Additional Settings:**
   - **Log file SSE-KMS encryption:** bỏ chọn **Enable**, dùng mã hóa mặc định của S3 cho đơn giản.
   - **Log file validation:** Enabled.
   - Tắt SNS notification và CloudWatch Logs (CloudWatch Logs tốn thêm phí). Chọn **Next**.
4. **Choose log events:** giữ **Management events**, chọn **Read** và **Write**. Không bật Data events hay Insights (tốn thêm phí).
   > Lưu ý các lần gọi KMS (giải mã, sinh khóa) cũng là management event và sẽ khá nhiều. Nếu muốn giảm bớt, bạn có thể tích Exclude AWS KMS events, nhưng sẽ mất dấu vết việc dùng khóa. Với đồ án, cứ giữ mặc định.
5. Chọn **Next**, rồi **Create trail**. Trail tạo theo mặc định áp dụng cho mọi Region, nên giữ nguyên.
6. **Đặt thời hạn lưu log:** Mở bucket S3 vừa tạo (ở trang chi tiết trail, chọn tên bucket), tab **Management**, **Create lifecycle rule**, đặt tên `expire-90d`, áp dụng cho toàn bucket, chọn **Expire current versions of objects** sau `90` ngày. Nếu không, log tích lũy vô hạn và tốn tiền dần.
   ![S3 Lifecycle rule 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-34.png)
   ![S3 Lifecycle rule 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-35.png)

> Theo bảng giá hiện hành, bản sao đầu tiên của management events trong mỗi Region thường không tính phí và chi phí chủ yếu là lưu trữ S3, nhưng hãy xác nhận ở trang giá.

---

### Kiểm tra CloudTrail

Vào **Event history** trên menu của CloudTrail (giữ 90 ngày, không cần trail), lọc **Event source** bằng `kms.amazonaws.com`. Bạn phải thấy CreateKey và PutKeyPolicy vừa làm ở bước 5.8.1, cùng các sự kiện GenerateDataKey hoặc Decrypt sau khi bật mã hóa. Sự kiện có thể xuất hiện trễ vài phút tới vài chục phút. Khoảng 15 phút sau khi tạo trail, kiểm tra bucket S3 đã có thư mục AWSLogs/... chứa file log.

![CloudTrail Event history](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-36.png)

---

### Ghi lại
- Tên bucket S3 lưu log của CloudTrail.
