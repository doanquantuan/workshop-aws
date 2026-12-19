---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner”

### Mục Đích Của Sự Kiện

- Chia sẻ kinh nghiệm phát triển và mở rộng hệ thống tại Amazon.
- Trao đổi về tư duy và phẩm chất của một Renaissance Developer.
- Chia sẻ góc nhìn về vai trò của AI trong ngành công nghệ.
- Định hướng phát triển tư duy và kỹ năng cho kỹ sư phần mềm.

### Danh Sách Diễn Giả

- **Dr. Werner** - Giám đốc Công nghệ của Amazon

### Nội Dung Nổi Bật

#### Lịch sử hình thành hạ tầng Amazon

- Amazon phải tự phát triển các hệ thống nội bộ do quy mô vận hành vượt quá khả năng đáp ứng của các giải pháp thương mại lúc bấy giờ.
- Một lỗi phần mềm trong cụm cơ sở dữ liệu dùng chung đã gây ra sự cố nghiêm trọng trong mùa mua sắm cao điểm, buộc Amazon phải thay đổi tư duy thiết kế hệ thống.
- Phân tích cho thấy 70% hoạt động là truy xuất theo mô hình Key-Value, từ đó thúc đẩy sự ra đời của Dynamo, tiền thân của DynamoDB, giúp tối ưu hiệu suất và khả năng mở rộng hệ thống.
- Từ kinh nghiệm xây dựng hạ tầng nội bộ, Amazon phát triển các dịch vụ S3 và EC2, giúp doanh nghiệp tiếp cận tài nguyên điện toán đám mây mà không cần đầu tư hạ tầng ban đầu tốn kém.

#### Những triết lý kỹ thuật nền tảng đã định hình nên sự phát triển của Amazon và AWS

- **Khả năng quan sát**: Đo lường độ trễ ở phân vị 99.9% thay vì chỉ dựa vào giá trị trung bình để đánh giá chính xác trải nghiệm khách hàng.
- **Loại bỏ điểm lỗi đơn lẻ (Single Points of Failure)**: "Lập kế hoạch cho thất bại" được hiện thực hóa qua các buổi "game days", nơi họ chủ động cô lập các trung tâm dữ liệu (được gọi là availability zones sau này) để đảm bảo hệ thống vẫn vận hành ổn định khi có sự cố xảy ra.
- **Mô hình kinh tế lấy khách hàng làm trung tâm**: Thay đổi hoàn toàn cách tiếp cận IT từ việc bắt khách hàng ký kết các hợp đồng dài hạn trả trước sang mô hình "trả theo mức sử dụng thực tế" (pay-as-you-go). Điều này đặt khách hàng vào thế chủ động và buộc AWS phải luôn nỗ lực để cung cấp dịch vụ tốt nhất mỗi ngày.
- **Quy mô và tự phát triển**: Khi phần mềm thương mại không đáp ứng được quy mô khổng lồ của Amazon, triết lý cốt lõi là tự xây dựng các hệ thống chuyên biệt (như DynamoDB) dựa trên nhu cầu thực tế của dữ liệu thay vì sử dụng các công cụ chung chung.

#### Chân dung "Renaissance Developer"

Trong buổi trò chuyện, Tiến sĩ Werner Vogels đã khắc họa chân dung của một **Renaissance Developer** (lập trình viên thời kỳ phục hưng) – những người không chỉ thuần túy viết mã mà còn sở hữu tư duy toàn diện để giải quyết các vấn đề phức tạp trong kỷ nguyên mới. Các phẩm chất cốt lõi bao gồm:
- **Sự tò mò (Curious)**: Luôn khao khát học hỏi cái mới, từ ngôn ngữ lập trình, công cụ cho đến các kỹ thuật AI mới nổi. Đây là yêu cầu bắt buộc vì kỹ thuật là ngành nghề bạn phải học tập suốt đời.
- **Tư duy hệ thống (Systems Thinker)**: Không nhìn nhận công việc dưới dạng từng module đơn lẻ mà hiểu rõ cách các thành phần tương tác trong một hệ thống lớn, từ đó đưa ra các quyết định kiến trúc chính xác.
- **Khả năng giao tiếp (Communicative)**: Phẩm chất bị đánh giá thấp nhưng quan trọng nhất. Kỹ sư phải có khả năng hiểu rõ bài toán thực sự của khách hàng, giải thích các lựa chọn kỹ thuật và đàm phán với các bên liên quan để đưa ra giải pháp hiệu quả nhất.
- **Tinh thần làm chủ (Owner)**: Chịu trách nhiệm hoàn toàn về những gì mình tạo ra, bao gồm cả tính bảo mật và độ tin cậy của hệ thống, thay vì đổ lỗi cho các công cụ AI hay phần mềm bên thứ ba khi có sự cố xảy ra.
- **Sự đa tài (Polymath)**: Kết hợp giữa chuyên môn sâu (deep) và tầm hiểu biết rộng (broad). Một kỹ sư giỏi cần biết kết nối kiến thức từ nhiều lĩnh vực (như UI, database, business logic) để hỗ trợ đồng nghiệp và đóng góp vào sự thành công chung của sản phẩm.

