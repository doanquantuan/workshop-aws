---
title: "Dọn dẹp tài nguyên"
date: 2026-12-19
weight: 9
chapter: false
pre: " <b> 5.9 </b> "
---

Sau khi hoàn thành workshop và không còn nhu cầu sử dụng hệ thống, bạn nên xóa toàn bộ tài nguyên đã tạo để tránh phát sinh chi phí ngoài ý muốn — đặc biệt là khóa **AWS KMS Customer Managed Key** có phí cố định hằng tháng.

Hãy thực hiện xóa theo đúng thứ tự dưới đây để tránh lỗi phụ thuộc giữa các dịch vụ. Tất cả tài nguyên nằm ở Region **Singapore (ap-southeast-1)**, ngoại trừ CloudFront và AWS WAF nằm ở **Global / us-east-1**.

---

### 1. Tắt và xóa CloudFront Distribution cùng AWS WAF

1. Mở **Amazon CloudFront**, chọn distribution `ticketing-cdn`, sau đó bấm **Disable**.
   ![Disable CloudFront distribution](/images/5-Workshop/5.9-Clean-up/disable-distribution.png)
2. Trong hộp thoại xác nhận **Disable distribution?**, bấm **Disable** và đợi vài phút cho đến khi trạng thái chuyển sang **Disabled**.
   ![Confirm disable CloudFront distribution](/images/5-Workshop/5.9-Clean-up/disable-distribution-2.png)
3. Xóa distribution và AWS WAF tùy theo gói cước bạn đã chọn:
   - **Nếu dùng Pay-as-you-go:**
     - Khi distribution đã ở trạng thái **Disabled**, chọn lại distribution và bấm **Delete**.
     - Nếu bạn đã tạo Web ACL riêng trong **AWS WAF** (Region **Global / CloudFront**), mở **WAF & Shield → Web ACLs**, chọn Web ACL đó và bấm **Delete**.
   - **Nếu dùng CloudFront Flat-rate Free Plan (kèm WAF miễn phí):**
     - AWS không cho phép xóa distribution khi đang đăng ký gói cước cố định, và WAF đi kèm cũng không thể gỡ riêng.
     - Vào mục **Pricing plan** của distribution (hoặc **Plans / Pricing plans** trên thanh điều hướng) và chọn **Cancel plan**.
     - Việc hủy gói sẽ có hiệu lực vào **cuối chu kỳ thanh toán hiện tại**. Sau khi gói kết thúc, quay lại distribution đang ở trạng thái **Disabled** và bấm **Delete**.

> **Lưu ý:** Với gói **Free Plan**, vì bạn đã **Disable** distribution và WAF đi kèm là miễn phí nên sẽ **không phát sinh chi phí** trong thời gian chờ hết chu kỳ. Bạn có thể chuyển ngay sang các bước bên dưới để dọn dẹp các tài nguyên còn lại.

---

### 2. Xóa API Gateway và các hàm Lambda

1. **API Gateway:**
   - Mở **API Gateway**, chọn HTTP API `ticketing-api` và bấm **Delete**.
     ![Delete API Gateway](/images/5-Workshop/5.9-Clean-up/delete-api.png)
   - Nhập `confirm` vào ô xác nhận rồi bấm **Delete**.
     ![Confirm delete API Gateway](/images/5-Workshop/5.9-Clean-up/confirm-delete-api.png)

2. **AWS Lambda:**
   - Mở **Lambda → Functions**, lần lượt chọn và xóa 4 hàm:
     - `ticketing-booking`
     - `ticketing-ticket`
     - `ticketing-notification`
     - `ticketing-checkin`
     ![Delete Lambda functions](/images/5-Workshop/5.9-Clean-up/delete-lambda.png)
   - Nhập `confirm` vào ô xác nhận rồi bấm **Delete**.
     ![Confirm delete Lambda functions](/images/5-Workshop/5.9-Clean-up/confirm-delete-lambda.png)

---

### 3. Xóa SQS Queues và SNS Topics

1. **Amazon SQS:**
   - Mở **Amazon SQS → Queues**, lần lượt chọn từng hàng đợi:
     - `ticketing-ticket-issuance`
     - `ticketing-ticket-issuance-dlq`
   - Bấm **Delete**.
     ![Delete SQS queue](/images/5-Workshop/5.9-Clean-up/delete-sqs.png)
   - Nhập `confirm` vào ô xác nhận rồi bấm **Delete**.
     ![Confirm delete SQS queue](/images/5-Workshop/5.9-Clean-up/confirm-delete-sqs.png)

