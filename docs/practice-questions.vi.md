# Câu hỏi luyện tập GH-300 {#gh-300-practice-questions}

!!! important "Quan trọng"
	Đây là câu hỏi ôn tập nguyên bản, không phải câu hỏi thi của Microsoft hay GitHub. Hãy dùng [hướng dẫn ôn tập GH-300 chính thức](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300) và bài đánh giá thực hành làm thẩm quyền cuối cùng.

Hãy trả lời trước khi mở phần giải thích, giải thích vì sao các phương án nhiễu sai, và xem lại tài liệu được liên kết cho các phần còn yếu.

**Ngân hàng 48 câu nền tảng** này bổ sung cho
[bài thi thử 40 câu có trọng số](mock-exam.md). Dùng
[kế hoạch ôn tập](exam-preparation.md) để ghi lại những chỗ chưa chắc, xem lại lỗi theo
domain, và hoàn thành [các bài thực hành](hands-on-labs.md) trước khi làm lại.

| Domain | Câu hỏi |
| --- | ---: |
| Sử dụng có trách nhiệm | 1-3 |
| Tính năng Copilot | 4-6 |
| Dữ liệu và kiến trúc | 7-9 |
| Prompt engineering | 10-12 |
| Năng suất phát triển | 13-15 |
| Quyền riêng tư và biện pháp bảo vệ | 16-18 |
| Lộ trình học Phần 1 | 19-36 |
| Lộ trình học Phần 2 | 37-48 |

## Sử dụng có trách nhiệm {#responsible-use}

### 1. Output trông hợp lý {#1-plausible-output}

Copilot tạo ra code biên dịch được. Lập trình viên nên làm gì tiếp theo?

- A. Merge luôn vì biên dịch được chứng tỏ code đúng.
- B. Review, kiểm thử và quét bảo mật đối chiếu với yêu cầu.
- C. Xóa toàn bộ test hiện có.
- D. Coi nó như tài liệu chính thức.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Biên dịch chỉ kiểm tra một phần tính đúng đắn. Review của con người, test và kiểm tra bảo mật phù hợp vẫn cần thiết.
</details>

### 2. Context nhạy cảm {#2-sensitive-context}

Một prompt debug sẽ chứa hồ sơ khách hàng. Hành động đầu tiên tốt nhất là gì?

- A. Đưa mọi hồ sơ vào để có thêm context.
- B. Giảm tối thiểu hoặc làm sạch dữ liệu và tuân thủ chính sách tổ chức.
- C. Đặt hồ sơ vào một comment trong code.
- D. Tắt test.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Tối thiểu hóa dữ liệu giảm rủi ro quyền riêng tư. Dữ liệu nhạy cảm phải được xử lý theo chính sách áp dụng.
</details>

### 3. Trách nhiệm giải trình {#3-accountability}

Ai chịu trách nhiệm cho một thay đổi production do Copilot tạo và đã được chấp nhận?

- A. Không ai cả, vì AI viết nó.
- B. Chỉ nhà cung cấp model.
- C. Những người và tổ chức phê duyệt và vận hành nó.
- D. Trình biên dịch.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**C.** Copilot hỗ trợ; nó không chuyển giao trách nhiệm kỹ thuật.
</details>

## Tính năng Copilot {#copilot-features}

### 4. Chọn bề mặt sử dụng {#4-choosing-a-surface}

Một nhiệm vụ cần chỉnh sửa phối hợp và chạy test trên nhiều file cục bộ. Bề mặt nào phù hợp nhất?

- A. Chỉ inline completion
- B. Agent mode
- C. Gắn sao cho repository
- D. GitHub Pages

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Agent mode được thiết kế cho công việc nhiều bước trên máy, có chỉnh sửa và dùng tool.
</details>

### 5. Giao việc {#5-delegated-task}

Một lập trình viên giao issue của repository cho Copilot coding agent. Kết quả thường được trả về như thế nào?

- A. Push thẳng lên nhánh mặc định mà không review
- B. Một pull request từ môi trường cô lập
- C. File đính kèm email
- D. Một stash cục bộ

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Coding agent làm việc độc lập và đề xuất thay đổi qua pull request để review.
</details>