#### Góc nhìn về AI

- AI không phải là lời giải cho mọi vấn đề, mà chỉ đơn thuần là một công cụ mới trong kho công cụ của kỹ sư. Điều quan trọng nhất không phải là dùng AI cho việc gì, mà là xác định đúng bài toán thực tế mà khách hàng cần giải quyết.
- AI nên được sử dụng để khuếch đại các phẩm chất tốt đẹp nhất của con người như khả năng phán đoán, sự sáng tạo, sự thấu cảm và hiểu biết sâu sắc – những điều mà công nghệ sẽ không bao giờ có được.
- Với tư cách là người tạo ra sản phẩm, kỹ sư phải chịu trách nhiệm hoàn toàn về kết quả. Nếu AI tạo ra lỗi hoặc lỗ hổng, đó vẫn là trách nhiệm của kỹ sư, không thể đổ lỗi cho công cụ.
- AI giúp quá trình tạo mẫu trở nên nhanh chóng hơn, cho phép các nhóm đổi mới thần tốc. Tuy nhiên, các quy trình cốt lõi như viết tài liệu mô tả sản phẩm và hiểu khách hàng vẫn là bước không thể bỏ qua để đảm bảo sản phẩm đi đúng hướng.
- AI có thể tạo ra các đoạn mã xấu hoặc đưa ra thông tin không chính xác. Do đó, việc kiểm duyệt, đánh giá rủi ro và trách nhiệm giải trình của kỹ sư vẫn luôn là yếu tố then chốt, đặc biệt trong các lĩnh vực nhạy cảm như tài chính hay y tế.

####  Niềm tự hào nghề nghiệp là động lực quan trọng nhất đối với một kỹ sư

- Nhiều đóng góp kỹ thuật cốt lõi, những công việc vô hình nhưng ý nghĩa.
- Không xây dựng công nghệ chỉ vì bản thân công nghệ đó, mà mục đích cuối cùng là tạo ra giá trị cho con người.
- Tự xây dựng niềm tự hào thông qua sự chỉn chu trong thực thi mã nguồn, sự xuất sắc trong vận hành và trách nhiệm đối với hệ thống mình tạo ra.
- Con người làm trung tâm, thay vì chạy theo công nghệ đơn thuần, là chìa khóa để kỹ sư tìm thấy ý nghĩa thực sự trong sự nghiệp của mình.

### Những Gì Học Được

#### Tư duy giải quyết vấn đề từ nhu cầu thực tế

- Cần xác định rõ vấn đề trước khi lựa chọn công nghệ.
- Ưu tiên những giải pháp xuất phát từ nhu cầu thực tế của người dùng.
- Không nên chạy theo công nghệ mới khi chưa hiểu rõ giá trị mà nó mang lại.

#### Chú trọng khả năng mở rộng và độ tin cậy của hệ thống

- Quan tâm đến khả năng mở rộng ngay từ giai đoạn thiết kế.
- Chủ động dự phòng các tình huống lỗi và sự cố có thể xảy ra.
- Chú trọng giám sát hiệu năng để đảm bảo hệ thống hoạt động ổn định.

#### Lấy khách hàng làm trung tâm

- Đặt trải nghiệm và nhu cầu của người dùng làm ưu tiên.
- Đánh giá chất lượng sản phẩm dựa trên giá trị thực tế mà sản phẩm mang lại.
- Luôn cải thiện sản phẩm để đáp ứng tốt hơn mong đợi của khách hàng.

#### Không ngừng học hỏi và phát triển bản thân

- Chủ động cập nhật kiến thức và làm quen với các công nghệ mới.
- Phát triển tư duy hệ thống thay vì chỉ tập trung vào từng thành phần riêng lẻ.
- Rèn luyện kỹ năng giao tiếp và phối hợp với các thành viên trong nhóm.
- Mở rộng kiến thức ở nhiều lĩnh vực để có góc nhìn toàn diện hơn.

#### Sử dụng AI một cách có trách nhiệm

- Xem AI là công cụ hỗ trợ thay vì phụ thuộc hoàn toàn vào AI.
- Biết cách khai thác AI để nâng cao hiệu suất học tập và làm việc.
- Kiểm tra và đánh giá kết quả do AI tạo ra trước khi áp dụng.
- Chủ động chịu trách nhiệm về chất lượng và tính an toàn của sản phẩm.

