# Sử dụng GitHub Copilot có trách nhiệm {#use-github-copilot-responsibly}

Đầu ra của AI tạo sinh mang tính xác suất, không phải là nguồn có thẩm quyền. Hãy coi Copilot là một trợ lý mà mọi gợi ý đều cần con người hiểu, xem xét, kiểm thử và chịu trách nhiệm.

| Rủi ro hoặc hạn chế | Ví dụ | Cách giảm thiểu |
| --- | --- | --- |
| Thiếu chính xác | Code trông hợp lý nhưng gọi một API không tồn tại | Đối chiếu tài liệu, biên dịch và kiểm thử |
| Thiên lệch hoặc thiếu công bằng | Đầu ra phản ánh định kiến trong dữ liệu huấn luyện | Rà soát các giả định và tác động lên người dùng |
| Điểm yếu bảo mật | Code được tạo xử lý input không an toàn | Review bảo mật và quét bảo mật |
| Rò rỉ quyền riêng tư | Prompt chứa dữ liệu nhạy cảm | Giảm tối thiểu context và tuân thủ chính sách |
| Phụ thuộc quá mức | Chấp nhận đầu ra mà không hiểu nó | Bắt buộc có người review và chịu trách nhiệm |
| Giống code công khai | Gợi ý giống với code công khai | Dùng các thiết lập về code trùng khớp và kiểm tra tham chiếu |

```mermaid
flowchart LR
    A[Xác định nhiệm vụ] --> B[Cung cấp context tối thiểu]
    B --> C[Tạo gợi ý]
    C --> D[Review và hiểu]
    D --> E[Kiểm thử và quét]
    E --> F{Đáp ứng yêu cầu?}
    F -- Không --> A
    F -- Có --> G[Chấp nhận có trách nhiệm]
```

## Các nguyên tắc AI có trách nhiệm {#responsible-ai-principles}

| Nguyên tắc | Câu hỏi cần đặt ra |
| --- | --- |
| Công bằng (Fairness) | Kết quả có hoạt động công bằng với mọi nhóm bị ảnh hưởng không? |
| Độ tin cậy và an toàn (Reliability and safety) | Đã kiểm thử với input dự kiến và bất thường chưa? |
| Quyền riêng tư và bảo mật (Privacy and security) | Thông tin nhạy cảm có được bảo vệ không? |
| Tính bao trùm (Inclusiveness) | Người có năng lực và hoàn cảnh khác nhau có dùng được không? |
| Minh bạch (Transparency) | Sự tham gia của AI và mức độ không chắc chắn có dễ hiểu không? |
| Trách nhiệm giải trình (Accountability) | Có một người chịu trách nhiệm cho tác động cuối cùng không? |

Copilot không xóa bỏ trách nhiệm về tính đúng đắn, giấy phép (license), bảo mật, khả năng tiếp cận hay tuân thủ chính sách. Quyết định có tác động lớn cần kiểm soát chặt chẽ hơn so với việc soạn nháp rủi ro thấp.

## Mức giám sát tương xứng với rủi ro {#match-oversight-to-risk}

| Tình huống | Dấu hiệu rủi ro | Cách xử lý phù hợp |
| --- | --- | --- |
| Soạn một comment nội bộ | Tác động thấp, dễ hoàn tác | Đọc lại để kiểm tra độ chính xác và rõ ràng |
| Tạo handler xác thực | Ranh giới bảo mật | Lập threat model, kiểm thử, quét và bắt buộc peer review |
| Gợi ý quyết định tuyển dụng | Tác động lớn đến con người | Không giao quyết định cho AI; áp dụng kiểm soát công bằng và quản trị chính thức |
| Hiện đại hóa phép tính thanh toán | Rủi ro tài chính và hồi quy | Giữ nguyên hành vi bằng characterization test và sự phê duyệt của người phụ trách nghiệp vụ |
| Tạo code giống code bên thứ ba | Không chắc chắn về sở hữu trí tuệ | Kiểm tra code reference, nguồn và license trước khi dùng |

Vận hành có trách nhiệm bao gồm cả việc quyết định khi nào *không* dùng đầu ra được tạo. Đừng dùng Copilot làm thẩm quyền cuối cùng cho các quyết định pháp lý, y tế, tuyển dụng, tài chính, bảo mật hoặc có tác động lớn khác. Không đưa dữ liệu nhạy cảm vào prompt trừ khi việc sử dụng đã được phê duyệt rõ ràng và được bảo vệ bởi điều khoản dịch vụ cùng các kiểm soát của tổ chức.

## Quy trình kiểm chứng {#validation-workflow}

1. Đọc toàn bộ gợi ý và giải thích được nó làm gì.
2. Đối chiếu API, dependency và các giả định với nguồn chính thức.
3. Chạy định dạng, biên dịch, kiểm thử và kiểm tra bảo mật.
4. Rà soát edge case, xử lý lỗi, khả năng tiếp cận, quyền riêng tư và hiệu năng.
5. Dùng quy trình peer review và phê duyệt thông thường trước khi phát hành.

### Kiểm tra tự động chứng minh được gì và không chứng minh được gì {#what-automated-checks-can-and-cannot-prove}

- Trình biên dịch chứng minh code tuân theo quy tắc ngôn ngữ, không chứng minh yêu cầu là đúng.
- Unit test xác nhận một số ví dụ được chọn, không phải mọi hành vi có thể xảy ra.
- Quét bảo mật nhận diện được các mẫu đã biết, không đảm bảo không còn lỗ hổng.
- Bộ lọc code công khai phát hiện được một số trường hợp trùng khớp, không xác lập quyền sở hữu hay tính phù hợp.
- Review của con người bổ sung phán đoán nghiệp vụ, nhưng cần được hỗ trợ bằng bằng chứng lặp lại được.

Tham khảo [Responsible AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/) và [responsible use of code completion](https://docs.github.com/en/copilot/responsible-use/copilot-code-completion).

## Tự kiểm tra {#readiness-check}

- Vì sao đầu ra đúng cú pháp vẫn có thể không an toàn?
- Nguyên tắc nào áp dụng khi prompt chứa dữ liệu cá nhân?
- Ai vẫn chịu trách nhiệm sau khi chấp nhận một gợi ý?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Code hợp lệ vẫn có thể chứa logic không an toàn, giả định sai, thiên lệch, vấn đề license hoặc bỏ sót edge case.
2. Quyền riêng tư và bảo mật; giảm tối thiểu context nhạy cảm và tuân thủ chính sách.
3. Con người và tổ chức sử dụng đầu ra vẫn chịu trách nhiệm.
</details>
