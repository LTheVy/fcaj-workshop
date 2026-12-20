---
title: "Kiểm thử và xác thực hệ thống"
date: 2026-12-19
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

### 5.9.1. Tổng quan

Sau khi hoàn thành triển khai bốn phân hệ trên AWS, tiến hành kiểm thử tích hợp nhằm xác thực khả năng hoạt động của toàn bộ hệ thống AgriPulse.

Quá trình kiểm thử tập trung vào hai luồng nghiệp vụ chính:

* Data Processing Flow: Từ nguồn dữ liệu bên ngoài đến kết quả phân tích được hiển thị trên Dashboard.
* Notification Flow: Từ sự kiện phân tích đủ điều kiện đến thông báo được gửi qua email.

Bên cạnh các chức năng nghiệp vụ, hệ thống được đánh giá về tính nhất quán của dữ liệu, khả năng xử lý lỗi, kiểm soát sự kiện trùng lặp và khả năng phục hồi.

#### Phạm vi kiểm thử

| Cấp độ | Mục đích |
| --- | --- |
| Unit Testing | Kiểm tra logic của từng module |
| Integration Testing | Kiểm tra khả năng trao đổi dữ liệu giữa các phân hệ |
| End-to-End Testing | Xác thực toàn bộ luồng nghiệp vụ |
| Reliability Testing | Kiểm tra retry, xử lý lỗi và sự kiện trùng lặp |
| User Interface Testing | Kiểm tra dữ liệu và chức năng trên Dashboard |

### 5.9.2. Môi trường kiểm thử

Quá trình kiểm thử tích hợp sử dụng môi trường INT tại AWS Region Singapore (ap-southeast-1).

| Phân hệ | CloudFormation Stack |
| --- | --- |
| TV1 - Data Collection | agripulse-int-data |
| TV2 - Data Analytics | agripulse-int-analytics |
| TV3 - Web & API | agripulse-int-application |
| TV4 - Notification | agripulse-int-notification |

Các bài kiểm thử chủ động tạo lỗi, sử dụng dữ liệu fixture hoặc gửi email thử nghiệm được thực hiện trong DEV hoặc môi trường nghiệm thu riêng.

#### Kiểm tra trạng thái các Stack

```powershell
$stacks = @(
  "agripulse-int-data",
  "agripulse-int-analytics",
  "agripulse-int-application",
  "agripulse-int-notification"
)

foreach ($stack in $stacks) {
  aws cloudformation describe-stacks `
    --stack-name $stack `
    --region ap-southeast-1 `
    --query "Stacks[0].{Stack:StackName,Status:StackStatus}" `
    --output table
}
```

Kết quả mong đợi: Các stack tồn tại và ở trạng thái ổn định, chẳng hạn CREATE_COMPLETE hoặc UPDATE_COMPLETE.

![Các CloudFormation Stack đang hoạt động trong INT và DEV](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png "Các CloudFormation Stack đang hoạt động trong INT và DEV (Hình 5.43)")

### 5.9.3. Kiểm thử luồng xử lý dữ liệu đầu-cuối

Kịch bản này xác thực quá trình thu thập, lưu trữ, phân tích và hiển thị dữ liệu trên Dashboard AgriPulse.

<!-- TODO: Thêm sơ đồ quy trình kiểm thử tích hợp từ nguồn dữ liệu đến Dashboard (Hình 5.44) tại đây -->

#### Bước 1. Kiểm tra dữ liệu nguồn TV1

Truy cập thư mục Data Collection và thực hiện các script kiểm tra dữ liệu đã được cung cấp trong repository:

```powershell
cd D:\AWS\project_agripulse\data-collection
.\.venv312\Scripts\Activate.ps1
python -m scripts.check_weather_aws --env int
python -m scripts.check_backfill --env int
python -m scripts.check_prices --env int
```

Có thể kiểm tra trực tiếp dữ liệu thời tiết của Buôn Ma Thuột trong bảng agripulse-int-source-data:

```json
{
  "PK": "WEATHER#dl-bmt#CURRENT",
  "SK": "LATEST"
}
```

Tiêu chí xác thực:

