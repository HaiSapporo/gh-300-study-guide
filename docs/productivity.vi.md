# Nâng cao năng suất phát triển với GitHub Copilot {#improve-developer-productivity-with-github-copilot}

Copilot có giá trị nhất khi nó rút ngắn vòng phản hồi mà không gỡ bỏ các kiểm soát kỹ thuật. Hãy dùng nó để tăng tốc việc hiểu code, triển khai, kiểm thử, viết tài liệu và hiện đại hóa, rồi đo lường kết quả thực tế.

## Copilot trong toàn bộ SDLC {#copilot-across-the-sdlc}

Microsoft Learn ánh xạ các tình huống sử dụng Copilot theo vòng đời phát triển phần mềm. Copilot có thể hỗ trợ mọi giai đoạn, nhưng con người vẫn sở hữu yêu cầu, kiến trúc, phê duyệt, triển khai và vận hành.

| Giai đoạn SDLC | Hỗ trợ hiệu quả | Điểm kiểm soát của con người |
| --- | --- | --- |
| Yêu cầu | Phác thảo cấu trúc, chuyển user story, phác thảo API | Xác nhận ý định của stakeholder và tiêu chí chấp nhận |
| Thiết kế và phát triển | Tạo boilerplate, mẫu, chuyển đổi ngôn ngữ và refactor | Review kiến trúc, khả năng bảo trì và tính đúng đắn |
| Kiểm thử và chất lượng | Gợi ý test case, dữ liệu, assertion, bộ test và bản nháp pipeline | Kiểm tra độ bao phủ, tính độc lập và lỗi có ý nghĩa |
| Triển khai | Soạn nháp cấu hình, script và tài liệu | Bảo vệ thông tin xác thực và phê duyệt thay đổi môi trường |
| Bảo trì | Giải thích code cũ, điều tra lỗi, đề xuất cách sửa | Tái hiện lỗi và giữ nguyên hành vi được hỗ trợ |

