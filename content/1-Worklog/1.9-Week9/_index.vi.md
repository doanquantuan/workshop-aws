---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---


### Mục tiêu tuần 9:

* Tìm hiểu các mô hình tối ưu chi phí dài hạn trên AWS thông qua Savings Plans, Reserved Instances (RI) và Reserved DB Instances.
* Nắm vững các phương pháp lựa chọn kích thước Amazon EC2 phù hợp (Right-sizing) để tối ưu hiệu năng và chi phí.
* Sử dụng AWS Cost Explorer để trực quan hóa, theo dõi và phân tích chi phí sử dụng dịch vụ AWS.
* Thực hành phân tích chi phí và hiệu năng dữ liệu chuyên sâu bằng AWS Glue và Amazon Athena.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Savings Plans, Reserved Instances và Reserved DB Instances:** <br>&emsp; + Tìm hiểu sự khác biệt giữa On-Demand, Savings Plans (Compute/EC2 Instance) và Reserved Instances (Standard/Convertible). <br>&emsp; + Phân tích các tùy chọn thanh toán (All Upfront, Partial Upfront, No Upfront) và thời hạn cam kết (1 năm / 3 năm). <br>&emsp; + Tìm hiểu cách áp dụng Reserved DB Instances cho Amazon RDS để tiết kiệm chi phí cơ sở dữ liệu. | 23/11/2026 | 23/11/2026 | <https://000042.awsfcaj.com/> |
| 3 | - **Lựa chọn kích thước EC2 phù hợp (Right-sizing):** <br>&emsp; + Tìm hiểu các nhóm EC2 Instance Families (General Purpose, Compute Optimized, Memory Optimized, Storage Optimized). <br>&emsp; + Phân tích chỉ số sử dụng CPU, RAM, Network và Disk I/O qua CloudWatch / AWS Compute Optimizer. <br>&emsp; + Áp dụng các nguyên tắc Right-sizing để hạ cấp hoặc chuyển đổi loại instance phù hợp với tải thực tế. | 24/11/2026 | 24/11/2026 | <https://000032.awsfcaj.com/> |
| 4 | - **Trực quan hóa chi phí với AWS Cost Explorer:** <br>&emsp; + Khám phá giao diện AWS Cost Explorer và các bộ lọc theo Service, Linked Account, Region, Tag. <br>&emsp; + Tạo các báo cáo chi phí tùy chỉnh (Cost & Usage Reports) và biểu đồ xu hướng chi tiêu. <br>&emsp; + Phân tích dự báo chi phí (Forecasting) và phát hiện các khoản chi tiêu bất thường. | 25/11/2026 | 25/11/2026 | <https://000034.awsfcaj.com/> |
| 6 | - **Phân tích chi phí và hiệu năng với AWS Glue và Amazon Athena:** <br>&emsp; + Cấu hình AWS Cost and Usage Report (CUR) lưu trữ dữ liệu chi tiết về S3. <br>&emsp; + Sử dụng AWS Glue Crawler để quét dữ liệu CUR và tạo Data Catalog. <br>&emsp; + Viết truy vấn SQL trên Amazon Athena để phân tích chi phí theo từng dịch vụ, tài nguyên và hiệu năng sử dụng. | 27/11/2026 | 27/11/2026 | <https://000040.awsfcaj.com/> |

### Kết quả đạt được tuần 9:

* **Tối ưu hóa cam kết chi phí với Savings Plans & Reserved Instances:**
  * Phân biệt rõ ưu nhược điểm giữa Savings Plans và Reserved Instances/Reserved DB Instances để lựa chọn gói cam kết phù hợp cho từng loại workload.
  * Biết cách tận dụng các công cụ đề xuất (Recommendations) của AWS để tối đa hóa tỷ lệ tiết kiệm chi phí.

* **Tối ưu tài nguyên tính toán (EC2 Right-sizing):**
  * Nắm vững quy trình đánh giá hiệu năng thực tế của EC2 thông qua các chỉ số giám sát.
  * Thực hiện Right-sizing hiệu quả, tránh lãng phí tài nguyên dư thừa mà vẫn đảm bảo hiệu năng vận hành ổn định.

* **Giám sát và phân tích chi phí chuyên sâu:**
  * Sử dụng thành thạo AWS Cost Explorer để theo dõi, phân bổ chi phí theo Tag/dự án và dự báo ngân sách.
  * Triển khai thành công pipeline phân tích dữ liệu chi phí quy mô lớn với S3 + AWS Glue + Amazon Athena, giúp truy vấn linh hoạt và phát hiện các điểm tối ưu chi phí chi tiết.
