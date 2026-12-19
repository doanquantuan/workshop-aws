---
title : "Tạo người dùng mẫu và kiểm thử"
date : 2026-12-18
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

#### Tạo user thử nghiệm
1.	Vào menu **Users**, chọn **Create user**.

![create-test-user](/images/5-Workshop/5.3-Cognito/create-test-user.png)
2.	Điền các trường:
- Invitation message: chọn **Don't send an invitation**.
- Email address: ví dụ `customer1@example.com`.
- Bật **Mark email address as verified**.
- Temporary password: chọn **Set a password** và nhập mật khẩu tạm `Password123@`.

![config-test-user](/images/5-Workshop/5.3-Cognito/config-test-user.png)

3.	Chọn **Create user**.
![create-user](/images/5-Workshop/5.3-Cognito/create-user.png)

Lặp lại cho staff1@example.com và admin1@example.com.

4.	Mở từng user, chọn **Add user to group**: customer1 vào customer, staff1 vào staff, admin1 vào admin.

![add-group-user](/images/5-Workshop/5.3-Cognito/add-group-user.png)

![add-customer](/images/5-Workshop/5.3-Cognito/add-customer.png)

#### Kiểm tra bằng token thật

1.	Vào **App clients**, mở **ticketing-web**. Chọn **Edit**.
![app-client](/images/5-Workshop/5.3-Cognito/app-client.png)

2. Bật **ALLOW_USER_PASSWORD_AUTH**. Đây chỉ dùng để test, cuối dự án nên tắt đi.
![allow-user-pw-auth](/images/5-Workshop/5.3-Cognito/allow-user-pw-auth.png)

3.	Ghi lại **Client ID** của app client.

4.	Mở AWS CloudShell, đảm bảo đang chọn Region Asia Pacific (Singapore) – ap-southeast-1. Sau đó, thực hiện lần lượt các lệnh sau:
Bước 1: Thiết lập mật khẩu cố định cho người dùng

Thay thế <POOL_ID> bằng User Pool ID của bạn.
```
aws cognito-idp admin-set-user-password \
  --user-pool-id <POOL_ID> \
  --username customer1@example.com \
  --password 'Password123@' \
  --permanent \
  --region ap-southeast-1
```
Bước 2: Kiểm tra xác thực đăng nhập

Thay thế <CLIENT_ID> bằng App Client ID của bạn.
```
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id <CLIENT_ID> \
  --auth-parameters USERNAME=customer1@example.com,PASSWORD='Password123@' \
  --region ap-southeast-1
```

Kết quả mong đợi: Nếu xác thực thành công, AWS Cognito sẽ trả về thông tin các token như AccessToken, IdToken và RefreshToken (nếu có). Điều này xác nhận người dùng đã được thiết lập mật khẩu và đăng nhập thành công.

![result-test-user](/images/5-Workshop/5.3-Cognito/result-test-user.png)

5.	Kết quả trả về có IdToken, AccessToken, RefreshToken. Dán IdToken vào jwt.io để giải mã. Chỉ dán token của user thử nghiệm, tuyệt đối không dán token của người dùng thật.

6.	Kiểm tra payload có dòng "cognito:groups": ["customer"]. Lặp lại với staff1 và admin1.
![test_idToken](/images/5-Workshop/5.3-Cognito/test_idToken.png)
