# Bản đồ bao phủ mục tiêu GH-300 {#gh-300-objective-coverage-map}

**Ngày công bố mục tiêu thi chính thức:** 7/8/2026. **Nguồn được kiểm tra:** 22/11/2026.

Dùng bản đồ này để tìm bằng chứng thành thạo, không chỉ là danh sách trang đã đọc.
[Hướng dẫn ôn tập chính thức](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300)
là nguồn có thẩm quyền; các chủ đề liên quan cũng có thể xuất hiện.
Mô tả mục tiêu dưới đây là diễn giải nguyên bản.

!!! note "Đếm các domain thực chất, không đếm nhãn bị lặp"
    Danh sách kỹ năng tóm tắt chính thức lặp lại nhãn features. Phần mục tiêu chi tiết mô tả sáu domain. Đừng phân bổ thêm một khối 25-30% thứ hai cho dòng bị lặp đó.

## Mức bao phủ và bằng chứng thực hành {#coverage-and-practical-evidence}

| Domain và trọng số chính thức | Kỹ năng cần chứng minh | Tài liệu ôn | Bằng chứng thực hành |
| --- | --- | --- | --- |
| Sử dụng có trách nhiệm: 15-20% | Nhận biết sự không chắc chắn, thiên lệch, phụ thuộc quá mức và tác hại tiềm ẩn | [AI có trách nhiệm](responsible-ai.md) | Giải thích M01-M07 mà không mở đáp án |
| Sử dụng có trách nhiệm | Chọn biện pháp giảm thiểu và trách nhiệm con người tương xứng với rủi ro | [Quy trình kiểm chứng](responsible-ai.md#validation-workflow) | [Lab 1](hands-on-labs.md#lab-1-context-and-responsible-output) và [Lab 3](hands-on-labs.md#lab-3-tests-that-detect-a-regression) |
| Tính năng: 25-30% | Thiết lập IDE; chọn completion, chat hay agent | [Tính năng](copilot-features.md) | Chọn bề mặt và lý giải quyền tool ở M08-M10 |
| Tính năng | Cài đặt/xác thực CLI; phiên tương tác và tác vụ programmatic | [CLI và quản trị](copilot-features.md#cli-and-administration) | [Lab 4](hands-on-labs.md#lab-4-cli-and-agent-control) |
| Tính năng | Tạo/review script và thay đổi file trong CLI | [Tính năng](copilot-features.md) | Cho thấy tool có phạm vi, diff đã review và kết quả test |
| Tính năng | Phân biệt edits/agents, session, ủy quyền và MCP | [Phần 2](learning-path-part-2.md) | [Lab 5](hands-on-labs.md#lab-5-mcp-and-delegated-work) |
| Tính năng | Phân biệt Spaces, Spark (cũ), tóm tắt PR, code review và chỉ dẫn | [Phân biệt năng lực](copilot-features.md#distinctions-worth-practicing) | Giải thích M11-M15 và M18, kể cả việc Spark ngừng cung cấp |
| Tính năng | Quản lý quyền dùng tính năng và chính sách code review trên các bề mặt | [Tính năng](copilot-features.md) | Giải thích khác biệt giữa chính sách và chỉ dẫn ở M16 |
| Tính năng | Điều tra hoạt động audit và quản lý seat qua REST | [Tính năng](copilot-features.md) | Ánh xạ người thực hiện/hành động/phạm vi; giải thích M17 |
| Dữ liệu/kiến trúc: 10-15% | Mô tả đầu vào prompt, chọn context, luồng và xử lý | [Dữ liệu và kiến trúc](data-architecture.md) | Vẽ lại vòng đời theo trí nhớ; M19-M21 |
| Dữ liệu/kiến trúc | Giải thích output xác suất, context hữu hạn và lỗi theo vòng đời | [Vòng đời](data-architecture.md#suggestion-lifecycle) | Chẩn đoán M22-M24 mà không giả định một chính sách lưu giữ chung |
| Prompt/context: 10-15% | Nêu rõ nhiệm vụ, context, ràng buộc và ví dụ | [Prompt engineering](prompt-engineering.md) | [Lab 2](hands-on-labs.md#lab-2-zero-shot-few-shot-and-reusable-prompts); M25-M27 |
| Prompt/context | Tinh chỉnh dựa trên bằng chứng và quản lý độ liên quan của lịch sử chat | [Chẩn đoán câu trả lời yếu](prompt-engineering.md#diagnose-a-weak-response) | Giải thích M28-M30 và so sánh hai lần thử prompt đã lưu |
| Năng suất: 10-15% | Sinh/refactor/viết tài liệu/hiện đại hóa mà không đổi hành vi dự định | [Năng suất](productivity.md) | Test cơ sở và một cải tiến có phạm vi; M31-M32 |
| Năng suất | Dùng dữ liệu tổng hợp; test edge case/assertion và ranh giới tích hợp | [Quy trình kiểm thử](productivity.md#testing-workflow) | [Lab 3](hands-on-labs.md#lab-3-tests-that-detect-a-regression); M33-M34 |
| Năng suất | Kiểm chứng gợi ý bảo mật/hiệu năng và đo tác động thực | [Năng suất](productivity.md) | Giải thích M35; đề xuất mốc cơ sở và chỉ số kết quả |
| Quyền riêng tư/bảo vệ: 10-15% | Áp dụng thiết lập exclusion/editor/quyền riêng tư ở đúng phạm vi | [Quyền riêng tư](privacy-safeguards.md) | [Lab 6](hands-on-labs.md#lab-6-privacy-and-policy-troubleshooting); M36-M37 |
| Quyền riêng tư/bảo vệ | Đánh giá tham chiếu code công khai, quyền sở hữu và giới hạn của biện pháp bảo vệ | [Quyền sở hữu và code công khai](privacy-safeguards.md#ownership-and-public-code) | M38-M39; giải thích vì sao thiếu license không có nghĩa là được phép |
| Quyền riêng tư/bảo vệ | Chẩn đoán vấn đề exclusion/gợi ý mà không lách biện pháp bảo vệ | [Xử lý sự cố](privacy-safeguards.md#troubleshooting-checklist) | M40 và một bản ghi xử lý sự cố đã ẩn thông tin nhạy cảm |

Mã câu hỏi tham chiếu tới [bài thi thử 40 câu](mock-exam.md).
[48 câu luyện tập](practice-questions.md) vẫn hữu ích cho
lần ôn đầu tiên và cho các lộ trình Microsoft Learn.

## Cần xem lại ngay trước khi thi {#what-to-refresh-immediately-before-the-exam}

| Lập luận ổn định | Chi tiết sản phẩm cần kiểm tra, đừng học thuộc mù quáng |
| --- | --- |
| Con người vẫn chịu trách nhiệm với thay đổi đã chấp nhận | Chế độ client, tên tính năng và trạng thái preview |
| Chỉ dẫn không phải ranh giới phân quyền | Quyền lợi theo gói, chính sách tổ chức và thanh toán |
| Test có ý nghĩa có thể bác bỏ một cách triển khai sai | Cờ CLI hiện hành và điều kiện cài đặt |
| Exclusion bổ sung cho kiểm soát truy cập | Bề mặt được hỗ trợ, giới hạn truy cập gián tiếp và thời gian lan truyền |
| Output của model cần được neo nguồn và kiểm chứng | Điều khoản dữ liệu cho đúng gói, model, tính năng và môi trường |

Trải nghiệm cloud mới và mức hỗ trợ exclusion khác với một số ảnh chụp màn hình
trong tài liệu đào tạo cũ. Đọc kỹ các điều kiện trong tình huống và tham khảo
[tài liệu content exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion) hiện hành.
Đừng tự bịa câu hỏi thi hoặc tìm cách lấy nội dung thi được ghi nhớ lại để giải quyết
khác biệt giữa các phiên bản sản phẩm.
