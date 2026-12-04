# Sử dụng các tính năng của GitHub Copilot {#use-github-copilot-features}

Đây là domain lớn nhất của GH-300. Cần nắm mỗi tính năng chạy ở đâu, nhận context thế nào, mức độ tự chủ của nó, và gói (plan) hay chính sách (policy) nào kiểm soát quyền truy cập.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli"><img src="../../assets/images/copilot-cli-welcome.png" alt="Màn hình chào của GitHub Copilot CLI trong một phiên terminal tương tác" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli">GitHub Docs, GitHub Copilot CLI</a>.</figcaption>
</figure>

| Nơi sử dụng | Phù hợp nhất cho | Điểm khác biệt chính |
| --- | --- | --- |
| Inline suggestions (gợi ý inline) | Hoàn thành code khi đang gõ | Chấp nhận, chấp nhận một phần, duyệt qua hoặc bỏ qua gợi ý |
| Copilot Chat | Hỏi đáp, giải thích và thay đổi trong phạm vi nhỏ | Dùng lịch sử hội thoại và context được chọn trong workspace |
| Agent mode | Triển khai nhiều bước trong IDE | Tự chọn file, đề xuất chỉnh sửa và chạy các tool đã được duyệt |
| Copilot coding agent | Nhiệm vụ được giao trên GitHub | Làm việc độc lập và mở một pull request |
| Copilot code review | Phản hồi review | Gợi ý cải thiện; con người giữ quyền phê duyệt |
| Copilot CLI | Hỗ trợ ngay trong terminal | Hỗ trợ lệnh, script, file và phiên tương tác |
| Copilot trên GitHub | Pull request, tóm tắt, Spaces và tác vụ repository | Dùng context được lưu trên GitHub |

```mermaid
flowchart TD
    A[Hoàn thành code nhỏ] --> B[Inline suggestion]
    C[Câu hỏi] --> D[Chat]
    E[Chỉnh sửa phối hợp trên máy] --> F[Agent mode]
    G[Giao một issue] --> H[Pull request từ coding agent]
    I[Quy trình trong terminal] --> J[Copilot CLI]
```

## Context và tùy biến trong IDE {#ide-context-and-customization}

Context có thể gồm file đang mở, đoạn được chọn, các file đang mở, lịch sử chat, chỉ dẫn của repository, tham chiếu được đính kèm và kết quả của tool. Chỉ đưa context liên quan, và nêu rõ mục tiêu, ràng buộc, tiêu chí chấp nhận.

- Chỉ dẫn cấp repository và theo đường dẫn (path-specific) cung cấp các quy ước lâu dài.
- Prompt file đóng gói chỉ dẫn cho các tác vụ lặp lại.
- Custom agent định nghĩa vai trò, tool và quy trình chuyên biệt.
- Máy chủ Model Context Protocol (MCP) cung cấp tool và dữ liệu bên ngoài đã được phê duyệt.
- Subagent tách riêng công việc chuyên biệt và tiết kiệm context cho agent cha.

Chỉ dẫn (instructions) định hướng hành vi của model; còn quyền (permissions), chính sách, quy tắc nhánh và quy trình review mới là thứ thực thi kiểm soát.

### Chế độ Ask, Plan và Agent {#ask-plan-and-agent-modes}

Microsoft Learn phân biệt ba vai trò có sẵn khi làm việc trên máy. Chọn theo kết quả bạn cần và mức độ thay đổi bạn cho phép Copilot thực hiện.

| Chế độ | Làm gì | Dùng khi |
| --- | --- | --- |
| Ask | Giải thích và phân tích, không sửa file hay gọi tool | So sánh cách tiếp cận, tìm edge case hoặc hiểu code |
| Plan | Nghiên cứu bằng tool chỉ đọc và lập kế hoạch triển khai | Yêu cầu hoặc thứ tự thực hiện cần được review trước khi sửa |
| Agent | Sửa file, gọi tool, chạy lệnh và tự lặp lại khi gặp lỗi | Mục tiêu đã rõ và cần bắt tay triển khai |

