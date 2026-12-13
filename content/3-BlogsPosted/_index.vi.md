---
title: "Các bài blogs đã đăng"
date: 2026-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Dưới đây là danh sách các bài blog kỹ thuật đã đăng tải trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj):

### [Blog 1 - CHẶN BOT VÀ SPAM FORM LIÊN HỆ VỚI AWS WAF VÀ AWS LAMBDA](3.1-Blog1/)
Bài viết hướng dẫn cách kết hợp **AWS WAF** để lọc sớm các request đáng ngờ ở tầng biên (Managed Rules, Rate Limiting) cùng **AWS Lambda** để kiểm tra sâu nội dung (URL, từ khóa spam, Honeypot), giúp giảm thiểu spam form liên hệ mà không làm phiền người dùng thật bằng CAPTCHA.

### [Blog 2 - MỘT IAM POLICY CHO HÀNG TRĂM LAMBDA FUNCTIONS: MỞ RỘNG PHÂN QUYỀN AWS VỚI ABAC](3.2-Blog2/)
Bài viết trình bày cách áp dụng **Attribute-Based Access Control (ABAC)** thông qua tags (`aws:PrincipalTag`, `aws:ResourceTag`, `aws:RequestTag`, `aws:TagKeys`) để quản lý phân quyền cho nhiều AWS Lambda functions bằng một IAM policy dùng chung duy nhất, đồng thời hướng dẫn bảo vệ tags để tránh leo thang đặc quyền.

### [Blog 3 - KẾT HỢP AMAZON DYNAMODB VÀ AMAZON OPENSEARCH SERVICE: XÂY DỰNG HỆ THỐNG TÌM KIẾM CÓ KHẢ NĂNG MỞ RỘNG TRÊN AWS](3.3-Blog3/)
Bài viết giới thiệu kiến trúc kết hợp **Amazon DynamoDB** (lưu trữ dữ liệu nghiệp vụ chính) và **Amazon OpenSearch Service** (tìm kiếm toàn văn, gần đúng, lọc đa tiêu chí), sử dụng **DynamoDB Streams** và **AWS Lambda** để đồng bộ dữ liệu theo hướng sự kiện.
