# AgriPulse - Project Proposal

---

# PHẦN I - TIẾNG VIỆT

## AgriPulse - Hệ thống theo dõi giá cà phê, phân tích thời tiết và hỗ trợ canh tác Robusta trên nền tảng AWS

* Chương trình: First Cloud AI Journey
* Quy mô nhóm: 4 thành viên
* Thời gian kế hoạch: 4 tuần
* Region: Asia Pacific (Singapore), ap-southeast-1
* Kiến trúc: Serverless, hướng sự kiện
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Bối cảnh và động lực

#### 1.1. Tổng quan điều hành

Người trồng cà phê Robusta tại Tây Nguyên cần theo dõi giá thu mua, điều kiện thời tiết và thông tin chăm sóc cây theo thời điểm canh tác. Những thông tin này phân bố ở nhiều nguồn, khiến việc tra cứu, tổng hợp và theo dõi biến động đòi hỏi nhiều thao tác.

AgriPulse đề xuất một hệ thống tập trung thu thập và xử lý dữ liệu giá cà phê nội địa, dữ liệu khí tượng và kiến thức canh tác đã tuyển chọn. Hệ thống phân tích dữ liệu theo khu vực, cung cấp kết quả qua Web Dashboard và gửi email khi có sự kiện đáp ứng điều kiện cấu hình. Kiến trúc serverless hướng sự kiện trên AWS phù hợp với các tác vụ định kỳ và lưu lượng truy cập không liên tục, đồng thời giảm nhu cầu quản lý máy chủ.

Đây là sản phẩm thử nghiệm hỗ trợ tham khảo, không thay thế quan trắc tại vườn hoặc tư vấn chuyên gia nông học.

#### 1.2. Bài toán và mục tiêu

* Giá cà phê: thông tin giá thay đổi theo ngày và khu vực, cần chuẩn hóa, lưu lịch sử và xác định biến động.
* Thời tiết: dự báo theo giờ cần được tổng hợp thành thông tin thuận tiện cho việc lựa chọn thời điểm canh tác.
* Kiến thức chăm sóc: nội dung chuyên ngành cần được tổ chức theo mùa vụ và điều kiện phù hợp.
* Độ tin cậy và tự động hóa: dữ liệu thiếu, cũ hoặc lỗi nguồn có thể dẫn đến thông tin không phù hợp, nên quy trình cần có kiểm tra chất lượng, xử lý lỗi và giám sát.

Mục tiêu là tích hợp bốn phân hệ tự động trên AWS, giúp người trồng tra cứu thông tin theo khu vực từ một Dashboard thay vì phải tự tổng hợp nhiều nguồn. Hệ thống sử dụng mô hình trả phí theo mức sử dụng, hạ tầng dưới dạng mã và xử lý theo sự kiện để phù hợp quy mô thử nghiệm.

#### 1.3. Chức năng và tình huống sử dụng

| Nhóm nghiệp vụ | Phạm vi mục tiêu |
| --- | --- |
| Giá cà phê | Thu thập giá nội địa, lưu lịch sử, biến động, SMA7 và SMA30 khi đủ dữ liệu hợp lệ. |
| Thời tiết | Thu thập dữ liệu hiện tại, dự báo theo giờ và dữ liệu lịch sử từ Open-Meteo, kiểm soát thời điểm cập nhật. |
| Phân tích | Khung thời tiết phù hợp, tổng hợp mưa và ET0, nội dung chăm sóc theo quy tắc có nguồn tham chiếu. |
| Đánh giá dự báo | So sánh dự báo lịch sử với dữ liệu tham chiếu và công bố chỉ số khi đủ mẫu kiểm chứng. |
| Web và thông báo | Dashboard, HTTP API, bản tin và thông báo email theo cấu hình người nhận hợp lệ. |
| Vận hành | Triển khai bằng AWS SAM, logging, monitoring, retry, DLQ, kiểm soát chi phí và thu hồi tài nguyên. |

Người dùng chọn khu vực để xem giá, biến động, thông tin thời tiết và nội dung canh tác tham khảo. Khi một sự kiện đáp ứng điều kiện được cấu hình, hệ thống tạo yêu cầu thông báo email đến người nhận hợp lệ.

#### 1.4. Điều kiện thành công

* Dữ liệu nguồn được thu thập, chuẩn hóa, ghi nhận và xử lý xuyên suốt giữa bốn phân hệ.
* Dashboard truy xuất và hiển thị đúng dữ liệu API, thông báo tới đúng người nhận đủ điều kiện.
* Có thể tái lập quá trình triển khai, quan sát lỗi và kiểm soát tài nguyên cùng chi phí.
* Mã nguồn, sơ đồ, minh chứng và tài liệu Workshop song ngữ đầy đủ để người khác hiểu và thực hành.

#### 1.5. Giả định và ràng buộc

