---
title: "Backend API và ứng dụng Web"
date: 2026-12-19
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 5.7.1. Tổng quan

Phân hệ Backend API & Web Application (TV3) chịu trách nhiệm cung cấp dữ liệu phân tích và giao diện tương tác cho người sử dụng hệ thống AgriPulse.

Phân hệ được triển khai theo kiến trúc Serverless, sử dụng Amazon API Gateway và AWS Lambda để cung cấp API, Amazon S3 để lưu trữ ứng dụng frontend, Amazon CloudFront để phân phối nội dung website thông qua HTTPS.

Các chức năng chính bao gồm:

* Hiển thị giá cà phê theo từng khu vực.
* Hiển thị thời tiết hiện tại và dự báo theo giờ.
* Cung cấp thông tin về khung thời tiết phù hợp cho canh tác.
* Hiển thị kết quả phân tích cân bằng nước 7 và 14 ngày.
* Hiển thị kết quả đánh giá chất lượng dự báo.
* Cung cấp khuyến nghị chăm sóc cà phê.
* Thể hiện trạng thái và thời hạn sử dụng của dữ liệu.

<!-- TODO: Thêm sơ đồ kiến trúc Backend API và Web Application (Hình 5.28 - draw.io) tại đây -->

Kiến trúc phân biệt hai luồng truy cập:

* Luồng tải website: Người dùng -> CloudFront -> Amazon S3.
* Luồng truy vấn dữ liệu: Trình duyệt -> API Gateway -> AWS Lambda -> DynamoDB.

CloudFront phân phối nội dung frontend, trong khi trình duyệt gọi trực tiếp HTTP API thông qua API URL được cấu hình.

### 5.7.2. Chuẩn bị phân hệ Web Application

Phân hệ TV3 sử dụng Python 3.12 cho Backend và React/Vite cho Frontend.

#### Cấu trúc thư mục

```text
web-api/
|-- backend/
|   |-- src/
|   |   |-- handlers/
|   |   |-- repositories/
|   |   |-- services/
|   |   |-- utils/
|   |-- tests/
|   |-- requirements.txt
|-- fixtures/
|-- frontend/
|   |-- public/
|   |-- src/
|   |-- package.json
|-- infrastructure/
|   |-- template.yaml
|-- README.md
```

#### Bước 1. Chuẩn bị Backend

```powershell
cd D:\AWS\project_agripulse\web-api

py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r backend/requirements.txt
```

Thực hiện kiểm thử:

```powershell
python -m unittest discover `
  -s backend/tests `
  -p "test_*.py" -v
```

#### Bước 2. Chuẩn bị Frontend

```powershell
cd frontend

npm install
npm run lint
npm run build
```

Khởi động ứng dụng cục bộ:

```powershell
npm run dev
```

Trong môi trường phát triển, frontend có thể sử dụng dữ liệu fixture để kiểm tra giao diện mà không yêu cầu kết nối đến các dịch vụ AWS.

![Kết quả kiểm thử Backend TV3](/images/5-Workshop/5.5-Web-API/tv3-backend-tests.png "Kết quả kiểm thử Backend TV3 (Hình 5.29a)")

![Kết quả build Frontend và đồng bộ S3](/images/5-Workshop/5.5-Web-API/frontend-build-sync.png "Kết quả build Frontend và đồng bộ S3 (Hình 5.29b)")

### 5.7.3. Triển khai hạ tầng ứng dụng

Phân hệ sử dụng AWS SAM để quản lý hạ tầng ứng dụng.

| Thành phần | DEV | INT |
| --- | --- | --- |
| Stack name | agripulse-dev-tv3 | agripulse-int-application |
| Repository mode | fixture | dynamo |
| Data source | Dữ liệu kiểm thử | DynamoDB của TV2 |
| Lambda | agripulse-dev-tv3-api | agripulse-int-tv3-api |

#### Bước 1. Validate và build

```powershell
cd D:\AWS\project_agripulse\web-api\infrastructure

sam validate --lint
sam build
```

#### Bước 2. Triển khai DEV

```powershell
sam deploy `
  --stack-name agripulse-dev-tv3 `
  --region ap-southeast-1 `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=dev `
    RepositoryMode=fixture
```

#### Bước 3. Triển khai INT

Sau khi TV2 đã hoàn thành triển khai bảng Configuration và RegionalInsights, thực hiện:

