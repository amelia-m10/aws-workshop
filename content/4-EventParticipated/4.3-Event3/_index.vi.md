---
title: "Sự kiện 3"
date: 2026-12-05
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Báo cáo tóm tắt: “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### Mục tiêu sự kiện

AWS re:Invent 2026 Watch & Build Party là sự kiện cộng đồng diễn ra trong nửa ngày, từ 09:00 đến 12:00 sáng Thứ Bảy, ngày 05/12/2026, tại tầng 26 tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh. Sự kiện do AWS Student Builder Group HUFLIT tổ chức, mở cho tất cả mọi người yêu thích công nghệ và đặc biệt thân thiện với người mới bắt đầu. Theo trang sự kiện, có khoảng 120 người tham gia.

Sự kiện gồm hai phần. Phần đầu là Watch Party điểm nhanh session về Kiro tại AWS re:Invent 2026. Phần sau là mini-hackathon thực chiến, nơi người tham gia dùng Kiro để xây dựng một ứng dụng fullstack. Các chủ đề chính là Kiro, AI-SDLC (ứng dụng AI vào toàn bộ vòng đời phát triển phần mềm) và cách xây dựng một ứng dụng hoàn chỉnh trong thời gian ngắn với sự hỗ trợ của AI.

### Điểm nổi bật

#### Watch Party: Kiro tại AWS re:Invent 2026

Sự kiện mở đầu bằng phần điểm nhanh session về Kiro tại AWS re:Invent 2026. Phần này giúp mình hiểu bối cảnh AWS đang hướng tới việc phát triển phần mềm có AI hỗ trợ như thế nào, trước khi bắt tay vào tự xây dựng. 

#### Kiro và AI-SDLC

Phần chia sẻ chuyên đề giới thiệu AI-SDLC, tức là dùng AI ở mọi giai đoạn của việc xây dựng phần mềm: yêu cầu, thiết kế, triển khai và kiểm thử, chứ không chỉ gợi ý code. Kiro là công cụ được dùng để thực hành cách tiếp cận này. Điều này thay đổi cách mình hình dung về một công cụ AI viết code. Nó không chỉ là trợ lý tự động hoàn thành code mà còn là một cộng sự có thể đi theo quy trình phát triển từ ý tưởng đến code chạy được.

#### Build Time: Mini-Hackathon cùng Kiro

Sau khi đề thi Build Fullstack App được công bố, người tham gia có 90 phút để tự xây dựng ứng dụng của mình với Kiro. Giới hạn thời gian buộc mọi người phải giữ phạm vi nhỏ, mô tả yêu cầu rõ ràng và lặp lại nhanh. 

#### Lucky Spin, trao giải và cộng đồng

Sự kiện kết thúc với vòng quay may mắn Lucky Spin, phần trao giải thưởng và thời gian trò chuyện với những người tham gia khác. Được xem mọi người tiếp cận cùng một đề bài theo những cách khác nhau là một trong những phần hữu ích nhất của buổi sáng hôm đó.

### Bài học chính

#### Góc nhìn kỹ thuật

- AI-SDLC áp dụng AI cho toàn bộ vòng đời phát triển, vì vậy chất lượng của yêu cầu và thiết kế quan trọng không kém chất lượng của code.
- Một ứng dụng fullstack có thể được xây dựng trong thời gian ngắn khi mục tiêu rõ ràng và công cụ AI được dẫn dắt từng bước.
- Code do AI tạo ra vẫn cần được lập trình viên đọc, kiểm thử và hiểu rõ.

#### Tư duy làm việc

Bài học quan trọng nhất là mô tả vấn đề càng rõ thì kết quả từ công cụ AI càng tốt. Một prompt mơ hồ sẽ cho ra code mơ hồ. Trước khi build, nên tự hỏi:

- Ứng dụng cần làm được gì?
- Ai sẽ sử dụng?
- Các tính năng và dữ liệu chính là gì?
- Phiên bản nhỏ nhất vẫn chạy được là gì?

Khi trả lời rõ những câu hỏi này, Kiro và các công cụ tương tự trở nên hữu ích hơn nhiều.

#### Góc nhìn thực tế

