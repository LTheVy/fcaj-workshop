---
title: "Ước tính và tối ưu chi phí"
date: 2026-12-19
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

### 5.10.1. Tổng quan

AgriPulse sử dụng kiến trúc serverless kết hợp với cơ chế xử lý theo sự kiện (Event-driven Architecture). Thay vì duy trì máy chủ hoạt động liên tục, các thành phần xử lý được kích hoạt theo lịch, khi dữ liệu thay đổi hoặc khi người dùng gửi yêu cầu.

Chi phí vận hành hệ thống chủ yếu phát sinh từ:

* Thu thập, lưu trữ và cập nhật dữ liệu giá cà phê, thời tiết.
* Phân tích dữ liệu và tạo bản tin.
* Cung cấp API và phân phối giao diện Dashboard.
* Gửi email thông báo đến người dùng.
* Lưu trữ nhật ký, giám sát và cảnh báo vận hành.

Mục tiêu của thiết kế là đáp ứng nhu cầu sử dụng ở quy mô thử nghiệm, tận dụng hạn mức miễn phí của AWS và hạn chế tài nguyên phát sinh chi phí khi không được sử dụng.

### 5.10.2. Giả định ước tính chi phí

Dự toán được xây dựng dựa trên cấu hình hệ thống và mức tải dự kiến hằng tháng của môi trường INT.

| Thông số | Giá trị |
| --- | --- |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | ap-southeast-1 |
| Môi trường | INT |
| Thời gian hoạt động | 30 ngày/tháng |
| Số lượt gọi HTTP API | 50.000 lượt/tháng |
| Số email gửi đi | 1.000 email/tháng |
| Tổng lượt thực thi Lambda dự kiến | 65.750 lượt/tháng |
| Tổng thời gian xử lý Lambda quy đổi | 25.485 GB-seconds/tháng |
| Ngân sách cảnh báo | 10 USD/tháng |

Các giá trị trên là giả định phục vụ dự toán, không phải số liệu sử dụng thực tế được trích xuất từ AWS Billing.

#### Tần suất xử lý theo lịch

| Tác vụ | Tần suất | Số lượt/tháng |
| --- | --- | --- |
| Thu thập thời tiết hiện tại | 30 phút/lần | 1.440 |
| Thu thập dự báo thời tiết | 3 giờ/lần | 240 |
| Thu thập giá cà phê | 4 lần/ngày | 120 |
| Thu thập dữ liệu lịch sử | 1 lần/ngày | 30 |
| Kiểm tra tình trạng dữ liệu | 1 lần/ngày | 30 |
| Tác vụ phân tích định kỳ | 15 phút/lần | 2.880 |
| Tạo bản tin hằng ngày | 1 lần/ngày | 30 |
| Tổng cộng | - | 4.770 |

Tần suất thu thập giá cà phê được tính trong trường hợp các cấu hình bật tính năng tương ứng đã được kích hoạt.

### 5.10.3. Ước tính mức sử dụng AWS Lambda

Chi phí AWS Lambda phụ thuộc vào số lượt thực thi, dung lượng bộ nhớ được cấp phát và thời gian xử lý của mỗi lượt thực thi.

| Phân hệ | Lượt thực thi/tháng | Bộ nhớ giả định | Thời gian trung bình | GB-seconds |
| --- | --- | --- | --- | --- |
| TV1 - Data Collection | 1.860 | 256 MB | 10 giây | 4.650 |
| TV2 - Analytics | 12.390 | 512 MB | 3 giây | 18.585 |
| TV3 - Web & API | 50.000 | 256 MB | 0,15 giây | 1.875 |
| TV4 - Notification | 1.500 | 256 MB | 1 giây | 375 |
| Tổng cộng | 65.750 | - | - | 25.485 |

<!-- TODO: Thêm biểu đồ phân bổ mức sử dụng tài nguyên Lambda dự kiến tại đây -->

Trong mức sử dụng tổng cộng 25.485 GB-seconds/tháng, phân hệ TV2 - Analytics chiếm tỷ trọng cao nhất (72,9%) do kết hợp xử lý dữ liệu phát sinh từ DynamoDB Streams và các tác vụ phân tích định kỳ.

Theo chính sách định giá AWS Lambda, hạn mức miễn phí hằng tháng bao gồm 1 triệu request và 400.000 GB-seconds. Với mức tải giả định, AgriPulse có khả năng nằm trong hạn mức này nếu tài khoản vẫn còn đủ hạn mức miễn phí.

### 5.10.4. Chi phí theo từng dịch vụ AWS

Bảng dưới đây ghi lại kết quả dự toán từ AWS Pricing Calculator tại vùng Asia Pacific Singapore, ngày 20/12/2026, tính trước ưu đãi và hạn mức Free Tier.

