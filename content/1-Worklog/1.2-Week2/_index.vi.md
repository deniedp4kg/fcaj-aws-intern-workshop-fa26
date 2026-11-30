---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Hoàn thiện mô hình kết nối mạng lai AWS Site-to-Site VPN, xử lý sự cố đường hầm IPsec và thu hồi tài nguyên đúng trình tự phụ thuộc.
- Tiếp cận tư duy Hạ tầng dưới dạng Mã (IaC) thông qua AWS CloudFormation và phát hiện sai lệch cấu hình (Drift Detection).
- Thành thạo vòng đời vận hành máy chủ Amazon EC2, cơ chế sao lưu EBS Snapshot, đóng gói AMI và khôi phục quyền truy cập khi thất lạc khóa.
- Áp dụng IAM Role (Instance Profile) thay thế khóa tĩnh trên máy chủ, kết hợp quản trị qua AWS CLI và phân phối web tĩnh bằng Amazon S3 + CloudFront.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành cấu hình kết nối lai *Site-to-Site VPN*:<br>&emsp;+ Dựng VPC giả lập mạng nội bộ (on-premises), khởi tạo Virtual Private Gateway, Customer Gateway và VPN Connection<br>&emsp;+ Tùy chỉnh thông số đường hầm IPsec, kiểm tra trạng thái định tuyến và xử lý lỗi kết nối<br>&emsp;+ Xóa sạch toàn bộ tài nguyên lab VPC theo đúng thứ tự phụ thuộc để không phát sinh phí | 21/09/2026 | 21/09/2026 | [000003 – Môi trường VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.1-createvpnenv/)<br>[000003 – Cấu hình Site-to-Site VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/)<br>[000003 – Tùy chỉnh VPN Tunnel](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/5.2.5-modifyvpn/)<br>[000003 – Xử lý sự cố VPN](https://000003.awsfcaj.com/5-vpnsitetosite/5.2-vpnsitetosite/5.2.7-troubleshootingguide/)<br>[000003 – Dọn dẹp tài nguyên](https://000003.awsfcaj.com/6-cleanup/) |
| 3 | - Thực hành tự động hóa hạ tầng với AWS CloudFormation:<br>&emsp;+ Phân tích cấu trúc template YAML/JSON dựng mạng VPC Multi-AZ<br>&emsp;+ Thao tác trên AWS CloudShell để khởi tạo, cập nhật và xóa Stack<br>&emsp;+ Kiểm thử tính năng Drift Detection để phát hiện các chỉnh sửa thủ công ngoài ý muốn trên Console | 22/09/2026 | 22/09/2026 | [000003 – IaC Templates cho VPC](https://000003.awsfcaj.com/7-infrastructureascode/)<br>[000037 – Giới thiệu CloudFormation](https://000037.awsfcaj.com/1-introduce/)<br>[000037 – Sử dụng CloudShell](https://000037.awsfcaj.com/3-cloudformationbasic/3.1-launchawscloudshell/)<br>[000037 – Viết CloudFormation Template](https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/)<br>[000037 – Drift Detection](https://000037.awsfcaj.com/4-cloudformationadvance/4.3-driftdetection/) |
| 4 | - Thực hành quản trị chuyên sâu dịch vụ Amazon EC2:<br>&emsp;+ Khởi tạo máy chủ Amazon Linux và Windows Server, kết nối qua SSH và RDP<br>&emsp;+ Thay đổi kích cỡ instance, chụp EBS Snapshot và đóng gói thành Custom AMI<br>&emsp;+ Diễn tập kịch bản khôi phục quyền truy cập máy chủ Linux trong trường hợp mất SSH private key | 23/09/2026 | 23/09/2026 | [000004 – Khởi chạy Linux Instance](https://000004.awsfcaj.com/4-launchlinuxinstance/)<br>[000004 – Quản trị EC2 cơ bản](https://000004.awsfcaj.com/5-amazonec2basic/) |
| 5 | - Rà soát rủi ro lộ lọt thông tin xác thực trên máy chủ ứng dụng:<br>&emsp;+ Thực hành gắn IAM Role (Instance Profile) cấp thông tin xác thực tạm thời qua STS thay vì lưu cứng Access Key trên EC2<br>&emsp;+ Cài đặt AWS CLI trên máy cá nhân, cấu hình profile và thao tác truy vấn IAM, EC2, VPC, S3 từ dòng lệnh | 24/09/2026 | 24/09/2026 | [000048 – IAM Role cho EC2](https://000048.awsfcaj.com/3-iamroleec2/)<br>[000011 – Sử dụng AWS CLI](https://000011.awsfcaj.com/) |
| 6 | - Thực hành lưu trữ và phân phối nội dung tĩnh với Amazon S3 & CloudFront:<br>&emsp;+ Tạo S3 Bucket, kiểm tra cơ chế S3 Block Public Access và Static Website Hosting<br>&emsp;+ Tích hợp Amazon CloudFront đứng trước S3, khóa truy cập trực tiếp vào bucket gốc<br>&emsp;+ Bật S3 Versioning bảo vệ dữ liệu khỏi ghi đè/xóa nhầm và thử nghiệm Cross-Region Replication; kiểm tra lại Cost Explorer cuối tuần | 25/09/2026 | 25/09/2026 | [000057 – S3 Static Website](https://000057.awsfcaj.com/3-staticwebsite/)<br>[000057 – Tích hợp CloudFront](https://000057.awsfcaj.com/7-cloudfront/)<br>[000057 – S3 Versioning](https://000057.awsfcaj.com/8-versioning/)<br>[AWS Docs – Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |

### Kết quả đạt được tuần 2:

- Thiết lập thành công mô hình Site-to-Site VPN hai đường hầm dự phòng và nắm vững quy trình tháo gỡ tài nguyên theo thứ tự phụ thuộc (VPN → VGW/CGW → NAT Gateway → EIP → Subnet → VPC), giữ chi phí phát sinh ở mức 0 USD trên Cost Explorer.
- Sử dụng được CloudFormation để triển khai hạ tầng lặp lại nhất quán và phát hiện thay đổi cấu hình trái phép thông qua Drift Detection.
- Nắm chắc quy trình sao lưu EBS Snapshot, nhân bản máy chủ từ Custom AMI và quy trình cứu hộ ổ đĩa gốc khi mất cặp khóa SSH.
- Chứng minh được lợi ích bảo mật của IAM Role so với Access Key tĩnh: khóa tạm thời tự động xoay vòng qua dịch vụ STS, loại bỏ nguy cơ lộ credential trong mã nguồn hoặc file cấu hình.
- Triển khai thành công website tĩnh phân phối qua CDN CloudFront kết hợp S3 Versioning, tạo nền tảng kiến thức trực tiếp cho tầng giao diện của dự án cuối kỳ.
