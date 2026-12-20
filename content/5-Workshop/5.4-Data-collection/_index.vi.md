---
title: "Thu thập và lưu trữ dữ liệu"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### 5.4.1. Tổng quan

Phân hệ Data Collection & Storage (TV1) chịu trách nhiệm thu thập, chuẩn hóa, kiểm tra chất lượng và lưu trữ dữ liệu đầu vào cho hệ thống AgriPulse.

Phân hệ được triển khai theo kiến trúc Serverless trên AWS, sử dụng Amazon EventBridge Scheduler để lập lịch thu thập, AWS Lambda để xử lý dữ liệu và Amazon DynamoDB để lưu trữ. DynamoDB Streams cung cấp các sự kiện thay đổi dữ liệu cho phân hệ phân tích.

Sau khi hoàn thành phần này, người thực hiện có thể:

* Triển khai hạ tầng thu thập dữ liệu bằng AWS SAM.
* Tự động hóa quá trình thu thập giá cà phê và thời tiết.
* Lưu trữ dữ liệu theo Data Contract thống nhất.
* Kiểm tra chất lượng và giám sát quá trình thu thập.
* Cung cấp dữ liệu đầu vào cho phân hệ Data Analytics.

<!-- TODO: Thêm sơ đồ luồng xử lý phân hệ Data Collection & Storage (Hình 5.6 - draw.io) tại đây -->

### 5.4.2. Nguồn dữ liệu và cấu hình khu vực

Hệ thống thu thập năm nhóm dữ liệu chính:

| Nhóm dữ liệu | Nguồn | Mục đích |
| --- | --- | --- |
| Coffee Price | Chocaphe.vn hoặc CSV hợp lệ | Theo dõi giá cà phê theo tỉnh |
| Current Weather | Open-Meteo Forecast API | Theo dõi thời tiết hiện tại |
| Weather Forecast | Open-Meteo - GFS Seamless | Cung cấp dự báo thời tiết trong 7 ngày |
| Historical Weather | Open-Meteo Historical API - ERA5 | Cung cấp dữ liệu thời tiết lịch sử |
| Forecast Verification | Open-Meteo Previous Runs API và ERA5 | Cung cấp dữ liệu đánh giá dự báo tại các mốc 24, 48 và 72 giờ |

Dữ liệu thời tiết được thu thập tại năm khu vực đại diện cho các vùng trồng cà phê Robusta tại Tây Nguyên.

| Khu vực | Weather Region ID | Market Region ID |
| --- | --- | --- |
| Buôn Ma Thuột | dl-bmt | dak-lak |
| Buôn Hồ | dl-bh | dak-lak |
| Gia Nghĩa | dn-gn | dak-nong |
| Di Linh | ld-dl | lam-dong |
| Pleiku | gl-pl | gia-lai |

Việc phân biệt weatherRegionId và marketRegionId cho phép hệ thống quản lý dữ liệu thời tiết theo địa điểm cụ thể, trong khi dữ liệu giá được quản lý theo tỉnh.

Lưu ý:

* ERA5 là dữ liệu tái phân tích, không phải dữ liệu quan trắc trực tiếp tại trạm khí tượng.
* Chức năng thu thập giá tự động chỉ được kích hoạt khi đáp ứng điều kiện khai thác nguồn dữ liệu.

### 5.4.3. Chuẩn bị phân hệ Data Collection

#### Bước 1. Truy cập thư mục mã nguồn

Sau khi hoàn thành các yêu cầu ở mục 5.3, mở PowerShell tại thư mục dự án:

```powershell
cd D:\AWS\project_agripulse
git branch --show-current
cd data-collection
```

Nhánh làm việc phải là integration/agripulse.

#### Bước 2. Cài đặt môi trường Python

```powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\Activate.ps1

python -m pip install -r requirements-dev.txt
```

#### Bước 3. Kiểm thử mã nguồn

```powershell
python -m pytest tests/ -q
```

Các kiểm thử được sử dụng để xác thực logic thu thập, chuẩn hóa, kiểm tra dữ liệu và xử lý lỗi trước khi triển khai lên AWS.

Kết quả mong đợi: Các bài kiểm thử hoàn thành thành công.

![Kết quả chạy Pytest phân hệ Data Collection](/images/5-Workshop/5.3-Data-collection/local-pytest-pass.png "Kết quả chạy Pytest phân hệ Data Collection (Hình 5.7a)")

![Kết quả chạy collectors cục bộ](/images/5-Workshop/5.3-Data-collection/local-collectors-run.png "Kết quả chạy collectors cục bộ (Hình 5.7b)")

#### Cấu trúc thư mục

```text
data-collection/
|-- docs/
|-- fixtures/
|-- scripts/
|-- src/
|   |-- collectors/
|   |-- config/
|   |-- services/
|   |-- utils/
|-- tests/
|-- requirements-dev.txt
|-- README.md
|-- template.yaml
```

