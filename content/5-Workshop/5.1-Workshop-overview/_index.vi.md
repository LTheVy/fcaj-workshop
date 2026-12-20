---
title: "Giới thiệu Workshop"
date: 2026-12-19
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 5.1.1. Tổng quan dự án

AgriPulse là hệ thống theo dõi giá cà phê, phân tích thời tiết và hỗ trợ canh tác Robusta trên nền tảng AWS, hướng đến người trồng cà phê tại khu vực Tây Nguyên.

Hệ thống được thiết kế theo kiến trúc Serverless hướng sự kiện (Event-Driven Architecture), kết hợp quy trình thu thập, lưu trữ, phân tích và cung cấp dữ liệu thông qua ứng dụng web và hệ thống thông báo tự động.

Workshop này hướng dẫn cách triển khai, tích hợp, kiểm thử và vận hành các thành phần của AgriPulse trên AWS.

![Giao diện tổng quan AgriPulse Dashboard](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "Giao diện tổng quan AgriPulse Dashboard")

### 5.1.2. Bài toán cần giải quyết

Thông tin về giá cà phê, dự báo thời tiết và hướng dẫn canh tác hiện được cung cấp từ nhiều nguồn khác nhau. Người trồng cà phê cần chủ động thu thập, đối chiếu và lựa chọn thông tin phù hợp với khu vực sản xuất.

Bên cạnh đó, dữ liệu có thể bị gián đoạn, thiếu hoặc không được cập nhật kịp thời, ảnh hưởng đến độ tin cậy của các kết quả phân tích.

AgriPulse hướng đến giải quyết các vấn đề sau:

* Tập trung dữ liệu giá cà phê và thời tiết theo khu vực.
* Tự động hóa quá trình thu thập và xử lý dữ liệu.
* Cung cấp thông tin phân tích và hướng dẫn canh tác dựa trên quy tắc.
* Kiểm soát độ mới của dữ liệu và phát hiện các sự cố trong quá trình xử lý.
* Cung cấp thông tin thông qua ứng dụng web và thông báo tự động.

### 5.1.3. Mục tiêu và phạm vi

Workshop tập trung xây dựng hệ thống xử lý dữ liệu trên AWS với các mục tiêu:

* Triển khai kiến trúc Serverless hướng sự kiện.
* Tự động thu thập, chuẩn hóa và lưu trữ dữ liệu.
* Phân tích dữ liệu giá cà phê và điều kiện thời tiết.
* Xây dựng API và ứng dụng web cung cấp kết quả phân tích.
* Tích hợp cơ chế thông báo, giám sát và xử lý lỗi.
* Kiểm soát chi phí vận hành và hỗ trợ triển khai lại bằng Infrastructure as Code (IaC).

Phạm vi hệ thống giới hạn ở việc hỗ trợ theo dõi thị trường và tham khảo điều kiện canh tác theo khu vực. AgriPulse không thực hiện dự báo giá bằng học máy, chẩn đoán sâu bệnh hoặc thay thế đánh giá chuyên môn tại vườn.

### 5.1.4. Giải pháp đề xuất và chức năng chính

AgriPulse tổ chức quy trình xử lý thành bốn phân hệ:

| Phân hệ | Chức năng chính |
| --- | --- |
| Data Collection & Storage | Thu thập, chuẩn hóa và lưu trữ dữ liệu giá cà phê, thời tiết. |
| Analytics | Phân tích biến động giá, điều kiện thời tiết và hướng dẫn canh tác. |
| Web & API | Cung cấp API và giao diện trực quan hóa thông tin theo khu vực. |
| Notification | Xử lý bản tin và cảnh báo theo cấu hình. |

Các phân hệ tương tác thông qua dịch vụ AWS, hướng đến giảm sự phụ thuộc trực tiếp giữa các thành phần, tự động hóa quy trình xử lý và hỗ trợ giám sát hoạt động của hệ thống.

### 5.1.5. Kết quả học tập

Sau khi hoàn thành Workshop, người thực hành có thể:

* Hiểu cách thiết kế kiến trúc Serverless hướng sự kiện trên AWS.
* Triển khai hạ tầng bằng AWS SAM và AWS CloudFormation.
* Xây dựng quy trình xử lý dữ liệu tự động.
* Tích hợp các dịch vụ AWS phục vụ lưu trữ, phân tích và cung cấp dữ liệu.
* Áp dụng các cơ chế bảo mật, giám sát và phục hồi lỗi.
* Kiểm thử hệ thống, dự toán chi phí và dọn dẹp tài nguyên AWS.
