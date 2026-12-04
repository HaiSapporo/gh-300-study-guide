# GitHub Copilot Fundamentals – Phần 2 {#github-copilot-fundamentals-part-2}

Trang này tóm tắt sáu module trong lộ trình chính thức [GitHub Copilot Fundamentals Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/). Dùng nó để kết nối các tính năng agent, tool bên ngoài, code review và thực hành theo ngôn ngữ. Hãy làm các bài tập chính thức để có kinh nghiệm thực tế.

| Module | Thời lượng | Kết quả chính |
| --- | ---: | --- |
| Build applications with agent mode | 50 phút | Để agent trong IDE lập kế hoạch, sửa, chạy tool và lặp lại trên máy |
| Accelerate development with Copilot Cloud Agent | 35 phút | Giao nhiệm vụ chạy trên GitHub và review pull request do agent tạo |
| Introduction to MCP Server | 35 phút | Kết nối tool và context bên ngoài đã được duyệt với Copilot |
| Level up code reviews and pull requests | 38 phút | Yêu cầu, tùy biến, tự động hóa và đo lường review của Copilot |
| Use Copilot with JavaScript | 22 phút | Áp dụng gợi ý và Chat vào một dự án portfolio JavaScript |
| Use Copilot with Python | 22 phút | Áp dụng gợi ý và Chat vào một web API Python |

**Tổng thời lượng ước tính:** 202 phút. Cộng cả Phần 1 và Phần 2 là khoảng 519 phút học trên Microsoft Learn, chưa tính bài tập tùy chọn và ôn lại.

```mermaid
flowchart LR
    A[Agent mode trên máy] --> B[Ủy quyền lên cloud]
    B --> C[Tool và context MCP]
    C --> D[Copilot code review]
    D --> E[Thực hành JavaScript]
    E --> F[Thực hành Python]
```

## 1. Build applications with agent mode {#1-build-applications-with-agent-mode}

Agent mode là bề mặt triển khai tự chủ chạy trên máy. Khi có mục tiêu, nó có thể tìm file liên quan, lập kế hoạch, sửa nhiều file, gọi tool, chạy lệnh terminal, quan sát lỗi và lặp lại cho đến khi hoàn thành.

### Vòng lặp của agent {#agent-loop}

```mermaid
flowchart TD
    A[Mô tả mục tiêu và ràng buộc] --> B[Agent xem xét workspace]
    B --> C[Agent chọn file và tool]
    C --> D[Đề xuất chỉnh sửa và lệnh]
    D --> E[Chạy build và test]
    E --> F{Đạt mục tiêu?}
    F -- Chưa --> B
    F -- Rồi --> G[Con người review toàn bộ diff]
```

### Dùng agent mode hiệu quả {#use-agent-mode-well}

- Đưa ra kết quả cụ thể, phạm vi, ràng buộc và tiêu chí chấp nhận chạy được.
- Bắt đầu từ thư mục đáng tin cậy và xem kỹ các yêu cầu cấp quyền tool hoặc terminal.
- Đính kèm file chuẩn, hoặc để agent tự tìm trong workspace khi việc khám phá là một phần nhiệm vụ.
- Giữ thay đổi dễ review; chia mục tiêu lớn thành các mốc kiểm thử độc lập được.
- Review mọi file bị thay đổi, không chỉ phần tóm tắt của agent.
- Tự chạy bước kiểm chứng cuối cùng khi kết quả ảnh hưởng đến hành vi production.

### Phân biệt các chế độ gần nhau {#distinguish-adjacent-modes}

| Chế độ | Sửa file? | Chạy tool? | Phù hợp nhất |
| --- | --- | --- | --- |
| Ask | Không | Không | Giải thích và khám phá |
| Plan | Không | Phân tích chỉ đọc | Yêu cầu, thiết kế và thứ tự thực hiện |
| Agent | Có | Có, theo cấu hình duyệt | Triển khai nhiều bước trên máy |

Bài tập GitHub Skills của module rất quan trọng vì agent mode được học qua việc giám sát: theo dõi kế hoạch, duyệt hẹp, kiểm tra kết quả trung gian và điều chỉnh khi giả định sai.