### 5.4.4. Triển khai hạ tầng bằng AWS SAM

AWS SAM được sử dụng để định nghĩa và triển khai tài nguyên AWS thông qua Infrastructure as Code (IaC). Cách tiếp cận này đảm bảo cấu hình hạ tầng có thể triển khai lại và quản lý nhất quán giữa môi trường DEV và INT.

#### Bước 1. Chuẩn bị Lambda deployment package

```powershell
python -m scripts.prepare_lambda
```

#### Bước 2. Kiểm tra và build SAM template

```powershell
sam validate --lint
sam build
```

#### Bước 3. Triển khai Data Collection Stack

Đối với một môi trường INT mới, thực hiện triển khai ban đầu khi các lịch thu thập chưa được kích hoạt:

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --capabilities CAPABILITY_NAMED_IAM `
  --resolve-s3 `
  --parameter-overrides `
    Environment=int `
    EnableWeatherSchedules=false `
    EnablePriceSchedule=false `
    PriceCollectionEnabled=false
```

Việc tạm thời vô hiệu hóa các lịch thu thập cho phép kiểm tra hạ tầng và dữ liệu trước khi đưa phân hệ vào vận hành tự động.

Nếu stack INT đã hoạt động, bỏ qua bước triển khai ban đầu và kiểm tra cấu hình hiện tại để tránh làm gián đoạn hệ thống tích hợp.

#### Bước 4. Kiểm tra CloudFormation Stack

1. Truy cập AWS Management Console.
2. Chọn Region Asia Pacific (Singapore).
3. Mở dịch vụ AWS CloudFormation.
4. Chọn stack agripulse-int-data.
5. Kiểm tra các tab Resources, Outputs và Events.

Các tài nguyên chính được tạo từ SAM template:

| Tài nguyên | Tên hoặc cấu hình |
| --- | --- |
| CloudFormation Stack | agripulse-int-data |
| AWS Lambda | agripulse-int-data-collector |
| DynamoDB Table | agripulse-int-source-data |
| Scheduler Group | agripulse-int-data |
| Collector Failure Queue | agripulse-int-collector-failures |
| Scheduler DLQ | agripulse-int-scheduler-dlq |
| CloudWatch Log Group | /aws/lambda/agripulse-int-data-collector |
| IAM Roles | Quyền thực thi Lambda và Scheduler |
| CloudWatch Alarms | Giám sát lỗi và trạng thái thu thập |

Kết quả mong đợi: Stack đạt trạng thái CREATE_COMPLETE hoặc UPDATE_COMPLETE.

![Kết quả triển khai SAM stack TV1](/images/5-Workshop/5.3-Data-collection/sam-deploy-tv1.png "Kết quả triển khai SAM stack TV1 (Hình 5.8a)")

![CloudFormation Outputs của stack TV1](/images/5-Workshop/5.3-Data-collection/tv1-stack-outputs.png "CloudFormation Outputs của stack TV1 (Hình 5.8b)")

### 5.4.5. Cấu hình Amazon DynamoDB

Amazon DynamoDB được sử dụng làm cơ sở dữ liệu nguồn của AgriPulse. Hệ thống áp dụng mô hình lưu trữ nhiều loại dữ liệu trong cùng một bảng, sử dụng Partition Key và Sort Key để xác định từng bản ghi.

#### Cấu hình bảng

| Thuộc tính | Giá trị |
| --- | --- |
| Table name | agripulse-int-source-data |
| Partition key | PK - String |
| Sort key | SK - String |
| Capacity mode | On-demand |
| DynamoDB Streams | Enabled |
| Stream view type | NEW_IMAGE |
| TTL attribute | expiresAt |
| Snapshot retention | 30 ngày |

On-demand capacity phù hợp với khối lượng truy cập thay đổi theo lịch thu thập và giúp giảm công việc quản lý dung lượng cơ sở dữ liệu.

#### Thiết kế khóa dữ liệu

Bảng SourceData sử dụng cấu trúc khóa sau:

| Loại dữ liệu | Partition Key (PK) | Sort Key (SK) |
| --- | --- | --- |
| Price | PRICE#marketRegionId#seriesId | DATE#YYYY-MM-DD |
| Current Weather | WEATHER#weatherRegionId#CURRENT | LATEST |
| Forecast Weather | WEATHER#weatherRegionId#FORECAST | LATEST |
| Reanalysis | WEATHER#weatherRegionId#REANALYSIS | DATE#YYYY-MM-DD |
| Verification | VERIFY#weatherRegionId#model#leadHours | DATE#YYYY-MM-DD |
| Health | PK của Current/Forecast | HEALTH |
| Snapshot | PK của Current/Forecast | SNAPSHOT#id |

Ví dụ, bản ghi thời tiết hiện tại của Buôn Ma Thuột được xác định bằng:

```json
{
  "PK": "WEATHER#dl-bmt#CURRENT",
  "SK": "LATEST"
}
```

Đây là ví dụ minh họa cấu trúc khóa, không phải bản ghi kết quả thực tế.

#### Kiểm tra DynamoDB Table

1. Mở Amazon DynamoDB Console.
2. Chọn Tables.
3. Chọn bảng agripulse-int-source-data.
4. Kiểm tra Partition Key, Sort Key và Capacity Mode.
5. Kiểm tra DynamoDB Streams và Time to Live.

![Cấu hình bảng SourceData trên DynamoDB](/images/5-Workshop/5.3-Data-collection/dynamodb-source-schema.png "Cấu hình bảng SourceData trên DynamoDB (Hình 5.9a)")

![Trạng thái bật DynamoDB Streams trên SourceData](/images/5-Workshop/5.3-Data-collection/source-stream-enabled.png "Trạng thái bật DynamoDB Streams trên SourceData (Hình 5.9b)")

### 5.4.6. Cấu hình AWS Lambda Data Collector

AWS Lambda chịu trách nhiệm thực thi các tác vụ thu thập, chuẩn hóa, kiểm tra và lưu trữ dữ liệu.

#### Cấu hình Lambda Function

| Thuộc tính | Giá trị |
| --- | --- |
| Function name | agripulse-int-data-collector |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Memory | 256 MB |
| Timeout | 120 giây |
| Handler | src.app.lambda_handler |

#### Environment Variables

| Biến môi trường | Vai trò |
| --- | --- |
| SOURCE_TABLE_NAME | Xác định bảng DynamoDB sử dụng |
| APP_ENV | Xác định môi trường DEV hoặc INT |
| PRICE_COLLECTION_ENABLED | Kiểm soát chức năng thu thập giá tự động |

Lambda sử dụng IAM Execution Role được khai báo trong SAM template để truy cập bảng DynamoDB và gửi các sự kiện thất bại đến Amazon SQS.

#### Kiểm thử Lambda Function

1. Mở AWS Lambda Console.
2. Chọn agripulse-int-data-collector.
3. Truy cập tab Test.
4. Tạo Test Event với nội dung:

```json
{
  "job": "current"
}
```

5. Thực thi Test Event.
6. Kiểm tra kết quả thực thi và CloudWatch Logs.

Các tác vụ khác có thể được kiểm tra bằng những event tương ứng:

| Tác vụ | Event payload |
| --- | --- |
| Current Weather | {"job":"current"} |
| Weather Forecast | {"job":"forecast"} |
| Historical Weather | {"job":"historical","days":7} |
| Forecast Verification | {"job":"verification","days":7} |
| Coffee Price | {"job":"price"} |

Chỉ thực hiện tác vụ Coffee Price khi chức năng thu thập giá tự động được phép kích hoạt.

![Kết quả kiểm tra script Data Collector](/images/5-Workshop/5.3-Data-collection/check-scripts-output.png "Kết quả kiểm tra script Data Collector (Hình 5.10a)")

![CloudWatch heartbeat logs và metrics](/images/5-Workshop/5.3-Data-collection/cloudwatch-heartbeat.png "CloudWatch heartbeat logs và metrics (Hình 5.10b)")

### 5.4.7. Tự động hóa thu thập dữ liệu với EventBridge Scheduler

Amazon EventBridge Scheduler được sử dụng để tự động kích hoạt Lambda Data Collector mà không cần duy trì máy chủ hoặc tiến trình chạy liên tục.

#### Cấu hình lịch thu thập

| Job | Tần suất | Thời điểm |
| --- | --- | --- |
| Current Weather | 30 phút/lần | Theo chu kỳ |
| Weather Forecast | 3 giờ/lần | Theo chu kỳ |
| Coffee Price | 4 lần/ngày | 06:00, 10:00, 14:00, 18:00 |
| Historical Weather | 1 lần/ngày | 01:00 |
| Forecast Verification | 1 lần/ngày | 02:00 |

Các lịch dạng cron sử dụng múi giờ Asia/Ho_Chi_Minh. Current và Forecast chạy theo chu kỳ với giờ bắt đầu thực tế phụ thuộc thời điểm cấu hình lịch. Coffee Price chỉ chạy khi được kích hoạt.

#### Kích hoạt lịch thu thập thời tiết

Sau khi kiểm tra Lambda và chuẩn bị dữ liệu ban đầu, cập nhật stack:

```powershell
sam deploy `
  --stack-name agripulse-int-data `
  --region ap-southeast-1 `
  --capabilities CAPABILITY_NAMED_IAM `
  --resolve-s3 `
  --parameter-overrides `
    Environment=int `
    EnableWeatherSchedules=true `
    EnablePriceSchedule=false `
    PriceCollectionEnabled=false
```

