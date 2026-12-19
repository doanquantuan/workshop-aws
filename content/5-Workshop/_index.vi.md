---
title: "Workshop"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Xây dựng Hệ thống Đặt vé Sự kiện và Check-in Serverless trên AWS

#### Tổng quan

Trong workshop này, bạn sẽ thiết kế và triển khai từ đầu một **hệ thống đặt vé sự kiện và check-in hoàn chỉnh** trên AWS theo **kiến trúc Serverless hướng sự kiện (Event-Driven)**. Hệ thống giải quyết trọn vẹn các bài toán cốt lõi của nền tảng bán vé thực tế: chống bán quá số vé hiện có khi nhiều người dùng cùng đặt lúc mở bán, đảm bảo phát vé không trùng lặp (idempotent) qua hàng đợi bất đồng bộ, và kiểm soát mỗi vé chỉ check-in được duy nhất một lần tại cổng sự kiện.

Toàn bộ hạ tầng sử dụng các dịch vụ quản lý của AWS (không phải tự vận hành máy chủ) với chi phí tối ưu trong hạn mức Free Tier:
- **Định danh & Bảo mật biên:** Amazon Cognito (JWT & phân quyền nhóm), Amazon CloudFront, AWS WAF và Amazon S3 (Frontend tĩnh).
- **Xử lý & Lưu trữ:** Amazon API Gateway (HTTP API), AWS Lambda, Amazon DynamoDB (giao dịch ACID TransactWriteItems).
- **Nhắn tin & Thông báo:** Amazon SQS kèm Dead-Letter Queue (DLQ), Amazon SNS và Amazon SES.
- **Mã hóa & Giám sát vận hành:** AWS KMS, AWS CloudTrail, Amazon CloudWatch (Logs, Alarms, Dashboard) và AWS IAM (Least Privilege & MFA).

#### Nội dung

1. [Giới thiệu tổng quan về workshop](5.1-Workshop-overview/)
2. [Các bước chuẩn bị](5.2-Prerequiste/)
3. [Xác thực & phân quyền người dùng (Amazon Cognito)](5.3-Cognito/)
4. [Thiết kế cơ sở dữ liệu sự kiện & vé (Amazon DynamoDB)](5.4-DynamoDB/)
5. [Thiết lập hàng đợi & thông báo bất đồng bộ (SQS, DLQ & SNS)](5.5-SQS-DLQ-SNS/)
6. [Xây dựng logic đặt vé, phát vé & check-in (AWS Lambda & SES)](5.6-Lambda/)
7. [Triển khai API, bảo vệ biên mạng & Frontend (API Gateway, CloudFront, WAF & S3)](5.7-api-cloudfront-s3/)
8. [Mã hóa dữ liệu, kiểm toán & giám sát vận hành (KMS, CloudTrail & CloudWatch)](5.8-kms-cloudtrail-cloudwatch/)
9. [Dọn dẹp tài nguyên](5.9-cleanup/)
