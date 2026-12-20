---
title: "Phân tích dữ liệu hướng sự kiện"
date: 2026-12-19
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 5.5.1. Tổng quan

Phân hệ Data Analytics (TV2) chịu trách nhiệm chuyển đổi dữ liệu nguồn do phân hệ Data Collection cung cấp thành các thông tin phân tích và khuyến nghị hỗ trợ người trồng cà phê Robusta.

Thay vì thực hiện toàn bộ quá trình phân tích theo một lịch cố định, hệ thống sử dụng kiến trúc Event-driven. Khi dữ liệu nguồn hoặc cấu hình nghiệp vụ thay đổi, DynamoDB Streams kích hoạt AWS Lambda AnalysisEngine để cập nhật kết quả phân tích.

Phân hệ thực hiện các chức năng chính:

* Phân tích biến động giá cà phê và đường trung bình động.
* Xác định khoảng thời gian có điều kiện thời tiết phù hợp.
* Phân tích cân bằng nước trong 7 và 14 ngày.
* Đánh giá chất lượng dự báo thời tiết.
* Tạo khuyến nghị dựa trên các quy tắc chăm sóc cà phê.
* Kiểm tra độ tin cậy của dữ liệu trước khi cung cấp khuyến nghị.
* Tạo bản tin hằng ngày và các sự kiện thông báo.

<!-- TODO: Thêm sơ đồ kiến trúc và luồng xử lý của phân hệ Data Analytics (Hình 5.13 - draw.io) tại đây -->

### 5.5.2. Các chức năng phân tích dữ liệu

AnalysisEngine được tổ chức thành các module xử lý nghiệp vụ độc lập. Mỗi module đảm nhận một nhóm phân tích cụ thể và kết quả được tổng hợp thành bản phân tích theo khu vực.

| Module | Chức năng |
| --- | --- |
| Price Analytics | Phân tích giá, mức biến động, SMA7 và SMA30 |
| Weather Window | Xác định khoảng thời gian có điều kiện thời tiết phù hợp |
| Water Balance | Tính toán cân bằng nước trong 7 và 14 ngày |
| Forecast Verification | Đánh giá chất lượng dự báo tại các lead time 24, 48 và 72 giờ |
| Rule Engine | Tạo khuyến nghị từ các quy tắc đã được phê duyệt |
| Reliability Gate | Kiểm tra độ tin cậy và hạn chế khuyến nghị khi dữ liệu không đáp ứng yêu cầu |

#### Phân tích giá cà phê

Hệ thống sử dụng dữ liệu giá lịch sử để cung cấp:

* Giá mới nhất và ngày cập nhật.
* Mức thay đổi giá theo VND/kg và phần trăm.
* Đường trung bình động SMA7 và SMA30.
* Lịch sử giá.
* Sự kiện thay đổi giá đáp ứng điều kiện xử lý.

#### Phân tích cân bằng nước

Hệ thống sử dụng dữ liệu lượng mưa và lượng bốc thoát hơi nước tham chiếu ET0 từ nguồn dữ liệu lịch sử.

Chênh lệch được xác định theo tổng ET0 và tổng lượng mưa trong từng khoảng thời gian 7 hoặc 14 ngày.

Kết quả hỗ trợ nhận diện điều kiện thiếu nước, nhưng không được xem là phép đo trực tiếp độ ẩm đất hoặc lượng nước tưới chính xác.

#### Đánh giá chất lượng dự báo

Hệ thống cung cấp các chỉ số đánh giá:

| Chỉ số | Ý nghĩa |
| --- | --- |
| Accuracy | Độ chính xác phân loại ngày mưa và không mưa |
| Recall | Khả năng nhận diện các ngày có mưa |
| MAE Temperature | Sai số tuyệt đối trung bình của nhiệt độ |
| MAE Rainfall | Sai số tuyệt đối trung bình của lượng mưa |

Dữ liệu ERA5 được sử dụng làm nguồn tham chiếu trong quá trình đánh giá. Kết quả không đồng nghĩa với độ chính xác đã được xác thực bằng dữ liệu quan trắc trực tiếp tại địa phương.