* Người dùng mục tiêu là người trồng Robusta ở Tây Nguyên, với kịch bản thử nghiệm từ 20 đến 50 người dùng và 4 đến 10 người nhận email.
* Môi trường tích hợp triển khai tại Singapore, nguồn giá và thời tiết phụ thuộc kết nối, điều khoản khai thác và hạn mức nhà cung cấp.
* Dữ liệu và phân tích có giới hạn theo vùng, số mẫu và độ mới, không thay thế quan trắc tại vườn hoặc chuyên gia nông học.
* Ngân sách mục tiêu là 10 USD mỗi tháng ở cấp tài khoản.

### 2. Kiến trúc giải pháp và kế hoạch kỹ thuật

#### 2.1. Kiến trúc tổng thể

Bốn phân hệ được tổ chức thành các SAM stack có trách nhiệm riêng, tích hợp qua cấu hình và các giao diện dữ liệu, sự kiện. Môi trường tích hợp sử dụng Region Singapore, còn môi trường phát triển phục vụ thử nghiệm độc lập.

| Phân hệ | SAM template | Tài nguyên và trách nhiệm chính |
| --- | --- | --- |
| Thu thập và lưu trữ dữ liệu | data-collection/template.yaml | EventBridge Scheduler kích hoạt Lambda thu thập dữ liệu, chuẩn hóa và lưu SourceData trên DynamoDB. |
| Phân tích dữ liệu | analytics/template.yaml | Lambda xử lý sự kiện từ DynamoDB Streams và lịch phân tích, lưu cấu hình và kết quả vào Configuration, RegionalInsights, phát yêu cầu thông báo qua SQS. |
| Web và API | web-api/infrastructure/template.yaml | HTTP API, Lambda đọc dữ liệu, cùng S3 và CloudFront phân phối giao diện web. |
| Hệ thống thông báo | notification/template.yaml | SQS, Dead-letter Queue, Lambda gửi email, bảng Notifications và Amazon SES. |

Luồng dữ liệu đến Dashboard: nguồn giá và thời tiết -> Lambda thu thập được kích hoạt theo lịch -> DynamoDB SourceData -> DynamoDB Streams và Lambda phân tích -> RegionalInsights. Người dùng tải frontend qua CloudFront và S3, frontend gửi HTTP request đến API Gateway để Lambda đọc các bảng dữ liệu được cấp quyền và trả kết quả đã tính trước, giúp hạn chế việc phân tích lại khi người dùng mở trang.

Luồng sự kiện đến email: phân hệ phân tích xác định sự kiện cần thông báo, ghi kết quả và trạng thái xử lý theo mẫu Outbox -> SQS Notification Queue -> Lambda thông báo kiểm tra điều kiện người nhận, trạng thái phiên bản và chống trùng -> Amazon SES. DLQ, cơ chế retry và phục hồi xử lý giúp tăng độ tin cậy và hạn chế gửi trùng.

![Kiến trúc tổng thể AgriPulse trên AWS](/images/architecture/AgriPulse.png "Kiến trúc tổng thể AgriPulse trên AWS")

#### 2.2. Lựa chọn dịch vụ AWS

| Dịch vụ | Vai trò và lý do lựa chọn |
| --- | --- |
| AWS Lambda | Thực thi từng tác vụ khi có lịch, dữ liệu mới hoặc request, thay vì duy trì máy chủ liên tục. |
| Amazon EventBridge Scheduler | Quản lý các tác vụ định kỳ thu thập, phân tích và bản tin. |
| Amazon DynamoDB và Streams | Lưu dữ liệu truy xuất theo khóa và kích hoạt xử lý khi có thay đổi tại bảng nguồn hoặc cấu hình. |
| Amazon SQS và DLQ | Tách tiến trình phân tích khỏi gửi email, lưu thông điệp thất bại theo chính sách redrive. |
| Amazon API Gateway | Cung cấp HTTP API endpoint cho frontend kết nối Lambda truy xuất dữ liệu. |
| Amazon S3 và CloudFront | Lưu và phân phối frontend tĩnh qua HTTPS với bucket private và Origin Access Control. |
| Amazon SES | Gửi email theo người nhận và sự kiện đủ điều kiện. |
| AWS IAM | Giới hạn quyền theo chức năng của từng phân hệ. |
| Amazon CloudWatch | Quản lý logs, metrics và alarms phục vụ theo dõi nguồn dữ liệu, xử lý và hàng đợi. |
| AWS SAM và CloudFormation | Quản lý hạ tầng bằng mã, triển khai lại và thu hồi theo stack. |
| AWS Budgets và Amazon SNS | Cảnh báo chi phí và vận hành theo cấu hình. |

Kiến trúc không sử dụng các dịch vụ dưới đây vì chưa phù hợp với đặc thù tải và phạm vi thực tế của hệ thống:

* Amazon EC2: Tác vụ thu thập chạy theo lịch và phân tích chạy theo sự kiện với lưu lượng nhỏ, nên dùng AWS Lambda trả phí theo lượt thực thi sẽ tiết kiệm hơn việc duy trì máy chủ chạy liên tục.
* Amazon RDS: Dữ liệu giá cà phê, thời tiết, cấu hình và kết quả phân tích được truy xuất trực tiếp theo khóa PK/SK và kết hợp DynamoDB Streams, nên DynamoDB On-demand phù hợp hơn và tránh chi phí duy trì cụm cơ sở dữ liệu quan hệ.
* VPC riêng và NAT Gateway: Các hàm Lambda chỉ truy xuất API HTTPS công khai và gọi dịch vụ AWS qua IAM, không kết nối tài nguyên nội bộ trong mạng riêng nên không cần NAT Gateway gây phát sinh chi phí cố định theo giờ.
* Amazon Bedrock: Khuyến nghị canh tác hiện được tạo bằng Rule Engine dựa trên ngưỡng thời tiết và quy tắc đã rà soát để đảm bảo kết quả ổn định, dễ kiểm soát và không phát sinh chi phí suy luận mô hình.
* AWS IoT: Hệ thống lấy dữ liệu khí tượng theo khu vực qua API công khai ở quy mô thử nghiệm, chưa kết nối cảm biến vật lý tại vườn.

#### 2.3. Phương án triển khai

Sử dụng AWS SAM để khai báo và triển khai các stack riêng cho từng phân hệ. Các thành viên phát triển song song trên môi trường phát triển bằng Data Contract và fixture đã thống nhất, sau đó tích hợp theo output và parameter thực tế trên môi trường tích hợp. Mã nguồn và cấu hình được quản lý phiên bản trên GitHub, kiểm tra đầu ra từng phân hệ trước khi chạy xuyên suốt hai luồng.

#### 2.4. Bảo mật, độ tin cậy và giám sát

| Khía cạnh | Định hướng thiết kế |
| --- | --- |
| Truy cập | IAM theo quyền tối thiểu, không lưu cứng thông tin xác thực và không ghi dữ liệu nhạy cảm trong log. |
| Hạ tầng và dữ liệu | HTTPS, S3 private với OAC, mã hóa mặc định của dịch vụ. |
| Độ tin cậy | Retry có giới hạn, idempotency, Outbox và DLQ, kiểm tra dữ liệu cũ, message trùng và lỗi nguồn. |
| Quan sát | CloudWatch Logs, Metrics và Alarms cho pipeline và hàng đợi. |
| Hiệu năng và chi phí | Tính trước kết quả, Lambda theo sự kiện, theo dõi mức sử dụng và thu hồi tài nguyên không dùng. |

Các lựa chọn trên đáp ứng năm trụ cột AWS Well-Architected: Operational Excellence, Security, Reliability, Performance Efficiency và Cost Optimization.

### 3. Hoạt động và kết quả thực hiện

#### 3.1. Kế hoạch 4 tuần

| Giai đoạn | Hoạt động chính | Kết quả dự kiến |
| --- | --- | --- |
| Tuần 1 - Nghiên cứu và thiết kế | Khảo sát nguồn dữ liệu, yêu cầu, phân tích nghiệp vụ, thống nhất Data Contract, kiến trúc, IAM, phân công và fixture. | Proposal, sơ đồ sơ bộ, hợp đồng dữ liệu và kế hoạch nhóm. |
| Tuần 2 - Phát triển và DEV | Bốn thành viên phát triển, tạo SAM template, triển khai độc lập, kiểm thử đơn vị và chia sẻ thông số kết nối. | Bốn phân hệ DEV, dữ liệu mẫu và hướng dẫn ghép nối. |
| Tuần 3 - Tích hợp INT | Triển khai stack theo phụ thuộc, kết nối nguồn -> phân tích -> API/Dashboard và sự kiện -> email, kiểm lỗi, lịch chạy và độ mới. | Nhánh tích hợp, Dashboard INT và kết quả kiểm thử tích hợp. |
| Tuần 4 - Kiểm thử và hoàn thiện | Kiểm thử E2E, IAM, lỗi/retry/DLQ, hiệu năng và chi phí, hoàn thiện sơ đồ, Pricing Calculator, Workshop song ngữ, Demo và thu hồi tài nguyên. | Bộ minh chứng, tài liệu Workshop, dự toán và sản phẩm hoàn chỉnh. |

#### 3.2. Ngoài phạm vi

* Dự báo giá hoặc năng suất bằng học máy, tích hợp GenAI hoặc Bedrock, IoT, quản lý tài chính hoặc chẩn đoán sâu bệnh.
* Định lượng chính xác nước tưới, độ ẩm đất hoặc thay thế chuyên gia nông học.
* Đăng ký tài khoản công khai qua Cognito, đăng ký email tự do.
* Hạ tầng production quy mô lớn hoặc cam kết SLA, môi trường INT phục vụ thử nghiệm và đánh giá.

