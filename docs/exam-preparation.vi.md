# Kế hoạch ôn tập và mức sẵn sàng thi {#study-plan-and-exam-readiness}

**Bắt đầu ở đây:** làm một bài chẩn đoán không mở tài liệu, rồi dành thời gian cho các kỹ năng yếu
thay vì đọc lại đều tất cả các chương.

Bộ tài liệu này có **88 câu hỏi ôn tập nguyên bản**: 48 câu nền tảng/ôn lộ trình
cộng với bài thi thử 40 câu có trọng số theo domain. Đây không phải câu hỏi thi thật,
không phải “dump”, và không dự đoán kết quả thi của bạn.

## Kiểm tra thông tin chính thức về kỳ thi {#verify-official-logistics}

Tại thời điểm kiểm tra ngày 22/11/2026,
[trang chứng chỉ](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/)
ghi thời lượng bài thi là **100 phút** và có link tới bài đánh giá thực hành (practice assessment),
bản demo trải nghiệm thi, đặt lịch và các chính sách liên quan.
Hãy xác nhận ngôn ngữ, hướng dẫn của đơn vị tổ chức, thời gian, tài nguyên được phép,
giấy tờ tùy thân, hỗ trợ đặc biệt và yêu cầu thiết bị trực tiếp
với Microsoft/Pearson VUE. Đừng giả định thời lượng hay cách điều hướng của site ôn tập này
giống kỳ thi thật.

Hướng dẫn ôn tập chính thức nêu điểm đạt (thang điểm quy đổi) là **700**.
Điều đó **không** có nghĩa là đúng 70% ở các câu hỏi này sẽ đậu; điểm thi quy đổi
và tỷ lệ phần trăm đơn giản của bộ luyện tập này là hai thứ khác nhau.
Xem [giải thích cách chấm điểm](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports) chính thức.

## Bài chẩn đoán và sổ ghi lỗi {#diagnostic-and-error-log}

1. Làm [M01-M40](mock-exam.md) mà không mở phần giải thích.
2. Đánh dấu mỗi câu là **chắc chắn**, **không chắc** hoặc **đoán**.
3. Chấm điểm theo domain; tính các câu đoán trúng là chủ đề cần ôn lại.
4. Ghi lại quyết định bạn làm sai, quy tắc đúng, vì sao lựa chọn của bạn sai,
   một nguồn chính thức và một bài tập nhỏ để kiểm chứng.
5. Xem lại sau một ngày, rồi sau vài ngày với một tình huống đã thay đổi.

Chép mẫu không chứa thông tin nhạy cảm này vào ghi chú ôn tập của bạn:

| Câu hỏi/kỹ năng | Giả định sai của tôi | Quy tắc đúng và nguồn | Bằng chứng/bài tập | Xem lại |
| --- | --- | --- | --- | --- |
| Ví dụ: chỉ dẫn và chính sách | Một chỉ dẫn Markdown chặn được tool | Chính sách và quyền mới thực thi truy cập; chỉ dẫn chỉ định hướng hành vi | Giải thích một tình huống tool bị từ chối | Ngày mai |

Đừng lưu thông tin đăng nhập công việc, source code riêng, bản ghi audit thật hay
thông tin cá nhân về kỳ thi trong một repository ôn tập công khai.

## Kế hoạch 14 ngày {#fourteen-day-plan}

Mỗi buổi gợi ý 60-90 phút. Điều chỉnh theo trình độ hiện tại và thời gian rảnh;
đây là khuyến nghị lập kế hoạch, không phải yêu cầu của kỳ thi.

