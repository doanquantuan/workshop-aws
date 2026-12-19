---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Serverless Ticketing Platform on AWS
## Giải pháp AWS Serverless cho bán vé sự kiện và check-in theo thời gian thực

### 1. Tóm tắt điều hành
Ticketing Platform được thiết kế dành cho nhóm *AWSolution* nhằm nâng cao khả năng bán vé, phát vé và kiểm soát ra vào tại sự kiện. Nền tảng phục vụ khoảng 100 đến 200 người dùng ở quy mô workshop, có khả năng mở rộng lên hàng chục nghìn lượt đặt vé mỗi tháng nhờ các dịch vụ AWS Serverless. Khách đặt vé và nhận mã QR qua email, nhân viên check-in bằng điện thoại hoặc laptop, và quyền truy cập được phân tách giữa Customer và Staff/Admin thông qua Amazon Cognito.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*
Các sự kiện quy mô nhỏ và vừa thường bán vé bằng biểu mẫu hoặc bảng tính và check-in bằng danh sách thủ công. Cách này không kiểm soát được số lượng vé khi nhiều người đặt cùng lúc nên dễ bán quá số vé, khó phát hiện vé bị dùng lại hoặc vé giả, và phải gửi thông tin cho từng khách bằng tay. Các nền tảng bán vé bên thứ ba thường tính phí theo vé và khó tùy biến.

*Giải pháp*
Nền tảng dùng Amazon S3 và Amazon CloudFront (kèm AWS WAF) để phát website, Amazon Cognito để đăng nhập và phân quyền, Amazon API Gateway và AWS Lambda để xử lý nghiệp vụ, Amazon DynamoDB để lưu sự kiện, booking và vé. Việc trừ vé và tạo booking nằm trong một giao dịch DynamoDB có điều kiện nên không bán quá số vé. Phát vé và thông báo chạy bất đồng bộ qua Amazon SQS (có dead-letter queue), Amazon SNS và Amazon SES. Check-in dùng cập nhật có điều kiện để mỗi vé chỉ dùng được một lần. Các tính năng chính gồm đặt vé an toàn khi nhiều người đặt cùng lúc, vé QR dùng một lần, email xác nhận, phân quyền theo vai trò, giám sát và chi phí vận hành thấp.

*Lợi ích và hoàn vốn đầu tư (ROI)*
Giải pháp tạo nền tảng cơ bản để mở rộng thêm thanh toán, quản lý sự kiện hay nhiều sự kiện cùng lúc, đồng thời là tài liệu workshop có thể tái sử dụng cho các nhóm khác. Nền tảng giảm thao tác thủ công khi bán vé và check-in, tránh bán quá số vé và dùng lại vé. Chi phí hàng tháng ước tính khoảng 1,2 đến 1,5 USD, tương đương khoảng 15 đến 18 USD cho 12 tháng (ước tính ban đầu). Không phát sinh chi phí phần cứng vì check-in dùng điện thoại hoặc laptop có sẵn. Vì không có chi phí đầu tư ban đầu, lợi ích xuất hiện ngay từ sự kiện đầu tiên.

### 3. Kiến trúc giải pháp
Nền tảng áp dụng kiến trúc AWS Serverless gồm năm tầng: Client, Frontend và edge (kèm Cognito), Application, Data và Messaging, Monitoring và Audit. Người dùng đăng nhập qua Cognito, tải website từ S3 qua CloudFront và gọi API cũng qua CloudFront. API Gateway xác thực JWT rồi chuyển request tới Lambda; dữ liệu lưu trong DynamoDB, việc phát vé và thông báo chạy bất đồng bộ qua SQS và SNS.

![Ticketing Platform Architecture](/images/2-Proposal/architecture.jpg)


*Dịch vụ AWS sử dụng*
- *Amazon CloudFront*: Phát website và chuyển /bookings, /checkin tới API (1 distribution).
- *AWS WAF*: Bảo vệ cơ bản và giới hạn tốc độ, gắn vào CloudFront.
- *Amazon S3*: Chứa website (1 bucket riêng tư) và log CloudTrail (1 bucket).
- *Amazon Cognito*: Đăng nhập, đăng ký, 3 nhóm customer, staff, admin (1 user pool).
- *Amazon API Gateway*: HTTP API với JWT authorizer (2 route).
- *AWS Lambda*: Booking, Check-in, Ticket, Notification (4 hàm).
- *Amazon DynamoDB*: Events, Bookings, Tickets (3 bảng, on-demand).
- *Amazon SQS*: Hàng đợi phát vé và dead-letter queue (2 hàng đợi).
- *Amazon SNS*: Thông báo vé đã phát hành và cảnh báo vận hành (2 topic).
- *Amazon SES*: Gửi email chứa mã vé.
- *AWS KMS*: Khóa tự quản lý mã hóa DynamoDB, SQS, SNS và SSM (1 khóa).
- *AWS Systems Manager Parameter Store*: Giữ bí mật của header origin (1 tham số SecureString).
- *Amazon CloudWatch*: 9 alarm và 1 dashboard.
- *AWS CloudTrail*: Ghi lại các lệnh gọi API quản trị (1 trail).
- *AWS IAM*: Role riêng cho mỗi Lambda và role quản trị có MFA.

