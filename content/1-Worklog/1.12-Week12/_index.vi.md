---
title: "Worklog Tuần 12"
date: 2026-12-06
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tiếp tục xây dựng các detection worker của dự án AWS Phishing Detection Engine.
* Xây dựng phiên bản đầu tiên của logic Scoring Engine: Trust Score từ 0 đến 100 kèm lý do rõ ràng.
* Kết nối các worker với các nguồn reputation bên ngoài và lưu kết quả vào DynamoDB.
* Tham dự AWS re:Invent 2026 Watch & Build Party và thực hành Kiro cùng AI-SDLC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Rà soát kiến trúc và các task còn mở của các detection worker. <br> - Tiếp tục phát triển các detection worker (AWS Lambda) đọc scan job từ các hàng đợi SQS. | 30/11/2026 | 30/11/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 3   | - Kết nối các worker với các nguồn reputation bên ngoài: VirusTotal, Google Safe Browsing, URLhaus và MalwareBazaar. <br> - Lưu API key của bên thứ ba trong AWS Systems Manager Parameter Store thay vì trong code.| 01/12/2026 | 01/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 4   | - Lưu scan job và kết quả vào DynamoDB, thêm result cache có TTL. <br> - Xử lý lỗi và timeout khi nguồn bên ngoài không phản hồi.| 02/12/2026 | 02/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 5   | - Xây dựng phiên bản đầu tiên của logic chấm điểm, kết hợp phân tích nội bộ với kết quả reputation để ra Trust Score từ 0 đến 100. <br> - Trả về lý do rõ ràng và mức độ tin cậy cùng với mỗi điểm số. | 03/12/2026 | 03/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 6   | - Viết test case cho các mẫu an toàn, đáng ngờ và độc hại đã biết, sửa các lỗi phát hiện được. <br> - Tổng kết tiến độ và ghi chú trong tuần. | 04/12/2026 | 04/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 7   | - Tham dự AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City tại Bitexco Financial Tower (09:00 – 12:00). <br> - Xem điểm nhanh session Kiro, nghe chia sẻ về Kiro và AI-SDLC, tham gia mini-hackathon 90 phút build fullstack app cùng Kiro. | 05/12/2026 | 05/12/2026 | <https://luma.com/2ji5zv18> |


### Kết quả đạt được tuần 12:

* Tiếp tục xây dựng các detection worker và kết nối với các nguồn reputation bên ngoài. 
* Lưu scan job và kết quả cache trong DynamoDB, giữ API key ngoài code. 
* Xây dựng phiên bản đầu tiên của Trust Score kèm lý do và mức độ tin cậy. 
* Có trải nghiệm thực hành với Kiro và hiểu ý tưởng của AI-SDLC.
* Gặp gỡ và trao đổi với cộng đồng AWS tại TP. Hồ Chí Minh.
