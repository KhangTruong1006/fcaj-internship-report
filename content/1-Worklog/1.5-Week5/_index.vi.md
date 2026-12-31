---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Mục tiêu tuần 5:

* Triển khai hệ thống phòng thủ cho người chơi
* Cải thiện hệ thống tấn công
* Phát triển các hệ thống trong trận đấu:
    * Giai đoạn `chờ` (Grace period): Khoảng thời gian người chơi bị đóng băng và không thể thực hiện bất kỳ hành động nào
    * `Bộ đếm thời gian` (Timer): Thời lượng của trận đấu
    * `Kết quả` (Result): Hiển thị kết quả sau khi trận đấu kết thúc hoặc khi một người chơi bị thua
* Phát triển hệ thống thể lực (Stamina):
    * Lượng thể lực tiêu hao phụ thuộc vào loại cú đấm
    * Thể lực chỉ hồi phục sau một khoảng thời gian nhất định, với điều kiện người chơi không phải chịu sát thương trong thời gian đó
    * Trạng thái kiệt sức làm giảm tốc độ di chuyển khi thể lực xuống dưới một ngưỡng nhất định

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |   Triển khai và kiểm thử các logic về độ trễ tấn công  | 16/11/2026   | 16/11/2026      | |
| 3   |  Phát triển các hệ thống trong trận đấu: <ul><li>Giai đoạn `Chờ` (grace period): đóng băng người chơi trước khi trận đấu bắt đầu</li> <li>`Bộ đếm thời gian` (timer): vận hành trận đấu trong một khoảng thời gian được xác định trước (1 phút 30 giây)</li></ul>  | 17/11/2026  | 17/11/2026     |  |
| 4   | Cải thiện hệ thống phòng thủ: <ul> <li>Thêm thao tác né đòn với thời lượng ngắn (0,1 giây)</li> <li>Không chịu sát thương khi đang đỡ đòn</li> <li>Không chịu sát thương trong khoảnh khắc né đòn</li> <li>Không thể thực hiện thao tác `né đòn` và `đỡ đòn` cùng một lúc</li></ul> | 18/11/2026  | 18/11/2026     |  |
| 5   |  Phát triển các hệ thống thể lực: <ul><li>Thanh thể lực</li> <li>Cơ chế hồi phục thể lực</li> <li>Cơ chế tiêu hao thể lực</li> <li>Thiết lập logic chỉ cho phép tấn công khi có đủ thể lực</li></ul> | 19/11/2026  | 19/11/2026     |  |
| 6   |  Thực hiện kiểm thử các hệ thống mới  | 20/11/2026   | 20/11/2026      |  |


### Kết quả đạt được tuần 5:
* Người chơi chỉ có thể tấn công hình nhân sau khi thời gian hồi chiêu tấn công kết thúc.
* Khoảng thời gian chờ trước trận đấu (grace period) ngăn chặn hiệu quả việc người chơi thực hiện bất kỳ hành động nào trước khi trận đấu bắt đầu.
* Trận đấu kết thúc khi:
    * Hết thời gian quy định.
    * Một trong hai người chơi bị đánh bại trước.
* Kết quả trận đấu được hiển thị chính xác:
    * `Người chiến thắng` khi:
        * Máu của đối thủ về 0 trước.
        * Đối thủ rời trận giữa chừng.
        * Máu của đối thủ thấp hơn khi trận đấu kết thúc. 
    * `Hòa`: khi hết thời gian quy định **và** cả hai người chơi đều còn lượng máu bằng nhau.
* Người chơi di chuyển chậm lại khi rơi vào trạng thái kiệt sức.
* Người chơi không thể phòng thủ khi đang ở trạng thái kiệt sức.
* Hành động đấm chỉ thực hiện được khi có đủ thể lực.
* Thanh thể lực được cập nhật chính xác.

### Mục tiêu cho tuần 6
* Nghiên cứu logic cho chế độ nhiều người chơi (multiplayer) trong Unity
* Nghiên cứu về Unity WebGL
* Chỉnh sửa mã nguồn trò chơi để tích hợp logic cho chế độ nhiều người chơi
* Kiểm thử tính năng chơi nhiều người (multiplayer) cục bộ bằng WebGL