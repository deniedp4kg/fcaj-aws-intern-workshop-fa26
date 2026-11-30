---
title: "Tự đánh giá"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập từ ngày **14/09/2026** đến ngày **14/12/2026** (với mốc nộp báo cáo ngày **30/11/2026**) tại **Công ty TNHH Amazon Web Services Việt Nam** – chương trình **First Cloud AI Journey**, mình có dịp chuyển từ việc học lý thuyết An toàn thông tin ở trường sang làm việc trực tiếp với hạ tầng đám mây AWS thực tế.

Trong nhóm 4 thành viên thực hiện dự án **SecureTable** (*Hệ thống quản lý nguyên liệu và gọi món bằng mã QR trên nền tảng AWS Serverless*), mình phụ trách mảng **Application Security (AppSec) & điều phối tiến độ nhóm**. Các phần việc chính mình đã trực tiếp tham gia gồm:
- Lên biểu mẫu khảo sát hộ kinh doanh nhỏ, cùng nhóm thu gọn phạm vi đề tài về mô hình nhà hàng 10 bàn và cân đối lại đầu việc giữa các thành viên để kịp tiến độ 8 tuần.
- Phân tích rủi ro theo mô hình STRIDE, thiết lập ranh giới phân quyền giữa luồng khách quét QR (`Guest Session Token` gắn với hóa đơn đang mở) và 4 nhóm nhân viên trên Amazon Cognito (`RECEPTION`, `KITCHEN`, `INVENTORY`, `ADMIN`).
- Rà soát quyền IAM Execution Role theo hướng tối thiểu cho 8 hàm Lambda, kiểm tra cấu hình CloudFront OAC, tắt cache cho nhánh API `/v1/*`, bật API Gateway Access Logging và thiết lập CloudWatch Alarms gửi cảnh báo qua SNS.
- Viết script kiểm thử phân quyền, kiểm thử luồng đặt món đầu-cuối (E2E) và đối chiếu kết quả chặn lọc trước/sau khi gắn AWS WAF trên CloudFront, đồng thời quản lý đồng bộ kho mã nguồn nhóm và rà soát tài liệu Proposal, Workshop.

Dựa trên kết quả thực hiện thực tế xuyên suốt 12 tuần tính đến mốc nộp báo cáo, mình tự đánh giá bản thân theo các tiêu chí sau:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| :---: | --- | --- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Vận dụng kiến thức An toàn thông tin vào phân quyền IAM, Cognito, OAC, WAF và kiểm thử API trên AWS | ☐ | ✅ | ☐ |
| 2 | **Khả năng học hỏi** | Tự đọc AWS Documentation, làm bài lab từ mạng VPC, EC2 đến kiến trúc Serverless để theo kịp yêu cầu dự án | ☐ | ✅ | ☐ |
| 3 | **Chủ động** | Tự đề xuất tinh gọn các dịch vụ vượt quy mô dự án, viết bộ kiểm thử API và chủ động rà soát chi phí tài khoản | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Theo sát tiến độ chung, hoàn thành phần kiểm thử bảo mật, nhật ký tuần và rà lỗi tài liệu đúng mốc `30/11/2026` | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Giữ thói quen bật MFA, không dùng tài khoản Root cho việc hằng ngày và dọn sạch tài nguyên tính phí sau mỗi buổi test | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Tiếp thu góp ý của mentor và các bạn trong nhóm khi chỉnh sửa luồng nghiệp vụ kho nguyên liệu và thiết kế phân quyền | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trao đổi rõ ràng với Backend, Frontend và Cloud khi thống nhất quy ước mã lỗi `401`/`403` cũng như lúc tổng hợp báo cáo | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp nhịp nhàng cùng 3 thành viên còn lại, chia sẻ bớt đầu việc khi có bạn bị dồn quá nhiều tác vụ hạ tầng | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng giờ giấc họp nhóm, nội quy chương trình FCAJ và văn hóa chia sẻ trong cộng đồng AWS Study Group | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Xác định đúng nguyên nhân các vướng mắc thực tế như Cognito Authorizer không tự chặn chéo group hay lỗi thiếu quyền ghi S3 khi chạy DynamoDB Export | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án / tổ chức** | Đóng góp thiết thực vào độ ổn định, an toàn của SecureTable, tài liệu Workshop chung và 3 bài viết chia sẻ trên nhóm học tập | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Nhìn nhận chung về mức độ hoàn thành mục tiêu học tập và làm dự án trong kỳ thực tập | ☐ | ✅ | ☐ |

### Cần cải thiện

- **Đào sâu hơn về điều tra và phân tích log trên Cloud:** Hiện tại mình mới dừng ở mức cấu hình CloudWatch Logs, API Access Logs và xem CloudTrail Event History ở quy mô nhỏ; cần luyện thêm kỹ năng truy vấn log tập trung và xử lý sự cố trên các hệ thống có lưu lượng lớn hơn.
- **Ước lượng thời gian giai đoạn đầu sát hơn:** Ở những tuần đầu chọn đề tài, nhóm còn mất khá nhiều thời gian cân nhắc phương án chuỗi cửa hàng lớn trước khi chốt gọn về mô hình nhà hàng nhỏ Serverless; mình cần quyết đoán và ước lượng khối lượng việc sớm hơn khi điều phối nhóm.
- **Tự động hóa khâu kiểm tra cấu hình bảo mật:** Một số bước rà soát IAM Policy, S3 Bucket Policy và WAF mình vẫn đối chiếu thủ công trên AWS Console khá nhiều, sắp tới cần rèn thêm cách viết rule kiểm tra tự động ngay từ khâu triển khai.
