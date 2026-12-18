---
title: "CloudFront & WAF"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.7.2 </b> "
---
### Phần 2: Cấu hình CloudFront và WAF

#### Hai điểm cần xử lý ở bước CloudFront và WAF
- AWS WAF không gắn trực tiếp được vào HTTP API. AWS WAF chỉ hỗ trợ REST API và CloudFront, nên đặt WAF vào CloudFront như sơ đồ là đúng.
- Invoke URL hiện vẫn gọi thẳng được, bỏ qua CloudFront và WAF. Sau khi dựng CloudFront, ta phải đóng đường này. Một cách đơn giản cho giai đoạn đồ án là CloudFront gửi một header bí mật và Lambda kiểm tra header đó trước khi xử lý.

Bước này có hai việc: dựng CloudFront làm cửa duy nhất vào API, rồi gắn WAF vào CloudFront.

> **Về chi phí:** AWS hiện có gói giá cố định cho CloudFront (flat-rate) kèm WAF. Theo tài liệu AWS, gói Free giá 0 USD, gồm 1 triệu request và 100 GB mỗi tháng, tối đa 5 security rule, và mỗi tài khoản được tạo tối đa 3 gói Free. Tài khoản thuộc diện "Free Tier" (tài khoản dùng thử cũ) không dùng được gói giá cố định; nếu không dùng được, chọn pay-as-you-go và tạo Web ACL riêng. Giao diện wizard có thể khác đôi chút so với mô tả dưới đây, hãy bám theo tên mục.

#### Bước 0: Tạo chuỗi bí mật
Mở CloudShell và chạy:

```bash
openssl rand -hex 32
```

Chép chuỗi 64 ký tự in ra vào một nơi tạm (gọi là `ORIGIN_SECRET`). Chuỗi này sẽ dùng ở cả CloudFront và Lambda.

#### Bước 1: Tạo CloudFront distribution
1. Mở **CloudFront**, chọn **Create distribution**.
   ![Create distribution](/images/5-Workshop/5.7-CloudFront/cf-1.png)
2. Ở phần chọn gói giá, chọn **Free (flat-rate)**.
   ![Chọn gói Free](/images/5-Workshop/5.7-CloudFront/cf-2.png)
3. Đặt tên distribution: `ticketing-cdn`. Chọn **Next**.
   ![Đặt tên distribution](/images/5-Workshop/5.7-CloudFront/cf-3.png)
4. Ở phần origin:
   - Chọn loại **Other (custom origin)**.
   - **Origin domain**: nhập đúng tên miền API, không có `https://` và không có dấu `/` ở cuối, ví dụ: `abc123def4.execute-api.ap-southeast-1.amazonaws.com`.
   - Giữ **Origin path** để trống (stage `$default` không có tiền tố). Chọn **Next**.
   ![Cấu hình Origin](/images/5-Workshop/5.7-CloudFront/cf-4.png)
5. Với phần WAF, chọn **Rate limiting**, chọn **Next**, rồi **Create distribution**.
   ![Chọn Rate limiting WAF](/images/5-Workshop/5.7-CloudFront/cf-5.png)
   ![Create distribution](/images/5-Workshop/5.7-CloudFront/cf-6.png)
6. Đợi trạng thái chuyển từ `Deploying` sang thời gian cập nhật (vài phút). Ghi lại **Distribution domain name** (dạng `dxxxxxxxx.cloudfront.net`).

Wizard thường không có đủ tùy chọn, nên kiểm tra và chỉnh tiếp sau khi tạo:

- **Origin:** Tab **Origins**, chọn origin, **Edit**:
  ![Edit Origin](/images/5-Workshop/5.7-CloudFront/cf-7.png)
  - **Protocol:** `HTTPS only`, HTTPS port `443`, Minimum origin SSL protocol `TLSv1.2`.
  ![Origin Protocol](/images/5-Workshop/5.7-CloudFront/cf-8.png)
  - Mục **Add custom header**: Header name `X-Origin-Verify`, Value là `<ORIGIN_SECRET>`.
  - **Save changes**.
  ![Save Origin changes](/images/5-Workshop/5.7-CloudFront/cf-9.png)
