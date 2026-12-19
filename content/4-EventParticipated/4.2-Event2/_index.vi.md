---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “First Cloud AI Journey: Weekly Meet Up 24/10”

### Mục Đích Của Sự Kiện

- Chia sẻ kiến trúc và kinh nghiệm triển khai Voice AI tiếng Việt trên nền tảng AWS.
- Hướng dẫn quản lý và chia sẻ tài nguyên tập trung giữa nhiều tài khoản với AWS Resource Access Manager (RAM).
- Giới thiệu giải pháp kiểm thử bảo mật tự động (Security Agent) và tích hợp bảo mật vào quy trình CI/CD.
- Khám phá nền tảng xây dựng, vận hành AI Agent với Amazon Bedrock AgentCore và công cụ hỗ trợ lập trình Kiro Crew.

### Danh Sách Diễn Giả

- **Kiệt Trần** - Revve AI
- **Long Huỳnh** - Styl Solution
- **Thịnh Nguyễn** - Styl Solution
- **Xuân An** - Leader AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead ACB
- **Nghi Danh** - AWS Community Builder

### Nội Dung Nổi Bật

#### Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS (Anh Kiệt Trần)

- kiến trúc Voice AI phục vụ tự động hóa quy trình phỏng vấn và sơ tuyển ứng viên.
- Khám phá các giải pháp tối ưu hệ thống nhằm giảm thời gian phản hồi xuống khoảng 1,8 giây, giúp duy trì hội thoại tự nhiên và liền mạch.
- AI thực hiện cuộc gọi trực tiếp để phỏng vấn sơ tuyển ứng viên cho vị trí Cloud Engineer bằng tiếng Việt.
- Phân tích thách thức trong việc nhận diện giọng nói và duy trì độ chính xác khi người dùng giao tiếp trong môi trường có nhiều tạp âm.
- Thảo luận về chi phí triển khai, duy trì và tối ưu tài nguyên khi vận hành hệ thống Voice AI trong thực tế.

#### Session 2: AWS Resource Access Manager (Anh Long Huỳnh)

- Tìm hiểu cách chia sẻ tài nguyên hạ tầng an toàn giữa các tài khoản thuộc cùng một AWS Organization thông qua AWS Resource Access Manager (RAM).
- Khám phá giải pháp chia sẻ VPC và subnet giữa nhiều tài khoản, giúp tập trung quản trị và hạn chế việc triển khai hạ tầng mạng trùng lặp.
- Tìm hiểu cách kết hợp IAM Policies và Service Control Policies (SCP) để phân quyền chi tiết, đồng thời thiết lập giới hạn quyền tối đa cho các tài khoản thành viên.
- Làm rõ các lưu ý về kiểm soát truy cập, theo dõi hoạt động chia sẻ tài nguyên và kiểm toán khi triển khai AWS RAM.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent (Anh Thịnh Nguyễn)

- Giới thiệu giải pháp rà soát mã nguồn Terraform nhằm phát hiện các cấu hình hạ tầng tiềm ẩn rủi ro bảo mật ngay trong giai đoạn phát triển.
- Tìm hiểu cách tích hợp công cụ kiểm tra bảo mật trực tiếp vào CI/CD để tự động phát hiện và cảnh báo lỗi trước khi hợp nhất mã nguồn.
- Khám phá cơ chế hoạt động của Security Agent.
- Phạm vi sử dụng Security Agent trong môi trường SIT và UAT.
- Cách thiết lập quyền truy cập thông qua IAM và kết nối Security Agent với hạ tầng nội bộ bằng VPN hoặc Internal Tunnel.

#### Session 4: Amazon Bedrock AgentCore (Anh Xuân An)

- Khám phá các thành phần cốt lõi hỗ trợ xây dựng, triển khai và vận hành AI Agent trên nền tảng AWS với **Amazon Bedrock AgentCore**.
- **AgentCore Runtime**: Tìm hiểu môi trường thực thi serverless cho AI Agent cùng các công cụ hỗ trợ, cơ chế sử dụng MicroVM trên Amazon EC2 Spot Instances nhằm tối ưu tài nguyên và chi phí vận hành.
- Hệ thống quản lý bộ nhớ: Short-term Memory và Long-term Memory.

#### Session 5: Kiro Crew (Anh Khoa Kiều & Anh Nghi Danh)

- Giới thiệu Kiro Crew trong hệ sinh thái AI của AWS.
- Cách sử dụng Kiro cho các công việc lập trình hằng ngày và kết hợp với các phiên bản hoặc cấu hình chuyên biệt để xử lý những tác vụ phức tạp.
- Khả năng ghi nhớ và cải thiện qua các phiên làm việc của Kiro Crew.
- Cơ chế yêu cầu người dùng phê duyệt trước khi thực hiện các thao tác quan trọng trên hạ tầng thực tế.
- Mở rộng khả năng thông qua Apps và Skills.

