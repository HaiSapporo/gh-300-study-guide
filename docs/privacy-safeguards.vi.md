# Cấu hình quyền riêng tư, content exclusion và các biện pháp bảo vệ {#configure-privacy-content-exclusions-and-safeguards}

Tách biệt ba mối quan tâm: kiểm soát truy cập quyết định ai được đọc nội dung, content exclusion giới hạn context của Copilot ở các tính năng được hỗ trợ, và các biện pháp bảo vệ (safeguards) lọc hoặc gắn cờ một số gợi ý. Chúng bổ sung cho nhau chứ không thay thế nhau.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions"><img src="../../assets/images/copilot-code-reference.png" alt="Câu trả lời của Copilot Chat hiển thị link tới tham chiếu code công khai" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions">GitHub Docs, tìm code công khai trùng với gợi ý của Copilot</a>.</figcaption>
</figure>

| Kiểm soát | Mục đích | Hạn chế quan trọng |
| --- | --- | --- |
| Quyền repository | Giới hạn truy cập của người và ứng dụng | Tự nó không cấu hình hành vi của model |
| Content exclusion | Giữ các đường dẫn được cấu hình ngoài context của Copilot | Mức hỗ trợ khác nhau theo tính năng; không phải quản lý secret |
| Chính sách code công khai trùng khớp | Cho phép hoặc chặn gợi ý trùng với code công khai | Bộ lọc không phải là review pháp lý hay bảo mật |
| Thiết lập editor | Cấu hình hành vi của client | Có thể bị giới hạn bởi chính sách tổ chức |
| Chính sách tổ chức | Quản lý việc bật tính năng và các biện pháp bảo vệ | Không thay thế được việc kiểm chứng output |

## Content exclusion {#content-exclusion}

Quản trị viên có thể cấu hình exclusion ở phạm vi repository hoặc organization được hỗ trợ. Dùng pattern đường dẫn cẩn thận, chờ thiết lập được lan truyền, và kiểm tra từ client được hỗ trợ của một người dùng bị ảnh hưởng.

```yaml
# Ví dụ cấp repository
- "/src/legacy/kernel.rs"
- "secrets.json"
- "secret*"
- "*.cfg"
- "/scripts/**"
```

Pattern dùng kiểu so khớp `fnmatch` và không phân biệt hoa thường. Thiết lập repository liệt kê các đường dẫn; thiết lập organization và enterprise ánh xạ tham chiếu repository với danh sách đường dẫn, và có thể dùng `"*"` cho các file nằm ngoài Git repository. Exclusion cấp enterprise áp dụng cho mọi người dùng Copilot trong enterprise, còn exclusion cấp organization áp dụng cho người dùng có seat do organization đó cấp.

