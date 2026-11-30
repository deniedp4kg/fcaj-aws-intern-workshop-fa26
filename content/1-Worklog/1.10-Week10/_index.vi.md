---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Kiểm chứng an toàn cho luồng tự động hóa báo cáo định kỳ (`SecureTable-Report`) và sao lưu **13 bảng nghiệp vụ DynamoDB** (`PITR` + `DynamoDB Export to S3`).
- Thiết lập **Security Test Plan & Rules of Engagement** tuân thủ chính sách kiểm thử của AWS và xây dựng bộ script kiểm thử bảo mật tự động bằng Python.
- Phối hợp biên soạn và hiệu đính các chương Bảo mật, Giám sát và Kiểm thử E2E trong bộ tài liệu **Workshop** chung của nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra bảo mật và độ tin cậy của 2 luồng tự động hóa độc lập:<br>&emsp;+ **Luồng Báo cáo:** EventBridge Scheduler kích hoạt `SecureTable-Report`, đối chiếu trạng thái gửi trong `SecureTable-ReportDispatch` và gửi email qua Amazon SNS<br>&emsp;+ **Luồng Sao lưu:** xác nhận bật **Point-in-Time Recovery (PITR)** trên đúng 13 bảng nghiệp vụ trước khi `SecureTable-Backup` khởi tạo `DynamoDB Export to S3` kèm quy tắc S3 Lifecycle chuyển sang S3 Glacier Flexible Retrieval | 16/11/2026 | 16/11/2026 | [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)<br>[DynamoDB – Point-in-Time Recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)<br>[DynamoDB – Export to S3](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html) |
| 3 | - Soạn tài liệu **Security Test Plan & Rules of Engagement**:<br>&emsp;+ Đối chiếu *AWS Customer Penetration Testing Policy* (chỉ kiểm thử trên tài khoản AWS của nhóm tại `ap-southeast-1`, không chạy flood/DoS, giới hạn bài test tần suất ở ngưỡng an toàn)<br>&emsp;+ Xây dựng kịch bản kiểm thử cho cả 2 nhánh API: `/v1/guest/*` (kiểm tra Guest Session Token & trạng thái bill) và Staff APIs (kiểm tra `SecureTableStaffAuthorizer` & `cognito:groups`) | 17/11/2026 | 17/11/2026 | [AWS Penetration Testing Policy](https://aws.amazon.com/security/penetration-testing/)<br>[OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| 4 | - Thiết lập bộ công cụ kiểm thử AppSec và viết script kiểm tra phân quyền tự động:<br>&emsp;+ Cài đặt Postman, Burp Suite Community, OWASP ZAP và môi trường Python (`requests`, `boto3`)<br>&emsp;+ Viết script quét tự động ma trận phân quyền qua 4 nhóm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` cùng trường hợp không có token / dùng Guest Session hết hạn | 18/11/2026 | 18/11/2026 | [PortSwigger Web Security Academy](https://portswigger.net/web-security)<br>[OWASP ZAP](https://www.zaproxy.org)<br>[Boto3 Cognito IDP Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cognito-idp.html) |
| 5 | - Xây dựng các script mô phỏng tấn công phục vụ kiểm chứng phòng thủ:<br>&emsp;+ Viết script sửa đổi payload JWT (`cognito:groups` thành `ADMIN`) không có khóa ký hợp lệ để xác minh API Gateway chặn `401`<br>&emsp;+ Chuẩn bị tập mẫu kiểm thử SQLi, XSS, Path Traversal, payload quá cỡ và gửi lặp đơn hàng kiểm tra cơ chế `Idempotency-Key` | 19/11/2026 | 19/11/2026 | [RFC 7519 – JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)<br>[AWS Serverless Security Workshop](https://github.com/aws-samples/aws-serverless-security-workshop) |
| 6 | - Đóng góp biên soạn nội dung cho bộ tài liệu **Workshop SecureTable** (10 phần từ `5.1` đến `5.10`):<br>&emsp;+ Tập trung hoàn thiện quy trình kiểm tra tại mục *5.8 – Tăng cường Bảo mật & Giám sát hệ thống* và *5.9 – Kiểm thử Hệ thống từ đầu đến cuối*<br>&emsp;+ Đối chiếu tính nhất quán giữa bản tiếng Việt và tiếng Anh của Proposal & Workshop trên repo chung | 20/11/2026 | 20/11/2026 | [Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)<br>[AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |

### Kết quả đạt được tuần 10:

- Xác minh trọn vẹn điều kiện an toàn và vận hành của luồng tự động hóa báo cáo SNS và sao lưu tuần 13 bảng DynamoDB sang S3 (lưu ý rõ việc kiểm tra trạng thái job `COMPLETED` trong `Exports to S3` thay vì chỉ nhìn phản hồi khởi tạo của Lambda).
- Hoàn thiện bộ công cụ và kịch bản kiểm thử bảo mật tự động cho cả luồng Guest QR lẫn 4 nhóm Staff Cognito, tuân thủ đúng quy tắc kiểm thử an toàn trên AWS.
- Đóng góp hoàn chỉnh phần hướng dẫn gia cố bảo mật, giám sát log/alarm và kiểm thử E2E trong bộ tài liệu Workshop song ngữ của nhóm.
