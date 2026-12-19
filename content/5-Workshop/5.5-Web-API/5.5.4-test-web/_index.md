---
title : "Verify HTTP API Endpoints and Public Web UI"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.5.4 </b> "
---

#### Objective

Verify public API Gateway responses (HTTP `200`, `404`, and `Cache-Control: no-store`) and inspect the live AgriPulse dashboard served through CloudFront on top of TV1 and TV2 data.

#### 1. Test HTTP API Endpoints in PowerShell

Execute `GET` requests against `$ApiUrl`:

```powershell
# 1. Fetch Buôn Ma Thuột briefing (expect 200 and Cache-Control: no-store)
$res = Invoke-WebRequest -Uri "$ApiUrl/regions/dl-bmt/briefing" -UseBasicParsing
$res.StatusCode
$res.Headers["Cache-Control"]
$res.Content

# 2. Fetch price and weather endpoints separately
Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/price"
Invoke-RestMethod -Uri "$ApiUrl/regions/gl-pl/weather"

# 3. Verify unknown region returns HTTP 404
try { Invoke-WebRequest -Uri "$ApiUrl/regions/unknown-region/briefing" -UseBasicParsing } catch { $_.Exception.Response.StatusCode.value__ }
```

**Expected result:** Valid requests return `StatusCode: 200`, `Cache-Control: no-store`, and JSON with `"isFixture": false`; `unknown-region` returns `HTTP 404 Not Found`.

![API Curl Test](/images/5-Workshop/5.5-Web-API/api-curl-test.png)

#### 2. Inspect the Public Web UI via CloudFront (`$WebUrl`)

Open `$WebUrl` in your browser (run `Write-Output $WebUrl` to print the HTTPS URL):

1. Use the top-right **Điểm thời tiết** selector to switch across all 5 stations (`Buôn Ma Thuột`, `Buôn Hồ`, `Gia Nghĩa`, `Di Linh`, `Pleiku`).
**Expected result:** The top section displays `FRESH` status, coffee price (`70800 VND/kg`), session delta, `SMA7`, current weather, and hourly forecasts. Metrics without enough samples (such as `SMA30` when < 30 sessions exist) explicitly display **`Chưa có dữ liệu`** rather than defaulting to `0`.

![AgriPulse Web UI Top](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png)

2. Scroll to the middle section to verify **Khung thời tiết canh tác** (dry windows), **Lời khuyên** (advice), and the local **Xác nhận đang mưa** toggle (stored only in the browser's `localStorage`).

![AgriPulse Web UI Middle](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png)

3. Scroll to the bottom section to verify **Cân bằng nước 7/14 ngày** (`ET₀`, rain, net difference) and **Đánh giá dự báo lịch sử** (`Lead 24 giờ`, `Lead 48 giờ`, `Lead 72 giờ` Accuracy, Recall, Temperature MAE, and Rain MAE).

![AgriPulse Web UI Bottom](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png)

TV3's Web and HTTP API are now live on top of TV1 and TV2 data. Next, you will configure Amazon SES and upgrade TV4's stack to `Phase=worker`.