Sự chuẩn bị tạo ra khác biệt rõ rệt. Người tham gia được yêu cầu mang laptop, cài sẵn Kiro và đăng nhập trước, đồng thời chuẩn bị tài khoản GitHub. Những bạn chuẩn bị tốt có thể bắt tay vào build ngay khi đề được công bố, thay vì mất thời gian cài đặt.

### Áp dụng vào dự án FCAJ của mình

Những ý tưởng từ sự kiện này có thể áp dụng vào dự án FCAJ của mình, AWS Phishing Detection Engine. Đây là hệ thống serverless chấm cho một đường link, email hoặc file một Trust Score từ 0 đến 100 kèm theo lý do rõ ràng. Mình phụ trách các detection worker và Scoring Engine.

- **Yêu cầu trước tiên**: mình có thể viết rõ yêu cầu của Scoring Engine trước khi code, ví dụ những tín hiệu nào được kết hợp, điểm số được tính ra sao và mức độ tin cậy được báo cáo thế nào. Đây là thói quen đặt spec trước, giống với cách thực hành trong AI-SDLC.
- **Chia việc thành các task nhỏ**: các detection worker (hàm AWS Lambda đứng sau Amazon SQS) là những đơn vị nhỏ và tách biệt. Vì vậy chúng phù hợp để build và kiểm thử từng cái một cùng công cụ AI.
- **Kiểm thử**: công cụ AI có thể giúp sinh test case cho các quy tắc chấm điểm, ví dụ link an toàn, link đáng ngờ và các mẫu độc hại đã biết. Mình vẫn cần tự xem lại kết quả.
- **Bảo mật vẫn do mình chịu trách nhiệm**: dự án xử lý link và file đáng ngờ, nên IAM role theo nguyên tắc đặc quyền tối thiểu, chống SSRF và giữ API key ngoài code (AWS Systems Manager Parameter Store) không thể giao hết cho code do AI sinh ra. Mình sẽ đối chiếu mọi gợi ý của AI với các quy tắc này và không đưa secret vào prompt.

### Trải nghiệm sự kiện

#### Học bằng cách xây dựng

Khác với sự kiện chỉ có phần nghe thuyết trình, sự kiện này yêu cầu mọi người tự build một sản phẩm ngay trong buổi sáng. Dùng Kiro với một đề bài thật giúp mình học được về phát triển phần mềm có AI hỗ trợ nhiều hơn so với chỉ ngồi nghe.

#### Không gian thân thiện với người mới

Sự kiện mở cho người mới bắt đầu và không khí cũng thể hiện đúng điều đó. Những người có trình độ khác nhau ngồi làm cạnh nhau, hỏi nhau và chia sẻ những gì hiệu quả.

#### Kết nối với cộng đồng

Được gặp các bạn sinh viên và lập trình viên trong cộng đồng AWS tại TP. Hồ Chí Minh là cơ hội tốt để trao đổi ý tưởng, thấy nhiều cách tiếp cận khác nhau cho cùng một vấn đề và học hỏi lẫn nhau.

#### Bài học rút ra

Công cụ AI giúp build nhanh hơn nhưng không thay thế việc hiểu vấn đề. Kết quả chỉ tốt khi yêu cầu mình đưa ra rõ ràng và mình xem lại cẩn thận sau đó. Mình muốn mang thói quen này, gồm yêu cầu rõ ràng, làm từng bước nhỏ và kiểm tra kỹ, vào dự án FCAJ của mình.

#### Một số hình ảnh sự kiện

![alt text](5c1ec8d0-a761-4cf5-82ff-554ac4a32ba5.jpg)
![alt text](a57237e3-f423-4238-be2a-6168069483d0.jpg)
![alt text](061b3a36-9e41-4b52-b706-ebd1d075e8a8.jpg)
![alt text](ae6640a7-c11a-4be3-b2df-fdb021ca9a03.jpg)
![alt text](387dd896-38ab-43e8-94c4-eb868ae912d7.jpg)

> Nhìn chung, sự kiện cho mình thấy build cùng AI là một kỹ năng riêng: xác định vấn đề rõ ràng, làm từng bước nhỏ và luôn kiểm tra lại kết quả.