```powershell
sam deploy `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --resolve-s3 `
  --capabilities CAPABILITY_IAM `
  --parameter-overrides `
    Environment=int `
    RepositoryMode=dynamo `
    ConfigurationTableName=agripulse-int-tv2-Configuration `
    InsightsTableName=agripulse-int-tv2-RegionalInsights
```

#### Bước 4. Kiểm tra CloudFormation Outputs

```powershell
aws cloudformation describe-stacks `
  --stack-name agripulse-int-application `
  --region ap-southeast-1 `
  --query "Stacks[0].Outputs"
```

Các thông tin đầu ra bao gồm:

| Output | Mục đích |
| --- | --- |
| ApiUrl | Địa chỉ HTTP API |
| WebUrl | Địa chỉ website CloudFront |
| BucketName | Tên bucket lưu trữ frontend |
| DistributionId | ID CloudFront Distribution |

![Kết quả triển khai SAM stack TV3](/images/5-Workshop/5.5-Web-API/tv3-sam-deploy.png "Kết quả triển khai SAM stack TV3 (Hình 5.30a)")

![CloudFormation Outputs của Application Stack TV3](/images/5-Workshop/5.5-Web-API/tv3-stack-outputs.png "CloudFormation Outputs của Application Stack TV3 (Hình 5.30b)")

### 5.7.4. Cấu hình AWS Lambda Backend

AWS Lambda BackendApi được sử dụng để tiếp nhận yêu cầu từ API Gateway, truy vấn DynamoDB và chuẩn hóa dữ liệu trước khi trả về frontend.

#### Cấu hình Lambda

| Thuộc tính | Giá trị |
| --- | --- |
| Function name | agripulse-int-tv3-api |
| Runtime | Python 3.12 |
| Memory | 256 MB |
| Timeout | 10 giây |
| Handler | src.handlers.api_handler.lambda_handler |

#### Environment Variables

| Biến môi trường | Vai trò |
| --- | --- |
| REPOSITORY_MODE | Lựa chọn Fixture hoặc DynamoDB |
| CONFIGURATION_TABLE | Tên bảng Configuration |
| INSIGHTS_TABLE | Tên bảng RegionalInsights |

Backend được tổ chức theo Repository Pattern để tách logic truy vấn dữ liệu khỏi quá trình xử lý API (API Handler -> Repository Layer -> Fixture Repository ở DEV hoặc DynamoDB Repository ở INT).

<!-- TODO: Thêm sơ đồ cơ chế truy cập dữ liệu giữa môi trường DEV và INT (Hình 5.31) tại đây -->

Cách tiếp cận này cho phép kiểm thử Backend độc lập với các phân hệ khác trước khi chuyển sang môi trường tích hợp.

### 5.7.5. Cấu hình Amazon API Gateway

Amazon API Gateway cung cấp các HTTP endpoint để frontend truy vấn thông tin theo khu vực.

#### API Configuration

| Thuộc tính | Cấu hình |
| --- | --- |
| API type | HTTP API |
| Stage | $default |
| Integration | AWS Lambda |
| Route | GET /regions/{id}/{resource} |
| CORS allowed origin | CloudFront website domain |
| CORS methods | GET, OPTIONS |
| CORS headers | Content-Type |

HTTP API được sử dụng để cung cấp các yêu cầu truy vấn đơn giản với cấu hình phù hợp cho ứng dụng Serverless.

#### API Endpoints

| Method | Endpoint | Chức năng |
| --- | --- | --- |
| GET | /regions/{id}/briefing | Lấy toàn bộ bản phân tích khu vực |
| GET | /regions/{id}/price | Lấy thông tin giá cà phê |
| GET | /regions/{id}/weather | Lấy thời tiết và thông tin phân tích liên quan |

#### Region Parameters

| Region ID | Khu vực |
| --- | --- |
| dl-bmt | Buôn Ma Thuột |
| dl-bh | Buôn Hồ |
| dn-gn | Gia Nghĩa |
| ld-dl | Di Linh |
| gl-pl | Pleiku |

Hệ thống cũng hỗ trợ các Region ID cấp tỉnh trước đây để duy trì khả năng tương thích.

#### Kiểm thử API

Gán biến $ApiUrl bằng địa chỉ nhận được từ CloudFormation Outputs.

```powershell
$ApiUrl = "YOUR_API_URL"

Invoke-RestMethod `
  -Uri "$ApiUrl/regions/dl-bmt/briefing" `
  -Method Get
```

Kiểm tra các endpoint riêng:

```powershell
Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/price"

Invoke-RestMethod -Uri "$ApiUrl/regions/dl-bmt/weather"
```

