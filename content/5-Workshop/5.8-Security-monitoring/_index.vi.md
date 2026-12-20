---
title: "Bảo mật và giám sát"
date: 2026-12-19
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### 5.8.1. Tổng quan

AgriPulse áp dụng các cơ chế bảo mật và giám sát nhằm kiểm soát quyền truy cập tài nguyên AWS, bảo vệ dữ liệu và phát hiện sự cố trong quá trình vận hành.

Các cơ chế được triển khai xuyên suốt bốn phân hệ, tập trung vào:

* Quản lý quyền truy cập theo nguyên tắc Least Privilege.
* Bảo vệ dữ liệu lưu trữ và dữ liệu truyền tải.
* Phân tách môi trường DEV và INT.
* Giám sát hoạt động của Lambda, DynamoDB Streams và SQS.
* Phát hiện lỗi và gián đoạn thu thập dữ liệu.
* Hỗ trợ phục hồi sự kiện xử lý thất bại.

<!-- TODO: Thêm sơ đồ kiến trúc bảo mật và giám sát các phân hệ AgriPulse (Hình 5.36 - draw.io) tại đây -->

### 5.8.2. Quản lý danh tính và quyền truy cập (IAM)

AWS Identity and Access Management (IAM) được sử dụng để quản lý quyền truy cập giữa các thành phần trong hệ thống.

Mỗi Lambda Function sử dụng Execution Role được định nghĩa trong AWS SAM template. Quyền truy cập được giới hạn theo những tài nguyên và thao tác cần thiết cho từng phân hệ, phù hợp với nguyên tắc Least Privilege của AWS Well-Architected Framework.

#### Phân quyền giữa các phân hệ

| Phân hệ | Tài nguyên được truy cập | Quyền chính |
| --- | --- | --- |
| TV1 - Data Collection | SourceData | Đọc và ghi dữ liệu nguồn |
| TV1 - Data Collection | Collector Failure Queue | Gửi sự kiện thất bại |
| TV2 - Analytics | SourceData và Streams | Đọc dữ liệu, đọc sự kiện |
| TV2 - Analytics | Configuration | Đọc cấu hình và Streams |
| TV2 - Analytics | RegionalInsights | Đọc và ghi kết quả phân tích |
| TV2 - Analytics | NotificationQueue | Gửi sự kiện thông báo |
| TV3 - Backend API | Configuration, RegionalInsights | Chỉ đọc |
| TV4 - Notification | SourceData, RegionalInsights | Chỉ đọc |
| TV4 - Notification | Notifications | Đọc và cập nhật trạng thái |
| TV4 - Notification | Amazon SES | Gửi email từ identity được cấp quyền |

#### Ma trận kiểm soát quyền truy cập

Quy ước: R (Read), RW (Read/Write), Send (Gửi), Consume (Nhận và xử lý).

| Resource | TV1 | TV2 | TV3 | TV4 |
| --- | --- | --- | --- | --- |
| SourceData | RW | R | - | R |
| Configuration | - | R | R | - |
| RegionalInsights | - | RW | R | R |
| NotificationQueue | - | Send | - | Consume |
| Notifications | - | - | - | RW |
| Amazon SES | - | - | - | Send |

Ma trận thể hiện quyền nghiệp vụ chính giữa các Lambda Function và tài nguyên, không bao gồm toàn bộ quyền logging, DLQ và quyền triển khai hạ tầng.

#### Ví dụ cấu hình IAM Policy

Ví dụ cấu hình quyền đọc DynamoDB của BackendApi trong SAM template:

```yaml
Policies:
  - DynamoDBReadPolicy:
      TableName: !Ref ConfigurationTableName

  - DynamoDBReadPolicy:
      TableName: !Ref InsightsTableName
```

Backend chỉ truy vấn dữ liệu được cung cấp bởi TV2, không thực hiện cập nhật kết quả phân tích.

#### Kiểm tra IAM Role

1. Truy cập AWS Lambda Console.
2. Chọn Lambda Function cần kiểm tra.
3. Truy cập Configuration -> Permissions.
4. Mở Execution Role.
5. Kiểm tra các IAM Policies và Resource ARN được cấp quyền.

![Cấu hình IAM Policy](/images/5-Workshop/5.2-Prerequisite/iam-policy.png "Cấu hình IAM Policy (Hình 5.37)")

### 5.8.3. Bảo vệ dữ liệu

#### Bảo vệ dữ liệu lưu trữ

Amazon DynamoDB mã hóa dữ liệu lưu trữ theo mặc định. Các bản ghi nguồn, kết quả phân tích và thông tin đăng ký được bảo vệ thông qua cơ chế mã hóa của dịch vụ.