2. **Amazon SNS:**
   - **Xóa Subscriptions:** Mở **Amazon SNS → Subscriptions**, chọn các subscription liên quan ở trạng thái *Confirmed* → bấm **Delete** → xác nhận **Delete**. *(Các subscription ở trạng thái Pending confirmation sẽ tự động hết hạn sau 3 ngày và không tốn phí.)*
   - **Xóa Topics:** Chuyển sang **SNS → Topics**, lần lượt chọn 2 topic:
     - `ticketing-ticket-issued`
     - `ticketing-ops-alerts`
   - Bấm **Delete**.
     ![Delete SNS topic](/images/5-Workshop/5.9-Clean-up/delete-sns.png)
   - Xác nhận xóa rồi bấm **Delete**.
     ![Confirm delete SNS topic](/images/5-Workshop/5.9-Clean-up/confirm-delete-sns.png)

---

### 4. Xóa 3 bảng DynamoDB

Do ở mục 5.4 bạn đã bật **Deletion protection**, cần tắt tính năng này trước khi xóa từng bảng:

1. Mở **DynamoDB → Tables**, lần lượt truy cập 3 bảng: `ticketing-events`, `ticketing-bookings`, `ticketing-tickets`.
2. Chọn tab **Additional settings** → mục **Deletion protection** → bấm **Turn off**.
   ![Turn off DynamoDB deletion protection](/images/5-Workshop/5.9-Clean-up/turn-off.png)
3. Bấm **Confirm** để xác nhận tắt bảo vệ xóa.
   ![Confirm turn off DynamoDB deletion protection](/images/5-Workshop/5.9-Clean-up/confirm-turn-off.png)
4. Quay lại danh sách bảng, chọn bảng và bấm **Delete** (có thể bỏ chọn tạo bản sao lưu on-demand backup để tránh tốn phí lưu trữ).
   ![Delete DynamoDB table](/images/5-Workshop/5.9-Clean-up/delete-table.png)
5. Nhập `confirm` vào ô xác nhận rồi bấm **Delete**.
   ![Confirm delete DynamoDB table](/images/5-Workshop/5.9-Clean-up/confirm-delete-table.png)

---

### 5. Xóa Cognito User Pool, SSM Parameter Store và SES

1. **Amazon Cognito:**
   - Mở User Pool của ứng dụng `ticketing-web`.
   - Vào **Branding → Domain**; nếu đã tạo Cognito domain thì bấm **Delete** để xóa domain trước.
     ![Delete Cognito domain](/images/5-Workshop/5.9-Clean-up/delete-domain.png)
   - Quay lại danh sách **User pools**, chọn User Pool của bạn và bấm **Delete**.
     ![Delete Cognito user pool](/images/5-Workshop/5.9-Clean-up/delete-user-pool.png)
   - Tích chọn cả 2 ô xác nhận, nhập tên User Pool rồi bấm **Delete**.
     ![Confirm delete Cognito user pool](/images/5-Workshop/5.9-Clean-up/confirm-delete-up.png)

2. **SSM Parameter Store:**
   - Mở **Systems Manager → Parameter Store**, chọn tham số `/ticketing/origin-verify-secret` và bấm **Delete**.
     ![Delete SSM parameter](/images/5-Workshop/5.9-Clean-up/delete-ssm.png)
   - Xác nhận xóa bằng cách bấm **Delete parameters**.
     ![Confirm delete SSM parameter](/images/5-Workshop/5.9-Clean-up/confirm-delete-ssm.png)

3. **Amazon SES:**
   - Mở **SES → Identities**, chọn các địa chỉ email thử nghiệm không còn sử dụng và bấm **Delete**.
     ![Delete SES identity](/images/5-Workshop/5.9-Clean-up/delete-email.png)
   - Bấm **Delete** để xác nhận xóa.
     ![Confirm delete SES identity](/images/5-Workshop/5.9-Clean-up/confirm-delete-email.png)

---

### 6. Xóa CloudTrail, các S3 Bucket và CloudWatch

1. **AWS CloudTrail:**
   - Mở **CloudTrail → Trails**, chọn trail `ticketing-trail` và bấm **Delete**.
     ![Delete CloudTrail trail](/images/5-Workshop/5.9-Clean-up/delete-cloudtrail.png)