*Thiết kế thành phần*
- *Client*: Customer và Staff/Admin dùng web app trên trình duyệt (HTML, JavaScript).
- *Frontend và edge*: CloudFront, WAF và S3 phát và bảo vệ website; Cognito đứng riêng để đăng nhập.
- *API*: API Gateway xác thực JWT và giới hạn tốc độ.
- *Xử lý nghiệp vụ*: Booking Lambda (đặt vé), Check-in Lambda (xác thực vé), Ticket Lambda (phát vé), Notification Lambda (gửi email).
- *Dữ liệu và hàng đợi*: DynamoDB lưu dữ liệu; SQS phát vé; SNS phát thông báo; DLQ giữ message lỗi.
- *Dùng chung*: KMS, SSM, CloudWatch, CloudTrail, IAM.

*Luồng xử lý chính*
- Đăng nhập: Trình duyệt tải website từ CloudFront (đọc từ S3), chuyển sang Cognito Managed login, nhận mã xác thực và đổi lấy token bằng PKCE.
- Đặt vé: Trình duyệt gọi POST /bookings qua CloudFront kèm JWT. API Gateway xác thực JWT, Booking Lambda ghi DynamoDB bằng giao dịch (trừ vé và tạo booking) rồi gửi message vào SQS. Ticket Lambda tạo vé và publish lên SNS, Notification Lambda gửi email qua SES. Message lỗi quá số lần cho phép được chuyển sang DLQ.
- *Check-in*: Nhân viên chọn sự kiện, quét mã QR hoặc nhập mã vé. Check-in Lambda kiểm tra nhóm quyền rồi cập nhật có điều kiện vé từ ISSUED sang USED, trả kết quả hợp lệ, đã sử dụng hoặc không hợp lệ.

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*
Dự án gồm 4 giai đoạn trong 4 tuần:
1.  *Nghiên cứu và vẽ kiến trúc (Tuần 1)*: Chốt yêu cầu, thiết kế dữ liệu (ba bảng, khóa, chỉ mục), vẽ sơ đồ AWS, chuẩn bị tài khoản (MFA, Budgets, Region) và tạo Cognito. Dùng AWS Pricing Calculator để ước tính và điều chỉnh.
2.  *Điều chỉnh kiến trúc để tối ưu chi phí và giải pháp (Tuần 2)*: Chọn HTTP API thay vì REST API, không dùng VPC để tránh phí NAT Gateway và endpoint, dùng SQS Standard kèm ghi idempotent thay vì FIFO.
3. *Xây dựng và tích hợp hệ thống (Tuần 3)*: Triển khai các dịch vụ AWS gồm DynamoDB, SQS, SNS, SES, Lambda, API Gateway, CloudFront, WAF, S3 và KMS. Phát triển website, xây dựng các chức năng nghiệp vụ, tích hợp xác thực Cognito và kết nối các thành phần theo kiến trúc đã thiết kế.
4. *Kiểm thử, hoàn thiện và triển khai (Tuần 4)*: Kiểm thử luồng nghiệp vụ end-to-end, kiểm tra khả năng xử lý trùng lặp, xác thực và phân quyền, kiểm tra bảo mật và xử lý lỗi. Thiết lập CloudWatch, CloudTrail để giám sát và theo dõi hoạt động hệ thống, đánh giá chi phí thực tế và hoàn thiện tài liệu triển khai.

*Phạm vi*
- *Trong phạm vi*: đăng nhập, đặt vé, xem mã QR, check-in, email xác nhận, bảo mật, giám sát và tài liệu hướng dẫn.
- *Ngoài phạm vi (giai đoạn sau)*: thanh toán, hoàn hoặc hủy vé, chọn chỗ ngồi, giao diện quản trị sự kiện, API liệt kê sự kiện và tra cứu booking, tên miền riêng và đưa SES ra khỏi sandbox, VPC, đa vùng, CI/CD.

