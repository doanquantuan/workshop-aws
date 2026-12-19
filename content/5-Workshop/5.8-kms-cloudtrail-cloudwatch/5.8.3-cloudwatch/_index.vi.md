---
title: "Amazon CloudWatch – Log, Alarm & Dashboard"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 5.8.3 </b> "
---

### Bước 1: Đặt thời hạn lưu log

Mở **CloudWatch**, vào **Log Management**, chọn **Log groups**. Với các nhóm /aws/lambda/ticketing-... (bốn nhóm), chọn từng nhóm hoặc tích hết, rồi **Actions** → **Edit retention setting(s)**, đặt **1 month**.

![Log groups retention 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-37.png)
![Log groups retention 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-38.png)

---

### Bước 2: Alarm cho Lambda và SQS (làm bằng CloudShell cho nhanh)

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
- Metric Errors của Lambda chỉ đếm lỗi chưa được bắt (exception thoát ra khỏi hàm). Booking Lambda trả 503 TRY_AGAIN khi tranh chấp, và Ticket Lambda ghi nhận lỗi theo từng message rồi trả batchItemFailures, nên cả hai không làm tăng Errors.
- Lỗi của Ticket Lambda lộ ra qua hai alarm khác: tuổi message cũ nhất trong hàng đợi (alarm ticketing-sqs-oldest-message) và message rơi vào DLQ (alarm ticketing-dlq-not-empty đã tạo ở bước SQS).
- Lỗi 503 của Booking lộ ra ở alarm 5xx của API ngay bên dưới.

---

### Bước 3: Alarm cho API Gateway (làm trên Console)

Bước này làm trên Console vì chiều (dimension) của metric HTTP API có nhiều tổ hợp, chọn từ danh sách sẽ chắc hơn.

1. **CloudWatch** → **Alarms** → **Create alarm** → **Select metric**.
   ![Create alarm 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-39.png)
   ![Create alarm 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-40.png)
2. Chọn **ApiGateway**, vào nhóm có **ApiId**, tick dòng ứng với API của bạn (nhận biết bằng API ID), metric **5xx**. Nếu có hai dòng (một dòng chỉ ApiId, một dòng thêm Stage), chọn dòng nào có dữ liệu. Chọn **Select metric**.
   ![Select metric 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-41.png)
   ![Select metric 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-42.png)
   ![Select metric 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-43.png)
3. **Statistic:** Sum, **Period:** 5 minutes, điều kiện Static, Greater/Equal, ngưỡng `10`. Ở **Additional configuration**, **Missing data treatment** chọn Treat missing data as good. Chọn **Next**.
   ![Alarm conditions 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-44.png)
   ![Alarm conditions 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-45.png)
   ![Alarm conditions 3](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-46.png)
   ![Alarm conditions 4](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-47.png)
4. **Notification:** In alarm, chọn topic **ticketing-ops-alerts**. Chọn **Next**.
5. **Name and description:** Tên alarm `ticketing-api-5xx`. Chọn **Next**.
   ![Alarm name](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-48.png)
6. Sau khi kiểm tra lại thì chọn **Create alarm**.
   ![Create alarm confirm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-49.png)
7. Làm thêm một alarm nữa cho metric **Latency**: Statistic p95, Period 5 minutes, Greater ngưỡng `3000` (mili giây), cùng cấu hình thông báo, tên `ticketing-api-latency-p95`.
   ![Latency alarm](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-50.png)

> Ngưỡng 10 lỗi 5xx mỗi 5 phút chỉ là giá trị khởi điểm. Vì 503 TRY_AGAIN là phản hồi có chủ đích khi nhiều người mua cùng một sự kiện, lúc mở bán đông người alarm này có thể kêu mà không phải sự cố — hãy chỉnh lại theo dữ liệu thực.  
> Tổng cộng bạn có 4 + 1 + 1 + 2 alarm, cộng với alarm DLQ ở bước trước là **9 alarm**, vừa trong hạn mức miễn phí hiện hành của CloudWatch (10 alarm tiêu chuẩn), nhưng hãy xác nhận ở trang giá.

---

### Bước 4: Thử một alarm để chắc rằng email về được

```bash
aws cloudwatch set-alarm-state --alarm-name ticketing-lambda-errors-booking \
  --state-value ALARM --state-reason "test" --region "$REGION"
```

Trong vài phút, email cảnh báo phải về hộp thư (có thể ở Spam). Alarm sẽ tự về trạng thái OK ở lần đánh giá kế tiếp. Việc này cũng kiểm chứng luôn đường CloudWatch gửi vào topic SNS đã mã hóa bằng khóa riêng. Nếu không có email, kiểm tra statement AllowCloudWatchAlarmsToUseKey ở mục 5.8.1 trước tiên.

---

### Bước 5: Tạo CloudWatch Dashboard

1. **CloudWatch** → **Dashboards** → **Create dashboard**, tên `ticketing-ops`.
   ![Create dashboard 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-51.png)
   ![Create dashboard 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-52.png)
2. Thêm lần lượt các widget bằng **Add widget** (loại Line trừ khi ghi khác):
   ![Add widget 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-53.png)
   ![Add widget 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-54.png)

| Widget | Nội dung |
| :--- | :--- |
| **Alarm status** | Chọn tất cả alarm ticketing-*, cho cái nhìn tổng thể |
| **Lambda lỗi** | AWS/Lambda, Errors (Sum), bốn hàm |
| **Lambda thời gian** | Duration (p95) của booking và ticket |
| **API** | AWS/ApiGateway, Count, 4xx, 5xx, Latency (p95) của API bạn |
| **SQS** | ApproximateNumberOfMessagesVisible của hàng đợi chính và DLQ |
| **DynamoDB** | ConsumedWriteCapacityUnits của bảng ticketing-events (theo dõi đỉnh tải khi mở bán) |

   ![DynamoDB widget 1](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-55.png)
   ![DynamoDB widget 2](/images/5-Workshop/5.8-kms-cloudtrail-cloudwatch/t5-56.png)
   - **Lambda (FunctionName):**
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

> Số liệu của CloudFront và WAF nằm ở Region us-east-1, và tab **Security** của distribution đã hiển thị sẵn, nên không cần đưa vào dashboard này.

---

### Ghi lại
- Danh sách alarm và email nhận cảnh báo.