#### 3.3. Lộ trình đưa vào vận hành thử nghiệm

1. Chốt hợp đồng dữ liệu và hạ tầng DEV.
2. Triển khai Notification Base và Data Collection, cung cấp output và parameter cho phân hệ phân tích.
3. Tích hợp phân hệ phân tích cùng Web/API và Notification Worker theo phụ thuộc giữa các stack.
4. Bật lịch và thông báo có kiểm soát, kiểm thử E2E và giám sát.
5. Công bố Dashboard phục vụ Demo, lưu minh chứng trước khi thu hồi tài nguyên hết sử dụng.

### 4. Dự toán chi phí AWS theo dịch vụ

Dự toán sử dụng kịch bản 30 ngày tại Region Singapore với tải giả định 50.000 lượt gọi HTTP API và 1.000 email mỗi tháng.

| Hạng mục | Khối lượng giả định mỗi tháng | Dự toán tham chiếu USD |
| --- | --- | --- |
| EventBridge Scheduler | 4.770 lượt kích hoạt | 0 nếu còn hạn mức miễn phí |
| AWS Lambda thu thập dữ liệu | 1.860 request, 4.650 GB-s | 0,0779 |
| AWS Lambda phân tích | 12.390 request, 18.585 GB-s | 0,3122 |
| AWS Lambda Web và API | 50.000 request, 1.875 GB-s | 0,0413 |
| AWS Lambda thông báo | 1.500 request, 375 GB-s | 0,0066 |
| HTTP API | 50.000 request | 0,0625 |
| Amazon SES Essentials | 1.000 email | 0,1600 |
| DynamoDB và Streams | RRU/WRU, lưu trữ, đọc stream chịu phí | Đo lường thực tế |
| SQS và DLQ | Send, receive, delete, polling, retry | Đo lường thực tế |
| S3 và CloudFront | Lưu trữ, request, truyền dữ liệu | Đo lường thực tế |
| CloudWatch và SNS | Log ingest, retention, alarm, metric, thông báo | Đo lường thực tế |
| DEV và các chi phí khác | Tách riêng khỏi INT, cộng vào chi phí tài khoản | Đo lường thực tế |

Cơ sở lượt chạy: thu thập thời tiết hiện tại 1.440, dự báo 240, giá 120, lịch sử và đánh giá dự báo 60, tick phân tích 2.880, bản tin ngày 30, cùng phần xử lý sự kiện từ Streams.

Tổng tải Lambda dự kiến là 65.750 request và 25.485 GB-s mỗi tháng. Áp dụng đơn giá tham chiếu tại Singapore cho Lambda x86, HTTP API và Amazon SES Essentials, phần chi phí có đủ dữ liệu đầu vào ước tính khoảng 0,66 USD mỗi tháng trước khi khấu trừ hạn mức miễn phí và chưa bao gồm các hạng mục đo lường thực tế, truyền dữ liệu, phụ phí và thuế.

### 5. Thành viên dự án

| Thành viên | Phân hệ | Nhiệm vụ chính |
| --- | --- | --- |
| Thành viên 1 | Data Collection & Storage | Thu thập nguồn, chuẩn hóa, DynamoDB SourceData, Scheduler, Data Contract, giám sát nguồn, triển khai DEV và INT. |
| Thành viên 2 | Analytics | Phân tích, Configuration và RegionalInsights, dữ liệu đầu ra, sự kiện, Outbox và tích hợp. |
| Thành viên 3 | Web & API | HTTP API, Lambda backend, Dashboard, S3 và CloudFront, kiểm tra truy xuất. |
| Thành viên 4 | Notification | Queue và DLQ, worker, Amazon SES, xử lý gửi lỗi, gửi trùng và tổng hợp dự toán. |

Bốn thành viên phát triển độc lập, trao đổi về hợp đồng dữ liệu, cấu hình tích hợp và phối hợp kiểm thử.

### 6. Nguồn lực, ngân sách và rủi ro

#### 6.1. Nguồn lực và quản lý chi phí

| Nguồn lực | Kế hoạch |
| --- | --- |
| Thành viên | 4 thành viên trong 4 tuần. |
| Hạ tầng | Tài khoản AWS được cấp quyền, môi trường DEV và INT tại Singapore, GitHub, SAM CLI và AWS CLI. |
| Ngân sách | Mục tiêu 10 USD mỗi tháng cấp tài khoản, cảnh báo tại 50%, 80% và 100%. |
| Kiểm soát | Serverless và on-demand, giảm thao tác thừa, kiểm soát TTL và retention, tắt DEV khi không dùng, chỉ thu hồi INT sau đánh giá. |

