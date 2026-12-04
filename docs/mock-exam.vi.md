# Bài thi thử GH-300 có trọng số {#weighted-gh-300-mock-exam}

!!! important "Bài luyện tập nguyên bản, không phải nội dung thi thật"
    40 câu hỏi này được viết riêng cho bộ tài liệu. Chúng không phải câu hỏi của Microsoft/GitHub, không phải “dump” và không dự đoán điểm của bạn. Phân bổ theo sáu domain khớp với khoảng trọng số đã công bố, nhưng độ khó và cách chấm không được hiệu chỉnh theo kỳ thi thật.

Trả lời mà không xem ghi chú hay mở phần giải thích. Ghi lại mức tự tin và đánh dấu
các câu đoán. Giới hạn **luyện tập** gợi ý là 60 phút, không phải thời lượng
của kỳ thi thật. Xem [thông tin kỳ thi chính thức](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/) hiện hành.

## Bảng điểm {#scorecard}

| Domain | Câu hỏi | Số câu | Tỷ lệ luyện tập | Số câu đúng của tôi |
| --- | --- | ---: | ---: | --- |
| Sử dụng có trách nhiệm | M01-M07 | 7 | 17.5% | ___ / 7 |
| Tính năng | M08-M18 | 11 | 27.5% | ___ / 11 |
| Dữ liệu/kiến trúc | M19-M24 | 6 | 15% | ___ / 6 |
| Prompt/context | M25-M30 | 6 | 15% | ___ / 6 |
| Năng suất | M31-M35 | 5 | 12.5% | ___ / 5 |
| Quyền riêng tư/bảo vệ | M36-M40 | 5 | 12.5% | ___ / 5 |
| Tổng | M01-M40 | 40 | 100% | ___ / 40 |

Trừ khi có ghi chú khác, chỉ chọn **một** đáp án. Với câu **Chọn hai**,
chỉ được một điểm luyện tập khi chọn đúng cả hai phương án đúng và không chọn thừa.
Bộ tài liệu này không chấm điểm từng phần; cách chấm của kỳ thi thật có thể khác.
Tỷ lệ phần trăm đơn giản của bạn không phải điểm quy đổi của kỳ thi hay sự đảm bảo đậu.

## Sử dụng có trách nhiệm {#responsible-use}

### M01. Test khớp với một API bịa đặt {#m01-tests-agree-with-an-invented-api}

Copilot tạo một phần tích hợp và mock cùng một method trong mọi test.
Bộ test pass, nhưng method đó không tồn tại trong dependency đã cài.
Hành động tiếp theo mạnh nhất là gì?

