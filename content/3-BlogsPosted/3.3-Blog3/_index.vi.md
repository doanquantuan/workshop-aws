---
title: "Blog 3"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# KẾT HỢP AMAZON DYNAMODB VÀ AMAZON OPENSEARCH SERVICE: XÂY DỰNG HỆ THỐNG TÌM KIẾM CÓ KHẢ NĂNG MỞ RỘNG TRÊN AWS

## 1. Giới thiệu
Trong các hệ thống hiện đại, nhu cầu lưu trữ dữ liệu tốc độ cao và tìm kiếm linh hoạt (toàn văn, gần đúng, lọc đa tiêu chí) đặt ra những yêu cầu khác nhau. Thay vì ép một cơ sở dữ liệu gánh mọi tác vụ, kiến trúc kết hợp **Amazon DynamoDB** (lưu trữ nghiệp vụ) và **Amazon OpenSearch Service** (tìm kiếm & phân tích) giúp tối ưu hiệu năng và khả năng mở rộng dựa trên thế mạnh riêng của từng dịch vụ.

---

## 2. Vai trò của từng dịch vụ

* **Amazon DynamoDB (Nguồn dữ liệu nghiệp vụ chính):** Cơ sở dữ liệu NoSQL (Key-Value & Document) được quản lý hoàn toàn, độ trễ thấp, tự động mở rộng. Phù hợp với các thao tác đọc/ghi theo Access Pattern thiết kế sẵn qua Partition Key, Sort Key và Secondary Index, nhưng không chuyên cho tìm kiếm toàn văn.
* **Amazon OpenSearch Service (Công cụ tìm kiếm & phân tích):** Hỗ trợ **Full-text Search**, **Fuzzy Search** (tìm kiếm gần đúng), **Filtering** (lọc nhiều tiêu chí), **Relevance Scoring** (xếp hạng độ liên quan) và **Aggregations** (thống kê tổng hợp). OpenSearch trả về danh sách ID phù hợp, sau đó ứng dụng truy xuất chi tiết từ DynamoDB.

---

## 3. Kiến trúc đồng bộ dữ liệu (Event-Driven)

Để dữ liệu tìm kiếm luôn cập nhật khi dữ liệu gốc thay đổi, hệ thống sử dụng **DynamoDB Streams** kết hợp **AWS Lambda**:

1. Backend ghi/cập nhật/xóa dữ liệu trong **DynamoDB**.
2. **DynamoDB Streams** ghi nhận sự kiện thay đổi.
3. **AWS Lambda** (được thiết kế *idempotent*) nhận sự kiện, chuyển đổi định dạng và cập nhật document tương ứng trên **OpenSearch Index**.

> **Lưu ý:** Cơ chế này hoạt động bất đồng bộ theo mô hình **Eventual Consistency** (dữ liệu trên OpenSearch có thể trễ hơn DynamoDB một khoảng thời gian ngắn).

---

## 4. Ví dụ thực tế & Những vấn đề cần cân nhắc

* **Ví dụ hệ thống tuyển dụng:** Khi nhà tuyển dụng đăng tin, dữ liệu lưu vào DynamoDB và đồng bộ sang OpenSearch. Ứng viên tìm kiếm theo từ khóa (`Backend Developer`), địa điểm, kỹ năng, mức lương và trạng thái `ACTIVE` trên OpenSearch; backend lấy danh sách `JobId` trả về để truy xuất chi tiết từ DynamoDB.
* **Vấn đề cần cân nhắc:**
  * **Đồng bộ & Nhất quán:** Chấp nhận độ trễ đồng bộ, thiết kế cơ chế retry/xử lý lỗi và luôn giữ DynamoDB làm nguồn dữ liệu gốc (Source of Truth).
  * **Thiết kế & Chi phí:** Chỉ index các trường phục vụ tìm kiếm sang OpenSearch để tối ưu dung lượng, số lượng shard và chi phí vận hành.

---

## 5. Kết luận

Kết hợp DynamoDB và OpenSearch thông qua DynamoDB Streams và AWS Lambda là hướng tiếp cận hiệu quả cho các hệ thống cần đồng thời lưu trữ tốc độ cao và tìm kiếm phức tạp, giúp giảm phụ thuộc trực tiếp giữa các thành phần và dễ dàng mở rộng trên AWS.

---

## 6. Hình ảnh & Liên kết tham khảo

* **Hình ảnh:**

![Blog 3](/images/3-BlogsPosted/blog3.png)

* **Liên kết bài viết:** <https://www.facebook.com/share/p/1E9ykWosgu/>