### Những Gì Học Được

#### Ứng dụng AI vào các bài toán thực tiễn

- Hiểu được khả năng ứng dụng Voice AI trong tự động hóa quy trình phỏng vấn và tương tác với người dùng bằng ngôn ngữ tự nhiên.
- Tiếp cận cách sử dụng AI Security Agent để mô phỏng hành vi người dùng, tự động kiểm thử xâm nhập và phát hiện lỗ hổng bảo mật.
- Nhận thấy tiềm năng của AI Agent trong việc hỗ trợ lập trình, rà soát mã nguồn và tự động hóa các công việc kỹ thuật.

#### Thiết kế hệ thống và tối ưu hiệu năng

- Hiểu được tầm quan trọng của việc lựa chọn kiến trúc phù hợp khi xây dựng các hệ thống AI.
- Nhận thức được ảnh hưởng của độ trễ phản hồi đến trải nghiệm hội thoại và cách tối ưu hệ thống để duy trì tương tác tự nhiên.
- Tìm hiểu vai trò của kiến trúc Serverless và MicroVM trong việc triển khai AI Agent với khả năng mở rộng linh hoạt.
- Nhận thấy cần cân bằng giữa hiệu năng xử lý, khả năng mở rộng và chi phí vận hành.

#### Quản lý và chia sẻ tài nguyên AWS tập trung

- Hiểu cách sử dụng AWS Organizations để tổ chức và quản lý nhiều tài khoản trong cùng một tổ chức.
- Tiếp cận AWS Resource Access Manager (RAM) trong việc chia sẻ tài nguyên giữa các tài khoản.
- Hiểu lợi ích của việc chia sẻ VPC và subnet nhằm tập trung quản trị hạ tầng mạng, hạn chế trùng lặp tài nguyên.
- Phân biệt vai trò của IAM Policies và Service Control Policies (SCP) trong việc phân quyền và thiết lập giới hạn quyền truy cập.


#### Tích hợp bảo mật xuyên suốt vòng đời phát triển

- Tiếp cận tư duy Shift-left Security, đưa hoạt động kiểm tra bảo mật vào giai đoạn đầu của quy trình phát triển phần mềm.
- Hiểu cách rà soát mã nguồn Terraform để phát hiện những cấu hình hạ tầng không an toàn.
- Tìm hiểu khả năng tích hợp công cụ bảo mật vào GitHub/GitLab Pull Request và quy trình CI/CD.
- Nhận thức được sự cần thiết của việc phân tách môi trường SIT, UAT và Production khi thực hiện kiểm thử xâm nhập tự động.

#### Xây dựng và quản lý AI Agent:

- Tìm hiểu hệ sinh thái Amazon Bedrock AgentCore và vai trò của Agent Runtime trong việc thực thi AI Agent.
- Phân biệt Short-term Memory và Long-term Memory trong quản lý ngữ cảnh và lưu trữ thông tin qua nhiều phiên tương tác.
- Hiểu cách Memory giúp AI Agent ghi nhận thông tin và tận dụng kinh nghiệm từ những lần làm việc trước.
- Khám phá Kiro và khả năng mở rộng chức năng thông qua Skills, hỗ trợ các tác vụ như lập trình, Code Review và kiểm tra hạ tầng.

### Ứng Dụng Vào Công Việc

- **Phát triển phần mềm**: Sử dụng AI hỗ trợ viết mã, Code Review, phân tích yêu cầu và tự động hóa các công việc lặp lại.
- **Thiết kế hệ thống**: Lựa chọn kiến trúc phù hợp, tối ưu hiệu năng, khả năng mở rộng và chi phí AWS.
- **Quản lý AWS**: Áp dụng AWS Organizations, RAM và IAM để quản lý tài nguyên, phân quyền truy cập hiệu quả.
- **Bảo mật**: Tích hợp kiểm tra bảo mật vào CI/CD, phát hiện sớm lỗ hổng và kiểm thử trước khi triển khai Production.
- **Ứng dụng AI Agent**: Khai thác AgentCore và các công cụ AI để xây dựng quy trình tự động hóa có khả năng ghi nhớ và thực thi tác vụ.
- **Kiểm soát rủi ro**: Thiết lập quyền truy cập tối thiểu, cơ chế phê duyệt và giám sát các hành động tự động.

### Trải nghiệm trong event

