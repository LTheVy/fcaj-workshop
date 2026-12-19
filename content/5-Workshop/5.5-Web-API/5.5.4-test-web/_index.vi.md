---
title : "Kiểm thử HTTP API và giao diện Web công khai"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.5.4 </b> "
---

#### Mục tiêu

Kiểm chứng các endpoint công khai của API Gateway (HTTP `200`, `404`, header `Cache-Control: no-store`) và kiểm tra đầy đủ giao diện AgriPulse trên CloudFront với dữ liệu thực từ TV1 và TV2.

#### 1. Kiểm thử HTTP API bằng PowerShell

Chạy lần lượt các yêu cầu `GET` tới `$ApiUrl`:

```powershell
# 1. Lấy bản tin Buôn Ma Thuột (kỳ vọng 200 và Cache-Control: no-store)
$res = Invoke-WebRequest -Uri "$ApiUrl/regions/dl-bmt/briefing" -UseBasicParsing
$res.StatusCode
$res.Headers["Cache-Control"]
$res.Content

# 2. Lấy riêng dữ liệu giá và thời tiết
Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/price"
Invoke-RestMethod -Uri "$ApiUrl/regions/gl-pl/weather"

# 3. Kiểm tra vùng không tồn tại (kỳ vọng HTTP 404)
try { Invoke-WebRequest -Uri "$ApiUrl/regions/unknown-region/briefing" -UseBasicParsing } catch { $_.Exception.Response.StatusCode.value__ }
```

**Kết quả mong đợi:** Yêu cầu hợp lệ trả `StatusCode: 200`, header `Cache-Control: no-store` và JSON có `"isFixture": false`; vùng `unknown-region` trả `HTTP 404 Not Found`.

![API Curl Test](/images/5-Workshop/5.5-Web-API/api-curl-test.png)

#### 2. Kiểm tra giao diện Web qua CloudFront (`$WebUrl`)

Mở URL `$WebUrl` trên trình duyệt (chạy `Write-Output $WebUrl` để lấy đường dẫn HTTPS):

1. Ở góc trên bên phải mục **Điểm thời tiết**, chọn lần lượt 5 trạm (`Buôn Ma Thuột`, `Buôn Hồ`, `Gia Nghĩa`, `Di Linh`, `Pleiku`).
**Kết quả mong đợi:** Phần đầu hiển thị trạng thái `FRESH`, giá cà phê (`70800 VND/kg`), biến động phiên, `SMA7`, thời tiết hiện tại và dự báo theo giờ. Các chỉ số chưa đủ mẫu (như `SMA30` khi chưa đủ 30 phiên) hiển thị đúng **`Chưa có dữ liệu`** thay vì điền số `0`.

![AgriPulse Web UI Top](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png)

2. Cuộn xuống phần giữa trang để kiểm tra **Khung thời tiết canh tác**, **Lời khuyên** và nút **Xác nhận đang mưa** (nút này chỉ lưu trạng thái cục bộ trong `localStorage` của trình duyệt hiện tại).

![AgriPulse Web UI Middle](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png)

3. Cuộn xuống cuối trang để kiểm tra **Cân bằng nước 7/14 ngày** (`ET₀`, lượng mưa, chênh lệch) và **Đánh giá dự báo lịch sử** tại 3 mốc `Lead 24 giờ`, `Lead 48 giờ`, `Lead 72 giờ` (`Accuracy`, `Recall`, `MAE nhiệt độ`, `MAE mưa`).

![AgriPulse Web UI Bottom](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-3.png)

Hệ thống Web & API của TV3 đã hoạt động ổn định với dữ liệu thực từ TV1 và TV2. Ở phần tiếp theo, bạn sẽ cấu hình Amazon SES và nâng cấp stack của TV4 lên `Phase=worker`.
