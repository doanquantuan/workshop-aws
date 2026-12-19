---
title: "S3 – Triển khai Frontend"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 5.7.3 </b> "
---

### Bước 0: Chuẩn bị giá trị cần dùng

git clone dự án về: https://github.com/doanquantuan/ticketing-web.git

Ghi sẵn các giá trị sau (viết ra chỗ tạm, không đưa vào tài liệu nộp):

- **Distribution domain:** `dxxxxxxxx.cloudfront.net` (CloudFront, tab **General**).
- **Distribution ID** và **Account ID** (12 chữ số).
- **Cognito domain:** Cognito → User pool → **Branding** → **Domain**. Nếu chưa có, chọn **Create Cognito domain** và đặt tiền tố bất kỳ chưa ai dùng. Địa chỉ có dạng `https://TIEN-TO.auth.ap-southeast-1.amazoncognito.com`.
- **App client ID** của `ticketing-web`.

---

### Bước 1: Sửa `config.js`

Mở `config.js` đã tải về và điền:

- `cognitoDomain`: có `https://`, không có dấu `/` ở cuối.
- `clientId`: App client ID.
- `apiBase`: để trống `''`, vì web và API dùng chung tên miền CloudFront.
- `events`: `id` phải đúng với `eventId` trong bảng `ticketing-events` (ví dụ `evt-001`).
code-config.png
---

### Bước 2: Tạo S3 bucket

1. Mở **S3**, kiểm tra Region là **Singapore (`ap-southeast-1`)**, chọn **Create bucket**.
2. **Tên:** `ticketing-web-ACCOUNT_ID` (tên bucket phải duy nhất toàn cầu, nếu trùng thì thêm hậu tố).
   ![Bucket name](/images/5-Workshop/5.7-S3/s3-1.png)
3. **Block all public access:** giữ bật toàn bộ.
4. **Default encryption:** giữ `SSE-S3`. Đừng chọn `SSE-KMS` cho bucket này, vì khi đó CloudFront đọc file sẽ cần thêm quyền khóa.
   ![Default encryption](/images/5-Workshop/5.7-S3/s3-2.png)
5. Chọn **Create bucket**.
   ![Create bucket](/images/5-Workshop/5.7-S3/s3-3.png)
6. Mở bucket, chọn **Upload** → **Add files**, chọn `index.html` và `config.js`, rồi **Upload**.
   ![Upload files 1](/images/5-Workshop/5.7-S3/s3-4.png)
   ![Upload files 2](/images/5-Workshop/5.7-S3/s3-5.png)
   ![Upload files 3](/images/5-Workshop/5.7-S3/s3-6.png)
7. **Kiểm tra:** bấm vào từng file, mục **Type (`Content-Type`)** phải là `text/html` cho `index.html` và `text/javascript` (hoặc `application/javascript`) cho `config.js`. Nếu sai, trình duyệt sẽ không nạp được file module.

---

### Bước 3: Thêm S3 làm origin của CloudFront

1. Mở **CloudFront**, chọn `ticketing-cdn`, tab **Origins**, **Create origin**.
   ![Create S3 origin](/images/5-Workshop/5.7-S3/s3-7.png)
2. **Origin domain:** chọn bucket vừa tạo trong danh sách (dạng `ticketing-web-....s3.ap-southeast-1.amazonaws.com`). Không dùng địa chỉ "website endpoint".
3. **Origin access:** chọn **Origin access control settings (recommended)**, rồi **Create new OAC** với các mặc định (`Sign requests`, `S3`), **Create**.
   ![Create OAC 1](/images/5-Workshop/5.7-S3/s3-8.png)
   ![Create OAC 2](/images/5-Workshop/5.7-S3/s3-9.png)
   ![Create OAC 3](/images/5-Workshop/5.7-S3/s3-10.png)
