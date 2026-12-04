# GitHub Copilot Fundamentals – Phần 1 {#github-copilot-fundamentals-part-1}

Trang này tóm tắt chín module trong lộ trình chính thức [GitHub Copilot Fundamentals Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/). Đây là tài liệu ôn tập nguyên bản, không thay thế phần giải thích, bài tập, câu hỏi kiểm tra kiến thức của Microsoft Learn hay tài liệu sản phẩm hiện hành.

| Module | Thời lượng | Kết quả chính |
| --- | ---: | --- |
| Responsible AI with GitHub Copilot | 15 phút | Nhận biết rủi ro AI và áp dụng sáu nguyên tắc AI có trách nhiệm |
| Introduction to GitHub Copilot | 19 phút | Cấu hình Copilot và dùng gợi ý code hiệu quả |
| Introduction to prompt engineering | 30 phút | Viết prompt chính xác và hiểu cách prompt được xử lý |
| Introduction to Copilot Spaces | 31 phút | Đặt sự cộng tác trên nền context chia sẻ được tuyển chọn |
| Using advanced GitHub Copilot features | 22 phút | Áp dụng kỹ thuật IDE nâng cao vào một ứng dụng có sẵn |
| Copilot across environments | 53 phút | Chọn giữa IDE, Chat, GitHub.com, CLI và ứng dụng Copilot |
| Management and customization | 30 phút | Chọn gói, cấu hình chính sách, exclusion và xử lý sự cố |
| Developer use cases for AI | 49 phút | Áp dụng Copilot xuyên suốt SDLC và đo lường tác động |
| Develop unit tests with Copilot tools | 68 phút | Lập kế hoạch, tạo, chạy, sửa và review test |

**Tổng thời lượng ước tính:** 317 phút. Thời lượng lấy từ danh mục Microsoft Learn và có thể thay đổi.

```mermaid
flowchart LR
    A[Sử dụng có trách nhiệm] --> B[Quy trình Copilot cốt lõi]
    B --> C[Prompt engineering]
    C --> D[Context chia sẻ với Spaces]
    D --> E[Tính năng nâng cao]
    E --> F[Nhiều môi trường]
    F --> G[Quản lý và tùy biến]
    G --> H[Tình huống dùng trong SDLC]
    H --> I[Thực hành kiểm thử]
```

## 1. Responsible AI with GitHub Copilot {#1-responsible-ai-with-github-copilot}

Module bắt đầu với các rủi ro của AI tạo sinh, rồi áp dụng sáu nguyên tắc AI có trách nhiệm của Microsoft và GitHub: công bằng, độ tin cậy và an toàn, quyền riêng tư và bảo mật, tính bao trùm, minh bạch và trách nhiệm giải trình.

### Ý chính {#core-ideas}

- Output của Copilot có thể trông hợp lý nhưng sai, không an toàn, thiên lệch, lỗi thời hoặc quá giống code công khai.
- Lập trình viên vẫn chịu trách nhiệm hiểu, kiểm thử, phê duyệt và vận hành các thay đổi được tạo.
- Giảm thiểu rủi ro bắt đầu trước khi viết prompt: phân loại nhiệm vụ, giảm tối thiểu context nhạy cảm và quyết định có nên dùng AI hay không.
- Kiểm chứng nên kết hợp review nghiệp vụ, test tự động, công cụ bảo mật và quy trình kiểm soát thay đổi thông thường.
- Minh bạch bao gồm việc làm cho người dùng và người review bị ảnh hưởng hiểu được sự tham gia và giới hạn của AI.

### Điểm kiểm tra {#study-checkpoint}

Với một handler xác thực được tạo ra, hãy chỉ ra ít nhất một mối lo cho mỗi khía cạnh: độ tin cậy, quyền riêng tư, bảo mật và trách nhiệm giải trình. Giải thích kiểm tra nào cung cấp bằng chứng chứ không chỉ là sự trấn an.

Hoàn thành [module Responsible AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/).

## 2. Introduction to GitHub Copilot {#2-introduction-to-github-copilot}

Module này giới thiệu Copilot như một “AI pair programmer”, các cách kích hoạt gợi ý, và hướng dẫn cài đặt, cấu hình, xử lý sự cố cùng một bài tập trong Visual Studio Code.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide"><img src="../../assets/images/copilot-vscode-chat.png" alt="Nút Copilot Chat được tô sáng trên thanh tiêu đề Visual Studio Code" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide">GitHub Docs, Copilot Chat trong Visual Studio Code</a>.</figcaption>
</figure>

### Ý chính {#core-ideas_1}