Xem unit [AI in the Software Development Lifecycle](https://learn.microsoft.com/en-us/training/modules/developer-use-cases-for-ai-with-github-copilot/4-ai-software-development-lifecycle) trên Microsoft Learn để có thảo luận đầy đủ theo từng giai đoạn.

| Tình huống sử dụng | Context hữu ích | Kiểm chứng bắt buộc |
| --- | --- | --- |
| Sinh code | Interface, mẫu code lân cận, ràng buộc | Biên dịch, test, review |
| Refactor | Hành vi hiện có và mục tiêu tập trung | Characterization test và regression test |
| Tài liệu | API công khai và đối tượng đọc | Review kỹ thuật và kiểm tra link |
| Học tập | Lỗi, ví dụ tối giản, mức độ giải thích mong muốn | Đối chiếu tài liệu chính thức |
| Dữ liệu mẫu | Schema và các trường hợp biên | Loại bỏ dữ liệu nhạy cảm; kiểm tra tính thực tế |
| Hiện đại hóa code cũ | Test, mục tiêu tương thích, giới hạn chuyển đổi | Test tăng dần và kiểm tra hiệu năng |

## Quy trình kiểm thử {#testing-workflow}

```mermaid
flowchart TD
    A[Mô tả hành vi] --> B[Xác định trường hợp thường và biên]
    B --> C[Tạo các test ứng viên]
    C --> D[Review assertion và tính độc lập]
    D --> E[Chạy test]
    E --> F{Hiểu được lỗi?}
    F -- Không --> B
    F -- Có --> G[Commit test và code đã review]
```

Prompt test tốt nêu rõ ranh giới unit, framework, hành vi mong đợi, edge case và quy ước sẵn có. Test được tạo có thể lặp lại lỗi của phần triển khai, assert sai hành vi, lạm dụng mock, hoặc pass mà không chạy qua đường đi cần kiểm tra. Hãy xem từng assertion và khi cần thì cố ý tạo lỗi để chứng minh test phát hiện được.

### Quy trình tạo test theo Microsoft Learn {#microsoft-learn-test-generation-workflow}

| Nhu cầu | Điểm khởi đầu khuyến nghị |
| --- | --- |
| Khám phá các trường hợp mà không sửa gì | Ask mode, đính kèm đoạn code mục tiêu |
| Lập chiến lược kiểm thử rộng hơn | Plan mode trước khi thay đổi dự án |
| Cấu hình framework còn thiếu | `/setupTests` với Agent mode và review việc duyệt tool |
| Tạo test cho code đang mở | `/tests` kèm hướng dẫn về trường hợp thành công, thất bại và biên |
| Tạo test cho một khối code | Chọn khối đó và tham chiếu `#selection` |
| Theo quy ước của nhóm | File `*.instructions.md` theo đường dẫn cho các file test |

Agent mode có thể tạo hoặc cập nhật file test, chạy bộ test và lặp lại khi gặp lỗi rõ ràng. Hãy bắt đầu với chế độ duyệt mặc định để các lệnh và lời gọi tool luôn hiển thị. Review diff, chọn **Keep** hoặc **Undo**, sau đó tự build và chạy test độc lập. Các test được tạo vẫn có thể bỏ sót kịch bản quan trọng.

### Một prompt test tốt hơn {#a-stronger-test-prompt}

```text
Generate xUnit tests for CalculateDiscount in #selection.
Follow the Arrange-Act-Assert style used in the adjacent test class.
Cover zero, negative values, the threshold boundary, and overflow.
Do not change production code or add packages.
Run the focused test project and report any failure you cannot explain.
```

*Dịch nghĩa: Tạo test xUnit cho CalculateDiscount trong #selection, theo phong cách Arrange-Act-Assert của lớp test bên cạnh; bao phủ giá trị 0, số âm, biên ngưỡng và tràn số; không sửa code production hay thêm package; chạy project test liên quan và báo cáo lỗi nào không giải thích được.*

## Bảo mật và hiệu năng {#security-and-performance}

Hãy yêu cầu Copilot chỉ ra rủi ro, không phải chứng nhận an toàn. Các khía cạnh review hữu ích gồm kiểm tra input, phân quyền, injection, xử lý secret, sử dụng dependency, lộ thông tin lỗi, độ phức tạp thuật toán, cấp phát bộ nhớ, lời gọi mạng và truy cập database. Xác nhận phát hiện bằng công cụ bảo mật, profiling, tài liệu và review của con người.

## Đo lường tác động thực tế {#measure-actual-impact}

Tránh coi số lượng gợi ý hay số dòng được tạo là kết quả năng suất. Hãy so sánh lead time, thời gian review, lỗi lọt ra production, chất lượng test, khối lượng làm lại, mức hài lòng của lập trình viên và tỷ lệ hoàn thành nhiệm vụ so với một mốc cơ sở và giai đoạn thử nghiệm xác định. Viết nháp nhanh hơn có thể bị bù trừ bởi review hoặc sửa chữa chậm hơn, vì vậy hãy đo toàn bộ quy trình.

## Giảm chuyển đổi ngữ cảnh {#reduce-context-switching}

- Hỏi giải thích ngay tại vị trí code thay vì rời IDE.
- Tạo bản nháp đầu tiên cho code lặp lại, test hoặc tài liệu.
- Tóm tắt pull request trước khi review diff thực tế.
- Chuyển một thông báo lỗi thành các nguyên nhân có thể và các bước kiểm tra để phân biệt.
- Hiện đại hóa theo từng bước nhỏ giữ nguyên hành vi thay vì viết lại diện rộng.

Tham khảo [developer use cases for AI](https://learn.microsoft.com/en-us/training/modules/developer-use-cases-for-ai-with-github-copilot/) và [develop unit tests using GitHub Copilot tools](https://learn.microsoft.com/en-us/training/modules/develop-unit-tests-using-github-copilot-tools/).

## Tự kiểm tra {#readiness-check}

- Vì sao refactor nên bắt đầu bằng việc bao phủ hành vi?
- Điều gì khiến một test được tạo không đáng tin dù nó pass?
- Nên dùng các gợi ý bảo mật của Copilot như thế nào?

<details markdown="1">
<summary><b>Gợi ý đáp án</b></summary>

1. Characterization test phát hiện thay đổi hành vi ngoài ý muốn trong quá trình hiện đại hóa.
2. Nó có thể assert sai kết quả, sao chép logic triển khai, hoặc không bao giờ chạy qua đường đi mục tiêu.
3. Như các đầu mối cần review, phải được kiểm chứng bằng công cụ, tài liệu và phán đoán của con người.
</details>
