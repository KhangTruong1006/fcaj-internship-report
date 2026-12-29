---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


### Mục tiêu tuần 3:

* Thực hành lab EC2
* Tìm hiểu và làm lab về AWS RDS
* Bàn bạc, lên ý tưởng, và lập kế hoạch cho dự án workshop với các thành viên khác

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Làm quen với các thành viên FCAJ <br> - Đọc và lưu ý các nội quy, quy định tại đơn vị thực tập                                                                                             | 03/11/2026   | 03/11/2026      |
| 3   | - Tìm hiểu AWS và các loại dịch vụ <br>&emsp; + Compute <br>&emsp; + Storage <br>&emsp; + Networking <br>&emsp; + Database <br>&emsp; + ... <br>                                            | 04/11/2026   | 04/11/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Tạo AWS Free Tier account <br> - Tìm hiểu AWS Console & AWS CLI <br> - **Thực hành:** <br>&emsp; + Tạo AWS account <br>&emsp; + Cài AWS CLI & cấu hình <br> &emsp; + Cách sử dụng AWS CLI | 05/11/2026   | 05/11/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Tìm hiểu EC2 cơ bản: <br>&emsp; + Instance types <br>&emsp; + AMI <br>&emsp; + EBS <br>&emsp; + ... <br> - Các cách remote SSH vào EC2 <br> - Tìm hiểu Elastic IP   <br>                  | 06/11/2026   | 06/11/2026     | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - **Thực hành:** <br>&emsp; + Tạo EC2 instance <br>&emsp; + Kết nối SSH <br>&emsp; + Gắn EBS volume                                                                                         | 07/11/2026   | 07/11/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 3:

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


#### RDS Labs


{{% notice warning %}} 
⚠️ **Note:** Add RDS screenshots and detail Goals for next four sweeks
{{% /notice %}}

### Goals for Week 4:
* Develop workshop