#### Xây dựng tinh thần làm chủ và niềm tự hào nghề nghiệp
- Có trách nhiệm với những sản phẩm và hệ thống do mình phát triển.
- Chú trọng chất lượng mã nguồn, tính bảo mật và khả năng vận hành.
- Không ngừng cải thiện kỹ năng và chất lượng công việc.
- Nhận thức được giá trị của những đóng góp kỹ thuật dù không trực tiếp nhìn thấy được.

### Ứng Dụng Vào Công Việc

- **Phân tích yêu cầu**: Tập trung xác định khó khăn của người dùng, từ đó xây dựng các chức năng giải quyết đúng nhu cầu thay vì bổ sung tính năng chỉ vì công nghệ mới.
- **Thiết kế hệ thống**: Quan tâm đến khả năng mở rộng, tính sẵn sàng và khả năng chịu lỗi để hạn chế gián đoạn khi hệ thống gặp sự cố.
- **Đảm bảo độ tin cậy**: Kiểm tra các tình huống lỗi, theo dõi độ trễ và hiệu năng hệ thống thay vì chỉ đánh giá dựa trên kết quả hoạt động bình thường.
- **Phát triển phần mềm**: Viết mã nguồn dễ bảo trì, xử lý lỗi phù hợp và tránh tạo ra những thành phần có thể trở thành điểm lỗi đơn lẻ.
- **Ứng dụng AI**: Sử dụng AI để hỗ trợ viết mã, tìm hiểu công nghệ và phát hiện lỗi, nhưng cần kiểm tra lại kết quả để đảm bảo tính chính xác và an toàn.
- **Phát triển bản thân**: Chủ động học hỏi kiến thức mới, mở rộng hiểu biết ngoài chuyên môn chính và phối hợp hiệu quả với các thành viên trong nhóm.


### Trải nghiệm trong event

Tham gia workshop **“Fireside Chat with Dr. Werner”** là một trải nghiệm bổ ích, mang đến cho em cơ hội tiếp thu những kiến thức và kinh nghiệm thực tiễn từ Tiến sĩ Werner Vogels. Buổi chia sẻ cũng giúp tôi có thêm góc nhìn về tư duy phát triển phần mềm, xây dựng hệ thống và định hướng nghề nghiệp trong lĩnh vực công nghệ. Một số trải nghiệm nổi bật gồm:

#### Học hỏi từ các diễn giả có chuyên môn cao
- Được lắng nghe những chia sẻ trực tiếp từ Tiến sĩ Werner Vogels, một nhân vật có tầm ảnh hưởng lớn trong ngành công nghệ.
- Có cơ hội tìm hiểu về hành trình 22 năm làm việc và phát triển tại Amazon của ông.
- Hiểu rõ hơn những thách thức thực tế trong việc xây dựng và vận hành hệ thống ở quy mô lớn.
- Tiếp cận cách vận dụng kiến thức học thuật vào giải quyết các vấn đề trong môi trường sản xuất thực tế.

#### Kết nối và trao đổi

- Hiểu thêm về vai trò của các cá nhân đóng góp cho cộng đồng công nghệ (Community Builders).
- Được trao đổi kinh nghiệm với người có nhiều kinh nghiệm trong ngành.
- Thu hẹp khoảng cách giữa sinh viên, kỹ sư trẻ và những người đi trước.
- Mở rộng mối quan hệ, tạo cơ hội học hỏi và phát triển nghề nghiệp trong hệ sinh thái AWS.

#### Bài học rút ra

- Một kỹ sư hiện đại cần kết hợp giữa chuyên môn sâu và tầm nhìn rộng, đi kèm với khả năng giao tiếp và tinh thần làm chủ tuyệt đối.
- AI chỉ là công cụ hỗ trợ để khuếch đại tư duy, phán đoán và sự sáng tạo của con người, không phải là lời giải thay thế cho mọi vấn đề.
- Đừng làm việc chỉ vì công nghệ. Hãy luôn nhớ mục tiêu cuối cùng là phục vụ con người. Dù công việc của bạn có thể vô hình với người dùng cuối, sự chính trực trong thực thi và vận hành chính là chìa khóa tạo nên ý nghĩa sự nghiệp.

#### Một số hình ảnh khi tham gia sự kiện

![Sự kiện Fireside chat with Dr. Werner Vogels](/images/4-EventParticipated/4.1-Event1/event1-banner.jpg)

![Buổi trò chuyện cùng Tiến sĩ Werner Vogels](/images/4-EventParticipated/4.1-Event1/event1-fireside-chat.png)

![Check-in tham dự sự kiện tại văn phòng AWS](/images/4-EventParticipated/4.1-Event1/event1-checkin.jpg)

> Tổng thể, sự kiện không chỉ cung cấp kiến thức kỹ thuật mà còn giúp tôi thay đổi cách tư duy về thiết kế ứng dụng, hiện đại hóa hệ thống và phối hợp hiệu quả hơn giữa các team.
