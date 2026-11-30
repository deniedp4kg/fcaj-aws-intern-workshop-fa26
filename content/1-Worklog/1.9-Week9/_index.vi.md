---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Xây dựng Mô hình hóa mối đe dọa (**STRIDE Threat Model**) trên toàn bộ luồng Guest QR, Staff Cognito và luồng tự động hóa của **SecureTable**.
- Lập ma trận phân quyền RBAC ánh xạ giữa 5 nhóm người dùng với **8 hàm AWS Lambda** và **18 bảng DynamoDB**.
- Rà soát chính sách **IAM Least Privilege** (Execution Role & Inline Policy) cho từng Lambda để không hàm nào có quyền vượt phạm vi nghiệp vụ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Vẽ sơ đồ luồng dữ liệu (Data Flow Diagram) và đánh dấu các ranh giới tin cậy:<br>&emsp;+ Phân tách rõ đường đi của khách (`Guest → CloudFront → API Gateway /v1/guest/* → GuestServices/Ordering`) và nhân viên (`Staff → Cognito SecureTable-Staff → API Gateway + SecureTableStaffAuthorizer → Lambda`) | 09/11/2026 | 09/11/2026 | [OWASP Top 10:2025](https://owasp.org/Top10/2025/)<br>[OWASP API Security Top 10](https://owasp.org/API-Security/)<br>[Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org) |
| 3 | - Lập bảng phân tích mối đe dọa **STRIDE** đồng bộ với mục *Rủi ro* trong Proposal:<br>&emsp;+ Nhóm nguy cơ bên ngoài: sao chép mã QR tĩnh đặt đơn từ xa, sửa đổi giá tiền trong request, gọi trực tiếp URL `execute-api` mặc định để bỏ qua Web ACL trên CloudFront<br>&emsp;+ Nhóm nguy cơ nội bộ: sửa phiếu nhập kho không lưu vết, đóng bill sai quy trình hoặc thao túng tồn kho | 10/11/2026 | 10/11/2026 | [Threat Composer (AWS Labs)](https://github.com/awslabs/threat-composer)<br>[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) |
| 4 | - Thiết kế **Ma trận phân quyền RBAC** trên 8 cụm Lambda nghiệp vụ:<br>&emsp;+ Khóa chặt quyền gọi API giữa `Guest` (chỉ có hiệu lực khi bàn `OCCUPIED` & bill `OPEN`) và 4 Cognito Groups (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`)<br>&emsp;+ Đối chiếu phạm vi truy cập trên toàn bộ **18 bảng DynamoDB** (gồm `Tables`, `Bills`, `Orders`, `OrderItems` kèm 2 GSI, `MenuItems`, `Ingredients`, các bảng `Inventory*`, `FinanceLedger`, `AuditLogs`, `GuestSessions`, `Idempotency`, `PendingByIngredient`, `NotificationOutbox`, `ReportDispatch`) | 11/11/2026 | 11/11/2026 | [Cognito – User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html)<br>[OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) |
| 5 | - Rà soát **IAM Execution Role & Inline Policy** của cả 8 hàm Lambda (`SecureTable-GuestServices`, `Ordering`, `Reception`, `Kitchen`, `AdminDashboard`, `Inventory`, `Report`, `Backup`):<br>&emsp;+ Đảm bảo mỗi Lambda chỉ có quyền đọc/ghi trên đúng bảng DynamoDB cần thiết thay vì cấp `dynamodb:*`<br>&emsp;+ Kiểm tra đặc biệt quyền S3 của `SecureTable-Backup` (`s3:PutObject`, `s3:PutObjectAcl`, `s3:AbortMultipartUpload` khớp đúng bucket và `BACKUP_PREFIX` `arn:aws:s3:::securetable-backup/securetable/weekly/*`) để tránh lỗi job DynamoDB Export bị `FAILED` ngầm do `AccessDenied` | 12/11/2026 | 12/11/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[DynamoDB – Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| 6 | - Soạn **Checklist Review Code Bảo mật** và rà soát chéo cùng Backend:<br>&emsp;+ Bắt buộc kiểm tra `cognito:groups` trong từng hàm Staff Lambda (không ỷ lại vào chuyển hướng giao diện hay chỉ riêng Authorizer), tra giá món từ `SecureTable-MenuItems` phía server và ẩn chi tiết lỗi runtime khỏi phản hồi JSON | 13/11/2026 | 13/11/2026 | [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)<br>[Powertools for AWS Lambda (Python)](https://docs.powertools.aws.dev/lambda/python/latest/) |

### Kết quả đạt được tuần 9:

- Hoàn thiện tài liệu **STRIDE Threat Model** bao quát cả bề mặt tấn công API/QR bên ngoài lẫn rủi ro gian lận vận hành nội bộ, khớp hoàn toàn với định hướng kiến trúc trong Proposal của nhóm.
- Lập xong ma trận kiểm soát truy cập xuyên suốt từ 5 nhóm người dùng → 8 hàm Lambda → 18 bảng DynamoDB On-Demand.
- Rà soát chặt chẽ **IAM Least Privilege** cho từng Lambda Execution Role, phát hiện và phòng ngừa sớm lỗi thiếu quyền ghi prefix S3 khiến tiến trình xuất sao lưu bất đồng bộ DynamoDB bị thất bại.
