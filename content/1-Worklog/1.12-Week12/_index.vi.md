---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

- Xuất bản website báo cáo thực tập song ngữ Anh – Việt trên GitHub Pages và đồng bộ hoàn chỉnh tài liệu **Proposal** & **Workshop** chung của nhóm.
- Thực hiện **Kiểm thử bảo mật Vòng 2 (Sau khi bật chặn trên AWS WAF)**, đối chiếu nhật ký quản trị **AWS CloudTrail** với **SecureTable Audit Dashboard** và lập báo cáo so sánh **Trước vs. Sau**.
- Hoàn thiện bộ slide thuyết trình, tổng duyệt kịch bản Demo 15 phút cùng 4 thành viên và thực hiện quy trình dọn dẹp sạch tài nguyên theo hướng dẫn `5.10-Cleanup`.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai trang báo cáo thực tập cá nhân trên GitHub Pages (`fcaj-aws-intern-workshop-fa26`):<br>&emsp;+ Kích hoạt GitHub Actions build Hugo `0.134.3` sang nhánh `gh-pages`, cập nhật `baseURL`, thêm render hooks xử lý đường dẫn con cho ảnh/link<br>&emsp;+ Đồng bộ bộ tài liệu `2-Proposal` (kèm sơ đồ `SecureTable_Architecture.svg`) và `5-Workshop` từ kho chung của nhóm, đồng thời rà sửa lỗi định dạng ngày tháng để build sạch 0 cảnh báo | 30/11/2026 | 30/11/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[FCAJ – Mẫu báo cáo thực tập](https://workshop-sample.awsfcaj.com/vi/) |
| 3 | - Đối chiếu truy vết hai tầng giữa **AWS CloudTrail** và **SecureTable Audit Dashboard**:<br>&emsp;+ Kiểm tra **CloudTrail Event History** tại `ap-southeast-1` để xác nhận lịch sử thao tác quản trị cấp tài khoản AWS (Lambda, IAM, DynamoDB, S3 trong 90 ngày)<br>&emsp;+ Đăng nhập tài khoản `ADMIN` mở **Audit Dashboard** đối chiếu lịch sử thao tác nghiệp vụ trong `SecureTable-AuditLogs` (nhập kho, điều chỉnh tồn kho, xử lý hóa đơn) và xác nhận các job `DynamoDB → Exports to S3` đạt trạng thái `COMPLETED` | 01/12/2026 | 01/12/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| 4 | - Thực thi **Kiểm thử bảo mật Vòng 2 (Post-WAF)** trên CloudFront:<br>&emsp;+ Chuyển các luật WAF sang chế độ `Block`, chạy lại nguyên vẹn bộ mẫu SQLi, XSS, Path Traversal, Rate Limit và quét OWASP ZAP baseline<br>&emsp;+ Ghi nhận bằng chứng `403 Forbidden` cùng số liệu `Allowed` / `Blocked` trên WAF Traffic Overview; phân tích rõ giới hạn bảo vệ nếu endpoint `execute-api` mặc định còn mở trực tiếp để nhấn mạnh vai trò phòng thủ nhiều lớp (`SecureTableStaffAuthorizer` + Guest Session + Lambda RBAC) | 02/12/2026 | 02/12/2026 | [000026 – Kiểm thử luật WAF](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – Nhật ký WAF](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[OWASP ZAP](https://www.zaproxy.org) |
| 5 | - Biên soạn **Báo cáo Đánh giá Bảo mật Trước vs. Sau** và hoàn thiện Slide thuyết trình nhóm:<br>&emsp;+ Tổng hợp bảng đối chiếu kết quả kiểm thử Vòng 1 – Vòng 2, kiểm tra tuân thủ theo trụ cột Bảo mật của AWS Well-Architected và đối chiếu chi phí thực tế trên Cost Explorer<br>&emsp;+ Hoàn chỉnh slide 15 trang kết nối từ khảo sát quán ăn thực tế → kiến trúc QR Serverless → kiểm soát giao dịch DynamoDB → demo phòng thủ bảo mật | 03/12/2026 | 03/12/2026 | [Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)<br>[AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 6 | - Tổng duyệt kịch bản Demo 15 phút cùng cả nhóm và thực hành dọn dẹp tài nguyên:<br>&emsp;+ Chạy khớp giờ kịch bản: Lễ tân mở bàn → Khách quét QR gọi món → Bếp xử lý → Kho nhập nguyên liệu → Lễ tân đóng bill → Admin xem báo cáo & Audit Dashboard → Demo chặn tấn công trực tiếp (kèm video dự phòng)<br>&emsp;+ Rà soát quy trình thu hồi sạch tài nguyên sau nghiệm thu (EventBridge Schedules, CloudWatch Alarms/Logs, CloudFront, API Gateway, Lambda, Cognito, tắt PITR & xóa 18 bảng DynamoDB, S3, SNS) để không phát sinh chi phí tồn đọng | 04/12/2026 | 04/12/2026 | [AWS Security Incident Response Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html) |

### Kết quả đạt được tuần 12:

- Hoàn thiện và xuất bản website báo cáo thực tập song ngữ Anh – Việt trên GitHub Pages, đồng bộ trọn vẹn 12 tuần Worklog cùng Proposal và Workshop của nhóm.
- Hoàn tất **Kiểm thử Vòng 2 (Post-WAF)** và báo cáo đối chiếu **Trước vs. Sau**: chứng minh hiệu quả chặn lọc tấn công tầng web của AWS WAF trên CloudFront song hành cùng các lớp xác thực Guest Session, Cognito Authorizer, Lambda RBAC và truy vết kép (CloudTrail + Audit Dashboard).
- Tổng duyệt trơn tru bài thuyết trình & kịch bản demo 15 phút giữa 4 thành viên, đồng thời nắm chắc quy trình dọn dẹp toàn bộ 18 bảng DynamoDB (kèm PITR), 8 hàm Lambda và các dịch vụ phụ trợ để giữ an toàn tuyệt đối cho ngân sách tài khoản AWS.
