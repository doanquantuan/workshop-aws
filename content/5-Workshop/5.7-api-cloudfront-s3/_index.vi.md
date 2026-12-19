---
title: "API Gateway, CloudFront, WAF & S3"
date: 2026-12-18
weight: 7
chapter: false
pre: " <b> 5.7 </b> "
---

#### Tổng quan về lớp giao tiếp, biên mạng và Frontend

Phần này hoàn thiện **cửa ngõ truy cập từ bên ngoài** cho toàn bộ hệ thống đặt vé sự kiện bằng cách kết hợp 4 dịch vụ quản lý của AWS:

- **Amazon API Gateway (HTTP API):** Đóng vai trò cổng API thống nhất (ticketing-api), định tuyến các yêu cầu HTTP tới các hàm Lambda tương ứng, tích hợp sẵn **Cognito JWT Authorizer** để xác thực người dùng ngay tại cổng vào, đồng thời áp dụng giới hạn tốc độ (throttling) và cấu hình CORS.
- **Amazon CloudFront:** Mạng phân phối nội dung (CDN) làm **điểm truy cập duy nhất** cho cả website tĩnh (S3) lẫn API (API Gateway) trên cùng một tên miền, giúp giảm độ trễ, loại bỏ phức tạp về CORS và ẩn địa chỉ gốc phía sau.
- **AWS WAF:** Tường lửa ứng dụng web gắn trực tiếp lên CloudFront để chặn các tấn công web phổ biến (managed rules) và giới hạn tốc độ truy cập (rate limiting) nhằm bảo vệ hệ thống lúc mở bán đông người. Kết hợp cùng header bí mật X-Origin-Verify, hệ thống ngăn chặn hoàn toàn việc gọi thẳng vào API Gateway bỏ qua WAF.
- **Amazon S3:** Lưu trữ giao diện web tĩnh (HTML/CSS/JS) trong bucket riêng tư (**Block all public access**) và chỉ cho phép CloudFront đọc nội dung thông qua Origin Access Control (OAC).

#### Nội dung thực hiện

Trong phần này, bạn sẽ lần lượt hoàn thành ba bước:

1. [API Gateway](5.7.1-api-gateway/): Tạo HTTP API (ticketing-api), cấu hình các route (/bookings, /checkin), gắn Cognito JWT Authorizer, thiết lập throttling, CORS và kiểm thử bằng JWT token thật.
2. [CloudFront & WAF](5.7.2-cloudfront-waf/): Dựng CloudFront distribution (ticketing-cdn) trỏ về API Gateway, bật AWS WAF (rate limiting & managed rules) và cấu hình header bí mật X-Origin-Verify để khóa đường gọi trực tiếp API.
3. [S3 – Triển khai Frontend](5.7.3-s3-frontend/): Tạo S3 bucket riêng tư chứa mã nguồn giao diện web, cấu hình file config.js kết nối Cognito/API và gắn S3 làm origin trên cùng CloudFront distribution để vận hành trọn vẹn ứng dụng trên trình duyệt.
