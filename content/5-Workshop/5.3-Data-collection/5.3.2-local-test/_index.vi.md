---
title : "Chạy thử và kiểm thử cục bộ"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

#### Mục tiêu

Kiểm chứng kết nối tới các API thời tiết Open-Meteo, thử nạp CSV giá cà phê ở chế độ xem trước và chạy toàn bộ bộ kiểm thử đơn vị/tích hợp của TV1 trên máy cục bộ.

#### 1. Kích hoạt môi trường ảo và chạy thử các script thời tiết

1. Mở PowerShell, di chuyển vào `data-collection/` và kích hoạt `.venv` (nếu chưa cài `botocore[crt]`, cài bổ sung để hỗ trợ `aws login`):

```powershell
cd D:\AWS\AgriPulse-team\tv1-data-collection\data-collection
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"
```

2. Chạy lần lượt 4 script thu thập dữ liệu thời tiết:

```powershell
python -m scripts.run_current
python -m scripts.run_forecast
python -m scripts.run_historical --days 7
python -m scripts.run_verification --days 7
```

**Kết quả mong đợi:** Mỗi lệnh in thông tin của 5 khu vực (`dl-bmt`, `dl-bh`, `dn-gn`, `ld-dl`, `gl-pl`), kết thúc với `SUCCESS` và `SUMMARY: Successful: 5, Failed: 0`.

![Local Collectors Output](/images/5-Workshop/5.3-Data-collection/local-collectors-run.png)

#### 2. Thử nghiệm nhập giá cà phê từ CSV dự phòng

{{% notice note %}}
Thu thập giá tự động từ Chocaphe.vn mặc định tắt (`PRICE_COLLECTION_ENABLED=false`) cho đến khi xác nhận quyền khai thác nguồn. Để thử nghiệm an toàn không truy cập website, hãy dùng script nhập CSV mẫu.
{{% /notice %}}

1. Kiểm tra phân tích tệp CSV mẫu cục bộ:

```powershell
python -m scripts.import_price_csv
```

2. Khi cần nạp giá đã kiểm chứng lên DynamoDB trên AWS (`dev` hoặc `int`), chạy `upload_price_csv.py`. **Mặc định không có `--apply` là chế độ `DRY RUN`** (chỉ in bảng xem trước, không ghi lên AWS); khi truyền `--apply`, script dùng profile `agripulse` và yêu cầu bạn gõ chính xác `YES` để xác nhận:

```powershell
# Xem trước (Dry run - không ghi vào DynamoDB)
python -m scripts.upload_price_csv --file fixtures\price\price_import_template.csv --env int

# Ghi thật vào DynamoDB (chỉ chạy khi bảng đã tạo sau Bước 5.3.3)
# python -m scripts.upload_price_csv --file fixtures\price\price_import_template.csv --env int --apply
```

#### 3. Chạy toàn bộ Unit & Integration Test với Moto

Chạy bộ kiểm thử `pytest` (dùng Moto giả lập DynamoDB và mock phản hồi HTTP, không cần kết nối tài khoản AWS):

```powershell
python -m pytest tests/ -q
```

**Kết quả mong đợi:** Toàn bộ **206** bài kiểm thử báo `passed` trong khoảng 15–20 giây.

![Pytest Pass Output](/images/5-Workshop/5.3-Data-collection/local-pytest-pass.png)

{{% notice warning %}}
**Khắc phục sự cố:** Nếu `pytest` báo thiếu module `moto` hoặc `requests`, kiểm tra bạn đã kích hoạt đúng `.venv` (`where.exe python` phải trỏ vào `data-collection\.venv\Scripts\python.exe`) và đã chạy `python -m pip install -r requirements-dev.txt`.
{{% /notice %}}

Sau khi tất cả kiểm thử cục bộ đạt chuẩn, bạn đã sẵn sàng đóng gói và triển khai DataCollector Stack lên AWS.
