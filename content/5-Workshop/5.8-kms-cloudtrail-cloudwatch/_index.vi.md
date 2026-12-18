---
title: "KMS, CloudTrail & CloudWatch"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8 </b> "
---

Tầng 5 làm theo thứ tự: **KMS** → bật mã hóa cho **SNS, SQS và DynamoDB** → **CloudTrail** → **CloudWatch**. KMS phải đi trước vì CloudWatch alarm gửi cảnh báo qua topic SNS đã mã hóa, và cần chính sách khóa cho phép. Vì vậy ở bước SNS trước đó chưa bật mã hóa topic `ticketing-ops-alerts` sớm.

> **Về chi phí:** Mỗi khóa KMS do bạn tự quản lý tốn một khoản cố định theo tháng, cộng phí theo số lần gọi (có hạn mức miễn phí). Số lần gọi tới KMS khá thấp vì DynamoDB lưu đệm khóa khoảng 5 phút mỗi lần. Hãy xem trang giá KMS, CloudTrail và CloudWatch hiện hành để có số chính xác.

---

### Bước 0: Test nền trước khi đổi gì

Chạy một lượt đặt vé qua CloudFront (lấy lại token nếu quá 1 giờ):

```bash
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"
```

Phải ra `202`, booking về `CONFIRMED` và có email. Nếu chưa được thì sửa xong phần đó rồi mới sang các bước dưới. Làm vậy nếu hỏng sau khi bật mã hóa, ta biết chắc nguyên nhân nằm ở KMS.

---

### Bước 1: Tạo khóa KMS

1. Mở **Key Management Service (KMS)**, kiểm tra Region là **Singapore (`ap-southeast-1`)**, chọn **Customer managed keys**, rồi **Create key**.
   ![Create KMS key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-1.png)
2. Cấu hình khóa:
   - **Key type:** `Symmetric`
   - **Key usage:** `Encrypt and decrypt`
   - **Advanced options:** Key material origin `KMS`, Regionality `Single-Region key`. Chọn **Next**.
   ![Key type configuration](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-2.png)
   ![Advanced options](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-3.png)
   ![Single-Region key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-4.png)
3. **Alias:** `ticketing-key`, thêm mô tả.
   ![Alias ticketing-key](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-5.png)
4. Chọn **Add tag**, thêm tag `Project = ticketing`. Chọn **Next**.
   ![Add tag](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-6.png)
5. **Key administrators:** chọn user `admin-dev`. Giữ nguyên các mặc định khác. Chọn **Next**.
   ![Key administrators 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-7.png)
   ![Key administrators 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-8.png)
6. **Key users** (quyền dùng khóa): chọn ba role của Lambda, lọc theo `ticketing` cho dễ thấy:
   - `ticketing-booking-role-...`
   - `ticketing-ticket-role-...`
   - `ticketing-checkin-role-...`
   ![Key users](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-9.png)

   Notification Lambda không cần quyền này, vì SNS tự giao tin cho nó. Wizard sẽ tự ghi các quyền mã hóa, giải mã và sinh khóa dữ liệu cho ba role vào chính sách khóa, nên bạn không phải sửa policy IAM từng role. Chọn **Next**, kiểm tra rồi **Finish**.
   ![Review and Finish 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-10.png)
   ![Review and Finish 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-11.png)
   ![Review and Finish 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-12.png)

7. Mở khóa vừa tạo, tab **Key material and rotations**, trong **Automatic key rotation**, chọn **Edit**.
   ![Edit Automatic key rotation](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-13.png)
8. Chọn **Enable**, rồi **Save**. Ghi lại **Key ARN**.
   ![Enable rotation](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-14.png)

9. **Thêm quyền cho CloudWatch alarm:** Vẫn trong khóa đó, tab **Key policy**, chọn **Policy View (JSON)**, chọn **Edit**. Thêm statement sau vào mảng `Statement` (nhớ dấu phẩy ngăn cách với statement phía trên), thay `ACCOUNT_ID` bằng ID tài khoản 12 chữ số:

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

   Chọn **Save changes**. Nếu về sau email cảnh báo (Bước 4.3) không tới, hãy thử xóa khối `Condition` này trước tiên, vì đó là chỗ dễ lệch nhất.

---

### Bước 2: Bật mã hóa cho SNS, SQS, DynamoDB

Đã có quyền ở Bước 1 nên làm lần lượt như sau:

- **SNS (2 topic):** Mở topic, chọn **Edit**, mục **Encryption** chọn **Enable encryption**, chọn khóa `ticketing-key` từ danh sách, rồi **Save changes**. Làm cho cả `ticketing-ticket-issued` và `ticketing-ops-alerts`.
  ![SNS Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-16.png)
  ![SNS Encryption 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-17.png)
  ![SNS Encryption 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-18.png)

- **SQS (2 hàng đợi):** Mở hàng đợi, chọn **Edit**, mục **Encryption** chọn **Enabled**, loại khóa `SSE-KMS`, chọn khóa của tôi (`ticketing-key`), giữ **Data key reuse period** `5 minutes`, rồi **Save**. Làm cho `ticketing-ticket-issuance` và `ticketing-ticket-issuance-dlq`. Dùng cùng một khóa cho cả hai để việc chuyển message sang DLQ không gặp trở ngại.
  ![SQS Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-19.png)
  ![SQS Encryption 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-20.png)
  ![SQS Encryption 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-21.png)

- **DynamoDB (3 bảng):** Mở bảng, tab **Additional settings**, mục **Encryption**, chọn **Manage encryption**, rồi **Customer managed key**, chọn `ticketing-key` và **Save changes**. Làm cho `ticketing-events`, `ticketing-bookings`, `ticketing-tickets`. Bảng vẫn ở trạng thái `Active` trong lúc đổi khóa, nhưng thay đổi có thể mất vài phút mới hoàn tất.
  ![DynamoDB Encryption 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-22.png)

**Kiểm tra sau khi bật mã hóa:** Chạy lại đúng bài test ở Bước 0 với `BID` mới. Kết quả phải giống hệt: `202`, booking `CONFIRMED`, có email, hai hàng đợi trống. Đợi tới 5 phút nếu thấy lỗi thoáng qua, vì khóa dữ liệu đang được đệm.

| Lỗi trong log | Nguyên nhân | Cách xử lý |
| :--- | :--- | :--- |
| `AccessDeniedException` nhắc tới `kms:` ở Lambda | Role chưa là key user | KMS → khóa → tab **Key policy**, xem role có trong danh sách key users không, nếu thiếu thì thêm |
| Booking `PENDING` mãi, không có ticket | Ticket Lambda không giải mã được hàng đợi | Kiểm tra role ticket có trong key users |
| Lỗi tương tự khi đọc bảng ở Console | Quyền của user bạn đang đăng nhập | Admin đã có `AdministratorAccess` nên thường không gặp |

> Nếu bí, quay lại tắt mã hóa KMS ở từng dịch vụ cũng được, hệ thống tiếp tục chạy như cũ.

---

### Bước 3: CloudTrail

1. Mở **CloudTrail**, chọn **Trails**, rồi **Create trail**.
2. **Trail name:** `ticketing-trail`. **Storage location:** `Create new S3 bucket`, giữ tên mặc định.
3. **Additional Settings:**
   - **Log file SSE-KMS encryption:** bỏ chọn **Enable**, dùng mã hóa mặc định của S3 cho đơn giản.
   - **Log file validation:** `Enabled`.
   - Tắt SNS notification và CloudWatch Logs (CloudWatch Logs tốn thêm phí). Chọn **Next**.
4. **Choose log events:** giữ **Management events**, chọn **Read** và **Write**. Không bật Data events hay Insights (tốn thêm phí).
   > Lưu ý các lần gọi KMS (giải mã, sinh khóa) cũng là management event và sẽ khá nhiều. Nếu muốn giảm bớt, bạn có thể tích `Exclude AWS KMS events`, nhưng sẽ mất dấu vết việc dùng khóa. Với đồ án, cứ giữ mặc định.
5. Chọn **Next**, rồi **Create trail**. Trail tạo theo mặc định áp dụng cho mọi Region, nên giữ nguyên.
6. **Đặt thời hạn lưu log:** Mở bucket S3 vừa tạo (ở trang chi tiết trail, chọn tên bucket), tab **Management**, **Create lifecycle rule**, đặt tên `expire-90d`, áp dụng cho toàn bucket, chọn **Expire current versions of objects** sau `90` ngày. Nếu không, log tích lũy vô hạn và tốn tiền dần.
   ![S3 Lifecycle rule 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-34.png)
   ![S3 Lifecycle rule 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-35.png)

> Theo bảng giá hiện hành, bản sao đầu tiên của management events trong mỗi Region thường không tính phí và chi phí chủ yếu là lưu trữ S3, nhưng hãy xác nhận ở trang giá.

