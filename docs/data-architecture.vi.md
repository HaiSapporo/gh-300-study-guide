# Hiểu dữ liệu và kiến trúc của GitHub Copilot {#understand-github-copilot-data-and-architecture}

Copilot gom các context được phép thành một prompt, gửi qua dịch vụ của GitHub, nhận output từ model, xử lý tiếp rồi hiển thị gợi ý. Việc lưu giữ dữ liệu và hành vi của model phụ thuộc vào gói, tính năng, thiết lập và điều khoản sản phẩm hiện hành.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide"><img src="../../assets/images/copilot-vscode-chat.png" alt="Nút Copilot Chat được tô sáng trên thanh tiêu đề Visual Studio Code" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide">GitHub Docs, Copilot Chat trong Visual Studio Code</a>.</figcaption>
</figure>

```mermaid
flowchart LR
    A[Yêu cầu của người dùng] --> B[Thu thập context được phép]
    B --> C[Xây dựng prompt]
    C --> D[Dịch vụ Copilot và bộ lọc]
    D --> E[Model được chọn]
    E --> F[Hậu xử lý]
    F --> G[Gợi ý]
    G --> H[Con người kiểm chứng]
```

*Sơ đồ khái niệm để ôn tập. Xem [GitHub Copilot Trust Center](https://copilot.github.trust.page/) để biết chi tiết xử lý dữ liệu hiện hành.*

## Đầu vào của prompt {#prompt-inputs}

| Đầu vào có thể có | Mục đích |
| --- | --- |
| Prompt của người dùng và code lân cận | Thể hiện nhiệm vụ và ý định trước mắt |
| Đoạn được chọn và file đang mở | Cung cấp context về cách triển khai và ngôn ngữ |
| Các file đang mở hoặc chỉ mục workspace | Bổ sung context dự án liên quan khi được hỗ trợ |
| Lịch sử chat | Mang theo các ràng buộc đã nêu trước đó |
| Chỉ dẫn và tham chiếu | Bổ sung quy ước hoặc nguồn tường minh |
| Kết quả tool | Neo agent vào kết quả test, tìm kiếm hoặc hệ thống bên ngoài |

Content exclusion có thể ngăn các đường dẫn được cấu hình cung cấp context cho những tính năng được hỗ trợ, nhưng mức hỗ trợ khác nhau. Exclusion không thay thế cho kiểm soát truy cập repository hay quản lý secret.

### Context được tổng hợp có chọn lọc, không sao chép mù quáng {#context-is-assembled-not-copied-blindly}

Client và dịch vụ có giới hạn context hữu hạn. Chúng chọn lọc, xếp hạng và đóng gói thông tin hữu ích thay vì gửi mọi file có sẵn. Editor đang mở, đoạn được chọn, tệp đính kèm tường minh, chỉ mục repository, chỉ dẫn, lịch sử chat và output của tool đều có thể ảnh hưởng tới prompt được tạo. Tập hợp chính xác thay đổi theo client, chế độ, model, quyền và tính năng.

Hãy xem các tham chiếu đi kèm câu trả lời khi client có hiển thị. Thiếu một tham chiếu có thể giải thích vì sao câu trả lời thiếu thông tin; một tham chiếu không liên quan có thể giải thích vì sao câu trả lời bị lệch hướng. Cải thiện độ bám nguồn bằng cách đính kèm file hoặc symbol chuẩn, đóng các file không liên quan và bắt đầu một cuộc hội thoại tập trung.

## Vòng đời của một gợi ý {#suggestion-lifecycle}

1. Client xác định context cho lần tương tác.
2. Client xây dựng prompt trong giới hạn của sản phẩm và model.
3. Dịch vụ áp dụng xử lý về chính sách và an toàn.
4. Model được chọn tạo output ứng viên.
5. Hậu xử lý lọc hoặc xếp hạng kết quả.
6. Client hiển thị output để chấp nhận, từ chối hoặc chỉnh sửa.
7. Lập trình viên kiểm chứng thay đổi cuối cùng.

| Giai đoạn | Lỗi thường gặp | Câu hỏi chẩn đoán |
| --- | --- | --- |
| Thu thập context | Bỏ sót phần triển khai liên quan | Câu trả lời có trích dẫn file hoặc symbol mong đợi không? |
| Xây dựng prompt | Ràng buộc mâu thuẫn hoặc bị pha loãng | Mục tiêu có rõ ràng và lịch sử chat còn liên quan không? |
| Sinh output | Output bịa ra API hoặc hành vi | Có thể xác nhận điều đó trong tài liệu hiện hành không? |
| Hậu xử lý | Gợi ý bị chặn hoặc có tham chiếu code công khai | Biện pháp bảo vệ hay chính sách nào đang áp dụng? |
| Hiển thị | Người dùng tưởng output đã được kiểm chứng | Kiểm tra chạy được nào có thể bác bỏ gợi ý? |

Mô hình ngôn ngữ lớn dự đoán output có khả năng cao nhất; chúng không đảm bảo sự thật và không tự biết các thông tin riêng tư chưa được cung cấp. Output có thể thay đổi theo cách diễn đạt, thứ tự context, model và các bản cập nhật sản phẩm. Chat dài có thể làm loãng context, vì vậy hãy nhắc lại ràng buộc quan trọng hoặc mở một phiên tập trung.

Xem [GitHub Copilot Trust Center](https://copilot.github.trust.page/) và [tài liệu Copilot](https://docs.github.com/en/copilot) để biết hành vi hiện hành.

## Tự kiểm tra {#readiness-check}

- Vì sao cùng một prompt có thể cho output khác nhau?
- Vì sao content exclusion không phải là hệ thống kiểm soát truy cập?
- Vì sao sơ đồ luồng này không phải là cam kết về lưu giữ dữ liệu?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Việc sinh output mang tính xác suất và thay đổi theo model, context, thiết lập và các bản cập nhật.
2. Nó kiểm soát context của Copilot ở các tính năng được hỗ trợ, không kiểm soát ai được đọc repository hay file.
3. Việc lưu giữ phụ thuộc vào điều khoản, gói, tính năng và thiết lập hiện hành.
</details>