| Tài nguyên | Cơ chế bảo vệ |
| --- | --- |
| DynamoDB | Encryption at rest và IAM Access Control |
| SQS TV1, TV4 | SQS-managed Server-side Encryption |
| S3 Frontend | Block Public Access và Bucket Policy |
| CloudFront | HTTPS và Origin Access Control |
| API Gateway | HTTPS và cấu hình CORS |
| Amazon SES | Verified Identity và IAM Policy giới hạn địa chỉ gửi |

Các SAM template hiện tại không khai báo KMS Customer-managed Key riêng cho dự án. Do đó, không mô tả hệ thống đã triển khai cơ chế quản lý khóa mã hóa tùy chỉnh.

#### Bảo mật Amazon S3

Frontend Bucket được cấu hình đầy đủ bốn thuộc tính Block Public Access:

```yaml
PublicAccessBlockConfiguration:
  BlockPublicAcls: true
  BlockPublicPolicy: true
  IgnorePublicAcls: true
  RestrictPublicBuckets: true
```

CloudFront sử dụng OAC và SigV4 để truy cập S3 Origin. Cách cấu hình này cho phép giữ bucket ở chế độ private thay vì mở quyền truy cập công khai.

#### Bảo mật API Gateway

API Gateway được cấu hình CORS để cho phép frontend từ CloudFront domain thực hiện truy vấn dữ liệu thông qua các phương thức GET và OPTIONS.

Cần phân biệt rằng CORS là cơ chế kiểm soát truy cập từ trình duyệt, không phải cơ chế xác thực danh tính.

HTTP API hiện tại cung cấp dữ liệu đọc công khai và chưa triển khai API Authorizer hoặc Amazon Cognito.

#### Bảo mật thông tin xác thực

Trong quá trình phát triển và triển khai, người thực hiện sử dụng AWS CLI Profile được cấp quyền. Không lưu AWS Access Key, Secret Access Key hoặc thông tin xác thực trong repository.

![Thiết lập CloudFront OAC và S3 bucket policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png "Thiết lập CloudFront OAC và S3 bucket policy (Hình 5.38)")

### 5.8.4. Cô lập môi trường

AgriPulse phân tách môi trường DEV và INT nhằm hạn chế ảnh hưởng của quá trình phát triển, kiểm thử đến dữ liệu tích hợp.

| Khía cạnh | DEV | INT |
| --- | --- | --- |
| Dữ liệu | Dữ liệu kiểm thử | Dữ liệu tích hợp |
| Tài nguyên | Độc lập theo phân hệ | Kết nối bốn phân hệ |
| Mục đích kiểm thử | Kiểm thử chức năng và xử lý lỗi | Kiểm thử đầu-cuối |
| Lịch chạy tự động | Mặc định tắt hoặc chạy cục bộ | Scheduler vận hành |
| Gửi thông báo | dry-run hoặc test | Hỗ trợ Notification live |

Các tài nguyên được phân biệt thông qua Stack Name, Environment Parameter và cấu hình riêng theo từng môi trường.

Đây là phân tách ở cấp tài nguyên và cấu hình ứng dụng, không đồng nghĩa với việc DEV và INT được triển khai trên hai AWS Account hoặc hai VPC riêng biệt.

### 5.8.5. Amazon CloudWatch Logs

Amazon CloudWatch Logs được sử dụng để lưu thông tin thực thi của AWS Lambda, hỗ trợ theo dõi hoạt động và phân tích nguyên nhân lỗi.

#### Log Groups

| Phân hệ | Log Group | Retention |
| --- | --- | --- |
| TV1 | /aws/lambda/agripulse-int-data-collector | 7 ngày |
| TV2 | /aws/lambda/agripulse-int-tv2-AnalysisEngine | 14 ngày |
| TV3 | /aws/lambda/agripulse-int-tv3-api | Chưa khai báo riêng trong SAM |
| TV4 | /aws/lambda/agripulse-int-notification-worker | 7 ngày |

Các thời hạn lưu log giúp kiểm soát dung lượng lưu trữ và hỗ trợ điều tra sự cố trong khoảng thời gian cần thiết.

#### Kiểm tra CloudWatch Logs

1. Mở Amazon CloudWatch Console.
2. Chọn Logs -> Log groups.
3. Chọn Log Group của Lambda tương ứng.
4. Kiểm tra các Log Streams và thông tin thực thi.

Ngoài AWS Console, có thể sử dụng AWS CLI:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-data-collector `
  --since 1h `
  --region ap-southeast-1
