---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

{{% notice warning %}} 
⚠️ **Note:** Hoàn thiện
{{% /notice %}}

### Mục tiêu tuần 2:
* Tìm hiểu và làm lab về AWS VPC
* Tìm hiểu AWS EC2

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |  <ul><li>Tìm hiểu thuật ngữ liên quan tới VPC: `Subnet`, `Route table`, `Internet Gateway`, `NAT Gateway`</li> <li> Tìm hiểu về tường lửa của VPC: `Security Group`, `Network ACLs`, `Resource Map` </ul> | 10/26/2026 | 10/26/2026      | [AWS Virtual Private Cloud](https://www.youtube.com/watch?v=O9Ac_vGHquM) <br> [Giới thiệu về VPC](https://000003.awsfcaj.com/1-introduce/) <br> [Tường lửa trong VPC](https://000003.awsfcaj.com/2-firewallinvpc/)|
| 3   | <ul><li> Thiết lập `VPC` cơ bản và các thành phần(`Subnet`, `Internet Gateway` (IGW), `Route Table`, `Security Group`, `Flow logs`) <li> Triển khai và gán một instance EC2 đơn giản vào VPC đã tạo</ul>| 10/27/2026 | 10/27/2026      | [Chuẩn bị VPC](https://000003.awsfcaj.com/3-prerequisite/) <br> [Triển khai Amazon EC2 Instance](https://000003.awsfcaj.com/4-createec2server/) |
| 4   | - Tạo AWS Free Tier account <br> - Tìm hiểu AWS Console & AWS CLI <br> - **Thực hành:** <br>&emsp; + Tạo AWS account <br>&emsp; + Cài AWS CLI & cấu hình <br> &emsp; + Cách sử dụng AWS CLI | 13/08/2025   | 13/08/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Tìm hiểu EC2 cơ bản: <br>&emsp; + Instance types <br>&emsp; + AMI <br>&emsp; + EBS <br>&emsp; + ... <br> - Các cách remote SSH vào EC2 <br> - Tìm hiểu Elastic IP   <br>                  | 14/08/2025   | 15/08/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - **Thực hành:** <br>&emsp; + Tạo EC2 instance <br>&emsp; + Kết nối SSH <br>&emsp; + Gắn EBS volume                                                                                         | 15/08/2025   | 15/08/2025      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 2:

* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản: 
  * Compute
  * Storage
  * Networking 
  * Database
  * ...

* Đã tạo và cấu hình AWS Free Tier account thành công.

* Làm quen với AWS Management Console và biết cách tìm, truy cập, sử dụng dịch vụ từ giao diện web.

* Cài đặt và cấu hình AWS CLI trên máy tính bao gồm:
  * Access Key
  * Secret Key
  * Region mặc định
  * ...

* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:

  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2
  * Tạo và quản lý key pair
  * Kiểm tra thông tin dịch vụ đang chạy
  * ...

* Có khả năng kết nối giữa giao diện web và CLI để quản lý tài nguyên AWS song song.
* ...

### Ảnh chụp tuần 2
#### Chuẩn bị VPC đầu tiên
* Tạo VPC <br>
![First VPC](/images/1-Worklog/1.2-Week2/VPC_Lab-First_VPC.png)

* Tạo VPC Subnets <br>
![First VPC Subnets](/images/1-Worklog/1.2-Week2/VPC_Lab-Subnets.png)

#### Khởi động AWS EC2 Instance
* Các EC2 instance <br>
![EC2 Instances](/images/1-Worklog/1.2-Week2/VPC_Lab-EC2_Instances.png)

* Thiết lập kết nối vào EC2 private instance thông qua MobaXterm<br>
![Thiết lập kết nối vào EC2 private instance thông qua MobaXterm](/images/1-Worklog/1.2-Week2/VPC_Lab-Connect_To_EC2.png)

* Ping google.com từ private instance sau khi tạo NAT gateway<br>
![Ping google.com từ private instance sau khi tạo NAT gateway](/images/1-Worklog/1.2-Week2/VPC_Lab-Ping_Google.png)

* Tạo CloudWatch để giám sát gói tin mất của NAT Gateway <br>
![Tạo CloudWatch để giám sát gói tin mất của NAT Gateway](/images/1-Worklog/1.2-Week2/VPC_LAB-NAT_Alarm.png)

* Tạo VPC flowlogs cho những kết nối bị từ chối<br>
![Tạo VPC flowlogs cho những kết nối bị từ chối](/images/1-Worklog/1.2-Week2/VPC_Lab-Flowlogs.png)

#### Thiết lập kết nối site-to-site VPN
* Tạo VPC cho VPN<br>
![Create VPC cho VPN](/images/1-Worklog/1.2-Week2/VPC_Lab-ASG_VPN.png)

* Customer Gateway <br>
![Tạo Customer Gateway](/images/1-Worklog/1.2-Week2/VPC_Lab-Customer_Gateway.png)

* Tạo kết nối VPN <br>
![Create VPN connection](/images/1-Worklog/1.2-Week2/VPC_Lab-VPN_Connection.png)

### Mục tiêu tuần 3:
* Làm lab về AWS `Elastic Compute Cloud (EC2)`
* Tìm hiểu và làm lab của AWS `Relational Database Service (RDS)`
* Lên ý tưởng và lập kế hoạch dự án workshop với các thành viên khác trong nhóm
