---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Mục tiêu tuần 6:
* Nghiên cứu logic nhiều người chơi (multiplayer) trong Unity và Unity Netcode for GameObjects (NGO)
* Nghiên cứu về Unity WebGL
* Chuyển đổi mã nguồn từ chế độ chơi đơn sang logic nhiều người chơi
* Kiểm thử việc triển khai dự án thông qua WebGL trên môi trường cục bộ

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   |  Tìm hiểu về **NetCode for GameObject** <br> Tìm hiểu về **Unity Multiplayer**   | 23/11/2026   | 23/11/2026      | [Unity NetCode for GameObject](https://www.youtube.com/watch?v=3yuBOB3VrCk&t=648s) <br> [Unity Multiplayer](https://youtu.be/7glCsF9fv3s?si=VljB2VYVLXtym6yP)|
| 3   | Chuyển đổi mã của dự án sang logic xử lý nhiều người chơi bằng cách sử dụng `NGO` | 24/11/2026  | 24/11/2026     |  |
| 4   | Tạo các cảnh (scene) mới trong Unity: <ul><li> `Bootstrap`: Để khởi tạo phiên mạng (network session)</li><li> `Mainscene`: Màn hình chính của trò chơi</li></ul> | 25/11/2026  | 25/11/2026     |  |
| 5   |  Tìm hiểu về Unity WebGL | 26/11/2026  | 26/11/2026      | [Unity WebGl](https://docs.unity3d.com/560/Documentation/Manual/webgl-gettingstarted.html) |
| 6   |  Thực hiện kiểm thử: <ul><li>Sử dụng `Unity Virtual Players` để kiểm tra sự đồng bộ hóa trong trò chơi</li><li>Triển khai `WebGL` trên môi trường cục bộ</li><li>Chạy Unity Editor ở chế độ máy chủ (server)</li><li>Sử dụng hai trình duyệt để kiểm tra chế độ nhiều người chơi trên môi trường cục bộ</li></ul> | 27/11/2026  | 27/11/2026     |  |


### Kết quả đạt được tuần 6:
* Hiểu cách phát triển logic cho trò chơi nhiểu người chơi trong Unity Engine
* ​​Hiểu rằng Unity WebGL được sử dụng để biên dịch trò chơi thành trò chơi chạy trên nền tảng web
* Sử dụng thành công Unity Virtual Players để kiểm thử sự đồng bộ hóa trong trò chơi trực tuyến
* Kiểm thử thành công một trận đấu trực tuyến ngay trên máy cục bộ bằng cách sử dụng Unity Editor làm máy chủ (server) sau khi được triển khai bằng WebGL

### Mục tiêu cho tuần 7:
* Tìm hiểu và thực hiện các bài lab về AWS S3.
* Tìm hiểu và thực hiện các bài lab về AWS CloudFront.
* Triển khai các tài nguyên của dự án lên một instance EC2 và S3.
* Cấu hình CloudFront và kiểm tra kết nối từ hai máy khác nhau.