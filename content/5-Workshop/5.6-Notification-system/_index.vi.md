---
title: "Hệ thống thông báo"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 5.6.1. Tổng quan

Phân hệ Notification System (TV4) chịu trách nhiệm tiếp nhận các sự kiện từ phân hệ Data Analytics, xác định người đăng ký phù hợp và gửi thông báo qua email.

Hệ thống sử dụng Amazon SQS để chuyển giao sự kiện bất đồng bộ, AWS Lambda để xử lý thông báo, Amazon DynamoDB để quản lý đăng ký và trạng thái gửi, Amazon SES để thực hiện gửi email.

Các chức năng chính bao gồm:

* Gửi bản tin tổng hợp hằng ngày theo khu vực.
* Gửi cảnh báo khi giá cà phê vượt qua ngưỡng đăng ký.
* Gửi thông báo đính chính bản tin.
* Kiểm tra độ tin cậy và thời hạn của dữ liệu trước khi gửi.
* Kiểm soát gửi trùng lặp.
* Xử lý lỗi, phục hồi sự kiện và giám sát hệ thống.

<!-- TODO: Thêm sơ đồ kiến trúc và luồng gửi thông báo của phân hệ Notification System (Hình 5.21 - draw.io) tại đây -->

### 5.6.2. Chuẩn bị phân hệ Notification

#### Bước 1. Chuẩn bị môi trường

Mở PowerShell và truy cập thư mục Notification:

```powershell
cd D:\AWS\project_agripulse\notification

py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements-dev.txt
```

#### Bước 2. Kiểm thử mã nguồn

```powershell
$env:PYTHONPATH = 'src'

python -m unittest discover -s tests -v
```

#### Bước 3. Kiểm tra cấu hình AWS

```powershell
$agriProfile = 'agripulse'

python scripts/lab.py --profile $agriProfile preflight
```

Script preflight được sử dụng để kiểm tra thông tin tài khoản, Region, trạng thái Amazon SES và quota trước khi triển khai.

#### Cấu trúc thư mục

```text
notification/
|-- docs/
|-- scripts/
|   |-- lab.py
|-- src/
|   |-- aws_store.py
|   |-- worker.py
|-- tests/
|-- README.md
|-- requirements-dev.txt
|-- template.yaml
```

Trong đó:

* worker.py: xử lý sự kiện, kiểm tra điều kiện nhận và xây dựng nội dung email.
* aws_store.py: tương tác với DynamoDB, quản lý trạng thái gửi và gọi Amazon SES.
* lab.py: hỗ trợ kiểm tra môi trường và thực hiện các kịch bản kiểm thử.

![Kết quả kiểm thử cục bộ Notification System](/images/5-Workshop/5.6-Notification/lab-preflight-output.png "Kết quả kiểm thử cục bộ Notification System (Hình 5.22)")

### 5.6.3. Triển khai hạ tầng Notification

Phân hệ Notification sử dụng quy trình triển khai hai giai đoạn nhằm giải quyết sự phụ thuộc giữa TV2 và TV4:

* Giai đoạn 1 - Base Infrastructure (TV4): tạo Notifications Table, NotificationQueue và Dead-letter Queue, sau đó bàn giao Queue URL và ARN cho Data Analytics (TV2).
* Giai đoạn 2 - Notification Worker (TV4): kết nối SourceData của TV1 và RegionalInsights của TV2, sau đó kiểm thử và kích hoạt gửi email.

#### Bước 1. Validate và build SAM template

```powershell
sam validate --lint --region ap-southeast-1
sam build
```

#### Bước 2. Triển khai DEV độc lập

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-dev-tv4 `
  --parameter-overrides `
    Environment=dev `
    Phase=worker `
    UseFixtures=true `
    EnablePolling=true `
    SendMode=dry-run
```

Môi trường DEV sử dụng các bảng dữ liệu kiểm thử riêng để hạn chế ảnh hưởng đến hệ thống tích hợp.

#### Bước 3. Triển khai INT - Base Phase

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=base
```

Bước này được thực hiện trước khi triển khai TV2 INT. Nếu stack đã tồn tại và đang hoạt động ở Worker Phase thì không triển khai lại Base Phase.

