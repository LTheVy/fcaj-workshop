---
title: "Chuẩn bị môi trường"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Trước khi triển khai AgriPulse, người thực hành cần chuẩn bị tài khoản AWS, công cụ phát triển, mã nguồn và các cấu hình cần thiết để triển khai hệ thống bằng AWS SAM.

Nội dung phần này được xây dựng dựa trên nhánh tích hợp integration/agripulse.

### 5.3.1. Tài khoản AWS, Region và IAM

#### Tài khoản AWS và Region

Người thực hành cần có tài khoản AWS đang hoạt động và quyền sử dụng các dịch vụ thuộc kiến trúc AgriPulse.

| Thông số | Cấu hình |
| --- | --- |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | ap-southeast-1 |
| Development Environment | dev |
| Integration Environment | int |
| Timezone nghiệp vụ | Asia/Ho_Chi_Minh |
| Infrastructure as Code | AWS SAM, AWS CloudFormation |

Truy cập [AWS Management Console](https://console.aws.amazon.com/) và lựa chọn Region Asia Pacific (Singapore).

<!-- TODO: Thêm ảnh thao tác chọn Region Asia Pacific (Singapore) trên AWS Console tại đây -->

#### Quyền truy cập IAM

Tài khoản triển khai cần được cấp quyền phù hợp với phạm vi thực hành.

| Nhóm quyền | Mục đích |
| --- | --- |
| CloudFormation | Triển khai và quản lý các stack. |
| IAM | Quản lý execution roles, policies và PassRole trong phạm vi cần thiết. |
| Lambda, EventBridge Scheduler | Triển khai các chức năng xử lý và lịch thực thi. |
| DynamoDB, SQS | Quản lý dữ liệu và hàng đợi sự kiện. |
| API Gateway, S3, CloudFront | Triển khai API và ứng dụng web. |
| SES | Cấu hình và thực hiện gửi email. |
| CloudWatch | Quản lý Logs, Metrics và Alarms. |
| SNS, AWS Budgets | Cấu hình cảnh báo và theo dõi chi phí nếu sử dụng. |

Khuyến nghị sử dụng thông tin xác thực tạm thời thông qua IAM Identity Center, bật MFA và áp dụng nguyên tắc Least Privilege. Không sử dụng Root User để thực hiện các tác vụ triển khai thông thường.

### 5.3.2. Cài đặt công cụ cần thiết

Các công cụ dưới đây được sử dụng để chuẩn bị mã nguồn, kiểm thử và triển khai AgriPulse.

| Công cụ | Mục đích | Liên kết |
| --- | --- | --- |
| AWS CLI v2 | Tương tác với AWS thông qua dòng lệnh. | [AWS CLI](https://aws.amazon.com/cli/) |
| AWS SAM CLI | Kiểm tra, build và triển khai hạ tầng Serverless. | [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) |
| Python 3.12 | Runtime của bốn Lambda và môi trường kiểm thử backend. | [Python](https://www.python.org/downloads/) |
| Git | Tải và quản lý phiên bản mã nguồn. | [Git](https://git-scm.com/downloads) |
| Node.js và npm | Cài dependencies và build frontend React/Vite. | [Node.js](https://nodejs.org/) |
| Visual Studio Code | Đọc và chỉnh sửa mã nguồn (tùy chọn). | [VS Code](https://code.visualstudio.com/) |

#### Kiểm tra phiên bản công cụ

Sau khi cài đặt, mở PowerShell và thực hiện:

```powershell
aws --version
sam --version
py -3.12 --version
git --version
node --version
npm --version
```

Kết quả mong đợi: Tất cả các lệnh trả về thông tin phiên bản tương ứng và không xuất hiện lỗi thiếu công cụ.

Python 3.12 được xác định từ các SAM templates. Phiên bản Node.js cần tương thích với các dependencies trong dự án frontend.

<!-- TODO: Thêm ảnh kết quả kiểm tra phiên bản các công cụ trên PowerShell (Hình 5.2) tại đây -->

### 5.3.3. Chuẩn bị mã nguồn

Mã nguồn AgriPulse được quản lý trên GitHub. Workshop sử dụng nhánh tích hợp chứa đầy đủ bốn phân hệ.

* Repository: [AWS-AgriPulse](https://github.com/TrieuHieu842/AWS-AgriPulse)
* Branch: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)

Thực hiện tải mã nguồn:

```powershell
git clone --branch integration/agripulse --single-branch https://github.com/TrieuHieu842/AWS-AgriPulse.git
cd AWS-AgriPulse
```

Kiểm tra nhánh hiện tại:

```powershell
git branch --show-current
git rev-parse HEAD
```

Kết quả mong đợi của lệnh đầu tiên:

```text
integration/agripulse
```

Lệnh thứ hai trả về mã commit hiện tại, phục vụ xác định chính xác phiên bản mã nguồn sử dụng trong Workshop.

#### Cấu trúc thư mục

```text
AWS-AgriPulse/
|-- data-collection/      (TV1 - Thu thập và lưu trữ dữ liệu)
|-- analytics/            (TV2 - Phân tích dữ liệu và tạo sự kiện)
|-- web-api/              (TV3 - Backend API và frontend)
|-- notification/         (TV4 - Thông báo và vận hành)
|-- .gitignore
```

#### Các tệp hạ tầng chính

| Phân hệ | AWS SAM Template |
| --- | --- |
| Data Collection & Storage | data-collection/template.yaml |
| Analytics | analytics/template.yaml |
| Web & API | web-api/infrastructure/template.yaml |
| Notification | notification/template.yaml |

<!-- TODO: Thêm ảnh cấu trúc repository tại nhánh integration/agripulse (Hình 5.3) tại đây -->

### 5.3.4. Cấu hình môi trường

#### Bước 1. Cấu hình AWS Profile

Nếu tài khoản được quản lý thông qua IAM Identity Center, thực hiện:

```powershell
aws configure sso --profile agripulse
```

Đăng nhập AWS:

```powershell
aws sso login --profile agripulse
```

Các lệnh trên sử dụng cơ chế xác thực IAM Identity Center để cấp thông tin xác thực tạm thời qua AWS CLI.

Thiết lập profile và Region cho phiên làm việc:

```powershell
$env:AWS_PROFILE = "agripulse"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
```

Kiểm tra danh tính đang sử dụng:

```powershell
aws sts get-caller-identity
```

Kết quả mong đợi: AWS CLI trả về thông tin tài khoản và danh tính IAM đang thực hiện yêu cầu.

![Kết quả xác thực AWS CLI](/images/5-Workshop/5.2-Prerequisite/aws-sso-identity.png "Kết quả xác thực AWS CLI (Hình 5.4)")

#### Bước 2. Chuẩn bị cấu hình DEV và INT

Các phân hệ sử dụng tham số triển khai riêng để phân biệt môi trường phát triển và môi trường tích hợp.

| Phân hệ | Tham số chính | Mục đích |
| --- | --- | --- |
| TV1 | Environment | Xác định môi trường. |
| TV1 | EnableWeatherSchedules | Bật/tắt lịch thu thập thời tiết. |
| TV1 | PriceCollectionEnabled, EnablePriceSchedule | Kiểm soát thu thập giá. |
| TV2 | ScheduleState | Bật/tắt lịch phân tích định kỳ. |
| TV2 | ExternalSourceTableName, ExternalSourceTableArn, ExternalSourceStreamArn | Kết nối nguồn dữ liệu TV1. |
| TV2 | ExternalQueueUrl, ExternalQueueArn | Kết nối hàng đợi TV4. |
| TV3 | RepositoryMode | Lựa chọn fixture hoặc dynamo. |
| TV3 | ConfigurationTableName, InsightsTableName | Kết nối dữ liệu TV2. |
| TV4 | Phase | Lựa chọn base hoặc worker. |
| TV4 | EnablePolling, SendMode | Kiểm soát nhận message và gửi email. |

Các giá trị tên bảng, ARN, Queue URL và API URL được lấy từ CloudFormation Outputs trong quá trình triển khai, không sử dụng giá trị cố định từ tài khoản khác.

#### Bước 3. Chuẩn bị cấu hình Amazon SES

Đối với bài thực hành gửi email, người triển khai cần:

* Có sender identity đã xác minh trong SES tại Singapore.
* Kiểm tra trạng thái sandbox và giới hạn gửi.
* Có địa chỉ người nhận phù hợp với điều kiện gửi của SES.
* Sử dụng chế độ dry-run trong giai đoạn chuẩn bị.
* Chỉ chuyển sang chế độ gửi thực sau khi dữ liệu, nội dung email và danh sách người nhận đã được kiểm tra.

### 5.3.5. Kiểm tra môi trường

Từ thư mục gốc của repository, kiểm tra tính hợp lệ của các SAM templates:

```powershell
sam validate --lint -t data-collection/template.yaml
sam validate --lint -t analytics/template.yaml
sam validate --lint -t web-api/infrastructure/template.yaml
sam validate --lint -t notification/template.yaml
```

AWS SAM CLI hỗ trợ chỉ định đường dẫn template bằng tham số -t để kiểm tra tính hợp lệ trước khi triển khai.

Kết quả mong đợi: Các template vượt qua bước validation. Nếu xuất hiện lỗi hoặc cảnh báo, cần rà soát trước khi tiếp tục build và deploy.

<!-- TODO: Thêm ảnh kết quả SAM Validate của bốn phân hệ (Hình 5.5) tại đây -->
