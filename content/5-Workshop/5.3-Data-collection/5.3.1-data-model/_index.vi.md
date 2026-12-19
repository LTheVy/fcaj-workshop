---
title : "Mô hình dữ liệu SourceData và chuẩn hóa"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

#### Mục tiêu

Nắm rõ nguồn dữ liệu đầu vào, cấu trúc khóa Single-Table (`PK`/`SK`) của bảng DynamoDB `SourceData` và các quy tắc bảo vệ dữ liệu trước khi chạy thử nghiệm cục bộ và triển khai lên AWS.

#### 1. Đối chiếu nguồn dữ liệu và danh mục khu vực

Mở tệp `D:\AWS\AgriPulse-team\tv1-data-collection\data-collection\src\config\regions.json` để xem 5 khu vực Tây Nguyên được cấu hình sẵn (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`). Mỗi lần chạy, collector gọi 4 nhóm nguồn:

+ **Open-Meteo Forecast API:** Thời tiết hiện tại (nhiệt độ °C, độ ẩm %, lượng mưa mm, tốc độ gió km/h, `weatherCode`) và dự báo 7 ngày theo giờ/ngày (`gfs_seamless`).
+ **Open-Meteo Historical API (ERA5):** Dữ liệu tái phân tích theo ngày gồm nhiệt độ, lượng mưa và lượng bốc thoát hơi tham chiếu (`et0Mm`).
+ **Open-Meteo Previous Runs API:** Ghép dự báo quá khứ ở các mốc `24`, `48`, `72` giờ với dữ liệu ERA5 để đánh giá sai số dự báo.
+ **Chocaphe.vn / CSV dự phòng:** Giá cà phê Robusta nội địa (`VND/kg`) theo ngày giao dịch `Asia/Ho_Chi_Minh` tại 4 tỉnh (`dak-lak`, `dak-nong`, `gia-lai`, `lam-dong`).

#### 2. Cấu trúc khóa bảng DynamoDB `agripulse-int-source-data`

Template `data-collection/template.yaml` tạo bảng DynamoDB theo mô hình **Single-Table Design**, chế độ **On-demand (`PAY_PER_REQUEST`)**, bật **TTL** trên thuộc tính `expiresAt` (giữ `SNAPSHOT#` 30 ngày) và bật **DynamoDB Streams (`NEW_IMAGE`)**.

| Loại dữ liệu (`dataType`) | Partition Key (`PK`) | Sort Key (`SK`) |
|---|---|---|
| Giá cà phê (`PRICE`) | `PRICE#<marketRegionId>#<seriesId>` | `DATE#YYYY-MM-DD` |
| Thời tiết hiện tại (`CURRENT`) | `WEATHER#<weatherRegionId>#CURRENT` | `LATEST` |
| Dự báo 7 ngày (`FORECAST`) | `WEATHER#<weatherRegionId>#FORECAST` | `LATEST` |
| Lịch sử ERA5 (`REANALYSIS`) | `WEATHER#<weatherRegionId>#REANALYSIS` | `DATE#YYYY-MM-DD` |
| Đối chiếu dự báo (`VERIFICATION`) | `VERIFY#<weatherRegionId>#<model>#<leadHours>` | `DATE#YYYY-MM-DD` |
| Sức khỏe nguồn | `PK` của `CURRENT` / `FORECAST` / `PRICE` | `HEALTH` |
| Bản lưu lịch sử | `PK` của `CURRENT` / `FORECAST` | `SNAPSHOT#<id>` |

**Kết quả mong đợi (sau khi triển khai ở Bước 5.3.3):** Trên [DynamoDB Console](https://ap-southeast-1.console.aws.amazon.com/dynamodbv2/home?region=ap-southeast-1#tables) → chọn bảng `agripulse-int-source-data` → tab **Settings**, bạn sẽ thấy `PK (String)`, `SK (String)`, Capacity mode **On-demand** và trạng thái **Active**.

![SourceData Schema Overview](/images/5-Workshop/5.3-Data-collection/dynamodb-source-schema.png)

#### 3. Kiểm tra luồng thay đổi DynamoDB Streams và quy tắc ghi

Trong `src/services/dynamodb.py` và `src/utils/validation.py`, mọi bản ghi trước khi ghi vào DynamoDB phải đạt các điều kiện:

1. **Kiểm tra schema & chặn fixture:** Bắt buộc `schemaVersion = 1`, `isFixture` kiểu Boolean (`allow_fixtures=False` trên AWS Lambda) và timestamp `fetchedAt` chuẩn UTC ISO 8601.
2. **Chống ghi trùng & bảo vệ dữ liệu mới:** Chỉ cập nhật `LATEST`/`DATE#` khi giá trị thay đổi có ý nghĩa (`WRITTEN`), bỏ qua nếu giống hệt (`UNCHANGED`) và từ chối ghi đè nếu dữ liệu mới đến có mốc thời gian cũ hơn bản đang lưu (`STALE` / `INVALID_REPLACEMENT`).
3. **Giữ bản hợp lệ khi nguồn lỗi:** Nếu API nguồn lỗi, `LATEST` vẫn giữ nguyên; chỉ bản ghi `HEALTH` cập nhật `lastAttemptAt` và thông tin lỗi.
4. **Phát sự kiện cho TV2 qua Stream:** Trong tab **Exports and streams**, **DynamoDB stream details** có **Stream status: On** với **View type: New image** (các bản ghi `HEALTH` và `SNAPSHOT#` sẽ được `FilterCriteria` của TV2 lọc bỏ).

![DynamoDB Stream Enabled](/images/5-Workshop/5.3-Data-collection/source-stream-enabled.png)

Ở bước tiếp theo, bạn sẽ chạy thử các collector trên máy cục bộ và xác nhận toàn bộ kiểm thử với Moto.
