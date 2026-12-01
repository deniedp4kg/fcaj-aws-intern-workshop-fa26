---
title: "Các bài blogs đã đăng"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong quá trình tham gia chương trình thực tập **First Cloud AI Journey (FCAJ)**, mình đã tổng hợp kiến thức thực hành và biên soạn **3 bài blog kỹ thuật** kèm sơ đồ kiến trúc tự vẽ đăng trên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj). Nội dung cả 3 bài tập trung vào những lỗi cấu hình bảo mật và chi phí rất hay gặp khi mới triển khai ứng dụng Serverless trên AWS.

---

### [Blog 1 – VẪN DÁN MẬT KHẨU DATABASE VÀO ENVIRONMENT VARIABLES CỦA LAMBDA? ĐÂY LÀ CÁCH SỬA ĐÚNG](3.1-blog1/)

Phân tích rủi ro lộ mật khẩu dạng văn bản rõ khi lưu trực tiếp trong `Environment Variables` của AWS Lambda và hướng dẫn cách tách bí mật sang **AWS Systems Manager Parameter Store** (tầng Standard miễn phí) hoặc **AWS Secrets Manager** (khi cần xoay vòng tự động). Bài viết trình bày kiến trúc đọc bí mật có lưu tạm qua **AWS Parameters and Secrets Lambda Extension** (`localhost:2773`) giúp giảm gần 95% chi phí gọi API và tránh lỗi giới hạn lưu lượng (Throttling).

👉 **Link bài đăng gốc:** [Xem trên AWS Study Group VN](https://www.facebook.com/photo?fbid=1881852033002432&set=gm.2353573508740941&idorvanity=660548818043427)

---

### [Blog 2 – HÓA ĐƠN CLOUDWATCH LOGS CAO HƠN CẢ TIỀN CHẠY LAMBDA? COI CHỪNG MẶC ĐỊNH NEVER EXPIRE](3.2-blog2/)

Giải thích cơ chế tính phí của **Amazon CloudWatch Logs** — nơi chi phí nhập dữ liệu (*Data Ingestion*) đắt gấp hơn 20 lần phí lưu trữ mỗi GB, kết hợp với thiết lập mặc định `Never expire` khiến hóa đơn phình to theo thời gian. Bài viết đề xuất kiến trúc quản lý log gọn nhẹ: tắt log `DEBUG` trên môi trường thật, khai báo sẵn `RetentionInDays` trong IaC, cân nhắc Log Class ngay lúc khởi tạo và đẩy log kiểm toán dài hạn sang **Amazon S3 + Glacier**.

👉 **Link bài đăng gốc:** [Xem trên AWS Study Group VN](https://www.facebook.com/photo/?fbid=1881850276335941&set=gm.2353571818741110&idorvanity=660548818043427)

---

### [Blog 3 – MỞ PUBLIC S3 BUCKET ĐỂ HIỂN THỊ ẢNH TRÊN WEB? ĐÂY LÀ LÝ DO BẠN NÊN DỪNG LẠI](3.3-blog3/)

Chỉ ra các rủi ro lộ lọt dữ liệu và chi phí `Data Transfer Out` khi tắt *Block Public Access* để đọc ảnh trực tiếp từ Amazon S3, đồng thời hướng dẫn kiến trúc chuẩn kết hợp **Amazon CloudFront** và **Origin Access Control (OAC)** ký xác thực SigV4. Giải pháp giúp giữ S3 bucket luôn riêng tư, khóa chặt theo đúng `AWS:SourceArn`, tăng tốc độ tải qua Edge Location và tận dụng hạn mức 1 TB truyền tải miễn phí mỗi tháng của CloudFront.

👉 **Link bài đăng gốc:** [Xem trên AWS Study Group VN](https://www.facebook.com/photo/?fbid=1881847436336225&set=gm.2353568312074794&idorvanity=660548818043427)