*Yêu cầu kỹ thuật*
- *Frontend*: Trang web HTML và JavaScript, đăng nhập Cognito Managed login với PKCE, tạo mã QR và quét mã QR bằng camera, lưu token ở sessionStorage, không xử lý mật khẩu.
- *Backend*: AWS Lambda (Python, kiến trúc arm64) dùng boto3; giao dịch DynamoDB TransactWriteItems; SQS kích hoạt Lambda với phản hồi lỗi từng message (batchItemFailures); idempotency bằng ghi có điều kiện.
- *Bảo mật*: IAM quyền tối thiểu theo từng tài nguyên, role quản trị có MFA; KMS khóa tự quản lý; không hard-code thông tin xác thực (bí mật lưu SSM SecureString, quét bí mật trước khi đưa lên GitHub).
- *Công cụ*: AWS Management Console, CloudShell và AWS CLI để triển khai; GitHub (bật secret scanning) để lưu mã nguồn.

*Tiêu chí nghiệm thu*
1.  Đặt đồng thời nhiều request cho số vé còn lại ít hơn nhu cầu: số vé bán ra không bao giờ vượt số vé còn.
2.  Gửi lại cùng một bookingId không trừ vé lần hai.
3.  Sau khi đặt, vé được tạo trong DynamoDB và khách nhận email chứa mã vé.
4.  Check-in: lần đầu hợp lệ, lần hai báo đã sử dụng, vé sai sự kiện báo không hợp lệ; tài khoản customer gọi check-in bị từ chối.
5.  Gọi thẳng API Gateway (bỏ qua CloudFront) bị từ chối.
6.  Message lỗi chuyển sang DLQ và alarm gửi email cảnh báo.
7.  Không còn thông tin xác thực trong code hoặc repository; IAM Access Analyzer không còn cảnh báo quyền quá rộng.

### 5. Lộ trình & Mốc triển khai
- *Tuần 1*: Phân tích, thiết kế dữ liệu và kiến trúc, chuẩn bị tài khoản, tạo Cognito và người dùng thử. Mốc M1: thiết kế được duyệt, đăng nhập Cognito hoạt động.
- *Tuần 2*: Tạo DynamoDB và kiểm thử giao dịch; SQS, DLQ, SNS, SES; bốn hàm Lambda với IAM role tối thiểu. Mốc M2: đặt vé, phát vé và email chạy được ở mức backend.
- *Tuần 3*: API Gateway với JWT authorizer; S3, CloudFront, WAF; header origin và SSM; KMS; hoàn thiện website. Mốc M3: toàn bộ luồng chạy qua website và CloudFront, API không truy cập trực tiếp được.
- *Tuần 4*: CloudWatch alarm và dashboard; CloudTrail; kiểm thử đồng thời; siết IAM và role quản trị có MFA; dọn dữ liệu thử; viết tài liệu và chuẩn bị demo; tính lại chi phí bằng AWS Pricing Calculator. Mốc M4: đạt các tiêu chí nghiệm thu, sẵn sàng demo.
- *Sau triển khai*: Dọn tài nguyên để tránh phát sinh phí; nghiên cứu mở rộng (thanh toán, quản lý sự kiện, tên miền riêng).

### 6. Ước tính ngân sách
Có thể xem chi phí trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=621f38b12a1ef026842ba2ddfe46ff936ed4ab01)
Hoặc tải [tệp ước tính ngân sách](../attachments/budget_estimation.pdf).

*Chi phí hạ tầng (ước tính ở quy mô workshop 100–200 người dùng, Region Singapore ap-southeast-1)*
- AWS KMS (1 Customer Managed Key): 1,00 USD/tháng (phí duy trì khóa; lời gọi API nằm trong hạn mức miễn phí).
- Amazon CloudFront & AWS WAF (gói Free flat-rate): 0,00 USD/tháng (1 triệu request, 100 GB băng thông, tối đa 5 security rule).
- Amazon S3 (1 bucket website tĩnh + 1 bucket log CloudTrail): ~0,05 USD/tháng (dưới 1 GB lưu trữ và vài nghìn request).
- Amazon Cognito (1 User Pool gói Essentials): 0,00 USD/tháng (miễn phí dưới 10.000 người dùng hoạt động/tháng).
- Amazon API Gateway (HTTP API): ~0,01 USD/tháng (vài nghìn request/tháng).
- AWS Lambda (4 hàm Python arm64): 0,00 USD/tháng (nằm trong Free Tier 1 triệu request/tháng).
- Amazon DynamoDB (3 bảng chế độ On-demand): ~0,05 USD/tháng (lượng đọc/ghi và lưu trữ ở quy mô workshop).
- Amazon SQS (2 hàng đợi) & Amazon SNS (2 topic): 0,00 USD/tháng (nằm trong Free Tier 1 triệu request/tháng).
- Amazon SES (gửi email xác nhận vé): ~0,02 USD/tháng (100–200 email/tháng).
- AWS Systems Manager Parameter Store (1 tham số Standard SecureString): 0,00 USD/tháng.
- Amazon CloudWatch (9 alarm, 1 dashboard, lưu log 1 tháng): ~0,10 USD/tháng (alarm và dashboard nằm trong Free Tier; phát sinh nhỏ ở log).
- AWS CloudTrail (1 trail Management events): 0,00 USD/tháng (bản sao đầu tiên miễn phí, lưu trữ tính chung ở S3).