### 5.5.3. Chuẩn bị phân hệ Analytics

#### Bước 1. Chuẩn bị mã nguồn

```powershell
cd D:\AWS\project_agripulse\analytics
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
```

#### Bước 2. Kiểm thử cục bộ

```powershell
python -m pytest tests/ -v
```

#### Cấu trúc mã nguồn

```text
analytics/
|-- docs/
|-- fixtures/
|-- scripts/
|   |-- seed_dev.py
|   |-- seed_config_int.py
|   |-- invoke_rebuild.py
|-- src/
|   |-- config/
|   |-- engines/
|   |-- services/
|   |-- utils/
|   |-- app.py
|-- tests/
|-- samconfig.toml
|-- requirements-dev.txt
|-- template.yaml
```

Các module trong thư mục engines/ thực hiện phân tích nghiệp vụ, trong khi services/ quản lý tương tác với DynamoDB, SQS và điều phối quá trình xử lý.

![Kết quả kiểm thử mã nguồn Analytics](/images/5-Workshop/5.4-Analytics/tv2-pytest-pass.png "Kết quả kiểm thử mã nguồn Analytics (Hình 5.14)")

### 5.5.4. Triển khai hạ tầng Analytics

Phân hệ sử dụng AWS SAM để quản lý hai môi trường triển khai độc lập.

| Thành phần | DEV | INT |
| --- | --- | --- |
| Stack | agripulse-dev-tv2 | agripulse-int-analytics |
| SourceData | Bảng kiểm thử riêng | Bảng của TV1 |
| NotificationQueue | Hàng đợi kiểm thử riêng | Hàng đợi của TV4 |
| Scheduler | Mặc định tắt | Kích hoạt khi tích hợp sẵn sàng |

#### Bước 1. Validate và build

```powershell
sam validate --lint
sam build
```

#### Bước 2. Triển khai môi trường DEV

```powershell
sam deploy --config-env dev
```

Nạp dữ liệu kiểm thử:

```powershell
python scripts/seed_dev.py `
  --stack-name agripulse-dev-tv2 `
  --region ap-southeast-1 `
  --profile agripulse
```

Môi trường DEV cho phép kiểm thử TV2 độc lập mà không tác động đến dữ liệu vận hành của TV1 và TV4.

#### Bước 3. Chuẩn bị thông tin tích hợp INT

Trước khi triển khai TV2 trên INT, cần nhận các thông tin sau:

| Phân hệ | Thông tin cần cung cấp |
| --- | --- |
| TV1 | SourceTableName |
| TV1 | SourceTableArn |
| TV1 | SourceStreamArn |
| TV4 | NotificationQueue URL |
| TV4 | NotificationQueue ARN |

Lưu ý: Hàng đợi NotificationQueue của TV4 phải tồn tại trước khi triển khai TV2 INT, mặc dù phần hướng dẫn chi tiết TV4 được trình bày ở mục 5.6.

#### Bước 4. Triển khai môi trường INT

```powershell
sam deploy --config-env int `
  --parameter-overrides `
    Environment=int `
    ScheduleState=DISABLED `
    ExternalSourceTableName=$SourceTableName `
    ExternalSourceTableArn=$SourceTableArn `
    ExternalSourceStreamArn=$SourceStreamArn `
    ExternalQueueUrl=$QueueUrl `
    ExternalQueueArn=$QueueArn
