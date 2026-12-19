---
title: "Worklog Tuần 12"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Củng cố và hoàn thiện chuỗi thực hành kiến trúc Serverless trên AWS từ tương tác dữ liệu đến xử lý bất đồng bộ và xác thực người dùng.
* Thực hành xây dựng luồng xử lý sự kiện bất đồng bộ bằng Amazon SQS, Amazon SNS và AWS Lambda, đồng thời giám sát log qua Amazon CloudWatch.
* Triển khai cơ chế xác thực và phân quyền người dùng cho ứng dụng Serverless bằng Amazon Cognito kết hợp API Gateway Authorizer.
* Tổng kết, rà soát và hoàn thiện báo cáo thực tập, bộ tài liệu workshop và mã nguồn dự án nhóm.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Serverless – Tương tác giữa AWS Lambda, Amazon S3 và Amazon DynamoDB (phần nâng cao):** <br>&emsp; + Ôn tập và tối ưu hóa luồng xử lý sự kiện từ S3 kích hoạt Lambda đọc/ghi dữ liệu vào DynamoDB. <br>&emsp; + Triển khai và kiểm thử các thao tác CRUD qua API Gateway kết nối tới Lambda và DynamoDB. <br>&emsp; + Rà soát chính sách IAM quyền tối thiểu và kiểm tra log thực thi trên Amazon CloudWatch Logs. | 14/12/2026 | 14/12/2026 | <https://000078.awsfcaj.com/> |
| 3 | - **Serverless – Xử lý bất đồng bộ với Amazon SQS, Amazon SNS và AWS Lambda:** <br>&emsp; + Phân biệt mô hình xử lý đồng bộ (API) và bất đồng bộ (hướng sự kiện) khi tách rời các thành phần ứng dụng. <br>&emsp; + Tạo hàng đợi Amazon SQS, cấu hình trigger kích hoạt AWS Lambda và tích hợp Amazon SNS gửi thông báo tự động. <br>&emsp; + Kiểm thử khả năng chịu tải, xử lý lỗi và theo dõi luồng tin nhắn qua CloudWatch Logs. | 15/12/2026 | 15/12/2026 | <https://000079.awsfcaj.com/> |
| 4 | - **Serverless – Xác thực và phân quyền với Amazon Cognito:** <br>&emsp; + Khởi tạo Amazon Cognito User Pool, cấu hình App Client và luồng đăng ký, xác nhận, đăng nhập người dùng. <br>&emsp; + Tích hợp Cognito Authorizer vào Amazon API Gateway để bảo vệ các API endpoint phía sau bằng JWT token. <br>&emsp; + Kiểm thử gọi API có xác thực và xử lý từ chối truy cập khi thiếu hoặc sai token. | 16/12/2026 | 16/12/2026 | <https://000081.awsfcaj.com/> |
| 6 | - **Hoàn thiện dự án nhóm & Báo cáo thực tập cuối kỳ:** <br>&emsp; + Áp dụng kiến thức chuỗi bài lab Serverless để rà soát kiến trúc và kiểm thử toàn trình dự án Serverless Ticketing Platform on AWS. <br>&emsp; + Hoàn thiện tài liệu workshop song ngữ (Anh – Việt), phần tự đánh giá, đề xuất ngân sách và dọn dẹp tài nguyên AWS. <br>&emsp; + Đẩy toàn bộ báo cáo lên GitHub và kiểm tra hiển thị trang tĩnh Hugo. | 18/12/2026 | 18/12/2026 | Báo cáo thực tập & Workshop |

### Kết quả đạt được tuần 12:

* **Hoàn thiện kiến thức kiến trúc Serverless Event-Driven:**
  * Nắm chắc toàn bộ vòng đời ứng dụng Serverless trên AWS: từ S3, API Gateway, Lambda, DynamoDB đến hàng đợi bất đồng bộ SQS/SNS và bảo mật xác thực bằng Cognito.
  * Vận dụng trực tiếp các mẫu thiết kế từ chuỗi bài thực hành vào dự án nhóm Serverless Ticketing Platform on AWS.

* **Hoàn tất báo cáo và tài liệu thực tập:**
  * Hoàn thiện đầy đủ nhật ký công việc 12 tuần, bản đề xuất, các bài blog, báo cáo sự kiện, tài liệu workshop song ngữ và phần tự đánh giá.
  * Sẵn sàng cho buổi trình bày và nghiệm thu kết quả kỳ thực tập Workforce Bootcamp - First Cloud AI Journey.