Plan mode không thay đổi code. Sau khi xem các câu hỏi và các bước đề xuất, bạn có thể bắt đầu triển khai bằng Agent mode hoặc mở kế hoạch dưới dạng Markdown. Agent mode duy trì một tập file làm việc, stream các chỉnh sửa và có thể tự sửa dựa trên output của compiler hay test, nhưng kết quả vẫn cần được review.

### Kiểm soát context trong chat {#context-controls-in-chat}

- Dùng **Add Context**, kéo thả, hoặc `#` để đính kèm file, thư mục, symbol và đoạn được chọn.
- Dùng `#selection` cho một khối code được chọn chính xác và `#codebase` khi cần tìm trong cả repository.
- Dùng slash command cho các thao tác lặp lại; lệnh có sẵn tùy theo client và phiên bản sản phẩm.
- Xem phần tham chiếu (references) của câu trả lời để biết file và chỉ dẫn nào đã được dùng.
- Mở thread mới khi hội thoại trước không còn phục vụ nhiệm vụ.

## CLI và quản trị {#cli-and-administration}

Làm theo [tài liệu Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli) hiện hành để cài đặt và xác thực. Trong một phiên, hãy xem các quyền được yêu cầu, chỉ duyệt tool thực sự cần, và kiểm chứng file bị thay đổi cũng như script được tạo.

Copilot CLI có hai giao diện:

| Giao diện | Cách gọi | Hành vi |
| --- | --- | --- |
| Tương tác (Interactive) | Chạy `copilot` | Duy trì cuộc hội thoại có thể điều hướng, với chế độ ask/execute và plan |
| Lập trình (Programmatic) | Chạy `copilot -p "PROMPT"` | Thực hiện một nhiệm vụ rồi thoát; hữu ích trong tự động hóa có giới hạn |

Ở chế độ tương tác, dùng `Shift`+`Tab` để chuyển qua các chế độ. Sandbox cục bộ có thể giới hạn truy cập filesystem, mạng và hệ thống; sandbox trên cloud cung cấp phiên chạy cô lập được host sẵn. Trạng thái preview và khả năng sử dụng có thể thay đổi, nên hãy kiểm tra tài liệu hiện hành.

Cần đặc biệt chú ý các cờ quyền. `--allow-tool` cấp quyền cho một tool cụ thể mà không cần duyệt lặp lại, `--deny-tool` được ưu tiên hơn và chặn tool, còn `--allow-all-tools` bỏ toàn bộ các lời nhắc duyệt từng tool. Tự động duyệt diện rộng sẽ cho agent quyền chạy lệnh và truy cập file tương đương người dùng, vì vậy nên ưu tiên quyền hẹp và sandbox cho các tác vụ không có người giám sát. Chỉ khởi chạy CLI trong thư mục đáng tin cậy, có phạm vi phù hợp.

Tùy biến có thể gồm chỉ dẫn repository, máy chủ MCP, custom agent, hook, skill và Copilot Memory. Hook có thể thêm bước kiểm tra hoặc ghi log tất định quanh hành động của agent; MCP mở rộng dữ liệu và tool có sẵn; memory có thể lưu giữ quy ước của repository. Mỗi thứ thay đổi context hoặc năng lực, chứ không thay đổi nghĩa vụ kiểm chứng kết quả của lập trình viên.

| Nhu cầu quản trị | Kiểm soát liên quan |
| --- | --- |
| Cấp quyền truy cập | Quản lý thuê bao và seat |
| Cho phép tính năng | Chính sách Copilot cấp organization hoặc enterprise |
| Điều tra thay đổi | Sự kiện trong audit log |
| Tự động quản lý seat | GitHub REST API cho Copilot |
| Chuẩn hóa review | Chính sách code review và custom instructions |

