---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

- Đồng bộ và rà soát bản mã nguồn cuối cùng (`FrontEnd/`, `Lambda/`, workflow kiểm tra bảo mật) trên kho GitHub chính của nhóm trước hạn nộp báo cáo ngày **30/11/2026**.
- Đối chiếu độ khớp hoàn toàn giữa sơ đồ kiến trúc `SecureTable_Architecture`, bản `2-Proposal` và 10 chương `5-Workshop` với hệ thống thực tế đang vận hành.
- Hoàn thiện xuất bản và kiểm định toàn diện website báo cáo thực tập song ngữ Anh – Việt trên GitHub Pages sẵn sàng nộp bài đúng hạn **30/11/2026**.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đồng bộ và kiểm tra gói mã nguồn bản cuối (`FrontEnd/`, `Lambda/`, `devsecops.yml`) trên kho GitHub nhóm (`Restaurant_Management_AWS` – commit `dbb7f68`)<br>- Rà soát chéo sơ đồ `SecureTable_Architecture` với `2-Proposal` và `5-Workshop` (xác nhận khớp đủ 8 hàm Lambda, 18 bảng DynamoDB On-Demand, phạm vi sao lưu PITR 13 bảng, lịch EventBridge Scheduler, dự toán $7.60/tháng và quy trình `5.10-Cleanup`)<br>- Cấu hình GitHub Actions build Hugo `0.134.3`, kiểm tra toàn bộ 7 mục báo cáo song ngữ Anh – Việt, trang live `d2ywqygwcyo1r7.cloudfront.net`, video Demo và AWS Cost Explorer để hoàn tất nộp báo cáo ngày **30/11/2026** | 30/11/2026 | 30/11/2026 | [GitHub – Restaurant_Management_AWS (dbb7f68)](https://github.com/deniedp4kg/Restaurant_Management_AWS/commit/dbb7f68)<br>[SecureTable Live Demo](https://d2ywqygwcyo1r7.cloudfront.net/)<br>[YouTube – Video Demo SecureTable](https://youtu.be/akbeSvHdy8U)<br>[AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)<br>[GitHub – Báo cáo thực tập cá nhân](https://github.com/deniedp4kg/fcaj-aws-intern-workshop-fa26) |

### Kết quả đạt được tuần 12:

- Hoàn tất đồng bộ sạch sẽ kho mã nguồn chính của nhóm (`Restaurant_Management_AWS`) và xác nhận tài liệu `2-Proposal` cùng `5-Workshop` khớp 100% với hệ thống chạy thực tế trên AWS.
- Xuất bản thành công website báo cáo thực tập cá nhân song ngữ Anh – Việt trên GitHub Pages với đầy đủ 7 mục (12 tuần Worklog, Proposal, 3 bài Blog, 3 bài thu hoạch Event, 10 phần Workshop, Tự đánh giá, Góp ý), kiểm tra không còn lỗi đường dẫn hay chi phí phát sinh ngoài ngân sách, sẵn sàng nộp báo cáo đúng mốc **30/11/2026**.
