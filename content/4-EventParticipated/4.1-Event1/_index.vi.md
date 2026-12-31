---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “FCAJ Community Day 31/10”

### Mục Đích Của Sự Kiện

- Lộ trình AWS dành cho người mới bắt đầu.
- Chia sẻ các phương pháp tích hợp công cụ AI vào quy trình phát triển phần mềm.
- Trình bày những bài học thực tiễn từ một dự án thực tập sử dụng các dịch vụ AWS để xây dựng và vận hành một trò chơi trực tuyến nhiều người chơi.
- Giúp người tham gia hiểu rõ các lợi ích, hạn chế và sự đánh đổi khi lựa chọn dịch vụ đám mây cũng như thiết kế kiến ​​trúc ứng dụng.

### Danh Sách Diễn Giả

- **Thinh Nguyen** – STYUL Solutions
- **Henry Duc Bui** – CloudThinker - Head of Engineering
- **Hung Tran** – NAB
- **Dao Luong** – FCAJ
- **Khang Duong** – FCAJ
- **Tuan Tran** – FCAJ - FPTU Backend Developer

### Nội Dung Nổi Bật
#### Các tài nguyên học tập AWS dành cho người mới bắt đầu

Giới thiệu một số tài nguyên giúp người mới bắt đầu học AWS và tích lũy kinh nghiệm thực tế:

- **AWS Skill Builder:** Cung cấp nội dung học tập có cấu trúc, các khóa học và lộ trình học tập cho nhiều chủ đề AWS khác nhau.
- **AWS Study Group:** Tạo cơ hội để người học cùng nghiên cứu, thảo luận về các chủ đề kỹ thuật và hỗ trợ lẫn nhau.
- **AWS Builder Center:** Cung cấp không gian cộng đồng, nơi các nhà phát triển có thể học hỏi, chia sẻ sản phẩm của mình và kết nối với những người khác.
- **Cloud Quest:** Mang đến trải nghiệm học tập thông qua trò chơi, giúp người dùng thực hành các khái niệm AWS bằng các thử thách tương tác.
- Các bài thực hành (hands-on labs) và lộ trình học tập cho phép người học áp dụng kiến ​​thức lý thuyết thay vì chỉ đọc tài liệu hoặc xem bài giảng.


#### Học hỏi từ việc xây dựng một "nhà máy phần mềm" (software factory)

- **Lên ý tưởng và lập kế hoạch:** Sử dụng AI để khám phá ý tưởng, làm rõ các yêu cầu và chia nhỏ công việc thành những nhiệm vụ cụ thể.
- **Lập trình (Coding):** Sử dụng các trợ lý AI để hỗ trợ triển khai tính năng và tìm hiểu các đoạn mã nguồn chưa quen thuộc.
- **Đánh giá mã nguồn (Code review):** Sử dụng AI để phát hiện các vấn đề tiềm ẩn và đề xuất cải tiến trước khi hợp nhất mã (merge pull request).
- **Kiểm thử (Testing):** Sử dụng AI để hỗ trợ tạo các bài kiểm thử toàn trình (end-to-end tests) và xem xét kết quả kiểm thử.

Một số bài học thực tiễn:

- Cung cấp cho AI bối cảnh rõ ràng và các nhiệm vụ được xác định cụ thể. Những yêu cầu (prompt) quá mơ hồ có thể dẫn đến kết quả khó kiểm chứng hoặc khó tích hợp.
- Lưu trữ các hướng dẫn dự án và bối cảnh chung tại một vị trí tập trung (ví dụ: một thư mục điều phối hoặc tệp `agent.md`) để các công cụ AI có thể tuân thủ các quy ước thống nhất.
- Con người (nhà phát triển) phải chịu trách nhiệm xem xét các thay đổi do AI tạo ra. Kết quả từ AI chỉ nên được coi là sự hỗ trợ, không nên mặc nhiên tin tưởng hoàn toàn là mã nguồn đúng đắn.
- Thực hiện các yêu cầu hợp nhất mã (pull request) với quy mô nhỏ để giúp việc đánh giá, kiểm thử và sửa lỗi trở nên dễ dàng hơn.
- Hỗ trợ kiểm thử tự động bằng các bằng chứng cụ thể như ảnh chụp màn hình hoặc video, đặc biệt là đối với các bài kiểm thử toàn trình (end-to-end tests).


