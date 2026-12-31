---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Mục tiêu tuần 10:

* Tái cấu trúc và cải thiện mã nguồn trò chơi để dễ đọc hơn
* Triển khai logic xác thực giữa trò chơi và AWS Cognito
* Hoàn thiện phần nền (background) của trò chơi
* Thêm và triển khai hoạt ảnh nhân vật lên máy chủ
* Thực hiện kiểm thử toàn diện cho sản phẩm

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | Tái cấu trúc cơ sở mã hệ thống ghép cặp thành các tập lệnh dễ đọc và có tính mô-đun | 21/12/2026  | 21/12/2026     |
| 3   | Tạo và cập nhật các tài nguyên đồ họa nền mới  | 22/12/2026   | 22/12/2026      |  |
| 4   |  Triển khai logic xác thực người dùng: <ul><li> Kiểm tra token của người dùng khi truy cập vào URL CloudFront của trang web</li><li> Chuyển hướng người dùng giữa trang web trò chơi và AWS Cognito</li><li> Lấy token của người dùng sau khi đăng nhập</li></ul> | 23/12/2026    | 23/12/2026       | |
| 5   |  Gộp các tập lệnh hoạt ảnh do thành viên khác thực hiện <br> Kiểm thử trò chơi trên máy cục bộ | 24/12/2026    | 24/12/2026      | |
| 6   | Đẩy các tài nguyên và tệp tin máy chủ đã cập nhật lên S3 <br> Chạy lại instance EC2 <br> Thực hiện kiểm thử trên sản phẩm workshop vừa được cập nhật  | 25/12/2026   | 25/12/2026      |  |


### Kết quả đạt được tuần 10:
* Cơ sở mã sản phẩm trở nên dễ đọc và vẫn hoạt động như cũ, tuân theo *Nguyên tắc trách nhiệm duy nhất* (SRP - Single Responsibility Principle)
* Quá trình xác thực và chuyển hướng người dùng giữa AWS cognito và trò chơi đã hoạt động như dự kiến
* Đồng bộ hóa hoạt ảnh và nội dung đồ họa cập nhật chạy bình thường.

### Week 10 Achievements:

![Sản phẩm hoàn chỉnh](/images/1-Worklog/1.10-Week10/web_character.jpg)

### Mục tiêu tuần 11:
* Thực hiện các thử nghiệm cuối cùng với người chơi thực tế
* Hoàn thiện và tinh chỉnh workshop cá nhân
* Hoàn thiện và tinh chỉnh workshop nhóm, đề xuất, và cấu trúc AWS tổng thể