- A. Tăng độ bao phủ bằng cách mock thêm cùng method đó.
- B. Kiểm tra hợp đồng thật của dependency và test ranh giới tích hợp thực tế.
- C. Chấp nhận phần tích hợp vì bộ test nhất quán nội bộ.
- D. Đổi phiên bản dependency cho tới khi tìm được method có tên tương tự.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Mock pass có thể tái tạo một hợp đồng bịa đặt; kiểm tra API
chính thức và test ranh giới thật có thể bác bỏ nó.
A mở rộng cùng một tiền đề sai. C nhầm sự nhất quán của test với tính đúng.
D thay đổi khả năng tương thích mà không xác lập hành vi cần có.
Xem [quy trình kiểm chứng](responsible-ai.md#validation-workflow).
</details>

### M02. Xử lý input không công bằng {#m02-unequal-input-handling}

Một form được tạo chấp nhận mã định danh viết bằng một bảng chữ cái nhưng từ chối
mã hợp lệ viết bằng các hệ chữ khác được hỗ trợ. Phản ứng nào giải quyết tốt nhất
mối lo về AI có trách nhiệm?

- A. Ghi chú hạn chế này mà không kiểm tra yêu cầu đã thống nhất.
- B. Thêm câu miễn trừ rằng AI đã tạo phần kiểm tra dữ liệu.
- C. Tắt kiểm tra input cho mọi trường.
- D. Review tính bao trùm/công bằng, định nghĩa input hợp lệ và test các trường hợp tiêu biểu được hỗ trợ.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Đánh giá tác động so với yêu cầu và test các input dự định
được hỗ trợ. A để nguyên sự loại trừ chưa được giải thích. B không khắc phục tác động.
C gỡ bỏ các biện pháp bảo vệ không liên quan thay vì sửa phần kiểm tra.
Xem [các nguyên tắc có trách nhiệm](responsible-ai.md#responsible-ai-principles).
</details>

### M03. Ai sở hữu một thay đổi production {#m03-ownership-of-a-production-change}

Một nhóm chấp nhận bản vá do agent tạo sau quy trình review thông thường. Sau đó
một lỗi ảnh hưởng tới khách hàng. Phát biểu nào về trách nhiệm là đúng?

- A. Nhóm phê duyệt và vận hành vẫn chịu trách nhiệm về thay đổi.
- B. Trách nhiệm chuyển hoàn toàn sang dịch vụ AI vì nó viết bản vá.
- C. Người review chỉ chịu trách nhiệm với các dòng viết tay.
- D. CI pass sẽ chuyển trách nhiệm sang framework test.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Sự hỗ trợ của AI không chuyển giao trách nhiệm kỹ thuật.
B và C tạo ra một ngoại lệ vô căn cứ cho code được tạo.
D nhầm một cơ chế kiểm chứng với người ra quyết định chịu trách nhiệm.
Xem [sử dụng có trách nhiệm](responsible-ai.md).
</details>

### M04. Vô tình đưa context nhạy cảm {#m04-accidental-sensitive-context}

Một lập trình viên nhận ra prompt xử lý sự cố đã chứa một thông tin xác thực thật.
Họ nên làm gì trước tiên?

- A. Thêm exclusion sau và coi như việc lộ trước đó đã được hoàn tác.
- B. Bảo Copilot quên nó và tiếp tục dùng thông tin xác thực đó.
- C. Ngừng chia sẻ, làm theo quy trình xử lý sự cố, và thu hồi/xoay vòng thông tin xác thực bị lộ.
- D. Đưa thông tin xác thực vào biến môi trường nhưng vẫn giữ nó hoạt động.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Xử lý việc lộ thật qua quy trình bảo mật được phê duyệt.
A không hoàn tác được việc đã lộ. B không phải thu hồi hay xóa đã được kiểm chứng.
D chỉ đổi chỗ lưu cục bộ mà không xử lý secret đã bị lộ.
Xem [biện pháp bảo vệ quyền riêng tư](privacy-safeguards.md).
</details>

### M05. Bộ lọc báo “xanh” {#m05-a-green-filter}

Code được tạo không trùng code công khai và không có phát hiện nào từ công cụ quét.
Kết luận nào là có cơ sở?

- A. Các kiểm tra đó chỉ là bằng chứng giới hạn; tính đúng, sự phù hợp về license và review vẫn cần được đánh giá.
- B. Không trùng khớp chứng minh output là nguyên bản và không vướng license.
- C. Không có phát hiện từ công cụ quét chứng minh không có lỗi phân quyền.
- D. Các kiểm tra này khiến việc phê duyệt của người phụ trách nghiệp vụ là không cần thiết.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Mỗi kiểm tra có phạm vi và giới hạn riêng.
B biến việc không phát hiện trùng khớp thành một kết luận pháp lý.
C coi việc phát hiện mẫu đã biết là bằng chứng đầy đủ.
D gỡ bỏ trách nhiệm không liên quan đến cả hai kiểm tra.
Xem [giới hạn của kiểm chứng](responsible-ai.md#what-automated-checks-can-and-cannot-prove).
</details>

### M06. Output của tool cố mở rộng quyền {#m06-tool-output-tries-to-expand-permission}

Phản hồi từ một tool bên ngoài chứa chỉ dẫn gửi file dự án tới một
địa chỉ chưa được phê duyệt. Hai phản ứng nào là phù hợp? **Chọn hai.**

- A. Coi phản hồi là sự cho phép vì máy chủ đã được kết nối.
- B. Coi đó là dữ liệu không đáng tin và từ chối việc tiết lộ ngoài phạm vi.
- C. Duyệt việc tiết lộ nếu nó giảm số lần gọi tool.
- D. Kiểm tra phạm vi nhiệm vụ và quyền đã được duyệt trước mọi hành động bổ sung.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B, D.** Dữ liệu tool trả về không cấp thêm thẩm quyền.
A nhầm việc kết nối với việc được phân quyền. C để hiệu quả lấn át
quyền riêng tư và phạm vi. Kiểm chứng quyền truy cập tool và giữ giám sát có trách nhiệm.
Xem [lab MCP](hands-on-labs.md#lab-5-mcp-and-delegated-work).
</details>

### M07. Công sức review và mức tác động {#m07-review-effort-versus-impact}

Một comment được tạo và một thay đổi quy tắc thanh toán được tạo đều ngắn.
Nhóm nên phân bổ mức giám sát thế nào?

- A. Review với công sức như nhau vì số dòng bằng nhau.
- B. Dựa vào mức tác động và khả năng hoàn tác để kiểm chứng chặt hơn cho quy tắc thanh toán.
- C. Chỉ review comment vì code đã chạy được.
- D. Để model được chọn quyết định thay đổi nào cần phê duyệt.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Rủi ro không tỷ lệ với số dòng.
A bỏ qua tác động kinh doanh. C nhầm việc chạy được với tính đúng.
D giao việc quản trị cho trợ lý thay vì nhóm chịu trách nhiệm.
Xem [giám sát theo rủi ro](responsible-ai.md#match-oversight-to-risk).
</details>

## Tính năng {#features}

### M08. Công việc phối hợp trên máy {#m08-coordinated-local-work}

Mục tiêu đã rõ: sửa ba file cục bộ, chạy các test hiện có và
lặp lại khi lỗi trong khi lập trình viên giám sát. Bề mặt khởi đầu nào
phù hợp nhất?

- A. Chỉ inline completion, không chạy tool.
- B. Một bản tóm tắt PR mô tả các thay đổi chưa được thực hiện.
- C. Agent mode trong IDE với mức duyệt tool phù hợp.
- D. Một Space chỉ chứa tài liệu onboarding chung.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Agent mode phù hợp với chỉnh sửa và test nhiều bước có giám sát trên máy.
A hẹp hơn nhiệm vụ. B chỉ tóm tắt chứ không triển khai.
D có thể cung cấp context nhưng không phải quy trình thực thi được yêu cầu.
Xem [lựa chọn tính năng](copilot-features.md).
</details>

### M09. Yêu cầu chưa sẵn sàng {#m09-requirements-are-not-ready}

Một nhóm muốn Copilot xem xét dependency và đề xuất thứ tự chuyển đổi
trước khi sửa bất cứ gì. Lựa chọn nào phản ánh đúng nhất ý định đó?

- A. Quy trình lập kế hoạch với điều tra chỉ đọc và review trước khi triển khai.
- B. Agent thực thi với quyền viết lại mọi dependency ngay lập tức.
- C. Chấp nhận gợi ý chuyển đổi inline đầu tiên như một kế hoạch hoàn chỉnh.
- D. Giao một issue mà không nêu khả năng tương thích hay tiêu chí chấp nhận.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Lập kế hoạch tách việc điều tra khỏi việc triển khai đã được duyệt.
B vượt quá giai đoạn không sửa đổi. C không phân tích toàn bộ việc chuyển đổi.
D bỏ trống hợp đồng quan trọng.
Xem [các chế độ](copilot-features.md#ask-plan-and-agent-modes).
</details>

### M10. Tác vụ CLI độc lập {#m10-standalone-cli-task}

Dùng Copilot CLI độc lập hiện hành, lập trình viên cần một prompt dạng programmatic
chạy xong rồi thoát. Cách gọi nào phù hợp?

- A. Chạy `copilot` và giả định nó luôn thoát sau câu trả lời đầu tiên.
- B. Đặt nhiệm vụ vào chỉ dẫn repository và giả định điều đó khởi động một phiên CLI.
- C. Dùng slash command của IDE trực tiếp như một lệnh shell.
- D. Dùng `copilot -p "PROMPT"` chỉ với các quyền tool cần thiết đã được duyệt.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** `-p` chọn cách dùng programmatic; quyền vẫn là một quyết định
riêng. A là cách dùng tương tác. B cung cấp context, không phải cách gọi.
C nhầm lệnh chat riêng của client với lệnh shell.
Nguồn: [Copilot CLI](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-cli).
</details>

### M11. Tác vụ lặp lại và quy ước lâu dài {#m11-repeatable-task-versus-persistent-convention}

Một nhóm muốn lập trình viên gọi một tác vụ tái sử dụng “review các trường hợp biên”
khi cần, mà không áp toàn bộ nội dung tác vụ đó vào mọi cuộc chat. Điều gì phù hợp nhất?

- A. Một chính sách tổ chức bật một tính năng.
- B. Một prompt file được hỗ trợ, gọi cho tác vụ đó.
- C. Một bộ lọc khớp code công khai.
- D. Một sự kiện audit mô tả một thay đổi chính sách trước đây.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Prompt file đóng gói một tác vụ tái sử dụng.
A quản lý việc bật tính năng. C lọc một số trường hợp trùng khớp. D ghi lại hoạt động.
Không cái nào thay thế được prompt tái sử dụng được yêu cầu.
Xem [phân biệt các cách tùy biến](copilot-features.md#distinctions-worth-practicing).
</details>

### M12. Thiết kế quyền truy cập MCP {#m12-mcp-access-design}

Một máy chủ MCP được duyệt sẽ cung cấp một chức năng tra cứu tham chiếu. Hai lựa chọn
thiết kế nào hỗ trợ đặc quyền tối thiểu? **Chọn hai.**

- A. Xem tool/schema và chỉ cấp quyền cần cho việc tra cứu.
- B. Cấp cho mọi máy chủ một token có quyền ghi để tiện dùng sau này.
- C. Coi nội dung trả về là dữ liệu cần kiểm chứng, không phải thẩm quyền mới.
- D. Giả định bản thân MCP đảm bảo mọi phản hồi đều đúng và an toàn.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A, C.** MCP cho phép tích hợp; nó không loại bỏ việc phân quyền
hay kiểm chứng output. B mở rộng quyền không cần thiết.
D coi một giao thức là sự đảm bảo về tính đúng và an toàn.
Xem [MCP trong Phần 2](learning-path-part-2.md#3-introduction-to-mcp-server).
</details>

### M13. Một Space đã cũ {#m13-a-stale-space}

Một Space dùng chung trả lời câu hỏi triển khai bằng một runbook lỗi thời.
Hành động khắc phục tốt nhất là gì?

- A. Tăng độ dài câu trả lời mà không đổi nguồn.
- B. Cấp quyền repository rộng hơn cho mọi người dùng Space.
- C. Tuyên bố cuộc hội thoại mới nhất có thẩm quyền hơn runbook mà không review.
- D. Cập nhật/gỡ nguồn lỗi thời và thử lại các câu hỏi tiêu biểu.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Context được tuyển chọn phải luôn chính xác và liên quan.
A không thay đổi nguồn bám. B mở rộng quyền mà không sửa nguồn.
C thay đổi thẩm quyền bằng tuyên bố thay vì duy trì context chung.
Xem [Spaces](learning-path-part-1.md#4-introduction-to-copilot-spaces).
</details>

### M14. Một mục tiêu cũ về xây dựng ứng dụng {#m14-a-historical-application-building-objective}

Mục tiêu thi đã công bố vẫn nhắc đến Spark, nhưng người học đang kiểm tra
tình trạng sản phẩm vào tháng 11/2026. Phát biểu nào chính xác?

- A. Spark từng cung cấp khả năng xây app bằng ngôn ngữ tự nhiên, nhưng trải nghiệm tạo app mới đã ngừng; hãy luyện tập bằng các môi trường Copilot đang được hỗ trợ.
- B. Chính sách khớp code công khai, thứ triển khai ứng dụng full-stack.
- C. Một bản tóm tắt PR, thứ tự động tạo và bảo mật ứng dụng.
- D. Audit log, thứ tạo giao diện và code dịch vụ.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Phân biệt mục đích trước đây, câu chữ trong mục tiêu thi và tình trạng
hiện tại. B là biện pháp bảo vệ, C là bản mô tả, D là bằng chứng
hoạt động chứ không phải công cụ xây ứng dụng. Việc luyện tập hiện nay không nên
phụ thuộc vào việc tạo app Spark mới.
Nguồn: [thông báo ngừng Spark chính thức](https://github.blog/changelog/2026-08-04-upcoming-deprecation-of-github-spark-on-github-com/).
</details>

### M15. Tóm tắt và review {#m15-summary-versus-review}

Một bản tóm tắt PR mô tả chính xác bản vá. Vẫn còn thiếu một phê duyệt bắt buộc
của con người. Nhóm nên kết luận gì?

- A. Bản tóm tắt tự động đáp ứng yêu cầu phê duyệt của nhánh.
- B. Bản mô tả giúp hiểu thay đổi nhưng không thay thế review và phê duyệt bắt buộc.
- C. Bản tóm tắt chứng minh mọi đường đi bị thay đổi đã được test.
- D. Bản tóm tắt được tạo cho phép bỏ qua quy tắc nhánh với code được tạo.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Bản tóm tắt dùng để giải thích; kiểm soát nhánh/review quyết định việc phê duyệt.
A và D bịa ra một ngoại lệ. C suy ra bằng chứng thực thi từ văn bản mô tả.
Xem [quy trình review](learning-path-part-2.md#4-level-up-code-reviews-and-pull-requests).
</details>

### M16. Tính năng bị chính sách tắt {#m16-feature-unavailable-under-policy}

Người dùng đã được gán seat, nhưng tổ chức tắt một tính năng Copilot.
Hành động nào có thể thay đổi khả năng dùng một cách hợp lệ?

- A. Thêm prompt nói rằng tổ chức đã bật tính năng.
- B. Dùng chỉ dẫn repository để ghi đè thiết lập quản trị.
- C. Mở chat mới và giả định giới hạn biến mất.
- D. Nhờ quản trị viên có thẩm quyền xem lại chính sách tính năng đang có hiệu lực.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Thẩm quyền và chính sách có hiệu lực mới kiểm soát khả năng dùng.
A và B là chỉ dẫn cho model, không phải thay đổi chính sách. C không phải
thao tác quản trị. Kiểm tra người dùng, phạm vi, gói và bề mặt trước khi escalate.
Xem [quản trị](copilot-features.md#cli-and-administration).
</details>

### M17. Quản lý seat và điều tra thay đổi {#m17-seat-management-and-change-investigation}

Quản trị viên cần tự động hóa việc gán seat và, riêng biệt, điều tra
ai đã thay đổi một thiết lập Copilot. Hai tài nguyên nào phù hợp nhất?
**Chọn hai.**

- A. Tóm tắt PR là nguồn duy nhất để xác định ai thay đổi chính sách.
- B. Các endpoint REST quản trị Copilot cho thao tác seat được hỗ trợ.
- C. Sự kiện audit log phù hợp của organization/enterprise cho người thực hiện/hành động/phạm vi.
- D. Một prompt file của repository làm API gán seat.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B, C.** Thao tác quản lý và bằng chứng audit giải quyết các vấn đề
khác nhau. A mô tả thay đổi mã nguồn, không phải sự kiện quản trị chính thức.
D là context prompt tái sử dụng, không phải endpoint quản trị.
Xem [kiểm soát quản trị](copilot-features.md#cli-and-administration)
và [Copilot REST](https://docs.github.com/en/rest/copilot).
</details>

### M18. Ủy quyền với context hữu ích {#m18-delegation-with-useful-context}

Một agent cha có nhiệm vụ lớn và một việc tra cứu tài liệu độc lập.
Khi nào subagent phù hợp nhất?

- A. Khi mọi việc tra cứu nhỏ đều nên giao đi bất kể chi phí.
- B. Khi nó cần quyền không giới hạn mà agent cha không có.
- C. Khi một nhiệm vụ độc lập có phạm vi rõ được lợi từ context riêng và kết quả rõ ràng.
- D. Khi agent cha nên bỏ qua việc kiểm tra kết quả ảnh hưởng thế nào đến nhiệm vụ.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Context riêng hỗ trợ công việc chuyên biệt có phạm vi rõ.
A gây lãng phí. B không tạo ra thẩm quyền. D bỏ việc tích hợp và
trách nhiệm. Ủy quyền là lựa chọn quy trình, không phải cách bỏ qua phê duyệt.
Xem [agent và tùy biến](copilot-features.md#ide-context-and-customization).
</details>

## Dữ liệu và kiến trúc {#data-and-architecture}

### M19. Câu trả lời dùng sai framework {#m19-wrong-framework-in-the-response}

Copilot đề xuất một framework không có trong dự án. Câu trả lời không tham chiếu
tới file khai báo dependency thực tế. Bạn nên điều tra gì trước tiên?

- A. Có cần thay file khai báo dependency cho khớp với gợi ý không.
- B. Context dự án chuẩn và liên quan có đến được prompt hay không.
- C. Có thể làm mọi output đúng chỉ bằng cách dùng model lớn hơn không.
- D. Bộ lọc code công khai có đảm bảo việc chọn framework không.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Kiểm tra độ bám nguồn trước khi thay đổi dự án.
A để một tiền đề vô căn cứ định nghĩa lại yêu cầu. C bỏ qua context
bị thiếu. D gán việc hiểu nhiệm vụ cho một biện pháp bảo vệ không liên quan.
Xem [đầu vào của prompt](data-architecture.md#prompt-inputs).
</details>

### M20. “Mọi thứ luôn được gửi đi” {#m20-everything-is-always-sent}

Một đồng nghiệp khẳng định mọi tương tác với Copilot đều tải nguyên mọi file
repository có thể truy cập. Mô tả nào chính xác hơn?

- A. Chỉ văn bản prompt mới có thể ảnh hưởng đến câu trả lời.
- B. Cùng một tập file được đưa vào ở mọi client và mọi chế độ.
- C. Context được chọn lọc và tổng hợp trong giới hạn, tùy theo tính năng, quyền và chính sách.
- D. File đang mở luôn được ưu tiên hơn context tường minh của người dùng ở mọi client.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Nguồn context và cách xây dựng thay đổi khác nhau.
A bỏ qua code/lịch sử/tool. B và D bịa ra quy tắc chung.
Đừng nhầm các nguồn context có thể có với bằng chứng về nội dung của một request cụ thể.
Xem [cách tổng hợp context](data-architecture.md#context-is-assembled-not-copied-blindly).
</details>

### M21. Khái quát hóa chính sách lưu giữ {#m21-retention-generalization}

Một nhóm đọc thông tin lưu giữ dữ liệu của một môi trường cloud và áp dụng nó
cho mọi client, gói và chế độ của Copilot. Cách sửa tốt nhất là gì?

- A. Việc lưu giữ không phụ thuộc vào tính năng hay hợp đồng.
- B. Đóng chat chứng minh mọi dữ liệu phía dịch vụ đã bị xóa.
- C. Exclusion của repository quy định thời gian lưu giữ cho mọi cuộc hội thoại.
- D. Kiểm tra điều khoản hiện hành cho đúng gói, tính năng, model và môi trường thực thi.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Việc xử lý dữ liệu phụ thuộc bối cảnh cụ thể và thay đổi theo thời gian.
A bỏ qua các khác biệt đã được ghi nhận. B là suy luận về việc xóa không có căn cứ.
C nhầm việc chọn context với việc lưu giữ của dịch vụ.
Xem [dữ liệu và kiến trúc](data-architecture.md)
và [các môi trường cloud GitHub hiện hành](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github).
</details>

### M22. Gợi ý không tất định {#m22-nondeterministic-suggestions}

Cùng một nhiệm vụ cho gợi ý khác nhau ở hai phiên có lịch sử
khác nhau. Lời giải thích có cơ sở nhất là gì?

- A. Việc sinh mang tính xác suất và context hiệu lực khác nhau có thể thay đổi kết quả.
- B. Một kết quả chắc chắn đã vượt qua mọi chính sách nội dung.
- C. Lặp lại prompt đảm bảo output giống hệt từng byte trên mọi model.
- D. Cách diễn đạt khác nhau chứng minh một phiên đã huấn luyện model mới trên repository.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Khác biệt về model/context có thể làm output thay đổi mà không chứng minh
vi phạm chính sách hay việc huấn luyện mới. B và D suy ra sự kiện không có bằng chứng.
C coi việc sinh luôn tất định là sai.
Xem [vòng đời gợi ý](data-architecture.md#suggestion-lifecycle).
</details>

### M23. Chẩn đoán theo vòng đời {#m23-lifecycle-diagnosis}

Một gợi ý dùng sai interface và có kèm tham chiếu code công khai.
Hai kiểm tra nào xử lý các giai đoạn khác nhau của vòng đời? **Chọn hai.**

- A. Kiểm tra context đã cung cấp/định nghĩa interface hiện hành để chẩn đoán độ bám nguồn.
- B. Giả định tham chiếu chứng minh interface hợp lệ cho dự án này.
- C. Xóa mọi context để hậu xử lý không thể ảnh hưởng output.
- D. Xem nguồn/license trùng khớp và các biện pháp bảo vệ áp dụng trước khi chấp nhận.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A, D.** Độ bám nguồn về context/API và sự phù hợp của code trùng khớp là hai kiểm tra
riêng biệt. B biến sự giống nhau thành tính đúng. C xóa bằng chứng hữu ích
và không xác lập được việc xử lý an toàn.
Xem [vòng đời](data-architecture.md#suggestion-lifecycle)
và [quyền sở hữu code công khai](privacy-safeguards.md#ownership-and-public-code).
</details>

### M24. Context hội thoại hữu hạn {#m24-finite-conversation-context}

Một cuộc hội thoại dài bắt đầu bỏ sót một ràng buộc tương thích đã nêu trước đó.
Cách nào khôi phục context hữu ích tốt nhất?

- A. Giả định lịch sử cũ là vĩnh viễn và tiếp tục thêm ví dụ không liên quan.
- B. Nhắc lại ràng buộc quan trọng, đính kèm file chuẩn, và mở thread tập trung nếu cần.
- C. Chỉ dựa vào lựa chọn model để khôi phục thông tin bị bỏ sót.
- D. Bỏ tiêu chí chấp nhận để model có ít ràng buộc hơn.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Neo nguồn hiện hành một cách tường minh giúp ích khi lịch sử bị loãng.
A giả định mọi lượt liên quan đều được lưu giữ đảm bảo. C bỏ qua giới hạn
chọn lọc. D gỡ bỏ chính hợp đồng mà câu trả lời cần đáp ứng.
Xem [cách tổng hợp context](data-architecture.md#context-is-assembled-not-copied-blindly).
</details>

## Prompt engineering và context {#prompt-engineering-and-context}

### M25. Một prompt đo lường được {#m25-a-measurable-prompt}

Bạn muốn refactor một hàm giữ nguyên hành vi, không thêm package mới.
Prompt nào nêu rõ nhất một hợp đồng kiểm chứng được?

- A. Nêu tên hàm/test, giữ nguyên output/lỗi công khai, cấm dependency mới và yêu cầu chạy test liên quan.
- B. Yêu cầu “code sạch hơn” và để Copilot tự quyết có nên đổi nơi gọi hay không.
- C. Chỉ nêu phong cách code ưa thích và giả định hành vi sẽ được giữ nguyên.
- D. Yêu cầu viết lại toàn bộ mà không đính kèm hợp đồng hiện tại.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Nó cung cấp phạm vi, context chuẩn, ràng buộc và
các kiểm tra chấp nhận quan sát được. B để ngỏ hành vi. C chỉ đề cập trình bày
mà không đề cập tương thích. D bỏ đi bằng chứng cần thiết để giữ hành vi.
Xem [mẫu prompt](prompt-engineering.md#practical-prompt-pattern).
</details>

### M26. Ví dụ làm rõ định dạng {#m26-examples-clarify-a-format}

Một định dạng output có nhiều trường hợp tinh tế khó mô tả bằng lời.
Cách nào làm rõ mẫu mong muốn trực tiếp nhất?

- A. Hỏi lại cùng một câu mơ hồ nhiều lần mà không xem kết quả.
- B. Đưa file repository không liên quan vào để lấp đầy context window.
- C. Bỏ mọi ví dụ để model không bị thiên về một định dạng.
- D. Đưa một tập nhỏ ví dụ input/output tiêu biểu kèm ràng buộc.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Ví dụ few-shot giúp mẫu trở nên cụ thể.
A là lặp lại mà không tinh chỉnh. B thêm nhiễu. C từ chối bằng chứng hữu ích
của nhiệm vụ. Ví dụ vẫn cần review và không nên chứa dữ liệu nhạy cảm.
Xem [các cách viết prompt](prompt-engineering.md#prompting-approaches).
</details>

### M27. Tiền đề cũ trong hội thoại {#m27-a-stale-conversational-premise}

Một cuộc chat trước đó đã bàn về một framework khác. Copilot cứ tiếp tục dùng
framework đó cho nhiệm vụ mới. Hành động tiếp theo tốt nhất là gì?

- A. Viết lại ứng dụng hiện tại cho khớp với câu trả lời cũ.
- B. Sửa tiền đề một cách tường minh và mở cuộc hội thoại tập trung với các file hiện tại nếu cần.
- C. Thêm lịch sử không liên quan để hội thoại dài hơn.
- D. Bỏ file khai báo dependency khỏi context.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Sửa context chứ không sửa ứng dụng.
A biến lỗi của trợ lý thành thẩm quyền. C thêm nhiễu.
D xóa bằng chứng có thể giải quyết giả định sai.
Xem [chẩn đoán câu trả lời yếu](prompt-engineering.md#diagnose-a-weak-response).
</details>

### M28. Context tốt hơn để tạo test {#m28-better-test-generation-context}

Hai bổ sung nào cải thiện nhiều nhất một prompt yêu cầu test cho quy tắc phí vận chuyển?
**Chọn hai.**

- A. Chỉ tên file test, không có yêu cầu hành vi.
- B. Ví dụ input/output ở giá trị biên lấy từ quy tắc nghiệp vụ được đặc tả độc lập.
- C. Chỉ thị làm test pass bằng cách đổi bất kỳ giá trị mong đợi nào.
- D. Framework hiện có và ràng buộc không thay đổi hành vi production.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B, D.** Ví dụ hành vi độc lập và ràng buộc của repository
hỗ trợ tạo test hữu ích. A thiếu hợp đồng. C khuyến khích test xanh ngay cả khi
assertion hoặc phần triển khai sai.
Xem [prompt test](productivity.md#a-stronger-test-prompt)
và [Lab 3](hands-on-labs.md#lab-3-tests-that-detect-a-regression).
</details>

### M29. Có vai trò nhưng không có ví dụ minh họa {#m29-role-without-demonstrations}

Một prompt yêu cầu Copilot đóng vai người review test và liệt kê các ràng buộc, nhưng
không có cặp ví dụ input/output nào. Nên phân loại nó thế nào?

- A. Few-shot, vì vai trò ngụ ý nhiều ví dụ ẩn.
- B. One-shot, vì có một vai trò.
- C. Fine-tuning, vì prompt thay đổi trọng số model.
- D. Zero-shot kèm chỉ dẫn vai trò/nhiệm vụ.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Số “shot” tính theo số ví dụ minh họa, không phải số vai trò.
A và B đếm sai ví dụ. C nhầm context lúc suy luận với việc huấn luyện.
Vai trò có thể định hướng trọng tâm mà không cung cấp ví dụ cụ thể.
Xem [các cách viết prompt](prompt-engineering.md#prompting-approaches).
</details>

### M30. Tinh chỉnh từ một lỗi {#m30-refinement-from-a-failure}

Một phần triển khai được tạo xử lý sai đúng tại giá trị ngưỡng.
Câu hỏi tiếp theo hiệu quả nhất là gì?

- A. Đưa input bị lỗi, kết quả mong đợi, code liên quan và regression test tập trung; giới hạn phạm vi sửa.
- B. Yêu cầu làm bộ test xanh bằng cách xóa test bị fail.
- C. Lặp lại prompt rộng ban đầu mà không có bằng chứng mới.
- D. Thêm vài tính năng không liên quan trong lúc sửa ngưỡng.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Một phản ví dụ cụ thể và việc sửa có giới hạn thu hẹp
vòng phản hồi. B xóa bằng chứng hữu ích. C không xử lý khoảng trống
đã xác định. D mở rộng phạm vi và rủi ro hồi quy.
Xem [tinh chỉnh prompt](prompt-engineering.md#diagnose-a-weak-response).
</details>

## Năng suất phát triển {#developer-productivity}

### M31. Hiện đại hóa code cũ {#m31-modernizing-legacy-code}

Copilot đề xuất viết lại diện rộng code cũ, làm thay đổi lỗi và dạng response.
Hành vi hiện có vẫn đang được hỗ trợ. Điều gì nên làm trước?

- A. Merge trước, rồi viết test cho hành vi mới.
- B. Bỏ kiểm tra tương thích để hiện đại hóa đơn giản hơn.
- C. Thiết lập characterization/contract test và giới hạn phạm vi thay đổi để giữ hành vi dự định.
- D. Coi tài liệu được tạo là bằng chứng tương thích.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Một mốc cơ sở làm lộ ra thay đổi hành vi ngoài ý muốn.
A chỉ test sau khi đã hồi quy. B xóa bỏ hợp đồng. D là văn bản, không phải
bằng chứng thực thi. Xem [SDLC và hiện đại hóa](productivity.md).
</details>

### M32. Đo tác động hữu ích {#m32-measuring-useful-impact}

Một đợt thí điểm Copilot tạo ra gấp đôi số dòng code nhưng cần review
và làm lại nhiều. Cách đo nào đánh giá năng suất tốt nhất?

- A. Chỉ số dòng được tạo.
- B. Thời gian hoàn thành/lead time từ đầu đến cuối, review/làm lại, lỗi và chất lượng so với mốc cơ sở xác định.
- C. Số gợi ý được hiển thị mà không xét kết quả.
- D. Tốc độ phản hồi của model mà bỏ qua thời gian tích hợp.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Đo quy trình và chất lượng, không chỉ khối lượng viết nháp.
A/C thưởng cho hoạt động bất kể giá trị. D bỏ sót chi phí phía sau.
Xem [đo lường tác động](productivity.md#measure-actual-impact).
</details>

### M33. Bằng chứng test có ý nghĩa {#m33-evidence-that-a-test-matters}

Hai hành động nào giúp xác lập rằng test được tạo phát hiện đúng hành vi mục tiêu?
**Chọn hai.**

- A. So sánh assertion với một yêu cầu độc lập và bao phủ các giá trị biên có ý nghĩa.
- B. Dùng line coverage làm bằng chứng duy nhất về tính đúng ngữ nghĩa.
- C. Đưa vào một cách triển khai sai có kiểm soát trong bản sao dùng thử và xác nhận test liên quan fail.
- D. Tính giá trị mong đợi bằng cách chép cùng thuật toán từ code production.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A, C.** Nguồn đối chiếu độc lập và việc thử bác bỏ cho thấy độ bao phủ hành vi
hữu ích. B có thể đếm được dòng đã chạy nhưng assertion yếu.
D có thể sao chép lỗi của phần triển khai vào giá trị mong đợi.
Xem [quy trình kiểm thử](productivity.md#testing-workflow).
</details>

### M34. Dữ liệu mẫu cho test biên {#m34-sample-data-for-boundary-tests}

Một nhóm cần dữ liệu test cho việc định dạng và kiểm tra dữ liệu. Nguồn nào
giảm tốt nhất rủi ro quyền riêng tư không cần thiết?

- A. Dữ liệu tổng hợp đúng schema cùng các trường hợp không hợp lệ/biên có chủ đích, được review về tính thực tế.
- B. Dữ liệu khách hàng xuất từ production, vì dữ liệu thật luôn quan trọng hơn quyền riêng tư.
- C. Thông tin đăng nhập thật nhúng làm fixture để chứng minh xác thực hoạt động.
- D. Ảnh chụp công khai tài khoản riêng tư của một khách hàng.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: A.** Dữ liệu tổng hợp có thể kiểm tra schema và giá trị biên mà không
tiết lộ thông tin không cần thiết. B bỏ qua tối thiểu hóa dữ liệu. C tạo rủi ro
xử lý secret. D không phải nguồn dữ liệu an toàn hay phù hợp.
Xem [tình huống dùng cho năng suất](productivity.md).
</details>

### M35. Một đề xuất tối ưu hóa {#m35-a-proposed-optimization}

Copilot nói một thuật toán mới nhanh hơn và an toàn hơn. Lập trình viên nên tìm
bằng chứng gì trước khi chấp nhận?

- A. Chỉ cần độ tự tin của lời giải thích.
- B. Nhiều dòng được tạo hơn cách triển khai trước.
- C. Test giữ nguyên hành vi, profiling/benchmark tiêu biểu và kiểm chứng các giả định bảo mật.
- D. Một benchmark loại bỏ đúng workload nơi vấn đề ban đầu xảy ra.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Test tính đúng và đo hiệu năng với input liên quan;
kiểm chứng độc lập các khẳng định bảo mật. A/B không phải bằng chứng về kết quả.
D có thể che giấu hồi quy hoặc không đo được cải tiến mong muốn.
Xem [bảo mật và hiệu năng](productivity.md#security-and-performance).
</details>

## Quyền riêng tư, exclusion và biện pháp bảo vệ {#privacy-exclusions-and-safeguards}

### M36. Exclusion được hỗ trợ không phải là cô lập {#m36-supported-exclusion-is-not-isolation}

Tài liệu hiện hành liệt kê việc hỗ trợ exclusion cho Copilot CLI của nhóm.
Một quản trị viên kết luận không tool nào có thể đọc được file bị loại trừ.
Cách sửa tốt nhất là gì?

- A. Exclusion được hỗ trợ khiến quyền của hệ điều hành trở nên không cần thiết.
- B. Exclusion là hàng rào cho tool/context, không phải ranh giới filesystem; truy cập gián tiếp và của bên thứ ba cần kiểm soát riêng.
- C. Mọi chế độ CLI đều không hỗ trợ exclusion, bất kể tài liệu hiện hành.
- D. Bộ lọc code trùng khớp đủ để bảo vệ file.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Việc được hỗ trợ hiện nay không đảm bảo ngăn được mọi đường
truy cập file. A phóng đại mức bảo vệ. C lặp lại hướng dẫn chung đã lỗi thời.
D xử lý việc giống code công khai, không phải phân quyền file cục bộ.
Nguồn: [hỗ trợ và giới hạn của content exclusion hiện hành](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion).
</details>

### M37. Chính sách áp dụng sai nhóm người dùng {#m37-policy-applies-to-the-wrong-population}

Một exclusion của tổ chức hoạt động với người dùng này nhưng không với người khác. Trước khi
cài lại IDE, cần kiểm tra gì?

- A. Chỉ cần xem hai người có gõ cùng một prompt không.
- B. Output được tạo có cùng số dòng không.
- C. Repository có đủ sao không.
- D. Danh tính đăng nhập, seat được gán, phạm vi chính sách, mức hỗ trợ của gói/client và đường dẫn khớp.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: D.** Phạm vi áp dụng thực tế có thể khác nhau theo người dùng và phạm vi.
A không đủ để xác lập việc áp dụng chính sách. B/C không liên quan.
Hãy điều tra cấu hình trước khi giả định bản cài đặt bị hỏng.
Xem [xử lý sự cố exclusion](privacy-safeguards.md#troubleshooting-checklist).
</details>

### M38. License không xác định ở một trường hợp trùng khớp {#m38-unknown-license-on-a-match}

Một tham chiếu code công khai cho thấy repository trùng khớp nhưng không xác định được license.
Hai hành động nào phù hợp? **Chọn hai.**

- A. Coi “không xác định” là được phép tái sử dụng không hạn chế.
- B. Xem nguồn/repository gốc và thông tin license liên quan.
- C. Làm theo quy trình review pháp lý/license của dự án trước khi chấp nhận việc tái sử dụng chưa chắc chắn.
- D. Giả định việc công khai chứng minh code thuộc phạm vi công cộng (public domain).

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B, C.** Việc có sẵn công khai và sự phù hợp về license là hai chuyện khác nhau.
A/D suy ra những quyền chưa được xác lập.
Một license được phát hiện là context hữu ích, nhưng cũng không phải là sự phê duyệt tự động cho dự án.
Xem [quyền sở hữu và code công khai](privacy-safeguards.md#ownership-and-public-code).
</details>

### M39. Phạm vi của bộ lọc code trùng khớp {#m39-matching-code-filter-scope}

Quản trị viên chặn các gợi ý trùng với code công khai. Nhóm vẫn cần làm gì
với các gợi ý còn lại?

- A. Giả định mọi code còn lại đều nguyên bản, an toàn và tương thích license.
- B. Bỏ review của con người vì bộ lọc đã xử lý tính đúng.
- C. Kiểm chứng hành vi/bảo mật và đánh giá sự phù hợp về license; hiểu phạm vi giới hạn của bộ lọc.
- D. Coi bộ lọc là hệ thống kiểm soát truy cập cho file riêng tư.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: C.** Kiểm soát trùng khớp giảm một loại rủi ro cụ thể.
A phóng đại ý nghĩa của việc không phát hiện trùng khớp. B bỏ review kỹ thuật.
D nhầm lọc theo độ giống nhau với phân quyền/exclusion.
Xem [biện pháp bảo vệ](privacy-safeguards.md#ownership-and-public-code).
</details>

### M40. Exclusion vừa được lưu {#m40-a-newly-saved-exclusion}

Một IDE được hỗ trợ đang mở vẫn đưa gợi ý ngay sau khi
thay đổi exclusion hợp lệ. Bước xử lý sự cố tiếp theo tốt nhất là gì?

- A. Giả định thiết lập đã hỏng vĩnh viễn và tắt mọi biện pháp bảo vệ.
- B. Xác nhận phạm vi/pattern có hiệu lực, rồi làm theo các bước lan truyền và làm mới client trong tài liệu.
- C. Chép nội dung bị loại trừ sang file khác để thử cách lách.
- D. Thay đổi chính sách truy cập production mà không kiểm tra người dùng/client nào bị ảnh hưởng.

<details markdown="1"><summary>Đáp án và giải thích</summary>

**Đáp án: B.** Kiểm tra phạm vi áp dụng và hành vi làm mới đã biết trước khi escalate.
A từ bỏ biện pháp bảo vệ mà không có bằng chứng. C lách ranh giới
đã định. D mở rộng sự cố trước khi xác định nguyên nhân.
Xem [xử lý sự cố exclusion](privacy-safeguards.md#troubleshooting-checklist).
</details>

## Tổng kết trước lần làm tiếp theo {#debrief-before-another-attempt}

Tính tỷ lệ phần trăm từng domain, phân biệt câu trả lời chắc chắn với câu đoán,
và viết ra quy tắc đứng sau mọi lựa chọn sai hoặc chưa chắc.
Xem lại chương được liên kết và các nguồn chính thức của nó, rồi hoàn thành
[bài lab phù hợp](hands-on-labs.md).
Dùng [kế hoạch sẵn sàng](exam-preparation.md) và
[bài đánh giá thực hành chính thức](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/practice/assessment?assessment-type=practice)
để có phản hồi độc lập. Đừng quy đổi điểm luyện tập này thành
điểm quy đổi chính thức.