2. **Amazon S3:**
   - Mở **S3 → Buckets**; thực hiện lần lượt với cả bucket frontend (`ticketing-web-...`) và bucket lưu log CloudTrail:
     - Chọn bucket → bấm **Empty** để xóa toàn bộ dữ liệu bên trong.
       ![Empty and delete S3 bucket](/images/5-Workshop/5.9-Clean-up/delete-s3.png)
     - Sau khi bucket đã trống, chọn lại bucket → bấm **Delete**.

3. **Amazon CloudWatch:**
   - **Dashboards:** Vào **Dashboards**, chọn dashboard `ticketing-ops` và bấm **Delete**.
     ![Delete CloudWatch dashboard](/images/5-Workshop/5.9-Clean-up/delete-cloudwatch.png)
     Xác nhận xóa dashboard.
     ![Confirm delete CloudWatch dashboard](/images/5-Workshop/5.9-Clean-up/confirm-delete-dashboard.png)
   - **Alarms:** Vào **Alarms → All alarms**, chọn toàn bộ 9 alarm có tiền tố `ticketing-` và bấm **Delete**.
     ![Delete CloudWatch alarms](/images/5-Workshop/5.9-Clean-up/delete-alarm.png)
     Bấm **Delete** để xác nhận xóa.
     ![Confirm delete CloudWatch alarms](/images/5-Workshop/5.9-Clean-up/confirm-delete-alarm.png)
   - **Log groups:** Vào **Log Management → Log groups**, chọn 4 log group của Lambda (`/aws/lambda/ticketing-...`) → chọn **Actions → Delete log group(s)**.
     ![Delete CloudWatch log groups](/images/5-Workshop/5.9-Clean-up/delete-log-groups.png)
     Xác nhận xóa log groups.
     ![Confirm delete CloudWatch log groups](/images/5-Workshop/5.9-Clean-up/confirm-delete-log-groups.png)

---

### 7. Lên lịch xóa khóa AWS KMS

> **Quan trọng:** Khóa Customer Managed Key có phí cố định hằng tháng nên cần lên lịch xóa ngay sau khi đã xóa các dịch vụ dùng khóa (DynamoDB, SQS, SNS).

1. Mở **AWS KMS → Customer managed keys**, chọn khóa `ticketing-key`.
2. Chọn **Key actions → Schedule key deletion**.
   ![Schedule KMS key deletion](/images/5-Workshop/5.9-Clean-up/schedule-key-deletion.png)
3. Đặt **Waiting period** là `7` ngày (mức tối thiểu), tích ô xác nhận rồi bấm **Schedule deletion**.
   ![Set KMS waiting period](/images/5-Workshop/5.9-Clean-up/waiting-period.png)
4. Khi khóa chuyển sang trạng thái **Pending deletion**, AWS sẽ ngừng tính phí khóa này.
   ![KMS key pending deletion](/images/5-Workshop/5.9-Clean-up/pending-key.png)

---

### 8. Dọn dẹp IAM Role và kiểm tra cuối cùng

1. **IAM Roles:**
   - Mở **IAM → Roles**, lọc theo từ khóa `ticketing` và xóa 4 role thực thi của Lambda (`ticketing-booking-role-...`, `ticketing-ticket-role-...`, `ticketing-notification-role-...`, `ticketing-checkin-role-...`).
     ![Delete IAM roles](/images/5-Workshop/5.9-Clean-up/delete-role.png)
   - Xác nhận xóa các role đã chọn.
     ![Confirm delete IAM roles](/images/5-Workshop/5.9-Clean-up/confirm-delete-role.png)
   - Bạn nên giữ lại IAM User `admin-dev`, Role `ticketing-admin` và AWS Budget `ticketing-monthly-cost-budget` nếu tiếp tục sử dụng tài khoản AWS cho các bài thực hành sau.

2. **Rà soát tài nguyên còn sót:** Mở **AWS Resource Groups & Tag Editor → Tag Editor**, tìm theo tag `Project = ticketing` ở cả Region **Singapore (ap-southeast-1)** và **N. Virginia (us-east-1)** để đảm bảo không còn tài nguyên nào tồn tại.

3. **Kiểm tra hóa đơn:** Sau 24 giờ, mở **Billing and Cost Management** để xác nhận không còn chi phí phát sinh thêm.
