---
title: "Worklog Tuần 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

- Nắm vững quy chế thực tập First Cloud AI Journey (FCAJ), phương pháp tự học qua hệ thống lab AWS Study Group và nguyên tắc quản trị rủi ro tài khoản đám mây.
- Gia cố bảo mật tài khoản AWS ngay từ bước khởi tạo: kích hoạt MFA cho Root user, tách biệt quyền quản trị sang IAM User và cấu hình cảnh báo ngân sách.
- Hoàn thành chuỗi nhiệm vụ nhận AWS Promotional Credit và làm quen quy trình dọn dẹp tài nguyên sau thực hành.
- Thiết kế và triển khai kiến trúc mạng Amazon VPC đa vùng sẵn sàng (Multi-AZ), đối chiếu cơ chế kiểm soát lưu lượng giữa Security Group và Network ACL.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tiếp nhận định hướng chương trình FCAJ và quy tắc làm việc nhóm<br>- Khởi tạo tài khoản AWS, bật Virtual MFA cho Root user và khóa việc dùng Root hằng ngày<br>- Thiết lập AWS Budgets với ngưỡng cảnh báo sớm qua email<br>- Tạo IAM Admin Group, IAM User cá nhân (kèm MFA) và tìm hiểu quy trình mở ticket tại AWS Support Center | 14/09/2026 | 14/09/2026 | [000001 – Khởi tạo tài khoản & Credit](https://000001.awsfcaj.com/3-chi%E1%BA%BFn-l%C6%B0%E1%BB%A3c-nh%E1%BA%ADn-%C4%91%E1%BB%A7-200-credit/)<br>[AWS Docs – MFA cho Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-virt-mfa-for-root.html)<br>[000007 – Thiết lập AWS Budgets](https://000007.awsfcaj.com/1-create-budget/)<br>[000002 – IAM Admin Group & User](https://000002.awsfcaj.com/2-create-admin-user-and-group/)<br>[000009 – AWS Support Plans](https://000009.awsfcaj.com/1-support-plans/) |
| 3 | - Thực hiện trọn vẹn 5 tác vụ trải nghiệm để kích hoạt gói AWS Credit:<br>&emsp;+ Khởi chạy máy ảo EC2 Linux và xác thực SSH qua key pair<br>&emsp;+ Thử nghiệm mô hình nền tảng trên Amazon Bedrock Playground<br>&emsp;+ Cấu hình ngưỡng Cost Budget theo dõi chi tiêu<br>&emsp;+ Triển khai endpoint web đơn giản bằng AWS Lambda Function URL<br>&emsp;+ Khởi tạo cụm RDS/Aurora thử nghiệm và xóa sạch ngay sau khi xác nhận | 15/09/2026 | 15/09/2026 | [000001 – 5 nhiệm vụ nhận credit](https://000001.awsfcaj.com/4-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-chi-ti%E1%BA%BFt-5-nhi%E1%BB%87m-v%E1%BB%A5-ki%E1%BA%BFm-ti%E1%BB%81n/)<br>[000001 – Dịch vụ dễ gây phát sinh phí](https://000001.awsfcaj.com/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/) |
| 4 | - Nghiên cứu cấu trúc mạng ảo trong bài lab *Amazon VPC & Site-to-Site VPN*:<br>&emsp;+ Quy hoạch dải CIDR, chia Public/Private Subnet trên nhiều Availability Zone<br>&emsp;+ Phân tích cơ chế định tuyến với Route Table, Internet Gateway và NAT Gateway<br>&emsp;+ Đối chiếu tường lửa trạng thái (Security Group) và tường lửa phi trạng thái (Network ACL) | 16/09/2026 | 16/09/2026 | [000003 – Tổng quan VPC](https://000003.awsfcaj.com/1-introduce/)<br>[000003 – Subnets](https://000003.awsfcaj.com/1-introduce/1.1-subnets/)<br>[000003 – Route Table](https://000003.awsfcaj.com/1-introduce/1.2-routetable/)<br>[000003 – Security Group](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/)<br>[000003 – Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) |
| 5 | - Thực hành dựng hạ tầng VPC từ đầu trên Console:<br>&emsp;+ Khởi tạo VPC, 2 Public Subnet + 2 Private Subnet, gắn Internet Gateway và cấu hình Route Table<br>&emsp;+ Bật VPC Flow Logs đẩy nhật ký lưu lượng mạng sang CloudWatch để phục vụ truy vết<br>&emsp;+ Triển khai EC2 ở cả hai phân vùng mạng, cấp phát NAT Gateway và kiểm tra đường đi gói tin bằng VPC Reachability Analyzer | 17/09/2026 | 17/09/2026 | [000003 – VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/)<br>[000003 – Các bước chuẩn bị VPC](https://000003.awsfcaj.com/3-prerequisite/)<br>[000003 – Tạo máy chủ EC2](https://000003.awsfcaj.com/4-createec2server/4.1-createec2/)<br>[000003 – NAT Gateway](https://000003.awsfcaj.com/4-createec2server/4.3-natgateway/)<br>[000003 – Reachability Analyzer](https://000003.awsfcaj.com/4-createec2server/4.4-createreachabilityanalyzer/) |
| 6 | - Thực hành các phương thức quản trị máy chủ nội bộ an toàn không cần mở cổng SSH ra Internet:<br>&emsp;+ Kết nối vào EC2 trong Private Subnet qua EC2 Instance Connect Endpoint<br>&emsp;+ Cấu hình IAM Role để truy cập qua AWS Systems Manager Session Manager<br>&emsp;+ Thiết lập CloudWatch Alarm kết hợp Amazon SNS gửi cảnh báo email khi tài nguyên bất thường | 18/09/2026 | 18/09/2026 | [000003 – EC2 Instance Connect Endpoint](https://000003.awsfcaj.com/4-createec2server/4.5-eicendpoint/)<br>[000003 – SSM Session Manager](https://000003.awsfcaj.com/4-createec2server/4.6-sessionmanager/)<br>[000003 – CloudWatch Monitoring & SNS](https://000003.awsfcaj.com/4-createec2server/4.7-cloudwatchmonitoring/) |

### Kết quả đạt được tuần 1:

- Thiết lập xong môi trường AWS tuân thủ chuẩn bảo mật cơ bản: Root user được khóa bằng MFA và ngừng sử dụng cho tác vụ thường nhật; mọi thao tác thực hiện qua IAM User riêng biệt có bật MFA và giám sát chi phí tự động bằng AWS Budgets.
- Hoàn tất 5/5 hạng mục kích hoạt AWS Credit và nắm rõ danh mục các dịch vụ tính phí theo giờ (NAT Gateway, RDS, Elastic IP không gắn máy ảo) để chủ động thu hồi sau mỗi buổi lab.
- Dựng thành công mô hình VPC Multi-AZ tách biệt tầng Public và Private, kích hoạt VPC Flow Logs ghi nhận lưu lượng `ACCEPT`/`REJECT` phục vụ kiểm toán mạng.
- Hiểu rõ sự khác biệt cốt lõi dưới góc độ bảo mật mạng: Security Group hoạt động theo trạng thái (stateful) ở cấp card mạng (ENI) và chỉ có luật `Allow`, trong khi NACL hoạt động phi trạng thái (stateless) ở ranh giới Subnet, hỗ trợ luật `Deny` tường minh cho cả chiều đi lẫn chiều về.
- Loại bỏ nhu cầu dùng Bastion Host truyền thống hay mở cổng `22` công khai nhờ vận hành thành công SSM Session Manager và EC2 Instance Connect Endpoint.
