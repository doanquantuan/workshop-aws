---
title: "Blog 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# CHẶN BOT VÀ SPAM FORM LIÊN HỆ VỚI AWS WAF VÀ AWS LAMBDA

## 1. Đặt vấn đề
Các biểu mẫu liên hệ công khai thường bị bot tự động gửi hàng nghìn request rác mỗi tuần, làm nhiễu dữ liệu khách hàng và gây lãng phí tài nguyên. Giải pháp là kết hợp **AWS WAF** để lọc sớm ở tầng biên và **AWS Lambda** để kiểm tra sâu nội dung mà không cần dùng CAPTCHA ở mọi lần gửi.

---

## 2. Kiến trúc & Luồng xử lý
1. Người dùng gửi form đến **Amazon API Gateway** (REST API).
2. **AWS WAF Web ACL** gắn trên API stage kiểm tra request đến; request xấu bị chặn ngay để tránh kích hoạt Lambda.
3. Request hợp lệ chuyển tới **AWS Lambda** để kiểm tra nội dung, lưu vào **Amazon DynamoDB** và gửi thông báo qua **Amazon SES**.
4. **Amazon CloudWatch** ghi log các request bị chặn để theo dõi và tinh chỉnh.

---

## 3. Các lớp bảo vệ chính
* **AWS Managed Rules:** Sử dụng *Common Rule Set*, *Known Bad Inputs* và *Bot Control* (cân nhắc chi phí) để chặn tấn công web và bot phổ biến.
* **Rate Limiting:** Tạo rate-based rule giới hạn số request từ cùng một IP trong 5 phút (ví dụ 100 requests); nên chạy chế độ `Count` trước khi bật `Block` để tránh chặn nhầm.
* **Kiểm tra nội dung trong Lambda:** Từ chối tin nhắn chứa quá nhiều URL (> 2), đánh dấu từ khóa spam và kiểm tra trường ẩn **Honeypot** (lớp bổ sung, không dùng đơn lẻ).
* **Lưu trữ & Theo dõi:** Tin nhắn nghi ngờ được gắn trạng thái `pending_review` (không gửi SES) để tránh mất dữ liệu thật; bật WAF logging để điều chỉnh ngoại lệ khi cần.

---

## 4. Kết luận
Kết hợp AWS WAF và AWS Lambda giúp giảm đáng kể lượng request rác, tiết kiệm chi phí thực thi và đảm bảo hộp thư chỉ nhận các liên hệ hợp lệ.

---

## 5. Hình ảnh & Liên kết tham khảo

* **Hình ảnh:**

![Blog 1](/images/3-BlogsPosted/blog1.png)

* **Liên kết bài viết:** <https://www.facebook.com/share/p/1HGwaeynTD/>
