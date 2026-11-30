---
title: "Nhật ký công việc"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Phần này tổng hợp nhật ký công việc (Worklog) của tôi trong chương trình thực tập **First Cloud AI Journey (FCAJ) – AWS Vietnam**, kéo dài từ ngày **14/09/2026** đến ngày **14/12/2026** với mốc nộp báo cáo ngày **30/11/2026**.

Trong dự án tốt nghiệp **SecureTable** (*Hệ thống quản lý nguyên liệu và gọi món bằng mã QR trên nền tảng AWS Serverless*, triển khai tại Region `ap-southeast-1`), tôi đảm nhận vai trò **Application Security (AppSec) Engineer & Project Lead (Thành viên 4)** trong nhóm 4 thành viên chuyên ngành An toàn thông tin. Nhật ký ghi lại quá trình học tập các dịch vụ nền tảng AWS dưới góc nhìn bảo mật, khảo sát bài toán thực tế, điều phối nhóm xây dựng Proposal & Workshop, thiết kế phân quyền (Guest Session Token & Cognito Staff RBAC), rà soát IAM Least Privilege trên 8 hàm Lambda – 18 bảng DynamoDB và thực hiện kiểm thử bảo mật đối chứng trước/sau với AWS WAF.

**Phương pháp ghi nhận worklog:** Hằng ngày tôi lưu lại các đầu việc thực thi, cấu hình kỹ thuật đã kiểm chứng trên AWS Console/CLI, tài liệu tham chiếu chính thức và các vướng mắc phát sinh; cuối mỗi tuần đúc kết thành mục tiêu, bảng tiến độ theo ngày làm việc và các kết quả đầu ra cụ thể tính đến thời điểm nộp báo cáo (`30/11/2026`).

**Lộ trình thực hiện chia làm 3 giai đoạn chính:**

- **Giai đoạn 1 – Nền tảng AWS & Khảo sát thực tiễn (Tuần 1–5):** Thực hành chuỗi bài lab cốt lõi của FCAJ (quản trị tài khoản & chi phí, IAM, VPC, EC2, S3, CloudFront, RDS, DynamoDB, SNS/SQS, Lambda, API Gateway, Cognito, KMS, WAF) đồng thời thiết kế biểu mẫu khảo sát hộ kinh doanh ăn uống để xác định bài toán thực tế.
- **Giai đoạn 2 – Định hình SecureTable, Lập Proposal & Tối ưu kiến trúc Serverless (Tuần 6–8):** Đánh giá mô hình tham khảo, chuyển hướng sang kiến trúc 100% Serverless (dự toán tham chiếu $7.60/tháng cho nhà hàng 10 bàn), cân bằng khối lượng công việc 4 thành viên, hoàn thiện bản đề xuất (*Proposal*) kèm sơ đồ kiến trúc và tinh gọn các dịch vụ bảo mật – sao lưu dữ liệu.
- **Giai đoạn 3 – Gia cố Bảo mật, Giám sát, Kiểm thử E2E/WAF & Bàn giao Báo cáo (Tuần 9–12):** Xây dựng mô hình mối đe dọa STRIDE, kiểm soát phân quyền giữa luồng khách quét QR và 4 nhóm nhân viên Cognito (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`), rà soát IAM Execution Role cho 8 Lambda, bật Access Logging & CloudWatch Alarms, thực thi kiểm thử bảo mật Vòng 1 & Vòng 2 cùng AWS WAF và hoàn tất đồng bộ mã nguồn, tài liệu Workshop – báo cáo thực tập đúng hạn `30/11/2026`.

### Danh mục Worklog từng tuần:

**Tuần 1:** [Thiết lập bảo mật tài khoản AWS, kiểm soát ngân sách và thực hành hạ tầng mạng VPC](1.1-week1/) *(14/09/2026 – 18/09/2026)*

**Tuần 2:** [Kết nối VPN lai, vận hành máy chủ EC2, phân quyền IAM Role, AWS CLI và lưu trữ S3 – CloudFront](1.2-week2/) *(21/09/2026 – 25/09/2026)*

**Tuần 3:** [Cơ sở dữ liệu RDS & DynamoDB, nhắn tin SNS/SQS, CloudFront OAC và thiết kế khảo sát thực tế](1.3-week3/) *(28/09/2026 – 02/10/2026)*

**Tuần 4:** [Ứng dụng Serverless với Lambda – API Gateway – SAM, xác thực Cognito và phân tích khảo sát](1.4-week4/) *(05/10/2026 – 09/10/2026)*

**Tuần 5:** [Chuyên sâu bảo mật đám mây: IAM Condition, mã hóa KMS, tường lửa AWS WAF và gia cố S3](1.5-week5/) *(12/10/2026 – 16/10/2026)*

**Tuần 6:** [Đánh giá mô hình tham khảo, thực hành AWS Backup – CloudWatch và phác thảo Proposal dự án](1.6-week6/) *(19/10/2026 – 23/10/2026)*

**Tuần 7:** [Chốt kiến trúc SecureTable Serverless, dự toán ngân sách Proposal, phân công nhóm và thiết kế xác thực QR/Cognito](1.7-week7/) *(26/10/2026 – 30/10/2026)*

**Tuần 8:** [Tinh gọn kiến trúc bảo mật – lưu trữ, thẩm định giao dịch nguyên liệu DynamoDB và xử lý sự cố repo](1.8-week8/) *(02/11/2026 – 06/11/2026)*

**Tuần 9:** [Mô hình hóa mối đe dọa STRIDE, ma trận phân quyền 8 Lambda – 18 bảng DynamoDB và rà soát IAM Least Privilege](1.9-week9/) *(09/11/2026 – 13/11/2026)*

**Tuần 10:** [Kiểm chứng tự động hóa Báo cáo/PITR Export S3, xây dựng bộ script kiểm thử AppSec và biên soạn Workshop](1.10-week10/) *(16/11/2026 – 20/11/2026)*

**Tuần 11:** [Gia cố CloudFront/API Logging, kiểm thử bảo mật Trước/Sau AWS WAF, đối chiếu CloudTrail – Audit Dashboard và viết Blog](1.11-week11/) *(23/11/2026 – 27/11/2026)*

**Tuần 12:** [Đồng bộ kho mã nguồn cuối cùng, rà soát sơ đồ – tài liệu Workshop và hoàn thiện nộp báo cáo thực tập](1.12-week12/) *(30/11/2026)*