**Kiểm tra:** Vào **Event history** trên menu của CloudTrail (giữ 90 ngày, không cần trail), lọc **Event source** bằng `kms.amazonaws.com`. Bạn phải thấy `CreateKey` và `PutKeyPolicy` vừa làm, cùng các sự kiện `GenerateDataKey` hoặc `Decrypt` sau khi bật mã hóa. Sự kiện có thể xuất hiện trễ vài phút tới vài chục phút. Khoảng 15 phút sau khi tạo trail, kiểm tra bucket S3 đã có thư mục `AWSLogs/...` chứa file log.
![CloudTrail Event history](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-36.png)

---

### Bước 4: CloudWatch

#### 4.1. Đặt thời hạn lưu log
Mở **CloudWatch**, vào **Log Management**, chọn **Log groups**. Với các nhóm `/aws/lambda/ticketing-...` (bốn nhóm), chọn từng nhóm hoặc tích hết, rồi **Actions** → **Edit retention setting(s)**, đặt `1 month`.
![Log groups retention 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-37.png)
![Log groups retention 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-38.png)

#### 4.2. Alarm cho Lambda, SQS (làm bằng CloudShell cho nhanh)

Đặt biến, thay giá trị mẫu bằng giá trị thật (không có dấu `< >`):

```bash
REGION=ap-southeast-1
OPS_TOPIC=<TICKETING_OPS_ALERTS_ARN>
```

Alarm lỗi cho cả bốn Lambda:

```bash
for f in booking ticket checkin notification; do
  aws cloudwatch put-metric-alarm \
    --alarm-name "ticketing-lambda-errors-$f" \
    --namespace AWS/Lambda --metric-name Errors \
    --dimensions Name=FunctionName,Value="ticketing-$f" \
    --statistic Sum --period 300 --evaluation-periods 1 \
    --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$OPS_TOPIC" --region "$REGION"
done
```

Alarm bị giới hạn đồng thời của Lambda và alarm hàng đợi kẹt:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name ticketing-lambda-throttles-booking \
  --namespace AWS/Lambda --metric-name Throttles \
  --dimensions Name=FunctionName,Value=ticketing-booking \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$OPS_TOPIC" --region "$REGION"

aws cloudwatch put-metric-alarm \
  --alarm-name ticketing-sqs-oldest-message \
  --namespace AWS/SQS --metric-name ApproximateAgeOfOldestMessage \
  --dimensions Name=QueueName,Value=ticketing-ticket-issuance \
  --statistic Maximum --period 300 --evaluation-periods 1 \
  --threshold 300 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$OPS_TOPIC" --region "$REGION"