- Gợi ý inline hoàn thành code tại con trỏ; Chat hỗ trợ hỏi đáp, giải thích và các nhiệm vụ lặp lớn hơn.
- Gợi ý có thể được kích hoạt bởi code sẵn có, comment, tên hàm và yêu cầu bằng ngôn ngữ tự nhiên.
- Quyền sử dụng, hỗ trợ của client, trạng thái extension, xác thực, kết nối mạng và chính sách tổ chức đều ảnh hưởng đến khả năng dùng.
- Các gói khác nhau về tính năng, quản trị, chính sách và mức sử dụng. Hãy kiểm tra bảng so sánh gói hiện hành thay vì học thuộc danh sách tĩnh.
- Xử lý sự cố nên cô lập nguyên nhân theo tài khoản, seat, chính sách, client, extension, kết nối và repository.

### Điểm thực hành {#hands-on-checkpoint}

Cài đặt hoặc bật Copilot, tạo một hàm nhỏ từ tên mô tả và comment, duyệt qua các gợi ý thay thế, chỉ chấp nhận một phần gợi ý, rồi yêu cầu Chat giải thích và kiểm thử kết quả.

Hoàn thành [Introduction to GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/introduction-to-github-copilot/).

## 3. Introduction to prompt engineering {#3-introduction-to-prompt-engineering}

Module prompt engineering liên kết cấu trúc prompt với luồng xử lý request nội bộ, cách xử lý dữ liệu và hành vi xác suất của mô hình ngôn ngữ lớn.

### Ý chính {#core-ideas_2}

1. Nêu mục tiêu tổng quát, rồi liệt kê yêu cầu và ràng buộc cụ thể.
2. Thêm code liên quan, ví dụ, output mong đợi và tiêu chí chấp nhận.
3. Chia nhiệm vụ phức tạp thành các bước nhỏ kiểm chứng độc lập được.
4. Gọi đúng tên file, symbol, thư viện hoặc câu trả lời trước đó để tránh mơ hồ.
5. Giữ lịch sử chat liên quan; mở thread mới khi context đã cũ.
6. Coi role prompting là cách định hướng trọng tâm và phong cách, không phải thẩm quyền hay ranh giới bảo mật.

### Luồng xử lý prompt cần nhớ {#prompt-process-to-remember}

```mermaid
flowchart LR
    A[Prompt người dùng] --> B[Chọn context]
    B --> C[Xây dựng prompt]
    C --> D[Xử lý qua dịch vụ an toàn]
    D --> E[LLM sinh output]
    E --> F[Lọc và xếp hạng]
    F --> G[Con người review]
```

Output của model thay đổi vì việc sinh mang tính xác suất, và vì context, lựa chọn model, thiết lập sản phẩm và hành vi dịch vụ có thể khác nhau. Nhiều context hơn không phải lúc nào cũng tốt hơn; độ liên quan quan trọng hơn khối lượng.

Hoàn thành [Introduction to prompt engineering with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/introduction-prompt-engineering-with-github-copilot/).

## 4. Introduction to Copilot Spaces {#4-introduction-to-copilot-spaces}

Copilot Spaces tổ chức repository, issue, pull request, file, ghi chú tự do và chỉ dẫn thành một context chia sẻ cho các cuộc hội thoại tập trung. Mục tiêu là giúp kiến thức của nhóm dễ tìm và tạo ra câu trả lời dựa trên nguồn đã được phê duyệt.

### Tạo và quản trị một Space hữu ích {#create-and-govern-a-useful-space}

| Bước | Quyết định |
| --- | --- |
| Xác định mục đích | Nêu đối tượng dùng, các câu hỏi lặp lại và kết quả mong muốn |
| Thêm nguồn | Đưa context chuẩn, cập nhật, tối thiểu cần thiết |
| Thêm chỉ dẫn | Giải thích thuật ngữ, phong cách trả lời, ưu tiên và giới hạn |
| Thử câu hỏi | Kiểm tra câu trả lời trích dẫn đúng nguồn và lộ ra chỗ còn thiếu |
| Chia sẻ quyền truy cập | Mức hiển thị tương xứng với độ nhạy cảm của nguồn |
| Duy trì | Gỡ nguồn cũ và cập nhật chỉ dẫn khi công việc thay đổi |

### Nên và không nên {#do-and-do-not}

- Nên tạo Space tập trung cho một sản phẩm, quy trình xử lý sự cố, quy trình onboarding hoặc một mảng kiến trúc.
- Nên đưa vào tài liệu nguồn trả lời được các câu hỏi người dùng dự kiến sẽ hỏi.
- Nên kiểm tra quyền truy cập và quản trị trước khi chia sẻ.
- Không coi Space là nơi đổ mọi tài liệu có sẵn mà không chọn lọc.
- Không giả định chỉ dẫn ghi đè được quyền repository hay chính sách tổ chức.
- Không tin câu trả lời có nguồn đã cũ, bị thiếu hoặc nằm ngoài phạm vi dự định của Space.

