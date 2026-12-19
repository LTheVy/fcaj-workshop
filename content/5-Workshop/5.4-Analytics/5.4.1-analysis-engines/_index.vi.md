---
title : "Các động cơ phân tích, cổng tin cậy và cấu trúc BRIEFING"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.4.1 </b> "
---

#### Mục tiêu

Hiểu cơ chế tính toán của 6 động cơ phân tích, quy tắc lọc tại `Reliability Gate`, cấu trúc bản tin `BRIEFING#LATEST` và chạy kiểm thử cục bộ toàn bộ logic TV2 trước khi triển khai lên AWS.

#### 1. Tìm hiểu 6 động cơ phân tích miền (Domain Engines)

Trong `analytics/src/engines/`, TV2 triển khai 6 module xử lý độc lập, được điều phối bởi `src/services/pipeline.py`:

1. **`price_analytics.py`:** Tính giá mới nhất, biến động phiên (`deltaVndPerKg`, `deltaPct`), trung bình trượt `SMA7` và `SMA30`. Nếu số phiên hợp lệ nhỏ hơn 7 hoặc 30, hệ thống trả `null` kèm `INSUFFICIENT_SESSIONS` (không tự nội suy). Chỉ đề xuất sự kiện `PRICE_CHANGE` khi `trigger_market_date` khớp với phiên mới nhất và có ít nhất 2 phiên hợp lệ.
2. **`weather_window.py`:** Tìm các khung giờ ban ngày liên tiếp (`06:00–17:59` giờ VN, tối thiểu `3` giờ liền mạch, xác suất mưa ≤ `30%`, lượng mưa `0.0 mm`). Kiểm tra tính liên tục từng giờ (`next_dt - prev_dt == 3600s`).
3. **`water_balance.py`:** Tổng hợp cân bằng nước (`totalEt0Mm - totalRainMm`) trong cửa sổ `7` và `14` ngày lịch liên tiếp từ dữ liệu ERA5; trả về `INSUFFICIENT_DATA` nếu thiếu bất kỳ ngày nào trong chuỗi.
4. **`verification.py`:** Tính Accuracy, Recall ngày mưa (ngưỡng `1.0 mm`), MAE nhiệt độ và MAE mưa ở 3 mốc `24`, `48`, `72` giờ khi đủ tối thiểu `30` cặp hợp lệ (`VERIFICATION_MIN_SAMPLES`).
5. **`rule_engine.py`:** Đối chiếu các quy tắc đã duyệt (`reviewStatus=APPROVED`) trong bảng `Configuration` với điều kiện tháng, mưa hiện tại, mưa dự báo 24h, khung khô ráo và thiếu hụt ẩm 7 ngày.
6. **`reliability.py` (Reliability Gate):** Xác định trạng thái tổng thể của bản tin từ độ mới nguồn trong `SourceData`:
   + Thời tiết hiện tại (`CURRENT`): quá `60` phút → `STALE`, quá `120` phút → `UNAVAILABLE`.
   + Dự báo (`FORECAST`): quá `240` phút (4 giờ) → `STALE`, quá `360` phút (6 giờ) → `UNAVAILABLE`.
   + Xung đột nguồn chính/phụ → `CONFLICT`.
   + Mọi trạng thái khác `FRESH` sẽ chặn lời khuyên nhạy cảm với mưa (`sensitiveToRain`) và giới hạn `weatherWindows`.

#### 2. Tạo môi trường ảo và chạy kiểm thử cục bộ TV2

Di chuyển vào `analytics/`, tạo môi trường ảo Python 3.12 và chạy `pytest`:

```powershell
cd D:\AWS\AgriPulse-team\tv2-analytics\analytics
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pytest tests/ -v
```

**Kết quả mong đợi:** Toàn bộ **19** bài kiểm thử của TV2 báo `PASSED` (`19 passed`).

![TV2 Pytest Pass](/images/5-Workshop/5.4-Analytics/tv2-pytest-pass.png)

#### 3. Cấu trúc bản ghi `BRIEFING#LATEST` trong `RegionalInsights`

| Thuộc tính | Ý nghĩa |
|---|---|
| `PK` / `SK` | `REGION#<weatherRegionId>` / `BRIEFING#LATEST` |
| `version` | Số nguyên tăng đơn điệu mỗi lần phân tích lại |
| `status` | `FRESH` \| `STALE` \| `UNAVAILABLE` \| `CONFLICT` |
| `modelFreshness` | `KNOWN` \| `UNKNOWN` (`UNKNOWN` nếu `modelRunAt` của Open-Meteo là `null`) |
| `price`, `weather`, `weatherWindows`, `waterBalance`, `verification`, `advice` | Các khối dữ liệu đã tính và đi qua `Reliability Gate` |

Dưới đây là cấu trúc DynamoDB JSON thực tế của một bản ghi `REGION#dl-bmt` / `BRIEFING#LATEST` sau khi chạy ở Bước 5.4.3:

![Briefing JSON Structure](/images/5-Workshop/5.4-Analytics/briefing-json-structure.png)

Ở bước tiếp theo, bạn sẽ tạo hàng đợi nền tảng của TV4 (`Phase=base`) và triển khai stack `agripulse-int-analytics`.
