---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- So sánh kiến trúc, chi phí và phương thức bảo mật giữa cơ sở dữ liệu quan hệ (Amazon RDS) và NoSQL Serverless (Amazon DynamoDB).
- Nắm vững mô hình giao tiếp bất đồng bộ hướng sự kiện với Amazon SNS và Amazon SQS.
- Thực hành bảo vệ tài nguyên S3 gốc bằng cơ chế CloudFront Origin Access Control (OAC).
- Xây dựng bộ câu hỏi khảo sát hộ kinh doanh thực tế để tìm kiếm bài toán đồ án cuối kỳ sát nhu cầu người dùng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành triển khai cơ sở dữ liệu quan hệ với Amazon RDS:<br>&emsp;+ Thiết lập DB Subnet Group cô lập trong Private Subnet và giới hạn Security Group chỉ nhận kết nối từ tầng ứng dụng<br>&emsp;+ Kết nối ứng dụng mẫu trên EC2 tới RDS, kiểm thử sao lưu tự động (Automated Backup) và phục hồi bản chụp; xóa sạch instance sau buổi học | 28/09/2026 | 28/09/2026 | [000005 – Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/)<br>[000005 – Sao lưu và phục hồi RDS](https://000005.awsfcaj.com/6-backup/) |
| 3 | - Thực hành cơ sở dữ liệu NoSQL với Amazon DynamoDB:<br>&emsp;+ Nghiên cứu cách thiết kế Partition Key, Sort Key, Global Secondary Index (GSI) và chế độ tính phí On-Demand<br>&emsp;+ Thực thi các thao tác CRUD, đối chiếu hiệu năng giữa `Query` và `Scan` trên Console, CloudShell và thư viện Python `boto3` | 29/09/2026 | 29/09/2026 | [000060 – Tổng quan DynamoDB](https://000060.awsfcaj.com/1-introduce/)<br>[000060 – Secondary Indexes](https://000060.awsfcaj.com/1-introduce/1.3-secondaryindexes/)<br>[000060 – Thao tác với Console & CloudShell](https://000060.awsfcaj.com/2-prerequiste/)<br>[000060 – AWS SDK cho Python (boto3)](https://000060.awsfcaj.com/3-gettingstartedwithawssdk/) |
| 4 | - Thực hành kiến trúc hướng sự kiện với Amazon SNS & Amazon SQS:<br>&emsp;+ Phân biệt đặc tính Standard Queue và FIFO Queue trong SQS<br>&emsp;+ Triển khai mô hình Pub/Sub Fan-out từ 1 SNS Topic đẩy đồng thời sang nhiều SQS Queue<br>&emsp;+ Cấu hình Message Filtering lọc thông điệp theo thuộc tính để giảm tải xử lý thừa ở đầu nhận | 30/09/2026 | 30/09/2026 | [000077 – Kiến trúc & Luồng sự kiện](https://000077.awsfcaj.com/1-introduce/1.1-architecture/)<br>[000077 – Lựa chọn hàng đợi SQS](https://000077.awsfcaj.com/1-introduce/1.3-sqs/)<br>[000077 – Mô hình Pub/Sub & Fan-Out](https://000077.awsfcaj.com/3-simplesubpub/)<br>[000077 – Bộ lọc thông điệp](https://000077.awsfcaj.com/4-messagefiltering/) |
| 5 | - Thực hành chuyên sâu bảo mật phân phối nội dung CloudFront + S3 OAC:<br>&emsp;+ Cấu hình Origin Access Control ký xác thực yêu cầu từ CloudFront vào S3 private bucket<br>&emsp;+ Áp dụng Bucket Policy từ chối mọi truy cập trực tiếp ngoài CloudFront distribution và kiểm thử cơ chế xóa bộ nhớ đệm (Cache Invalidation) | 01/10/2026 | 01/10/2026 | [000094 – Khởi tạo S3 Bucket](https://000094.awsfcaj.com/1.1-t%E1%BA%A1o-nh%C3%B3m-s3/)<br>[000094 – Cấu hình CloudFront](https://000094.awsfcaj.com/1.3-c%E1%BA%A5u-h%C3%ACnh-amazon-cloudfront/)<br>[AWS Docs – Giới hạn truy cập S3 bằng OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[AWS Docs – Cache Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) |
| 6 | - Khởi động giai đoạn tìm kiếm đề tài thực tập cùng nhóm 4 thành viên:<br>&emsp;+ Nghiên cứu tiêu chí dự án của chương trình FCJ Workforce<br>&emsp;+ Soạn biểu mẫu khảo sát 19 câu hỏi chia thành 5 phần (thông tin mô hình kinh doanh, vận hành hằng ngày, khó khăn thất thoát/sổ sách, nhận thức bảo mật tài khoản, nhu cầu số hóa) để gửi tới người thân đang kinh doanh quán ăn/cửa hàng nhỏ | 02/10/2026 | 02/10/2026 | [FCJ – Chương trình FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)<br>[AWS Pricing Calculator](https://calculator.aws/) |

### Kết quả đạt được tuần 3:

- Hiểu rõ bài toán đánh đổi giữa RDS và DynamoDB: RDS mạnh về truy vấn quan hệ nhưng tính phí theo giờ chạy instance và đòi hỏi quản lý VPC/credential, trong khi DynamoDB On-Demand miễn phí cố định trong ngưỡng 25 GB Free Tier và tích hợp sẵn xác thực qua IAM Role.
- Xây dựng thành công luồng thông báo bất đồng bộ SNS → SQS có áp dụng chính sách lọc thuộc tính (Filter Policy).
- Cấu hình chuẩn xác mô hình CloudFront OAC khóa kín S3 Bucket gốc — đảm bảo người dùng cuối chỉ có thể tải tài nguyên thông qua kênh HTTPS của CloudFront.
- Hoàn thiện bộ câu hỏi khảo sát thực tế 19 câu (5 nhóm chủ đề) và phát hành đến các hộ kinh doanh gia đình để thu thập dữ liệu đầu vào trước khi chốt ý tưởng dự án.