```

Các biến PowerShell trong câu lệnh phải được gán bằng giá trị thực tế nhận từ TV1 và TV4.

ScheduleState=DISABLED chỉ tắt các lịch Scheduler, không vô hiệu hóa DynamoDB Streams Event Source Mapping.

Nếu hệ thống INT đã được triển khai, kiểm tra stack hiện tại thay vì triển khai lại mà không xem xét Change Set.

#### Bước 5. Kiểm tra tài nguyên

Mở AWS CloudFormation và chọn stack agripulse-int-analytics.

| Tài nguyên | Tên tài nguyên INT |
| --- | --- |
| AWS Lambda | agripulse-int-tv2-AnalysisEngine |
| DynamoDB Configuration | agripulse-int-tv2-Configuration |
| DynamoDB RegionalInsights | agripulse-int-tv2-RegionalInsights |
| Amazon SQS Technical DLQ | agripulse-int-tv2-AnalyticsTechnicalDlq |
| Scheduler Tick | agripulse-int-tv2-tick-15m |
| Scheduler Digest | agripulse-int-tv2-digest-0630 |

![Triển khai Analytics Stack trên INT](/images/5-Workshop/5.4-Analytics/tv2-deploy-int.png "Triển khai Analytics Stack trên INT (Hình 5.15)")

### 5.5.5. Cấu hình AnalysisEngine và DynamoDB Streams

#### Cấu hình Lambda

| Thuộc tính | Giá trị |
| --- | --- |
| Function name | agripulse-int-tv2-AnalysisEngine |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Memory | 512 MB |
| Timeout | 60 giây |
| Handler | src.app.lambda_handler |

#### Cấu hình Event Source Mapping

AnalysisEngine sử dụng hai Event Source Mapping để tiếp nhận sự kiện thay đổi từ hai bảng DynamoDB.

| Cấu hình | SourceData | Configuration |
| --- | --- | --- |
| Starting position | LATEST | LATEST |
| Batch size | 25 | 10 |
| Batching window | 2 giây | 2 giây |
| Maximum retry attempts | 3 | 3 |
| Bisect batch on error | Enabled | Enabled |
| Partial batch failure | Enabled | Enabled |

Đối với SourceData, Lambda chỉ tiếp nhận các sự kiện INSERT, MODIFY có Sort Key là LATEST hoặc bắt đầu bằng DATE#.

Ví dụ minh họa bộ lọc LATEST lấy từ cấu hình SAM:

```json
{
  "eventName": ["INSERT", "MODIFY"],
  "dynamodb": {
    "NewImage": {
      "SK": {
        "S": ["LATEST"]
      }
    }
  }
}
```

Các bản ghi HEALTH và SNAPSHOT không được sử dụng để kích hoạt phân tích trực tiếp.

AnalysisEngine nhóm các sự kiện theo khu vực bị ảnh hưởng, hạn chế việc phân tích nhiều lần cho cùng một khu vực trong một batch.

![Hai DynamoDB Streams Trigger của Lambda AnalysisEngine](/images/5-Workshop/5.4-Analytics/stream-event-mappings.png "Hai DynamoDB Streams Trigger của Lambda AnalysisEngine (Hình 5.16)")

### 5.5.6. Lưu trữ dữ liệu và cấu hình nghiệp vụ

#### Configuration Table

Bảng agripulse-int-tv2-Configuration lưu trữ:

* Thông tin khu vực.
* Ánh xạ khu vực thời tiết và khu vực giá.
* Quy tắc nghiệp vụ chăm sóc cà phê.
* Các nhóm quy tắc sử dụng trong quá trình phân tích.

Khi cấu hình thay đổi, DynamoDB Streams kích hoạt AnalysisEngine để tính toán lại kết quả phân tích cho các khu vực.

#### RegionalInsights Table

Bảng agripulse-int-tv2-RegionalInsights lưu trữ kết quả phân tích được tạo ra từ AnalysisEngine.

| Thuộc tính | Cấu hình |
| --- | --- |
| Partition Key | PK |
| Sort Key | SK |
| Capacity mode | On-demand |
| Global Secondary Index | OutboxIndex |
| TTL attribute | ttlEpoch |

Cấu trúc dữ liệu:

| Partition Key | Sort Key | Mục đích |
| --- | --- | --- |
| REGION#weatherRegionId | BRIEFING#LATEST | Bản phân tích mới nhất |
| REGION#weatherRegionId | BRIEFING#version | Lịch sử phiên bản |
| REGION#weatherRegionId | ALERT#eventId | Bản ghi sự kiện Outbox |

Khởi tạo cấu hình:

```powershell
python scripts/seed_config_int.py `
  --stack-name agripulse-int-analytics `
  --region ap-southeast-1 `
  --profile agripulse
```

Tạo kết quả phân tích ban đầu:

```powershell
python scripts/invoke_rebuild.py `
  --stack-name agripulse-int-analytics `
  --region ap-southeast-1 `
  --profile agripulse
