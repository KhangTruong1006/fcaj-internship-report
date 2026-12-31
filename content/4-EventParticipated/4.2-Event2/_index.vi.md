---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---


# Bài thu hoạch “AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City”

### Mục Đích Của Sự Kiện

- Giới thiệu về Kiro cùng các năng lực phát triển của nền tảng này, bao gồm cách thức hỗ trợ các nhà phát triển trong suốt quy trình xây dựng phần mềm.
- Giải thích khái niệm về vòng đời phát triển dựa trên trí tuệ nhân tạo (AI) và cách AI có thể hỗ trợ trong các giai đoạn lập kế hoạch, triển khai và lặp lại (cải tiến).
- Minh họa cách Kiro tương tác với các thư mục dự án, công cụ và các phương thức tích hợp, chẳng hạn như Giao thức Ngữ cảnh Mô hình (Model Context Protocol - MCP).

### Danh Sách Diễn Giả

- **Tinh** – AWS Community Builder

### Nội Dung Nổi Bật
#### Giới thiệu về Kiro và quy trình phát triển với sự hỗ trợ của AI

Phiên thảo luận đầu tiên tập trung giới thiệu Kiro – một môi trường phát triển tích hợp AI, hỗ trợ nhiều mô hình khác nhau, bao gồm các mô hình từ Anthropic, OpenAI và Amazon. Điều này mang lại sự linh hoạt cho các nhà phát triển khi lựa chọn mô hình phù hợp cho từng tác vụ cụ thể.

Diễn giả cũng giới thiệu khái niệm "vòng đời phát triển dựa trên AI" (AI-driven development lifecycle - AI-DLC). Quy trình phát triển phần mềm truyền thống thường bao gồm các giai đoạn: lập kế hoạch, phân tích yêu cầu, thiết kế, triển khai, kiểm thử, bàn giao và bảo trì. Phát triển với sự hỗ trợ của AI có thể tham gia vào nhiều giai đoạn trong số này, giúp nhà phát triển làm rõ yêu cầu, đề xuất kế hoạch thực hiện, tạo mã nguồn và đánh giá kết quả.

Quy trình làm việc được trình bày theo mô hình lặp lại (iterative):

1. Nhà phát triển đưa ra một tác vụ hoặc yêu cầu.
2. AI đề xuất một kế hoạch hoặc tập hợp các tác vụ cần thực hiện.
3. Nhà phát triển xem xét và phê duyệt đề xuất, hoặc đưa ra các điều chỉnh.
4. AI tiếp tục thực hiện công việc dựa trên kế hoạch đã được phê duyệt.
5. Nhà phát triển đánh giá kết quả và cung cấp phản hồi cho đến khi đạt được kết quả mong đợi.

#### Các mô hình, công cụ và tích hợp thông qua MCP

Bài thuyết trình phân biệt rõ giữa mô hình AI và môi trường bao quanh nó. Bản thân mô hình cung cấp khả năng suy luận, nhưng để thực hiện các tác vụ thực tế, nó cần có các công cụ phù hợp và ngữ cảnh đầy đủ. Diễn giả ví von điều này giống như một bộ não cần các nguồn lực khác để hoàn thành công việc.

Kiro hỗ trợ thiết lập các tích hợp thông qua giao tiếp hội thoại. Chẳng hạn, người dùng có thể hỏi cách kết nối một dịch vụ như Figma thông qua giao thức MCP; khi đó, Kiro sẽ giải thích các phương thức khả thi và hướng dẫn người dùng thực hiện thiết lập.

Diễn giả cũng giới thiệu khu vực cài đặt, nơi người dùng có thể quản lý các công cụ và tích hợp. Thông điệp chính ở đây là: mức độ hữu ích của một trợ lý AI không chỉ phụ thuộc vào mô hình được chọn, mà còn phụ thuộc vào các công cụ, chỉ dẫn và ngữ cảnh dự án mà trợ lý đó có quyền truy cập.