#### Ba tháng thực tập tại First Cloud Journey

**Thiết kế trò chơi và ghép cặp người chơi (matchmaking)**

- Người chơi được ghép cặp dựa trên hệ thống xếp hạng ELO, với chênh lệch xếp hạng tối đa là 20 điểm.
- Mỗi lượt chơi có giới hạn thời gian là 30 giây.
- Mỗi người chơi chỉ được thực hiện một nước đi trong mỗi lượt. **Kiến trúc và các dịch vụ AWS**

Dự án đã sử dụng một số dịch vụ AWS để hỗ trợ hệ thống backend của trò chơi và ứng dụng web:

- **AWS Lambda** đảm nhận logic ứng dụng phía backend.
- **Amazon API Gateway** cung cấp các API HTTP và kênh giao tiếp WebSocket giữa client và backend.
- **Amazon DynamoDB** lưu trữ dữ liệu ứng dụng và trò chơi.
- **Amazon Cognito** hỗ trợ xác thực người dùng và quản lý danh tính.
- **Amazon SQS** cung cấp cơ chế hàng đợi tin nhắn (message queuing) cho các tác vụ xử lý bất đồng bộ.
- **Amazon EventBridge** hỗ trợ các tác vụ dựa trên sự kiện (event-driven) và các tác vụ được lên lịch.
- **AWS Amplify** hỗ trợ ứng dụng web cùng quy trình triển khai ứng dụng đó.

**Lựa chọn DynamoDB và ElastiCache trong quá trình phát triển**

Diễn giả giải thích rằng DynamoDB hoàn toàn đáp ứng được các yêu cầu của lối chơi theo lượt (turn-based) trong dự án. Do người chơi thực hiện hành động theo từng lượt riêng biệt, trò chơi không đòi hỏi mô hình truy cập có độ trễ cực thấp và liên tục như một số ứng dụng thời gian thực (real-time). Mặc dù ElastiCache có thể hữu ích hơn đối với các khối lượng công việc cần truy cập thường xuyên vào dữ liệu tạm thời hoặc dữ liệu được yêu cầu liên tục, nhưng việc thêm bộ nhớ đệm (cache) cũng làm tăng độ phức tạp và chi phí. Do đó, quyết định sử dụng dịch vụ nào nên dựa trên mô hình truy cập của ứng dụng thay vì chỉ đơn thuần là bổ sung thêm các dịch vụ khác.

**Những sai lầm và bài học kinh nghiệm**

Dự án cũng bộc lộ một số vấn đề trong quá trình triển khai, từ đó rút ra những bài học hữu ích:

- Việc liên tục thăm dò (polling) SQS đã tạo ra số lượng yêu cầu rất lớn, lên tới khoảng 863.000 yêu cầu. Trải nghiệm này cho thấy tầm quan trọng của việc lựa chọn thiết kế dựa trên sự kiện (event-driven) thay vì thực hiện thăm dò quá thường xuyên.
- EventBridge có thể được sử dụng để thực hiện các kiểm tra theo lịch trình và xử lý các trận đấu không còn hoạt động, từ đó giảm bớt nhu cầu thăm dò liên tục.
- Các hàm Lambda nên sử dụng các vai trò IAM (IAM roles) riêng biệt, chỉ cấp những quyền cần thiết cho từng hàm. Cách làm này tuân thủ nguyên tắc "quyền hạn tối thiểu" (principle of least privilege) và hạn chế các truy cập không cần thiết.
- Các giá trị nhạy cảm và cấu hình ứng dụng nên được quản lý thông qua các dịch vụ chuyên biệt như Systems Manager Parameter Store, AWS Secrets Manager và AWS Key Management Service (KMS), thay vì nhúng trực tiếp vào mã nguồn.
- Các phiên bản (versions) và bí danh (aliases) của Lambda giúp quản lý quá trình triển khai và kiểm soát phiên bản nào đang được sử dụng trong một môi trường cụ thể.
- Các nhà phát triển cần kiểm tra tính tương thích của môi trường thực thi (runtime) khi cấu hình hoặc cập nhật các hàm Lambda cùng các thành phần phụ thuộc (dependencies) của chúng. - Infrastructure as Code (IaC) giúp cho việc tái tạo và duy trì các tài nguyên trên nền tảng đám mây trở nên dễ dàng hơn. Diễn giả đã giới thiệu AWS CDK và AWS CloudFormation như những công cụ để định nghĩa cơ sở hạ tầng thông qua mã nguồn hoặc các mẫu (template).


