---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Nắm vững cơ chế đánh giá chính sách IAM nâng cao (AssumeRole, Policy Condition, Explicit Deny) để kiểm soát truy cập chặt chẽ.
- Thực hành mã hóa dữ liệu tĩnh bằng AWS KMS và truy vết hành vi sử dụng khóa mã hóa qua AWS CloudTrail + Amazon Athena.
- Triển khai tường lửa ứng dụng web AWS WAF (Managed Rules, Custom Rules, Rate-based Rules, Request Logging) và quản trị bí mật bằng AWS Secrets Manager.
- Áp dụng trọn bộ tiêu chuẩn gia cố bảo mật cho dịch vụ lưu trữ Amazon S3.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành kiểm soát truy cập nâng cao với IAM Role & Policy Condition:<br>&emsp;+ Phân tích luồng đánh giá quyền của AWS (Explicit Deny ưu tiên cao nhất)<br>&emsp;+ Cấu hình Switch Role cho quản trị viên kèm điều kiện giới hạn dải IP nguồn (`aws:SourceIp`) và khung giờ hiệu lực (`aws:CurrentTime`) | 12/10/2026 | 12/10/2026 | [000044 – IAM Role & Condition](https://000044.awsfcaj.com/)<br>[AWS Docs – IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 3 | - Thực hành mã hóa dữ liệu và kiểm toán khóa với AWS KMS:<br>&emsp;+ Tạo Customer Managed Key (CMK), định nghĩa Key Policy tách biệt người quản trị khóa và vai trò sử dụng khóa<br>&emsp;+ Bật mã hóa SSE-KMS trên S3 và dùng Amazon Athena truy vấn nhật ký CloudTrail để kiểm tra lịch sử gọi API giải mã | 13/10/2026 | 13/10/2026 | [000033 – Mã hóa dữ liệu với AWS KMS](https://000033.awsfcaj.com/)<br>[AWS KMS – Bảng giá](https://aws.amazon.com/kms/pricing/) |
| 4 | - Thực hành phòng thủ tầng ứng dụng với AWS WAF:<br>&emsp;+ Khởi tạo Web ACL tích hợp các bộ luật AWS Managed Rules chống SQL Injection và XSS<br>&emsp;+ Viết Custom Rule và Rate-based Rule chặn IP gửi request vượt ngưỡng; kích hoạt Request Logging và tìm hiểu cơ chế tính phí theo Web ACL/Rule | 14/10/2026 | 14/10/2026 | [000026 – Triển khai AWS WAF](https://000026.awsfcaj.com/3-useawswaf/)<br>[000026 – Kiểm thử luật WAF](https://000026.awsfcaj.com/3-useawswaf/3.4-testingnewrule/)<br>[000026 – Bật Request Logging](https://000026.awsfcaj.com/3-useawswaf/3.5-logging/)<br>[AWS WAF – Bảng giá](https://aws.amazon.com/waf/pricing/) |
| 5 | - Thực hành quản lý thông tin mật với AWS Secrets Manager:<br>&emsp;+ Cất giữ chuỗi kết nối cơ sở dữ liệu RDS trong Secrets Manager thay cho biến môi trường thuần văn bản<br>&emsp;+ Thử nghiệm ứng dụng trên Fargate đọc secret lúc khởi chạy và cấu hình cơ chế xoay vòng mật khẩu tự động (Secret Rotation) | 15/10/2026 | 15/10/2026 | [000096 – Tổng quan Secrets Manager](https://000096.awsfcaj.com/1-intro/)<br>[000096 – Tích hợp với RDS](https://000096.awsfcaj.com/3-rds-phase/)<br>[000096 – Tích hợp trên Fargate](https://000096.awsfcaj.com/4-fargate-phase/)<br>[AWS Secrets Manager – Bảng giá](https://aws.amazon.com/secrets-manager/pricing/) |
| 6 | - Thực hành gia cố an toàn toàn diện cho Amazon S3:<br>&emsp;+ Áp dụng Bucket Policy bắt buộc truyền tải qua HTTPS (`aws:SecureTransport`) và bắt buộc mã hóa phía máy chủ<br>&emsp;+ Bật S3 Block Public Access cấp tài khoản, vô hiệu hóa ACL công khai và rà soát quyền chia sẻ ngoài ý muốn bằng AWS Config & IAM Access Analyzer | 16/10/2026 | 16/10/2026 | [000069 – S3 Security Best Practices](https://000069.awsfcaj.com/)<br>[Well-Architected – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) |

### Kết quả đạt được tuần 5:

- Áp dụng thành thạo điều kiện `Condition` trong IAM Policy để khóa chặt phạm vi AssumeRole theo địa chỉ IP và khung thời gian.
- Triển khai trọn vẹn chu trình bảo vệ dữ liệu với KMS CMK và truy vết được chính xác danh tính IAM nào đã gọi `Decrypt`/`GenerateDataKey` thông qua CloudTrail + Athena.
- Cấu hình thành công AWS WAF Web ACL kết hợp Managed Rules, Rate Limiting và Request Logging; đồng thời nắm rõ chi phí cố định của WAF (~5 USD/Web ACL + 1 USD/Rule mỗi tháng) để lập kế hoạch bật/tắt hợp lý khi kiểm thử dự án.
- Hiểu rõ trường hợp sử dụng thực tế của Secrets Manager (cần thiết khi có mật khẩu RDS/API bên thứ ba, nhưng không bắt buộc nếu Lambda kết nối DynamoDB thuần qua IAM Role) và nắm vững bộ checklist bảo mật S3.
