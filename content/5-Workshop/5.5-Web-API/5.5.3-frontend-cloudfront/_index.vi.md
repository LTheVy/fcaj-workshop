---
title : "Build React SPA và đồng bộ lên S3 / CloudFront OAC"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.5.3 </b> "
---

#### Mục tiêu

Build gói tĩnh React/Vite trỏ tới HTTP API thực (`VITE_API_URL`), đồng bộ lên S3 bucket riêng tư, xóa cache CloudFront khi cập nhật và xác minh cơ chế bảo vệ Bucket Policy qua Origin Access Control (OAC).

#### 1. Build gói tĩnh Frontend trỏ tới `$ApiUrl`

Trong `frontend/src/App.jsx`, nếu biến `VITE_API_URL` được thiết lập khi build, React SPA sẽ gọi trực tiếp HTTP API thay vì đọc `/fixtures/regions/...`:

```powershell
cd D:\AWS\AgriPulse-team\tv3-web-api\web-api\frontend
npm ci
$env:VITE_API_URL = $ApiUrl
npm run build
```

**Kết quả mong đợi:** Vite build thành công và xuất các tệp tĩnh mới vào `dist/`.

#### 2. Đồng bộ thư mục `dist/` lên S3 Bucket riêng tư và tạo Invalidation

1. Tải toàn bộ `dist/` lên `$BucketName`:

```powershell
aws s3 sync dist "s3://$BucketName" --delete --region ap-southeast-1 --profile agripulse
```

2. Tạo CloudFront invalidation để phân phối ngay bản build mới nhất:

```powershell
aws cloudfront create-invalidation `
  --distribution-id $DistributionId `
  --paths "/*" `
  --profile agripulse
```

3. Mở [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/buckets?region=ap-southeast-1) → chọn bucket frontend (`$BucketName`) → tab **Objects**.
**Kết quả mong đợi:** Bucket chứa `assets/`, `favicon.svg`, `fixtures/`, `icons.svg` và `index.html`.

![Frontend Objects in S3](/images/5-Workshop/5.5-Web-API/frontend-build-sync.png)

#### 3. Kiểm tra cấu hình S3 riêng tư và CloudFront OAC

1. Trong cùng trang chi tiết bucket trên S3 Console, chuyển sang tab **Permissions**.
2. Kiểm tra phần **Block public access (bucket settings)** đang bật **On** toàn bộ (`Block all public access: On`), và phần **Bucket policy** bên dưới chỉ cấp quyền `s3:GetObject` cho service principal `cloudfront.amazonaws.com` với điều kiện `AWS:SourceArn` trùng `DistributionId`.

**Kết quả mong đợi:** Truy cập trực tiếp URL S3 object sẽ bị chặn (`403 AccessDenied`), còn truy cập qua `$WebUrl` của CloudFront tải ứng dụng bình thường qua HTTPS.

![S3 Block Public Access and OAC Policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png)

{{% notice warning %}}
**Khắc phục sự cố:** Nếu mở `$WebUrl` mà giao diện vẫn hiển thị dữ liệu mẫu cũ hoặc lỗi CORS, kiểm tra lại `$env:VITE_API_URL` đã được gán đúng trước khi chạy `npm run build` (không có dấu `/` thừa ở cuối hay khoảng trắng), sau đó chạy lại `aws s3 sync` và `create-invalidation`.
{{% /notice %}}