```

Để theo dõi log mới liên tục:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-tv2-AnalysisEngine `
  --follow `
  --region ap-southeast-1
```

#### CloudWatch Logs Insights

Sử dụng truy vấn sau để tìm kiếm các thông báo lỗi và timeout:

```text
fields @timestamp, @message
| filter @message like /ERROR|Exception|Task timed out/
| sort @timestamp desc
| limit 50
```

Kết quả truy vấn hỗ trợ xác định thời điểm xảy ra sự cố và các tác vụ liên quan.

![Kết quả truy vấn CloudWatch Logs Insights](/images/5-Workshop/5.7-Monitoring/logs-insights-query.png "Kết quả truy vấn CloudWatch Logs Insights (Hình 5.39)")

### 5.8.6. CloudWatch Metrics và Alarms

AgriPulse sử dụng CloudWatch Metrics và Alarms để phát hiện các vấn đề trong quá trình thu thập, phân tích và gửi thông báo.

#### TV1 - Giám sát Data Collection

| Cơ chế giám sát | Mục đích |
| --- | --- |
| Lambda Errors | Phát hiện lỗi thực thi |
| Lambda Throttles | Phát hiện giới hạn lượt thực thi |
| SQS Visible Messages | Phát hiện sự kiện thất bại |
| Current Heartbeat | Kiểm tra thu thập thời tiết hiện tại |
| Forecast Heartbeat | Kiểm tra thu thập dự báo |
| Historical Heartbeat | Kiểm tra thu thập dữ liệu lịch sử |
| Verification Heartbeat | Kiểm tra tác vụ đánh giá dự báo |

TV1 sử dụng Heartbeat Metric Filters để ghi nhận các tác vụ thu thập thời tiết hoàn thành thành công, ví dụ:

```text
HEARTBEAT current SUCCESS
```

Heartbeat giúp phát hiện trường hợp tác vụ không chạy hoặc không hoàn thành, ngay cả khi không xuất hiện lỗi Lambda rõ ràng.

Cấu hình hiện tại chưa có Heartbeat Alarm riêng cho tác vụ thu thập giá cà phê.

#### TV2 - Giám sát Analytics

| Metric | Ngưỡng |
| --- | --- |
| Lambda Errors | Từ 1 lỗi trong 5 phút |
| Technical DLQ Visible Messages | Từ 1 tin nhắn trong 5 phút |
| Stream Iterator Age | Từ 300 giây trong 2 chu kỳ 5 phút |

Iterator Age được sử dụng để phát hiện sự chậm trễ trong quá trình tiếp nhận dữ liệu từ DynamoDB Streams.

#### TV3 - Giám sát Web & API

Các metric có thể theo dõi thông qua dịch vụ AWS:

* API Gateway request count.
* HTTP 4xx và 5xx.
* API latency.
* Lambda execution errors và duration.
* CloudFront requests và error rate.

SAM template của TV3 hiện chưa khai báo CloudWatch Alarm riêng hoặc cấu hình API Gateway Access Log. Đây là các nội dung cần bổ sung nếu muốn giám sát chủ động hơn.

#### TV4 - Giám sát Notification

| Metric/Alarm | Ngưỡng |
| --- | --- |
| NotificationDLQ Visible Messages | Lớn hơn 0 |
| Approximate Age of Oldest Message | Lớn hơn 300 giây trong 2 chu kỳ 60 giây |
| Worker Errors | Lớn hơn 0 |
| Delivery Errors | Lớn hơn 0 |

TV4 sử dụng thêm CloudWatch Metric Filter để phát hiện các trạng thái gửi FAILED, UNKNOWN và lỗi trong quá trình xử lý NotificationWorker.

#### Kiểm tra trạng thái Alarm

* OK: Metric không vượt ngưỡng cảnh báo.
* ALARM: Metric đáp ứng điều kiện kích hoạt cảnh báo.
* INSUFFICIENT_DATA: Chưa đủ dữ liệu để đánh giá trạng thái.

Truy cập CloudWatch -> Alarms -> All alarms để kiểm tra trạng thái các Alarm đã được tạo.

![Danh sách CloudWatch Alarms của hệ thống](/images/5-Workshop/5.7-Monitoring/cloudwatch-alarms-overview.png "Danh sách CloudWatch Alarms của hệ thống (Hình 5.40)")

### 5.8.7. Retry và Dead-letter Queue

Các tác vụ thu thập, phân tích và gửi thông báo có thể thất bại do lỗi nguồn dữ liệu, kết nối dịch vụ, dữ liệu không hợp lệ hoặc giới hạn tài nguyên.

