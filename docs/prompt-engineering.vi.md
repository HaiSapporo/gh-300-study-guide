# Áp dụng prompt engineering và xây dựng context {#apply-prompt-engineering-and-context-crafting}

Một prompt hiệu quả nêu rõ kết quả mong muốn, context liên quan, ràng buộc và tiêu chí kiểm chứng. Prompt engineering là quá trình lặp: xem kết quả, xác định tín hiệu còn thiếu và tinh chỉnh có chủ đích.

<figure class="product-visual">
    <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide"><img src="../../assets/images/copilot-vscode-chat.png" alt="Nút Copilot Chat được tô sáng trên thanh tiêu đề Visual Studio Code" /></a>
    <figcaption>Nguồn ảnh: <a href="https://docs.github.com/en/copilot/how-tos/chat-with-copilot/chat-in-ide">GitHub Docs, Copilot Chat trong Visual Studio Code</a>.</figcaption>
</figure>

| Thành phần prompt | Mục đích ví dụ |
| --- | --- |
| Mục tiêu (Goal) | Nêu kết quả cụ thể cần tạo ra |
| Context | Chỉ ra file, API, người dùng hoặc quy tắc nghiệp vụ liên quan |
| Ràng buộc (Constraints) | Đặt ngôn ngữ, dependency, khả năng tương thích, bảo mật hoặc phạm vi |
| Ví dụ (Examples) | Minh họa mẫu hoặc dạng output mong đợi |
| Tiêu chí chấp nhận (Acceptance criteria) | Xác định test và điều kiện thành công quan sát được |

```mermaid
flowchart LR
    A[Mục tiêu] --> B[Context liên quan]
    B --> C[Ràng buộc]
    C --> D[Ví dụ]
    D --> E[Tiêu chí chấp nhận]
    E --> F[Tạo kết quả]
    F --> G[Đánh giá và tinh chỉnh]
    G --> B
```

## Các cách viết prompt {#prompting-approaches}

| Cách | Ý nghĩa | Dùng khi |
| --- | --- | --- |
| Zero-shot | Đưa chỉ dẫn, không có ví dụ | Nhiệm vụ và định dạng output quen thuộc, rõ ràng |
| One-shot | Kèm một ví dụ tiêu biểu | Một mẫu duy nhất đủ làm rõ phong cách hay cấu trúc |
| Few-shot | Kèm vài ví dụ | Nhiệm vụ cần một mẫu tinh tế hoặc lặp lại |
| Chia nhỏ từng bước | Chia mục tiêu lớn thành các nhiệm vụ kiểm chứng được | Phạm vi rộng hoặc cần phát hiện các phụ thuộc |

Nhiều context hơn không tự động tốt hơn. File không liên quan, lịch sử chat cũ và chỉ dẫn mâu thuẫn làm giảm tín hiệu. Hãy đính kèm nguồn chuẩn, chọn vùng code nhỏ nhất đủ dùng, và nói rõ nguồn nào được ưu tiên khi ràng buộc mâu thuẫn.

### Các kỹ thuật từ hướng dẫn chính thức {#techniques-from-the-official-guidance}

1. **Bắt đầu tổng quát, rồi đi vào chi tiết.** Giới thiệu bối cảnh trước khi liệt kê hành vi chi tiết, xử lý lỗi, khả năng tương thích và yêu cầu output.
2. **Đưa ví dụ.** Cung cấp input tiêu biểu, output mong đợi hoặc một mẫu triển khai sẵn có. Test có thể đóng vai trò ví dụ chạy được.
3. **Chia nhỏ công việc phức tạp.** Yêu cầu các hàm hoặc giai đoạn nhỏ, kiểm chứng độc lập được thay vì một kết quả lớn.
4. **Tránh tham chiếu mơ hồ.** Gọi đúng tên hàm, file, response, thư viện hay framework thay vì nói “cái này” hay “làm cho nó chạy”.
5. **Chỉ ra code liên quan.** Chọn code hoặc đính kèm file và symbol một cách tường minh; đóng file không liên quan khi client dùng các editor đang mở làm context.
6. **Thử nghiệm và lặp lại.** Giải thích kết quả sai ở đâu và bổ sung từng ràng buộc còn thiếu một lần.
7. **Giữ lịch sử phù hợp.** Mở thread mới cho nhiệm vụ mới và xóa các lượt cũ khi được hỗ trợ.

## Mẫu prompt thực tế {#practical-prompt-pattern}

```text
Goal: Add validation for the registration endpoint.
Context: Follow the patterns in the adjacent login handler and tests.
Constraints: Keep the public response schema unchanged; add no dependency.
Acceptance: Reject malformed email addresses and preserve existing tests.
Validation: Run the focused test suite and report failures.
```

*Dịch nghĩa: Mục tiêu — thêm kiểm tra dữ liệu cho endpoint đăng ký. Context — làm theo mẫu của handler đăng nhập và test bên cạnh. Ràng buộc — giữ nguyên schema response công khai, không thêm dependency. Chấp nhận — từ chối email sai định dạng và giữ các test hiện có. Kiểm chứng — chạy bộ test liên quan và báo cáo lỗi.*

Lịch sử chat trở thành context, không phải bộ nhớ được đảm bảo. Hãy sửa tường minh một tiền đề sai. Với nhiệm vụ mới không liên quan, hãy mở cuộc hội thoại tập trung để không mang theo giả định không phù hợp.

### Chẩn đoán một câu trả lời yếu {#diagnose-a-weak-response}

| Triệu chứng | Vấn đề prompt có thể có | Câu hỏi tiếp theo tốt hơn |
| --- | --- | --- |
| Sai framework | Dependency chỉ được ngầm định | “Dùng xUnit đã được tham chiếu trong `Project.Tests.csproj`; không thêm package.” |
| Bỏ sót edge case | Chỉ mô tả trường hợp thuận lợi | Liệt kê giá trị biên, input không hợp lệ và lỗi mong đợi. |
| Sửa lan rộng không liên quan | Chưa xác định phạm vi | Nêu file được phép sửa và những gì phải giữ nguyên. |
| Bịa API | Thiếu nguồn chuẩn | Đính kèm tài liệu API hiện hành hoặc định nghĩa interface. |
| Lặp lại giả định sai | Lịch sử cũ vẫn còn hiệu lực | Sửa tường minh hoặc mở thread mới tập trung. |

Tham khảo [prompt engineering for Copilot Chat](https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering) và [best practices for using GitHub Copilot](https://docs.github.com/en/copilot/get-started/best-practices).

## Tự kiểm tra {#readiness-check}

- Khi nào few-shot prompting mang lại giá trị?
- Vì sao đính kèm cả repository có thể làm giảm chất lượng câu trả lời?
- Tiêu chí chấp nhận nên mô tả điều gì?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Khi vài ví dụ làm rõ một mẫu hoặc định dạng output tinh tế tốt hơn so với chỉ dùng chỉ dẫn.
2. Context không liên quan cạnh tranh với tín hiệu quan trọng và tiêu tốn context window.
3. Các điều kiện quan sát được để kiểm chứng kết quả có đạt mục tiêu hay không.
</details>