4. Mở bucket S3, tab **Permissions** → **Bucket policy** → **Edit**, và dán đoạn sau (thay `BUCKET_NAME`, `ACCOUNT_ID`, `DISTRIBUTION_ID`):

```json
{
  "Version": "2008-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipal",
    "Effect": "Allow",
    "Principal": {"Service": "cloudfront.amazonaws.com"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::BUCKET_NAME/*",
    "Condition": {"StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"}}
  }]
}
```

   ![S3 Bucket policy](/images/5-Workshop/5.7-S3/s3-11.png)

   Chọn **Save changes**. Chính sách này chỉ cho đúng distribution của bạn đọc file, đồng thời đáp ứng nguyên tắc quyền tối thiểu.

---

### Bước 4: Tạo hai behavior cho API trước

Làm bước này trước khi đổi behavior mặc định, để API không bị gián đoạn.

1. Tab **Behaviors**, **Create behavior**.
   ![Create behavior](/images/5-Workshop/5.7-S3/s3-12.png)
2. Điền:
   - **Path pattern:** `/bookings` (đúng chữ thường, có dấu `/` đầu, không có `*`).
   - **Origin:** chọn origin của API Gateway.
   ![Behavior origin](/images/5-Workshop/5.7-S3/s3-13.png)
   - **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
   - **Allowed HTTP methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
   ![Allowed HTTP methods](/images/5-Workshop/5.7-S3/s3-14.png)
   - **Cache policy:** `CachingDisabled`.
   - **Origin request policy:** `AllViewerExceptHostHeader`.
   ![Origin request policy](/images/5-Workshop/5.7-S3/s3-15.png)
3. Chọn **Create behavior**.
4. Lặp lại với **Path pattern** `/checkin` và cùng cấu hình.

---

### Bước 5: Chuyển behavior mặc định sang S3

1. Chọn dòng `Default (*)`, **Edit**.
   ![Edit Default behavior](/images/5-Workshop/5.7-S3/s3-16.png)
2. Điền:
   - **Origin:** chọn origin S3.
   - **Viewer protocol policy:** `Redirect HTTP to HTTPS`.
   - **Allowed HTTP methods:** `GET, HEAD`.
   ![Default behavior methods](/images/5-Workshop/5.7-S3/s3-17.png)
   - **Cache policy:** `CachingOptimized`.
   - **Origin request policy:** để trống.
   - **Response headers policy:** chọn `SecurityHeadersPolicy` (managed), để thêm các header bảo mật cơ bản.
   ![Response headers policy](/images/5-Workshop/5.7-S3/s3-18.png)
3. Chọn **Save changes**.

Kết quả trong danh sách behavior phải là `/bookings`, `/checkin`, rồi `Default (*)`, theo đúng thứ tự đó (path cụ thể đứng trước).

---

### Bước 6: Đặt Default root object

Tab **General**, mục **Settings**, **Edit**, ô **Default root object** nhập `index.html`, rồi **Save changes**. Đợi distribution xong `Deploying` (vài phút).
![Default root object 1](/images/5-Workshop/5.7-S3/s3-19.png)
![Default root object 2](/images/5-Workshop/5.7-S3/s3-20.png)

> Lưu ý rằng WAF và giới hạn tốc độ 300 request mỗi 5 phút cho mỗi IP vẫn áp dụng cho toàn distribution, kể cả trang tĩnh. Một lần mở trang chỉ tốn vài request nên không ảnh hưởng.

---

### Bước 7: Cập nhật Cognito app client

1. Mở **User pool** → **App clients** → chọn `ticketing-web` → tab **Login pages** → **Edit** phần **Managed login pages configuration**.
   ![Edit Cognito login pages](/images/5-Workshop/5.7-S3/s3-21.png)