* Bản ghi tồn tại theo đúng cấu trúc khóa.
* Dữ liệu có thời điểm cập nhật và thời điểm hiệu lực phù hợp.
* Các trường dữ liệu tuân thủ SourceData Contract.
* Không trộn dữ liệu fixture vào môi trường INT.

![Dữ liệu trong bảng SourceData trên DynamoDB](/images/5-Workshop/5.3-Data-collection/dynamodb-source-items.png "Dữ liệu trong bảng SourceData trên DynamoDB (Hình 5.45)")

#### Bước 2. Kiểm tra TV2 tiếp nhận dữ liệu

Sau khi SourceData có bản ghi mới hoặc thay đổi hợp lệ, kiểm tra DynamoDB Streams Event Source Mapping của AnalysisEngine:

```powershell
aws lambda list-event-source-mappings `
  --function-name agripulse-int-tv2-AnalysisEngine `
  --region ap-southeast-1
```

Kiểm tra thông tin thực thi:

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-tv2-AnalysisEngine `
  --since 1h `
  --region ap-southeast-1
```

Kết quả mong đợi: AnalysisEngine tiếp nhận và xử lý sự kiện hợp lệ, đồng thời cập nhật kết quả phân tích cho khu vực tương ứng.

Nếu bản ghi nguồn không thay đổi về mặt nghiệp vụ, hệ thống có thể không cần thực hiện một lượt phân tích mới.

#### Bước 3. Kiểm tra RegionalInsights

Truy cập DynamoDB và chọn bảng agripulse-int-tv2-RegionalInsights, tìm kiếm bản ghi:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

Kiểm tra các trường:

| Trường dữ liệu | Nội dung xác thực |
| --- | --- |
| weatherRegionId | Đúng khu vực thời tiết |
| marketRegionId | Đúng khu vực giá |
| version | Phiên bản kết quả phân tích |
| generatedAt | Thời điểm tạo bản phân tích |
| expiresAt | Thời hạn sử dụng |
| status | Trạng thái dữ liệu |
| isFixture | Phù hợp với môi trường |
| price | Kết quả phân tích giá |
| weather | Dữ liệu thời tiết |
| waterBalance | Kết quả cân bằng nước |
| verification | Chỉ số đánh giá dự báo |
| advice | Khuyến nghị theo quy tắc |

![Bản ghi BRIEFING#LATEST trong bảng RegionalInsights](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "Bản ghi BRIEFING#LATEST trong bảng RegionalInsights (Hình 5.46a)")

![Cấu trúc JSON của bản tin briefing](/images/5-Workshop/5.4-Analytics/briefing-json-structure.png "Cấu trúc JSON của bản tin briefing (Hình 5.46b)")

#### Bước 4. Kiểm tra Backend API

Lấy API URL từ CloudFormation:

```powershell
$ApiUrl = aws cloudformation describe-stacks `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" `
  --output text
```

Truy vấn bản phân tích:

```powershell
$response = Invoke-RestMethod `
  -Uri "$ApiUrl/regions/dl-bmt/briefing" `
  -Method Get