Tham gia workshop **“First Cloud AI Journey: Weekly Meet Up 24/10”** là một trải nghiệm bổ ích, giúp tôi mở rộng kiến thức và có cái nhìn thực tế hơn về cách ứng dụng trí tuệ nhân tạo (AI) và các dịch vụ AWS trong phát triển, bảo mật và vận hành hệ thống. Thông qua 5 session, tôi có cơ hội tiếp cận những công nghệ mới, lắng nghe kinh nghiệm từ các diễn giả và tìm hiểu các giải pháp đang được áp dụng trong môi trường doanh nghiệp. Một số trải nghiệm nổi bật:

#### Tiếp cận kiến thức thực tế
- Tìm hiểu 5 chủ đề về AI, AWS, bảo mật và phát triển phần mềm.
- Hiểu cách các công nghệ được ứng dụng trong môi trường doanh nghiệp.
- Cập nhật xu hướng công nghệ và các giải pháp mới.

#### Học hỏi từ diễn giả
- Lắng nghe kinh nghiệm triển khai các giải pháp thực tế.
- Tìm hiểu những thách thức kỹ thuật thường gặp.
- Tiếp thu cách tiếp cận và giải quyết vấn đề từ các chuyên gia.

#### Quan sát demo trực tiếp
- Theo dõi cách Voice AI và AI Agent hoạt động.
- Quan sát các giải pháp tự động kiểm tra bảo mật.
- Hiểu rõ hơn khả năng ứng dụng của công nghệ qua các tình huống thực tế.
-
#### Mở rộng tư duy công nghệ
- Nhận thức rõ hơn vai trò của AI trong phát triển phần mềm.
- Hiểu tầm quan trọng của bảo mật, hiệu năng và chi phí vận hành.
- Nhận thấy sự cần thiết của việc kết hợp AI với sự kiểm soát của con người.

#### Giao lưu và kết nối:
- Gặp gỡ những người có cùng mối quan tâm về công nghệ.
- Trao đổi kiến thức và chia sẻ góc nhìn.
- Mở rộng cơ hội học hỏi và kết nối trong lĩnh vực công nghệ.

#### Định hướng phát triển bản thân:
- Có thêm động lực nghiên cứu và trải nghiệm công nghệ mới.
- Chủ động thực hành các dịch vụ AWS.
- Vận dụng kiến thức từ event vào dự án cá nhân và công việc thực tế.

#### Bài học rút ra
- Ứng dụng AI hiệu quả: AI không chỉ hỗ trợ trả lời câu hỏi mà còn có thể thực hiện các tác vụ cụ thể, tự động hóa quy trình và nâng cao năng suất làm việc.
- Tư duy thiết kế hệ thống: Cần lựa chọn kiến trúc và dịch vụ AWS phù hợp, cân bằng giữa hiệu năng, khả năng mở rộng và chi phí.
- Ưu tiên bảo mật: Bảo mật cần được tích hợp xuyên suốt quá trình phát triển, từ viết mã, kiểm thử đến triển khai và vận hành.
- Kiểm soát và quản trị: Áp dụng nguyên tắc Least Privilege, phân quyền hợp lý và thiết lập cơ chế giám sát để hạn chế rủi ro.
- Không phụ thuộc hoàn toàn vào AI: AI là công cụ hỗ trợ nâng cao hiệu quả công việc, nhưng con người vẫn cần kiểm tra, đánh giá và đưa ra quyết định đối với những tác vụ quan trọng.
- Không ngừng học hỏi: Chủ động cập nhật công nghệ mới, thực hành và đánh giá khả năng áp dụng vào các dự án thực tế.

#### Một số hình ảnh khi tham gia sự kiện

![Session 1: Hear, Think, Speak – Xây dựng hệ thống Voice AI tiếng Việt trên AWS](/images/4-EventParticipated/4.2-Event2/event2-voice-ai.jpg)

![Session 2: Chia sẻ tài nguyên đa tài khoản với AWS Resource Access Manager](/images/4-EventParticipated/4.2-Event2/event2-aws-ram.jpg)

![Session 5: Giới thiệu Kiro Crew – All in One Your Companion](/images/4-EventParticipated/4.2-Event2/event2-kiro-crew.jpg)

![Check-in tham dự Weekly Meet Up 24/10](/images/4-EventParticipated/4.2-Event2/event2-checkin.jpg)

> Tổng thể, sự kiện không chỉ cung cấp kiến thức kỹ thuật mà còn giúp tôi thay đổi cách tư duy về thiết kế ứng dụng, hiện đại hóa hệ thống và phối hợp hiệu quả hơn giữa các team.