#### Thay đổi mô hình và công cụ phát triển

Bài thuyết trình nhấn mạnh tính linh hoạt trong việc thay đổi mô hình hoặc công cụ lập trình trong suốt quá trình thực hiện dự án. Nếu một mô hình hoặc dịch vụ đạt đến giới hạn sử dụng, các nhà phát triển có thể chuyển sang một tùy chọn khác được hỗ trợ mà vẫn tiếp tục công việc của mình.

Tính năng này đặc biệt hữu ích trong các trường hợp ngân sách hoặc hạn mức sử dụng (credit) bị giới hạn. Các nhà phát triển có thể dành riêng những mô hình mạnh mẽ hơn hoặc đắt tiền hơn cho các tác vụ đòi hỏi khả năng suy luận sâu, đồng thời sử dụng các mô hình khác hoặc công cụ cục bộ cho những công việc đơn giản hơn. Việc lựa chọn nên dựa trên độ phức tạp của tác vụ, chất lượng đầu ra mong muốn và các nguồn lực hiện có.

#### Kiro Agent và các phiên làm việc song song

Một phần quan trọng của buổi thảo luận tập trung vào Kiro Agent – ​​một trợ lý kỹ thuật số cá nhân có khả năng điều phối công việc trên nhiều phiên làm việc khác nhau.

Thay vì xử lý mọi tác vụ trong một cuộc hội thoại kéo dài, Kiro Agent có thể tạo các phiên làm việc riêng biệt cho từng hoạt động cụ thể. Chẳng hạn, nó có thể phân bổ các công việc như nghiên cứu, triển khai hoặc soạn thảo tài liệu vào những phiên riêng biệt, sau đó tổng hợp tiến độ thông qua tác nhân chính (main agent).

Cách tiếp cận này giúp duy trì tính độc lập giữa các tác vụ và giảm bớt lượng ngữ cảnh không cần thiết trong cuộc hội thoại chính. Một tác vụ nghiên cứu không nhất thiết phải bao gồm toàn bộ lịch sử của một cuộc thảo luận về triển khai; do đó, việc tách biệt công việc giúp quy trình trở nên tập trung hơn, đồng thời hạn chế việc lặp lại ngữ cảnh không cần thiết.

Diễn giả ví tác nhân này như một người quản lý dự án: người dùng đưa ra chỉ dẫn cho tác nhân chính, và tác nhân này sẽ điều phối các tác vụ nhỏ hơn rồi báo cáo kết quả. Người dùng có thể tiếp tục giao việc mà không cần phải tự tay quản lý từng phiên làm việc riêng lẻ.

Bài thuyết trình cũng giới thiệu các tính năng ghi nhớ và học hỏi của Kiro Agent. Người dùng có thể lưu lại những bài học kinh nghiệm và xem lại những gì tác nhân đã học được từ các công việc trước đó. Những bài học này giúp tác nhân tuân thủ các phương pháp ưu tiên trong những tác vụ sau này. Tuy nhiên, các bài học đã lưu vẫn cần được kiểm tra lại, vì thông tin không chính xác hoặc lỗi thời có thể ảnh hưởng tiêu cực đến kết quả trong tương lai.

#### Không gian làm việc (Workspace) và các chế độ cấp quyền

Diễn giả đã minh họa cách không gian làm việc được chọn sẽ quyết định ngữ cảnh dự án mà AI có thể truy cập. Người dùng cần đảm bảo rằng Kiro đang hoạt động trong thư mục mong muốn để nó có thể truy cập đúng các tệp tin và hiểu rõ cấu trúc dự án.

Buổi thảo luận cũng đề cập đến các chế độ tương tác hoặc cấp quyền khác nhau, bao gồm chế độ thông thường (normal), chế độ chỉ đọc (read-only) và chế độ YOLO. Các chế độ này quy định mức độ tự do của AI trong việc thực hiện thay đổi hoặc thi hành các thao tác. Các nhà phát triển nên chọn chế độ phù hợp với từng tác vụ và cần thận trọng khi cấp quyền cho tác nhân thực hiện sửa đổi tệp tin hoặc chạy các lệnh.