Lấy thông tin đầu ra:

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-notification `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --query "Stacks[0].Outputs"
```

Bàn giao QueueUrl và QueueArn cho phân hệ Analytics.

#### Bước 4. Triển khai INT - Worker Phase

Sau khi TV1 và TV2 đã cung cấp bảng dữ liệu:

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile $agriProfile `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=worker `
    UseFixtures=false `
    EnablePolling=false `
    SendMode=dry-run `
    SourceTableName=agripulse-int-source-data `
    InsightsName=agripulse-int-tv2-RegionalInsights
```

Cấu hình ban đầu vô hiệu hóa polling và sử dụng dry-run để tránh gửi email ngoài ý muốn.

![Outputs của Notification Base stack](/images/5-Workshop/5.4-Analytics/tv4-base-outputs.png "Outputs của Notification Base stack (Hình 5.23a)")

![Triển khai Notification Worker stack](/images/5-Workshop/5.6-Notification/tv4-worker-deploy.png "Triển khai Notification Worker stack (Hình 5.23b)")

### 5.6.4. Cấu hình Amazon SQS

Amazon SQS được sử dụng làm hàng đợi trung gian giữa AnalysisEngine và NotificationWorker.

Sự tách biệt giữa quá trình tạo sự kiện và quá trình gửi email cho phép hai phân hệ hoạt động độc lập, đồng thời hỗ trợ xử lý lại khi xảy ra lỗi.

#### NotificationQueue

| Thuộc tính | Cấu hình |
| --- | --- |
| Queue type | Standard |
| Visibility timeout | 180 giây |
| Message retention | 4 ngày |
| Encryption | SQS-managed SSE |
| Maximum receive count | 5 |
| Dead-letter queue | NotificationDLQ |

#### NotificationDLQ

| Thuộc tính | Cấu hình |
| --- | --- |
| Queue type | Standard |
| Message retention | 14 ngày |
| Encryption | SQS-managed SSE |

Khi một tin nhắn xử lý thất bại và đạt giới hạn nhận được cấu hình, SQS chuyển tin nhắn đến Dead-letter Queue để phục vụ kiểm tra và xử lý sự cố.

Tên vật lý của các queue được CloudFormation tạo tự động. Việc tích hợp sử dụng Queue URL và ARN trong Outputs thay vì tên được giả định trước.

![Cấu hình Redrive Policy của NotificationQueue](/images/5-Workshop/5.6-Notification/sqs-dlq-redrive.png "Cấu hình Redrive Policy của NotificationQueue (Hình 5.24a)")

![Tin nhắn trong NotificationDLQ](/images/5-Workshop/5.6-Notification/sqs-dlq-messages.png "Tin nhắn trong NotificationDLQ (Hình 5.24b)")

### 5.6.5. Cấu hình AWS Lambda NotificationWorker

#### Cấu hình Lambda

| Thuộc tính | Giá trị |
| --- | --- |
| Function name | agripulse-int-notification-worker |
| Runtime | Python 3.12 |
| Memory | 256 MB |
| Timeout | 30 giây |
| Handler | aws_store.lambda_handler |
| Event source | Amazon SQS |
| Batch size | 1 |
| Maximum concurrency | 2 |
| Partial batch failure | Enabled |

Việc giới hạn concurrency giúp kiểm soát số lượt xử lý đồng thời và giảm nguy cơ vượt quá khả năng gửi email của hệ thống.

#### Environment Variables

| Biến | Vai trò |
| --- | --- |
| NOTIFICATIONS_TABLE | Bảng quản lý đăng ký và trạng thái gửi |
| SOURCE_TABLE | Dữ liệu nguồn của TV1 |
| INSIGHTS_TABLE | Kết quả phân tích của TV2 |
| SES_FROM | Địa chỉ email gửi |
| SEND_MODE | Chế độ thực thi thông báo |

#### Chế độ gửi email

| Chế độ | Mục đích |
| --- | --- |
| dry-run | Kiểm tra logic xử lý, không gọi SES và không tạo bản ghi gửi |
| test | Gửi email thử nghiệm từ dữ liệu fixture trong DEV |
| live | Gửi email dựa trên dữ liệu tích hợp INT |

Lưu ý rằng dry-run vẫn có thể tiêu thụ tin nhắn từ SQS khi polling được kích hoạt. Vì vậy, cần sử dụng queue kiểm thử riêng trong quá trình nghiệm thu.

![CloudWatch Logs chạy dry-run của NotificationWorker](/images/5-Workshop/5.6-Notification/dry-run-cloudwatch-logs.png "CloudWatch Logs chạy dry-run của NotificationWorker (Hình 5.25a)")

![Bản ghi đăng ký trong bảng Notifications](/images/5-Workshop/5.6-Notification/notifications-subscription-item.png "Bản ghi đăng ký trong bảng Notifications (Hình 5.25b)")

### 5.6.6. Lưu trữ đăng ký và trạng thái gửi

Amazon DynamoDB được sử dụng để quản lý người đăng ký nhận thông báo và lưu trạng thái xử lý của từng sự kiện.

#### Cấu hình bảng Notifications

| Thuộc tính | Giá trị |
| --- | --- |
| Partition Key | PK - String |
| Sort Key | SK - String |
| Capacity mode | On-demand |
| TTL attribute | ttl |

#### Thiết kế khóa

| Loại dữ liệu | Partition Key | Sort Key |
| --- | --- | --- |
| Subscription | REGION#regionId | SUB#id |
| Delivery record | EVENT#eventId | DELIVERY#subscriptionId |

Bản ghi Subscription xác định người nhận, khu vực đăng ký và điều kiện cảnh báo.

Ví dụ minh họa một đăng ký cảnh báo giá:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "SUB#example-001",
  "email": "farmer@example.com",
  "active": true,
  "consent": true,
  "priceSeriesId": "example-series",
  "priceDirection": "ABOVE",
  "priceThresholdVndPerKg": 100000
}
```

