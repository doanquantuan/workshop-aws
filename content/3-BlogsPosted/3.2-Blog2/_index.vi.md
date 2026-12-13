---
title: "Blog 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# MỘT IAM POLICY CHO HÀNG TRĂM LAMBDA FUNCTIONS: MỞ RỘNG PHÂN QUYỀN AWS VỚI ATTRIBUTE-BASED ACCESS CONTROL (ABAC)

## 1. Giới thiệu

Khi số lượng AWS Lambda functions trong hệ thống tăng lên, việc phân quyền bằng IAM policy dựa trên danh sách ARN cố định trở nên khó quản lý và dễ sai sót: mỗi lần tạo mới một function lại phải cập nhật lại policy. **Attribute-Based Access Control (ABAC)** giải quyết bài toán này bằng cách kiểm soát quyền truy cập dựa trên **tags** của IAM principal (user/role) và của tài nguyên (resource). Nhờ đó, tổ chức chỉ cần một policy dùng chung để so khớp tags thay vì phải duy trì policy riêng cho từng function.

---

## 2. Nguyên lý hoạt động

Trong mô hình minh họa, hệ thống sử dụng một tag key duy nhất là `Project` với hai dự án mẫu là `falcon` và `eagle`. IAM Role của developer và các Lambda function thuộc cùng một dự án sẽ mang cùng giá trị `Project`. Khi developer thực hiện thao tác, IAM sẽ so sánh tag của role đang gọi với tag của function đích; biến `${aws:PrincipalTag/Project}` trong policy sẽ được thay thế bằng giá trị tag của role tại thời điểm đánh giá.

**Các condition keys thường dùng trong ABAC:**
* `aws:PrincipalTag`: Tags của IAM user hoặc role đang gọi API.
* `aws:ResourceTag`: Tags của tài nguyên đang được truy cập.
* `aws:RequestTag`: Tags được gửi kèm trong yêu cầu tạo mới hoặc cập nhật tài nguyên.
* `aws:TagKeys`: Danh sách các tag keys có trong yêu cầu, dùng để giới hạn các key được phép sử dụng.

> **Lưu ý:** Toán tử `StringEquals` so sánh giá trị tag có phân biệt chữ hoa/thường (`falcon` khác `Falcon`). Cần thống nhất quy ước đặt tên tag ngay từ đầu (ví dụ: luôn viết thường).

---

## 3. Triển khai ABAC

### 3.1. Gắn tags cho IAM Role và Lambda Function
* **IAM Role dự án Falcon:** `Project=falcon`
* **IAM Role dự án Eagle:** `Project=eagle`
* **Lambda `falcon-order-handler`:** `Project=falcon`, `Environment=development`
* **Lambda `eagle-payment-handler`:** `Project=eagle`, `Environment=development`

Thực hiện gắn tag cho IAM Role (`falcon-developer`) và Lambda function (`falcon-order-handler`) thông qua AWS CLI hoặc Console.

### 3.2. Policy dùng chung (Shared Policy)
* `lambda:ListFunctions` là thao tác liệt kê tổng quát, không nhắm vào một function cụ thể nên không thể lọc theo tag và bắt buộc dùng `Resource: "*"`.
* Statement thứ hai chỉ cho phép thao tác khi tag `Project` của function trùng khớp với tag `Project` của role. Role Falcon có thể thao tác trên các function thuộc dự án Falcon nhưng không thể truy cập function của dự án Eagle.
* Khi thêm function mới, chỉ cần gắn đúng tag `Project` mà không cần chỉnh sửa danh sách ARN trong policy.

### 3.3. Kiểm soát tags khi tạo function
Để ngăn developer tạo function mang tag của dự án khác, sử dụng `aws:RequestTag`. Khi tạo function kèm tags, cần cấp cả `lambda:CreateFunction` lẫn `lambda:TagResource` (và `iam:PassRole` nếu function sử dụng execution role).

Điều kiện `ForAllValues:StringEquals` trên `aws:TagKeys` chỉ cho phép gửi hai tag key là `Project` và `Environment`, tránh việc gắn tag tùy ý. Khi triển khai thực tế, cần đối chiếu các condition keys mà từng API action hỗ trợ trong *AWS Service Authorization Reference*.

---

## 4. Kiểm thử phân quyền

Sử dụng role Falcon để kiểm thử hai trường hợp:
* Gọi `GetFunction` trên `falcon-order-handler`: **Thành công**.
* Gọi `GetFunction` trên `eagle-payment-handler`: **Thất bại (`AccessDeniedException`)**.

Lệnh thứ hai bị từ chối theo cơ chế **implicit deny** (không có statement `Allow` nào khớp, không phải do `Deny` tường minh). Có thể sử dụng **IAM Policy Simulator** để kiểm tra trước khi áp dụng rộng rãi. Việc kiểm thử cần thực hiện cả hai chiều: đảm bảo cấp đúng quyền trong dự án và chặn truy cập ngoài phạm vi dự án.

---

## 5. Bảo mật và bảo vệ tags

ABAC chỉ an toàn khi tags được kiểm soát chặt chẽ. Nếu developer có thể tự ý thay đổi tag `Project` trên function hoặc trên chính role của mình, họ có thể leo thang đặc quyền để chiếm quyền truy cập tài nguyên của dự án khác.

**Các biện pháp bảo vệ:**
* Giới hạn chặt các quyền `lambda:TagResource`, `lambda:UntagResource`, `iam:TagRole`, `iam:UntagRole`.
* Kết hợp **Permissions Boundary** hoặc **Service Control Policies (SCP)** để tạo lớp giới hạn bổ sung.
* Tách biệt quyền quản lý Lambda của developer với quyền của Lambda execution role.

Ngoài ra, cần áp dụng policy chặn sửa hoặc gỡ tag `Project` trên các function đã có tag (dùng điều kiện `Null` với giá trị `"false"` để vẫn cho phép gắn tag lúc khởi tạo function mới) và trên IAM Role. Cần kiểm thử lại luồng tạo function kèm tags trên cả Console, CLI và IaC vì hành vi gọi API có thể khác nhau.

---

## 6. Kết luận

ABAC giúp mở rộng phân quyền AWS Lambda linh hoạt mà không phải cập nhật policy theo từng ARN. Bằng cách kết hợp `aws:PrincipalTag`, `aws:ResourceTag`, `aws:RequestTag` và `aws:TagKeys`, tổ chức có thể duy trì một chính sách dùng chung, tự động kiểm soát truy cập theo dự án. Để mô hình này tuân thủ đúng nguyên tắc **Least Privilege**, cần thống nhất quy ước tag ngay từ đầu và bảo vệ chặt chẽ quyền thay đổi tags.

---

## 7. Hình ảnh & Liên kết


* **Hình ảnh:** blog2.png
* **Liên kết bài viết:** https://www.facebook.com/share/p/19Xgo3yP25/
