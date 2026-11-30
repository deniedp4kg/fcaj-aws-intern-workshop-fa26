---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Đề xuất và chốt phương án tinh gọn các dịch vụ bảo mật – lưu trữ của **SecureTable** để sát thực tế vận hành nhà hàng nhỏ và tối ưu ngân sách.
- Thẩm định thiết kế giao dịch nguyên tử (**DynamoDB Transactions**, **TTL**, **Idempotency-Key**) cho luồng đặt giữ nguyên liệu, xử lý bếp, đóng bill và kiểm kê thất thoát.
- Duyệt các Pull Request hạ tầng (vai trò Nhóm trưởng) và điều phối xử lý sự cố lộ lọt thông tin trên kho mã nguồn.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Gửi đề xuất tinh gọn kiến trúc dịch vụ AWS cho toàn nhóm thảo luận:<br>&emsp;+ Loại bỏ Amazon GuardDuty (không cần thiết với quy mô Serverless nhỏ) và AWS Secrets Manager (Lambda kết nối DynamoDB qua IAM Execution Role, không phát sinh mật khẩu tĩnh)<br>&emsp;+ Sử dụng CloudTrail Event History mặc định (90 ngày) kết hợp bảng `SecureTable-AuditLogs` riêng cho nghiệp vụ | 02/11/2026 | 02/11/2026 | [Amazon GuardDuty – Bảng giá](https://aws.amazon.com/guardduty/pricing/)<br>[AWS Secrets Manager – Bảng giá](https://aws.amazon.com/secrets-manager/pricing/)<br>[Well-Architected – Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| 3 | - Thiết kế phân tách vùng lưu trữ S3 và luồng tự động hóa báo cáo/sao lưu:<br>&emsp;+ Tách riêng bucket lưu trữ Frontend tĩnh (đọc qua CloudFront OAC) với bucket sao lưu `securetable-backup` khóa kín quyền truy cập<br>&emsp;+ Quy hoạch chính sách **S3 Lifecycle** tự động chuyển các bản xuất sao lưu sang **S3 Glacier Flexible Retrieval** và dùng **EventBridge Scheduler + Amazon SNS** gửi báo cáo định kỳ | 03/11/2026 | 03/11/2026 | [Amazon S3 – Object Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)<br>[Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| 4 | - Thẩm định cơ chế chống xung đột dữ liệu và tự động dọn phiên tạm trên DynamoDB:<br>&emsp;+ Áp dụng **DynamoDB Transactions** và điều kiện cập nhật khi khách đặt món đồng thời nhằm giữ đúng lượng nguyên liệu tồn kho<br>&emsp;+ Bật **Time to Live (TTL)** trên bảng `SecureTable-GuestSessions` (`expires_at`) và `SecureTable-Idempotency` (`ttl`), đồng thời nhắc rõ quy tắc Lambda vẫn phải tự kiểm tra hạn phiên vì TTL xóa bất đồng bộ | 04/11/2026 | 04/11/2026 | [DynamoDB – Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[DynamoDB – Time to Live (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |
| 5 | - Rà soát đặc tả chi tiết nghiệp vụ kho nguyên liệu và luồng đóng hóa đơn:<br>&emsp;+ Kiểm tra luồng chuyển trạng thái bàn (`FREE` ↔ `OCCUPIED`) và hóa đơn (`OPEN` → `CLOSING` → hoàn tất đóng bill và giải phóng bàn)<br>&emsp;+ Kiểm tra luồng nhập kho (`InventoryReceipts`), điều chỉnh phiếu nhập (`InventoryCorrections`), kiểm đếm cuối ngày (`InventoryCounts`) và lược bỏ phần quản lý ca làm nhân sự không trọng tâm | 05/11/2026 | 05/11/2026 | [Well-Architected – Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) |
| 6 | - Review các Pull Request trên repo nhóm và điều phối xử lý sự cố bảo mật:<br>&emsp;+ Yêu cầu thu hồi và xoay vòng ngay IAM Access Key vô tình xuất hiện trong ảnh chụp màn hình cấu hình<br>&emsp;+ Phối hợp làm sạch lịch sử Git để gỡ các file khảo sát `.xlsx` chứa thông tin người trả lời thật và siết chặt quy tắc `.gitignore` | 06/11/2026 | 06/11/2026 | [GitHub – Xóa dữ liệu nhạy cảm khỏi repo](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)<br>[AWS Docs – Quản lý Access Key](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)<br>[Gitleaks](https://github.com/gitleaks/gitleaks) |

### Kết quả đạt được tuần 8:

- Tinh gọn thành công kiến trúc **SecureTable**: cắt bỏ GuardDuty và Secrets Manager dư thừa, tách riêng bucket S3 Frontend và `securetable-backup` (kèm Lifecycle sang S3 Glacier Flexible Retrieval) để cô lập dữ liệu nhạy cảm.
- Củng cố tính toàn vẹn dữ liệu nghiệp vụ bằng bộ ba cơ chế: **DynamoDB Transactions** khi đặt giữ/trừ nguyên liệu, **Idempotency-Key** chống gửi trùng request và **TTL** kết hợp kiểm tra thời hạn phiên tại Lambda cho `GuestSessions`.
- Giữ vững quy trình duyệt code trước khi merge vào `main` và khắc phục triệt để sự cố lộ key/file khảo sát ngay trong ngày.