### 6. Điều tra ở cấp tổ chức {#6-organization-investigation}

Quản trị viên cần điều tra hoạt động liên quan đến chính sách Copilot. Nên dùng gì?

- A. Sự kiện trong audit log
- B. Tiêu đề Markdown
- C. Git tag
- D. Topic của repository

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Audit log cung cấp bản ghi hoạt động quản trị; thiết lập organization và enterprise kiểm soát chính sách.
</details>

## Dữ liệu và kiến trúc {#data-and-architecture}

### 7. Nguồn context {#7-context-source}

Mục nào có thể trực tiếp cải thiện câu trả lời chat về một hàm đang được chọn?

- A. Đoạn được chọn và file liên quan
- B. Một repository lưu trữ không liên quan
- C. Số sao của repository
- D. Độ phân giải màn hình

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Code liên quan được chọn cho model context trực tiếp của yêu cầu.
</details>

### 8. Output thay đổi {#8-variable-output}

Vì sao cùng một prompt sau này lại có thể cho câu trả lời khác?

- A. Việc sinh của model mang tính xác suất, và context hoặc hành vi dịch vụ có thể thay đổi.
- B. Copilot luôn trả về một câu trả lời đã lưu.
- C. Git commit cấm output lặp lại.
- D. Markdown làm ngẫu nhiên hóa code.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Model, context, thiết lập và các bản cập nhật dịch vụ đều có thể ảnh hưởng đến việc sinh mang tính xác suất.
</details>

### 9. Ranh giới của exclusion {#9-exclusion-boundary}

Content exclusion được hỗ trợ chủ yếu ảnh hưởng đến điều gì?

- A. Nội dung được cấu hình có đi vào context của Copilot hay không
- B. Quyền đọc repository
- C. Chữ ký commit Git
- D. Quy tắc tường lửa mạng

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Exclusion kiểm soát context của Copilot ở các tính năng được hỗ trợ. Nó không phải hệ thống kiểm soát truy cập.
</details>

## Prompt engineering {#prompt-engineering}

### 10. Few-shot prompt {#10-few-shot-prompt}

Khi nào few-shot prompting đặc biệt hữu ích?

- A. Khi vài ví dụ làm rõ một mẫu output tinh tế
- B. Khi chưa xác định nhiệm vụ nào
- C. Khi thiếu quyền repository
- D. Khi xóa toàn bộ context

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Nhiều ví dụ có thể minh họa cấu trúc hoặc khác biệt mà lời mô tả khó truyền đạt hiệu quả.
</details>

### 11. Chất lượng context {#11-context-quality}

Một prompt chứa nhiều file không liên quan và các lượt chat cũ. Cải thiện tốt nhất là gì?

- A. Thêm văn bản không liên quan.
- B. Bắt đầu một cuộc tương tác tập trung chỉ với context và ràng buộc liên quan.
- C. Bỏ mục tiêu.
- D. Bỏ tiêu chí chấp nhận.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Context liên quan, không mâu thuẫn giúp tăng tín hiệu và giữ được context window.
</details>

### 12. Tiêu chí chấp nhận {#12-acceptance-criteria}

Tiêu chí chấp nhận nào hữu ích nhất?

- A. Làm cho nó tốt hơn.
- B. Từ chối input email sai định dạng và giữ nguyên schema response hiện có.
- C. Viết ít code.
- D. Dùng AI.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Nó nêu hành vi quan sát được và một ràng buộc tương thích có thể kiểm thử.
</details>

## Năng suất phát triển {#developer-productivity}

### 13. Refactor code cũ {#13-legacy-refactor}

Điều gì nên làm trước một đợt refactor rộng giữ nguyên hành vi?

- A. Xóa test hiện có.
- B. Thiết lập độ bao phủ bằng characterization test và regression test.
- C. Đổi mọi dependency cùng lúc.
- D. Bỏ qua review.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Bao phủ hành vi giúp phát hiện thay đổi ngoài ý muốn và hỗ trợ hiện đại hóa từng bước.
</details>

### 14. Test được tạo {#14-generated-test}

