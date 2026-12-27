---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---


### Mục tiêu tuần 2:

* Tìm hiểu và làm lab về AWS VPC
* Tìm hiểu AWS EC2

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |  <ul><li>Tìm hiểu thuật ngữ liên quan tới VPC: `Subnet`, `Route table`, `Internet Gateway`, `NAT Gateway`</li> <li> Tìm hiểu về tường lửa của VPC: `Security Group`, `Network ACLs`, `Resource Map` </ul> | 26/10/2026 | 26/10/2026      | [AWS Virtual Private Cloud](https://www.youtube.com/watch?v=O9Ac_vGHquM) <br> [Giới thiệu về VPC](https://000003.awsfcaj.com/1-introduce/) <br> [Tường lửa trong VPC](https://000003.awsfcaj.com/2-firewallinvpc/)|
| 3   | <ul><li> Thiết lập `VPC` cơ bản và các thành phần(`Subnet`, `Internet Gateway` (IGW), `Route Table`, `Security Group`, `Flow logs`) <li> Triển khai và gán một instance EC2 đơn giản vào VPC đã tạo</ul>| 27/10/2026 | 27/10/2026      | [Chuẩn bị VPC](https://000003.awsfcaj.com/3-prerequisite/) <br> [Triển khai Amazon EC2 Instance](https://000003.awsfcaj.com/4-createec2server/) |
| 4   | Thiết lập kết nối Site-to-site VPN  | 28/10/2026  | 28/10/2026   | [Thiết lập kết nối Site-to-site VPN](https://000003.awsfcaj.com/5-vpnsitetosite/) |
| 5   | Tìm hiểu về EC2 cơ bản | 29/10/2026 | 29/10/2026      | [Amazon Elastic Compute Cloud Introduction](https://000004.awsfcaj.com/) |
| 7   |Tham gia AWS October Community Day| 31/10/2026 | 31/10/2026      |  |


### Kết quả đạt được tuần 2:

* Hiểu một số khái niệm cơ bản về VPC: 
  * **Định nghĩa:** Một dịch vụ giúp thiết lập một phân đoạn đám mây AWS được cách ly về mặt logic, đồng thời triển khai các tài nguyên AWS trong một mạng ảo xác định với các cấu hình cụ thể.
  * **Thành phần network:**
    * `Mạng con` (Subnet): Một phân đoạn của dải địa chỉ `IP` trong `VPC`, được xác định bởi khối CIDR, chẳng hạn như `10.0.1.0/24`.
    * `Bảng định tuyến`: Một thành phần VPC quan trọng giúp điều hướng lưu lượng truy cập dựa trên một tập hợp các quy tắc đã được cấu hình trước.
    * `Internet Gateway` (IGW): Một thành phần thiết yếu cho phép các tài nguyên giao tiếp với Internet.
    * `NAT Gateway`: Một dịch vụ do AWS quản lý cho phép các tài nguyên trong các mạng con riêng (private subnet) kết nối với Internet.
  * **Tường lửa:**
      * `Security Group`: Tường lửa ảo hoạt động ở cấp độ Instance và cho phép người dùng định cấu hình các quy tắc cho lưu lượng truy cập đi vào và đi ra.
      * `Network ACLs`: Một lớp bảo mật bổ sung của VPC hoạt động ở cấp độ mạng con (subnet) để kiểm soát lưu lượng truy cập vào và ra khỏi mạng con đó.
      * `Resource Map`: Hình dung hóa lộ trình lưu lượng truy cập giữa các mạng con và Internet

* Hiểu nguyên lý cơ bản của EC2:
  * **Định nghĩa**: Một dịch vụ AWS cung cấp năng lực tính toán có thể mở rộng theo nhu cầu, cho phép khách hàng triển khai máy chủ ảo mà không cần đầu tư vào phần cứng truyền thống.
  * **Loại Instance**: Một tập hợp các tùy chọn xác định cấu hình phần cứng của máy chủ ảo. Loại instance quy định các thuộc tính sau:
    * `Compute`: Lựa chọn CPU, như `Intel` và `AMD`
    * `Memory`: Phân bổ RAM
    * `Storage`: Dung lượng và hiệu suất của bộ nhớ cục bộ
    * `Network Performance`: Khả năng băng thông.
  * **Quản lý bảo mật và truy cập**: EC2 có nhiều cơ chế bảo vệ (`Key pairs`, `Security Group`, `IAM Roles`, `Network ACLs`)
  * **Tính năng chính**:
    * Tự động mở rộng quy mô theo cả chiều ngang và chiều dọc
    * Nhiều tùy chọn cấu hình mạng
    * Tính sẵn sàng cao
    * Quản lý tài nguyên linh hoạt
    * Đa dạng các tùy chọn giám sát và bảo vệ

* Thiết lập thành công VPC cơ bản và kết nối nó với một instance EC2 đơn giản
* Hiểu cách kết nối với một instance EC2 từ máy tính cá nhân
* Kết nối thành công với một instance EC2 nằm trong mạng riêng (private instance)
* Tìm hiểu thêm các chiến lược để lựa chọn dịch vụ AWS phù hợp sau sự kiện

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
