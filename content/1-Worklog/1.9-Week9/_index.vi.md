---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm hiểu Amazon CloudWatch và vai trò của dịch vụ trong giám sát tài nguyên, ứng dụng trên AWS.
* Thực hành theo dõi Metrics, thu thập và phân tích Logs.
* Cấu hình CloudWatch Alarms kết hợp Amazon SNS để gửi thông báo khi phát hiện sự cố.
* Xây dựng CloudWatch Dashboard để tập trung theo dõi trạng thái hệ thống.
* Tìm hiểu kiến trúc Hybrid DNS và vai trò của Amazon Route 53 Resolver.
* Thực hành cấu hình Inbound Endpoint, Outbound Endpoint và Resolver Rules để kết nối hệ thống DNS giữa AWS và On-premises.
* Kiểm tra khả năng phân giải DNS hai chiều giữa môi trường AWS và mạng nội bộ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Bắt đầu workshop Monitoring with Amazon CloudWatch.<br>- Tìm hiểu tổng quan Amazon CloudWatch và các thành phần Metrics, Logs, Alarms, Dashboards.<br>- Sử dụng AWS CloudFormation để khởi tạo môi trường thực hành, triển khai EC2 Instance và CloudWatch Agent.<br>- Kiểm tra dữ liệu Metrics được gửi từ EC2 lên CloudWatch. | 23/11/2026   | 23/11/2026      | [Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 3   | - Tiếp tục thực hành CloudWatch Metrics.<br>- Theo dõi các chỉ số hệ thống, tìm hiểu Search Expressions, Math Expressions và Dynamic Labels.<br>- Làm việc với CloudWatch Logs, Log Groups và Log Streams.<br>- Sử dụng CloudWatch Logs Insights để truy vấn, phân tích log và tạo Metric Filters từ các dòng log có lỗi. | 24/11/2026   | 24/11/2026      | [Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 4   | - Thực hành tạo CloudWatch Alarm dựa trên Custom Metrics để phát hiện lỗi ứng dụng.<br>- Tích hợp Amazon SNS để gửi thông báo qua Email khi Alarm chuyển sang trạng thái In Alarm.<br>- Tạo CloudWatch Dashboard, thêm các biểu đồ Metrics và Alarm để tập trung giám sát hệ thống.<br>- Thực hiện Clean Up Resources sau khi hoàn thành workshop. | 25/11/2026   | 25/11/2026      | [Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 5   | - Bắt đầu workshop Hybrid DNS Management with Amazon Route 53.<br>- Tìm hiểu kiến trúc Hybrid DNS và cơ chế tích hợp DNS giữa On-premises và AWS.<br>- Chuẩn bị Key Pair, triển khai hạ tầng mạng bằng AWS CloudFormation, cấu hình Security Group và kết nối đến Remote Desktop Gateway (RDGW).<br>- Tìm hiểu vai trò của AWS Managed Microsoft AD trong môi trường Hybrid DNS. | 26/11/2026   | 26/11/2026      | [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/) |
| 6   | - Tiếp tục cấu hình Hybrid DNS.<br>- Triển khai Microsoft AD, tạo Route 53 Outbound Endpoint và Inbound Endpoint.<br>- Cấu hình Route 53 Resolver Rules để chuyển tiếp DNS Query giữa AWS và hệ thống DNS On-premises.<br>- Kiểm tra khả năng phân giải tên miền từ hai môi trường, tổng hợp kiến thức và thực hiện Clean Up Resources. | 27/11/2026   | 27/11/2026      | [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/) |


### Kết quả đạt được tuần 9:

* Amazon CloudWatch

  * Hoàn thành workshop Monitoring with Amazon CloudWatch.
  * Biết cách theo dõi Metrics và thu thập Logs từ EC2 thông qua CloudWatch Agent.
  * Thực hành truy vấn Logs bằng CloudWatch Logs Insights và tạo Metric Filters.
  * Cấu hình CloudWatch Alarm kết hợp SNS để gửi thông báo qua Email.
  * Tạo Dashboard để tập trung giám sát Metrics và trạng thái hệ thống.

* Amazon Route 53

  * Hoàn thành workshop Hybrid DNS Management with Amazon Route 53.
  * Hiểu kiến trúc Hybrid DNS và vai trò của Route 53 Resolver.
  * Biết cách cấu hình Inbound Endpoint, Outbound Endpoint và Resolver Rules.
  * Hiểu cơ chế chuyển tiếp DNS Query giữa AWS và hệ thống On-premises.
  * Kiểm tra khả năng phân giải DNS giữa hai môi trường.


