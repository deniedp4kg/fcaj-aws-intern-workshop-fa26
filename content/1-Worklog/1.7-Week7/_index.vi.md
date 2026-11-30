---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Chốt kiến trúc **SecureTable 100% Serverless** tại Region `ap-southeast-1` cùng bảng dự toán ngân sách tham chiếu và danh mục giảm thiểu rủi ro trong **Proposal** chung của nhóm.
- Tái cân bằng khối lượng công việc giữa 4 thành viên để đẩy nhanh tiến độ triển khai Frontend và hạ tầng.
- Thiết kế cơ chế xác thực kép: **Guest Session Token** ràng buộc theo hóa đơn đang mở cho khách quét QR và **Amazon Cognito (`SecureTable-Staff`)** với 4 nhóm quyền cho nhân viên.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cùng nhóm đối chiếu chi phí vận hành giữa mô hình máy chủ 3-tier và mô hình Serverless:<br>&emsp;+ Thống nhất kiến trúc Serverless hoàn toàn (S3 + CloudFront, API Gateway REST, Lambda Python, DynamoDB On-Demand, Cognito, EventBridge Scheduler, SNS, CloudWatch, CloudTrail, AWS WAF)<br>&emsp;+ Lập dự toán ngân sách môi trường demo (quy mô 10 bàn, ~40.000 API requests & 60.000 Lambda invocations/tháng) ở mức **$5.60/tháng** (cộng $2.00 dự phòng = **$7.60/tháng**) trong tài liệu **Proposal** | 26/10/2026 | 26/10/2026 | [AWS Pricing Calculator](https://calculator.aws/)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| 3 | - Điều phối lại phân công công việc của 4 thành viên (vai trò Project Lead):<br>&emsp;+ Chuyển giao phần tạo bảng DynamoDB, S3 Frontend hosting, cấu hình CloudFront và bảng giám sát từ Thành viên 3 sang Thành viên 2 để giảm quá tải hạ tầng<br>&emsp;+ Cập nhật lộ trình 8 tuần (4 chặng 2 tuần) và tiêu chí bàn giao lên Project Board của nhóm | 27/10/2026 | 27/10/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 4 | - Thiết kế mô hình xác thực và phân quyền tách biệt giữa Khách hàng và Nhân viên:<br>&emsp;+ **Luồng Guest:** không dùng Cognito; khi quét QR bàn sẽ gọi `POST /v1/guest/sessions`, chỉ cấp `Guest Session Token` nếu bàn đang `OCCUPIED` và hóa đơn tương ứng đang `OPEN`<br>&emsp;+ **Luồng Staff:** đăng nhập qua Cognito User Pool `SecureTable-Staff` (SPA dùng Authorization Code Grant + PKCE, không lưu Client Secret ở trình duyệt, tắt Self-Registration) với 4 nhóm `RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN` | 28/10/2026 | 28/10/2026 | [Cognito – User Pool Groups](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html)<br>[API Gateway – Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html)<br>[OWASP Top 10:2025](https://owasp.org/Top10/2025/) |
| 5 | - Hoàn thiện sơ đồ kiến trúc `SecureTable_Architecture.svg` và mục *Rủi ro & Biện pháp giảm thiểu* trong **Proposal**:<br>&emsp;+ Nêu rõ giới hạn bảo mật của mã QR tĩnh (có thể bị chụp lại đặt món từ xa) và hướng giảm thiểu bằng ràng buộc phiên theo bill đang mở kết hợp Lễ tân kiểm soát đơn tranh chấp<br>&emsp;+ Xác lập quy tắc: `SecureTableStaffAuthorizer` xác thực token ở API Gateway (`401`), còn từng hàm Lambda bắt buộc kiểm tra lại `cognito:groups` (`403`) | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | - Rà soát cơ chế tính phí của **AWS WAF** và **DynamoDB PITR / S3 Backup**:<br>&emsp;+ Phân biệt trường hợp WAF nằm trong gói CloudFront Free Plan so với trường hợp tính phí Web ACL/Rule độc lập để ghi chú minh bạch vào bảng ngân sách Proposal<br>&emsp;+ Lên kế hoạch bật/tắt tài nguyên tính phí đúng thời điểm kiểm thử nhằm bảo toàn AWS Credit của nhóm | 30/10/2026 | 30/10/2026 | [AWS WAF – Bảng giá](https://aws.amazon.com/waf/pricing/)<br>[AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |

### Kết quả đạt được tuần 7:

- Hoàn thành bản **Proposal** song ngữ Việt – Anh và sơ đồ kiến trúc `SecureTable_Architecture` đồng bộ cho cả nhóm sử dụng, với dự toán chi phí sát thực tế ($7.60/tháng cho nhà hàng 10 bàn).
- Tái phân bổ công việc cân bằng giữa 4 thành viên, tháo gỡ điểm nghẽn hạ tầng ngay từ đầu dự án.
- Chốt thiết kế xác thực kép an toàn và thực tiễn: khách gọi món mượt qua QR (`Guest Session Token` khóa theo bill đang mở), trong khi nhân viên xác thực chuẩn OAuth 2.0 PKCE trên Cognito `SecureTable-Staff` kèm kiểm tra nhóm quyền 2 lớp (API Gateway Authorizer + Lambda RBAC).