| Dịch vụ AWS | Mức sử dụng giả định mỗi tháng | Chi phí ước tính USD/tháng |
| --- | --- | ---: |
| Amazon CloudWatch | 15 alarm tiêu chuẩn $1,50, 20 custom metrics $6,00, 1 GB log ingest $0,70, 0,5 GB-Mo lưu log $0,015 | $8,2150 |
| Amazon CloudFront | 100.000 HTTPS requests $0,12, 5 GB truyền dữ liệu ra $0,60 | $0,7200 |
| AWS Lambda | 65.750 requests $0,0132, 25.478,125 GB-s compute $0,4246 | $0,4378 |
| Amazon DynamoDB | 1,2 triệu RRU $0,171, 0,2 triệu WRU $0,142, 1 GB-Mo lưu trữ $0,00 | $0,3130 |
| Amazon SQS | 300.000 request tính phí gồm polling, retry và DLQ | $0,1200 |
| Amazon SES | 1.000 lượt người nhận email | $0,1000 |
| Amazon API Gateway | 50.000 HTTP API requests | $0,0625 |
| Amazon S3 | 1 GB-Mo Standard $0,025, 1.000 PUT $0,005, 10.000 GET $0,004 | $0,0340 |
| Amazon EventBridge Scheduler | 4.770 lượt kích hoạt theo lịch | $0,0000 |
| Amazon SNS | 100 lượt publish và 100 thông báo email | $0,0000 |
| Tổng chi phí ước tính trước ưu đãi | 20 dòng sử dụng, chính xác $10,0023 | $10,00 |
| Chi phí lịch sử trên Calculator | Số liệu lịch sử trong bản xuất Calculator, chưa phải hóa đơn thực tế | $0,00 |

Ghi chú:

* CloudWatch chiếm phần lớn nhất trong dự toán với $8,22, khoảng 82% tổng chi phí, do bản dự toán chừa mức dự phòng 20 custom metrics đi kèm 15 alarm tiêu chuẩn.
* Chỉ tiêu chi phí lịch sử $0,00 trên Calculator không chứng minh hệ thống không phát sinh phí thực tế. Chi phí thực tế chưa được xác nhận do chưa có báo cáo AWS Billing hoặc Cost Explorer tách riêng cho AgriPulse INT.
* Dự toán này chưa tính tài nguyên môi trường DEV, thuế và các đợt retry bất thường.

### 5.10.5. Ước tính bằng AWS Pricing Calculator

AWS Pricing Calculator được sử dụng để tổng hợp và đánh giá chi phí dự kiến trước khi triển khai hệ thống ở quy mô lớn hơn.

#### Bước 1. Tạo bản dự toán

