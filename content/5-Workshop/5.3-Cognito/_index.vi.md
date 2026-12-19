---
title : "Thiết lập Amazon Cognito"
date : 2026-12-18
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

#### Tổng quan về Amazon Cognito

**Amazon Cognito** là dịch vụ quản lý định danh và xác thực người dùng được AWS quản lý hoàn toàn (fully managed), giúp bạn dễ dàng bổ sung tính năng đăng ký, đăng nhập và kiểm soát truy cập cho ứng dụng web và di động mà không cần tự xây dựng hay vận hành hệ thống xác thực riêng.

Trong hệ thống đặt vé sự kiện serverless của workshop này, **Amazon Cognito User Pool** đảm nhiệm tầng định danh và phân quyền với các vai trò chính:

- **Quản lý thư mục người dùng (User Directory):** Lưu trữ thông tin tài khoản, hỗ trợ đăng nhập bằng email và cho phép khách hàng tự đăng ký (self-registration).
- **Cấp phát JSON Web Tokens (JWT):** Sau khi người dùng đăng nhập thành công, Cognito cấp phát bộ token (IdToken, AccessToken, RefreshToken) theo chuẩn OIDC/OAuth 2.0.
- **Phân quyền theo nhóm (User Groups):** Tổ chức người dùng thành 3 nhóm vai trò **admin** (quản trị viên), **customer** (khách hàng đặt vé) và **staff** (nhân viên check-in). Tên nhóm được đính kèm trong claim cognito:groups của JWT để các hàm Lambda kiểm tra quyền chính xác.
- **Tích hợp trực tiếp với API Gateway:** Ở phần sau của workshop, API Gateway (HTTP API) sẽ dùng JWT Authorizer xác thực trực tiếp token do Cognito cấp phát ngay tại lớp cổng vào, chặn sớm các yêu cầu không hợp lệ trước khi gọi tới Lambda.

#### Nội dung thực hiện

Trong phần này, bạn sẽ lần lượt hoàn thành hai bước:

1. [Tạo một User Pool](5.3.1-create-user-pool/): Khởi tạo Cognito User Pool cho ứng dụng Single-Page Application (ticketing-web), cấu hình đăng nhập bằng email, bật tự đăng ký và tạo 3 nhóm vai trò (admin, customer, staff).
2. [Tạo người dùng mẫu và kiểm thử](5.3.2-test-user-pool/): Tạo 3 tài khoản thử nghiệm tương ứng với từng nhóm, cấu hình App Client để kiểm thử đăng nhập qua AWS CloudShell, lấy bộ JWT token thật và kiểm tra claim cognito:groups trong IdToken.
