---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Đánh giá cơ chế bảo mật từ hệ thống chuỗi bếp – cửa hàng tham khảo (`CenFraMS`) để rút ra các yêu cầu kiểm soát truy vết và chống gian lận cho dự án của nhóm.
- Thực hành quy trình sao lưu/phục hồi dữ liệu với AWS Backup và giám sát tập trung bằng Amazon CloudWatch.
- Khởi thảo cấu trúc **Proposal** cho đề tài **SecureTable** (quản lý nguyên liệu & gọi món qua mã QR tại bàn) và thiết lập cơ chế phân chia công việc cho nhóm 4 thành viên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát mã nguồn tham khảo *CenFraMS* dưới góc độ bảo mật ứng dụng:<br>&emsp;+ Ghi nhận các lớp sẵn có (JWT, RBAC, BCrypt, S3) và chỉ ra khoảng trống đối với quán ăn nhỏ: thiếu kiểm soát phiên đặt món tại bàn, chưa có tường lửa WAF và thiếu bảng nhật ký nghiệp vụ (`AuditLogs`) độc lập để đối chiếu sai lệch tồn kho | 19/10/2026 | 19/10/2026 | [OWASP API Security Top 10](https://owasp.org/API-Security/)<br>[Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) |
| 3 | - Phác thảo đề cương **Bản đề xuất (Proposal)** cho hệ thống **SecureTable** tại Region `ap-southeast-1`:<br>&emsp;+ Xác định 5 nhóm đối tượng tương tác: `Guest` (quét QR tại bàn gọi món không cần tạo tài khoản), `Reception`, `Kitchen`, `Inventory` và `Admin`<br>&emsp;+ Định hình cấu trúc bản ghi `AuditLogs` phục vụ truy vết các thay đổi nhạy cảm về nguyên liệu và hóa đơn | 20/10/2026 | 20/10/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) |
| 4 | - Thực hành giám sát vận hành và thiết lập cảnh báo với Amazon CloudWatch:<br>&emsp;+ Tập trung nhật ký ứng dụng về CloudWatch Log Groups để tra cứu lỗi thực thi<br>&emsp;+ Khởi tạo Custom Metric và cấu hình CloudWatch Alarm gửi cảnh báo qua SNS khi phát sinh lỗi | 21/10/2026 | 21/10/2026 | [000085 – CloudWatch Logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/)<br>[000085 – Custom Metrics](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-2-cloudwatch-metric/)<br>[000085 – CloudWatch Alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| 5 | - Thực hành chiến lược sao lưu và phục hồi dữ liệu với AWS Backup:<br>&emsp;+ Thiết lập lịch Backup Plan tự động, bật thông báo trạng thái job sao lưu<br>&emsp;+ Thực hiện diễn tập khôi phục dữ liệu (Restore Test) và phân tích mối quan hệ giữa chi phí lưu trữ dài hạn và thời gian khôi phục (RPO/RTO) | 22/10/2026 | 22/10/2026 | [000013 – Tổng quan AWS Backup](https://000013.awsfcaj.com/1-introduce/)<br>[000013 – Tạo Backup Plan](https://000013.awsfcaj.com/3-createbackupplan/)<br>[000013 – Bật thông báo Backup](https://000013.awsfcaj.com/4-enablenoti/)<br>[000013 – Kiểm thử Restore](https://000013.awsfcaj.com/5-testrestore/) |
| 6 | - Họp điều phối nhóm 4 thành viên để chốt phạm vi MVP khả thi trong 8 tuần:<br>&emsp;+ Phân tách 4 vai trò phụ trách (Backend, Frontend, Cloud/Infra, AppSec/Project Lead)<br>&emsp;+ Quyết định loại bỏ độ phức tạp của mô hình bếp trung tâm đa chi nhánh để tập trung sâu vào đồng bộ đặt món QR – bếp – đặt giữ/trừ nguyên liệu – hóa đơn tại một nhà hàng quy mô nhỏ | 23/10/2026 | 23/10/2026 | [AWS Well-Architected – Operational Excellence](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html) |

### Kết quả đạt được tuần 6:

- Xác định rõ bộ yêu cầu bảo mật cốt lõi cho **SecureTable**: tách biệt luồng khách quét mã QR không cần tài khoản với luồng nhân viên đăng nhập qua Cognito, phân quyền chặt tại backend và lưu vết `AuditLogs` nghiệp vụ.
- Nắm vững cách kết hợp CloudWatch Logs/Alarms với SNS và quy trình kiểm chứng phục hồi sao lưu trên AWS.
- Hình thành khung **Proposal** đầu tiên và thống nhất thu gọn phạm vi dự án về mô hình nhà hàng nhỏ (khoảng 10 bàn) để cả 4 thành viên có thể triển khai sâu và kiểm thử trọn vẹn trên nền tảng AWS.