Đây là dữ liệu minh họa. priceSeriesId, email và ngưỡng giá phải được thay thế bằng giá trị đăng ký thực tế.

Worker chỉ xử lý đăng ký khi người dùng đang hoạt động và đã đồng ý nhận thông báo.

### 5.6.7. Xử lý các sự kiện thông báo

NotificationWorker hỗ trợ ba loại sự kiện được phát từ TV2.

#### Daily Digest

Bản tin tổng hợp theo khu vực, được tạo theo lịch 06:30 hằng ngày của phân hệ Analytics.

Nội dung email bao gồm:

* Thông tin giá cà phê mới nhất.
* Nhiệt độ được ghi nhận.
* Khuyến nghị phù hợp đã được phê duyệt.
* Thời hạn hiệu lực của bản tin và nhắc nhở kiểm tra điều kiện thực tế tại vườn.

#### Price Change

Worker kiểm tra hai phiên giá hợp lệ gần nhất từ SourceData, sau đó đối chiếu với ngưỡng do người dùng đăng ký.

Thông báo chỉ được gửi khi giá thực sự đi qua ngưỡng:

* ABOVE: Giá trước nhỏ hơn ngưỡng, giá hiện tại đạt hoặc vượt ngưỡng.
* BELOW: Giá trước lớn hơn ngưỡng, giá hiện tại đạt hoặc giảm xuống dưới ngưỡng.

Ví dụ: nếu ngưỡng minh họa là 100.000 VND/kg (số liệu giả định để minh họa logic vượt ngưỡng, không phải giá cà phê thực tế), cảnh báo ABOVE chỉ kích hoạt khi giá chuyển từ dưới 100.000 VND/kg lên từ 100.000 VND/kg trở lên.

#### Correction

Sự kiện CORRECTION được sử dụng để cập nhật hoặc đính chính bản tin đã phát trước đó.

Worker kiểm tra:

* Sự kiện còn thời hạn sử dụng.
* Phiên bản phân tích phù hợp.
* supersedesEventId xác định bản tin cần đính chính.
* Nội dung đính chính hợp lệ.

Trong trường hợp dữ liệu chuyển sang CONFLICT hoặc UNAVAILABLE, worker có thể gửi thông báo thu hồi khuyến nghị cũ nếu bản tin gốc đáp ứng các điều kiện xác minh trong Outbox.

### 5.6.8. Kiểm tra độ mới của dữ liệu

Trước khi gửi bản tin, NotificationWorker kiểm tra lại dữ liệu thay vì sử dụng trực tiếp toàn bộ nội dung trong tin nhắn SQS.