$response | ConvertTo-Json -Depth 20
```

Đối chiếu dữ liệu trả về với bản ghi BRIEFING#LATEST trong RegionalInsights.

Backend có cơ chế chuẩn hóa tên trường và kiểm tra bổ sung độ mới của dữ liệu. Vì vậy, việc đối chiếu phải dựa trên giá trị nghiệp vụ và phiên bản phân tích, không yêu cầu hai cấu trúc JSON hoàn toàn giống nhau.

![JSON Response từ Backend API](/images/5-Workshop/5.5-Web-API/api-curl-test.png "JSON Response từ Backend API (Hình 5.47)")

#### Bước 5. Kiểm tra Dashboard

Truy cập địa chỉ CloudFront của hệ thống:

[https://d2escos1j99vfn.cloudfront.net/](https://d2escos1j99vfn.cloudfront.net/)

Lựa chọn khu vực Buôn Ma Thuột và đối chiếu các nội dung hiển thị:

* Giá cà phê và biến động.
* Nhiệt độ, độ ẩm và lượng mưa.
* Dự báo thời tiết.
* Khung thời tiết canh tác.
* Cân bằng nước.
* Chỉ số đánh giá dự báo.
* Khuyến nghị chăm sóc.

![Dashboard hiển thị kết quả từ Backend API](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png "Dashboard hiển thị kết quả từ Backend API (Hình 5.48)")

### 5.9.4. Kiểm thử luồng thông báo đầu-cuối

Kịch bản này xác thực luồng tạo sự kiện, chuyển giao thông báo và gửi email đến người đăng ký.

<!-- TODO: Thêm sơ đồ luồng kiểm thử thông báo đầu-cuối (Hình 5.49) tại đây -->

#### Bước 1. Kiểm tra sự kiện TV2

Trong bảng RegionalInsights, tìm bản ghi Outbox có cấu trúc:

```text
PK = REGION#weatherRegionId
SK = ALERT#eventId
```

Kiểm tra các trường:

* eventId
* type
* insightVersion
* expiresAt
* outboxStatus

Trạng thái QUEUED xác nhận TV2 đã hoàn thành bước chuyển giao sự kiện sang SQS theo cơ chế Outbox, nhưng chưa xác nhận TV4 đã xử lý thành công.

#### Bước 2. Kiểm tra NotificationWorker

```powershell
aws logs tail `
  /aws/lambda/agripulse-int-notification-worker `
  --since 1h `
  --region ap-southeast-1
```

Kiểm tra log của sự kiện tương ứng để xác định worker đã tiếp nhận, kiểm tra và xử lý tin nhắn.

#### Bước 3. Kiểm tra Delivery Record

Mở bảng Notifications của TV4, truy vấn Partition Key:

```text
EVENT#eventId
```

Đối chiếu bản ghi theo subscription và trạng thái xử lý.

#### Bước 4. Xác thực email

Quá trình gửi thông báo được đánh giá qua ba mức:

| Mức xác thực | Minh chứng |
| --- | --- |
| Event delivery | TV2 chuyển sự kiện đến SQS |
| SES acceptance | Trạng thái SENT và sesMessageId |
| Email delivery | Email xuất hiện trong hộp thư người nhận |

Nếu hệ thống chạy dry-run, chỉ xác thực quá trình tiếp nhận và xử lý logic. Không xác nhận chức năng gửi email thực tế từ kết quả dry-run.

![Bản ghi Delivery Record trạng thái SENT kèm sesMessageId trong bảng Notifications](/images/5-Workshop/5.6-Notification/smoke-dedup-sent.png "Bản ghi Delivery Record trạng thái SENT kèm sesMessageId (Hình 5.50)")

### 5.9.5. Các kịch bản kiểm thử chức năng

Các kịch bản kiểm thử chức năng được xây dựng dựa trên yêu cầu nghiệp vụ của AgriPulse.

| Test ID | Kịch bản | Kết quả mong đợi |
| --- | --- | --- |
| FT-01 | Thu thập thời tiết | Lưu dữ liệu hợp lệ tại 5 khu vực |
| FT-02 | Thu thập giá cà phê | Có dữ liệu giá hợp lệ tại 4 tỉnh |
| FT-03 | Cập nhật dữ liệu nguồn | Kích hoạt phân tích khi có thay đổi hợp lệ |
| FT-04 | Phân tích giá | Cung cấp giá, biến động, SMA7 và SMA30 khi đủ dữ liệu |
| FT-05 | Phân tích thời tiết | Cung cấp thời tiết và dự báo |
| FT-06 | Phân tích cân bằng nước | Cung cấp kết quả 7 và 14 ngày |
| FT-07 | Đánh giá dự báo | Cung cấp chỉ số tại 24, 48 và 72 giờ |
| FT-08 | Tạo khuyến nghị | Hiển thị khuyến nghị phù hợp với dữ liệu |
| FT-09 | Truy vấn API | Trả dữ liệu đúng khu vực |
| FT-10 | Morning Digest | Tạo bản tin theo lịch 06:30 |
| FT-11 | Price Change | Gửi cảnh báo khi giá vượt qua ngưỡng đăng ký |
| FT-12 | Correction | Gửi bản tin đính chính khi đủ điều kiện |