2. Điền:
   - **Allowed callback URLs:** `https://dxxxxxxxx.cloudfront.net/`
   - **Allowed sign-out URLs:** cùng giá trị trên.
   ![Allowed sign-out URLs](/images/5-Workshop/5.7-S3/s3-22.png)
   - **Identity providers:** `Cognito user pool`.
   - **OAuth 2.0 grant types:** `Authorization code grant`.
   - **OpenID Connect scopes:** `OpenID`, `Email`, `Profile`.
   ![OpenID Connect scopes](/images/5-Workshop/5.7-S3/s3-23.png)
3. Chọn **Save changes**. Có thể giữ thêm `http://localhost:3000/` nếu muốn thử cục bộ, nhưng khi đó cũng cần cấu hình CORS cho API nên không khuyến nghị.

---

### Bước 8: Xóa cache và kiểm thử

1. **CloudFront** → `ticketing-cdn` → tab **Invalidations** → **Create invalidation**, nhập `/*`, **Create**. Mỗi lần sau này sửa file trên S3 đều phải làm lại bước này.
   ![Create invalidation 1](/images/5-Workshop/5.7-S3/s3-24.png)
   ![Create invalidation 2](/images/5-Workshop/5.7-S3/s3-25.png)
2. Mở `https://dxxxxxxxx.cloudfront.net/`. Phải thấy khung **"Đăng nhập"**.
3. Bấm đăng nhập. Trang Cognito hiện ra. Đăng nhập bằng `customer1@example.com`, và bạn sẽ được đưa về trang web, hiện email ở góc trên và mục **Đặt vé**, **Vé của tôi**.
4. Đặt 1 vé. Thông báo thành công hiện ra, email vé về hộp thư (có thể ở Spam), rồi vào **Vé của tôi** để thấy mã QR.
5. Thoát, đăng nhập bằng `staff1@example.com`. Phải thấy thêm mục **Check-in**. Trên màn hình khác (hoặc điện thoại) mở mã QR của vé, bật camera quét, và kết quả phải là **"HỢP LỆ"**. Quét lại lần hai phải ra **"VÉ ĐÃ SỬ DỤNG"**. Nếu chưa có camera, dán mã vé vào ô nhập tay.
6. Đăng nhập bằng `customer1` thì không được thấy mục **Check-in**.

---

### Bảng lỗi thường gặp

| Hiện tượng | Nguyên nhân thường gặp |
| :--- | :--- |
| Cognito báo `redirect_mismatch` | Callback URL không khớp từng ký tự (thiếu `/` cuối, sai `http` hay `https`, sai tên miền) |
| Mở trang thấy XML `AccessDenied` | Bucket policy sai hoặc thiếu, `DISTRIBUTION_ID` sai, hoặc OAC chưa gắn vào origin S3 |
| Mở `/` thấy lỗi mà `/index.html` thì được | Chưa đặt Default root object |
| Trang trắng, console báo lỗi module script | `Content-Type` của `config.js` sai, hoặc file chưa có trên S3 |
| Đăng nhập xong quay lại vẫn thấy khung đăng nhập | Mở tab Network của trình duyệt, xem request `/oauth2/token`. Nguyên nhân hay gặp là sai `clientId`, hoặc `cognitoDomain` có dấu `/` thừa |
| Đặt vé trả `AccessDenied` XML từ S3 | Path pattern behavior sai chính tả, hoặc chưa tạo behavior `/bookings` |
| Đặt vé trả `403` dạng JSON | Header bí mật ở origin API không khớp với Lambda, như đã xử lý ở bước WAF |
| Đặt vé trả `403` dạng HTML | WAF chặn; xem Sampled requests như đã hướng dẫn |
| Staff không thấy mục Check-in | User chưa vào group `staff`, hoặc phiên cũ chưa có claim nhóm. Hãy thoát và đăng nhập lại |
| Camera không bật | Phải dùng HTTPS (CloudFront đã có sẵn) và cấp quyền camera cho trình duyệt |
| Sửa file rồi vẫn thấy bản cũ | Chưa làm invalidation `/*` |
