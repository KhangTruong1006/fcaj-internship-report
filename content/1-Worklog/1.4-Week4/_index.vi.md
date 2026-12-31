---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Mục tiêu tuần 4:

* Nghiên cứu và tìm hiểu cách xây dựng các chuyển động và hành động của nhân vật trong Unity Engine
* ​​Phát triển các cơ chế cho nhân vật/võ sĩ bao gồm: di chuyển, phòng thủ và tấn công
* Kiểm thử các thao tác điều khiển nhân vật

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |  <ul><li>Tìm hiểu quá trình phát triền hệ thống `Di chuyển` và `Máu` </li> <li> Tạo dự án trên Unity Engine</li></ul> | 09/11/2026  | 09/11/2026     | [Unity 2D Platformer - Player Movement](https://youtu.be/TcranVQUQ5U?si=ykGYt6Z7Fk9fl9po) <br> [Unity 2D Platformer - Health Systemn](https://youtu.be/yxzg8jswZ8A?si=ANl6PvDDE2i-ORXI)|
| 3   |  Tạo và gán `physics collider` to bề mặt tạm <br> Tạo khối vuông để mô phỏng người chơi <br> Phát triển hệ thống input: <ul><li> Nhấn `A` và `D` để duy chuyển sang trái và phải</li><li> Nhấn `J`, `K`, `L` cho các dạng tấn công</li> <li> Nhấn `S` để né đòn và giữa `Space` để đỡ đòn</li><li> Không di chuyển khi đang phòng thủ</li></ul> | 10/11/2026  | 10/11/2026     |  |
| 4   | Phát triển hệ thống máu của người chơi: <ul><li> Thanh máu</li> <li>Cập nhật thanh máu</li><li> Nhận sát thương</li></ul> | 11/11/2026| 11/11/2026| |
| 5   | Phát triển hệ thống tấn công: <ul> <li> Lượng sát thương dựa trên kiểu đấm</li> <li>Phát hiện đối thủ trong tầm đấm</li> <li>Gây sát thương</li></ul> | 12/11/2026    | 12/11/2026     |  |
| 6   | Thực hiện kiểm tra: <ul> <li>Input của người chơi</li> <li> Tạo mục tiêu thử nghiệm (dummy) và gán script hệ thống máu vào nố</li> <li> Thử hệ thống tấn công lên mục tiêu thử nghiệm</li> <li>Cập nhật thanh máu</li></ul>    | 13/11/2026   | 13/11/2026      |  |


### Kết quả đạt được tuần 4:
* Hiểu logic để xây dựng hệ thống di chuyển và máu cho nhân vật trong môi trường 2D.
* Điều khiển thành công đối tượng nhân vật:
  * Di chuyển sang trái và phải bằng các phím `A` và `D` trên bàn phím.
  * Giữ nguyên vị trí (không di chuyển) khi đang ở trạng thái phòng thủ, ngay cả khi nhấn phím `A` hoặc `D`.
* Gây sát thương thành công lên mục tiêu thử nghiệm.
* Thanh máu của mục tiêu thử nghiệm được cập nhật ngay lập tức khi bị trúng đòn.

### Ảnh chụp tuần 4:

![Unity Engine](/images/1-Worklog/1.4-Week4/W4-Unity.png)

![Code dự án](/images/1-Worklog/1.4-Week4/W4-Script.png)

### Mục tiêu cho tuần 5:
* Triển khai hệ thống phòng thủ
* Thiết lập độ trễ khi tấn công để ngăn chặn hành vi spam
* Phát triển hệ thống đếm thời gian và hiển thị kết quả
* Xây dựng cơ chế thưởng và phạt dựa trên chỉ số thể lực (stamina)