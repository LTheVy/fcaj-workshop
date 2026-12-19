---
title: "Blog 1"
date: 2026-11-26T21:38:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## 3 ngộ nhận về chi phí Serverless trên AWS khiến hóa đơn phình to mà ít người để ý

### Thông tin đăng bài

- **Tác giả** · Khắc Dương
- **Ngày đăng** · 26/11/2026, 21:38
- **Cộng đồng** · AWS Study Group VN
- [Xem bài gốc trên Facebook](https://www.facebook.com/photo?fbid=1889135055852603&set=gm.2350424465722512&idorvanity=660548818043427)

## Nội dung chính

Serverless tính phí theo mức sử dụng. Cấu hình mặc định và tối ưu theo cảm tính vẫn có thể khiến hóa đơn tăng. Bài viết rà soát ba tầng Compute, Database và Storage.

### 1. Cấp càng ít RAM cho Lambda càng tiết kiệm

Mức 128 MB hay 256 MB có vẻ rẻ vì cấp ít bộ nhớ. Tuy nhiên, chi phí compute phụ thuộc vào bộ nhớ đã cấp và thời gian tính phí. Lambda cũng phân bổ CPU theo mức bộ nhớ. Hãy dùng AWS Lambda Power Tuning để so sánh độ trễ và chi phí trên cùng workload.

Trong ví dụ của bài, thời gian chạy giảm từ **1.800 ms ở 256 MB** xuống **350 ms ở 1.024 MB**, tức nhanh hơn khoảng **5,1 lần**. Sơ đồ gốc ghi mức giảm compute 28%. Phép nhân trực tiếp bộ nhớ × thời gian từ hai cấu hình cho kết quả giảm khoảng **22,2% GB-giây**. Cần bảng đo và giả định giá để đối chiếu mức 28%.

### 2. Giữ phản hồi cũ mãi hoặc dùng Lambda quét để xóa

Thay vì chạy cron job Scan + Delete và chịu chi phí đọc, ghi, chạy Lambda, bài viết dùng DynamoDB Time to Live. Mỗi bản ghi có thuộc tính **ExpireAt** theo Unix epoch tính bằng giây và thời hạn **180 ngày**. DynamoDB tự xóa bất đồng bộ các mục hết hạn. Các mục có thể còn xuất hiện trong một khoảng thời gian, vì vậy ứng dụng cần lọc theo thời hạn khi điều đó ảnh hưởng đến kết quả. TTL không tiêu thụ write throughput ở Region thực hiện xóa. Với Global Tables, các bản sao có thể phát sinh phí ghi sao chép.

Bài viết dùng **0,25 USD/GB/tháng** làm giá lưu trữ ví dụ và báo cáo **45%** dung lượng giảm cho tập dữ liệu của tác giả. Đơn giá cần đối chiếu với Region và lớp bảng.

### 3. Để toàn bộ tệp ở S3 Standard

Tệp đính kèm ít được mở lại sau 30 ngày. Bài viết dùng S3 Lifecycle để giữ tệp ở Standard trong ngày 0–30, chuyển sang Standard-IA từ ngày 30, Glacier Instant Retrieval từ ngày 90 và áp dụng Expiration sau ngày 365. Giá ví dụ Standard là **0,025 USD/GB/tháng**. Ước tính trong sơ đồ là khoảng **45%** cho Standard-IA và **80%** cho Glacier Instant Retrieval so với mức lưu trữ tham chiếu.

Cần tính phí chuyển lớp, truy xuất, kích thước tối thiểu và thời gian lưu tối thiểu. Với bucket có versioning, cần quy tắc cho phiên bản cũ nếu muốn dọn chúng. Các mức giảm **52% chi phí S3** và **38,5% tổng chi phí** là số tác giả nêu cho ví dụ, phụ thuộc vào phân bổ chi phí và mẫu truy cập thực tế.

## Sơ đồ minh họa

![Sơ đồ tối ưu chi phí theo ba tầng Compute, Database và Storage](../../../images/3-BlogsPosted/serverless-cost-optimization.png)

## Tài liệu tham khảo

1. [AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)
2. [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning)
3. [DynamoDB Time to Live](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
4. [Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
