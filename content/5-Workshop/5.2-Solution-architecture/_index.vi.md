---
title: "Kiến trúc giải pháp"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 5.2.1. Kiến trúc tổng thể

AgriPulse được xây dựng theo kiến trúc Serverless hướng sự kiện trên nền tảng AWS, tại Region Asia Pacific (Singapore) - ap-southeast-1.

Hệ thống được tổ chức thành bốn phân hệ độc lập, đảm nhiệm các chức năng thu thập dữ liệu, phân tích, cung cấp thông tin và gửi thông báo. Các phân hệ được triển khai bằng AWS SAM và AWS CloudFormation, kết nối thông qua các bảng DynamoDB, DynamoDB Streams và Amazon SQS.

Kiến trúc tách biệt quá trình thu thập và phân tích dữ liệu với quá trình phục vụ người dùng. Kết quả phân tích được tính toán trước và lưu trữ, cho phép ứng dụng web truy xuất thông tin mà không cần thực hiện lại toàn bộ quá trình xử lý tại mỗi yêu cầu.

![Sơ đồ kiến trúc tổng thể AgriPulse](/images/architecture/AgriPulse.png "Sơ đồ kiến trúc tổng thể AgriPulse")

### 5.2.2. Các dịch vụ AWS và vai trò

| Dịch vụ | Vai trò và lý do lựa chọn |
| --- | --- |
| AWS Lambda | Thực thi các chức năng thu thập, phân tích, API và thông báo mà không cần quản lý máy chủ. |
| Amazon DynamoDB | Lưu trữ dữ liệu nguồn, cấu hình, kết quả phân tích và trạng thái thông báo. |
| DynamoDB Streams | Kích hoạt phân tích khi bản ghi nguồn hoặc cấu hình phù hợp thay đổi. |
| Amazon EventBridge Scheduler | Tự động thực hiện các tác vụ thu thập, kiểm tra độ mới và tạo bản tin theo lịch. |
| Amazon API Gateway | Cung cấp HTTP API để ứng dụng web truy xuất kết quả phân tích. |
| Amazon S3 | Lưu trữ các tệp tĩnh của frontend trong bucket private. |
| Amazon CloudFront | Phân phối frontend thông qua HTTPS và truy cập S3 bằng Origin Access Control. |
| Amazon SQS | Tách biệt quá trình tạo sự kiện với quá trình gửi thông báo, hỗ trợ lưu trữ và xử lý lại message. |
| Amazon SES | Gửi bản tin và thông báo qua email khi chế độ gửi thực được kích hoạt. |
| Amazon CloudWatch | Giám sát nhật ký, lỗi thực thi, độ trễ xử lý và trạng thái hàng đợi. |
| AWS IAM | Kiểm soát quyền truy cập giữa các dịch vụ và phân hệ. |
| AWS SAM và CloudFormation | Quản lý và triển khai hạ tầng bằng Infrastructure as Code. |
| Amazon SNS | Gửi cảnh báo vận hành khi được cấu hình. |
| AWS Budgets | Giám sát ngân sách khi được kích hoạt. |

### 5.2.3. Luồng xử lý dữ liệu và sự kiện

#### A. Luồng từ nguồn dữ liệu đến Dashboard

<!-- TODO: Chèn sơ đồ luồng từ nguồn dữ liệu đến Dashboard tại đây -->

Quá trình thu thập được kích hoạt tự động thông qua EventBridge Scheduler. DataCollector tiếp nhận dữ liệu từ các nguồn bên ngoài, thực hiện xử lý và ghi vào bảng SourceData.

DynamoDB Streams phát sinh bản ghi sự kiện khi dữ liệu thay đổi. AnalysisEngine tiếp nhận các sự kiện phù hợp, đọc dữ liệu nguồn và cấu hình khu vực để thực hiện phân tích giá, thời tiết, khung canh tác và đánh giá độ tin cậy.

Kết quả được lưu tại RegionalInsights. Khi người dùng truy cập Dashboard, trình duyệt tải frontend qua CloudFront và gửi yêu cầu HTTP đến API Gateway. Backend API đọc kết quả đã lưu trong DynamoDB và trả về thông tin tương ứng.

#### B. Luồng từ sự kiện đủ điều kiện đến email