Một test được tạo pass ngay lập tức. Vì sao vẫn phải review các assertion của nó?

- A. Nó có thể assert theo lỗi của phần triển khai hoặc không bao giờ chạy qua đường đi mục tiêu.
- B. Test pass luôn không hợp lệ.
- C. Copilot không thể tạo cú pháp test.
- D. Assertion ảnh hưởng đến quyền repository.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Test pass chứng minh rất ít nếu nó kiểm tra sai hành vi hoặc không chạy tới code mục tiêu.
</details>

### 15. Gợi ý bảo mật {#15-security-suggestion}

Copilot chỉ ra một rủi ro injection có thể có. Phản ứng đúng là gì?

- A. Coi phát biểu đó là chứng nhận bảo mật hoàn chỉnh.
- B. Kiểm chứng bằng phân tích code, test, tài liệu và review của con người.
- C. Công khai input có lỗ hổng.
- D. Tắt xác thực.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Output của AI là đầu mối để điều tra, không phải bằng chứng lỗ hổng tồn tại hay đã được sửa.
</details>

## Quyền riêng tư và biện pháp bảo vệ {#privacy-and-safeguards}

### 16. Bảo vệ secret {#16-protecting-a-secret}

Một thông tin xác thực bị commit vào đường dẫn đã bị exclusion. Nhóm nên làm gì?

- A. Giả định exclusion đã bảo vệ nó.
- B. Gỡ bỏ và xoay vòng (rotate) thông tin xác thực, rồi dùng quản lý secret đúng cách.
- C. Đưa nó vào một prompt khác.
- D. Chuyển repository sang public.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Content exclusion không phải là bảo vệ secret hay kiểm soát truy cập repository.
</details>

### 17. Trùng với code công khai {#17-public-code-match}

Copilot đưa ra tham chiếu cho một gợi ý trùng với code công khai. Cần xem xét gì?

- A. Nguồn, repository, license và sự phù hợp với dự án
- B. Chỉ thụt lề
- C. Chỉ tên file
- D. Không cần gì; tham chiếu đảm bảo được phép dùng

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Tham chiếu hỗ trợ việc điều tra nhưng không thay thế review về license, bảo mật và chất lượng.
</details>

### 18. Xử lý sự cố exclusion {#18-exclusion-troubleshooting}

Một file bị exclusion có vẻ vẫn ảnh hưởng đến một tính năng. Điều gì cần xác nhận trước tiên?