- **Behavior:** Tab **Behaviors**, chọn behavior `Default (*)`, **Edit**:
  ![Edit Behavior](/images/5-Workshop/5.7-CloudFront/cf-10.png)
  - **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
  - **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` (bắt buộc, vì API dùng `POST`).
  ![Allowed HTTP methods](/images/5-Workshop/5.7-CloudFront/cf-11.png)
  - **Cache policy:** `CachingDisabled` (API động không được cache, nếu cache thì khách có thể nhận phản hồi của người khác).
  - **Origin request policy:** `AllViewerExceptHostHeader`. Chính sách này chuyển tiếp header `Authorization` (chứa JWT) và loại bỏ header `Host`. Việc loại `Host` là bắt buộc, vì API Gateway từ chối request nếu `Host` là tên miền CloudFront.
  ![Origin request policy](/images/5-Workshop/5.7-CloudFront/cf-12.png)
  - **Save changes**, rồi đợi `Deploying` xong.
  ![Save Behavior changes](/images/5-Workshop/5.7-CloudFront/cf-13.png)

#### Bước 2: WAF trong gói giá cố định
Mở distribution, tab **Security**. Bật các lớp bảo vệ có sẵn nếu chưa bật, và nếu có tùy chọn, bật các nhóm managed rule: **Core rule set**, **Known bad inputs**, **IP reputation**. Giới hạn 5 rule của gói Free tính chung cho cả rule tự tạo và managed rule, nên 3 nhóm managed cộng 1 rate rule (4 rule) vẫn vừa.

#### Bước 3: Bắt Lambda kiểm tra header bí mật
Với cả hai hàm `ticketing-booking` và `ticketing-checkin`:

1. Vào **Configuration** → **Environment variables**, thêm `ORIGIN_SECRET` với giá trị là chuỗi bí mật.
2. Vào **Code**, thêm `import hmac` vào dòng import đầu file.
3. Thêm đoạn sau vào dòng đầu tiên bên trong `lambda_handler` (trước dòng `claims = ...`):

```python
    sent = (event.get("headers") or {}).get("x-origin-verify", "")
    if not hmac.compare_digest(sent, os.environ.get("ORIGIN_SECRET", "x")):
        return resp(403, {"error": "FORBIDDEN"})
```

4. Chọn **Deploy**.

> **Lưu ý:** HTTP API đổi tên header thành chữ thường nên khóa là `x-origin-verify`. `hmac.compare_digest` so sánh không lộ thông tin qua thời gian phản hồi.
> **Hạn chế cần biết:** `ORIGIN_SECRET` nằm trong biến môi trường nên ai có quyền xem cấu hình Lambda đều thấy. Với đồ án thì chấp nhận được; khi triển khai thật, nên chuyển sang AWS Secrets Manager hoặc SSM Parameter Store. Nếu muốn đổi bí mật, phải đổi đồng thời ở CloudFront và hai Lambda.

#### Bước 4: Kiểm tra (Test)
Trước khi test cần dọn dữ liệu ở các bảng `booking`, `checkin`, và sửa `availableTickets` ở bảng `event` lại thành `20`.

**Kiểm tra chặn gọi thẳng API Gateway:**

```bash
CF=https://dxxxxxxxx.cloudfront.net
API=https://abc123def4.execute-api.ap-southeast-1.amazonaws.com
post() { curl -s -w ' [%{http_code}]' -X POST "$1$2" -H "Authorization: $3" \
  -H "Content-Type: application/json" -d "$4"; echo; }
BID=$(cat /proc/sys/kernel/random/uuid)
post $CF  /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 202: qua CloudFront thì được
post $API /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":1,\"bookingId\":\"$BID\"}"   # 403 FORBIDDEN: gọi thẳng bị chặn
```

Kỳ vọng: gọi qua CloudFront vẫn thành công (`202`), còn gọi thẳng vào API trả `{"error": "FORBIDDEN"}` (`403`).

**Kiểm tra giới hạn tốc độ của WAF:**

![Kiểm tra WAF](/images/5-Workshop/5.7-CloudFront/cf-14.png)

Mở **WAF & Shield**, chọn Region **Global (CloudFront)**, mở Web ACL gắn với `ticketing-cdn`, tab **Rules**. Phải thấy một rate-based rule với action **Block**. Nếu action là **Count**, rule đang ở chế độ giám sát — hãy chuyển action thành **Block** và **Save**.

```bash
for i in $(seq 1 400); do
  curl -s -o /dev/null -w '%{http_code}\n' -X POST $CF/bookings \
    -H "Authorization: bad" -H "Content-Type: application/json" -d '{}' &
done | sort | uniq -c
```

Ban đầu bạn sẽ thấy mã `401` (token sai). Khi vượt ngưỡng, các request sau trả `403` từ WAF. WAF cần tới khoảng một phút để thống kê, nên nếu lần đầu chưa thấy `403`, đợi chút rồi chạy lại. IP của bạn tự mở khóa khi tốc độ giảm xuống. Phân biệt hai loại `403`: phản hồi của WAF là trang HTML, còn phản hồi của Lambda là JSON `{"error": "FORBIDDEN"}`.