AWS Budgets cung cấp cảnh báo theo dõi, không phải mức trần tự động ngắt dịch vụ.

#### 6.2. Rủi ro và giảm thiểu

| Rủi ro | Phương án giảm thiểu |
| --- | --- |
| Thay đổi cấu trúc trang giá hoặc điều khoản | Kiểm tra quyền khai thác, kiểm tra dữ liệu đầu vào và dùng nguồn CSV hợp lệ khi phù hợp. |
| API thời tiết lỗi, thiếu hoặc cũ | Retry giới hạn, giữ bản hợp lệ gần nhất, hiển thị độ mới và hạn chế lời khuyên nhạy cảm. |
| Thiếu dữ liệu lịch sử hoặc sai lệch theo vườn | Không công bố chỉ số khi thiếu mẫu, ghi rõ phạm vi điểm đại diện và giới hạn nông học. |
| Lỗi tích hợp hoặc phát trùng sự kiện | Data Contract ổn định, DEV riêng, kiểm tra retry, idempotency, Outbox và DLQ. |
| Email lỗi hoặc gửi trùng | Kiểm tra điều kiện người nhận, quota và trạng thái gửi, phân biệt SES chấp nhận với email vào hộp thư. |
| Quy tắc thiếu căn cứ | Chỉ dùng nội dung đã rà soát, dẫn nguồn, không kê liều hoặc xác định tưới chính xác. |
| Chi phí tăng hoặc thiếu quyền AWS | Cảnh báo ngân sách, đo mức sử dụng, rà soát IAM và thu hồi tài nguyên hết sử dụng. |

### 7. Kiểm tra tổng hợp

#### 7.1. Tiêu chí kiểm tra

| Tiêu chí | Điều kiện đạt yêu cầu |
| --- | --- |
| Thu thập dữ liệu | Dữ liệu hợp lệ có nguồn, thời gian cập nhật, được lưu đúng Data Contract. |
| Phân tích dữ liệu | Dữ liệu được xử lý và tạo kết quả tương ứng, không công bố chỉ số khi thiếu mẫu. |
| Web và API | API trả dữ liệu phù hợp, Dashboard truy xuất và hiển thị đúng. |
| Thông báo | Sự kiện hợp lệ tạo yêu cầu gửi đến đúng người nhận, kiểm chứng email thực nhận. |
| Độ tin cậy và bảo mật | Kiểm tra retry, trùng lặp, DLQ và log, xác minh quyền truy cập frontend và backend. |
| Workshop | Tái lập từ mã nguồn SAM, có minh chứng, Pricing Calculator và quy trình thu hồi. |

#### 7.2. Quy trình kiểm tra

* Mỗi thành viên tự kiểm thử trên DEV và chia sẻ template, cấu hình, dữ liệu hoặc giao diện cho nhóm.
* Nhóm kiểm thử trên INT dựa trên test case, đối chiếu dữ liệu nguồn với API, Dashboard và email thực nhận.
* Rà soát minh chứng AWS, log, quyền, dự toán chi phí và sơ đồ kiến trúc, sửa lỗi và chạy lại kịch bản chưa đạt.
* Tổng hợp mã nguồn, tài liệu Workshop song ngữ, sơ đồ và Demo, giữ môi trường INT đến khi hoàn tất đánh giá.

### Tài liệu tham khảo