Hoàn thành [Introduction to Copilot Spaces](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-spaces/), bao gồm bài tập về kiến thức ngầm của nhóm (tribal knowledge).

## 5. Using advanced GitHub Copilot features {#5-using-advanced-github-copilot-features}

Module ứng dụng này dùng một web API Python có sẵn để luyện các năng lực nâng cao thay vì các lần hoàn thành code rời rạc.

### Quy trình áp dụng {#applied-workflow}

1. Xem repository, dependency, test và các quy ước sẵn có.
2. Dùng Chat để giải thích code lạ và xác định phạm vi thay đổi nhỏ nhất.
3. Cung cấp tham chiếu và ràng buộc trước khi yêu cầu triển khai.
4. Tạo hoặc cập nhật code theo từng phần nhỏ dễ review.
5. Yêu cầu test bao phủ hành vi bình thường, biên và lỗi.
6. Chạy ứng dụng và bộ test, rồi dùng lỗi thực tế để định hướng tinh chỉnh.
7. Review diff cuối cùng về thay đổi không liên quan, bảo mật, khả năng đọc và tương thích.

Bài học then chốt của module không phải là một tính năng ngôn ngữ cụ thể, mà là vòng lặp giữa context, thay đổi được tạo, kiểm chứng chạy được và review của con người.

