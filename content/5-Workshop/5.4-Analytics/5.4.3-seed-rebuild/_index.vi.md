---
title : "Nạp cấu hình vùng, quy tắc Robusta và chạy Rebuild"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.4.3 </b> "
---

#### Mục tiêu

Nạp danh mục 5 khu vực và bộ quy tắc canh tác Robusta vào bảng `Configuration`, chạy `invoke_rebuild.py` để sinh bản tin `BRIEFING#LATEST` đầu tiên, kiểm tra kết quả trên DynamoDB/CloudWatch Logs và lưu tên hai bảng bàn giao cho TV3, TV4.

#### 1. Nạp cấu hình vùng và quy tắc vào `Configuration`

Chạy script `seed_config_int.py` từ thư mục `analytics/`:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
.\.venv\Scripts\python.exe scripts/seed_config_int.py --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse
```

**Kết quả mong đợi:** Terminal in `Seeded 11 config items into agripulse-int-tv2-Configuration`. Mở [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → chọn `agripulse-int-tv2-Configuration` → nhấn **Run**, bạn sẽ thấy **11 bản ghi** gồm `REGIONS` / `REGION#<id>`, `RULESET#active` và các quy tắc `RULE#*`.

![Seed Config INT Items](/images/5-Workshop/5.4-Analytics/seed-config-int.png)

{{% notice note %}}
Chỉ các quy tắc mang `reviewStatus = "APPROVED"` mới được `AnalysisEngine` sử dụng khi tạo khuyến nghị hiển thị trên web và email. Mọi cập nhật mới trên bảng `Configuration` sẽ tự động kích hoạt `ConfigurationStreamMapping` để tính lại bản tin.
{{% /notice %}}

#### 2. Chạy lệnh Rebuild có kiểm soát (`job: "rebuild"`)

Chạy `invoke_rebuild.py` để tính toàn bộ `BRIEFING#LATEST` cho 5 khu vực dựa trên dữ liệu đã thu thập của TV1 (lệnh đặt `suppress_price_events=True` để không gửi hàng loạt email giá lịch sử lúc khởi tạo):

```powershell
.\.venv\Scripts\python.exe scripts/invoke_rebuild.py --stack-name agripulse-int-analytics --region ap-southeast-1 --profile agripulse
```

**Kết quả mong đợi:** Lệnh trả về JSON chứa danh sách 5 vùng với `outcome: "WRITTEN"` hoặc `"UNCHANGED"` và `status: "FRESH"`. Mở [CloudWatch Logs](https://ap-southeast-1.console.aws.amazon.com/cloudwatch/home?region=ap-southeast-1#logsV2:log-groups) → `/aws/lambda/agripulse-int-tv2-AnalysisEngine` → chọn log stream mới nhất để xem sự kiện JSON `"step": "region_analysis"`.

![AnalysisEngine Region Analysis Log](/images/5-Workshop/5.4-Analytics/invoke-rebuild-output.png)

#### 3. Kiểm tra `BRIEFING#LATEST` trong `RegionalInsights` (Console & CLI)

1. Mở [DynamoDB Console → Explore items](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#item-explorer) → chọn `agripulse-int-tv2-RegionalInsights` → mở **Filters**, đặt **Attribute name** = `SK`, **Condition** = `Equal to`, **Value** = `BRIEFING#LATEST` → nhấn **Run**.
**Kết quả mong đợi:** Console trả về đúng **5 bản ghi** cho `REGION#dl-bmt`, `REGION#dl-bh`, `REGION#dn-gn`, `REGION#ld-dl`, `REGION#gl-pl`.

![RegionalInsights BRIEFING#LATEST Items](/images/5-Workshop/5.4-Analytics/regional-insights-items.png)

2. Lưu tên hai bảng vào biến PowerShell và kiểm tra chi tiết JSON của bản tin Buôn Ma Thuột bằng tệp `key.json` (tránh lỗi dấu ngoặc kép trên PowerShell 5.1):

```powershell
$ConfigTable   = Get-StackOutput agripulse-int-analytics ConfigurationTableName
$InsightsTable = Get-StackOutput agripulse-int-analytics RegionalInsightsTableName

'{"PK":{"S":"REGION#dl-bmt"},"SK":{"S":"BRIEFING#LATEST"}}' | Out-File -Encoding ascii key.json
aws dynamodb get-item --table-name $InsightsTable --key file://key.json --region ap-southeast-1 --profile agripulse
```

**Kết quả mong đợi:** Terminal in toàn bộ thuộc tính JSON (`weatherRegionId`, `waterBalance`, `weatherWindows`, `verification`, `price`, `advice`, `status`) như đã minh họa ở Bước 5.4.1.