#### HTTP Status Code

| Status code | Ý nghĩa |
| --- | --- |
| 200 OK | Có dữ liệu trả về |
| 404 Not Found | Khu vực hoặc tài nguyên không tồn tại |
| 405 Method Not Allowed | Phương thức không được hỗ trợ nếu yêu cầu đi đến handler |
| 503 Service Unavailable | Không có dữ liệu phù hợp để cung cấp |

Các phản hồi dữ liệu được thiết kế với Cache-Control: no-store nhằm hạn chế sử dụng lại dữ liệu phân tích đã cũ.

![Kết quả kiểm thử API bằng curl](/images/5-Workshop/5.5-Web-API/api-curl-test.png "Kết quả kiểm thử API bằng curl (Hình 5.32)")

### 5.7.6. Tích hợp DynamoDB và kiểm tra độ mới dữ liệu

BackendApi không trực tiếp thực hiện thu thập hoặc tính toán lại dữ liệu. Thay vào đó, Lambda đọc kết quả đã được tạo bởi AnalysisEngine.

Truy vấn Configuration:

```json
{
  "PK": "REGIONS",
  "SK": "REGION#dl-bmt"
}
```

Truy vấn RegionalInsights:

```json
{
  "PK": "REGION#dl-bmt",
  "SK": "BRIEFING#LATEST"
}
```

Backend chuẩn hóa các nhóm dữ liệu trước khi trả về frontend:

| Nhóm dữ liệu | Nội dung |
| --- | --- |
| Region metadata | Thông tin khu vực và phiên bản |
| Price | Giá, biến động, SMA7, SMA30 |
| Weather | Thời tiết hiện tại và dự báo |
| Weather Windows | Khoảng thời gian phù hợp cho canh tác |
| Water Balance | Cân bằng nước 7 và 14 ngày |
| Verification | Chỉ số đánh giá dự báo |
| Advice | Khuyến nghị chăm sóc |
| Freshness | Trạng thái và thời hạn sử dụng |

#### Data Freshness

Backend thực hiện kiểm tra bổ sung về độ mới của dữ liệu tại thời điểm người dùng truy vấn:

| Điều kiện | Trạng thái xử lý |
| --- | --- |
| Bản phân tích quá 60 phút | STALE |
| Bản phân tích quá 120 phút | UNAVAILABLE |
| Bản phân tích hết hạn | UNAVAILABLE |
| Dữ liệu thời tiết quá 4 giờ | Weather được đánh dấu STALE |
| Dữ liệu thời tiết quá 6 giờ | Bản phân tích được đánh dấu UNAVAILABLE |
| Thiếu nhiệt độ hoặc lượng mưa cần thiết | Có thể chuyển sang UNAVAILABLE |

Cơ chế này giúp frontend phân biệt rõ giữa dữ liệu đang được cung cấp và dữ liệu còn phù hợp để sử dụng.

### 5.7.7. Cấu hình Amazon S3 lưu trữ web tĩnh

Amazon S3 lưu trữ các tệp HTML, CSS, JavaScript và tài nguyên frontend được tạo sau quá trình build React/Vite.

Bucket không được cấu hình cho phép truy cập công khai. Nội dung được phân phối thông qua Amazon CloudFront.

#### Cấu hình bảo mật S3

| Thuộc tính | Cấu hình |
| --- | --- |
| Public access | Blocked |
| Object Ownership | BucketOwnerEnforced |
| Origin access | CloudFront OAC |
| IAM access | Theo quyền được cấp |

#### Bước 1. Build Frontend với API thực tế

```powershell
cd D:\AWS\project_agripulse\web-api\frontend

$env:VITE_API_URL = $ApiUrl

npm run build
```

Vite sử dụng VITE_API_URL tại thời điểm build để xác định địa chỉ Backend API.

Nếu biến này không được cấu hình, frontend hiện tại sử dụng dữ liệu fixture.

#### Bước 2. Upload Frontend lên S3

Gán $BucketName bằng tên bucket nhận được từ CloudFormation Outputs.

```powershell
$BucketName = "YOUR_FRONTEND_BUCKET"

aws s3 sync .\dist "s3://$BucketName" `
  --region ap-southeast-1