Đối với chức năng thu thập giá tự động, cả EnablePriceSchedule và PriceCollectionEnabled phải được thiết lập thành true.

#### Kiểm tra Scheduler

1. Mở Amazon EventBridge Console.
2. Chọn Scheduler -> Schedule groups.
3. Chọn nhóm agripulse-int-data.
4. Kiểm tra trạng thái, biểu thức lịch và Lambda Target của từng tác vụ.

![Các lịch thu thập dữ liệu trên EventBridge Scheduler](/images/5-Workshop/5.3-Data-collection/eventbridge-schedules.png "Các lịch thu thập dữ liệu trên EventBridge Scheduler (Hình 5.11)")

### 5.4.8. Chất lượng dữ liệu và xử lý lỗi

Để đảm bảo chất lượng dữ liệu đầu vào, phân hệ thực hiện các quy tắc kiểm tra và cập nhật dữ liệu trước khi ghi vào DynamoDB.

#### Quy tắc xử lý dữ liệu

* Chuẩn hóa dữ liệu theo đơn vị và định dạng thống nhất.
* Sử dụng UTC ISO 8601 cho timestamp.
* Sử dụng ngày thị trường theo múi giờ Việt Nam.
* Không nội suy dữ liệu giá bị thiếu.
* Hạn chế ghi trùng và không ghi đè dữ liệu mới bằng dữ liệu cũ.
* Giữ lại bản dữ liệu hợp lệ gần nhất khi nguồn gặp lỗi.
* Phân biệt dữ liệu kiểm thử và dữ liệu vận hành.

