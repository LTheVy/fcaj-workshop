---
title: "Dọn dẹp tài nguyên"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 5.12. </b> "
---

### 5.12.1. Tổng quan

Sau khi hoàn thành Workshop, các tài nguyên AWS không còn được sử dụng cần được dọn dẹp nhằm hạn chế chi phí phát sinh và tránh duy trì những thành phần không cần thiết.

Do AgriPulse được triển khai bằng AWS SAM và AWS CloudFormation, phần lớn tài nguyên có thể được dọn dẹp thông qua việc xóa các CloudFormation Stack tương ứng.

Tuy nhiên, hệ thống gồm bốn phân hệ có sự phụ thuộc lẫn nhau. Vì vậy, quá trình dọn dẹp cần được thực hiện theo đúng thứ tự để tránh lỗi và hạn chế ảnh hưởng đến các tài nguyên dùng chung.

Lưu ý: Chỉ thực hiện xóa môi trường INT sau khi đã hoàn thành Demo, đánh giá Workshop và lưu đầy đủ minh chứng. Nếu Dashboard vẫn cần hoạt động để phục vụ chấm điểm, hãy giữ nguyên môi trường INT và chỉ dọn dẹp các tài nguyên DEV không còn sử dụng.

### 5.12.2. Chuẩn bị trước khi dọn dẹp

Trước khi xóa tài nguyên, thực hiện các công việc sau:

* Lưu trữ mã nguồn và các tệp cấu hình trên GitHub.
* Lưu ảnh chụp tài nguyên AWS và kết quả kiểm thử.
* Sao lưu dữ liệu cần thiết trong DynamoDB và Amazon S3.
* Lưu bản dự toán và thông tin chi phí thực tế.
* Kiểm tra các tài nguyên dùng chung giữa những môi trường.
* Xác nhận AWS Account, Region và Stack cần xóa.

#### Kiểm tra AWS Account

Sử dụng AWS CLI:

```powershell
aws sts get-caller-identity
```

Kiểm tra Region đang được cấu hình:

```powershell
aws configure get region
```

Các tài nguyên của AgriPulse INT được triển khai tại Asia Pacific (Singapore) - ap-southeast-1.

#### Kiểm tra danh sách CloudFormation Stack

```powershell
aws cloudformation describe-stacks --region ap-southeast-1 --query "Stacks[*].[StackName,StackStatus]" --output table
```

Xác định chính xác các Stack thuộc bốn phân hệ AgriPulse trước khi tiến hành xóa.

![Danh sách CloudFormation Stack đang hoạt động trước khi dọn dẹp](/images/5-Workshop/5.8-Cleanup/cloudformation-stacks-deleted.png "Danh sách CloudFormation Stack đang hoạt động trước khi dọn dẹp (Hình 5.62)")

### 5.12.3. Thứ tự dọn dẹp tài nguyên

Thứ tự đề xuất được xác định theo nguyên tắc xóa các phân hệ sử dụng dữ liệu trước, sau đó mới xóa các phân hệ cung cấp và lưu trữ dữ liệu.

<!-- TODO: Thêm sơ đồ thứ tự dọn dẹp tài nguyên đề xuất của hệ thống AgriPulse (Hình 5.63) tại đây -->

| Thứ tự | Phân hệ | Mục đích |
| --- | --- | --- |
| 1 | EventBridge Scheduler | Ngừng phát sinh tác vụ mới |
| 2 | TV4 - Notification | Ngừng xử lý và gửi thông báo |
| 3 | TV3 - Web & API | Ngừng cung cấp giao diện và API |
| 4 | TV2 - Analytics | Ngừng phân tích và tạo kết quả |
| 5 | TV1 - Data Collection | Dọn dẹp tài nguyên thu thập và lưu trữ |
| 6 | Tài nguyên còn tồn tại | Kiểm tra và xử lý tài nguyên được giữ lại |

Thứ tự này cần được kiểm tra lại dựa trên các tham chiếu thực tế giữa các CloudFormation Stack.