!!! warning "Hạn chế quan trọng"
    Tại thời điểm kiểm tra ngày 22/11/2026, GitHub ghi nhận content exclusion được hỗ trợ cho Copilot CLI, chat/agent trong các IDE được hỗ trợ, Copilot trên cloud và code review ở các gói áp dụng. Các ghi chú cũ nói rằng CLI và agent trong IDE không bao giờ hỗ trợ exclusion đã lỗi thời. Hãy xem [bảng hỗ trợ content exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion) và [các bề mặt áp dụng chính sách](https://docs.github.com/en/copilot/reference/supported-surfaces-for-policies) hiện hành cho đúng client và gói của bạn.

Content exclusion là một hàng rào hướng dẫn (guardrail), không phải ranh giới bảo mật của filesystem. Các tool
của Copilot chặn đường dẫn bị loại trừ và kiểm tra đường dẫn nhận diện được trong lệnh, nhưng truy cập gián tiếp
có thể không bị phát hiện. Máy chủ/client MCP của bên thứ ba không được đảm bảo
tuân thủ exclusion, và thông tin ngữ nghĩa do IDE cung cấp vẫn có thể ảnh hưởng tới câu trả lời.
GitHub cũng ghi nhận các hạn chế với symlink và filesystem từ xa.
Đừng thử các giới hạn này với file bí mật thật hoặc tìm cách lách
một exclusion. Hãy dùng quyền của hệ điều hành, phạm vi tool được duyệt và quản lý secret
cho các giới hạn truy cập thực sự.

```mermaid
flowchart TD
    A[Gợi ý dùng context không mong muốn] --> B[Xác nhận tính năng hỗ trợ exclusion]
    B --> C[Kiểm tra phạm vi chính sách và pattern đường dẫn]
    C --> D[Kiểm tra áp dụng cho user, repository và organization]
    D --> E[Làm mới client và chờ lan truyền]
    E --> F[Kiểm tra với trường hợp tối giản tái hiện được]
    F --> G[Xem audit và tài liệu hỗ trợ]
```

Đừng commit secret rồi trông vào exclusion để che giấu. Hãy gỡ thông tin xác thực bị lộ, xoay vòng (rotate) chúng, dọn lịch sử khi phù hợp, và dùng secret manager cùng quyền repository.

Thay đổi có thể mất tới 30 phút để đến được IDE đã nạp thiết lập trước đó. Trong Visual Studio Code, lệnh **Developer: Reload Window** sẽ làm mới thiết lập; các client khác có cách làm mới riêng được ghi trong tài liệu. Hãy thử một file bình thường trước để xác nhận gợi ý hoạt động, rồi lặp lại trong file bị loại trừ. Với Chat, chỉ đính kèm file bị loại trừ và yêu cầu Copilot giải thích nó; nếu exclusion hoạt động, file đó sẽ không xuất hiện trong phần tham chiếu.

## Quyền sở hữu và code công khai {#ownership-and-public-code}

Điều khoản và tài liệu hiện hành của GitHub quy định quyền sở hữu và việc sử dụng dữ liệu. Tổ chức vẫn chịu trách nhiệm quyết định output được tạo có phù hợp hay không. Khi có tham chiếu code trùng khớp, hãy xem nguồn, repository và license trước khi dùng gợi ý. Chặn trùng khớp có thể giảm một loại rủi ro nhưng không chứng minh được tính nguyên bản hay sự phù hợp.

Nếu cho phép gợi ý trùng với code công khai, Copilot có thể hiển thị tham chiếu kèm URL repository trùng khớp và license phát hiện được, hoặc `NOASSERTION`/`unknown` khi không xác định được license. Trong Visual Studio Code, các gợi ý inline trùng khớp đã chấp nhận xuất hiện trong **GitHub Copilot Log (Code References)**. Chat hiển thị link tham chiếu code công khai hoặc **View matches**, tùy client. Không có license là lý do để điều tra thêm, không phải sự cho phép dùng code.

## Kiểm tra thay đổi exclusion {#audit-exclusion-changes}

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes"><img src="../../assets/images/copilot-content-exclusion-history.png" alt="Thiết lập content exclusion hiển thị ai sửa cấu hình gần nhất và vào lúc nào" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes">GitHub Docs, xem lại thay đổi content exclusion</a>.</figcaption>
</figure>

Thiết lập repository và organization hiển thị ai đã thay đổi exclusion gần nhất và vào lúc nào. Bấm vào mốc thời gian đó sẽ mở các mục audit log cho sự kiện `copilot.content_exclusion_changed`. Mở rộng một mục để xem giá trị `excluded_paths` sau thay đổi và xác định phạm vi cũng như người thực hiện.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes"><img src="../../assets/images/copilot-audit-log.png" alt="Chi tiết audit log GitHub cho một thay đổi content exclusion của Copilot" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/review-changes">GitHub Docs, xem lại thay đổi content exclusion</a>.</figcaption>
</figure>

## Danh sách kiểm tra khi xử lý sự cố {#troubleshooting-checklist}

1. Xác nhận tài khoản đăng nhập, seat được gán, gói và phạm vi chính sách.
2. Kiểm tra editor, extension và tính năng có hỗ trợ kiểm soát mong đợi không.
3. Kiểm tra cú pháp exclusion và đường dẫn file có khớp không.
4. Phân biệt việc lan truyền chậm với lỗi cấu hình.
5. Tái hiện với context tối giản và thu thập thông tin audit liên quan.
6. Tham khảo tài liệu hiện hành vì mức hỗ trợ khác nhau giữa các bề mặt Copilot.

Tham khảo [configuring and auditing content exclusion](https://docs.github.com/en/copilot/managing-copilot/configuring-and-auditing-content-exclusion) và [finding public code that matches Copilot suggestions](https://docs.github.com/en/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions).

## Tự kiểm tra {#readiness-check}

- Vì sao không bao giờ nên bảo vệ secret chỉ bằng content exclusion?
- Cần kiểm tra gì khi xuất hiện tham chiếu code trùng khớp?
- Điều đầu tiên cần phân biệt khi xử lý sự cố exclusion là gì?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Exclusion không phải kiểm soát truy cập hay nơi lưu secret, và mức hỗ trợ khác nhau theo tính năng.
2. Xem nguồn, repository, license và sự phù hợp với dự án.
3. Xác nhận tính năng Copilot cụ thể đó có hỗ trợ content exclusion hay không.
</details>