*Tổng*: ~1,23 USD/tháng (ước tính khoảng 1,2 – 1,5 USD/tháng, tương đương 15 – 18 USD/12 tháng).


### 7. Đánh giá rủi ro
*Ma trận rủi ro*
- Chi phí vượt dự kiến: Ảnh hưởng trung bình, xác suất thấp.
- Lộ thông tin xác thực (header origin, mật khẩu người dùng thử): Ảnh hưởng cao, xác suất thấp.
- Cấu hình IAM hoặc KMS sai gây lỗi AccessDenied: Ảnh hưởng trung bình, xác suất trung bình.
- Mất quyền quản trị khi hạ quyền người dùng: Ảnh hưởng cao, xác suất thấp.
- Booking kẹt ở trạng thái PENDING khi gửi SQS lỗi: Ảnh hưởng trung bình, xác suất thấp.
- Tranh chấp ghi khi mở bán đông (lỗi 503 tạm thời): Ảnh hưởng trung bình, xác suất trung bình.
- Email vào thư rác, SES ở chế độ sandbox: Ảnh hưởng thấp, xác suất cao.
- Tấn công hoặc lạm dụng API, gọi thẳng API bỏ qua WAF: Ảnh hưởng trung bình, xác suất thấp.
- Chậm tiến độ do một người thực hiện: Ảnh hưởng trung bình, xác suất trung bình.
Chiến lược giảm thiểu
- Chi phí: AWS Budgets cảnh báo, giới hạn tốc độ ở WAF và API Gateway, đặt thời hạn lưu log, dọn tài nguyên sau workshop.
- Thông tin xác thực: Không hard-code, bí mật lưu SSM SecureString, không commit và không chụp màn hình giá trị bí mật, quét bí mật trước khi đưa lên GitHub, đổi giá trị định kỳ, xóa hoặc đổi mật khẩu người dùng thử.
- Quyền: Cấp theo từng bước và kiểm thử ngay, đọc log CloudWatch, dùng IAM Access Analyzer; thử role quản trị trước khi gỡ quyền cũ.
- Booking kẹt: Client thử lại cùng bookingId, alarm tuổi message SQS, đề xuất Lambda quét định kỳ ở giai đoạn sau.
- Tranh chấp ghi: Thử lại với độ trễ tăng dần cùng bookingId; giới hạn số lượng mỗi lần đặt; nếu mở rộng thì chia nhỏ bộ đếm vé.
- Email: Xác minh địa chỉ gửi và nhận khi demo; khi triển khai thật dùng tên miền riêng, DKIM, SPF, DMARC và xin production access.
- Tấn công: WAF, throttling, JWT, kiểm tra header origin ở Lambda; Shield Standard tự động với CloudFront.
- Tiến độ: Chia 4 tuần có đệm, ưu tiên luồng cốt lõi trước phần giám sát.
Kế hoạch dự phòng
- Check-in thủ công bằng danh sách vé xuất từ DynamoDB, hoặc nhập mã vé bằng tay, nếu camera hay mạng gặp sự cố.
- Khôi phục dữ liệu DynamoDB bằng point-in-time recovery nếu code ghi sai.
- Chuyển WAF sang chế độ giám sát (monitor mode) nếu chặn nhầm người dùng thật.
- Quay lại cấu hình IAM hoặc KMS cũ nếu thay đổi gây lỗi; dùng tài khoản root có MFA làm phương án khẩn cấp.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*: Luồng đặt vé và check-in chạy tự động, không bán quá số vé, không tạo vé trùng, mỗi vé chỉ dùng một lần. Hệ thống có thể mở rộng từ quy mô workshop lên hàng chục nghìn lượt đặt vé mỗi tháng mà không đổi kiến trúc.
*Giá trị dài hạn*: Một nền tảng và bộ tài liệu workshop có thể tái sử dụng, làm cơ sở thêm thanh toán, quản lý sự kiện và nhiều sự kiện cùng lúc ở các dự án sau.