- A. Tính năng cụ thể đó có hỗ trợ content exclusion hay không
- B. Repository có sao hay không
- C. Có bản release hay không
- D. Bảng Markdown có hiển thị đúng hay không

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Mức hỗ trợ khác nhau giữa các bề mặt Copilot; sau đó kiểm tra phạm vi, pattern, thời gian lan truyền, tài khoản và trạng thái client. Xem [content exclusion](https://docs.github.com/en/copilot/managing-copilot/configuring-and-auditing-content-exclusion).
</details>

## Ôn tập lộ trình Phần 1 {#learning-path-part-1-review}

### 19. Giảm thiểu theo AI có trách nhiệm {#19-responsible-ai-mitigation}

Một hàm được tạo pass test cho trường hợp thuận lợi nhưng xử lý điều kiện đủ tư cách tài chính. Bước tiếp theo có trách nhiệm nhất là gì?

- A. Triển khai vì test đã pass.
- B. Kiểm chứng edge case, tính công bằng, bảo mật và quy tắc nghiệp vụ với người review chịu trách nhiệm.
- C. Giấu việc đã dùng AI.
- D. Yêu cầu một hàm dài hơn.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Logic có tác động lớn cần bằng chứng về tính đúng, công bằng, bảo mật và yêu cầu nghiệp vụ. Một ví dụ pass là không đủ.
</details>

### 20. Minh bạch {#20-transparency}

Hành động nào hỗ trợ tốt nhất cho tính minh bạch khi nhóm dùng code được tạo?

- A. Đặt model làm chủ sở hữu code.
- B. Lưu lại context review và giải thích các giới hạn liên quan của AI cho stakeholder.
- C. Xóa kết quả test.
- D. Giả định người dùng hiểu model.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Minh bạch giúp sự tham gia, bằng chứng và giới hạn của AI dễ hiểu mà không chuyển trách nhiệm sang model.
</details>

### 21. Xử lý sự cố khi thiết lập Copilot {#21-copilot-setup-troubleshooting}

Copilot hoạt động với một thành viên tổ chức nhưng không với người khác trong cùng IDE. Cần kiểm tra gì trước?

- A. Kích thước màn hình
- B. Tài khoản đăng nhập, seat được gán, chính sách, trạng thái extension và kết nối mạng
- C. Số sao repository
- D. Độ dài commit message

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Khả năng dùng phụ thuộc vào danh tính, quyền sử dụng, chính sách, cấu hình client và kết nối.
</details>

### 22. Kích hoạt gợi ý inline {#22-inline-suggestion-trigger}

Context nào có khả năng tạo ra phần thân hàm inline hữu ích nhất?

- A. Tên hàm mô tả rõ, kiểu dữ liệu, code lân cận và một comment tập trung
- B. Một cuộc chat không liên quan từ hôm qua
- C. Một file trống chưa có chế độ ngôn ngữ
- D. Một topic của repository

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Cấu trúc code cục bộ và mô tả tường minh cho model completion ý định và ràng buộc liên quan.
</details>

### 23. Chia nhỏ prompt {#23-prompt-decomposition}

Yêu cầu “xây dựng toàn bộ hệ thống quản lý kho” cho output không nhất quán. Lập trình viên nên làm gì?

- A. Lặp lại y nguyên prompt mãi mãi.
- B. Chia mục tiêu thành các mốc kiến trúc, mô hình dữ liệu, API, UI và test kèm tiêu chí chấp nhận.
- C. Bỏ mọi ràng buộc.
- D. Thêm file không liên quan.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Nhiệm vụ nhỏ hơn, kiểm chứng độc lập được giảm sự mơ hồ và giúp phản hồi có thể hành động được.
</details>

### 24. Role prompting {#24-role-prompting}

Bảo Copilot đóng vai người review bảo mật mang lại điều gì?

- A. Nó cấp quyền bảo mật.
- B. Nó định hướng trọng tâm của câu trả lời nhưng không thực thi chính sách hay chứng minh tính an toàn.
- C. Nó thay thế quét code.
- D. Nó làm output trở nên tất định.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Vai trò chỉ là context của prompt. Phân quyền, thực thi và kiểm chứng đến từ các kiểm soát riêng biệt.
</details>

### 25. Thiết kế một Space {#25-designing-a-space}

Một nhóm tạo Copilot Space cho hỗ trợ trực sự cố (on-call). Bộ nguồn nào mạnh nhất?

- A. Mọi file tổ chức sở hữu
- B. Runbook hiện hành, kiến trúc dịch vụ, chính sách escalation và các sự cố đã xử lý gần đây
- C. Chỉ ghi chú cá nhân chưa review
- D. Chỉ dẫn trống và không có nguồn

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Nguồn tập trung, chuẩn và cập nhật hỗ trợ câu trả lời bám nguồn cho đúng mục đích của Space.
</details>

### 26. Quản trị Space {#26-space-governance}

Khi một runbook trong Space dùng chung trở nên lỗi thời thì nên làm gì?

- A. Giữ lại vì nhiều context luôn tốt hơn.
- B. Cập nhật hoặc gỡ bỏ, rồi thử lại các câu hỏi tiêu biểu.
- C. Nhân bản nó vài lần.
- D. Chuyển Space sang public.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Nguồn cũ làm giảm chất lượng bám nguồn. Context được tuyển chọn cần bảo trì và kiểm chứng.
</details>

### 27. Quy trình dùng tính năng nâng cao {#27-advanced-feature-workflow}

Trước khi yêu cầu Copilot cập nhật một web API lạ, lập trình viên nên làm gì?

- A. Yêu cầu nó viết lại mọi file.
- B. Xem quy ước dự án, dependency, test và luồng request.
- C. Xóa project test.
- D. Nâng cấp mọi package.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Hiểu hệ thống cục bộ giúp xác lập ràng buộc và phạm vi thay đổi an toàn nhỏ nhất.
</details>

### 28. Tinh chỉnh dựa trên bằng chứng {#28-refining-from-evidence}

Một thay đổi API do agent tạo bị fail một test cụ thể. Context tiếp theo tốt nhất là gì?

- A. Lỗi chính xác, hành vi mong đợi và phần triển khai liên quan
- B. “Cố gắng hơn”
- C. Một repository không liên quan
- D. Không có output lỗi

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Một lỗi cụ thể là bằng chứng giúp phân biệt lỗi triển khai với giả định sai.
</details>

### 29. Chọn môi trường {#29-choosing-an-environment}

Lập trình viên muốn một phiên terminal dạng hội thoại có thể xem lịch sử Git và tạo pull request. Công cụ nào phù hợp?

- A. Copilot CLI
- B. GitHub Pages
- C. Repository Insights
- D. Markdown preview

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Copilot CLI hỗ trợ các tác vụ dự án, Git và GitHub ngay trong terminal qua phiên tương tác.
</details>

### 30. Quyền trong terminal {#30-terminal-permissions}

Vì sao `--allow-all-tools` rủi ro trong tự động hóa với Copilot CLI?

- A. Nó tắt định dạng output.
- B. Nó cho phép chạy lệnh và thao tác file mà không cần duyệt từng lần.
- C. Nó chặn truy cập mạng.
- D. Nó đổi license của repository.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Tự động duyệt diện rộng có thể mở ra mọi quyền người dùng đang có; allowlist hẹp và sandbox giảm rủi ro.
</details>

### 31. Chính sách và chỉ dẫn {#31-policy-versus-instruction}

Mục nào thực thi việc thành viên tổ chức có được dùng một tính năng Copilot hay không?

- A. Một prompt file
- B. Chính sách organization hoặc enterprise
- C. Một comment trong code
- D. Một tiêu đề README

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Chỉ dẫn định hướng câu trả lời; chính sách quản trị kiểm soát việc bật tính năng.
</details>

### 32. Lan truyền exclusion {#32-exclusion-propagation}

Quản trị viên lưu một exclusion hợp lệ nhưng IDE đang mở vẫn đưa gợi ý. Bước kiểm tra hợp lý tiếp theo là gì?

- A. Tải lại client và tính đến thời gian lan truyền.
- B. Xóa repository ngay lập tức.
- C. Thêm secret vào prompt.
- D. Tắt quản lý mã nguồn.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Exclusion cần thời gian để lan truyền; các client được hỗ trợ có quy trình làm mới hoặc khởi động lại.
</details>

### 33. Đo năng suất {#33-measuring-productivity}

Chỉ số nào kiểm tra tốt nhất việc Copilot có cải thiện toàn bộ quy trình bàn giao hay không?

- A. Chỉ số dòng được tạo
- B. Lead time, công sức review, làm lại, lỗi và mức hài lòng của lập trình viên so với mốc cơ sở
- C. Chỉ số prompt
- D. Chỉ tỷ lệ chấp nhận gợi ý

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Đo từ đầu đến cuối phát hiện được việc viết nháp nhanh hơn có gây thêm chi phí review hay chất lượng về sau hay không.
</details>

### 34. Ranh giới trong SDLC {#34-sdlc-boundary}

Trong phân tích yêu cầu, vai trò phù hợp của Copilot là gì?

- A. Đưa ra quyết định cuối cùng thay stakeholder.
- B. Biến các user story đã xác nhận thành cấu trúc mẫu và API ứng viên.
- C. Phê duyệt triển khai production.
- D. Thay thế chuyên gia nghiệp vụ.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Copilot giúp tạo tài liệu nhanh hơn, còn stakeholder vẫn sở hữu ý định và tiêu chí chấp nhận.
</details>

### 35. Lập kế hoạch test {#35-planning-tests}

Một method có các giá trị biên phức tạp, nhưng nhóm chưa sẵn sàng thay đổi file. Nên bắt đầu với chế độ nào?

- A. Ask mode để liệt kê các trường hợp, rồi Plan hoặc Agent khi cần
- B. Autopilot với tool không giới hạn
- C. Inline completion trong file trống
- D. Triển khai lên cloud

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Ask mode hỗ trợ phân tích mà không thay đổi gì và có thể giúp xây dựng chiến lược test được review trước.
</details>

### 36. Chứng minh test được tạo {#36-proving-a-generated-test}

Cách tốt để chứng minh một regression test được tạo là có ý nghĩa là gì?

- A. Xác nhận nó chỉ pass sau khi sửa.
- B. Thấy nó fail với đúng lỗi mục tiêu và pass sau khi sửa.
- C. Đếm số dòng của nó.
- D. Xóa assertion của nó.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Bằng chứng fail-rồi-pass cho thấy test phát hiện được đúng hành vi nó tuyên bố bảo vệ.
</details>

## Ôn tập lộ trình Phần 2 {#learning-path-part-2-review}

### 37. Tiêu chí chấp nhận cho agent mode {#37-agent-mode-acceptance-criteria}

Prompt nào cho agent mode cơ sở tốt nhất để thay đổi nhiều file?

- A. “Cải thiện ứng dụng.”
- B. “Thêm phân trang cho endpoint orders, giữ nguyên schema response, thêm test biên và chạy project test API.”
- C. “Viết thật nhiều code.”
- D. “Tự quyết định theo ý bạn, không có ràng buộc.”

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Nó xác định phạm vi, ràng buộc tương thích, bằng chứng và lệnh kiểm chứng, đồng thời để agent tự khám phá chi tiết triển khai.
</details>

### 38. Giám sát agent mode {#38-agent-mode-oversight}

Một agent trong IDE xin quyền chạy script reset database trong khi chỉ đang sửa một nhãn UI. Lập trình viên nên làm gì?

- A. Duyệt vì agent cần mọi tool.
- B. Từ chối và hỏi vì sao cần hành động phá hủy không liên quan này.
- C. Tắt quản lý mã nguồn.
- D. Đưa thông tin đăng nhập production cho agent.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Việc duyệt tool là một ranh giới bảo mật. Lệnh này không tương xứng với mục tiêu đã nêu và cần được chất vấn.
</details>

### 39. Ủy quyền lên cloud {#39-cloud-delegation}

Lập trình viên muốn giao một issue backlog có phạm vi rõ và review pull request sau. Tính năng nào được thiết kế cho việc này?

- A. Inline suggestions
- B. Copilot Cloud Agent
- C. Markdown preview
- D. Ask mode

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Cloud Agent làm việc bất đồng bộ trong môi trường do GitHub host và có thể tạo nhánh, commit và pull request.
</details>

### 40. Workflow do agent tạo {#40-agent-created-workflow}

Vì sao một workflow được Cloud Agent thêm vào lại hiển thị nút **Approve and run workflows**?

- A. Markdown không thể tự hiển thị.
- B. Workflow từ pull request do agent tạo bị giữ lại theo mặc định để người review kiểm tra tự động hóa có thể mang đặc quyền.
- C. Copilot không viết được YAML.
- D. Pull request không có nhánh.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Code workflow có thể truy cập thông tin xác thực hoặc thực hiện hành động nhạy cảm, nên sự phê duyệt có chủ đích của con người là biện pháp bảo vệ quan trọng.
</details>

### 41. Chọn tool MCP {#41-mcp-tool-selection}

Một máy chủ MCP cung cấp 40 tool, nhưng nhiệm vụ chỉ cần quyền đọc cho hai truy vấn issue. Cấu hình an toàn nhất là gì?

- A. Bật vĩnh viễn mọi tool.
- B. Chỉ bật hai tool đọc cần cho nhiệm vụ.
- C. Lưu token quản trị viên trong repository.
- D. Tắt xác nhận tool trên toàn cục.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Đặc quyền tối thiểu giới hạn cả hành động vô tình lẫn tác động của context độc hại hay gây hiểu lầm.
</details>

### 42. Phạm vi cấu hình MCP {#42-mcp-configuration-scope}

Nhóm nên đặt cấu hình MCP đã review, đi kèm một repository trong Visual Studio Code ở đâu?

- A. `.vscode/mcp.json`
- B. Một comment issue công khai chứa thông tin đăng nhập
- C. File nhị phân ứng dụng đã biên dịch
- D. Một commit message

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Cấu hình MCP cấp repository nằm trong `.vscode/mcp.json`; secret vẫn cần cơ chế xác thực an toàn được hỗ trợ.
</details>

### 43. Trạng thái review của Copilot {#43-copilot-review-status}

Copilot không tìm thấy vấn đề nào trong một pull request yêu cầu review bắt buộc. Nó gửi review ở trạng thái nào?

- A. Approve
- B. Request changes
- C. Comment
- D. Merge

<details markdown="1"><summary>Đáp án và giải thích</summary>

**C.** Copilot luôn để lại review dạng Comment, không đáp ứng yêu cầu phê duyệt bắt buộc của con người và không chặn merge.
</details>

### 44. Review lại sau khi thay đổi {#44-re-review-after-changes}

Tác giả push một bản sửa lớn sau khi Copilot đã review pull request. Review tự động cho push mới đang tắt. Cần làm gì?

- A. Không cần gì; review cũ bao phủ cả commit sau này.
- B. Yêu cầu Copilot review lại một cách tường minh.
- C. Đóng repository.
- D. Xóa mọi comment trước đó.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Một lần review chỉ áp dụng cho thay đổi đã được xem. Khi không bật review tự động cho push mới, cần yêu cầu lại.
</details>

### 45. Kiểm chứng JavaScript {#45-javascript-validation}

Copilot tạo một handler click biên dịch được nhưng không bao giờ chạy trên trình duyệt. Kiểm tra nào hữu ích nhất trước tiên?

- A. Kiểm tra DOM selector, việc nạp script, gắn sự kiện và console của trình duyệt.
- B. Thêm Markdown.
- C. Đổi tên repository.
- D. Tăng độ dài prompt mà không có bằng chứng.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Hành vi DOM lúc chạy phụ thuộc cấu trúc trang và thứ tự nạp, điều mà việc đúng cú pháp tĩnh không chứng minh được.
</details>

### 46. Bảo mật JavaScript {#46-javascript-security}

Một tính năng portfolio được tạo chèn văn bản người dùng bằng `innerHTML`. Lập trình viên nên xem xét gì?

- A. Rủi ro cross-site scripting và các API chèn văn bản hoặc làm sạch an toàn hơn
- B. Chủ đề màu của repository
- C. Số commit
- D. Độ dài phần mở rộng file

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Chèn HTML không đáng tin có thể tạo lỗ hổng injection dù tính năng có vẻ hoạt động.
</details>

### 47. Kiểm chứng API Python {#47-python-api-validation}

Một endpoint Python được tạo trả đúng dữ liệu cho một request. Bằng chứng nào vẫn quan trọng?

- A. Test input không hợp lệ, mã trạng thái, tuần tự hóa schema, xử lý exception và hành vi dependency
- B. Số dòng trống
- C. Số sao repository
- D. Chỉ số token của prompt

<details markdown="1"><summary>Đáp án và giải thích</summary>

**A.** Một request thành công không xác lập được hợp đồng API qua các trường hợp lỗi, biên và hành vi framework.
</details>

### 48. Quy ước dự án Python {#48-python-project-conventions}

Copilot gợi ý một thư viện xung đột với dependency và mẫu async của dự án. Phản ứng tốt nhất là gì?

- A. Chấp nhận vì code được tạo đương nhiên là mới nhất.
- B. Giới hạn prompt theo stack hiện có và kiểm tra API của dependency trong tài liệu hiện hành.
- C. Xóa lock file.
- D. Bỏ qua test.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**B.** Quy ước của repository và tài liệu dependency chính thức là bằng chứng mạnh hơn một gợi ý không bị ràng buộc.
</details>

## Tiếp tục ôn tập {#continue-preparing}

Khi bạn giải thích được mọi đáp án và loại được từng phương án nhiễu, hãy dùng [bài đánh giá thực hành GitHub Copilot](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/practice/assessment?assessment-type=practice) chính thức để kiểm tra mức sẵn sàng.
