---
title: "Worklog Tuần 13"
date: 2026-12-08
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu tuần 13:

* Viết và đăng báo cáo tóm tắt sự kiện AWS re:Invent 2026 Watch & Build Party.
* Sửa các lỗi phát hiện được ở các detection worker và kiểm thử Scoring Engine với nhiều loại mẫu khác nhau.
* Áp dụng thói quen đặt spec trước từ sự kiện: viết yêu cầu và test case trước khi thay đổi code.
* Rà soát bảo mật của dự án: chống SSRF, IAM role theo nguyên tắc đặc quyền tối thiểu và giữ API key ngoài code.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2   | - Sửa các lỗi phát hiện được trong lần test tuần trước của các detection worker. <br> - Kiểm tra cách các worker xử lý khi một job bị lỗi hoặc timeout.| 07/12/2026 | 07/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 3   | - Viết báo cáo tóm tắt sự kiện AWS re:Invent 2026 Watch & Build Party bằng tiếng Anh và tiếng Việt. <br> - Đăng báo cáo lên worklog. | 08/12/2026 | 08/12/2026 | <https://luma.com/2ji5zv18> |
| 4   | - Viết rõ yêu cầu và test case cho các quy tắc chấm điểm (tín hiệu, trọng số và mức độ tin cậy) trước khi thay đổi code, theo thói quen đặt spec trước học được từ sự kiện.  | 09/12/2026 | 09/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 5   | - Kiểm thử Scoring Engine với link an toàn, link đáng ngờ và các mẫu độc hại đã biết. <br> - Điều chỉnh quy tắc chấm điểm dựa trên kết quả. | 10/12/2026 | 10/12/2026 | <https://github.com/thgdoge/AWS-Phishing-Detection> |
| 6   | - Rà soát bảo mật của dự án: chống SSRF, IAM role theo nguyên tắc đặc quyền tối thiểu và giữ API key ngoài code. <br> - Cập nhật ghi chú dự án và tổng kết tuần. | 11/12/2026 | 11/12/2026 | <https://cloudjourney.awsfcaj.com/> |


### Kết quả đạt được tuần 13:

* Hoàn thành và đăng báo cáo sự kiện bằng tiếng Anh và tiếng Việt.
* Sửa các lỗi phát hiện được ở các detection worker và kiểm tra cách chúng xử lý lỗi và timeout. 
* Viết yêu cầu và test case rõ ràng hơn cho các quy tắc chấm điểm trước khi thay đổi code. 
* Kiểm thử Scoring Engine với nhiều loại mẫu khác nhau và điều chỉnh các quy tắc. 
* Rà soát bảo mật của dự án theo các rủi ro chính và cập nhật ghi chú dự án. 