Các gói thay đổi thường xuyên. Hãy so sánh [các gói GitHub Copilot](https://docs.github.com/en/copilot/about-github-copilot/plans-for-github-copilot) hiện hành thay vì học thuộc một bảng tính năng đã cũ.

## Những điểm phân biệt nên luyện tập {#distinctions-worth-practicing}

| Năng lực | Bạn cần giải thích được | Không tương đương với |
| --- | --- | --- |
| Spaces | Bộ nguồn và chỉ dẫn được tuyển chọn, chia sẻ cho công việc lặp lại | Tự động cấp quyền truy cập vào nguồn riêng tư |
| Spark (mục tiêu thi trước đây) | Trải nghiệm xây dựng ứng dụng bằng ngôn ngữ tự nhiên được nêu trong mục tiêu thi đã công bố; phân biệt với các quy trình phát triển được hỗ trợ hiện nay | Một bài tập tạo app mới hiện còn dùng được, hay đảm bảo sẵn sàng cho production |
| Tóm tắt PR | Bản giải thích nháp về thay đổi được đề xuất | Review mọi lỗi hoặc phê duyệt merge |
| Code review | Phản hồi về thay đổi theo chính sách áp dụng | Phê duyệt bắt buộc của con người hay bằng chứng về bảo mật |
| Prompt file | Prompt tái sử dụng được gọi cho một thao tác cụ thể | Chính sách của tổ chức |
| Chỉ dẫn repository/đường dẫn | Quy ước lâu dài cho dự án hoặc theo file | Quyền có thể thực thi hay nơi lưu secret |
| Custom agent/subagent | Vai trò chuyên biệt, tool và context riêng cho nhiệm vụ | Tự động được cấp quyền rộng hơn |

Dùng [tài liệu Spaces](https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces)
để kiểm tra cách chia sẻ và các quy trình được hỗ trợ hiện nay.

!!! warning "Spark: câu chữ trong mục tiêu thi và tình trạng hiện tại"
    GitHub ngừng nhận người dùng và app Spark mới từ ngày 4/8/2026,
    người dùng hiện có được xuất dữ liệu đến hết ngày 31/8. Mục tiêu thi
    công bố ngày 7/8 vẫn nhắc đến Spark. Hãy hiểu mục đích của nó trước đây,
    nhưng đừng giả định hôm nay bạn còn tạo được app Spark mới.
    GitHub khuyến nghị dùng các môi trường phát triển Copilot được hỗ trợ.
    Xem [thông báo ngừng cung cấp chính thức](https://github.blog/changelog/2026-08-04-upcoming-deprecation-of-github-spark-on-github-com/).

### Client, session và environment {#client-session-and-environment}

Mục tiêu thi có ngày 7/8/2026; tài liệu sản phẩm có thể thay đổi sau ngày đó.
Trải nghiệm cloud mới của GitHub bắt đầu triển khai từ tháng 10/2026. Hãy phân biệt
**client** bạn tương tác, **session** (phiên) mang cuộc hội thoại, và
**environment** (môi trường) thực thi công việc.

Một issue giao cho Copilot vẫn có thể dùng workflow GitHub Actions trong phạm vi repository
và đề xuất PR. Ngược lại, các phiên cloud sandbox được hỗ trợ có thể tiếp tục
qua nhiều client. Đừng khái quát chính sách lưu giữ, quy tắc mạng, workflow thiết lập
hay tính liên tục của một môi trường cho mọi bề mặt Copilot.
Xem [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)
và chi tiết gói/chính sách hiện hành thay vì học thuộc các giới hạn chung đã cũ.

## Tự kiểm tra {#readiness-check}

- Khi nào agent mode phù hợp hơn inline suggestion?
- Coding agent thường trả kết quả cho nhóm bằng cách nào?
- Quản trị viên có thể điều tra hoạt động chính sách ở đâu?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Khi công việc nhiều bước cần chỉnh sửa phối hợp, dùng tool và kiểm chứng.
2. Qua một pull request từ môi trường cô lập của nó.
3. Trong audit log và các thiết lập liên quan của organization hoặc enterprise.
</details>