| Điều kiện | Yêu cầu |
| --- | --- |
| Event expiration | Sự kiện chưa hết hạn |
| Insight version | Khớp phiên bản RegionalInsights mới nhất |
| Current Weather | Đáp ứng giới hạn độ mới 60 phút |
| Forecast Weather | Lần lấy thành công gần nhất không quá 4 giờ và dự báo còn hiệu lực |
| Subscription | Đang hoạt động và có sự đồng ý |
| Fixture | Phù hợp với chế độ gửi |
| Price Change | Khớp hai phiên giá hợp lệ mới nhất |

Quá trình kiểm tra được thực hiện lại trước khi gửi nhằm hạn chế việc sử dụng dữ liệu đã thay đổi trong thời gian sự kiện chờ xử lý.

Đối với bản tin đính chính trong trường hợp dữ liệu mất độ tin cậy, hệ thống áp dụng điều kiện riêng để có thể gửi cảnh báo thu hồi nội dung trước đó.

### 5.6.9. Cấu hình Amazon SES

Amazon Simple Email Service (SES) được sử dụng để gửi email đến người nhận đã đăng ký.

#### Bước 1. Xác minh email gửi

1. Mở Amazon SES Console tại Region Singapore.
2. Chọn Verified identities.
3. Chọn Create identity.
4. Chọn xác minh địa chỉ email hoặc tên miền.
5. Hoàn thành quá trình xác minh.

Trong môi trường SES Sandbox, sử dụng địa chỉ nhận đã được xác minh hoặc Amazon SES Mailbox Simulator để kiểm thử.

#### Bước 2. Kiểm thử bằng Mailbox Simulator

Amazon SES Mailbox Simulator cung cấp địa chỉ kiểm thử thành công:

```text
success@simulator.amazonses.com
```

Cấu hình môi trường DEV với các tham số:

```text
Environment=dev
Phase=worker
UseFixtures=true
EnablePolling=true
SendMode=test
SesFrom=<Verified sender email>
SesIdentity=<Verified SES identity>
```

Sau khi triển khai, chạy kịch bản kiểm thử tương ứng bằng scripts/lab.py.

#### Bước 3. Kích hoạt INT Live Mode

Sau khi hoàn thành kiểm thử và xác nhận người nhận đồng ý nhận email, cập nhật stack INT với:

```text
Environment=int
Phase=worker
UseFixtures=false
EnablePolling=true
SendMode=live
```

Đồng thời giữ nguyên các tham số SourceTableName, InsightsName và cung cấp SesFrom, SesIdentity đã xác minh.

Việc kích hoạt Live Mode cần thực hiện sau khi kiểm tra các tin nhắn đang tồn đọng trong queue để tránh gửi các sự kiện kiểm thử hoặc sự kiện lỗi thời.

![Verified Identity trên Amazon SES](/images/5-Workshop/5.6-Notification/ses-verified-identities.png "Verified Identity trên Amazon SES (Hình 5.26)")

### 5.6.10. Idempotency và xử lý lỗi gửi

Amazon SQS Standard có thể giao lại cùng một tin nhắn. Vì vậy, NotificationWorker sử dụng bản ghi Delivery trong DynamoDB để kiểm soát việc gửi trùng.

Khóa bản ghi được xác định từ:

```text
PK = EVENT#eventId
SK = DELIVERY#subscriptionId
```

Mỗi sự kiện được quản lý theo từng đăng ký nhận thông báo.

#### Conditional Write

Hệ thống sử dụng điều kiện ghi DynamoDB để chỉ cho phép tạo lượt gửi nếu bản ghi chưa tồn tại hoặc đang ở trạng thái RETRYABLE.

```python
ConditionExpression = (
    "attribute_not_exists(PK) OR #state = :retryable"
)
```

Điều kiện trên tương ứng với logic claim() trong aws_store.py.

#### Trạng thái gửi

<!-- TODO: Thêm sơ đồ các trạng thái chính trong quá trình gửi thông báo (Hình 5.27) tại đây -->

