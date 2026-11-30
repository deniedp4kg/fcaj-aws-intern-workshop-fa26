---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Gia cố cấu hình **CloudFront Behaviors** (tắt lưu đệm trên nhánh API `/v1/*`), bật **API Gateway Access Logging** ẩn thông tin phiên và thiết lập **CloudWatch Alarms** gửi cảnh báo qua SNS.
- Thực hiện kiểm thử tích hợp đầu-cuối (E2E) và đối chứng bảo mật **Trước / Sau khi bật chặn AWS WAF** trên CloudFront, đồng thời đối chiếu truy vết kép giữa **AWS CloudTrail** và **SecureTable Audit Dashboard**.
- Biên soạn 3 bài blog kỹ thuật kèm sơ đồ kiến trúc chia sẻ lên cộng đồng AWS Study Group VN và chuẩn bị sản phẩm Demo của nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra bảo mật tầng phân phối **S3 + CloudFront** và bật nhật ký truy cập API:<br>&emsp;+ Xác nhận S3 Frontend bật `Block all public access` (chỉ đọc qua OAC), Behavior `/v1/*` đặt `CachingDisabled` và `AllViewerExceptHostHeader` để không lưu cache Guest Session hay dữ liệu nội bộ<br>&emsp;+ Bật Access Logging JSON cho `SecureTable-API` (stage `dev`, retention 14 ngày, loại bỏ header `Authorization`/body) và gắn CloudWatch Alarms (`SecureTable-Ordering-Errors`, `SecureTable-Kitchen-Errors`) vào SNS `SecureTable-SystemAlerts` | 23/11/2026 | 23/11/2026 | [CloudFront – Giới hạn truy cập S3 bằng OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[API Gateway – Thiết lập CloudWatch Logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| 3 | - Thực thi **Kiểm thử bảo mật Vòng 1 (Pre-WAF)** trên cả luồng Staff và luồng Guest QR:<br>&emsp;+ Xác minh gọi Staff API không có token hoặc sửa JWT bị từ chối `401`, đăng nhập `RECEPTION`/`KITCHEN` gọi chéo chức năng ngoài quyền bị Lambda chặn `403`<br>&emsp;+ Kiểm chứng vòng đời phiên QR bàn `T01`: quét QR trước khi mở bill bị chặn; đặt món khi bill `OPEN` giữ nguyên liệu chuẩn xác; sau khi đóng bill, dùng lại Guest Session cũ tiếp tục bị từ chối | 24/11/2026 | 24/11/2026 | [000135 – Kiểm thử API bằng Postman](https://000135.awsfcaj.com/3-test-api-by-postman/)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| 4 | - Cấu hình **AWS WAF Web ACL** trên CloudFront (Global) và chạy **Kiểm thử đối chứng Vòng 2 (Post-WAF)**:<br>&emsp;+ Quan sát lưu lượng hợp lệ ở chế độ `Count` (tránh chặn nhầm thiết bị dùng chung Wi-Fi quán) rồi chuyển sang `Block` để chạy lại bộ mẫu SQLi, XSS, Path Traversal và Rate Limit<br>&emsp;+ Ghi nhận phản hồi chặn `403 Forbidden`, số liệu `Allowed`/`Blocked` trên WAF Traffic Overview và phân tích ranh giới bảo vệ nếu endpoint `execute-api` còn mở trực tiếp | 25/11/2026 | 25/11/2026 | [000026 – Kiểm thử luật WAF](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – Nhật ký WAF](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[OWASP ZAP](https://www.zaproxy.org) |
| 5 | - Đối chiếu truy vết hai tầng và kiểm thử tích hợp đầu-cuối (E2E) toàn hệ thống:<br>&emsp;+ Đối chiếu **CloudTrail Event History** (90 ngày management events) với **Audit Dashboard** (`SecureTable-AuditLogs`) và xác nhận các job `DynamoDB → Exports to S3` của `SecureTable-Backup` đạt trạng thái `COMPLETED`<br>&emsp;+ Phối hợp kiểm thử trọn luồng Customer → Kitchen → Reception Billing → Inventory → Report email để ghi hình video Demo sản phẩm | 26/11/2026 | 26/11/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[000135 – Kiểm thử tích hợp Frontend](https://000135.awsfcaj.com/4-test-front-end/) |
| 6 | - Biên soạn 3 bài blog kỹ thuật kèm sơ đồ kiến trúc tự vẽ chia sẻ trên cộng đồng AWS Study Group VN:<br>&emsp;+ Bài 1: Tách mật khẩu khỏi `Environment Variables` của Lambda bằng Parameter Store / Secrets Manager + Extension cache<br>&emsp;+ Bài 2: Xử lý bẫy `Never expire` và phí Ingestion trên CloudWatch Logs<br>&emsp;+ Bài 3: Bảo vệ S3 private bằng CloudFront OAC thay vì mở public bucket | 27/11/2026 | 27/11/2026 | [Parameter Store Lambda Extension](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)<br>[CloudWatch Logs Classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)<br>[AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj) |

### Kết quả đạt được tuần 11:

- Khóa kín tầng phân phối và giám sát vận hành: S3 chỉ đọc qua CloudFront OAC, nhánh `/v1/*` tắt cache hoàn toàn, API Gateway Access Logs ghi vết an toàn 14 ngày không lộ token và CloudWatch Alarms kết nối tới `SecureTable-SystemAlerts`.
- Hoàn tất cả 2 vòng kiểm thử bảo mật **Trước & Sau khi bật AWS WAF**, xác nhận cơ chế khóa phiên QR theo hóa đơn mở, phân quyền 4 nhóm Cognito, chặn lọc SQLi/XSS `403` tại biên và đối chiếu thành công giữa CloudTrail Event History với Audit Dashboard.
- Hoàn thành 3 bài blog kỹ thuật kèm sơ đồ kiến trúc gửi đăng lên cộng đồng AWS Study Group VN và chạy thông suốt kịch bản E2E phục vụ Demo dự án.