### Những Gì Học Được

1. **Sử dụng các tài nguyên học tập có cấu trúc.** AWS Skill Builder, Cloud Quest và các nhóm học tập cộng đồng là điểm khởi đầu thiết thực để phát triển các kỹ năng về điện toán đám mây.
2. **Xem AI như một trợ lý phát triển.** AI có thể hỗ trợ lập kế hoạch, viết mã, đánh giá và kiểm thử, nhưng các nhà phát triển cần cung cấp bối cảnh và xác minh kết quả đầu ra do AI tạo ra.
3. **Lựa chọn các dịch vụ AWS dựa trên yêu cầu thực tế.** Một dự án nên sử dụng các dịch vụ phù hợp với khối lượng công việc và mô hình truy cập của chính dự án đó, thay vì bổ sung thêm các dịch vụ khác mà không có nhu cầu rõ ràng.
4. **Thiết kế cho cả phương thức làm việc đồng bộ và bất đồng bộ.** Việc chọn đúng mô hình giao tiếp có thể cải thiện khả năng phản hồi và giảm bớt các yêu cầu không cần thiết.
5. **Áp dụng các biện pháp bảo mật và khả năng bảo trì ngay từ đầu.** Việc sử dụng các vai trò IAM với quyền hạn tối thiểu (least-privilege), quản lý cấu hình bảo mật, kiểm soát phiên bản và cơ sở hạ tầng dưới dạng mã (IaC) sẽ giúp hệ thống an toàn hơn và dễ bảo trì hơn.
6. **Đo lường và rút kinh nghiệm từ những sai sót.** Lưu lượng yêu cầu bất ngờ hoặc các điểm nghẽn về cơ sở hạ tầng có thể bộc lộ những điểm yếu trong kiến ​​trúc, từ đó định hướng cho các cải tiến trong tương lai.

### Ứng Dụng Vào Công Việc

Các bài thuyết trình đã đưa ra những ý tưởng có thể áp dụng cho dự án trò chơi trực tuyến nhiều người chơi của nhóm tôi. Nội dung thảo luận về việc lựa chọn các dịch vụ dựa trên khối lượng công việc đặc biệt hữu ích khi quyết định cách sử dụng DynamoDB, Lambda cùng các dịch vụ phù hợp khác. Việc nắm rõ các mô hình giao tiếp trong trò chơi trước khi bổ sung thêm bất kỳ dịch vụ nào là rất quan trọng, bởi lẽ các thành phần tăng thêm có thể làm gia tăng cả độ phức tạp trong vận hành lẫn chi phí.

### Trải nghiệm trong event
Sự kiện này rất hữu ích vì nó kết hợp các tài nguyên học tập cơ bản với những trải nghiệm thực tiễn trong lĩnh vực kỹ thuật phần mềm và phát triển trên nền tảng đám mây. Các diễn giả không chỉ tập trung giải thích về các dịch vụ AWS, mà còn chia sẻ về những quyết định triển khai, các sai lầm đã mắc phải, cũng như những bài học rút ra từ các dự án thực tế. Điều này giúp người nghe dễ dàng liên hệ các nội dung trình bày với những thách thức thường gặp trong quá trình phát triển và triển khai ứng dụng.

#### Một số hình ảnh khi tham gia sự kiện
 ![1](/images/4-Events/4.1-Event_1/1.jpg)
 
 ![2](/images/4-Events/4.1-Event_1/2.jpg)
