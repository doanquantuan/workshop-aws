---
title: "API Gateway, CloudFront & WAF"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7 </b> "
---

Phần này hướng dẫn cấu hình lớp giao tiếp và bảo vệ bên ngoài cho hệ thống:

1. **5.7.1 – API Gateway:** Tạo HTTP API (`ticketing-api`), cấu hình các route, JWT Authorizer với Cognito, throttling, CORS và kiểm thử bằng token thật.
2. **5.7.2 – CloudFront & WAF:** Dựng CloudFront distribution (`ticketing-cdn`) làm cửa duy nhất vào API, bật WAF (rate limiting & managed rules) và cấu hình `X-Origin-Verify` để chặn gọi trực tiếp API Gateway.
