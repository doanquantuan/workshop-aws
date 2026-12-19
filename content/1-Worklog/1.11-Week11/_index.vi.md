---
title: "Worklog Tuần 11"
date: 2026-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Mục tiêu tuần 11:

* Tìm hiểu cách xây dựng Ứng dụng Đơn trang (SPA) có xác thực người dùng và tích hợp với kiến trúc Microservices trên AWS.
* Trải nghiệm và tích hợp các dịch vụ Amazon AI vào ứng dụng hiện đại hóa.
* Nắm vững cách điều phối luồng công việc (workflow) phức tạp giữa các dịch vụ bằng AWS Step Functions.
* Thực hành xây dựng kiến trúc Serverless kết hợp AWS Lambda với Amazon S3 và Amazon DynamoDB.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Tạo một Ứng dụng Đơn trang (SPA) được xác thực:** <br>&emsp; + Tìm hiểu mô hình kiến trúc SPA kết hợp xác thực người dùng qua Amazon Cognito. <br>&emsp; + Triển khai giao diện SPA lên Amazon S3 / CloudFront và cấu hình kết nối an toàn tới API Gateway. <br>&emsp; + Kiểm thử luồng đăng ký, đăng nhập và gọi API được bảo vệ bằng JWT token. | 07/12/2026 | 07/12/2026 | <https://000055.awsfcaj.com/> |
| 3 | - **Trải nghiệm các dịch vụ Amazon AI:** <br>&emsp; + Khám phá các dịch vụ AI được quản lý của AWS (như Amazon Rekognition, Amazon Polly, Amazon Comprehend, Amazon Translate). <br>&emsp; + Thực hành tích hợp API của dịch vụ Amazon AI vào ứng dụng để xử lý hình ảnh, văn bản hoặc giọng nói. <br>&emsp; + Đánh giá hiệu năng, độ trễ và cách tối ưu chi phí khi gọi các dịch vụ AI. | 08/12/2026 | 08/12/2026 | <https://000056.awsfcaj.com/> |
| 4 | - **Điều phối workflow với AWS Step Functions:** <br>&emsp; + Tìm hiểu khái niệm State Machine, các loại State (Task, Choice, Parallel, Wait) và Amazon States Language (ASL). <br>&emsp; + Thiết kế và triển khai workflow điều phối nhiều AWS Lambda functions và dịch vụ AWS theo trình tự hoặc song song. <br>&emsp; + Cấu hình xử lý lỗi (Retry, Catch) và theo dõi trực quan quá trình thực thi trên Step Functions Console. | 09/12/2026 | 09/12/2026 | <https://000047.awsfcaj.com/> |
| 6 | - **Serverless - Tương tác giữa Lambda với S3 và DynamoDB:** <br>&emsp; + Xây dựng ứng dụng Serverless Bookstore với AWS Lambda làm lớp xử lý nghiệp vụ. <br>&emsp; + Cấu hình S3 Event Notifications kích hoạt Lambda tự động khi có tệp được tải lên. <br>&emsp; + Thực hành đọc/ghi dữ liệu từ Lambda vào Amazon DynamoDB và phân quyền IAM theo nguyên tắc đặc quyền tối thiểu. | 11/12/2026 | 11/12/2026 | <https://000078.awsfcaj.com/> |

### Kết quả đạt được tuần 11:

* **Xây dựng SPA xác thực và tích hợp Amazon AI:**
  * Triển khai thành công ứng dụng SPA có xác thực người dùng với Cognito và kết nối an toàn tới backend Microservices.
  * Biết cách tích hợp nhanh các dịch vụ Amazon AI vào ứng dụng mà không cần tự huấn luyện mô hình từ đầu.

* **Điều phối và xây dựng hệ thống Serverless:**
  * Sử dụng thành thạo AWS Step Functions để điều phối các quy trình nghiệp vụ phức tạp, xử lý lỗi và theo dõi trạng thái thực thi.
  * Nắm vững mô hình tương tác hướng sự kiện giữa AWS Lambda, Amazon S3 và Amazon DynamoDB trong ứng dụng Serverless thực tế.
