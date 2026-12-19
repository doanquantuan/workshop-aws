---
title: "Worklog Tuần 10"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Mục tiêu tuần 10:

* Tìm hiểu lộ trình và các chiến lược chuyển đổi ứng dụng nguyên khối (Monolith) sang kiến trúc Microservices trên AWS.
* Thực hành xây dựng và triển khai một Microservice độc lập, tách biệt nghiệp vụ từ hệ thống Monolith ban đầu.
* Nắm vững mô hình truyền thông tin bất đồng bộ và xử lý luồng sự kiện (Event-driven) với Amazon Kinesis trong kiến trúc Microservices.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Chuyển đổi ứng dụng Monolith (Migrating the Monolith):** <br>&emsp; + Tìm hiểu các thách thức của kiến trúc Monolith và lợi ích khi chuyển đổi sang Microservices trên AWS. <br>&emsp; + Phân tích kiến trúc ứng dụng mẫu, xác định các ranh giới nghiệp vụ (Bounded Contexts) để tách dịch vụ. <br>&emsp; + Tìm hiểu mô hình Strangler Fig Pattern trong quá trình di chuyển từng phần từ Monolith lên cloud. | 30/11/2026 | 30/11/2026 | <https://000050.awsfcaj.com/> |
| 4 | - **Tạo một Microservice (DevAx - Monoliths to Microservices):** <br>&emsp; + Thiết kế và triển khai một Microservice độc lập sử dụng các dịch vụ AWS (AWS Lambda, Amazon API Gateway, Amazon DynamoDB). <br>&emsp; + Tách biệt dữ liệu và logic nghiệp vụ ra khỏi ứng dụng Monolith, đảm bảo tính đóng gói và khả năng mở rộng độc lập. <br>&emsp; + Kiểm thử kết nối, API endpoint và xác minh hoạt động của Microservice mới. | 02/12/2026 | 02/12/2026 | <https://000052.awsfcaj.com/> |
| 6 | - **Truyền thông tin với Kinesis (Microservices cho Truyền tin & Sự kiện):** <br>&emsp; + Tìm hiểu sự khác biệt giữa giao tiếp đồng bộ (Synchronous) và bất đồng bộ (Asynchronous) giữa các Microservices. <br>&emsp; + Cấu hình Amazon Kinesis Data Streams để thu thập và truyền tải luồng sự kiện theo thời gian thực. <br>&emsp; + Xây dựng Producer/Consumer xử lý sự kiện từ Kinesis, giúp giảm phụ thuộc (decoupling) giữa các dịch vụ. | 04/12/2026 | 04/12/2026 | <https://000054.awsfcaj.com/> |

### Kết quả đạt được tuần 10:

* **Tư duy và chiến lược tách Monolith sang Microservices:**
  * Nắm vững quy trình phân tích hệ thống Monolith và áp dụng Strangler Fig Pattern để chuyển đổi an toàn, hạn chế gián đoạn.

* **Xây dựng và triển khai Microservice trên AWS:**
  * Triển khai thành công một Microservice độc lập với API Gateway, Lambda và DynamoDB, tách biệt hoàn toàn khỏi cơ sở dữ liệu dùng chung của Monolith.

* **Kiến trúc hướng sự kiện với Amazon Kinesis:**
  * Hiểu rõ cách sử dụng Amazon Kinesis Data Streams để truyền tải và xử lý dữ liệu sự kiện bất đồng bộ, tăng tính linh hoạt và khả năng chịu lỗi cho hệ thống Microservices.
