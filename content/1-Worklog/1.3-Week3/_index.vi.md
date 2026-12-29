---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

{{% notice warning %}} 
⚠️ **Note:** Nhớ kiểm tra
{{% /notice %}}

### Mục tiêu tuần 3:

* Thực hành lab EC2
* Tìm hiểu và làm lab về AWS RDS
* Bàn bạc, lên ý tưởng, và lập kế hoạch cho dự án workshop với các thành viên khác

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |Làm bài lab của EC2: <ul><li> Khởi tạo `Window` EC2 instance</li> <li> Khởi tạo `Linux` EC2 instance</li> <li> Tìm hiểu các chức năng điều khiển cơ bản của EC2</li> <li>Khỏi tạo User Management Application trên Linux instance </li> <li>Cài đặt Node.js trên Windows instance </li> </ul> | 03/11/2026   | 03/11/2026  | [Khởi tạo Microsoft Windows Server 2025 Instance](https://000004.awsfcaj.com/3-launchwindowsinstance/) <br> [Khởi tạo Amazon Linux Instance](https://000004.awsfcaj.com/4-launchlinuxinstance/) <br>  [Amazon EC2 Cơ bản](https://000004.awsfcaj.com/5-amazonec2basic/) <br> [Khởi tạo an AWS User Management Application trên Amazon Linux 2023](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/) <br> [Cài đặt Node.js Applications trên Amazon EC2 Windows](https://000004.awsfcaj.com/7-awsfcjmanagement-windows/) <br>|
| 3   | Tiềm hiểu về AWS RDS | 04/11/2026   | 04/11/2026      |[Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com/) |
| 4   | - Làm RDS lab: <ul><li> Tạo `VPC`, `Security Group`, and `Subnet group` cho database</li> <li>Tạo database và EC2 instances</li> <li>Kết nối vào `RDS` thông qua `EC2` instance và khỏi tạo ứng dụng </li></ul> | 05/11/2026   | 05/11/2026      | [RDS Prequistic](https://000005.awsfcaj.com/2-prerequiste/) [Create RDS database instance](https://000005.awsfcaj.com/3-create-rds/) [Launch EC2 Instance](https://000005.awsfcaj.com/4-create-ec2/) [Application Deployment](https://000005.awsfcaj.com/5-deploy-app/)|
| 5   | Họp và bàn luận về ý tưởng workshop với các thành viên nhóm còn lại| 06/11/2026   | 06/11/2026     |  |
| 6   | Lập kế hoạch cho dự án workshop: <ul><li>Những dịch vụ AWS sẽ dùng trong workshop</li><li> Những tính năng chính sẽ có trong dự án </li> <li>Workshop MVP</li><li>Thời gian và mốc tiến độ cho từng quá trình phát triển</li></ul>   | 07/11/2026   | 07/11/2026      | |


### Kết quả đạt được tuần 3:
* Hiểu cách khởi chạy các instance EC2
* Hiểu cách quản lý và kiểm soát một instance EC2, chẳng hạn như thay đổi loại instance (instance type) thông qua AWS Console
* Hiểu rằng AMI giúp giảm bớt các thao tác thủ công khi cần sao chép một instance
* Kết nối thành công với các instance EC2 thông qua terminal trên máy tính cá nhân hoặc Remote Desktop Protocol (RDP)
* Thực hiện thành công các thao tác trên instance EC2 để tải tài nguyên về instance đó

* Hiểu các mục tiêu chính của AWS RDS:
  * **Định nghĩa**: Một dịch vụ của AWS cho phép khách hàng triển khai và quản lý các cơ sở dữ liệu quan hệ, phù hợp với các yêu cầu lưu trữ dữ liệu có cấu trúc và dữ liệu quan hệ. 
  * **Các hệ thống được hỗ trợ:**
    * Amazon Aurora
    * MySQL
    * MariaDB
    * Oracle
    * SQL Server
    * PostgreSQL
* **Các tính năng chính:**
  * Nhiều tùy chọn lưu trữ (ví dụ: `General Purpose SSD (gp3/gp2)`, `Provisioned IOPS SSD (io1/io2)`)
  * Tính sẵn sàng cao và khả năng phục hồi sau thảm họa
  * Các tính năng bảo mật đa dạng (ví dụ: mã hóa dữ liệu lưu trữ - `Encryption at rest` hoặc mã hóa qua `SSL/TLS`)
  * Khả năng mở rộng linh hoạt

* Tất cả các thành viên trong nhóm đều thống nhất phát triển một trò chơi đấm bốc trực tuyến đơn giản trên nền tảng web với đồ họa 2D.
* Các cơ chế/hệ thống cốt lõi đã được thống nhất bao gồm:
  * `Tấn công`: Các đòn đấm nhẹ, trung bình, và mạnh.
  * `Phòng thủ`: né và đỡ đòn.
  * `Di chuyển`: Tốc độ thay đổi tùy thuộc vào việc nhân vật đang ở trạng thái tấn công hay phòng thủ.
  * `Máu (Health)`: Người chơi gây sát thương lên đối thủ, và lượng máu không thể tự hồi phục.
  * `Thể lực (Stamina)`: Tiêu hao tùy theo loại đòn tấn công và tự hồi phục sau một khoảng thời gian nhất định.
  * `Bộ đếm thời gian (Timer)`: Mỗi trận đấu kéo dài đúng 1 phút 30 giây.
  * `Menu`: Người chơi có thể tham gia hoặc rời khỏi trận đấu thông qua các nút bấm.

* Cả nhóm thống nhất hoàn thành phiên bản sản phẩm khả thi tối thiểu (MVP) trong vòng bảy tuần.
* Được phân công nhiệm vụ phát triển các cơ chế cốt lỗi của trò chơi.


### Ảnh chụp tuần 3
#### EC2 Lab
* Windows và Linux Instances <br>
![Windows và Linux Instances](/images/1-Worklog/1.3-Week3/EC2_Lab-Instances.png)

* Kết nối vào Windows EC2 instance thông qua Remote Desktop Protocal (RDP) <br>
![Kết nối vào Windows EC2 instance thông quaRDP](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_RDP.png)

* Kết nối vào Linux EC2 Instance thông qua MobaXterm <br>
![Kết nối vào Linux EC2 Instance thông qua MobaXterm ](/images/1-Worklog/1.3-Week3/EC2_Lab-Linux_MobaXterm.png)

* Tạo Windows EBS instance snapshot <br>
![Windows instance snapshot](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_Snapshots.png.png)

* Tạo Windows Amazon Machine Image (AMI) <br>
![Windows AMI](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_AMI.png)

* Kết nối vào Windows AMI Instance thông qua RDP <br>
![Kết nối vào Windows AMI Instance thông qua RDP](/images/1-Worklog/1.3-Week3/EC2-Lab-Windows_Server_AMI.png)

{{% notice warning %}} 
⚠️ **Note:** Add RDS screenshots and detail Goals for next four sweeks
{{% /notice %}}
#### RDS Labs


### Mục tiêu tuần 4:
* Develop workshop