Hoàn thành [Building applications with GitHub Copilot agent mode](https://learn.microsoft.com/en-us/training/modules/github-copilot-agent-mode/).

## 2. Accelerate development with Copilot Cloud Agent {#2-accelerate-development-with-copilot-cloud-agent}

Quy trình giao issue/repository mà module mô tả hoạt động
bất đồng bộ trong một môi trường tạm thời chạy bằng GitHub Actions. Nó có thể
tìm hiểu repository, lập kế hoạch, thay đổi một nhánh, chạy test và linter, và
tạo hoặc cập nhật pull request trong khi lập trình viên làm việc khác.

!!! note "Đừng khái quát từ một môi trường thực thi"
    Nguồn kiểm tra ngày 22/11/2026: trải nghiệm cloud mới hơn của GitHub cũng
    hỗ trợ các phiên cloud sandbox và tính liên tục qua các client được hỗ trợ.
    Bảng và vòng đời dưới đây mô tả quy trình repository/PR chạy trên Actions,
    không phải mọi phiên cloud. Hãy kiểm tra cách thiết lập, lưu giữ, mạng
    và yêu cầu review của đúng môi trường trong
    [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github).

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/using-github-copilot/using-copilot-coding-agent-to-work-on-tasks/reviewing-a-pull-request-created-by-copilot"><img src="../../assets/images/copilot-cloud-agent-workflow-approval.png" alt="Khung merge của pull request do Copilot tạo với nút Approve and run workflows" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/using-github-copilot/using-copilot-coding-agent-to-work-on-tasks/reviewing-a-pull-request-created-by-copilot">GitHub Docs, review pull request do Copilot tạo</a>.</figcaption>
</figure>

### Agent mode trên máy và cloud agent {#local-agent-mode-versus-cloud-agent}

| Khía cạnh | Agent mode trong IDE | Quy trình repository/PR chạy trên Actions |
| --- | --- | --- |
| Môi trường | Workspace trên máy lập trình viên | Môi trường GitHub Actions tạm thời |
| Tương tác | Đồng bộ, được giám sát trực tiếp | Giao việc chạy nền bất đồng bộ |
| Kết quả | Chỉnh sửa trong working tree cục bộ | Nhánh, commit, log phiên và pull request (tùy chọn) |
| Phạm vi | File cục bộ và tool được cấu hình | Một repository GitHub và một nhánh mỗi phiên |
| Cộng tác | Quyết định có thể chỉ nằm trên máy đến khi commit | Tiến độ và sản phẩm hiển thị trên GitHub |

### Vòng đời giao việc và review {#assignment-and-review-lifecycle}

1. Chọn một issue có phạm vi rõ, tiêu chí chấp nhận rõ ràng và context repository.
2. Giao issue đó cho Copilot hoặc bắt đầu quy trình repository/PR phù hợp. Các điểm vào từ client khác có thể dùng môi trường phiên khác.
3. Theo dõi log phiên, kế hoạch, việc dùng tool, commit và kết quả test.
4. Điều hướng phiên hoặc nhắc `@copilot` trên pull request khi cần thay đổi.
5. Kiểm tra toàn bộ diff, tác động bảo mật, dependency, test được tạo và thay đổi workflow.
6. Duyệt tường minh các workflow Actions khi phù hợp; mặc định chúng không tự chạy vì có thể truy cập secret.
7. Lấy phê duyệt bắt buộc của con người. Phê duyệt của chính người khởi tạo trên pull request của Copilot không được tính vào số phê duyệt bắt buộc.

### Giới hạn và biện pháp bảo vệ {#limits-and-safeguards}

- Quy trình chạy trên Actions này thay đổi repository được chọn, làm việc trên một nhánh và mở tối đa một pull request.
- Giới hạn thực thi phụ thuộc vào môi trường; hãy chia nhiệm vụ lớn thành các phần nhỏ dễ review.
- Quy tắc nhánh không tương thích có thể chặn agent. Chỉ cấu hình bỏ qua (bypass) sau khi đã xem xét tác động quản trị.
- Custom instructions, máy chủ MCP, custom agent, hook, skill và memory có thể cải thiện context và tính chuyên biệt.
- Việc sử dụng tiêu tốn AI credit và có thể tiêu tốn phút GitHub Actions.

Hoàn thành [Accelerate development with GitHub Copilot Cloud Agent](https://learn.microsoft.com/en-us/training/modules/github-copilot-code-agent/) và bài tập mở rộng nhóm của nó.

## 3. Introduction to MCP Server {#3-introduction-to-mcp-server}

Model Context Protocol là chuẩn mở để cung cấp tool, resource và prompt cho các ứng dụng AI. Một máy chủ MCP mở rộng những gì Copilot có thể truy xuất hoặc thực hiện; đồng thời nó cũng mở rộng ranh giới bảo mật.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/customizing-copilot/extending-copilot-chat-with-mcp"><img src="../../assets/images/copilot-mcp-start-server.png" alt="Cấu hình máy chủ MCP trong Visual Studio Code với nút Start được tô sáng" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/customizing-copilot/extending-copilot-chat-with-mcp">GitHub Docs, mở rộng Copilot Chat bằng MCP</a>.</figcaption>
</figure>

### Các thành phần của MCP {#mcp-building-blocks}

| Thành phần | Mục đích |
| --- | --- |
| Host | Ứng dụng chạy Copilot, ví dụ Visual Studio Code |
| Client | Kết nối do host duy trì tới một máy chủ MCP |
| Server | Dịch vụ cung cấp một tập năng lực xác định |
| Tool | Hành động model có thể yêu cầu, ví dụ tìm kiếm trong issue tracker |
| Resource | Dữ liệu có thể thêm vào context, ví dụ nội dung repository |
| Prompt | Mẫu tương tác tái sử dụng do máy chủ cung cấp |

### Cấu hình và dùng MCP an toàn {#configure-and-use-mcp-safely}

1. Xác nhận chính sách **MCP servers in Copilot** của organization hoặc enterprise cho phép sử dụng. Mặc định chính sách này bị tắt với người dùng Business và Enterprise có quản trị.
2. Ưu tiên máy chủ đã được review từ GitHub MCP Registry, hoặc kiểm tra nhà phát hành, mã nguồn, quyền và giao thức truyền của máy chủ cấu hình thủ công.
3. Đặt cấu hình dùng chung cho repository trong `.vscode/mcp.json`; dùng user settings cho cấu hình cá nhân. Tránh định nghĩa cùng một máy chủ ở cả hai nơi.
4. Khởi động máy chủ và dùng **MCP: List Servers** để kiểm tra đã được phát hiện.
5. Trong Agent mode, mở bộ chọn tool và chỉ bật các tool cần cho nhiệm vụ.
6. Review từng hành động tool được yêu cầu, đặc biệt là ghi dữ liệu, chạy shell, gọi mạng và truy cập hệ thống nhạy cảm.

```json
{
  "servers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

Không bao giờ commit personal access token vào `mcp.json`. Dùng cơ chế xác thực và xử lý secret được hỗ trợ. Máy chủ MCP có thể trả về nội dung không đáng tin hoặc thực hiện hành động đặc quyền, vì vậy hãy áp dụng đặc quyền tối thiểu và phòng chống prompt injection.

Hoàn thành [Introduction to MCP Server](https://learn.microsoft.com/en-us/training/modules/mcp-server/).

## 4. Level up code reviews and pull requests {#4-level-up-code-reviews-and-pull-requests}

Copilot code review phân tích thay đổi và để lại comment kèm giải thích, và khi có thể thì kèm gợi ý sửa. Nó bổ sung cho review của con người nhưng không phê duyệt hay chặn pull request.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review"><img src="../../assets/images/copilot-code-review-request.png" alt="Copilot trong mục Reviewers của pull request với nút Request" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review">GitHub Docs, dùng Copilot code review</a>.</figcaption>
</figure>

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review"><img src="../../assets/images/copilot-code-review-comment.png" alt="Một comment code review do GitHub Copilot để lại trên pull request" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review">GitHub Docs, dùng Copilot code review</a>.</figcaption>
</figure>

### Quy trình review và giới hạn {#review-workflow-and-boundaries}

- Yêu cầu Copilot ở mục **Reviewers**, qua quy tắc review tự động, REST API hoặc `gh pr create --reviewer @copilot`.
- Copilot để lại review dạng **Comment**, không bao giờ **Approve** hay **Request changes**. Review của nó không được tính vào số phê duyệt bắt buộc và không chặn merge.
- Comment hỗ trợ reaction, trả lời, đánh dấu đã xử lý và gợi ý thay đổi. Copilot không thấy các câu trả lời cho comment review của nó.
- Sau một lần push mới, hãy yêu cầu review lại trừ khi đã cấu hình review tự động cho push mới.
- Lite review nhắm tới lỗi phổ biến một cách nhanh chóng; Balanced suy luận sâu hơn cho thay đổi phức tạp hoặc nhạy cảm về bảo mật và tốn nhiều tài nguyên hơn.
- **Fix with Copilot** có thể giao phản hồi được chọn cho Cloud Agent, tạo ra commit hoặc một pull request khác tùy quy trình được chọn.

### Tùy biến và đo lường {#customize-and-measure}

Dùng `.github/copilot-instructions.md` cho kỳ vọng review toàn repository, `AGENTS.md` cho context repository rộng hơn, và `.github/instructions/**/*.instructions.md` cho hướng dẫn theo đường dẫn. Review đọc chỉ dẫn từ nhánh head của pull request, nên có thể thử thay đổi chỉ dẫn trước khi merge.

Máy chủ MCP và agent skill có thể neo review vào context issue hay sự cố bên ngoài. Xem phần ghi nguồn và log phiên để biết tool nào đã đóng góp cho comment. Đo lường phát hiện hữu ích, tỷ lệ chấp nhận, độ trễ review, lỗi và mức dùng premium request thay vì chỉ đếm số comment.

Hoàn thành [Leveling up code reviews and pull requests with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/code-reviews-pull-requests-github-copilot/).

## 5. Use Copilot with JavaScript {#5-use-copilot-with-javascript}

Module JavaScript biến quy trình Copilot cốt lõi thành một bài cập nhật portfolio thực tế trong Visual Studio Code.

### Mẫu bài tập {#exercise-pattern}

1. Mở dự án có sẵn và hiểu cấu trúc HTML, CSS, JavaScript, build và test.
2. Cài đặt hoặc bật Copilot và xác thực bằng tài khoản có quyền sử dụng.
3. Dùng comment, tên hàm và code lân cận để tạo gợi ý JavaScript tập trung.
4. Dùng Chat để giải thích logic DOM lạ, đề xuất cập nhật và chỉ ra edge case.
5. Review hành vi trên trình duyệt, khả năng tiếp cận, xử lý input, lỗi và tương thích.
6. Chạy định dạng, lint, test và ứng dụng trước khi chấp nhận cập nhật.

Hành vi động của JavaScript khiến việc kiểm chứng lúc chạy đặc biệt quan trọng. Một gợi ý có thể đúng cú pháp nhưng dùng sai DOM selector, trả về kiểu không mong đợi, xử lý sai lỗi bất đồng bộ hoặc gây rủi ro injection.

Hoàn thành [Using GitHub Copilot with JavaScript](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-javascript/).

## 6. Use Copilot with Python {#6-use-copilot-with-python}

Module Python áp dụng cùng quy trình có kỷ luật cho một web API: thiết lập Copilot, hiểu ứng dụng, yêu cầu thay đổi có mục tiêu và kiểm chứng hành vi.

### Mẫu bài tập {#exercise-pattern_1}

1. Xem route, schema, dependency, test và thiết lập môi trường.
2. Yêu cầu Copilot giải thích luồng request trước khi thay đổi.
3. Nêu rõ framework, phiên bản Python, kiểu dữ liệu, kiểm tra dữ liệu và ràng buộc tương thích.
4. Tạo một phần triển khai nhỏ và test tương ứng.
5. Kiểm tra xử lý exception, kiểm tra input, tuần tự hóa, hành vi dependency và bảo mật.
6. Chạy test liên quan và ứng dụng; dùng traceback làm bằng chứng để tinh chỉnh.

Code Python có thể chạy thành công nhưng vẫn vi phạm giả định về kiểu hoặc quy ước framework. Ưu tiên mẫu sẵn có của dự án, dùng kiểm tra kiểu khi có, và đối chiếu API của dependency với tài liệu hiện hành.

Hoàn thành [Using GitHub Copilot with Python](https://learn.microsoft.com/en-us/training/modules/introduction-copilot-python/).

## Checklist hoàn thành Phần 2 {#part-2-completion-checklist}

- [ ] Tôi giám sát được toàn bộ vòng lặp agent trên máy và giải thích được từng yêu cầu cấp quyền.
- [ ] Tôi phân biệt được agent mode với Copilot Cloud Agent theo môi trường, cách tương tác và kết quả.
- [ ] Tôi giao, theo dõi, điều hướng và review kỹ được một nhiệm vụ của Cloud Agent.
- [ ] Tôi giải thích được tool, resource, prompt, phạm vi cấu hình và rủi ro bảo mật của MCP.
- [ ] Tôi yêu cầu và tùy biến được Copilot code review mà không coi nó là phê duyệt.
- [ ] Tôi áp dụng được vòng lặp context–tạo–review–test cho dự án JavaScript và Python.
- [ ] Tôi giải thích được kiểm soát nào là chỉ dẫn, kiểm soát nào là chính sách và kiểm soát nào là kiểm chứng của con người.
