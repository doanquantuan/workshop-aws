---
title : "Các bước chuẩn bị"
date : 2026-12-18
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### Bảo vệ tài khoản root
Đăng nhập bằng root, chọn tên tài khoản góc trên bên phải, vào Security credentials, bật MFA. Sau đó chỉ dùng root khi bắt buộc.

#### Thiết lập IAM User và phân quyền quản trị thông qua IAM Role (MFA & Least Privilege)
**Bước 1: Tạo IAM User** `admin-dev`
1. Đăng nhập AWS bằng **Root Account**.
2. Mở **IAM** → **Users** → **Create user**.
3. Nhập username `admin-dev`.
4. Bật quyền truy cập **AWS Management Console** và tạo mật khẩu cho User. Chọn **Next**.
![create admin dev](/images/5-Workshop/5.2-Prerequisite/create-admin-dev.png)
6. Ở **Set permissions**, chọn **Next**. **Create User**.
![set permissions](/images/5-Workshop/5.2-Prerequisite/set-permissions.png)
7. Mở User vừa tạo, vào **Security credentials → Assign MFA device**, thiết lập MFA.
![create setup MFA](/images/5-Workshop/5.2-Prerequisite/setup-mfa.png)

**Bước 2: Tạo Role** `ticketing-admin`
1. Mở **IAM** → **Roles** → **Create role**.
![create role ticketing admin](/images/5-Workshop/5.2-Prerequisite/create-role-ticketing-admin.png)
2. Trusted entity type chọn **AWS account**, **This account**, tích **Require MFA**. Chọn **Next**.
![select role type](/images/5-Workshop/5.2-Prerequisite/select-role-type.png)
3. Gắn policy **AdministratorAccess**, chọn **Next**.
![create role ticketing admin](/images/5-Workshop/5.2-Prerequisite/add-permistion.png)
4. Role name `ticketing-admin`, rồi **Create role**.
![create role name](/images/5-Workshop/5.2-Prerequisite/role-name.png)
5. Mở Role vừa tạo, tab **Trust relationships** → **Edit trust policy**, thay bằng nội dung sau (thay `ACCOUNT_ID`):
```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::ACCOUNT_ID:user/admin-dev"
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "Bool": {
        "aws:MultiFactorAuthPresent": "true"
      }
    }
  }]
}
```
6. Ở trang Role, mục **Maximum session duration**, kiểm tra là 1 hour.
![create role name](/images/5-Workshop/5.2-Prerequisite/maximum-session-duration.png)

**Bước 3: Cấp quyền AssumeRole cho** `admin-dev`
Mở User `admin-dev` → **Permissions** → **Add permissions** → **Create inline policy** → **JSON**:
```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::ACCOUNT_ID:role/ticketing-admin"
  }]
}
```

Đặt tên `assume-ticketing-admin`, rồi tạo policy.

**Bước 4: Cấp quyền đọc thông tin AWS**
1. Mở User admin-dev → **Permissions** → **Add permissions**.
2. Chọn **Attach policies directly**.
3. Tìm và chọn policy **ReadOnlyAccess**. Chọn **Next**.
![create role name](/images/5-Workshop/5.2-Prerequisite/ReadOnlyAccess.png)

4. Chọn **Add permissions**.

Sau bước này, admin-dev có:
- *ReadOnlyAccess*: xem thông tin và cấu hình tài nguyên.
- *assume-ticketing-admin*: chuyển sang Role quản trị khi cần.
- *MFA*: xác thực bổ sung khi AssumeRole.

**Bước 5: Kiểm tra khả năng chuyển Role**
1. Đăng xuất Root Account.
2. Đăng nhập bằng admin-dev và xác thực MFA.
3. Chọn tên tài khoản ở góc trên bên phải → **Switch role**.
4. Nhập Account ID và Role name ticketing-admin.
5. Xác nhận chuyển Role thành công bằng cách thực hiện thao tác quản trị.


#### **Thiết lập cảnh báo chi phí (AWS Budget).**
1. Truy cập **Billing and Cost Management → Budgets → Create budget**.
![create budget](/images/5-Workshop/5.2-Prerequisite/create-budget.png)
2. Chọn mẫu **Monthly cost budget**.
![template budget](/images/5-Workshop/5.2-Prerequisite/template-budget.png)
3. Đặt tên budget `ticketing-monthly-cost-budget`
4. Đặt ngân sách hàng tháng là **10 USD**.
5. Nhập địa chỉ email nhận thông báo khi chi phí đạt ngưỡng cảnh báo.
6. Chọn **Create budget** để hoàn tất.
![budget name](/images/5-Workshop/5.2-Prerequisite/budget-name.png)


#### Thiết lập Region
Chọn Asia Pacific (Singapore) ap-southeast-1 ở góc trên bên phải, và dùng Region này cho mọi tài nguyên. Ngoại lệ duy nhất là Web ACL của WAF gắn CloudFront, phải tạo ở us-east-1 (khi tới bước đó tôi sẽ nhắc lại).

#### Quy ước đặt tên tài nguyên AWS
Dùng tiền tố ticketing- cho mọi tài nguyên và gắn tag Project = ticketing để dễ tìm và dọn dẹp.