| Trạng thái | Ý nghĩa |
| --- | --- |
| SENDING | Đang thực hiện gửi |
| SENT | SES đã chấp nhận yêu cầu gửi |
| RETRYABLE | Lỗi có thể thực hiện lại |
| FAILED | Yêu cầu gửi bị từ chối dứt khoát |
| UNKNOWN | Chưa xác định được kết quả gửi |
| SKIPPED | Không còn đáp ứng điều kiện gửi |

Trong trường hợp timeout hoặc lỗi không xác định, worker không tự động gửi lại ngay lập tức. Cách tiếp cận này hạn chế gửi trùng khi SES có thể đã chấp nhận yêu cầu nhưng hệ thống chưa ghi nhận được kết quả.

Bản ghi Delivery được giữ lại đến 30 ngày sau thời điểm sự kiện hết hạn thông qua TTL.

### 5.6.11. Giám sát và khôi phục lỗi

Phân hệ sử dụng Amazon CloudWatch để theo dõi trạng thái xử lý tin nhắn và gửi email.

#### CloudWatch Monitoring

| Alarm | Điều kiện cảnh báo |
| --- | --- |
| Worker DLQ Alarm | Có tin nhắn trong Dead-letter Queue |
| Queue Age Alarm | Tin nhắn tồn đọng quá 300 giây trong 2 chu kỳ đánh giá |
| Worker Error Alarm | Lambda phát sinh lỗi hoặc timeout |
| Delivery Error Alarm | Phát hiện lỗi hoặc trạng thái gửi không xác định |

CloudWatch Logs được lưu trong 7 ngày.

Khi thiết lập tham số OpsEmail, SAM template tạo Amazon SNS Topic để chuyển tiếp cảnh báo vận hành đến email của người quản trị.

#### Cơ chế xử lý lỗi

* Lỗi tạm thời: Worker trả về trạng thái xử lý thất bại để SQS giao lại tin nhắn.
* Lỗi dữ liệu hoặc schema: Tin nhắn được chuyển đến DLQ sau khi đạt giới hạn retry.
* Lỗi gửi không xác định: Giữ trạng thái để người vận hành thực hiện đối soát.
* Sự kiện hết hạn: Bỏ qua, không thực hiện gửi.
* DLQ Redrive: Thực hiện sau khi xác định nguyên nhân và khắc phục lỗi.

### 5.6.12. Kiểm thử và xác thực

Repository cung cấp script kiểm thử các kịch bản gửi thông báo trong môi trường DEV.

Kiểm thử cảnh báo giá và sự kiện trùng:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case price --repeat 2
```

Kiểm thử bản tin hằng ngày:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case digest
```

Kiểm thử bản tin đính chính:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case correction
```

Kiểm thử Dead-letter Queue:

```powershell
python scripts/lab.py `
  --profile $agriProfile `
  smoke --case dlq
```

Kịch bản DLQ có thể cần khoảng 15 phút hoặc lâu hơn do Visibility Timeout và chu kỳ giao lại tin nhắn.

Các lệnh trên được sử dụng trong môi trường DEV. Không đưa dữ liệu fixture vào queue INT đang vận hành.

#### Kịch bản kiểm thử

| Test case | Kết quả mong đợi |
| --- | --- |
| TC-TV4-01 | NotificationWorker tiếp nhận sự kiện từ SQS |
| TC-TV4-02 | Gửi bản tin đến đăng ký phù hợp |
| TC-TV4-03 | Cảnh báo khi giá vượt qua ngưỡng |
| TC-TV4-04 | Không gửi khi giá vẫn ở cùng phía của ngưỡng |
| TC-TV4-05 | Hạn chế gửi trùng khi nhận cùng eventId |
| TC-TV4-06 | Không gửi sự kiện đã hết hạn |
| TC-TV4-07 | Không gửi cho đăng ký chưa có sự đồng ý |
| TC-TV4-08 | Gửi bản tin đính chính hợp lệ |
| TC-TV4-09 | Tin nhắn lỗi được chuyển đến DLQ |
| TC-TV4-10 | SES chấp nhận yêu cầu gửi và trả về Message ID |

Lưu ý: Trạng thái SENT và sesMessageId chỉ xác nhận SES đã chấp nhận yêu cầu gửi. Để chứng minh email đã đến người nhận, cần kiểm tra hộp thư thực tế.
