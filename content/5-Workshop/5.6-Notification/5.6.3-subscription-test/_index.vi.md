---
title : "Tạo thuê bao, kiểm thử chống gửi trùng và gửi email thật"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.6.3 </b> "
---

#### Mục tiêu

Nắm cấu trúc bản ghi thuê bao (`SUB#`) trong bảng `Notifications`, kiểm chứng cơ chế chống gửi trùng (`--repeat 2`) trên stack DEV cô lập `agripulse-dev-tv4` với SES Mailbox Simulator, và biết cách chuyển stack INT sang `SendMode=live`.

#### 1. Cấu trúc bản ghi thuê bao trong bảng `Notifications`

Mỗi thuê bao được quản trị viên tạo qua CLI/Console IAM (`PK = REGION#<weatherRegionId>`, `SK = SUB#<id>`), bắt buộc có `active = true`, `consent = true`, cùng cấu hình ngưỡng giá (`priceSeriesId`, `priceDirection` là `ABOVE`/`BELOW`, `priceThresholdVndPerKg` dạng số `N`). Khi tạo bằng PowerShell 5.1, ghi JSON một dòng ra tệp `subscription.json` rồi truyền `file://`:

```powershell
$NotifTable = Get-StackOutput agripulse-int-notification NotificationsName

'{"PK":{"S":"REGION#dl-bmt"},"SK":{"S":"SUB#demo-user"},"email":{"S":"recipient@example.com"},"active":{"BOOL":true},"consent":{"BOOL":true},"isTestRecipient":{"BOOL":false},"priceSeriesId":{"S":"robusta-domestic"},"priceDirection":{"S":"ABOVE"},"priceThresholdVndPerKg":{"N":"100000"}}' | Out-File -Encoding ascii subscription.json

aws dynamodb put-item `
  --table-name $NotifTable `
  --item file://subscription.json `
  --region ap-southeast-1 `
  --profile agripulse
```

#### 2. Kiểm thử chống gửi trùng trên stack DEV (`agripulse-dev-tv4`)

{{% notice note %}}
Script `scripts/lab.py smoke` **chỉ chạy trên stack DEV `agripulse-dev-tv4`** (với `UseFixtures=true` và `SendMode=test` hoặc `dry-run`); nếu trỏ vào INT, `lab.py` sẽ chủ động từ chối để bảo vệ dữ liệu thật.
{{% /notice %}}

1. Triển khai stack DEV cô lập `agripulse-dev-tv4` ở chế độ `SendMode=test` (thay `sender@example.com` bằng email đã xác minh ở Bước 5.6.1):

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile agripulse `
  --stack-name agripulse-dev-tv4 `
  --parameter-overrides `
    Environment=dev `
    Phase=worker `
    UseFixtures=true `
    EnablePolling=true `
    SendMode=test `
    SesFrom=sender@example.com `
    SesIdentity=sender@example.com
```

2. Gửi 2 SQS message trùng `eventId` tới mailbox simulator (và lần lượt thử thêm `digest`, `correction`):

```powershell
python scripts/lab.py --profile agripulse smoke --case price --repeat 2 --recipient success@simulator.amazonses.com
# Chờ worker xử lý xong trước khi chạy tiếp digest và correction:
python scripts/lab.py --profile agripulse smoke --case digest --recipient success@simulator.amazonses.com
python scripts/lab.py --profile agripulse smoke --case correction --recipient success@simulator.amazonses.com
```

3. Mở [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) và chọn bảng Notifications của DEV (`agripulse-dev-tv4-Notifications-...`):
   + Lọc `SK Begins with SUB#` để kiểm tra các thuê bao thử (`SUB#smoke` với `isTestRecipient = true`).

![DEV Notifications Subscription Items](/images/5-Workshop/5.6-Notification/notifications-subscription-item.png)

   + Lọc `SK Begins with DELIVERY#`: dù `--repeat 2` gửi 2 message giống hệt nhau, conditional write (`attribute_not_exists(PK) OR #state = :retryable`) đảm bảo chỉ có **1 dòng** `EVENT#<eventId>` / `DELIVERY#smoke` trạng thái **`SENT`** kèm `sesMessageId`.

![DEV Delivery Dedup SENT Items](/images/5-Workshop/5.6-Notification/smoke-dedup-sent.png)

#### 3. Chuyển INT sang `SendMode=live` khi nhóm nghiệm thu

Chỉ bật `SendMode=live` trên `agripulse-int-notification` sau khi nhóm đã duyệt danh sách thuê bao thật (`isTestRecipient = false`, đã xác minh trong SES Sandbox) và thống nhất xử lý các message đang chờ:

```powershell
sam deploy `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --region ap-southeast-1 `
  --profile agripulse `
  --stack-name agripulse-int-notification `
  --parameter-overrides `
    Environment=int `
    Phase=worker `
    UseFixtures=false `
    EnablePolling=true `
    SendMode=live `
    SourceTableName=$SourceTableName `
    InsightsName=$InsightsTable `
    SesFrom=sender@example.com `
    SesIdentity=sender@example.com
```

{{% notice info %}}
**Nội dung email thực tế do `NotificationWorker` tạo (`src/worker.py`):**
+ **Tiêu đề (Subject):** Nêu rõ tên khu vực và loại sự kiện (`Bản tin sáng`, `Cập nhật khẩn / Đính chính`, hoặc `Cảnh báo giá cà phê`).
+ **Thân thư (Body text):** Hàm `briefing_text` chỉ đưa vào các số liệu đã qua kiểm định như `"Giá cà phê phiên <ngày> ghi nhận <giá> VND/kg."`, nhiệt độ hiện tại (khi còn độ mới), cùng danh sách lời khuyên có `reviewStatus = APPROVED` (bỏ qua mọi khuyến nghị chưa duyệt hoặc khi dữ liệu thời tiết quá hạn).
{{% /notice %}}
