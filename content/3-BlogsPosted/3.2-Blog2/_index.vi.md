---
title: "Blog 2"
date: 2026-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# MỘT IAM POLICY CHO HÀNG TRĂM LAMBDA FUNCTIONS: MỞ RỘNG PHÂN QUYỀN AWS VỚI ATTRIBUTE-BASED ACCESS CONTROL (ABAC)

## 1. Giới thiệu
Khi số lượng AWS Lambda functions tăng nhanh, việc quản lý IAM policy theo danh sách ARN cố định trở nên cồng kềnh. **Attribute-Based Access Control (ABAC)** giải quyết vấn đề này bằng cách phân quyền dựa trên **tags** của IAM principal và tài nguyên, giúp dùng chung một policy duy nhất cho nhiều function.

---

## 2. Nguyên lý & Triển khai
* **Cơ chế so khớp:** IAM Role của developer và các Lambda function cùng dự án mang chung tag (ví dụ `Project=falcon` hoặc `Project=eagle`). Policy dùng `${aws:PrincipalTag/Project}` để đối chiếu với `aws:ResourceTag/Project` (so sánh phân biệt hoa/thường).
* **Kiểm soát khi tạo mới:** Sử dụng `aws:RequestTag/Project` và `aws:TagKeys` (giới hạn chỉ cho phép `Project`, `Environment`) kết hợp `lambda:CreateFunction` và `lambda:TagResource` để ngăn tạo tài nguyên mang tag dự án khác.
* **Kiểm thử:** Role Falcon thao tác được trên `falcon-order-handler` nhưng bị từ chối (`AccessDeniedException` qua implicit deny) khi truy cập `eagle-payment-handler`.

---

## 3. Bảo mật & Bảo vệ tags
ABAC chỉ an toàn khi tags được kiểm soát chặt:
* Giới hạn quyền `lambda:TagResource`, `lambda:UntagResource`, `iam:TagRole`, `iam:UntagRole` để tránh leo thang đặc quyền.
* Dùng policy `Deny` chặn sửa tag `Project` trên các function đã có tag (kết hợp điều kiện `Null: false`) và trên IAM Role; có thể bổ sung Permissions Boundary hoặc SCP.

---

## 4. Kết luận
ABAC giúp mở rộng phân quyền Lambda linh hoạt mà không cần cập nhật policy theo từng ARN, đảm bảo nguyên tắc **Least Privilege** khi quy ước tag được thống nhất và bảo vệ chặt chẽ.

---

* **Hình ảnh:**

![Blog 2](/images/3-BlogsPosted/blog2.png)

* **Liên kết bài viết:** <https://www.facebook.com/share/p/19Xgo3yP25/>