| Ngày | Trọng tâm | Kết quả cần có |
| --- | --- | --- |
| 1 | Đọc mục tiêu thi chính thức; làm bài thi thử không mở tài liệu | Điểm cơ sở theo domain và sổ ghi lỗi |
| 2 | Rủi ro, nguyên tắc AI có trách nhiệm, trách nhiệm giải trình | Giải thích M01-M07; hoàn thành Lab 1 |
| 3 | Các bề mặt trong IDE, context, chỉ dẫn, prompt file | So sánh lựa chọn cho từng nhiệm vụ; hoàn thành Lab 2 |
| 4 | Cài đặt CLI, phiên làm việc, kiểm soát quyền | Hoàn thành Lab 4 mà không dùng tự động duyệt diện rộng |
| 5 | Agent cục bộ/cloud, subagent, MCP | Hoàn thành Lab 5 và vẽ các ranh giới tin cậy |
| 6 | Spaces, mục tiêu Spark (cũ), tóm tắt PR, code review | Giải thích ranh giới năng lực và việc Spark ngừng cung cấp; không thử tạo app Spark mới |
| 7 | Chính sách enterprise/org, audit log, seat | Ánh xạ người thực hiện/hành động/phạm vi và kiểm soát quản trị |
| 8 | Vòng đời dữ liệu, tổng hợp context, giới hạn của model | Vẽ luồng context được phép mà không xem ghi chú |
| 9 | Lặp prompt/context và lịch sử chat | Cải thiện một prompt thất bại dựa trên bằng chứng chạy được |
| 10 | Refactor, test, dữ liệu mẫu, hiệu năng | Hoàn thành Lab 3; cho thấy test phát hiện một lỗi hồi quy cố ý |
| 11 | Quyền riêng tư, exclusion, biện pháp bảo vệ code công khai | Hoàn thành Lab 6 chỉ dùng dữ liệu giả |
| 12 | Các module Microsoft Learn còn yếu và bài đánh giá chính thức | Giải thích lỗi sai; cập nhật bản đồ mục tiêu |
| 13 | Tình huống mới không mở tài liệu, tự giảng lại | Điểm theo domain và review những chỗ chưa chắc |
| 14 | Ôn nhẹ và thủ tục thi chính thức | Checklist sẵn sàng và kiểm tra thiết bị/đơn vị tổ chức |

Nếu ít thời gian, hãy ưu tiên features (domain lớn nhất), các domain yếu nhất
trong bài chẩn đoán, và các bài thực hành test. Đừng bỏ qua quyền riêng tư hay sử dụng có trách nhiệm
chỉ vì việc sinh code có vẻ quen thuộc.

## Sẵn sàng là bằng chứng, không phải lời hứa {#readiness-is-evidence-not-a-promise}

Một **mục tiêu ôn tập cá nhân** hữu ích là tổng thể ít nhất 80%, không domain nào dưới
80%, và giải thích được mọi lựa chọn đã chọn cũng như đã loại.
Các ngưỡng này cố ý được đặt thận trọng để tự kiểm tra, không phải tiêu chí
đậu chính thức hay dự đoán thống kê.

- [ ] Tôi giải thích được sáu domain mà không nhầm tính năng với quản trị.
- [ ] Tôi đã hoàn thành cả sáu lab hoặc ghi lại phương án thay thế do giới hạn quyền sử dụng.
- [ ] Tôi cho thấy được một test fail với cách triển khai sai và pass sau khi sửa.
- [ ] Tôi phân biệt được client, session, environment, context và permissions.
- [ ] Tôi biết giới hạn hiện tại của exclusion và bộ lọc code công khai.
- [ ] Tôi đã làm bài đánh giá thực hành chính thức và xem phần giải thích.
- [ ] Tôi trả lời được ví dụ mới, không chỉ nhận ra chữ cái đáp án đã thuộc.
- [ ] Tôi đã xem lại mục tiêu thi chính thức và hướng dẫn của kỳ thi đã đặt.

Làm lại cùng một bộ câu hỏi đo cả trí nhớ lẫn mức hiểu.
Hãy đổi tình huống, giảng lại quy tắc thành lời, và dùng bài đánh giá chính thức
để tránh tự tin giả tạo.

## Khi luyện tập và khi thi {#during-practice-and-the-exam}

Xác định người thực hiện, client/environment, kết quả mong muốn, ranh giới quyền,
và câu hỏi đang hỏi hành động **đầu tiên**, **tốt nhất** hay **hai** hành động.
Đừng tự thêm dữ kiện không có trong tình huống.
Với câu chọn nhiều, hãy chọn đúng số lượng được yêu cầu.
Chỉ dùng các tùy chọn điều hướng và xem lại mà giao diện thi thật cho phép;
một số phần có thể có quy tắc khác.

Dùng [bản demo trải nghiệm thi](https://GHCertDemo.starttest.com) chính thức
trước buổi thi. Đừng tìm kiếm hay phát tán câu hỏi thi được ghi nhớ lại.
