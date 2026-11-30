---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Gia cố cấu hình **CloudFront Behaviors** (chống lưu đệm dữ liệu API nhạy cảm), bật **API Gateway Access Logging** ẩn thông tin phiên và thiết lập **CloudWatch Alarms** gửi cảnh báo qua SNS.
- Thực hiện **Kiểm thử Hệ thống E2E & Kiểm thử bảo mật Vòng 1 (Trước khi bật chặn trên AWS WAF)** để kiểm chứng phân quyền, khóa phiên QR và thu thập bằng chứng cơ sở.
- Cấu hình tập luật **AWS WAF** trên phạm vi Global/CloudFront (quan sát ở chế độ `Count` trước khi chuyển sang `Block`) và khởi tạo trang báo cáo Hugo cá nhân.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra bảo mật tầng phân phối **S3 + CloudFront** trên môi trường triển khai:<br>&emsp;+ Xác nhận bucket frontend bật `Block all public access` và chỉ cho phép CloudFront đọc qua OAC<br>&emsp;+ Kiểm tra 2 CloudFront Behaviors: `Default (*)` ép `Redirect HTTP to HTTPS` về S3 Origin, còn nhánh `/v1/*` trỏ về API Gateway bắt buộc đặt `CachingDisabled` và `AllViewerExceptHostHeader` để tuyệt đối không lưu cache Guest Session hay dữ liệu nội bộ | 23/11/2026 | 23/11/2026 | [CloudFront – Giới hạn truy cập S3 bằng OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[000137 – Tạo CloudFront Distribution](https://000137.awsfcaj.com/4-create-cloud-front/) |
| 3 | - Bật **Access Logging** cho `SecureTable-API` (stage `dev`) và thiết lập cảnh báo vận hành:<br>&emsp;+ Tạo IAM Role riêng cho API Gateway gắn `AmazonAPIGatewayPushToCloudWatchLogs`, ghi log JSON vào `/aws/apigateway/SecureTable-API-dev-access` (retention 14 ngày), chủ động loại bỏ header `Authorization` và body khỏi bản ghi log<br>&emsp;+ Tạo SNS Topic `SecureTable-SystemAlerts` và gắn CloudWatch Alarms (`SecureTable-Ordering-Errors`, `SecureTable-Kitchen-Errors`) theo dõi lỗi thực thi Lambda | 24/11/2026 | 24/11/2026 | [API Gateway – Thiết lập CloudWatch Logging](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| 4 | - Thực thi **Kiểm thử bảo mật Vòng 1 (Pre-WAF)** trên cả luồng Staff và luồng Guest QR:<br>&emsp;+ Xác minh gọi Staff API không có token hoặc sửa JWT bị từ chối `401`, đăng nhập tài khoản `RECEPTION`/`KITCHEN` gọi chéo chức năng ngoài quyền bị Lambda chặn `403`<br>&emsp;+ Kiểm chứng an toàn phiên QR bàn `T01`: quét QR trước khi Lễ tân mở bill bị từ chối; đặt món khi bill `OPEN` ghi nhận giữ nguyên liệu chuẩn xác; sau khi Lễ tân đóng bill, dùng lại Guest Session cũ tiếp tục bị hệ thống từ chối | 25/11/2026 | 25/11/2026 | [000135 – Kiểm thử API bằng Postman](https://000135.awsfcaj.com/3-test-api-by-postman/)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| 5 | - Ghi nhận baseline tấn công web khi chưa chặn WAF và cấu hình **AWS WAF Web ACL** trên CloudFront (phạm vi Global / `us-east-1`):<br>&emsp;+ Ghi lại bằng chứng các mẫu SQLi, XSS và chuỗi request tần suất cao đi tới tầng API khi chưa kích hoạt luật chặn<br>&emsp;+ Gắn Web ACL vào CloudFront distribution, bật chế độ `Count` quan sát lưu lượng hợp lệ (tránh chặn nhầm các máy nhân viên/khách dùng chung Wi-Fi quán) trước khi chuyển sang `Block` cho Vòng 2 | 26/11/2026 | 26/11/2026 | [000026 – AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)<br>[AWS WAF – Rate-based Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html) |
| 6 | - Chạy kiểm thử tích hợp đầu-cuối (E2E) toàn nhóm và dựng khung báo cáo cá nhân:<br>&emsp;+ Kiểm tra trọn luồng Customer → Kitchen (`Complete`/`Reject`) → Reception Billing → Inventory nhập kho → `SecureTable-Report` gửi mail → `SecureTable-Backup` chạy thử `dry_run`<br>&emsp;+ Fork repo mẫu Hugo của FCAJ (`fcaj-aws-intern-workshop-fa26`) để chuẩn bị xuất bản báo cáo thực tập trên GitHub Pages | 27/11/2026 | 27/11/2026 | [000135 – Kiểm thử tích hợp Frontend](https://000135.awsfcaj.com/4-test-front-end/)<br>[FCAJ – Mẫu báo cáo thực tập](https://workshop-sample.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 11:

- Khóa kín bề mặt phân phối và giám sát API: S3 chặn hoàn toàn truy cập công khai ngoài OAC, nhánh `/v1/*` tắt cache tuyệt đối trên CloudFront, API Gateway Access Logs ghi vết an toàn không lộ token (lưu 14 ngày) và CloudWatch Alarms kết nối thành công tới `SecureTable-SystemAlerts`.
- Xác nhận cơ chế khóa phiên QR theo vòng đời hóa đơn hoạt động đúng thiết kế (chặn đặt món trước khi mở bill và vô hiệu hóa phiên ngay sau khi đóng bill) cùng phân quyền 4 nhóm Cognito chuẩn xác.
- Thu thập đầy đủ bộ minh chứng cơ sở Vòng 1 (Pre-WAF) và liên kết sẵn sàng AWS WAF Web ACL trên CloudFront để bước vào kiểm thử đối chứng Vòng 2.
