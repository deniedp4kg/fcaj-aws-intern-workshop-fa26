---
title: "Blog 1"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# VẪN DÁN MẬT KHẨU DATABASE VÀO ENVIRONMENT VARIABLES CỦA LAMBDA? ĐÂY LÀ CÁCH SỬA ĐÚNG

> Bài viết đã đăng trên cộng đồng AWS Study Group VN: [Xem bài đăng gốc trên Facebook](https://www.facebook.com/photo?fbid=1881852033002432&set=gm.2353573508740941&idorvanity=660548818043427) · Tác giả: **Đỗ Thuận Phát**

![Bỏ mật khẩu khỏi Environment Variables của Lambda|850](/images/3-BlogsPosted/blog1-lambda-secrets.png)

Khi mới làm dự án trên AWS, cách tiện nhất để truyền mật khẩu database hay API key vào Lambda là dán thẳng vào mục `Environment Variables` trên Console. Viết `os.environ` là lấy ra dùng được ngay. Nhưng đổi lại là hàng loạt rủi ro bảo mật: ai có quyền xem cấu hình hàm đều thấy rõ mật khẩu, và mỗi lần đổi mật khẩu phải đi sửa lại hàng loạt hàm khác nhau.

Bài này mình tổng hợp cách tách bí mật ra khỏi biến môi trường bằng **AWS Systems Manager Parameter Store** và **AWS Secrets Manager**. Đọc xong, bạn sẽ biết khi nào nên chọn dịch vụ nào cho đỡ tốn tiền, cách đọc có cache để không bị nghẽn và các cái bẫy rất dễ dính khi triển khai.

---

### 1. Vấn đề: Biến môi trường không được thiết kế cho bí mật nhạy cảm

- Mọi giá trị trong `Environment Variables` hiển thị dưới dạng văn bản rõ trên AWS Console cho bất kỳ ai có quyền đọc cấu hình hàm (`lambda:GetFunctionConfiguration`).
- Dễ bị lộ qua file cấu hình IaC (như `terraform.tfvars`, `template.yaml`) hoặc qua lịch sử build CI/CD nếu cấu hình không cẩn thận.
- Khi cần xoay vòng mật khẩu định kỳ hoặc khi nghi bị lộ, bạn phải cập nhật và triển khai lại toàn bộ các dịch vụ đang dùng chung biến đó.
- Ngược lại, nhiều bạn biết đến Secrets Manager nên đưa luôn toàn bộ 20 biến cấu hình nhỏ vào đó, khiến hóa đơn phát sinh chi phí cố định mỗi tháng một cách không cần thiết.

---

### 2. Khái niệm cơ bản

- **AWS Systems Manager Parameter Store** là kho lưu trữ cấu hình và bí mật theo cấu trúc đường dẫn (ví dụ `/my-app/prod/stripe-key`). Kiểu `SecureString` cho phép mã hóa giá trị bằng AWS KMS. Tầng **Standard** miễn phí lưu trữ (lưu được tối đa 10.000 tham số, mỗi tham số tối đa 4 KB).
- **AWS Secrets Manager** là dịch vụ chuyên sâu để quản lý bí mật. Điểm mạnh nhất của nó là tính năng tự động xoay vòng mật khẩu (*automatic rotation*) tích hợp sẵn với RDS, DocumentDB, Redshift và hỗ trợ chia sẻ bí mật giữa nhiều tài khoản AWS. Dịch vụ này tính phí theo từng secret mỗi tháng và theo số lượt gọi API.
- **AWS Parameters and Secrets Lambda Extension** là một lớp (*Layer*) do AWS cung cấp chạy ngay bên trong môi trường Lambda, giúp lấy bí mật và lưu tạm trong bộ nhớ (*cache*) để ứng dụng không phải gọi API ra ngoài ở mỗi request.

Hình dung thế này: `Environment Variables` giống như tờ giấy nhớ dán ngay trên màn hình máy tính, ai đi ngang cũng đọc được. `Parameter Store` giống ngăn tủ có khóa miễn phí dùng để cất giấy tờ và chìa khóa ít đổi. Còn `Secrets Manager` giống dịch vụ két sắt cao cấp có nhân viên định kỳ tự đổi mã khóa hộ bạn, nên sẽ có phí thuê hàng tháng.

---

### 3. Kiến trúc đọc bí mật có Cache (xem sơ đồ)

- **①** Khi hàm Lambda khởi chạy hoặc khi cache hết hạn, code ứng dụng gọi tới Lambda Extension qua cổng cục bộ `http://localhost:2773` kèm header `X-Aws-Parameters-Secrets-Token`.
- **②** Nếu chưa có dữ liệu trong cache, Extension dùng IAM Role của chính Lambda gọi tới Parameter Store (kèm cờ giải mã) hoặc Secrets Manager.
- **③** AWS KMS kiểm tra quyền `kms:Decrypt` của IAM Role rồi giải mã giá trị bí mật trả lại cho Extension.
- **④** Extension lưu tạm giá trị trong bộ nhớ (ví dụ TTL 5 phút) rồi trả cho ứng dụng để kết nối RDS hoặc API bên thứ ba. Các request tiếp theo trên cùng container đọc thẳng từ bộ nhớ cục bộ, không gọi lại API AWS.

Đoạn code Python ngắn lấy tham số từ Lambda Extension qua `localhost` (nhớ tận dụng cache của Extension thay vì gọi thẳng `boto3` liên tục trong mỗi request):

```python
import os, json, urllib.request

def get_secret_param(name):
    url = f"http://localhost:2773/systemsmanager/parameters/get?name={name}&withDecryption=true"
    req = urllib.request.Request(url)
    req.add_header("X-Aws-Parameters-Secrets-Token", os.environ["AWS_SESSION_TOKEN"])
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["Parameter"]["Value"]
```

---

### 4. Chi phí: Chọn đúng công cụ và bật Cache tiết kiệm gần 95%

Ví dụ một ứng dụng tại region Singapore (`ap-southeast-1`, tham khảo tháng 11/2026) có **10 cấu hình/API key** không cần tự động xoay vòng và **1 mật khẩu RDS** cần xoay vòng tự động, chạy **1 triệu lượt gọi Lambda** mỗi tháng:

- **Đưa cả 11 mục vào Secrets Manager và gọi trực tiếp không cache** *(đơn giá tham chiếu 0,40 USD/secret/tháng và 0,05 USD cho mỗi 10.000 lượt gọi API)*:
  - Tiền lưu trữ: `11 × 0,40 = 4,40 USD/tháng`
  - Tiền gọi API: `(1.000.000 / 10.000) × 0,05 = 5,00 USD/tháng`
  - **Tổng: 9,40 USD/tháng**
- **Tách đúng công cụ** *(10 mục vào Parameter Store Standard giá 0 USD, 1 mật khẩu RDS vào Secrets Manager giá 0,40 USD/tháng)* kết hợp **cache bằng Lambda Extension** *(giảm xuống khoảng 10.000 lượt gọi API/tháng)*:
  - Tiền lưu trữ: `0,40 USD` + tiền gọi API: `1 × 0,05 = 0,05 USD`
  - **Tổng: 0,45 USD/tháng**

**Chi phí ẩn cần để ý:**
- Chuyển Parameter Store sang tầng **Advanced** (khi cần lưu giá trị lớn hơn 4 KB hoặc gắn chính sách hết hạn) hay bật chế độ **Higher Throughput** sẽ bắt đầu phát sinh phí lưu trữ và phí API.
- Dùng **Customer Managed KMS Key** để mã hóa tốn thêm khoảng `1 USD/key/tháng`, trong khi dùng khóa mặc định do AWS quản lý (`aws/ssm` hoặc `aws/secretsmanager`) không mất phí cố định này.

---

### 5. Rút kinh nghiệm: Những bẫy hay gặp

- **Gọi `GetParameter` hoặc `GetSecretValue` ở mỗi lần hàm chạy mà không cache:** Hậu quả là vừa tăng độ trễ, vừa tốn tiền API, và đặc biệt Parameter Store tầng Standard có giới hạn lưu lượng mặc định khá thấp (khoảng 40 request/giây) nên rất dễ dính lỗi `Throttling` khi traffic tăng đột biến.
- **Xóa secret trong Secrets Manager xong tạo lại trùng tên bị báo lỗi:** Mặc định khi xóa, AWS giữ lại trạng thái chờ khôi phục tối thiểu 7 ngày. Nếu bạn đang test bằng Terraform rồi `destroy` và `apply` lại, lệnh tạo sẽ thất bại trừ khi chủ động xóa ngay lập tức trên môi trường test.
- **Cấp quyền IAM quá rộng dạng `Resource: "*"` cho `ssm:GetParameter`:** Một hàm thuộc service A có thể đọc trộm mật khẩu database của service B trong cùng tài khoản. Luôn phân cấp đường dẫn kiểu `/my-app/service-a/*` và khóa chặt `Resource` trong IAM policy theo đúng tiền tố đó.
- **Đổi mật khẩu mới nhưng ứng dụng vẫn dùng mật khẩu cũ trong vài phút:** Nguyên nhân do container ấm của Lambda vẫn đang giữ bản cache cũ. Cần tính trước cơ chế bắt lỗi xác thực database rồi chủ động tải lại mật khẩu mới.
- **Quên nguyên tắc lưu biến môi trường:** Biến môi trường chỉ nên giữ **tên đường dẫn tham số** (ví dụ `DB_SECRET_NAME=/my-app/prod/db`), tuyệt đối không giữ giá trị mật khẩu thật.

---

### 6. Kiểm chứng thế nào?

- Mở tab **Configuration → Environment variables** của hàm Lambda trên AWS Console → xác nhận chỉ còn tên tham số hoặc đường dẫn, không còn mật khẩu hay API key dạng chữ rõ.
- Thử sửa code cho Lambda của service A đọc đường dẫn `/my-app/service-b/db-pass` → phải nhận lỗi `AccessDeniedException` từ IAM.
- Tạm gỡ quyền `kms:Decrypt` khỏi IAM Role của Lambda → gọi lại hàm phải thất bại, chứng tỏ dữ liệu thật sự đang được mã hóa bằng KMS.
- Gọi API hai lần liên tiếp trên cùng container ấm và so sánh thời gian chạy (`Duration`) trong CloudWatch Logs → lần thứ hai phải nhanh hơn rõ rệt do đọc từ cache của Extension thay vì gọi ra mạng.

---

### Tóm tắt 3 dòng

- Đừng dán mật khẩu thật vào `Environment Variables` của Lambda; chỉ lưu tên đường dẫn tham số.
- API key và cấu hình ít đổi thì dùng **Parameter Store Standard (0 USD)**; mật khẩu database cần tự xoay vòng mới dùng **Secrets Manager**.
- Luôn dùng cache (như **Lambda Extension**) để tránh tốn tiền API và tránh bị giới hạn lưu lượng khi có nhiều người dùng.

---

### Tài liệu tham khảo

- [AWS Systems Manager Parameter Store Documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [What is AWS Secrets Manager?](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Using Parameter Store parameters in AWS Lambda functions (Extension)](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)
- [AWS Secrets Manager Pricing](https://aws.amazon.com/secrets-manager/pricing/)

*Lưu ý: Đây là kiến trúc đề xuất tham khảo, chưa phải số đo từ hệ thống chạy thật. Mọi tên đường dẫn và con số 1 triệu request/tháng dùng để minh họa cách tính; các mức giá tham chiếu tại region Singapore (`ap-southeast-1`) tháng 11/2026.*