AgriPulse sử dụng cơ chế Retry và Dead-letter Queue để hỗ trợ xử lý các sự kiện thất bại.

#### Tổng hợp cấu hình xử lý lỗi

| Thành phần | Cơ chế | Giới hạn |
| --- | --- | --- |
| TV1 Scheduler | Retry việc chuyển giao sự kiện | 2 lần retry |
| TV1 Lambda | Asynchronous invocation retry | 1 lần retry |
| TV2 Streams | Event Source Mapping retry | 3 lần retry |
| TV2 Scheduler | Scheduler retry | 2 lần retry |
| TV2 Outbox | Retry với backoff và Tick recovery | Theo cấu hình nghiệp vụ |
| TV4 SQS | Redelivery và Redrive Policy | 5 lượt nhận |

#### Các hàng đợi xử lý lỗi

| Hàng đợi | Vai trò |
| --- | --- |
| Scheduler DLQ | Lưu sự kiện Scheduler không chuyển giao thành công tại TV1 |
| Collector Failure Queue | Lưu sự kiện thu thập thất bại |
| Analytics Technical DLQ | Lưu sự kiện phân tích thất bại |
| Notification DLQ | Lưu tin nhắn thông báo xử lý thất bại |

<!-- TODO: Thêm sơ đồ quy trình xử lý và phục hồi sự kiện thất bại (Hình 5.41) tại đây -->

TV2 và TV4 sử dụng ReportBatchItemFailures để hỗ trợ xử lý lỗi ở cấp bản ghi, thay vì luôn thực hiện lại toàn bộ batch. Đối với SQS, cơ chế này giúp tránh xử lý lại những tin nhắn đã thành công trong cùng batch.

### 5.8.8. Thông báo vận hành

Amazon SNS được sử dụng trong phân hệ TV4 để gửi thông báo vận hành đến người quản trị khi CloudWatch Alarm thay đổi trạng thái (CloudWatch Alarm -> Amazon SNS -> Quản trị viên).

Cơ chế này được kích hoạt khi triển khai stack với tham số OpsEmail.

#### Phân biệt hai luồng thông báo

| Tiêu chí | Amazon SES | Amazon SNS |
| --- | --- | --- |
| Đối tượng nhận | Người dùng đăng ký | Quản trị viên |
| Nội dung | Bản tin, giá cà phê, đính chính | Cảnh báo vận hành |
| Nguồn kích hoạt | NotificationWorker | CloudWatch Alarms của TV4 |
| Mục đích | Cung cấp thông tin nghiệp vụ | Phát hiện sự cố kỹ thuật |

Cấu hình SNS là tùy chọn. Người quản trị cần xác nhận email subscription để nhận cảnh báo.

Chưa có căn cứ từ SAM template để khẳng định toàn bộ các Alarm của TV1 và TV2 đã được kết nối đến SNS chung.

![SNS Topic và đăng ký cảnh báo vận hành của TV4](/images/5-Workshop/5.6-Notification/sns-alarm-subscription.png "SNS Topic và đăng ký cảnh báo vận hành của TV4 (Hình 5.42)")

### 5.8.9. Kiểm tra bảo mật và giám sát

Tiến hành kiểm tra cấu hình bảo mật và giám sát trên môi trường AWS INT.

| Test case | Nội dung | Kết quả mong đợi |
| --- | --- | --- |
| TC-SEC-01 | IAM Execution Roles | Quyền phù hợp từng phân hệ |
| TC-SEC-02 | S3 Public Access | Không cho phép truy cập công khai |
| TC-SEC-03 | CloudFront OAC | Truy cập website thành công qua HTTPS |
| TC-SEC-04 | API Access | Chỉ cung cấp các endpoint đọc đã thiết kế |
| TC-SEC-05 | DEV/INT Isolation | Không trộn dữ liệu fixture với vận hành |
| TC-MON-01 | Lambda Logs | Có thông tin thực thi |
| TC-MON-02 | Collection Heartbeat | Ghi nhận tác vụ thu thập thành công |
| TC-MON-03 | CloudWatch Alarms | Phản ánh điều kiện metric được cấu hình |
| TC-MON-04 | Retry và DLQ | Sự kiện lỗi được lưu đúng hàng đợi |
| TC-MON-05 | SNS Notification | Quản trị viên nhận cảnh báo nếu đã bật |

Các kịch bản chủ động tạo lỗi và kiểm thử DLQ nên thực hiện trong DEV hoặc môi trường nghiệm thu riêng để tránh gián đoạn INT.