Hoàn thành [Using advanced GitHub Copilot features](https://learn.microsoft.com/en-us/training/modules/advanced-github-copilot/).

## 6. GitHub Copilot across environments {#6-github-copilot-across-environments}

Copilot theo công việc phát triển qua nhiều bề mặt. Hãy chọn dựa trên nơi diễn ra nhiệm vụ, context và mức tự chủ mong muốn.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli"><img src="../../assets/images/copilot-cli-welcome.png" alt="Màn hình chào của GitHub Copilot CLI trong một phiên terminal tương tác" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli">GitHub Docs, GitHub Copilot CLI</a>.</figcaption>
</figure>

| Môi trường | Tình huống mạnh | Context hoặc kiểm soát cần xem |
| --- | --- | --- |
| Completion trong IDE | Code tại con trỏ và mẫu lặp lại | File đang mở, code lân cận, gợi ý đã chấp nhận |
| Chat trong IDE | Giải thích, lập kế hoạch, sửa và tool cục bộ | Tham chiếu, chế độ, model, quyền |
| GitHub.com | Repository, issue, pull request và cộng tác chung | Phạm vi repository và chính sách tổ chức |
| Copilot CLI | Tác vụ terminal, thao tác Git, script và tương tác GitHub | Thư mục tin cậy và việc duyệt tool |
| Ứng dụng Copilot | Quy trình lấy agent làm trung tâm xuyên dự án | Context của phiên, tool và bàn giao |

Hoàn thành [GitHub Copilot across environments](https://learn.microsoft.com/en-us/training/modules/github-copilot-across-environments/).

## 7. Management and customization {#7-management-and-customization}

Module này liên kết việc chọn gói với quản trị, bảo vệ theo hợp đồng, kiểm soát code công khai, content exclusion, tùy biến và xử lý sự cố.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes"><img src="../../assets/images/copilot-audit-log.png" alt="Chi tiết audit log GitHub cho một thay đổi content exclusion của Copilot" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes">GitHub Docs, xem lại thay đổi content exclusion</a>.</figcaption>
</figure>

### Các lớp quản trị {#governance-layers}

| Lớp | Ví dụ |
| --- | --- |
| Thuê bao | Gói, seat, tính năng đi kèm, mức sử dụng và thanh toán |
| Enterprise hoặc organization | Chính sách tính năng, quyền dùng model, khớp code công khai, khả dụng của MCP |
| Repository | Chỉ dẫn, content exclusion, môi trường agent, tool MCP |
| Client | Extension, thiết lập editor, model, chế độ, quyền cục bộ |
| Quy trình | Yêu cầu review, test, quét bảo mật, quy tắc nhánh, phê duyệt triển khai |

Khi một tính năng không hoạt động, hãy xác định người dùng và tài khoản, seat được gán, gói, phạm vi chính sách, client được hỗ trợ, phiên bản extension, trạng thái xác thực và context repository trước khi cài lại công cụ. Với exclusion, kiểm tra thêm cú pháp pattern, mức hỗ trợ của tính năng, thời gian lan truyền và lịch sử audit.

Hoàn thành [Management and customization considerations with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/github-copilot-management-and-customizations/).

## 8. Developer use cases across the SDLC {#8-developer-use-cases-across-the-sdlc}

Module này chuyển từ hỗ trợ code cá nhân sang kết quả theo vòng đời: năng suất, sở thích của lập trình viên, lập kế hoạch, triển khai, chất lượng, deploy, bảo trì, giới hạn và đo lường.

| Giai đoạn SDLC | Đóng góp của Copilot | Bằng chứng cần yêu cầu |
| --- | --- | --- |
| Yêu cầu | Phác thảo cấu trúc và chuyển đổi user story | Tiêu chí chấp nhận được stakeholder xác nhận |
| Thiết kế | So sánh mẫu thiết kế và soạn nháp interface | Đánh đổi được ghi lại và review kiến trúc |
| Phát triển | Tạo boilerplate, refactor, giải thích, chuyển đổi ngôn ngữ | Build, test, code review |
| Kiểm thử | Đề xuất test case, dữ liệu, assertion và tự động hóa | Lỗi có ý nghĩa và review độ bao phủ |
| Triển khai | Soạn nháp cấu hình, script và tài liệu | Kiểm chứng môi trường và phê duyệt |
| Bảo trì | Giải thích code cũ và gợi ý sửa có mục tiêu | Tái hiện lỗi và regression test |

Đo lường kết quả tổng thể như lead time, thời gian review, khối lượng làm lại, lỗi lọt ra ngoài, chất lượng test và mức hài lòng của lập trình viên. Riêng số dòng được tạo hay số gợi ý được chấp nhận không chứng minh được năng suất.

Hoàn thành [Developer use cases for AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/developer-use-cases-for-ai-with-github-copilot/).

## 9. Develop unit tests using Copilot tools {#9-develop-unit-tests-using-copilot-tools}

Module cuối của Phần 1 dài nhất và thực hành nhiều nhất. Nó bao gồm hỗ trợ test trong VS Code, tạo test qua Chat, chế độ Plan và Agent, ghost text inline, sửa test bị fail và một bài tập C# hoàn chỉnh.

### Quy trình kiểm thử từ đầu đến cuối {#end-to-end-test-workflow}

1. Xác nhận framework test, tham chiếu dự án, khả năng phát hiện test và bộ test cơ sở.
2. Dùng Ask mode để liệt kê hành vi, giá trị biên, input không hợp lệ và dependency.
3. Dùng Plan mode khi kiến trúc test hoặc thiết lập dự án gồm nhiều bước.
4. Dùng Agent mode với chế độ duyệt mặc định để tạo test, gọi tool và chạy test.
5. Dùng `/setupTests` khi chưa có framework và `/tests` cho code đang mở hoặc đoạn được chọn.
6. Review mọi assertion, mock, fixture, tên test và file bị thay đổi.
7. Chứng minh test có ý nghĩa bằng cách thấy nó fail với đúng lỗi mà nó tuyên bố phát hiện.
8. Lưu quy ước test chung trong các file chỉ dẫn theo đường dẫn.

Test được tạo có thể sao chép lỗi của phần triển khai, bám quá sát chi tiết nội bộ hiện tại, bỏ sót giá trị biên, dùng mock sai hoặc pass mà không chạy qua đường đi mục tiêu. Review của con người vẫn là bắt buộc.

Hoàn thành [Develop unit tests using GitHub Copilot tools](https://learn.microsoft.com/en-us/training/modules/develop-unit-tests-using-github-copilot-tools/).

## Checklist hoàn thành Phần 1 {#part-1-completion-checklist}

- [ ] Tôi giải thích được cả sáu nguyên tắc AI có trách nhiệm kèm ví dụ trong phát triển phần mềm.
- [ ] Tôi phân biệt được gợi ý inline, Chat và hỗ trợ trong terminal.
- [ ] Tôi viết được prompt có mục tiêu, context, ràng buộc, ví dụ và tiêu chí chấp nhận.
- [ ] Tôi thiết kế và quản trị được một Copilot Space tập trung.
- [ ] Tôi áp dụng được vòng lặp tạo–review–test–tinh chỉnh vào một codebase có sẵn.
- [ ] Tôi chọn được môi trường Copilot đúng cho một tình huống.
- [ ] Tôi lần ra được một vấn đề cấu hình qua các lớp gói, chính sách, repository và client.
- [ ] Tôi nhận biết được các ứng dụng hữu ích và giới hạn của Copilot trong SDLC.
- [ ] Tôi tạo được test đồng thời tự kiểm chứng hành vi và độ bao phủ của chúng.
