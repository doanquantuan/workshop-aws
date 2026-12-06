---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---


### Mục tiêu tuần 8:

* Tìm hiểu cách đóng gói và triển khai ứng dụng trên Docker Container.
* Tìm hiểu và triển khai ứng dụng container hóa lên Amazon Elastic Container Service (ECS).
* Xây dựng quy trình CI/CD tự động triển khai ứng dụng lên Amazon ECS.
* Triển khai ứng dụng lên Amazon EC2 tự động thông qua AWS CodePipeline.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Triển khai ứng dụng trên Docker Container:** <br>&emsp; + Tìm hiểu kiến trúc Docker, Dockerfile, Docker Image và Docker Container. <br>&emsp; + Viết Dockerfile để đóng gói ứng dụng và build Docker Image. <br>&emsp; + Chạy, kiểm tra và quản lý các container trên môi trường local/EC2. | 16/11/2026 | 16/11/2026 | <https://000015.awsfcaj.com/> |
| 3 | - **Triển khai ứng dụng trên Amazon ECS:** <br>&emsp; + Tìm hiểu các thành phần cốt lõi của Amazon ECS: Cluster, Task Definition, Service và ECR (Elastic Container Registry). <br>&emsp; + Push Docker Image lên Amazon ECR. <br>&emsp; + Tạo Task Definition, cấu hình ECS Cluster và triển khai Service chạy ứng dụng container. | 17/11/2026 | 17/11/2026 | <https://000016.awsfcaj.com/> |
| 4 | - **Triển khai CI/CD với ECS Container:** <br>&emsp; + Tìm hiểu quy trình CI/CD tích hợp với Amazon ECS. <br>&emsp; + Cấu hình AWS CodeCommit/GitHub, CodeBuild (buildspec.yml) để tự động build và push image lên ECR. <br>&emsp; + Cấu hình CodePipeline tự động cập nhật ECS Service khi có thay đổi mã nguồn. | 18/11/2026 | 18/11/2026 | <https://000017.awsfcaj.com/> |
| 6 | - **Triển khai ứng dụng lên EC2 với AWS CodePipeline:** <br>&emsp; + Tìm hiểu cách tích hợp AWS CodePipeline và AWS CodeDeploy để triển khai lên EC2. <br>&emsp; + Chuẩn bị EC2 instance cài đặt CodeDeploy Agent và cấu hình IAM Role phù hợp. <br>&emsp; + Viết file appspec.yml và các script triển khai, kiểm thử quy trình deploy tự động khi có commit mới. | 20/11/2026 | 20/11/2026 | <https://000023.awsfcaj.com/> |

### Kết quả đạt được tuần 8:

* **Đóng gói và triển khai ứng dụng với Docker:**
  * Nắm vững cách viết Dockerfile, tối ưu hóa kích thước Docker Image và quản lý vòng đời Container.
  * Đóng gói và vận hành thành công ứng dụng trong môi trường container cô lập, nhất quán.

* **Vận hành container trên Amazon ECS:**
  * Hiểu rõ kiến trúc của Amazon ECS và cách lưu trữ, quản lý image bảo mật trên Amazon ECR.
  * Triển khai thành công ứng dụng lên ECS Cluster thông qua Task Definition và ECS Service, đảm bảo tính sẵn sàng.

* **Tự động hóa triển khai (CI/CD) cho ECS và EC2:**
  * Xây dựng thành công pipeline CI/CD hoàn chỉnh với AWS CodeBuild và AWS CodePipeline để tự động build Docker Image, đẩy lên ECR và cập nhật ECS Service.
  * Thiết lập thành công quy trình triển khai tự động lên Amazon EC2 thông qua AWS CodePipeline và CodeDeploy, giúp giảm thiểu thao tác thủ công và hạn chế lỗi khi phát hành phiên bản mới.
