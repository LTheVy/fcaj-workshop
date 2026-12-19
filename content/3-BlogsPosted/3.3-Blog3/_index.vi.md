---
title: "Blog 3"
date: 2026-11-27T14:37:00+07:00
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Thiết kế Serverless Batch Pipeline với EventBridge Scheduler và DynamoDB GSI: một vài quyết định kiến trúc từ quá trình triển khai

### Thông tin đăng bài

- **Tác giả** · Triệu Phúc Hiếu
- **Ngày đăng** · 27/11/2026, 14:37
- **Cộng đồng** · AWS Study Group VN
- [Xem bài gốc trên Facebook](https://www.facebook.com/photo?fbid=2408790806615152&set=gm.2351171968981095&idorvanity=660548818043427)

## Nội dung chính

Mỗi sáng, hệ thống lấy danh sách người đăng ký, lấy dữ liệu thời tiết theo khu vực và gửi thông báo. Luồng là **EventBridge Scheduler → Lambda → truy vấn DynamoDB GSI theo district → một lượt gọi Weather API mỗi district → gửi thông báo**.

### 1. EventBridge Scheduler hay Step Functions?

Batch hiện chỉ có ba việc: đọc subscriber, lấy thời tiết, tạo và gửi thông báo. Tác giả chọn **EventBridge Scheduler + Lambda**, chạy **06:30 giờ Việt Nam** với cron(30 6 * * ? *), timezone **Asia/Ho_Chi_Minh** và Flexible Time Window **OFF**.

Các mức giá được dẫn cho **US East (N. Virginia), tháng 11/2026** gồm Standard **25 USD/triệu transition**, 4.000 transition miễn phí/tháng, Express **1 USD/triệu request** cộng duration và memory, và Scheduler **14 triệu invocation/tháng** trong mức miễn phí. Với khoảng 30 lần chạy/tháng, quyết định dựa chủ yếu vào độ phức tạp. Step Functions phù hợp khi cần fan-out/fan-in, phân nhánh, quản lý trạng thái hoặc retry riêng mỗi bước.

### 2. Hai tầng retry và idempotency

Scheduler thử lại việc **chuyển sự kiện** tới target. Lambda async thử lại việc **xử lý** sau khi Lambda đã nhận sự kiện. Cấu hình thử nghiệm đặt maximum event age **1.800 giây** ở cả hai tầng, **2 lần retry** ở Scheduler với SQS Standard DLQ và **1 lần retry** ở Lambda với on-failure destination.

Khóa bản ghi thông báo là **(ngày, người nhận)**. Conditional write với **attribute_not_exists** giúp chỉ một invocation claim bản ghi. Nếu hàm dừng sau claim và trước khi gửi, thông báo có thể bị bỏ sót. Hướng cải thiện là claim với **PROCESSING** và **lease_expires_at**, cập nhật **SENT** sau khi gửi, và chỉ claim lại khi lease hết hạn. Nếu hàm đã gửi nhưng chưa cập nhật SENT, lần claim lại có thể gửi trùng. Với thông báo thời tiết, tác giả ưu tiên giảm bỏ sót. AWS Lambda Powertools Idempotency là một công cụ có thể tham khảo; vẫn phải thiết kế cách xử lý tác dụng phụ khi gửi.

### 3. Sparse GSI theo district

Dùng status = ACTIVE làm partition key dồn lượng truy cập vào ít giá trị và buộc ứng dụng tự gom subscriber. Thay bằng **active_district** làm partition key, **user_id** làm sort key và projection **INCLUDE** chỉ cho các thuộc tính cần thiết. Ví dụ: U001 → CU_MGAR, U002 → KRONG_PAC, U004 → BUON_MA_THUOT. U003 ở trạng thái INACTIVE không có active_district nên vắng mặt trong sparse index.

Ứng dụng cần danh sách district hỗ trợ và xóa active_district trong cùng UpdateItem khi chuyển sang INACTIVE. GSI chỉ đọc nhất quán cuối cùng. Nếu hủy đăng ký phải có hiệu lực ngay, đọc lại item trên bảng chính trước khi gửi. District có lượng ghi hoặc đọc vượt trội có thể chia shard, ví dụ BUON_MA_THUOT#0..N.

### 4. Chỉ gọi Weather API một lần mỗi khu vực

Truy vấn subscriber theo từng district, lấy thời tiết một lần, dùng lại kết quả rồi tạo thông báo cho từng người. Với **25 subscriber** ở **Cư M’gar, Krông Pắc và Buôn Ma Thuột**, số lượt gọi trong ví dụ giảm từ **25 xuống 3**. Khoản giảm đến từ việc nhóm và tái sử dụng dữ liệu.

### 5. Khi nào nên đổi kiến trúc?

Distributed Map dùng được cho tập dữ liệu lớn, chẳng hạn đọc tệp qua ItemReader trên S3. Thiết kế này không dùng ItemReader để truy vấn DynamoDB trực tiếp. Có thể Query qua SDK integration rồi đưa dữ liệu vào Map, nhưng payload state có giới hạn **256 KiB**. Khi batch lớn hơn, một bước trung gian là đưa mỗi district vào SQS để Lambda xử lý song song. Timeout tối đa **15 phút** của Lambda cũng là một mốc để xem lại phương án một hàm.

### 6. Điều rút ra

Chọn orchestration theo workflow, thiết kế idempotency tại ứng dụng, chọn khóa theo cách truy vấn và nhóm người nhận theo dữ liệu dùng chung. Các quyết định này có ích ngay cả với một batch nhỏ.

## Sơ đồ minh họa

![Luồng EventBridge Scheduler, Lambda, DynamoDB sparse GSI và Weather API](../../../images/3-BlogsPosted/serverless-weather-batch-pipeline.png)

## Tài liệu tham khảo

1. [AWS Step Functions Pricing](https://aws.amazon.com/step-functions/pricing/)
2. [Amazon EventBridge Pricing](https://aws.amazon.com/eventbridge/pricing/)
3. [Distributed Map ItemReader](https://docs.aws.amazon.com/step-functions/latest/dg/input-output-itemreader.html)
4. [EventBridge Scheduler for Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html)
5. [EventBridge Scheduler Schedule Types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
6. [Configuring a Schedule's Dead-Letter Queue](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html)
7. [DynamoDB design paper, USENIX ATC 2022](https://www.usenix.org/conference/atc22/presentation/elhemali)
8. [DynamoDB GSI Write Throttling and Back Pressure](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html)
