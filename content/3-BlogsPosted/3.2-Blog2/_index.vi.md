---
title: "Blog 2"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# HÓA ĐƠN CLOUDWATCH LOGS CAO HƠN CẢ TIỀN CHẠY LAMBDA? COI CHỪNG MẶC ĐỊNH NEVER EXPIRE

> Bài viết đã đăng trên cộng đồng AWS Study Group VN: [Xem bài đăng gốc trên Facebook](https://www.facebook.com/photo/?fbid=1881850276335941&set=gm.2353571818741110&idorvanity=660548818043427) · Tác giả: **Đỗ Thuận Phát**

![Chặn hóa đơn CloudWatch Logs phình to vì Never expire|850](/images/3-BlogsPosted/blog2-cloudwatch-logs.png)

Nhiều dự án Serverless chạy rất tiết kiệm ở phần compute: Lambda chỉ tốn vài USD mỗi tháng. Nhưng đến tháng thứ sáu, mở Cost Explorer lên lại thấy dòng **CloudWatch** đứng đầu hóa đơn. Nguyên nhân thường đến từ hai thói quen rất phổ biến: in toàn bộ dữ liệu debug ra log và để nguyên cấu hình lưu trữ mặc định của AWS.

Bài này mình tổng hợp cách CloudWatch Logs tính tiền, vì sao chỉ đặt thời hạn xóa thôi là chưa đủ, và kiến trúc quản lý log gọn nhẹ cho hệ thống vừa và nhỏ. Đọc xong, bạn sẽ biết chỗ nào đang đốt tiền và cách kiểm tra lại tài khoản của mình ngay lập tức.

---

### 1. Vấn đề: Mặc định lưu vĩnh viễn và phí nhập log rất cao

- Khi một hàm Lambda chạy lần đầu, AWS tự tạo một Log Group tương ứng với thiết lập `Retention` (thời hạn lưu trữ) là **Never expire**. Log từ hai năm trước vẫn nằm đó và bị tính tiền hàng tháng.
- Thói quen in cả object `event`, response JSON dài hàng chục KB hoặc để mức log `DEBUG` trên môi trường thật làm dung lượng log tăng vọt theo số lượng request.
- Nhiều bạn bất ngờ khi biết phí đắt nhất của CloudWatch Logs không phải tiền lưu trữ (*Storage*), mà là tiền **nhập dữ liệu vào (*Data Ingestion*)**. Ở region Singapore, phí nhập log đắt gấp hơn 20 lần phí lưu trữ mỗi GB.

---

### 2. Khái niệm cơ bản

- **Log Group và Log Stream:** Log Group giống như một thư mục chứa toàn bộ log của một hàm Lambda hoặc một service. Bên trong nó có nhiều Log Stream tương ứng với từng phiên chạy.
- **Retention Policy:** Chính sách tự động xóa log cũ sau một số ngày định trước (ví dụ 7, 14, 30 hoặc 90 ngày) thay vì giữ vĩnh viễn.
- **Log Class:** CloudWatch Logs chia hai hạng chính là **Standard** (đầy đủ tính năng như Metric Filter, Subscription Filter, Live Tail) và **Infrequent Access** (phí nhập log rẻ hơn một nửa nhưng cắt bớt các tính năng nâng cao đó).
- **Structured Logging:** Ghi log theo định dạng JSON có trường rõ ràng (`level`, `requestId`, `message`) thay vì chuỗi chữ rời rạc, giúp lọc lỗi nhanh và giảm log rác.

Hình dung thế này: CloudWatch Logs giống như dịch vụ chuyển phát và gửi đồ tại trung tâm thương mại. Phí nhận hàng qua cửa (*Ingestion*) rất cao, còn phí gửi tủ (*Storage*) thấp hơn nhưng nếu bạn không bao giờ dọn tủ (*Never expire*) thì số tủ thuê cứ phình to mãi theo năm tháng.

---

### 3. Kiến trúc quản lý Log gọn gàng (xem sơ đồ)

- **①** Ứng dụng (Lambda hoặc container) xuất log dạng JSON ngắn gọn, điều khiển mức log bằng biến môi trường (môi trường thật chỉ ghi `INFO`, `WARN` và `ERROR`; tắt hoàn toàn `DEBUG`).
- **②** Log đi vào CloudWatch Log Group đã được khai báo trước bằng IaC với `Retention` rõ ràng (7 đến 14 ngày cho `dev`, 30 ngày cho `prod`). Với những dịch vụ chỉ cần xem lại log khi có sự cố và không dùng Metric Filter, cân nhắc lớp **Infrequent Access** ngay lúc tạo.
- **③** Chỉ tạo **Metric Filter** và **CloudWatch Alarm** trên các dòng log lỗi quan trọng để cảnh báo sự cố kịp thời.
- **④** Nếu có yêu cầu giữ log từ 6 tháng đến nhiều năm để kiểm toán, dùng **Subscription Filter** đẩy log sang **Amazon S3** kết hợp Lifecycle rule chuyển xuống tầng lưu trữ lạnh như Glacier thay vì giữ trên CloudWatch.

Đoạn khai báo Log Group có sẵn thời hạn lưu 30 ngày trong AWS SAM / CloudFormation để tránh Lambda tự tạo Log Group mặc định:

```yaml
Resources:
  OrderWorkerLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /aws/lambda/my-app-order-worker
      RetentionInDays: 30
```

---

### 4. Chi phí: So sánh trước và sau khi tối ưu

Ví dụ một hệ thống sinh ra **100 GB log mỗi tháng** tại region Singapore (`ap-southeast-1`, tham khảo tháng 11/2026):

- **Chưa tối ưu** *(ghi nhiều log `DEBUG`, để `Never expire`)*:
  - Phí nhập log lớp Standard (~0,70 USD/GB): `100 GB × 0,70 = 70 USD/tháng`
  - Phí lưu trữ (~0,03 USD/GB-tháng): sau 12 tháng tích lũy 1.200 GB, riêng tiền lưu trữ tháng thứ 12 là `1.200 × 0,03 = 36 USD/tháng` và còn tiếp tục tăng
  - **Tổng tháng thứ 12 lên tới ~106 USD**
- **Sau khi tắt log `DEBUG` và cắt payload thừa** *(giảm 70% dung lượng, còn 30 GB/tháng)* kết hợp đặt **Retention 30 ngày**:
  - Phí nhập log: `30 GB × 0,70 = 21 USD/tháng`
  - Phí lưu trữ (luôn giữ xoay vòng quanh mức 30 GB): `30 × 0,03 = 0,9 USD/tháng`
  - **Tổng còn khoảng 21,9 USD/tháng** *(giảm gần 80% so với tháng thứ 12 ở trên)*

Nếu cần lưu dài hạn, **S3 Standard** ở Singapore có giá `0,025 USD/GB-tháng` và còn rẻ hơn nhiều lần khi chuyển sang các tầng lưu trữ lạnh như **S3 Glacier**.

**Chi phí ẩn cần tránh:**
- Chạy truy vấn **CloudWatch Logs Insights** trên khoảng thời gian quá rộng (ví dụ quét 30 ngày trên Log Group hàng trăm GB) — dịch vụ này tính phí theo số GB dữ liệu được quét.
- Quên tắt Access Logging chi tiết ở API Gateway hoặc VPC Flow Logs sau khi debug xong trên môi trường `dev`.

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp

- **Đặt Retention rồi nhưng hóa đơn tháng sau giảm không đáng kể:** Tưởng mình cấu hình sai, trong khi thủ phạm thật là phí **Ingestion**. Phải giảm dung lượng log in ra từ chính mã nguồn ứng dụng.
- **Để Lambda tự tạo Log Group thay vì tạo sẵn trong code hạ tầng:** Nếu bạn xóa hàm hoặc tạo môi trường mới, Log Group tự sinh lại quay về `Never expire`.
- **Nhầm rằng có thể chuyển đổi Log Class của Log Group đang chạy:** Lớp `Infrequent Access` hiện chỉ chọn được tại thời điểm tạo mới Log Group, và nó không hỗ trợ Metric Filter, Subscription Filter hay Live Tail.
- **In nguyên request hoặc header ra log để dễ debug:** Vô tình đẩy mật khẩu, JWT token hoặc số điện thoại khách hàng vào CloudWatch Logs dưới dạng văn bản thuần.
- **Bỏ sót Log Group của các hàm test cũ đã xóa:** Khi xóa một hàm Lambda, Log Group của nó không tự biến mất theo mà vẫn nằm lại và tiếp tục tính phí lưu trữ.

---

### 6. Kiểm chứng thế nào?

- Chạy lệnh AWS CLI:
  ```bash
  aws logs describe-log-groups --query "logGroups[?!retentionInDays].logGroupName"
  ```
  Kết quả trả về danh sách rỗng chứng tỏ không còn Log Group nào bị để `Never expire`.
- Gọi một API trên môi trường `dev` với biến `LOG_LEVEL=INFO` → kiểm tra Log Stream xác nhận các dòng `DEBUG` đã biến mất và log xuất ra đúng cấu trúc JSON.
- Tìm kiếm thử các từ khóa nhạy cảm như `Authorization`, `Bearer`, `password` trong log mẫu → kết quả phải không có dòng nào khớp.
- Sau 1 tuần áp dụng, mở **Cost Explorer** lọc theo dịch vụ CloudWatch và Usage Type liên quan đến `DataProcessing-Bytes` (Ingestion) để đối chiếu dung lượng log giảm xuống bao nhiêu phần trăm.

---

### Tóm tắt 3 dòng

- Phí đắt nhất của CloudWatch Logs là **phí nhập log (Ingestion)**, không phải chỉ là phí lưu trữ.
- Luôn khai báo Log Group sẵn với `Retention` rõ ràng và tắt log `DEBUG` thừa trên môi trường thật.
- Log cần giữ lâu dài để đối soát thì đẩy sang **S3** thay vì để tích tụ vĩnh viễn trên CloudWatch.

---

### Tài liệu tham khảo

- [Working with Log Groups and Log Streams – Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)
- [CloudWatch Logs Log Classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [Sending AWS Lambda logs to CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)

*Lưu ý: Đây là kiến trúc quản lý log đề xuất, ví dụ 100 GB/tháng là số giả định để minh họa công thức tính; các mức giá tham chiếu tại region Singapore (`ap-southeast-1`) tháng 11/2026.*