```

**Điều cần hiểu để không bị hiểu nhầm về các alarm này:**
- Metric `Errors` của Lambda chỉ đếm lỗi chưa được bắt (exception thoát ra khỏi hàm). Booking Lambda trả `503 TRY_AGAIN` khi tranh chấp, và Ticket Lambda ghi nhận lỗi theo từng message rồi trả `batchItemFailures`, nên cả hai không làm tăng `Errors`.
- Lỗi của Ticket Lambda lộ ra qua hai alarm khác: tuổi message cũ nhất trong hàng đợi (alarm `ticketing-sqs-oldest-message`) và message rơi vào DLQ (alarm `ticketing-dlq-not-empty` đã tạo ở bước SQS).
- Lỗi `503` của Booking lộ ra ở alarm `5xx` của API ngay bên dưới.

#### 4.3. Alarm cho API Gateway (làm trên Console)
Bước này làm trên Console vì chiều (dimension) của metric HTTP API có nhiều tổ hợp, chọn từ danh sách sẽ chắc hơn.

1. **CloudWatch** → **Alarms** → **Create alarm** → **Select metric**.
   ![Create alarm 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-39.png)
   ![Create alarm 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-40.png)
2. Chọn **ApiGateway**, vào nhóm có `ApiId`, tick dòng ứng với API của bạn (nhận biết bằng API ID), metric `5xx`. Nếu có hai dòng (một dòng chỉ `ApiId`, một dòng thêm `Stage`), chọn dòng nào có dữ liệu. Chọn **Select metric**.
   ![Select metric 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-41.png)
   ![Select metric 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-42.png)
   ![Select metric 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-43.png)
3. **Statistic:** `Sum`, **Period:** `5 minutes`, điều kiện `Static`, `Greater/Equal`, ngưỡng `10`. Ở **Additional configuration**, **Missing data treatment** chọn `Treat missing data as good`. Chọn **Next**.
   ![Alarm conditions 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-44.png)
   ![Alarm conditions 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-45.png)
   ![Alarm conditions 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-46.png)
   ![Alarm conditions 4](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-47.png)
4. **Notification:** `In alarm`, chọn topic `ticketing-ops-alerts`. Chọn **Next**.
5. **Name and description:** Tên alarm `ticketing-api-5xx`. Chọn **Next**.
   ![Alarm name](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-48.png)
6. Sau khi kiểm tra lại thì chọn **Create alarm**.
   ![Create alarm confirm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-49.png)
7. Làm thêm một alarm nữa cho metric `Latency`: Statistic `p95`, Period `5 minutes`, `Greater` ngưỡng `3000` (mili giây), cùng cấu hình thông báo, tên `ticketing-api-latency-p95`.
   ![Latency alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-50.png)

> Ngưỡng 10 lỗi 5xx mỗi 5 phút chỉ là giá trị khởi điểm. Vì `503 TRY_AGAIN` là phản hồi có chủ đích khi nhiều người mua cùng một sự kiện, lúc mở bán đông người alarm này có thể kêu mà không phải sự cố — hãy chỉnh lại theo dữ liệu thực.  
> Tổng cộng bạn có `4 + 1 + 1 + 2` alarm, cộng với alarm DLQ ở bước trước là **9 alarm**, vừa trong hạn mức miễn phí hiện hành của CloudWatch (10 alarm tiêu chuẩn), nhưng hãy xác nhận ở trang giá.

#### 4.4. Thử một alarm để chắc rằng email về được

```bash
aws cloudwatch set-alarm-state --alarm-name ticketing-lambda-errors-booking \
  --state-value ALARM --state-reason "test" --region "$REGION"
```

Trong vài phút, email cảnh báo phải về hộp thư (có thể ở Spam). Alarm sẽ tự về trạng thái `OK` ở lần đánh giá kế tiếp. Việc này cũng kiểm chứng luôn đường CloudWatch gửi vào topic SNS đã mã hóa bằng khóa riêng. Nếu không có email, kiểm tra statement `AllowCloudWatchAlarmsToUseKey` ở Bước 1 trước tiên.

#### 4.5. Dashboard
1. **CloudWatch** → **Dashboards** → **Create dashboard**, tên `ticketing-ops`.
   ![Create dashboard 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-51.png)
   ![Create dashboard 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-52.png)
2. Thêm lần lượt các widget bằng **Add widget** (loại Line trừ khi ghi khác):
   ![Add widget 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-53.png)
   ![Add widget 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-54.png)

| Widget | Nội dung |
| :--- | :--- |
| **Alarm status** | Chọn tất cả alarm `ticketing-*`, cho cái nhìn tổng thể |
| **Lambda lỗi** | `AWS/Lambda`, `Errors (Sum)`, bốn hàm |
| **Lambda thời gian** | `Duration (p95)` của `booking` và `ticket` |
| **API** | `AWS/ApiGateway`, `Count`, `4xx`, `5xx`, `Latency (p95)` của API bạn |
| **SQS** | `ApproximateNumberOfMessagesVisible` của hàng đợi chính và DLQ |
| **DynamoDB** | `ConsumedWriteCapacityUnits` của bảng `ticketing-events` (theo dõi đỉnh tải khi mở bán) |

   ![DynamoDB widget 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-55.png)
   ![DynamoDB widget 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-56.png)
   - **Lambda (`FunctionName`):**
     ![Lambda widget 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-57.png)
     ![Lambda widget 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-58.png)
   - **API:**
     ![API widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-59.png)
   - **SQS:**
     ![SQS widget](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-60.png)
   - **DynamoDB:**
     ![DynamoDB widget 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-61.png)
     ![DynamoDB widget 4](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-62.png)

3. Nhớ chọn **Save dashboard** sau khi thêm xong, nếu không các widget sẽ mất.
   ![Save dashboard](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-63.png)

> Số liệu của CloudFront và WAF nằm ở Region `us-east-1`, và tab **Security** của distribution đã hiển thị sẵn, nên không cần đưa vào dashboard này.

---

### Ghi lại
- Key ARN của `ticketing-key` và nơi lưu chính sách khóa.
- Tên bucket CloudTrail.
- Danh sách alarm và email nhận cảnh báo.