```

Không sử dụng public ACL khi upload.

![Kiểm thử frontend cục bộ với fixture](/images/5-Workshop/5.5-Web-API/frontend-local-fixture.png "Kiểm thử frontend cục bộ với fixture (Hình 5.33)")

### 5.7.8. Cấu hình Amazon CloudFront

Amazon CloudFront phân phối nội dung website đến người dùng thông qua HTTPS và hạn chế việc truy cập trực tiếp vào S3.

#### Cấu hình CloudFront

| Thuộc tính | Giá trị |
| --- | --- |
| Origin | S3 Regional Domain Name |
| Default root object | index.html |
| Price class | PriceClass_200 |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed methods | GET, HEAD, OPTIONS |
| Compression | Enabled |
| Origin Access Control | Enabled |
| Signing protocol | SigV4 |

<!-- TODO: Thêm sơ đồ kiểm soát truy cập S3 thông qua CloudFront OAC (Hình 5.34) tại đây -->

S3 Bucket Policy chỉ cấp quyền đọc object cho CloudFront Service Principal, đồng thời giới hạn quyền theo ARN của Distribution tương ứng.

#### Cập nhật cache sau khi triển khai

Khi cập nhật phiên bản frontend, có thể thực hiện CloudFront Invalidation:

```powershell
$DistributionId = "YOUR_DISTRIBUTION_ID"

aws cloudfront create-invalidation `
  --distribution-id $DistributionId `
  --paths "/*"
```

Sau khi Distribution hoàn tất triển khai, truy cập website bằng địa chỉ WebUrl từ CloudFormation Outputs.

![Cấu hình CloudFront OAC và S3 bucket policy](/images/5-Workshop/5.5-Web-API/cloudfront-oac-policy.png "Cấu hình CloudFront OAC và S3 bucket policy (Hình 5.35)")

### 5.7.9. Triển khai giao diện Dashboard

Dashboard AgriPulse được thiết kế để cung cấp các thông tin cần thiết cho người trồng cà phê Robusta theo từng khu vực, truy cập thông qua địa chỉ WebUrl trên Amazon CloudFront.

![Giao diện Dashboard AgriPulse trên CloudFront - Tổng quan](/images/5-Workshop/5.5-Web-API/agripulse-web-ui.png "Giao diện Dashboard AgriPulse trên CloudFront - Tổng quan")

![Giao diện Dashboard AgriPulse trên CloudFront - Chi tiết](/images/5-Workshop/5.5-Web-API/agripulse-web-ui-2.png "Giao diện Dashboard AgriPulse trên CloudFront - Chi tiết")

Các chức năng giao diện:

| Chức năng | Nội dung hiển thị |
| --- | --- |
| Giá cà phê | Giá hiện tại, biến động giá và SMA7, SMA30 |
| Thời tiết | Nhiệt độ, độ ẩm, lượng mưa, gió và dự báo |
| Khung giờ canh tác | Khoảng thời gian có điều kiện thời tiết phù hợp |
| Khuyến nghị chăm sóc | Thông tin hỗ trợ dựa trên quy tắc nghiệp vụ |
| Cân bằng nước | Chênh lệch ET0 và lượng mưa trong 7/14 ngày |
| Đánh giá dự báo | Accuracy, Recall và MAE tại 24/48/72 giờ |

Frontend gọi endpoint /regions/{id}/briefing khi người dùng lựa chọn khu vực, từ đó hiển thị các nhóm thông tin trong cùng một Dashboard.

Chức năng xác nhận đang mưa được lưu cục bộ bằng localStorage trên trình duyệt. Đây không phải chức năng cập nhật dữ liệu thời tiết trên AWS.

### 5.7.10. Kiểm thử và xác thực

Thực hiện kiểm thử sau khi hoàn thành quá trình triển khai Backend API, S3 và CloudFront.

| Test case | Kết quả mong đợi |
| --- | --- |
| TC-TV3-01 | Website truy cập được thông qua CloudFront |
| TC-TV3-02 | API trả về HTTP 200 với khu vực hợp lệ |
| TC-TV3-03 | API trả về HTTP 404 với khu vực không tồn tại |
| TC-TV3-04 | API trả về HTTP 503 khi không có dữ liệu phù hợp |
| TC-TV3-05 | Hiển thị dữ liệu tại 5 điểm thời tiết |
| TC-TV3-06 | Hiển thị phân tích giá cà phê |
| TC-TV3-07 | Hiển thị chỉ số đánh giá dự báo thời tiết |
| TC-TV3-08 | Hiển thị Chưa có dữ liệu khi thiếu giá trị |
| TC-TV3-09 | Hiển thị trạng thái dữ liệu hết hạn |
| TC-TV3-10 | S3 không cho phép truy cập công khai trực tiếp |
