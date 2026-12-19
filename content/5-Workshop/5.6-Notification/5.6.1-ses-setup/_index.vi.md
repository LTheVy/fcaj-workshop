---
title : "Cấu hình Amazon SES Sandbox và chạy Preflight"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.6.1 </b> "
---

#### Mục tiêu

Xác minh địa chỉ email gửi/nhận trong **Amazon SES Sandbox** tại Singapore (`ap-southeast-1`), chạy kiểm thử đơn vị của TV4 và kiểm tra hạn mức gửi (`SendQuota`) bằng lệnh `lab.py preflight`.

#### 1. Xác minh danh tính gửi và nhận trong Amazon SES (`ap-southeast-1`)

Do tài khoản AWS mặc định chạy ở chế độ **SES Sandbox**, cả địa chỉ gửi (`SesFrom`) lẫn mọi hộp thư nhận thật đều phải được xác minh trước khi gửi (ngoại trừ bài thử mô phỏng tới `success@simulator.amazonses.com`):

1. Mở [Amazon SES Console (Singapore) → Identities](https://ap-southeast-1.console.aws.amazon.com/ses/home?region=ap-southeast-1#/identities).
2. Nhấn **Create identity** → chọn **Email address** → nhập địa chỉ email gửi (ví dụ `sender@example.com`) → nhấn **Create identity**.
3. Mở hộp thư của địa chỉ đó và bấm vào liên kết xác minh từ AWS.
4. Lặp lại cho địa chỉ email nhận thử nghiệm nếu khác địa chỉ gửi.

**Kết quả mong đợi:** Trong danh sách **Identities**, email đã xác minh hiển thị **Identity status: Verified**.

![SES Verified Identities](/images/5-Workshop/5.6-Notification/ses-verified-identities.png)

#### 2. Tạo môi trường ảo, chạy Unit Test và lệnh `preflight`

1. Di chuyển vào `notification/`, tạo môi trường ảo Python 3.12 (kèm `botocore[crt]` nếu đăng nhập bằng `aws login`) và chạy bộ kiểm thử `unittest`:

```powershell
cd D:\AWS\AgriPulse-team\tv4-notification\notification
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pip install "botocore[crt]"

$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
```

**Kết quả mong đợi:** Toàn bộ **28** bài kiểm thử của TV4 báo `OK`.

2. Chạy lệnh `preflight` (chỉ đọc cấu hình STS và SESv2, không sửa tài nguyên AWS):

```powershell
python scripts/lab.py --profile agripulse preflight
```

**Kết quả mong đợi:** Terminal trả về JSON xác nhận `"region": "ap-southeast-1"`, `"sesSendingEnabled": true`, `"sesProductionAccess": false` (Sandbox) và thông số `sendQuota` (`Max24HourSend: 200.0`, `MaxSendRate: 1.0`).

![Lab Preflight Output](/images/5-Workshop/5.6-Notification/lab-preflight-output.png)

{{% notice warning %}}
**Khắc phục sự cố:** Nếu `lab.py preflight` báo `MissingDependencyException: ... botocore[crt]`, chạy `python -m pip install "botocore[crt]"` ngay trong `.venv` của `notification/` rồi chạy lại lệnh.
{{% /notice %}}
