---
title: "API Gateway"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 5.7.1 </b> "
---
Bước 1: Tạo HTTP API và 3 route
Mở API Gateway (Region Singapore), chọn Create API.
![Create API](/images/5-Workshop/5.7-API/api.png)
mục HTTP API chọn Build.
![Build HTTP API](/images/5-Workshop/5.7-API/http-api.png)

Ở Integrations,API name: ticketing-api,
![API Name](/images/5-Workshop/5.7-API/api-name.png)
chọn Add integration, loại Lambda, chọn 3 lambda waiting-room, booking, checkin.
![Add Integration](/images/5-Workshop/5.7-API/integration.png)
Chọn Next

Ở Configure routes, tạo hai route (sửa route mặc định nếu có):
POST	/bookings	ticketing-booking
POST	/checkin	ticketing-checkin
![Configure Routes](/images/5-Workshop/5.7-API/config-route.png)

Chọn Next, rồi Create.
#### Tạo JWT authorizer cho Cognito
Trong API, vào Authorization, tab Manage authorizers, chọn Create.
![Manage Authorizers](/images/5-Workshop/5.7-API/author.png)

Authorizer type: JWT.
Name: cognito-jwt.
Identity source: $request.header.Authorization.
Issuer URL: https://cognito-idp.ap-southeast-1.amazonaws.com/<USER_POOL_ID>.
Audience: <APP_CLIENT_ID>.
![Create JWT Authorizer](/images/5-Workshop/5.7-API/author-type.png)

Chọn Create.
Quay lại tab Attach authorizers to routes, chọn từng route, chọn authorizer cognito-jwt rồi Attach authorizer. Để trống phần authorization scopes (ID token không có scope).
![Attach Authorizer to Routes](/images/5-Workshop/5.7-API/author-route.png)
Lưu ý khi gọi API, client gửi ID token trong header Authorization (không thêm tiền tố Bearer, HTTP API chấp nhận cả hai). Nếu gửi nhầm Access token, request vẫn qua authorizer nhưng Lambda sẽ không thấy claim email, và booking sẽ có email trống.

Giới hạn tốc độ (throttling)
Vào Throttling, chọn Stage=$default, mục Default route throttling, chọn Edit.
![Route Throttling](/images/5-Workshop/5.7-API/route-throttling.png)
Đặt Rate 100 requests mỗi giây và Burst 200, rồi Save. Đây là giá trị khởi điểm cho đồ án, bạn sẽ chỉnh theo kết quả test tải sau.
![Edit Throttling](/images/5-Workshop/5.7-API/edit-throttling.png)

Cấu hình CORS
vào CORS, chọn Configure
![Configure CORS](/images/5-Workshop/5.7-API/cors.png)

Access-Control-Allow-Origin: http://localhost:3000 (thay bằng tên miền thật khi triển khai).
Access-Control-Allow-Headers: authorization, content-type.
Access-Control-Allow-Methods: POST, OPTIONS.

![CORS Settings](/images/5-Workshop/5.7-API/config-cors.png)

Chọn Save.

Test bằng token thật


Chuẩn bị biến và hàm lấy token (đổi các giá trị trong < >):

API=https://<api-id>.execute-api.ap-southeast-1.amazonaws.com
login() { aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH \
  --client-id <CLIENT_ID> \
  --auth-parameters USERNAME=$1,PASSWORD='Password123@' \
  --region ap-southeast-1 --query 'AuthenticationResult.IdToken' --output text; }
CUS=$(login customer1@example.com)
STF=$(login staff1@example.com)
BID=$(cat /proc/sys/kernel/random/uuid)

Trước khi test, vào DynamoDB đặt availableTickets = 20 cho evt-001 và dọn các booking, ticket cũ.

Nhóm 1: kiểm tra xác thực

curl -s -X POST $API/bookings -d '{}'                                  # kỳ vọng 401
curl -s -X POST $API/bookings -H "Authorization: abc" -d '{}'          # kỳ vọng 401

Nhóm 2: đặt vé
post() { curl -s -X POST "$API$1" -H "Authorization: $2" \
  -H "Content-Type: application/json" -d "$3"; echo; }

post /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"$BID\"}" #status=PENDING

post /bookings "$CUS" "{\"eventId\":\"evt-001\",\"quantity\":2,\"bookingId\":\"$BID\"}" #status=CONFIRM
post /bookings "$CUS" '{"eventId":"evt-001"}'  # INVALID_REQUEST
Sau vài giây, kiểm tra booking có CONFIRMED, availableTickets = 18, có 2 ticket và email về hộp thư (có thể ở Spam).

Nhóm 3: check-in và phân quyền

bash
post /checkin "$CUS" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # FORBIDDEN
post /checkin "$STF" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # VALID
post /checkin "$STF" "{\"ticketId\":\"$BID-1\",\"eventId\":\"evt-001\"}" # ALREADY_USED

Kết quả đúng ở nhóm 3 cũng xác nhận một điều còn treo từ bước trước: Lambda đọc được cognito:groups ở dạng chuỗi như "[staff]". Nếu staff1 bị trả 403, claim này đang ở dạng khác. Khi đó hãy thêm dòng print(claims) vào đầu lambda_handler của ticketing-checkin, chạy lại, rồi xem log và gửi tôi dòng đó.

Bảng lỗi thường gặp
Hiện tượng	Nguyên nhân thường gặp
401 Unauthorized dù có token	Sai Issuer URL (thiếu https://, sai Region hoặc Pool ID), sai Audience, hoặc token hết hạn (1 giờ)
500 Internal Server Error	API Gateway chưa có quyền gọi Lambda (route tạo thủ công thay vì wizard), hoặc Lambda lỗi, xem log
403 Forbidden kèm {"message":"Forbidden"}	Route không tồn tại (sai method hoặc đường dẫn)
429 Too Many Requests	Chạm giới hạn throttling ở Bước 3
Booking 202 nhưng không có email	Dùng nhầm Access token, kiểm tra trường email của booking
Dọn dữ liệu và ghi lại

Dọn bookings, tickets test và đưa availableTickets về 20. Ghi lại Invoke URL và API ID.