### 5.12.4. Thực hiện dọn dẹp tài nguyên

#### Bước 1. Vô hiệu hóa các tác vụ định kỳ

1. Truy cập AWS Management Console.
2. Mở dịch vụ Amazon EventBridge.
3. Chọn Scheduler -> Schedules.
4. Xác định các lịch thuộc môi trường cần dọn dẹp.
5. Thay đổi trạng thái các Schedule thành Disabled.

Sau khi vô hiệu hóa, kiểm tra các Lambda đang xử lý và các hàng đợi SQS để bảo đảm không còn tác vụ nghiệp vụ cần hoàn thành.

Không xóa dữ liệu trong hàng đợi hoặc Dead-letter Queue khi chưa lưu những thông tin cần thiết để phục vụ đối chứng.

#### Bước 2. Kiểm tra phụ thuộc giữa các Stack

Liệt kê CloudFormation Exports:

```powershell
aws cloudformation list-exports --region ap-southeast-1
```

Kiểm tra Stack đang sử dụng một Export:

```powershell
aws cloudformation list-imports --export-name YOUR_EXPORT_NAME --region ap-southeast-1
```

Thay YOUR_EXPORT_NAME bằng tên Export thực tế.

CloudFormation không cho phép xóa một Export vẫn đang được Stack khác sử dụng thông qua Fn::ImportValue. Vì vậy, cần xử lý những phụ thuộc này trước khi xóa Stack cung cấp tài nguyên.

#### Bước 3. Xóa các AWS SAM Stack

Có thể sử dụng AWS SAM CLI để dọn dẹp từng phân hệ:

```powershell
sam delete --stack-name YOUR_STACK_NAME --region ap-southeast-1
```

Thay YOUR_STACK_NAME bằng tên Stack thực tế.

Thực hiện lần lượt theo thứ tự:

1. Notification Stack.
2. Web & API Stack.
3. Analytics Stack.
4. Data Collection Stack.

Sau mỗi lần xóa, kiểm tra kết quả trước khi tiếp tục với Stack tiếp theo.

Lệnh sam delete hỗ trợ xóa CloudFormation Stack và các thành phần đóng gói triển khai có liên quan. Cần kiểm tra kỹ các yêu cầu xác nhận để tránh ảnh hưởng đến tài nguyên dùng chung.

#### Dọn dẹp bằng AWS Management Console

Trong trường hợp không sử dụng SAM CLI:

1. Truy cập AWS CloudFormation.
2. Chọn Region ap-southeast-1.
3. Chọn Stack cần dọn dẹp.
4. Kiểm tra tab Resources và Outputs.
5. Chọn Delete.
6. Xác nhận và chờ quá trình dọn dẹp hoàn tất.

Các tài nguyên có chính sách giữ lại như DeletionPolicy: Retain có thể tiếp tục tồn tại sau khi Stack đã được xóa.

![Làm trống S3 frontend bucket trước khi xóa stack](/images/5-Workshop/5.8-Cleanup/empty-s3-frontend.png "Làm trống S3 frontend bucket trước khi xóa stack (Hình 5.64)")

### 5.12.5. Kiểm tra tài nguyên còn tồn tại

Sau khi xóa các Stack, cần kiểm tra những tài nguyên được giữ lại hoặc được tạo bên ngoài CloudFormation.

| Dịch vụ | Nội dung cần kiểm tra |
| --- | --- |
| AWS Lambda | Functions và Event Source Mappings |
| Amazon DynamoDB | Tables, dữ liệu và bản sao lưu |
| Amazon S3 | Buckets, objects và object versions |
| Amazon CloudFront | Distributions |
| Amazon API Gateway | HTTP APIs |
| Amazon EventBridge | Schedules và Rules |
| Amazon SQS | Queues và Dead-letter Queues |
| Amazon SES | Identities và Configuration Sets riêng của dự án, nếu có |
| Amazon SNS | Topics và Subscriptions |
| Amazon CloudWatch | Log Groups, Alarms và Dashboards |
| AWS IAM | Roles và Policies riêng của dự án |

