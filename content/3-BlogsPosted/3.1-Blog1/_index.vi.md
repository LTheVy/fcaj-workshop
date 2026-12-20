---
title: "Blog 1"
date: 2026-12-19T16:41:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Lambda Durable Functions – Làm thế nào để dừng 10.000 workflow chỉ với một API request?

## Thông tin đăng bài

- **Tác giả** · Nhất Kha
- **Ngày đăng** · 19/12/2026, 16:41
- [Xem bài gốc trên Facebook](https://www.facebook.com/photo/?fbid=1686949159891030&set=gm.2375993919832233&idorvanity=660548818043427)

Giả sử bạn đang xây dựng một hệ thống thương mại điện tử trên AWS. Khi khách hàng thêm sản phẩm vào giỏ hàng nhưng chưa thanh toán, hệ thống sẽ chờ 24 giờ để gửi email nhắc nhở, sau đó tiếp tục chờ thêm 48 giờ để gửi mã giảm giá nếu khách hàng vẫn chưa hoàn tất đơn hàng.

Mọi thứ hoạt động bình thường cho đến khi một phiên bản mới của ứng dụng được triển khai với lỗi logic khiến hệ thống có thể gửi mã giảm giá 50% thay vì 5%.

Bạn nhanh chóng sửa code và deploy phiên bản mới. Tuy nhiên, vẫn còn 10.000 workflow được khởi tạo từ phiên bản cũ đang chờ đến thời điểm gửi email.

Vậy làm thế nào để dừng những workflow này trước khi chúng tiếp tục thực thi?

Ngày 18/12/2026, AWS chính thức công bố tính năng Bulk Stop Executions cho AWS Lambda Durable Functions, cho phép khởi tạo một tác vụ nền để dừng nhiều execution chỉ bằng một API request.

Sau khi tìm hiểu tài liệu của AWS, mình nhận thấy đây là một cập nhật khá thú vị trong việc vận hành các ứng dụng Serverless có quy trình xử lý kéo dài.

## 1. AWS Lambda Durable Functions là gì? {#section-1}

Khi làm việc với AWS Lambda, chắc hẳn nhiều bạn đã quen thuộc với giới hạn thời gian thực thi tối đa 15 phút cho mỗi invocation.

Tuy nhiên, trong thực tế có những quy trình nghiệp vụ cần kéo dài hàng giờ, hàng ngày hoặc thậm chí hàng tháng.

Chẳng hạn như:

- Chờ khách hàng xác nhận đơn hàng.
- Chờ quản lý phê duyệt một yêu cầu.
- Gửi email chăm sóc khách hàng theo từng giai đoạn.
- Chờ kết quả xử lý từ một hệ thống bên ngoài.

AWS Lambda Durable Functions cho phép xây dựng những workflow kéo dài lên đến một năm thông qua ba cơ chế chính.

**Checkpointing**

Lưu lại tiến trình và kết quả của các bước đã hoàn thành. Khi workflow tiếp tục thực thi, hệ thống có thể sử dụng lại kết quả đã lưu để tránh xử lý lặp những bước đó.

**Automatic Retry**

Cho phép cấu hình cơ chế tự động thử lại khi một bước xử lý gặp lỗi tạm thời.

**Durable Wait**

Cho phép workflow tạm dừng trong một khoảng thời gian mà không phát sinh chi phí compute của Lambda trong thời gian chờ.

Quay trở lại bài toán ban đầu, mình có thể thiết kế một workflow đơn giản như sau.

🛒 Khách hàng thêm sản phẩm vào giỏ hàng → ⏳ Chờ 24 giờ → 🔍 Kiểm tra trạng thái thanh toán → 📧 Gửi email nhắc nhở → ⏳ Chờ thêm 48 giờ → 🔍 Kiểm tra lại trạng thái thanh toán → 🎁 Gửi mã giảm giá

Ở mỗi lần kiểm tra, nếu khách hàng đã thanh toán thì workflow sẽ kết thúc sớm.

Mình có thể mô tả toàn bộ quy trình này ngay trong source code mà không cần tự xây dựng cơ chế lưu trạng thái và lập lịch cho từng bước.

## 2. Điều gì xảy ra khi hàng nghìn workflow cùng gặp lỗi? {#section-2}

Giả sử hệ thống hiện có 10.000 execution được khởi tạo từ Lambda version 3, phiên bản đang chứa lỗi tính toán mã giảm giá.

Trong đó:

- 2.000 execution đang thực thi (RUNNING).
- 8.000 execution đang tạm dừng (PAUSED).

Sau khi phát hiện vấn đề, mình triển khai version 4 để sửa lỗi.

Tuy nhiên, có một điều rất dễ bị bỏ qua.

Việc deploy phiên bản mới không tự động thay thế logic của những durable execution đã được khởi tạo từ phiên bản cũ.

Điều này đồng nghĩa với việc hàng nghìn workflow trước đó vẫn có khả năng tiếp tục gửi mã giảm giá sai.

Trước khi có Bulk Stop Executions, để dừng toàn bộ những execution này, mình sẽ phải tự xây dựng một script thực hiện các công việc sau.

- Lấy danh sách execution thông qua ListDurableExecutionsByFunction.
- Lọc execution theo phiên bản và trạng thái.
- Xử lý phân trang (Pagination).
- Gọi StopDurableExecution cho từng execution.
- Xử lý throttling, retry và kiểm tra kết quả.

Với 10.000 execution, mình cần thực hiện 10.000 API request để dừng từng execution, chưa tính các request lấy danh sách và xử lý lỗi phát sinh.

Trong một tình huống cần xử lý sự cố khẩn cấp, đây là một khối lượng công việc đáng kể.

## 3. Bulk Stop Executions giải quyết vấn đề như thế nào? {#section-3}

AWS giới thiệu một API mới có tên:

👉 StopDurableExecutionsByFunction

Thông qua một API request, Lambda sẽ khởi tạo một background job để tìm kiếm và dừng những execution thỏa mãn điều kiện được chỉ định.

Tính năng này hỗ trợ ba tiêu chí lọc chính.

- Qualifier – Lọc theo phiên bản Lambda.
- ExecutionStatuses – Lọc theo trạng thái RUNNING hoặc PAUSED.
- StartedBefore – Lọc theo thời điểm khởi tạo. Mặc định là lúc Lambda nhận yêu cầu.

Với bài toán trên, mình chỉ cần yêu cầu AWS dừng những execution thuộc version 3 đang ở trạng thái RUNNING và PAUSED.

Kết quả mong muốn:

🔴 Version 3 – Dừng các execution gặp lỗi.

🟢 Version 4 – Tiếp tục hoạt động bình thường.

Nếu nhìn vào sơ đồ minh họa bên dưới, chúng ta có thể thấy sự khác biệt giữa hai cách tiếp cận.

![Sơ đồ so sánh 10.000 yêu cầu dừng riêng lẻ với một yêu cầu khởi tạo job Bulk Stop cho phiên bản 3](../../../images/3-BlogsPosted/lambda-durable-bulk-stop.png)

Trước đây, ứng dụng phải gửi 10.000 yêu cầu dừng riêng lẻ. Với Bulk Stop Executions, ứng dụng chỉ cần gửi một yêu cầu để khởi tạo tác vụ xử lý hàng loạt, Lambda xử lý các execution phù hợp ở nền. Số 10.000 là quy mô của ví dụ, còn một API request là yêu cầu khởi tạo job. Việc kiểm tra tiến độ dùng API riêng.

Điểm mình đánh giá cao ở tính năng này là khả năng giới hạn phạm vi ảnh hưởng khi xử lý sự cố, đồng thời giảm bớt lượng code phục vụ cho công việc vận hành.

## 4. Làm sao để tránh dừng nhầm execution? {#section-4}

Đây là phần mình cảm thấy khá thú vị khi tìm hiểu tính năng mới này.

Giả sử bạn chỉ muốn dừng 10.000 execution của version 3 nhưng vô tình bỏ qua điều kiện lọc phiên bản. Khi đó, cả những execution đang hoạt động bình thường của version 4 cũng có nguy cơ bị ảnh hưởng.

AWS cung cấp tùy chọn Dry Run để kiểm tra trước số lượng execution dự kiến bị tác động.

Ví dụ sử dụng AWS CLI:

```bash
aws lambda stop-durable-executions-by-function --function-name CartReminderWorkflow --qualifier 3 --execution-statuses RUNNING PAUSED --dry-run
```

Khi sử dụng tùy chọn --dry-run, AWS sẽ thực hiện việc kiểm tra và thống kê số lượng execution phù hợp mà chưa thực sự dừng chúng.

Sau đó, mình có thể sử dụng GetDurableExecutionJob để kiểm tra kết quả thông qua Job ID được trả về.

Một thông số cần quan tâm là ApproximateExecutionsToStopCount, cho biết số lượng execution ước tính sẽ bị dừng.

Sau khi xác nhận đúng phạm vi cần xử lý, mình mới thực hiện yêu cầu dừng thực tế bằng cách bỏ tùy chọn --dry-run.

Đối với những hệ thống production có hàng nghìn hoặc hàng triệu workflow, bước kiểm tra này đặc biệt hữu ích để hạn chế những sai sót trong quá trình vận hành.

## 5. Dừng execution có đồng nghĩa với việc hoàn tác mọi thứ? {#section-5}

Câu trả lời là không.

Khi một execution bị dừng, trạng thái của nó sẽ chuyển thành STOPPED và không thể tiếp tục thực thi trở lại.

Những hành động đã hoàn thành trước đó cũng không được tự động hoàn tác.

Giả sử trong 10.000 workflow gặp lỗi:

- 3.000 workflow đã gửi mã giảm giá sai.
- 7.000 workflow vẫn đang chờ gửi.

Bulk Stop có thể giúp ngăn 7.000 workflow còn lại tiếp tục gửi mã giảm giá sai nếu chúng được dừng kịp thời. Tuy nhiên, 3.000 email đã gửi vẫn tồn tại trong hộp thư của khách hàng.

Lúc này, hệ thống cần có thêm các cơ chế xử lý như:

- Thu hồi những mã giảm giá đã phát hành sai.
- Cập nhật lại trạng thái trong DynamoDB.
- Gửi email đính chính đến khách hàng.

Trong kiến trúc hệ thống phân tán (Distributed Systems), cách xử lý này thường được gọi là Compensating Transaction, tức là thực hiện một hành động khác để bù đắp cho hành động đã hoàn thành trước đó.

Đây cũng là một vấn đề mình nghĩ cần được cân nhắc ngay từ giai đoạn thiết kế các workflow dài hạn.

## 6. Một vài giới hạn cần lưu ý {#section-6}

Sau khi đọc tài liệu chính thức của AWS, mình nhận thấy có một số điểm cần lưu ý trước khi sử dụng tính năng này.

**Bulk Stop không dừng tất cả execution ngay lập tức.**

Quá trình xử lý diễn ra bất đồng bộ. Một số execution có thể hoàn thành trước khi background job xử lý đến chúng. Mỗi stop job có thể chạy tối đa 12 giờ.

**Execution đang ở trạng thái PAUSING chưa đủ điều kiện dừng.**

API hiện hỗ trợ lọc theo hai trạng thái RUNNING và PAUSED. Những execution đang chuyển trạng thái có thể chưa được xử lý trong lần chạy đó.

**Danh sách execution có tính nhất quán cuối cùng (Eventual Consistency).**

Một execution vừa được khởi tạo có thể chưa xuất hiện ngay trong danh sách. Vì vậy, sau khi job hoàn thành, AWS khuyến nghị kiểm tra lại những execution còn hoạt động.

**Hủy background job không khôi phục execution đã dừng.**

AWS cung cấp API CancelDurableExecutionJob để hủy quá trình xử lý hàng loạt. Tuy nhiên, những execution đã chuyển sang trạng thái STOPPED vẫn giữ nguyên trạng thái đó.

Với những hệ thống có nghiệp vụ quan trọng, mình sẽ cân nhắc bổ sung một Feature Flag thông qua AWS AppConfig.

Chẳng hạn, trước khi Lambda gọi Amazon SES để gửi mã giảm giá, ứng dụng sẽ kiểm tra xem tính năng gửi mã có đang được bật hay không.

Khi phát hiện sự cố, đội ngũ vận hành có thể chủ động vô hiệu hóa tính năng này trong lúc tiến hành xử lý những workflow gặp lỗi.

## 7. Bài học rút ra {#section-7}

Khi tìm hiểu về Serverless, mình thường quan tâm đến khả năng tự động mở rộng, tối ưu chi phí và giảm bớt công việc quản lý máy chủ.

Tuy nhiên, khi một hệ thống có thể tự động khởi tạo hàng nghìn workflow và mỗi workflow có thể tồn tại đến một năm, khả năng kiểm soát những workflow đang hoạt động cũng trở nên quan trọng không kém.

AWS Lambda Durable Functions giúp lập trình viên xây dựng các quy trình xử lý dài hạn dễ dàng hơn. Việc bổ sung Bulk Stop Executions giúp đội ngũ vận hành có thêm công cụ để chủ động xử lý khi những quy trình đó diễn ra ngoài dự kiến.

Qua tính năng này, mình nghĩ có một câu hỏi mà chúng ta nên đặt ra ngay từ khi thiết kế kiến trúc hệ thống.

“Nếu hệ thống có thể tự động thực hiện 100.000 tác vụ, khi phát hiện sai sót, chúng ta có thể kiểm soát và dừng những tác vụ đó nhanh đến mức nào?”

Mọi người thường thiết kế cơ chế xử lý những tình huống tương tự như thế nào trong các ứng dụng Serverless của mình?

Rất mong nhận được thêm những chia sẻ và góp ý từ mọi người!

## Tài liệu tham khảo {#references}

1. [AWS Lambda durable functions now supports stopping executions in bulk (18/12/2026)](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/)
2. [AWS Lambda – Stopping executions in bulk](https://docs.aws.amazon.com/lambda/latest/dg/durable-execution-jobs-stop.html)
3. [AWS Lambda – StopDurableExecutionsByFunction API](https://docs.aws.amazon.com/lambda/latest/api/API_StopDurableExecutionsByFunction.html)
4. [AWS Lambda Durable Functions](https://aws.amazon.com/lambda/lambda-durable-functions/)

#AWS #AWSVietnam #FirstCloudJourney #FCJ #AWSLambda #Serverless #DurableFunctions #CloudArchitecture #CloudComputing
