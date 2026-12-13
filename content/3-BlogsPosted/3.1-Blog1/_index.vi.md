---
title: "Blog 1"
date: 2026-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# CHẶN BOT VÀ SPAM FORM LIÊN HỆ VỚI AWS WAF VÀ AWS LAMBDA

## 1. Đặt vấn đề

Các biểu mẫu liên hệ (contact form) công khai trên website thường xuyên trở thành mục tiêu của bot tự động, gây ra tình trạng gửi hàng nghìn request rác mỗi tuần (quảng cáo, liên kết độc hại, nội dung vô nghĩa). Điều này không chỉ làm nhiễu dữ liệu khách hàng thật mà còn gây quá tải tài nguyên xử lý và phát sinh chi phí không cần thiết.

Giải pháp được đề xuất là kết hợp **AWS WAF** để lọc sớm các request đáng ngờ ở tầng biên trước khi chạm tới ứng dụng, cùng với **AWS Lambda** để kiểm tra sâu nội dung đối với những trường hợp tinh vi hơn, mà không cần làm phiền người dùng thật bằng CAPTCHA ở mọi lần gửi.

**Yêu cầu kỹ thuật đặt ra:**
* Chặn các request gửi với tần suất bất thường từ cùng một địa chỉ IP.
* Chặn các request có dấu hiệu bot phổ biến (thiếu `User-Agent`, sử dụng công cụ tự động đã biết).
* Lọc nội dung chứa nhiều liên kết đáng ngờ hoặc từ khóa spam.
* Giảm thiểu tác động đến trải nghiệm người dùng thật.

---

## 2. Kiến trúc tổng quan

Hệ thống xử lý form liên hệ được thiết kế theo mô hình Serverless trên AWS với luồng dữ liệu như sau:

1. **Người dùng** gửi dữ liệu form đến **Amazon API Gateway** (REST API).
2. **AWS WAF Web ACL** được liên kết trực tiếp với API Gateway stage để kiểm tra các HTTP request đến.
3. Các request hợp lệ được chuyển tiếp đến **AWS Lambda**.
4. **AWS Lambda** thực hiện kiểm tra nội dung chuyên sâu (honeypot, URL, từ khóa), sau đó lưu vào **Amazon DynamoDB** và gửi email thông báo qua **Amazon SES**.
5. **Amazon CloudWatch** ghi nhận log các request bị chặn để phục vụ giám sát và điều chỉnh quy tắc.

> **Nguyên tắc cốt lõi:** Lọc càng sớm càng tốt. Request xấu bị chặn ngay tại tầng AWS WAF sẽ không kích hoạt Lambda, giúp tiết kiệm chi phí thực thi và bảo vệ tài nguyên phía sau.

---

## 3. Các bước triển khai

### Bước 1: Tạo Web ACL trong AWS WAF
Khởi tạo một Web ACL và gắn với Amazon API Gateway stage (hoặc CloudFront nếu phân phối qua CDN), sử dụng các nhóm quy tắc quản lý sẵn (AWS Managed Rules):
* **AWS Managed Rules – Common Rule Set:** Ngăn chặn các kiểu tấn công web phổ biến.
* **AWS Managed Rules – Known Bad Inputs:** Chặn các mẫu request đã được xác định là nguy hiểm.
* **AWS Managed Rules – Bot Control:** Nhận diện và chặn bot tự động (cần cân nhắc chi phí trước khi kích hoạt).

### Bước 2: Thiết lập giới hạn tần suất (Rate Limiting)
Tạo một **rate-based rule** giới hạn số lượng request từ cùng một địa chỉ IP trong khoảng thời gian 5 phút (ví dụ: 100 requests). Khi vượt ngưỡng, WAF sẽ tạm thời chặn IP đó.
* Cần đặt ngưỡng đủ cao để tránh chặn nhầm người dùng thật dùng chung IP (ví dụ: mạng văn phòng).
* Nên vận hành ở chế độ **Count** trong vài ngày đầu để thu thập số liệu thực tế trước khi chuyển sang **Block**.

### Bước 3: Kiểm tra nội dung trong AWS Lambda
Đối với các spam vượt qua tầng IP/header, hàm Lambda thực hiện kiểm tra payload trước khi lưu trữ:
* Từ chối tin nhắn chứa quá nhiều đường dẫn (ví dụ: nhiều hơn 2 URL).
* Đánh dấu tin nhắn chứa từ khóa spam để duyệt thủ công.
* Kiểm tra trường ẩn **Honeypot** (bot tự động thường điền toàn bộ các trường trong form). *Lưu ý: Honeypot chỉ là lớp bổ sung, không sử dụng như biện pháp bảo vệ duy nhất.*

```python
import re

def is_spam(body):
    # Kiểm tra trường ẩn (Honeypot)
    if body.get("website"):
        return True

    message = body.get("message", "")
    if not isinstance(message, str):
        return True

    # Phát hiện URL trong nội dung
    urls = re.findall(
        r'https?://\S+|www\.\S+',
        message,
        re.IGNORECASE
    )
    if len(urls) > 2:
        return True

    return False
```

### Bước 4: Lưu trữ và gửi thông báo
* **Tin nhắn hợp lệ:** Lưu vào Amazon DynamoDB kèm thời gian và địa chỉ IP, đồng thời gửi thông báo qua Amazon SES.
* **Tin nhắn nghi ngờ:** Lưu riêng hoặc gắn trạng thái `pending_review` để kiểm tra lại, tránh mất dữ liệu khách hàng thật nếu bộ lọc nhận diện nhầm, và không gửi email qua SES để tránh làm ngập hộp thư.

### Bước 5: Theo dõi và tinh chỉnh
* Bật **WAF logging** đẩy dữ liệu về CloudWatch Logs hoặc Amazon S3.
* Định kỳ rà soát các request bị chặn để đánh giá hiệu quả của từng rule; bổ sung ngoại lệ hoặc chuyển về chế độ `Count` nếu phát hiện chặn nhầm người dùng thật.
* Tận dụng các chỉ số phân loại từ Bot Control (nếu sử dụng) để tinh chỉnh chính xác hơn.

---

## 4. Lưu ý về bảo mật và chi phí

* **Chi phí AWS WAF:** Được tính dựa trên số lượng Web ACL, số lượng rule và tổng số request xử lý (các nhóm Managed Rules nâng cao và Bot Control có mức phí riêng). Cần ước tính trước bằng AWS Pricing Calculator.
* **Phòng thủ nhiều lớp (Defense in Depth):** Không phụ thuộc vào một lớp bảo vệ duy nhất; việc kết hợp WAF ở biên và kiểm tra đầu vào tại Lambda giúp đối phó hiệu quả với các bot tinh vi.
* **Nguyên tắc đặc quyền tối thiểu (Least Privilege):** IAM Role của Lambda chỉ được cấp quyền ghi vào DynamoDB và gửi email qua SES.

---

## 5. Kết quả đạt được

Sau khi áp dụng mô hình kết hợp AWS WAF và AWS Lambda, lượng request rác chạm tới ứng dụng giảm đáng kể, giúp giảm số lần gọi Lambda và tối ưu chi phí vận hành. Hệ thống đảm bảo hộp thư chỉ tiếp nhận các liên hệ có khả năng cao là khách hàng thật, đồng thời vẫn giữ lại các trường hợp nghi ngờ ở trạng thái chờ duyệt để không bỏ sót thông tin quan trọng.

---

## 6. Hình ảnh & Liên kết tham khảo

* **Hình ảnh:** blog1.png
* **Liên kết bài viết:** https://www.facebook.com/share/p/19Xgo3yP25/
