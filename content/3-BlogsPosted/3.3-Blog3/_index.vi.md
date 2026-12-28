---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---


# CLOUDFRONT LÀM CỔNG VÀO CHO GAME SERVER: CHẶN NGƯỜI NGHE LÉN WI-FI, NHƯNG CHƯA CHẶN ĐƯỢC DOS

Trong project FCAJ, nhóm mình làm game boxing 1v1 chạy trên trình duyệt (Unity WebGL), có nhiều game server EC2 tự co giãn. Mỗi trận người chơi nối WebSocket tới một server khác nhau. Bài này ghi lại cách mình đưa kết nối game qua Amazon CloudFront, nó giải quyết được gì, chưa giải quyết được gì, và hướng xử lý tiếp. <br>

### Vấn đề

Trang game phát qua https, nên trình duyệt chỉ cho mở wss:// (WebSocket mã hoá), chặn ws:// (lỗi mixed content). Nhưng EC2 không gắn trực tiếp chứng chỉ ACM được, và mỗi trận lại là một server khác nhau. Nếu nối thẳng ws://IP:7777 thì dữ liệu trận đấu đi không mã hoá, ai ngồi chung Wi-Fi quán cà phê cũng đọc và chèn được.

### Cách mình làm (đã chạy thật)
Người chơi nối wss://<cloudfront>/ws/<public DNS của server>. <br>
Behavior /ws* chạy một CloudFront Function ở viewer request. Function đọc tên server trong đường dẫn, đổi origin sang <server>:7777, rồi đặt lại đường dẫn thành /ws. <br>
Function chỉ chấp nhận tên dạng ec2-...ap-southeast-1.compute.amazonaws.com, đường khác trả 403. Nhờ vậy không ai dùng distribution của mình làm proxy tới máy lạ. <br>

### Kết quả
**Kết quả:** Hai trình duyệt đăng nhập, ghép trận và đánh trọn trận qua wss.<br>
**Cái được:** chặn bên thứ ba trên đường đi <br>
Đoạn người chơi đến CloudFront được mã hoá TLS. Người đứng giữa Wi-Fi vẫn thấy tên miền CloudFront mà máy đang nối tới, nhưng không đọc được nội dung gói tin và không sửa được nó. <br>

### Cái chưa được (cần nói rõ)
1. Đoạn CloudFront đến EC2 là http/ws trong mạng AWS, không mã hoá. Đây là đánh đổi mình chấp nhận cho bản demo.
2. Cách này không chống người chơi tự gian lận. Việc đó do server kiểm tra input (server-authoritative), không liên quan đường truyền. <br>

### Rủi ro
**Rủi ro:** DoS qua CloudFront của người khác <br>
Port 7777 của EC2 đang mở cho 0.0.0.0/0. Kẻ tấn công không cần dùng distribution của mình. Họ có thể:
* Nối thẳng vào IP của EC2, bỏ qua CloudFront.
* Tự tạo distribution riêng trỏ origin vào EC2 rồi gửi rác. Distribution đó không có Function của mình, nên Function không cản được.

CloudFront cũng không tự chặn flood. AWS Shield Standard có sẵn, nhưng chủ yếu bảo vệ ở tầng mạng (layer 3 và 4), chưa đủ cho tầng ứng dụng như WebSocket.

### Hướng xử lý (đề xuất, chưa triển khai)
1. Security Group port 7777 chỉ mở cho managed prefix list com.amazonaws.global.cloudfront.origin-facing. Người lạ nối thẳng sẽ bị chặn.
2. Prefix list đó chứa IP của mọi CloudFront, kể cả của người khác. Vì vậy cần thêm một header bí mật: Function gắn header vào mọi request đi qua distribution của mình, game server từ chối kết nối thiếu header hoặc sai giá trị. Distribution lạ không biết giá trị này.
3. Server đóng sớm kết nối không có token trận hợp lệ, và giới hạn số kết nối theo IP.
Lưu ý khi áp dụng: header chỉ có tác dụng nếu server đọc được nó trong bước handshake WebSocket. Phần này mình chưa thử trên Unity dedicated server, nên chưa dám khẳng định.

### Mình rút ra được gì
* wss qua CloudFront giải quyết bài toán nghe lén trên đường đi, không giải quyết bài toán tấn công.
* Che IP gốc không đủ. Phải đóng cửa vào trực tiếp (Security Group) và xác thực nguồn (header bí mật).
* Ghi rõ cái nào đã làm, cái nào mới là đề xuất, để người đọc không hiểu nhầm.

Bạn nào từng chặn nguồn vào cho WebSocket phía sau CloudFront thì chia sẻ giúp mình cách làm nhé. Server đọc header ở handshake thì mọi người xử lý ra sao?

### Tài liệu tham khảo
[Đổi origin bằng CloudFront Function](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html) </br>
[Managed prefix list của CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)</br>
[AWS Shield Standard](https://aws.amazon.com/shield/features/)</br>

### Minh họa

![Luồng kết nối game qua CloudFront](/images/3-Blogs/Blog-3.1.png)

![So sánh nối thẳng và nối qua CloudFront](/images/3-Blogs/Blog-3.2.png)

![Mô hình phòng thủ đề xuất](/images/3-Blogs/Blog-3.3.png)

### Bài blog
https://www.facebook.com/groups/awsstudygroupfcj/permalink/2385702188861406/