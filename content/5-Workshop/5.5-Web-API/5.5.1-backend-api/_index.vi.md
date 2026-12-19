---
title : "Thiết kế Backend API, Freshness và kiểm thử cục bộ"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

#### Mục tiêu

Hiểu thiết kế 3 endpoint công khai, cơ chế kiểm tra độ mới dữ liệu (`freshness.py`), và xác nhận cả Backend Python (`unittest`) lẫn Frontend React/Vite (`npm run lint`, `npm run build`) đều đạt chuẩn trước khi triển khai lên AWS.

#### 1. Các tuyến API công khai và mã trạng thái HTTP

Hàm `backend/src/handlers/api_handler.py` tiếp nhận route dạng `GET /regions/{id}/{resource}`:

| Endpoint | Nội dung trả về |
|---|---|
| `GET /regions/{id}/briefing` | Toàn bộ bản tin vùng (giá, thời tiết, khung thời tiết, cân bằng nước, kiểm định, khuyến nghị) |
| `GET /regions/{id}/price` | Giá mới nhất, chênh lệch, `SMA7`, `SMA30` và mốc thời gian |
| `GET /regions/{id}/weather` | Thời tiết hiện tại, dự báo theo giờ, `weatherWindows`, `verification`, `waterBalance` |

Quy ước mã trạng thái HTTP:

+ **`200 OK`:** Bản tin hợp lệ hoặc quá hạn nhưng vẫn còn dữ liệu hiển thị (`STALE` / `UNAVAILABLE`). Mọi response đều gắn `Cache-Control: no-store`.
+ **`404 Not Found`:** Sai đường dẫn hoặc `regionId` không tồn tại.
+ **`405 Method Not Allowed`:** Phương thức khác `GET`.
+ **`503 Service Unavailable`:** Chưa có bản ghi khả dụng.

#### 2. Chế độ Repository và ánh xạ khu vực

Trong `backend/src/repositories/dynamodb_repository.py`, `REGION_DEFINITIONS` hỗ trợ đầy đủ 5 điểm thời tiết (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`) và giữ tương thích ngược với 4 mã tỉnh (`dak-lak`, `dak-nong`, `lam-dong`, `gia-lai`). Khi `REPOSITORY_MODE=dynamo`, Lambda đọc `Configuration` (`REGIONS` / `REGION#<weatherRegionId>`) và `RegionalInsights` (`REGION#<weatherRegionId>` / `BRIEFING#LATEST`), sau đó `services/freshness.py` kiểm tra lại `expiresAt`, `generatedAt` (> 60 phút → `STALE`, > 120 phút → `UNAVAILABLE`) và thời gian dữ liệu thời tiết (> 4 giờ → `STALE`, > 6 giờ → `UNAVAILABLE`).

#### 3. Chạy kiểm thử Backend Python

Di chuyển vào `web-api/`, tạo môi trường ảo Python 3.12 và chạy `unittest`:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
python -m unittest discover -s backend/tests -p "test_*.py" -v
```

**Kết quả mong đợi:** Toàn bộ **12** test case (bao gồm `test_api_handler.py`, `test_dynamodb_repository.py`, `test_freshness.py`) báo `ok` (`Ran 12 tests ... OK`).

![TV3 Backend Tests](/images/5-Workshop/5.5-Web-API/tv3-backend-tests.png)

#### 4. Kiểm tra cài đặt, lint và build thử Frontend cục bộ

Chuyển sang `web-api/frontend/`, cài gói phụ thuộc và kiểm tra ESLint + Vite build:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\frontend
npm ci
npm run lint
npm run build
```

**Kết quả mong đợi:** `npm run lint` không báo lỗi và `npm run build` sinh ra thư mục `dist/` (`dist/index.html`, `dist/assets/...`).

![Frontend Local Build](/images/5-Workshop/5.5-Web-API/frontend-local-fixture.png)
