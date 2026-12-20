---
title: "Workshop"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# AgriPulse - Hệ thống theo dõi giá cà phê, phân tích thời tiết và hỗ trợ canh tác Robusta trên nền tảng AWS

#### Tổng quan

Người trồng cà phê Robusta tại Tây Nguyên thường phải tra cứu giá thu mua theo tỉnh từ các trang tin thị trường và theo dõi thời tiết từ nhiều nguồn riêng lẻ, trong khi thiếu các chỉ báo tổng hợp như độ ẩm cân bằng nước (ET₀ − lượng mưa), khung giờ khô ráo để phơi/phun thuốc hay mức độ tin cậy của dự báo thời tiết trước khi làm theo khuyến nghị canh tác.

**AgriPulse** là hệ thống bản tin nông nghiệp **serverless** triển khai trên AWS tại Region **Asia Pacific (Singapore – `ap-southeast-1`)**, phục vụ 5 điểm thời tiết trọng điểm vùng Tây Nguyên (**Buôn Ma Thuột**, **Buôn Hồ**, **Gia Nghĩa**, **Di Linh**, **Pleiku**) thuộc 4 tỉnh (**Đắk Lắk**, **Đắk Nông**, **Lâm Đồng**, **Gia Lai**). Trong bài workshop này, bạn sẽ từng bước xây dựng, tích hợp và vận hành trọn vẹn 4 phân hệ của hệ thống do 4 thành viên trong nhóm phát triển:

+ **Thu thập & Lưu trữ dữ liệu (TV1 – DataCollector):** Dùng **Amazon EventBridge Scheduler** kích hoạt **AWS Lambda** thu thập dữ liệu thời tiết (Open-Meteo Current, Forecast, Historical ERA5, Verification) và giá cà phê Robusta nội địa (Chocaphe.vn hoặc CSV dự phòng), chuẩn hóa và lưu vào **Amazon DynamoDB** (`SourceData`) có bật **DynamoDB Streams**.
+ **Phân tích & Sinh bản tin (TV2 – AnalysisEngine):** Xử lý sự kiện từ DynamoDB Streams và lịch chạy định kỳ bằng **AWS Lambda**, tính chỉ số giá (SMA 7/30), khung thời tiết khô ráo, cân bằng nước 7/14 ngày, kiểm định sai số dự báo (24/48/72 giờ), lọc khuyến nghị theo cổng tin cậy (`Reliability Gate`) và ghi vào bảng `RegionalInsights` kèm **Transactional Outbox** đẩy sự kiện sang **Amazon SQS**.
+ **Web & API công khai (TV3 – BackendApi & Frontend):** Cung cấp HTTP API đọc dữ liệu thông qua **Amazon API Gateway (HTTP API)** và **AWS Lambda**, kết hợp giao diện React/Vite lưu trữ trên **Amazon S3** riêng tư và phân phối qua **Amazon CloudFront** với **Origin Access Control (OAC)**.
+ **Thông báo Email & Vận hành (TV4 – NotificationWorker):** Đọc hàng đợi **Amazon SQS** (kèm **Dead-Letter Queue**), kiểm tra chống gửi trùng và giới hạn tốc độ trên DynamoDB (`Notifications`), xác minh điều kiện giá/độ mới dữ liệu trước khi gửi email qua **Amazon SES**, đồng thời thiết lập cảnh báo **Amazon CloudWatch**, **Amazon SNS** và **AWS Budgets**.

#### Nội dung

1. [Giới thiệu kiến trúc và phân hệ](5.1-Workshop-overview/)
2. [Các bước chuẩn bị](5.2-Prerequisite/)
3. [Thu thập và lưu trữ dữ liệu (TV1)](5.3-Data-collection/)
4. [Phân tích và sinh bản tin (TV2)](5.4-Analytics/)
5. [Xây dựng Web và API (TV3)](5.5-Web-API/)
6. [Gửi thông báo email và xử lý sự cố (TV4)](5.6-Notification/)
7. [Giám sát, chi phí và kiểm thử end-to-end (làm thêm)](5.7-Monitoring/)
8. [Dọn dẹp tài nguyên](5.8-Cleanup/)
