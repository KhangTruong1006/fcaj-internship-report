---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 7:

* Triển khai các tài nguyên của dự án lên một instance EC2 để kiểm tra kết nối giữa hai máy
* Tìm hiểu và thực hiện các bài lab về AWS S3
* Tìm hiểu và thực hiện các bài lab về AWS CloudFront
* Di chuyển các tài nguyên đồ họa của dự án từ EC2 instance sang S3 Bucket
* Tham gia sự kiện **AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City**

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | <ul><li>Triển khai các tài nguyên dự án lên một instance EC2</li> <li>Kiểm tra kết nối giữa hai máy thông qua địa chỉ IPv4 công khai của EC2 instance</li></ul> | 30/11/2026| 30/11/2026  |
| 3   | Tìm hiểu và thực hiện các bài lab về AWS S3 | 01/12/2026  | 01/12/2026     | [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/) |
| 4   | Tìm hiểu và thực hiện các bài lab về AWS CloudFront | 02/12/2026   | 02/12/2026      | [CloudFront with S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 5   | <ul><li>Di chuyển các tài nguyên đồ họa của dự án từ EC2 sang S3</li> <li>Thiết lập và hiệu chỉnh kết nối giữa CloudFront và S3</li> <li>Thực hiện các kiểm thử đơn giản từ hai máy khác nhau thông qua URL do CloudFront tạo ra</li></ul>| 03/12/2026   | 03/12/2026     |  |
| 7   | Tham gia sự kiện **AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City** | 05/12/2026   | 05/12/2026      | |


### Kết quả đạt được tuần 7:
* Hiểu rõ mục tiêu chính của `S3`: Một dịch vụ lưu trữ dữ liệu (dưới dạng các đối tượng - objects) với kích thước đa dạng bên trong các "bucket" (thùng chứa).
* Hiểu rằng S3 đảm bảo các yếu tố về khả năng mở rộng, tính sẵn sàng của dữ liệu, bảo mật và hiệu suất.
* Nắm vững sự khác biệt cơ bản giữa S3 Bucket và S3 Object:
  * **S3 Bucket:** Là thùng chứa cấp cao nhất, có tên gọi duy nhất trên toàn bộ các tài khoản AWS trên toàn cầu, dùng để chứa các đối tượng (objects) và được đặt tại một khu vực (region) AWS cụ thể. 
  * **S3 Object:** Là tệp tin hoặc dữ liệu thực tế được lưu trữ bên trong một bucket, với tên gọi duy nhất trong phạm vi bucket đó.

* Hiểu các nguyên tắc bảo mật cơ bản đối với AWS S3 và CloudFront:
  * **AWS S3:** Không nên để lộ các bucket hoặc bất kỳ đối tượng nào ra Internet, trừ khi thực sự cần thiết. 
  * **AWS CloudFront:** Đóng vai trò là cầu nối giữa người dùng/Internet và trang web tĩnh sử dụng S3; giúp ngăn chặn các kết nối độc hại, xác thực người dùng và tăng tốc độ kết nối.

* Tải thành công các tệp trò chơi lên một instance EC2.
* Chơi trọn vẹn một ván trò chơi với thành viên khác thông qua một thiết bị riêng biệt.
* Truy cập được trò chơi thông qua URL của CloudFront sau khi đã di chuyển các tài nguyên đồ họa và tập lệnh (script) của trò chơi sang S3.
* Nắm bắt cách tích hợp AI Agent (Kiro) vào quy trình phát triển phần mềm trong suốt sự kiện.

### Ảnh chụp tuần 7
#### AWS S3 Labs
* Bucket S3 đầu tiên <br>
![Bucket S3 đầu tiên](/images/1-Worklog/1.7-Week7/S3_Lab-First_Bucket.png)

* Tải tài nguyên lên S3 bucket <br>
![Tải tài nguyên lên S3 bucket](/images/1-Worklog/1.7-Week7/S3_Lab-Upload_Resources.png)

* Chỉnh sửa dịch vụ lưu trữ trang web tĩnh <br>
![Chỉnh sửa dịch vụ lưu trữ trang web tĩnh](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Hosting.png)

![Chỉnh sửa dịch vụ lưu trữ trang web tĩnh - Thành công](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Hosting_Success.png)

* Mở website ra public <br>
![Mở website ra public](/images/1-Worklog/1.7-Week7/S3_Lab-Make_Public.png)

![Mở website ra public - thành công](/images/1-Worklog/1.7-Week7/S3_Lab-Make_Public_Successful.png)

* Truy cập website thông qua S3 <br>
![Truy cập website thông qua S3](/images/1-Worklog/1.7-Week7/S3_Lab-S3_Website.png)

#### AWS CloudFront (Một phần của S3)
* Đặt tên CloudFront <br>
![Đặt tên CloudFront](/images/1-Worklog/1.7-Week7/S3_Lab-CloudFront_1.png)

* Tạo CloudFront <br>
![Tạo CloudFront](/images/1-Worklog/1.7-Week7/S3_Lab-CloudFront_2.png)


* Chỉnh sửa chính sách Bucket<br>
![Chỉnh sửa chính sách Bucket](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Bucket_Policy.png)


#### S3 Versioning
* Tải lên index.html mới<br>
![Tải lên index.html mới](/images/1-Worklog/1.7-Week7/S3_Lab-S3_New_Version.png)

* Hiển thị các phiên bản index.html<br>
![Hiển thị các phiên bản](/images/1-Worklog/1.7-Week7/S3_Lab-Show_Versions.png)

* Tựa đề trang mới<br>
![Tựa đề trang mới](/images/1-Worklog/1.7-Week7/S3_Lab-S3_New_Version.png)

### Mục tiêu tuần 8:
* Tìm hiểu và thực hiện các bài lab về AWS CloudWatch
* Tìm hiểu và thực hiện các bài lab về AWS DynamoDB
* Tìm hiểu và thực hiện các bài lab về AWS EC2 AutoScaling