1. [AgriPulse integration repository](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
2. [Chocaphe.vn - Giá cà phê nội địa](https://chocaphe.vn/)
3. [Open-Meteo Forecast](https://open-meteo.com/en/docs), [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api), [Previous Runs](https://open-meteo.com/en/docs/previous-runs-api)
4. [WASI - Quy trình quản lý cây trồng tổng hợp ICM cho cà phê vối](https://wasi.org.vn/quy-trinh-quan-ly-cay-trong-tong-hop-icm-cho-ca-phe-voi-giai-doan-kinh-doanh/)
5. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
6. [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
7. [AWS Pricing Calculator](https://calculator.aws/), [Lambda pricing](https://aws.amazon.com/lambda/pricing/), [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/), [SES pricing](https://aws.amazon.com/ses/pricing/), [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/)

---

# PART II - ENGLISH

## AgriPulse - A Serverless Platform for Robusta Coffee Market Monitoring, Agro-weather Analytics and Cultivation Advisory on AWS

* Program: First Cloud AI Journey
* Team size: 4 members
* Planned duration: 4 weeks
* Region: Asia Pacific (Singapore), ap-southeast-1
* Architecture: Serverless, event-driven
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Background and Motivation

#### 1.1. Executive Overview

Robusta coffee growers in Vietnam's Central Highlands need market prices, weather updates, and cultivation information. These data are distributed across several sources, making regular collection and comparison inconvenient.

AgriPulse proposes a centralized platform that collects and processes domestic coffee prices, weather information, and curated cultivation knowledge. Regional results are delivered through a web dashboard, and eligible events can generate email notifications. A serverless, event-driven AWS design supports scheduled jobs and variable access patterns without continuously managed servers.

The platform is a proof of concept for information support, not a substitute for farm-level observation or professional agronomic advice.

#### 1.2. Problem and Objectives

* Market monitoring: prices vary by date and region, requiring consistent records, history, and change analysis.
* Weather information: hourly forecasts need to be summarized into useful time windows for cultivation activities.
* Cultivation knowledge: reference material needs to be organized by season and relevant conditions.
* Reliability and automation: missing, outdated, or unavailable source data can affect recommendations, so the pipeline needs validation, failure handling, and monitoring.

The objective is to integrate four automated subsystems on AWS so users can access regional information through a single dashboard. Pay-per-use, infrastructure as code, and event-driven execution support the intended trial scale.

#### 1.3. Features and Use Cases

| Capability | Intended Scope |
| --- | --- |
| Coffee prices | Domestic prices, history, changes, SMA7, and SMA30 where sufficient valid data exist. |
| Weather | Open-Meteo current, hourly forecast, and historical data, with update-time checks. |
| Analytics | Weather windows, rainfall and ET0 summaries, and source-referenced rule-based cultivation information. |
| Forecast evaluation | Historical forecasts compared against reference data, publishing metrics only when samples are sufficient. |
| Web and notification | Dashboard, HTTP API, briefings, and email notifications for valid configured recipients. |
| Operations | AWS SAM IaC, logging, monitoring, retry, DLQ, cost controls, and cleanup. |

Users select a region to review prices, changes, weather, and cultivation information. Eligible configured events can generate email notifications to valid recipients.

#### 1.4. Success Conditions

* Collect, validate, store, and process data consistently through all four subsystems.
* Display corresponding API information in the dashboard and deliver eligible notifications to valid recipients.
* Provide repeatable deployment, error visibility, and cost and resource controls.
* Deliver source code, architecture diagrams, evidence, and a bilingual reproducible workshop.

#### 1.5. Assumptions and Constraints

* Target users are Central Highlands Robusta growers, with 20 to 50 users and 4 to 10 email recipients as trial assumptions.
* INT uses Singapore, and source availability, usage permissions, and provider quotas constrain data collection.
* Regional information and metrics depend on coverage, sample counts, and freshness, and do not replace farm observations or professional agronomic advice.
* The account-level lab budget target is 10 USD per month.

### 2. Solution Architecture and Technical Plan

#### 2.1. System Architecture

Four SAM stacks separate operational responsibilities and integrate through data or event interfaces and configuration. DEV supports independent development, while INT uses Singapore.

| Subsystem | SAM template | Main responsibilities |
| --- | --- | --- |
| Data Collection & Storage | data-collection/template.yaml | Scheduled Lambda acquisition, normalization, and DynamoDB SourceData storage. |
| Analytics | analytics/template.yaml | DynamoDB Streams and scheduled Lambda analysis, Configuration and RegionalInsights storage, notification requests to SQS. |
| Web & API | web-api/infrastructure/template.yaml | HTTP API, read Lambda, and static frontend via S3 and CloudFront. |
| Notification | notification/template.yaml | SQS, DLQ, notification Lambda, Notifications table, and Amazon SES. |

Source data to dashboard: price and weather sources -> scheduled collector Lambda -> DynamoDB SourceData -> Streams and Analytics Lambda -> RegionalInsights. The user loads the frontend via CloudFront and S3. The frontend calls the HTTP API, whose Lambda reads authorized DynamoDB data and returns precomputed results, avoiding repeating the full analysis on each page request.

Eligible event to email: Analytics identifies an eligible notification event and records the result and processing state under the outbox design -> SQS Notification Queue -> Notification Lambda checks recipient eligibility, state, version, and duplicates -> Amazon SES. Retry, DLQ, and recovery mechanisms improve reliability and limit duplicate sends.

![AgriPulse Overall Architecture on AWS](/images/architecture/AgriPulse.png "AgriPulse Overall Architecture on AWS")

#### 2.2. AWS Service Selection

| AWS Service | Rationale |
| --- | --- |
| AWS Lambda | Event-driven and scheduled compute without continuous server maintenance. |
| Amazon EventBridge Scheduler | Periodic data collection, analytics, and briefing execution. |
| Amazon DynamoDB and Streams | Key-based data retrieval and change-triggered processing for source and configuration data. |
| Amazon SQS and DLQ | Decouple analysis from email processing and isolate failures under a redrive policy. |
| Amazon API Gateway | Expose HTTP endpoints backed by Lambda data retrieval. |
| Amazon S3 and CloudFront | Store and distribute static frontend over HTTPS using a private bucket and Origin Access Control. |
| Amazon SES | Send mail to eligible recipients. |
| AWS IAM | Limit permissions according to subsystem responsibilities. |
| Amazon CloudWatch | Operational logs, metrics, and alarms across the pipeline. |
| AWS SAM and CloudFormation | Repeatable infrastructure deployment and stack-based cleanup. |
| AWS Budgets and Amazon SNS | Configurable billing and operational alerts. |

The architecture intentionally avoids the following services because they do not fit the system's workload and actual scope:

* Amazon EC2: Collection runs on schedules and analytics runs on events with light traffic, so pay-per-execution AWS Lambda avoids paying for idle always-on servers and OS maintenance.
* Amazon RDS: Coffee prices, weather records, configurations, and precomputed insights are queried by PK/SK keys and tied directly to DynamoDB Streams, making DynamoDB On-demand a better fit without fixed relational database instance costs.
* Dedicated VPC and NAT Gateway: Lambda functions only call public HTTPS data APIs and managed AWS services via IAM without accessing private network resources, avoiding hourly NAT Gateway charges.
* Amazon Bedrock: Cultivation advice is generated deterministically by a Rule Engine using weather thresholds and reviewed agronomic rules, keeping outputs predictable without model inference costs.
* AWS IoT: Weather data is gathered from public regional APIs at pilot scale rather than from physical field sensors.

#### 2.3. Implementation Approach

AWS SAM defines separate stacks for the four subsystems. Members develop in parallel on DEV with agreed contracts and fixtures, then integrate using actual outputs and parameters in INT. Source and configuration are versioned in GitHub, and each subsystem is validated before running both end-to-end flows.

#### 2.4. Security, Reliability and Monitoring

| Area | Design Intent |
| --- | --- |
| Access | Least-privilege IAM, no hard-coded credentials, and no sensitive log content. |
| Infrastructure and data | HTTPS, private S3 with OAC, and service-level encryption at rest. |
| Reliability | Bounded retries, idempotency, outbox and DLQ controls, plus checks for stale data, duplicate messages, and source failures. |
| Observability | CloudWatch Logs, Metrics, and Alarms for the pipeline and queues. |
| Performance and cost | Precomputed results, event-driven Lambda, usage monitoring, right-sizing, and cleanup. |

These choices address Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

### 3. Activities and Deliverables

#### 3.1. Four-Week Plan

| Phase | Main Activities | Expected Deliverables |
| --- | --- | --- |
| Week 1 - Discovery and design | Review sources, requirements, and workflows, agree on Data Contract, architecture, IAM, roles, and fixtures. | Proposal, preliminary diagram, contract, and project plan. |
| Week 2 - Development and DEV | Build four subsystems in parallel, create SAM templates, deploy independently, test, and share integration parameters. | Four DEV subsystems, sample data, and integration instructions. |
| Week 3 - INT integration | Deploy in dependency order, connect source-to-dashboard and event-to-email flows, validate errors, schedules, and freshness. | Integration branch, INT dashboard, and integration test records. |
| Week 4 - Testing and completion | E2E, IAM, retry/DLQ, performance, and cost validation, complete diagram, Calculator, bilingual workshop, demo, and cleanup after review. | Evidence pack, workshop, estimate, and completed product. |

#### 3.2. Out of Scope

* ML price or yield forecasts, GenAI or Bedrock, IoT, financial management, and pest diagnosis.
* Precise irrigation or soil moisture measurement, or replacement of agronomic advice.
* Cognito or public email self-registration.
* Large-scale production infrastructure or SLA commitments, as INT serves trial and assessment.

#### 3.3. Path to Trial Operation

1. Finalize the Data Contract and DEV infrastructure.
2. Deploy Notification Base and Data Collection, then hand outputs and parameters to Analytics.
3. Integrate Analytics, Web/API, and Notification Worker while respecting cross-stack dependencies.
4. Enable schedules and notifications in a controlled manner, then validate E2E and monitoring.
5. Publish the demo dashboard and preserve evidence before cleaning unused resources.

### 4. AWS Cost Breakdown

The monthly INT workload is a 30-day Singapore scenario with assumed traffic of 50,000 HTTP requests and 1,000 emails per month.

| Item | Assumed Monthly Usage | Reference Estimate in USD |
| --- | --- | --- |
| EventBridge Scheduler | 4,770 invocations | 0 if free allowance remains |
| Lambda Data Collection | 1,860 requests, 4,650 GB-s | 0.0779 |
| Lambda Analytics | 12,390 requests, 18,585 GB-s | 0.3122 |
| Lambda Web & API | 50,000 requests, 1,875 GB-s | 0.0413 |
| Lambda Notification | 1,500 requests, 375 GB-s | 0.0066 |
| HTTP API | 50,000 requests | 0.0625 |
| SES Essentials | 1,000 emails | 0.1600 |
| DynamoDB and Streams | Read/write units, storage, and billable stream reads | To be measured |
| SQS and DLQ | Requests, polling, and retries | To be measured |
| S3 and CloudFront | Storage, requests, and transfer | To be measured |
| CloudWatch and SNS | Log ingestion, retention, alarms, metrics, and notifications | To be measured |
| DEV and other items | Separate DEV usage and account charges | To be measured |

Schedule baseline: current weather 1,440, forecast 240, price 120, history and verification 60, analytics tick 2,880, and daily digest 30, along with stream-triggered analytics invocations.

Total Lambda workload is 65,750 requests and 25,485 GB-s. Using Singapore reference rates for x86 Lambda, HTTP API, and Amazon SES Essentials, the partial estimate is roughly 0.66 USD per month before Lambda and API free allowances, excluding unmeasured items, data transfer, surcharges, and tax.

### 5. Project Team

| Member | Subsystem | Main Responsibilities |
| --- | --- | --- |
| Member 1 | Data Collection & Storage | Acquisition, normalization, DynamoDB SourceData, Scheduler, Data Contract, source monitoring, DEV and INT deployment. |
| Member 2 | Analytics | Analytics, Configuration and RegionalInsights, outputs, events/outbox, and integration. |
| Member 3 | Web & API | HTTP API, backend Lambda, Dashboard, S3 and CloudFront, retrieval validation. |
| Member 4 | Notification | Queue/DLQ, worker, SES, failure and duplicate handling, and cost coordination. |

The four members work independently and coordinate contracts, configuration, and integration tests.

### 6. Resources, Budget and Risks

#### 6.1. Resources and Cost Control

| Resource | Plan |
| --- | --- |
| Team | Four student members over four weeks. |
| Infrastructure | Authorized AWS account, DEV and INT in Singapore, GitHub, SAM CLI, and AWS CLI. |
| Budget | Account target 10 USD/month with alerts at 50%, 80%, and 100%. |
| Controls | Serverless and on-demand billing, avoid redundant requests, TTL and retention review, disable unused DEV, and retain INT through assessment. |

AWS Budgets provides monitoring alerts rather than an automatic spending ceiling.

#### 6.2. Risk and Mitigation

| Risk | Mitigation |
| --- | --- |
| Price page or usage terms change | Verify permission, validate records, and use permitted CSV fallback when applicable. |
| Missing or stale weather data | Bounded retries, retain last valid results, display freshness, and limit sensitive advice. |
| Insufficient historical data or farm-level mismatch | Suppress insufficient-sample statistics and disclose representative locations and reanalysis limitations. |
| Integration issues or duplicate events | Stable Data Contract, independent DEV, retry/idempotency tests, outbox, and DLQ controls. |
| Failed or duplicate email | Check recipient eligibility, quota, and send state, distinguishing SES acceptance from inbox receipt. |
| Unsupported cultivation rules | Use reviewed and referenced guidance, avoiding dosage or precise irrigation prescriptions. |
| Excess cost or limited AWS access | Budget alerts, usage measurement, IAM review, and cleanup. |

### 7. Overall Verification

#### 7.1. Verification Criteria

| Criterion | Pass Condition |
| --- | --- |
| Collection | Valid records stored according to the Data Contract with source and update timestamps. |
| Analytics | Data processed into corresponding outputs, ensuring insufficient samples do not yield misleading metrics. |
| Web and API | Valid API responses and corresponding dashboard content. |
| Notification | Eligible events reach valid recipients, with inbox receipt verified beyond SES acceptance. |
| Reliability and security | Verify failures, duplicates, DLQ, logs, permissions, and access control. |
| Workshop | Repeatable deployment, evidence, Pricing Calculator, and cleanup. |

#### 7.2. Verification Process

* Each member tests on DEV and shares templates, configuration, data, or interfaces with the team.
* The team tests on INT against test cases, cross-checking source outputs, API/dashboard content, and actual email receipt.
* Review AWS evidence, logs, IAM, cost estimate, and diagram, fixing defects and retesting failed scenarios.
* Finalize source code, bilingual workshop docs, diagrams, and demo, keeping INT running through evaluation.

### References

1. [AgriPulse integration repository](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
2. [Chocaphe.vn - Domestic Coffee Prices](https://chocaphe.vn/)
3. [Open-Meteo Forecast](https://open-meteo.com/en/docs), [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api), [Previous Runs](https://open-meteo.com/en/docs/previous-runs-api)
4. [WASI - Integrated Crop Management for Robusta Coffee](https://wasi.org.vn/quy-trinh-quan-ly-cay-trong-tong-hop-icm-cho-ca-phe-voi-giai-doan-kinh-doanh/)
5. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
6. [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
7. [AWS Pricing Calculator](https://calculator.aws/), [Lambda pricing](https://aws.amazon.com/lambda/pricing/), [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/), [SES pricing](https://aws.amazon.com/ses/pricing/), [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/)
