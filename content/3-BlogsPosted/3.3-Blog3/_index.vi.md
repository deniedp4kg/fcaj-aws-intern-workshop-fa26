---
title: "Blog 3"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# MỞ PUBLIC S3 BUCKET ĐỂ HIỂN THỊ ẢNH TRÊN WEB? ĐÂY LÀ LÝ DO BẠN NÊN DỪNG LẠI

> Bài viết đã đăng trên cộng đồng AWS Study Group VN: [Xem bài đăng gốc trên Facebook](https://www.facebook.com/photo/?fbid=1881847436336225&set=gm.2353568312074794&idorvanity=660548818043427) · Tác giả: **Đỗ Thuận Phát**

![Phục vụ ảnh từ S3 private qua CloudFront + OAC|850](/images/3-BlogsPosted/blog3-cloudfront-oac.png)

Sau khi upload được ảnh lên Amazon S3, bước tiếp theo nhiều bạn hay làm là tắt *Block Public Access* rồi mở quyền đọc cho cả thế giới để gắn thẳng link S3 vào thẻ `<img>`. Cách này chạy được ngay sau vài cú click. Nhưng đi kèm với nó là rủi ro lộ dữ liệu, tốc độ tải chậm ở xa và một khoản phí truyền dữ liệu không hề nhỏ.

Bài này mình tổng hợp kiến trúc chuẩn để phân phối ảnh và web tĩnh bằng **Amazon CloudFront** kết hợp **Origin Access Control (OAC)**. Đọc xong, bạn sẽ biết cách giữ S3 bucket luôn private, hiểu cơ chế hoạt động, cách tính chi phí và vài cái bẫy hay gặp lúc cấu hình.

---

### 1. Vấn đề: Cho người dùng đọc thẳng từ S3 vừa đắt vừa rủi ro

- Phải tắt *Block Public Access* và mở bucket policy cho mọi người; chỉ cần sơ suất cấp nhầm quyền ghi hoặc liệt kê object (`s3:ListBucket`) là lộ toàn bộ danh sách file.
- Mỗi GB ảnh tải thẳng từ S3 ra Internet đều bị tính phí `Data Transfer Out` sau khi hết hạn mức miễn phí của tài khoản.
- Mọi request từ khắp nơi đều phải đi thẳng về một region duy nhất (ví dụ Singapore), vừa tăng độ trễ vừa tốn thêm phí `GET` request về S3.
- S3 Static Website Endpoint mặc định chỉ chạy HTTP, không gắn trực tiếp chứng chỉ HTTPS cho tên miền riêng được.

---

### 2. Khái niệm cơ bản

- **Amazon CloudFront** là mạng phân phối nội dung (CDN) của AWS. Nó lưu bản sao các file tĩnh tại nhiều điểm biên (*Edge Location*) gần người dùng để tải nhanh hơn.
- **Origin Access Control (OAC)** là cơ chế bảo mật giúp CloudFront ký từng request gọi về S3 bằng chuẩn **SigV4**. Nhờ đó, S3 chỉ cho phép đúng CloudFront distribution của bạn đọc file, còn mọi truy cập trực tiếp từ bên ngoài đều bị chặn.
- **Cache Hit và Cache Miss:** Khi file đã có sẵn ở Edge Location gọi là *Cache Hit* (trả về ngay). Chưa có thì là *Cache Miss*, lúc này CloudFront mới phải gọi về S3 lấy file gốc.

Hình dung thế này: S3 là kho trung tâm khóa kín cửa, không cho khách tự vào lấy hàng. CloudFront là chuỗi cửa hàng tiện lợi mở khắp nơi có sẵn hàng bán chạy, và chỉ nhân viên giao hàng có thẻ ngành (**OAC**) mới được vào kho trung tâm nhập thêm hàng khi hết.

---

### 3. Kiến trúc hoạt động (xem sơ đồ)

- **①** Người dùng mở ảnh hoặc truy cập web qua tên miền của ứng dụng, request đi tới Edge Location gần nhất của CloudFront.
- **②** Nếu file đã nằm trong cache (*Cache Hit*), CloudFront trả ảnh về ngay cho người dùng mà không chạm tới S3.
- **③** Nếu chưa có trong cache (*Cache Miss*), CloudFront dùng OAC ký request bằng SigV4 rồi gửi tới **S3 REST API endpoint**.
- **④** S3 kiểm tra bucket policy: request có đến từ đúng dịch vụ `cloudfront.amazonaws.com` và đúng ARN của distribution hay không. Hợp lệ thì S3 trả file về cho CloudFront.
- **⑤** CloudFront lưu bản sao vào cache theo thời gian sống (TTL hoặc header `Cache-Control`) rồi trả kết quả về trình duyệt.

Đoạn `Condition` quan trọng nhất trong S3 Bucket Policy để khóa chặt đúng distribution của bạn:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/media/*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/E1234567890"
    }
  }
}
```

---

### 4. Chi phí: Rẻ hơn khá nhiều so với đọc thẳng S3

Ví dụ một trang web phục vụ **500 GB ảnh mỗi tháng** cho người dùng từ region Singapore (`ap-southeast-1`, tham khảo tháng 11/2026):

- **Đọc thẳng từ S3 ra Internet:** Sau khi trừ 100 GB `Data Transfer Out` miễn phí mỗi tháng của tài khoản, 400 GB còn lại nhân với đơn giá tham chiếu khoảng `0,114 USD/GB` tốn khoảng **45,6 USD/tháng** — chưa kể toàn bộ lượt tải đều tính phí `GET` request lên S3.
- **Đi qua CloudFront:** Gói miễn phí luôn có (*Always Free Tier*) của CloudFront cho **1 TB (1.024 GB)** dữ liệu truyền ra Internet và **10 triệu request HTTP/HTTPS** mỗi tháng, còn phí truyền dữ liệu từ S3 sang CloudFront là **0 USD**. Với 500 GB/tháng, chi phí truyền tải về **0 USD**.

**Chi phí ẩn cần để ý:**
- Tạo quá nhiều lệnh **Invalidation** (xóa cache thủ công) sau mỗi lần deploy: CloudFront miễn phí 1.000 đường dẫn đầu mỗi tháng, vượt ngưỡng sẽ tính tiền theo từng path. Nên dùng tên file có mã hash (ví dụ `app.a1b2c3.js`) để trình duyệt tự tải bản mới mà không cần xóa cache.
- Cấu hình **Cache Policy** forward thừa toàn bộ Header, Cookie hoặc Query String về S3 làm tỷ lệ *Cache Miss* tăng vọt, vừa chậm vừa tốn thêm phí `GET` vào S3.

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp

- **Chọn nhầm S3 Website Endpoint làm Origin:** OAC chỉ hoạt động với **S3 REST API endpoint** (dạng `my-bucket.s3.ap-southeast-1.amazonaws.com`). Nếu điền link website endpoint, CloudFront không dùng được OAC và bạn lại phải mở public bucket.
- **Bucket mã hóa bằng KMS (Customer Managed Key) bị lỗi `403` dù bucket policy đã đúng:** Bạn bắt buộc phải thêm quyền `kms:Decrypt` cho `cloudfront.amazonaws.com` kèm điều kiện `AWS:SourceArn` vào trong **KMS Key Policy**, nếu không CloudFront không giải mã được file.
- **Dùng nhầm OAI cũ từ các bài hướng dẫn trước đây:** AWS đã khuyến nghị chuyển hẳn sang **OAC** vì OAI cũ không hỗ trợ tốt SSE-KMS và nhiều region mới.
- **Quên xử lý lỗi `403`/`404` cho Single Page App (React, Vue):** Khi người dùng bấm F5 ở trang con như `/products/123`, S3 không thấy file tên đó nên trả lỗi. Nên viết một CloudFront Function nhỏ điều hướng về `index.html` thay vì bật Custom Error Response chung cho cả distribution (dễ che mất mã lỗi thật của API nếu dùng chung domain).
- **Không giới hạn prefix trong `Resource` của bucket policy:** Nếu bucket vừa chứa `uploads/` tạm vừa chứa `media/` công khai, chỉ nên cấp `s3:GetObject` cho `arn:aws:s3:::my-bucket/media/*`.

---

### 6. Kiểm chứng thế nào?

- Mở trực tiếp link S3 object trên trình duyệt (`my-bucket.s3.ap-southeast-1.amazonaws.com/media/test.jpg`) → phải bị từ chối với mã lỗi `403 AccessDenied`.
- Mở cùng ảnh đó qua link CloudFront lần đầu, kiểm tra Response Headers trong DevTools → thấy header `x-cache: Miss from cloudfront`.
- Tải lại trang lần thứ hai → header đổi sang `x-cache: Hit from cloudfront`, xác nhận ảnh đã được trả trực tiếp từ cache biên.
- Thử gắn bucket đó vào một CloudFront distribution khác trong tài khoản test → phải bị từ chối `403` vì không khớp `AWS:SourceArn`.

---

### Tóm tắt 3 dòng

- Luôn bật **Block Public Access** cho S3, để CloudFront làm cửa trước phục vụ ảnh và web tĩnh.
- Dùng **OAC** thay cho OAI cũ, và nhớ cấp thêm quyền trong KMS Key Policy nếu bucket mã hóa bằng SSE-KMS.
- Đi qua CloudFront vừa nhanh hơn vừa tận dụng được **1 TB miễn phí mỗi tháng**, rẻ hơn rõ rệt so với tải thẳng từ S3.

---

### Tài liệu tham khảo

- [Restrict access to an Amazon S3 origin (OAC) – Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Request and response behavior for Amazon S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorS3Origin.html)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

*Lưu ý: Kiến trúc này là đề xuất tham khảo, các mức giá tham chiếu tại region Singapore (`ap-southeast-1`) thời điểm tháng 11/2026.*