<!-- TODO: Chèn sơ đồ luồng từ sự kiện đủ điều kiện đến email tại đây -->

AnalysisEngine xác định các sự kiện nghiệp vụ phát sinh từ kết quả phân tích hoặc lịch tạo bản tin. Hệ thống hỗ trợ ba loại sự kiện:

* DIGEST: Bản tin tổng hợp định kỳ.
* PRICE_CHANGE: Sự kiện biến động giá cà phê.
* CORRECTION: Sự kiện cập nhật hoặc đính chính khuyến nghị trước đó.

Các sự kiện được lưu thông qua cơ chế Outbox trước khi chuyển đến Notification Queue. NotificationWorker tiếp nhận message từ SQS và kiểm tra thông tin đăng ký, ngưỡng giá, thời hạn, phiên bản dữ liệu và trạng thái gửi.

Khi đáp ứng điều kiện nghiệp vụ và cấu hình gửi email, worker thực hiện yêu cầu gửi thông qua Amazon SES. Trạng thái xử lý được lưu trong DynamoDB để kiểm soát gửi trùng và phục vụ việc đối soát.

### 5.2.4. Mô hình dữ liệu và tích hợp

Hệ thống sử dụng bốn bảng DynamoDB chính trong môi trường INT:

| Bảng dữ liệu | Phân hệ quản lý | Nội dung lưu trữ |
| --- | --- | --- |
| SourceData | TV1 | Giá cà phê, dữ liệu thời tiết, dữ liệu lịch sử và trạng thái nguồn. |
| Configuration | TV2 | Cấu hình khu vực và quy tắc phân tích. |
| RegionalInsights | TV2 | Kết quả phân tích, bản tin, cảnh báo và Outbox. |
| Notifications | TV4 | Thông tin đăng ký nhận email và trạng thái xử lý thông báo. |

Các bảng sử dụng khóa phân vùng PK và khóa sắp xếp SK, với chế độ tính phí theo yêu cầu PAY_PER_REQUEST.

Riêng bảng RegionalInsights sử dụng Global Secondary Index (GSI) có tên OutboxIndex để hỗ trợ truy xuất các sự kiện cần xử lý hoặc phục hồi.

### 5.2.5. Môi trường triển khai và quan hệ phụ thuộc

AgriPulse được tổ chức thành hai môi trường:

* DEV: Phục vụ phát triển và kiểm thử độc lập từng phân hệ. Các thành phần có thể sử dụng fixture hoặc tài nguyên thử nghiệm riêng.
* INT: Kết nối bốn phân hệ thành hệ thống tích hợp, sử dụng dữ liệu và tài nguyên được bàn giao giữa các stack.

Quan hệ phụ thuộc được quản lý thông qua CloudFormation Outputs và Parameters.

<!-- TODO: Chèn sơ đồ quan hệ phụ thuộc giữa các stack tại đây -->

Việc triển khai Notification Base trước Analytics Stack giúp cung cấp hàng đợi SQS cho TV2. Sau khi TV1 và TV2 cung cấp thông tin bảng dữ liệu, Notification Stack được cập nhật để bổ sung worker và quyền truy cập cần thiết, tránh phụ thuộc vòng giữa các stack.

### 5.2.6. Các quyết định thiết kế kiến trúc

| Quyết định thiết kế | Lý do |
| --- | --- |
| Serverless Architecture | Giảm công việc quản lý máy chủ và phù hợp với tải xử lý định kỳ. |
| Event-Driven Processing | Kích hoạt phân tích khi dữ liệu thay đổi, giảm nhu cầu gọi trực tiếp giữa các phân hệ. |
| Precomputed Analytics | Tính toán trước và lưu kết quả để giảm xử lý tại thời điểm người dùng truy cập. |
| Asynchronous Notification | Tách quá trình gửi email khỏi quá trình phân tích dữ liệu. |
| Outbox Pattern | Hỗ trợ phục hồi các sự kiện chưa được chuyển đến hàng đợi. |
| Retry, DLQ và Idempotency | Hỗ trợ xử lý lỗi và hạn chế gửi thông báo trùng lặp. |
| Infrastructure as Code | Chuẩn hóa cấu hình và hỗ trợ triển khai lại hệ thống. |
| Least Privilege | Giới hạn quyền truy cập tài nguyên theo trách nhiệm của từng phân hệ. |