Các bản ghi HEALTH được sử dụng để theo dõi lần thu thập gần nhất, lần thu thập thành công gần nhất và thông tin lỗi.

#### Cơ chế xử lý lỗi

<!-- TODO: Thêm sơ đồ cơ chế xử lý lỗi trong quá trình thu thập dữ liệu (Hình 5.12) tại đây -->

Hệ thống sử dụng hai hàng đợi Amazon SQS riêng biệt để phân biệt lỗi chuyển giao sự kiện và lỗi thực thi Lambda.

| Cấu hình | Giá trị |
| --- | --- |
| Scheduler maximum retry attempts | 2 |
| Lambda asynchronous retry attempts | 1 |
| Maximum event age | 900 giây |
| SQS message retention | 14 ngày |
| CloudWatch Logs retention | 7 ngày |

CloudWatch được sử dụng để giám sát lỗi Lambda, throttling, tin nhắn tồn đọng trong hàng đợi và các heartbeat của tác vụ thu thập thời tiết.

### 5.4.9. Kiểm thử và xác thực

Sau khi triển khai, tiến hành kiểm tra dữ liệu được lưu trữ trên môi trường INT bằng các script có sẵn trong repository.

Kiểm tra dữ liệu thời tiết:

```powershell
python -m scripts.check_weather_aws --env int
```

Kiểm tra dữ liệu lịch sử:

```powershell
python -m scripts.check_backfill --env int
```

Kiểm tra dữ liệu giá cà phê:

```powershell
python -m scripts.check_prices --env int
```

Ngoài ra, có thể kiểm tra dữ liệu trực tiếp tại DynamoDB -> Explore items.

### 5.4.10. Tích hợp với phân hệ Data Analytics

Sau khi hoàn thành quá trình thu thập và lưu trữ, phân hệ cung cấp ba thông tin đầu ra chính cho phân hệ Data Analytics thông qua CloudFormation Outputs.

| Output | Mục đích |
| --- | --- |
| SourceTableName | Xác định bảng dữ liệu nguồn |
| SourceTableArn | Cấp quyền truy cập bảng dữ liệu |
| SourceStreamArn | Thiết lập Lambda Event Source Mapping cho TV2 |

<!-- TODO: Thêm sơ đồ luồng tích hợp giữa Data Collection và Data Analytics tại đây -->

Các bản ghi HEALTH và SNAPSHOT không trực tiếp kích hoạt quá trình phân tích. Việc lọc sự kiện (chỉ tiếp nhận bản ghi LATEST hoặc DATE# phù hợp từ DynamoDB Streams với NEW_IMAGE) giúp hạn chế số lần gọi Lambda không cần thiết và giảm chi phí xử lý.

Đối với quá trình nạp dữ liệu lịch sử số lượng lớn, cần thực hiện trước khi bật Stream Event Source Mapping hoặc sử dụng quy trình rebuild có kiểm soát.

Phân hệ Data Collection chịu trách nhiệm cung cấp dữ liệu và DynamoDB Streams, còn phân hệ Data Analytics chịu trách nhiệm tiếp nhận sự kiện và thực hiện phân tích.
