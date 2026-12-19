---
title : "Xây dựng Web và API (TV3)"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

#### Giới thiệu phân hệ TV3 (`BackendApi` & Frontend SPA)

Phân hệ **Web & Backend API** (nhánh `feature/tv3-web-api`, thư mục `web-api/`) do TV3 (Lục Thế Vỹ) phát triển, cung cấp giao diện người dùng và API công khai đọc bản tin từ bảng `Configuration` và `RegionalInsights` của TV2.

Kiến trúc phân hệ gồm:

+ **Amazon API Gateway (HTTP API, stage `$default`):** Định tuyến 3 endpoint `GET` công khai và cấu hình CORS cho domain CloudFront.
+ **AWS Lambda (`agripulse-<env>-tv3-api`):** Đọc dữ liệu theo `RepositoryMode` (`fixture` ở DEV hoặc `dynamo` ở INT), chuẩn hóa payload và tính lại độ mới dữ liệu (`apply_freshness`) trước khi trả về kèm header `Cache-Control: no-store`.
+ **Amazon S3 (Private Bucket) & Amazon CloudFront (OAC):** Lưu trữ tệp tĩnh React/Vite trong bucket chặn toàn bộ truy cập công khai (`PublicAccessBlockConfiguration`) và chỉ cho phép CloudFront đọc qua **Origin Access Control (OAC)** kèm SigV4.

#### Nội dung

1. [Thiết kế Backend API, Freshness và kiểm thử cục bộ](5.5.1-backend-api/)
2. [Triển khai Application Stack (HTTP API, Lambda, S3, CloudFront)](5.5.2-deploy-application/)
3. [Build React SPA và đồng bộ lên S3 / CloudFront OAC](5.5.3-frontend-cloudfront/)
4. [Kiểm thử HTTP API và giao diện Web công khai](5.5.4-test-web/)