#### Xử lý các trường hợp đặc biệt

Amazon S3: Bucket chứa dữ liệu có thể không được xóa thành công. Cần sao lưu dữ liệu cần thiết và kiểm tra cả object versions nếu Bucket sử dụng Versioning.

Amazon CloudFront: Nếu Distribution chưa được CloudFormation dọn dẹp thành công, cần vô hiệu hóa Distribution và chờ quá trình cập nhật hoàn tất trước khi thực hiện xóa.

Amazon DynamoDB: Kiểm tra các bảng còn tồn tại do chính sách giữ lại hoặc tính năng bảo vệ chống xóa. Chỉ xóa bảng dữ liệu sau khi xác nhận không còn phân hệ sử dụng và dữ liệu cần thiết đã được sao lưu.

Amazon CloudWatch: Kiểm tra các Log Group được tạo tự động trong quá trình Lambda hoạt động. Những nhật ký này có thể tiếp tục chiếm dung lượng lưu trữ sau khi Lambda được dọn dẹp.

Tài nguyên dùng chung: Không xóa SES Identity, IAM Role, S3 Bucket, AWS Budget hoặc các tài nguyên khác nếu chúng vẫn phục vụ những ứng dụng và môi trường đang hoạt động.

### 5.12.6. Xác thực kết quả dọn dẹp

Kiểm tra lại danh sách CloudFormation Stack:

```powershell
aws cloudformation describe-stacks --region ap-southeast-1 --query "Stacks[*].[StackName,StackStatus]" --output table
```

Kiểm tra AWS Lambda:

```powershell
aws lambda list-functions --region ap-southeast-1 --query "Functions[*].FunctionName" --output table
```

Kiểm tra Amazon DynamoDB:

```powershell
aws dynamodb list-tables --region ap-southeast-1
```

Kiểm tra Amazon SQS:

```powershell
aws sqs list-queues --region ap-southeast-1
```

Kiểm tra Amazon CloudFront:

```powershell
aws cloudfront list-distributions --query "DistributionList.Items[*].[Id,DomainName,Enabled]" --output table
```

Đối chiếu kết quả với danh sách tài nguyên trước khi dọn dẹp. Những tài nguyên thuộc dự án khác hoặc được chủ động giữ lại không được xem là lỗi dọn dẹp.

#### Danh sách kiểm tra dọn dẹp tài nguyên

* [ ] Đã lưu mã nguồn và minh chứng Workshop
* [ ] Đã sao lưu dữ liệu cần thiết
* [ ] Đã xác nhận đúng AWS Account và môi trường
* [ ] Đã vô hiệu hóa các Schedule không còn sử dụng
* [ ] Đã dọn dẹp Notification Stack
* [ ] Đã dọn dẹp Web & API Stack
* [ ] Đã dọn dẹp Analytics Stack
* [ ] Đã dọn dẹp Data Collection Stack
* [ ] Đã kiểm tra các tài nguyên được giữ lại
* [ ] Đã kiểm tra chi phí trên AWS Billing

### 5.12.7. Kiểm soát chi phí sau khi dọn dẹp

Sau khi hoàn thành quá trình dọn dẹp:

1. Truy cập AWS Billing and Cost Management.
2. Mở Cost Explorer.
3. Kiểm tra chi phí theo từng dịch vụ.
4. Theo dõi các khoản chi phí phát sinh trong những ngày tiếp theo.
5. Xác định nguyên nhân nếu vẫn xuất hiện mức sử dụng mới từ các tài nguyên không còn cần thiết.

Dữ liệu Billing có thể có độ trễ cập nhật. Do đó, không nên kết luận rằng toàn bộ chi phí đã được loại bỏ ngay sau khi xóa Stack.

<!-- TODO: Thêm ảnh kết quả kiểm tra tài nguyên và chi phí sau khi dọn dẹp (Hình 5.65) tại đây -->
