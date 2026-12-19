---
title: "API Gateway, CloudFront, WAF & S3"
date: 2026-12-18
weight: 7
chapter: false
pre: " <b> 5.7 </b> "
---

#### Overview of API, Edge Security, and Frontend

This section builds the **public-facing entry layer** of the serverless event ticketing system by combining four managed AWS services:

- **Amazon API Gateway (HTTP API):** Acts as the unified API gateway (ticketing-api), routing requests to Lambda functions, validating Cognito tokens with a built-in **JWT Authorizer**, and enforcing throttling and CORS rules.
- **Amazon CloudFront:** Serves as the **single entry point** for both the static frontend (S3) and backend APIs (API Gateway) under one domain, reducing latency and hiding backend origins.
- **AWS WAF:** Attached to CloudFront to block common web exploits (managed rules) and enforce rate limiting during high-traffic ticket sales. Combined with the secret X-Origin-Verify header, it prevents clients from bypassing CloudFront/WAF to call API Gateway directly.
- **Amazon S3:** Hosts the static web frontend in a private bucket (**Block all public access**) that is accessible only through CloudFront.

#### Contents

1. [API Gateway](5.7.1-api-gateway/): Create the HTTP API (ticketing-api), configure routes, attach the Cognito JWT Authorizer, set throttling and CORS, and test with real tokens.
2. [CloudFront & WAF](5.7.2-cloudfront-waf/): Create the CloudFront distribution (ticketing-cdn), enable AWS WAF protection, and enforce X-Origin-Verify to block direct API Gateway access.
3. [S3 – Frontend Deployment](5.7.3-s3-frontend/): Create a private S3 bucket for the static frontend, update config.js, and integrate it with the same CloudFront distribution.
