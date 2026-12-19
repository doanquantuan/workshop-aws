---
title : "Tạo một User Pool"
date : 2026-12-18
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

#### Bước 1: Tạo Cognito User Pool
1. Ở thanh tìm kiếm, gõ Cognito và mở dịch vụ. Chọn **Create user pool**.
![user pool](/images/5-Workshop/5.3-Cognito/user-pool.png)
2. Ở **Application type**, chọn **Single-page application (SPA)**. Ở Name your application, nhập `ticketing-web`.
![name user pool](/images/5-Workshop/5.3-Cognito/name-user-pool.png)
3. Ở **Configure options**:
- Sign-in identifiers: chọn **Email**.
- Bật self-registration để khách tự đăng ký.
- Required attributes for sign-up: chọn **email**.
![user pool config options](/images/5-Workshop/5.3-Cognito/user-pool-config-options.png)
4. Ở **Add a return URL**, nhập `http://localhost:3000`. Có thể đổi sau khi có tên miền thật.
5. Chọn **Create user directory** và đợi vài giây.
![create user directory](/images/5-Workshop/5.3-Cognito/create-user-directory.png)
6. Bạn sẽ ở trang tổng quan của app. Gói tính năng mặc định là Essentials. Theo tài liệu AWS, Lite và Essentials đều có free tier hằng tháng không hết hạn. Nên mức dùng thử nghiệm của bạn gần như không tốn phí, nhưng hãy xem lại trang giá Cognito vì giá tính theo số người dùng hoạt động mỗi tháng.
![summary app](/images/5-Workshop/5.3-Cognito/finish-create.png)
7. Ghi lại **User pool ID** (dạng ap-southeast-1_xxxxxxxxx).
![user-pool-id](/images/5-Workshop/5.3-Cognito/user-pool-id.png)

#### Bước 2: Tạo nhóm vai trò
1. Vào User pool vừa tạo, chọn menu **Groups**, rồi chọn **Create group**:
![create group](/images/5-Workshop/5.3-Cognito/create-group.png)
2. Nhập **Group name**: `admin` (dành cho quản trị viên). **Precedence**: `1`
{{% notice info %}}
Phần IAM role để trống. Precedence càng nhỏ thì ưu tiên càng cao. Tên nhóm sẽ xuất hiện trong claim cognito:groups của JWT, nên Lambda sau này dựa vào đó để kiểm tra quyền.
{{% /notice %}}
![config create group](/images/5-Workshop/5.3-Cognito/config-create-group.png)
3. Chọn **Create group**

4. Thực hiện tạo các nhóm tương tự với `customer` (**Precedence**: `5`) và `staff` (**Precedence**: `10`).

