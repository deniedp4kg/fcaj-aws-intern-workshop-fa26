---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nắm vững các thành phần cốt lõi của kiến trúc Serverless trên AWS: AWS Lambda, Amazon API Gateway, AWS SAM và Amazon Cognito.
- Thiết lập cơ chế xác thực người dùng bằng JWT qua Cognito User Pool và gắn Authorizer bảo vệ REST API.
- Thu thập, tổng hợp phản hồi khảo sát từ các hộ kinh doanh gia đình và đối chiếu với tiêu chí chương trình để định hướng đề tài cho nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hành lập trình hàm hướng sự kiện với AWS Lambda:<br>&emsp;+ Xây dựng hàm Lambda tự động xử lý ảnh ngay khi có đối tượng mới tải lên S3<br>&emsp;+ Thiết kế IAM Execution Role giới hạn quyền tối thiểu trên đúng tài nguyên S3 và bảng DynamoDB cần ghi | 05/10/2026 | 05/10/2026 | [000078 – Lambda xử lý ảnh S3](https://000078.awsfcaj.com/2-resize-image-function/)<br>[000078 – Lambda ghi vào DynamoDB](https://000078.awsfcaj.com/3-write-data-to-dynaomodb/)<br>[AWS Docs – IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 3 | - Tổng hợp kết quả khảo sát từ các hộ kinh doanh ăn uống và cửa hàng nhỏ:<br>&emsp;+ Phân nhóm 3 vấn đề nổi cộm: ghi đơn thủ công dễ nhầm bàn, thất thoát nguyên liệu không rõ nguyên nhân và dùng chung mật khẩu giữa nhiều nhân viên<br>&emsp;+ Đánh giá mức độ sẵn sàng sử dụng phần mềm của người lớn tuổi để ưu tiên giao diện trực quan, thao tác tối giản | 06/10/2026 | 06/10/2026 | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 4 | - Họp nhóm đối chiếu các phương án đề tài với yêu cầu đầu ra của FCAJ:<br>&emsp;+ Lập bảng đánh giá giữa bài toán quản lý quán ăn/nguyên liệu và các ý tưởng quản lý thi công/bán lẻ khác<br>&emsp;+ Chốt hướng ưu tiên vào lĩnh vực vận hành ẩm thực (F&B) kết hợp các lớp bảo mật ứng dụng đúng chuyên ngành An toàn thông tin của 4 thành viên | 07/10/2026 | 07/10/2026 | [FCJ – Chương trình FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)<br>[Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |
| 5 | - Thực hành đóng gói và triển khai ứng dụng Serverless bằng AWS SAM:<br>&emsp;+ Khai báo đồng bộ API Gateway, hàm Lambda và bảng DynamoDB trong template SAM<br>&emsp;+ Kiểm thử luồng gọi API từ giao diện Frontend và theo dõi nhật ký thực thi trên CloudWatch Logs | 08/10/2026 | 08/10/2026 | [000066 – Serverless với Lambda, API Gateway & SAM](https://000066.awsfcaj.com/) |
| 6 | - Thực hành xác thực người dùng với Amazon Cognito:<br>&emsp;+ Khởi tạo Cognito User Pool, thiết lập chính sách độ mạnh mật khẩu và App Client<br>&emsp;+ Tích hợp Cognito User Pool Authorizer lên API Gateway để kiểm tra chữ ký JWT trước khi chuyển tiếp yêu cầu vào Lambda | 09/10/2026 | 09/10/2026 | [000081 – Tạo Cognito User Pool](https://000081.awsfcaj.com/2-create-user-pool/)<br>[000081 – Bảo vệ API & Lambda](https://000081.awsfcaj.com/3-create-api-and-lambda-function/)<br>[000081 – Kiểm thử từ Frontend](https://000081.awsfcaj.com/4-test-front-end/)<br>[AWS Docs – Cognito Authorizer cho REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |

### Kết quả đạt được tuần 4:

- Triển khai thành công các hàm AWS Lambda gắn IAM Execution Role tách biệt, kích hoạt tự động theo sự kiện S3 và thao tác dữ liệu trên DynamoDB.
- Vận hành trọn vẹn ứng dụng mẫu bằng AWS SAM và bảo vệ các đường dẫn API bằng Cognito User Pool Authorizer (trả `401 Unauthorized` khi thiếu hoặc sai JWT token).
- Đúc kết 3 insight thực tế từ khảo sát hộ kinh doanh ăn uống (sai sót gọi món giấy, hao hụt kho cuối ngày, thiếu kiểm soát truy cập theo vai trò), làm căn cứ thực tiễn để nhóm thống nhất theo đuổi đề tài quản lý nhà hàng an toàn trên AWS.