```

Quá trình rebuild cần thiết vì Event Source Mapping sử dụng LATEST, không tự động phân tích toàn bộ dữ liệu lịch sử đã tồn tại trước khi được tạo.

![Dữ liệu Configuration đã seed trên INT](/images/5-Workshop/5.4-Analytics/seed-config-int.png "Dữ liệu Configuration đã seed trên INT (Hình 5.17a)")

![Dữ liệu RegionalInsights trên DynamoDB](/images/5-Workshop/5.4-Analytics/regional-insights-items.png "Dữ liệu RegionalInsights trên DynamoDB (Hình 5.17b)")

![Dữ liệu OutboxIndex trong RegionalInsights](/images/5-Workshop/5.4-Analytics/outbox-index-items.png "Dữ liệu OutboxIndex trong RegionalInsights (Hình 5.17c)")

### 5.5.7. Reliability Gate và khuyến nghị theo quy tắc

Để hạn chế việc đưa ra khuyến nghị dựa trên dữ liệu lỗi thời hoặc không đáng tin cậy, hệ thống sử dụng cơ chế Reliability Gate.

<!-- TODO: Thêm sơ đồ quy trình kiểm soát độ tin cậy của khuyến nghị (Hình 5.18) tại đây -->

Hệ thống phân loại trạng thái dữ liệu thành bốn nhóm:

| Trạng thái | Ý nghĩa |
| --- | --- |
| FRESH | Dữ liệu đáp ứng điều kiện về độ mới |
| STALE | Dữ liệu đã quá thời hạn phù hợp |
| UNAVAILABLE | Thiếu dữ liệu cần thiết |
| CONFLICT | Phát hiện mâu thuẫn dữ liệu |

Cơ chế này giúp phân biệt giữa việc có dữ liệu và việc dữ liệu đủ đáng tin cậy để tạo khuyến nghị.

Trong phiên bản hiện tại, các khuyến nghị được tạo thông qua Rule-based Analysis, không sử dụng mô hình Generative AI hoặc Amazon Bedrock.

### 5.5.8. Xử lý theo lịch

Ngoài quá trình phân tích theo sự kiện, TV2 sử dụng Amazon EventBridge Scheduler để thực hiện hai tác vụ định kỳ.

| Tác vụ | Tần suất | Vai trò |
| --- | --- | --- |
| Freshness & Outbox Tick | 15 phút/lần | Kiểm tra độ mới của dữ liệu và phục hồi sự kiện chưa gửi |
| Morning Digest | 06:30 hằng ngày | Tạo bản tin tổng hợp theo khu vực |

Tick Event:

```json
{
  "source": "scheduler",
  "job": "tick"
}
```

Digest Event:

```json
{
  "source": "scheduler",
  "job": "digest"
}
```

Morning Digest được lập lịch theo múi giờ Asia/Ho_Chi_Minh.

Sau khi TV1, TV2, TV3 và TV4 sẵn sàng tích hợp, cập nhật tham số ScheduleState=ENABLED, đồng thời giữ nguyên các tham số kết nối SourceData và NotificationQueue.

![Các lịch Tick và Morning Digest đã bật](/images/5-Workshop/5.4-Analytics/tv2-schedules-enabled.png "Các lịch Tick và Morning Digest đã bật (Hình 5.19a)")

![Kết quả gọi thủ công tick kiểm thử](/images/5-Workshop/5.4-Analytics/manual-tick-invoke.png "Kết quả gọi thủ công tick kiểm thử (Hình 5.19b)")

### 5.5.9. Outbox Pattern và sự kiện thông báo

Để hạn chế mất sự kiện khi quá trình gửi sang SQS gặp lỗi, hệ thống sử dụng Outbox Pattern. Sự kiện thông báo được lưu trong bảng RegionalInsights trước khi thực hiện gửi đến NotificationQueue.

#### Các loại sự kiện

| Event type | Điều kiện |
| --- | --- |
| DIGEST | Tạo bản tin tổng hợp hằng ngày |
| PRICE_CHANGE | Phát hiện thay đổi giá đáp ứng điều kiện |
| CORRECTION | Cập nhật bản tin khi điều kiện thời tiết hoặc khuyến nghị thay đổi đáng kể |

#### Quy trình xử lý Outbox

<!-- TODO: Thêm sơ đồ cơ chế chuyển giao và phục hồi sự kiện thông qua Outbox (Hình 5.20) tại đây -->

Khi sự kiện được tạo, trạng thái ban đầu là PENDING.

Khi gửi thành công đến SQS, trạng thái chuyển thành QUEUED.

Nếu gửi thất bại, sự kiện tiếp tục được lưu để thực hiện retry.

Tác vụ Tick truy vấn OutboxIndex để tìm các sự kiện đến thời điểm gửi lại.

Các sự kiện hết hạn hoặc vượt giới hạn retry được chuyển sang trạng thái kết thúc tương ứng.

Mỗi sự kiện sử dụng eventId để nhận diện và hạn chế tạo trùng. Tuy nhiên, cơ chế Outbox không đảm bảo gửi đúng một lần tuyệt đối. TV4 vẫn cần kiểm soát việc xử lý trùng lặp khi tiếp nhận tin nhắn.

### 5.5.10. Giám sát và xác thực

Amazon CloudWatch được sử dụng để giám sát hoạt động của AnalysisEngine.

#### Cấu hình giám sát

| Metric | Ngưỡng cảnh báo |
| --- | --- |
| Lambda Errors | Từ 1 lỗi trong chu kỳ 5 phút |
| Technical DLQ Visible Messages | Từ 1 tin nhắn trong chu kỳ 5 phút |
| Stream Iterator Age | Từ 300.000 ms trong 2 chu kỳ 5 phút |
| CloudWatch Logs Retention | 14 ngày |
| Technical DLQ Retention | 14 ngày |

Các sự kiện DynamoDB Streams xử lý thất bại sau quá trình retry được chuyển đến AnalyticsTechnicalDlq.

#### Kiểm tra kết quả phân tích

Thực hiện tại AWS Management Console:

1. Mở Amazon DynamoDB.
2. Chọn bảng agripulse-int-tv2-RegionalInsights.
3. Chọn Explore items.
4. Truy vấn bản ghi theo khóa:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

5. Kiểm tra các nhóm dữ liệu price, weather, weatherWindows, waterBalance, verification và advice.
6. Đối chiếu thời điểm cập nhật với dữ liệu nguồn của TV1.

#### Kịch bản kiểm thử

| Test case | Kết quả mong đợi |
| --- | --- |
| TC-TV2-01 | AnalysisEngine được kích hoạt khi dữ liệu TV1 thay đổi |
| TC-TV2-02 | Không kích hoạt trực tiếp từ bản ghi HEALTH và SNAPSHOT |
| TC-TV2-03 | Tạo bản ghi BRIEFING#LATEST theo khu vực |
| TC-TV2-04 | Tính toán các chỉ số phân tích giá |
| TC-TV2-05 | Tính toán cân bằng nước 7 và 14 ngày |
| TC-TV2-06 | Tạo khuyến nghị từ quy tắc được phê duyệt |
| TC-TV2-07 | Hạn chế khuyến nghị khi dữ liệu không đáng tin cậy |
| TC-TV2-08 | Tạo bản tin DIGEST theo lịch |
| TC-TV2-09 | Phục hồi sự kiện Outbox gửi thất bại |
| TC-TV2-10 | TV4 tiếp nhận sự kiện thông báo |

### 5.5.11. Tích hợp với Web API và Notification

Sau khi quá trình phân tích hoàn thành, TV2 cung cấp kết quả đầu ra cho hai phân hệ còn lại.

* TV3 (Web & API): đọc và hiển thị kết quả phân tích hiện tại (BRIEFING#LATEST) cho người dùng trên Dashboard.
* TV4 (Notification): tiếp nhận sự kiện Outbox qua SQS, xác định người đăng ký phù hợp và gửi email thông báo.

Cách tổ chức này giúp phân biệt rõ hai nhiệm vụ. TV2 không trực tiếp thực hiện việc gửi email hoặc quản lý người đăng ký.