1. Truy cập [AWS Pricing Calculator](https://calculator.aws/).
2. Chọn Create estimate.
3. Tạo nhóm tài nguyên với tên AgriPulse-INT.
4. Chọn Region Asia Pacific (Singapore) đối với các dịch vụ triển khai theo Region.

#### Bước 2. Thêm các dịch vụ AWS

Thêm các dịch vụ tương ứng với kiến trúc AgriPulse:

* AWS Lambda
* Amazon DynamoDB
* Amazon EventBridge
* Amazon SQS
* Amazon API Gateway
* Amazon S3
* Amazon CloudFront
* Amazon SES
* Amazon CloudWatch
* Amazon SNS

#### Bước 3. Nhập thông số sử dụng

Sử dụng các thông số được xác định tại mục 5.10.2 và 5.10.3.

Đối với những dịch vụ chưa có dữ liệu đầu vào, cần thu thập số liệu thông qua Amazon CloudWatch, thông tin lưu trữ của tài nguyên và AWS Cost Explorer trước khi hoàn thiện bản dự toán.

#### Bước 4. Kiểm tra kết quả

Sau khi nhập đầy đủ thông số:

* Kiểm tra chi phí theo từng dịch vụ.
* Xác định các dịch vụ chiếm tỷ trọng chi phí cao.
* Kiểm tra tổng chi phí dự kiến hằng tháng.
* Xuất bản dự toán để lưu làm minh chứng Workshop.

![Dự toán chi phí AgriPulse trên AWS Pricing Calculator ở mức $10,00 mỗi tháng trước ưu đãi và chi phí thực tế $0,00](/images/5-Workshop/5.10-Cost-optimization/agripulse_cost.png "Hình 5.53 - Dự toán chi phí AgriPulse trên AWS Pricing Calculator")

### 5.10.6. Chiến lược tối ưu chi phí

#### 1. Tối ưu tài nguyên tính toán

* Sử dụng AWS Lambda thay cho máy chủ hoạt động liên tục.
* Điều chỉnh bộ nhớ Lambda dựa trên thời gian thực thi và mức sử dụng tài nguyên thực tế.
* Kích hoạt các tác vụ theo lịch hoặc sự kiện.
* Hạn chế các lượt xử lý trùng lặp thông qua cơ chế idempotency.

#### 2. Tối ưu lưu trữ dữ liệu

* Sử dụng DynamoDB On-demand để đáp ứng khối lượng truy cập biến động.
* Thiết kế Partition Key và Sort Key phù hợp với các truy vấn của hệ thống.
* Ưu tiên thao tác Query thay vì Scan toàn bộ bảng khi có thể.
* Kiểm soát thời gian lưu trữ dữ liệu và sử dụng TTL đối với những bản ghi phù hợp.

#### 3. Tối ưu Web và API

* Sử dụng Amazon S3 để lưu trữ tài nguyên tĩnh của Dashboard.
* Sử dụng Amazon CloudFront để phân phối và lưu đệm tài nguyên tĩnh.
* Hạn chế các lượt gọi API không cần thiết.
* Điều chỉnh tần suất làm mới dữ liệu trên Dashboard phù hợp với chu kỳ cập nhật dữ liệu nguồn.

#### 4. Tối ưu thông báo

* Chỉ tạo hoặc gửi thông báo khi sự kiện đáp ứng điều kiện xử lý.
* Hạn chế gửi email trùng lặp.
* Kiểm soát retry và sử dụng Dead-letter Queue để quản lý các trường hợp xử lý thất bại.
* Theo dõi số lượng email gửi đi và lỗi gửi email.

#### 5. Tối ưu giám sát vận hành

* Thiết lập thời gian lưu giữ CloudWatch Logs phù hợp.
* Hạn chế ghi nhật ký chứa dữ liệu không cần thiết.
* Chỉ tạo các CloudWatch Alarm phục vụ nhu cầu giám sát thực tế.
* Xóa tài nguyên DEV không còn được sử dụng sau quá trình phát triển và kiểm thử.

### 5.10.7. Kiểm soát ngân sách bằng AWS Budgets

AgriPulse sử dụng mức ngân sách đề xuất là 10 USD/tháng để theo dõi chi phí sử dụng AWS.

Các ngưỡng cảnh báo được xác định như sau:

| Ngưỡng cảnh báo | Mức chi phí | Ý nghĩa |
| --- | --- | --- |
| 50% | $5 | Cảnh báo sớm |
| 80% | $8 | Cảnh báo ngân sách |
| 100% | $10 | Đạt ngân sách |

Đây là các ngưỡng cấu hình ngân sách, không phải số liệu chi tiêu thực tế.

Trong AWS Management Console:

1. Truy cập Billing and Cost Management.
2. Chọn Budgets.
3. Chọn Create budget.
4. Tạo ngân sách theo tháng với giá trị 10 USD.
5. Cấu hình các ngưỡng cảnh báo.
6. Thiết lập địa chỉ email nhận thông báo.
7. Kiểm tra trạng thái ngân sách sau khi tạo.

Nếu ngân sách đã được tạo thông qua AWS SAM, không cần tạo lại một ngân sách trùng lặp trên Console.

AWS Budgets có chức năng theo dõi và cảnh báo chi phí. Việc thiết lập ngân sách không đồng nghĩa với việc AWS sẽ tự động ngừng cung cấp dịch vụ khi đạt giới hạn chi tiêu.

![Tổng quan AWS Budgets hiển thị ngân sách Free Tier $200,00 của tài khoản với chi tiêu thực tế $0,00](/images/5-Workshop/5.7-Monitoring/aws-budget-10usd.png "Hình 5.54 - Tổng quan AWS Budgets của tài khoản")

> Lưu ý: Ảnh này hiển thị ngân sách Free Tier mặc định $200,00 của tài khoản AWS với chi tiêu thực tế $0,00. Mục tiêu ngân sách lab của dự án AgriPulse là $10 mỗi tháng.

### 5.10.8. Đánh giá

Việc sử dụng kiến trúc serverless giúp AgriPulse hạn chế chi phí duy trì tài nguyên khi không có nhu cầu xử lý. Với quy mô thử nghiệm, mức sử dụng dự kiến của các thành phần tính toán tương đối thấp so với hạn mức miễn phí của AWS Lambda.

Tuy nhiên, tổng chi phí vận hành còn phụ thuộc vào khối lượng lưu trữ, truy cập dữ liệu, nhật ký hệ thống, lưu lượng Dashboard và chính sách định giá áp dụng cho tài khoản AWS.

Việc kết hợp AWS Pricing Calculator, AWS Budgets và AWS Cost Explorer giúp nhóm chủ động dự toán, giám sát và điều chỉnh chi phí trong quá trình vận hành hệ thống.
