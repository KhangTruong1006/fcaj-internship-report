---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Mục tiêu tuần 8:

* Tìm hiểu và thực hiện các bài thực hành về AWS CloudWatch
* Tìm hiểu AWS DynamoDB
* Tìm hiểu và thực hiện các bài thực hành về AWS EC2 Auto Scaling
* Xây dựng ý tưởng cho các tài nguyên đồ họa trong trò chơi

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | | 07/12/2026   | 07/12/2026      |[Amazon CloudWatch Workshop](https://000008.awsfcaj.com/) <br> [Tính năng CloudWatch](https://aws.amazon.com/cloudwatch/features/)|
| 3   | Tìm hiểu về nguyên lý cơ bản của DynamoDB: `Core Components`, `Primary Key`, `Secondary Index`, `Naming Rules and Data Types`, `Read Consistency`, và `Read/Write Capacity Mode`  |  08/12/2026 |  08/12/2026    | [Làm việc với Amazon DynamoDB](https://000060.awsfcaj.com/) <br> [Giới thiệu về DynamoDB](https://000060.awsfcaj.com/1-introduce/) |
| 5   | Tìm hiểu và thực hiện các bài thực hành về AWS EC2 Auto Scaling | 10/12/2026   | 10/12/2026      | [Amazon EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 6   | | 11/12/2026  | 11/12/2026     |  |


### Kết quả đạt được tuần 8:
* Hiểu các khái niệm cơ bản về AWS CloudWatch:
  * **Định nghĩa:** Một dịch vụ của AWS giúp giám sát, thu thập các chỉ số (metrics) và nhật ký (logs) từ các tài nguyên AWS và ứng dụng khác; đồng thời hiển thị dữ liệu dưới dạng biểu đồ và gửi cảnh báo cho người dùng khi có vấn đề bất thường xảy ra. 
  * **Các tính năng chính:**
    * `Metric` (Chỉ số): Chuỗi dữ liệu theo thời gian, ví dụ như `CPUUtilization` (mức sử dụng CPU) của một instance EC2. Chỉ số nằm trong một không gian tên (namespace) và được xác định thông qua các chiều (dimension).
    * `Logs` (Nhật ký): Thu thập và lưu trữ các sự kiện nhật ký trong các `Log Group` (nhóm nhật ký) và `Log Stream` (luồng nhật ký). Người dùng có thể truy vấn để xem dữ liệu này thông qua `Logs Insights`.
    * `Alarms` (Cảnh báo): Giám sát sự thay đổi của một hoặc nhiều chỉ số, sau đó gửi thông báo qua **Amazon SNS** khi các chỉ số này đạt đến ngưỡng thiết lập.
    * `Dashboard` (Bảng điều khiển): Các trang tùy chỉnh hiển thị biểu đồ và các tiện ích cảnh báo.

* Hiểu các khái niệm cơ bản về AWS DynamoDB:
  * **Định nghĩa:** Một dịch vụ cơ sở dữ liệu NoSQL phân tán, không cần quản lý máy chủ (serverless) và được quản lý toàn diện (fully managed), mang lại hiệu suất nhanh, ổn định cùng khả năng mở rộng linh hoạt.
  * **Các thành phần cốt lõi:**
    * `Table` (Bảng): Tập hợp các mục (item) dùng để lưu trữ dữ liệu.
    * `Item` (Mục): Tương đương với khái niệm bản ghi (record), hàng (row) hoặc bộ dữ liệu (tuple) trong các cơ sở dữ liệu khác. Mỗi bảng có thể chứa từ không đến nhiều mục. 
    * `Attribute` (Thuộc tính): Tương đương với cột (column) trong cơ sở dữ liệu quan hệ; mỗi mục có thể bao gồm một hoặc nhiều thuộc tính. 
  * **Primary Key (Khóa chính):** Định danh duy nhất cho mỗi mục trong bảng. DynamoDB hỗ trợ hai loại khóa chính:
    * `Partition Key` (Khóa phân vùng): Khóa chính đơn nhất. 
    * `Composite Key` (Khóa phức hợp): Bao gồm hai thuộc tính khóa là `Partition Key` (khóa phân vùng) và `Sort Key` (khóa sắp xếp), giúp tăng tính linh hoạt khi truy vấn dữ liệu. 
  * **Secondary Index (Chỉ mục phụ):** Cho phép truy vấn bảng dựa trên các thuộc tính khác thay vì chỉ phụ thuộc hoàn toàn vào khóa chính. 
  * **Quy tắc đặt tên và Kiểu dữ liệu:**
    * `Quy tắc đặt tên`: Tên có phân biệt chữ hoa/chữ thường, phải được mã hóa theo chuẩn `UTF-8` và có độ dài từ 3 đến 255 ký tự. 
    * `Kiểu dữ liệu`: DynamoDB hỗ trợ nhiều kiểu dữ liệu cho các thuộc tính trong bảng (bao gồm `Scalar`, `Document` và `Set`). * **Tính nhất quán khi đọc (Read Consistency):**
    * `Đọc với tính nhất quán cuối cùng (Eventually Consistent Reads)`: Có thể trả về thông tin cũ nếu một thao tác ghi dữ liệu vừa diễn ra cách đây vài mili giây.
    * `Đọc với tính nhất quán mạnh (Strongly Consistent Reads)`: Luôn trả về dữ liệu mới nhất.
  * **Chế độ dung lượng đọc/ghi (Read/Write Capacity Mode):**
    * Chế độ `Theo yêu cầu (On-demand)`: DynamoDB linh hoạt thích ứng với các thay đổi theo thời gian thực và áp dụng cơ chế thanh toán dựa trên mức sử dụng thực tế. 
    * Chế độ `Được cung cấp sẵn (Provisioned)`: DynamoDB tự động mở rộng quy mô dựa trên các cấu hình đã thiết lập.

* Hiểu rõ mục đích của `Auto Scaling Group (ASG)` trên EC2:
  * **Tính sẵn sàng cao (High Availability):** Đảm bảo ứng dụng luôn khả dụng với người dùng bằng cách tự động thay thế các instance bị lỗi. 
  * **Khả năng mở rộng linh hoạt (Flexible Scalability):** Tự động tăng hoặc giảm số lượng instance dựa trên nhu cầu thực tế, giúp tối ưu hóa ngân sách. 
  * **Phân bổ tải hiệu quả (Efficient Load Distribution):** Khi kết hợp với Elastic Load Balancer, ASG giúp phân bổ lưu lượng truy cập đồng đều giữa các instance, ngăn chặn tình trạng quá tải trên bất kỳ máy chủ nào. 
  * **Tiết kiệm chi phí (Cost Savings):** Chỉ sử dụng lượng tài nguyên cần thiết, tránh lãng phí trong thời điểm lưu lượng truy cập thấp. 
  * **Tính tự động hóa cao (High Automation):** Giảm bớt công việc quản lý hạ tầng thủ công.

* Hiểu cách sử dụng AWS CloudWatch để ghi nhật ký (logging), giám sát, phân tích và gửi cảnh báo khi phát hiện các dấu hiệu bất thường.
* Các instance EC2 đã tự động mở rộng quy mô (scale up) thành công khi sử dụng chương trình mô phỏng lưu lượng truy cập cao.


### Ảnh chụp tuần 8
#### Lab CloudWatch 
##### Chuẩn bị Lab

![Tạo Stack](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-CloudFront_Created.png)

##### Metrics
* Xem metrics <br>
![Xem CPUUtilization Metrics](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-View_Metrics.png)

* Biểu thức tìm kiếm <br>
![Biểu thức tìm kiếm](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Search_Expressions.png)

* Biểu thức toán <br>
![Biểu thức toán](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Math_Expressions.png)

* Dynamic Label <br>
![Dynamic Label](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Dynamic_Lable.png)

##### Logs
* Log Groups và Log Streams <br>
![Lọc Logs](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Filter_Logs.png)

![Lọc theo SSM](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-SSM.png)

* Đặt thời hạn hết hạn một tuần thành công <br>
![Đặt thời hạn hết hạn một tuần thành công](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Retention_2.png)

![Mô phỏng khói tin](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Simulate_Message.png)

![Hình dung hóa lưu lượng](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Visualize_Messages.png)

##### Alarm
![Cài đặt CloudWatch/CloudWatch Alarm](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Alarm.png)

![Nhận email CloudWatch/CloudWatch Alarm](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Alarm_Sent.png)

#### Lab EC2 Auto Scaling 
##### Tạo VPC
![Tạo Lab VPC](/images/1-Worklog/1.8-Week8/EC2/EC2-VPC.png)

##### Thiết lập instance
![Thiết Lập EC2 Instance](/images/1-Worklog/1.8-Week8/EC2/EC2-Instance.png)

![Thiết Lập RDS DB Instance](/images/1-Worklog/1.8-Week8/EC2/EC2-DB_Instance.png)

##### Database and Lab Website Deployment
![Tạo CSDL](/images/1-Worklog/1.8-Week8/EC2/EC2-DB_Setup.png)

![Chạy Website](/images/1-Worklog/1.8-Week8/EC2/EC2-Web.png)

##### CloudWatch

![Thiết Lập CloudWatch](/images/1-Worklog/1.8-Week8/EC2/EC2-CW_Setup.png)

##### AMI
![Xác nhận CloudWatch](/images/1-Worklog/1.8-Week8/EC2/EC2-AMI.png)

##### Cân bằng tải
![Target Group](/images/1-Worklog/1.8-Week8/EC2/EC2-TG.png)

![Cân bằng tải](/images/1-Worklog/1.8-Week8/EC2/EC2-LB.png)

##### Auto Scaling Group
![ASG](/images/1-Worklog/1.8-Week8/EC2/EC2-ASG.png)

##### Mô phỏng
![Mô phỏng lưu lượng](/images/1-Worklog/1.8-Week8/EC2/EC2-M_Test.png)

![Lưu lượng thay đổi](/images/1-Worklog/1.8-Week8/EC2/EC2-Spike.png)

![Email Cảnh Báo](/images/1-Worklog/1.8-Week8/EC2/EC2-Spike.png)

### Mục tiêu tuần 9
* Tìm hiểu cách vẽ các tài nguyên bản đồ trò chơi 2D
* Xây dựng các ô bản đồ (map tiles) 2D
* Triển khai các tài nguyên đồ họa và bản đồ mới lên S3
* Kiểm thử bản đồ mới bằng cách tham gia các trận đấu trên trang web