### Những Gì Học Được

1. **Sử dụng AI trong suốt vòng đời phát triển.** AI có thể hỗ trợ các giai đoạn lập kế hoạch, triển khai và đánh giá, chứ không chỉ dừng lại ở việc tạo mã nguồn.
2. **Duy trì sự tham gia của con người trong các quyết định.** Việc xem xét các kế hoạch và phê duyệt những thay đổi quan trọng giúp đảm bảo kết quả cuối cùng đáp ứng đúng các yêu cầu thực tế.
3. **Cung cấp bối cảnh và công cụ phù hợp cho AI.** Một không gian làm việc thích hợp, các hướng dẫn rõ ràng cùng việc tích hợp các giao thức như MCP (Model Context Protocol) sẽ giúp trợ lý AI hoạt động hiệu quả hơn.
4. **Tách biệt các tác vụ độc lập khi cần thiết.** Việc chia nhỏ thành nhiều phiên làm việc tập trung giúp giảm bớt các thông tin ngữ cảnh không cần thiết, đồng thời cho phép các công việc như nghiên cứu, lập trình và viết tài liệu được thực hiện song song.
5. **Kiểm tra bộ nhớ và các bài học kinh nghiệm của tác nhân AI.** Những kiến ​​thức dự án có thể tái sử dụng sẽ giúp tăng tính nhất quán, nhưng cần được kiểm chứng lại độ chính xác.
6. **Quản lý các hạn mức sử dụng (credits) AI một cách có tính toán.** Việc giới hạn tài nguyên sẽ thúc đẩy các nhà phát triển lựa chọn mô hình phù hợp và phân bổ năng lực xử lý tương ứng với độ phức tạp của từng tác vụ.
7. **Tạo ra các sản phẩm dự án hoàn chỉnh.** Mã nguồn, cấu hình triển khai và tài liệu hướng dẫn đầy đủ sẽ giúp dự án dễ dàng được tái tạo, đánh giá và bảo trì hơn.
8. **Phát triển giải pháp hướng tới vấn đề thực tế của người dùng.** Một ứng dụng hữu ích cần giải quyết một nhu cầu cụ thể, thay vì chỉ được tạo ra để trình diễn khả năng của một công cụ.


### Trải nghiệm trong event

Sự kiện này rất hữu ích vì nó chuyển từ phần giới thiệu về Kiro sang một hoạt động xây dựng sản phẩm thực tế. Các phần minh họa đã giúp làm rõ cách một tác nhân AI (AI agent) có thể điều phối các tác vụ, xử lý ngữ cảnh dự án và sử dụng các phiên làm việc riêng biệt thay vì chỉ dựa vào một chuỗi hội thoại kéo dài duy nhất.

Hoạt động "mini hackathon" cũng cho thấy rằng quy trình phát triển với sự hỗ trợ của AI vẫn đòi hỏi công tác lập kế hoạch và quản lý tài nguyên. Ngay cả khi một công cụ có thể tạo mã nguồn nhanh chóng, các nhà phát triển vẫn cần xác định mục tiêu xây dựng, đưa ra yêu cầu rõ ràng, kiểm tra kết quả đầu ra và quản lý các hạn mức tài nguyên (credits) hiện có. Việc chú trọng vào các kho lưu trữ trên GitHub và các bài đăng công khai về dự án cũng khuyến khích người tham gia chuyển đổi các thử nghiệm của mình thành những sản phẩm cụ thể mà người khác có thể xem xét và học hỏi.

#### Một số hình ảnh khi tham gia sự kiện
 ![1](/images/4-Events/4.2-Event_2/1.jpg)
 
 ![2](/images/4-Events/4.2-Event_2/2.jpg)

 ![3](/images/4-Events/4.2-Event_2/2.jpg)
