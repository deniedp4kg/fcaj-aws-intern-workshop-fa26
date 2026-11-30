---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### 1. Thông tin chung về sự kiện

* **Tên sự kiện:** Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam
* **Diễn giả chính:** **Dr. Werner Vogels** – Vice President & Chief Technology Officer tại Amazon
* **Đơn vị tổ chức:** AWS First Cloud AI Journey x Amazon – Tổ chức bởi anh **Huỳnh Hoàng Long**
* **Thời gian:** Từ 08:30, Thứ Sáu ngày 02/10/2026
* **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, Số 02 Hải Triều, Quận 1, TP. Hồ Chí Minh
* **Vai trò:** Người tham dự
* **Link bài viết sự kiện trên AWS Study Group VN:** [Xem bài đăng sự kiện trên Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2293508058080820/)

![Ảnh chụp tập thể cùng Dr. Werner Vogels và các thành viên First Cloud AI Journey tại Văn phòng AWS TP.HCM|700](/images/4-EventParticipated/event2-werner-group.jpg)

---

### 2. Mục đích của sự kiện

* Mang đến cơ hội đối thoại trực tiếp giữa **Dr. Werner Vogels – CTO của Amazon** với các thực tập sinh và kỹ sư trẻ thuộc chương trình **First Cloud AI Journey** tại Việt Nam.
* Chia sẻ góc nhìn dài hạn về điện toán đám mây, trí tuệ nhân tạo và cách lựa chọn công nghệ thực chất để giải quyết các bài toán đời sống tại Việt Nam.
* Truyền tải tư duy thiết kế hệ thống tiết kiệm mà bền vững (*The Frugal Architect*), tinh thần **“Invent and Simplify”** và trách nhiệm bảo mật của người kỹ sư phần mềm.

---

### 3. Nội dung nổi bật từ buổi chia sẻ của Dr. Werner Vogels

#### 1. Tư duy "The Frugal Architect" & Thiết kế chịu lỗi
* **Chi phí và bảo mật là ràng buộc thiết kế ngay từ đầu:** Một kiến trúc tốt không phải là ghép thật nhiều dịch vụ đắt tiền, mà là coi chi phí vận hành và an toàn thông tin như tiêu chí bắt buộc ngay từ bản phác thảo đầu tiên.
* **“Everything fails, all the time”:** Hệ thống thực tế luôn có khả năng gặp lỗi mạng, gửi trùng yêu cầu hoặc gián đoạn dịch vụ; vì vậy cần thiết kế giao dịch nhất quán, cơ chế thử lại an toàn và sao lưu phục hồi rõ ràng.

#### 2. Giải quyết bài toán sát thực tế quanh mình
* Công nghệ hay AI chỉ thực sự có ý nghĩa khi giải quyết đúng nỗi đau vận hành cụ thể của người dùng cuối — chẳng hạn như bài toán sổ sách, tồn kho, đơn hàng của các cửa hàng và quán ăn nhỏ tại Việt Nam.

#### 3. Kỷ luật bảo mật trong thời đại AI hỗ trợ lập trình
* Công cụ AI giúp sinh mã và cấu hình nhanh hơn rất nhiều, nhưng người kỹ sư vẫn là người chịu trách nhiệm cuối cùng trước mỗi quyền trong IAM Policy, mỗi đường dẫn API mở ra Internet và mỗi dữ liệu người dùng được lưu trữ.

#### 4. Lời khuyên về việc giữ vững kiến thức nền
* Công cụ mới xuất hiện liên tục, nhưng các nguyên lý gốc về mạng TCP/IP, DNS, HTTP, cơ sở dữ liệu, mã hóa và xác thực – phân quyền thì luôn giữ nguyên giá trị. Sinh viên cần nắm chắc gốc rễ đó song song với thực hành làm sản phẩm thật.

---

### 4. Bài học rút ra & Ứng dụng vào kỳ thực tập

* **Tinh gọn kiến trúc đúng tinh thần "Frugal Architect":** Chia sẻ của Dr. Werner giúp mình và cả nhóm tự tin cắt bỏ những dịch vụ vượt quá quy mô nhà hàng nhỏ (như máy chủ chạy 24/7 hay các dịch vụ tốn phí cố định cao) để giữ ngân sách tham chiếu của **SecureTable** gọn ở mức $7.60/tháng mà vẫn đáp ứng trọn vẹn nghiệp vụ.
* **Đặt bảo mật từ bản vẽ đầu tiên (*Security from Day 1*):** Trong vai trò phụ trách AppSec và điều phối nhóm, mình áp dụng trực tiếp nguyên tắc này khi thiết kế mô hình STRIDE, khóa phiên đặt món QR theo hóa đơn đang mở, kiểm tra nhóm quyền kép ở API Gateway + Lambda và xử lý xung đột tồn kho bằng DynamoDB Transactions.

---

### 5. Hình ảnh chụp cùng nhóm tại sự kiện

![Hình chụp cùng nhóm tại sự kiện Fireside Chat with Dr. Werner - Tầng 26 Bitexco|700](/images/4-EventParticipated/event2-werner-checkin.jpg)
