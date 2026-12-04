# Tài liệu ôn tập: GitHub Copilot (GH-300)

> **Lưu ý:**
> Đây là tài liệu ôn tập độc lập gồm ghi chú và sơ đồ nguyên bản, không phải câu hỏi thi chính thức. Tài liệu bám theo [hướng dẫn ôn tập GH-300 trên Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300). Xem [trang chứng chỉ GitHub Copilot](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/) để biết thông tin kỳ thi hiện hành, bài đánh giá thực hành và cách đặt lịch.
>
> *Bản tiếng Việt được dịch từ bản gốc tiếng Anh. Khi có khác biệt, bản tiếng Anh và tài liệu chính thức là chuẩn. Thuật ngữ kỹ thuật (prompt, context, agent, exclusion…) được giữ nguyên tiếng Anh để khớp với đề thi.*

<details markdown="1">
<summary><b>Danh sách tài liệu tham khảo chính thức</b> (bấm để mở)</summary>

- [GH-300 study guide and skills measured](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300)
- [GitHub Copilot certification](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/)
- [GitHub Copilot Fundamentals Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/)
- [GitHub Copilot Fundamentals Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot)

</details>

## Bắt đầu: ôn tập dựa trên bằng chứng

1. Làm theo [kế hoạch ôn tập và sẵn sàng 14 ngày](exam-preparation.md).
2. Dùng [bản đồ bao phủ mục tiêu](objective-map.md) để tìm lỗ hổng ở cả sáu domain.
3. Đọc các chương và bản tóm tắt Microsoft Learn, rồi hoàn thành [sáu bài thực hành](hands-on-labs.md).
4. Trả lời **88 câu hỏi nguyên bản**: [ngân hàng 48 câu nền tảng](practice-questions.md) và [bài thi thử 40 câu có trọng số](mock-exam.md).
5. Theo dõi lỗi sai theo domain và kiểm tra mức sẵn sàng bằng bài đánh giá thực hành chính thức. Tỷ lệ luyện tập không phải điểm quy đổi chính thức hay sự đảm bảo đậu.

**Nguồn được kiểm tra: 22/11/2026.** Tài liệu phân biệt mục tiêu thi công bố
ngày 7/8/2026 với hành vi sản phẩm đang thay đổi. Cụ thể,
exclusion cho agent CLI/IDE được hỗ trợ hiện nay là hàng rào hướng dẫn, không phải
cô lập filesystem. Spark vẫn được nêu trong mục tiêu thi, nhưng trải nghiệm tạo app
trên github.com đã ngừng; đừng lên kế hoạch thực hành Spark mới.

## Nội dung

- [Sử dụng GitHub Copilot có trách nhiệm](responsible-ai.md)
- [Sử dụng các tính năng của GitHub Copilot](copilot-features.md)
- [Hiểu dữ liệu và kiến trúc](data-architecture.md)
- [Áp dụng prompt engineering và xây dựng context](prompt-engineering.md)
- [Nâng cao năng suất phát triển](productivity.md)
- [Cấu hình quyền riêng tư, exclusion và biện pháp bảo vệ](privacy-safeguards.md)
- [Tóm tắt GitHub Copilot Fundamentals Phần 1](learning-path-part-1.md)
- [Tóm tắt GitHub Copilot Fundamentals Phần 2](learning-path-part-2.md)
- [Luyện tập với 48 câu hỏi tình huống nguyên bản](practice-questions.md)

## Các kỹ năng được đánh giá

| Domain chính thức | Trọng số |
| --- | ---: |
| Sử dụng GitHub Copilot có trách nhiệm | 15-20% |
| Sử dụng các tính năng của GitHub Copilot | 25-30% |
| Hiểu dữ liệu và kiến trúc của GitHub Copilot | 10-15% |
| Áp dụng prompt engineering và xây dựng context | 10-15% |
| Nâng cao năng suất phát triển với GitHub Copilot | 10-15% |
| Cấu hình quyền riêng tư, content exclusion và biện pháp bảo vệ | 10-15% |

## Bản đồ ôn tập Microsoft Learn

Hai lộ trình chính thức gồm 15 module với khoảng 519 phút học. Các bản tóm tắt Phần 1 và Phần 2 ở đây đi theo từng module theo thứ tự, nhấn mạnh ranh giới sản phẩm và chi tiết quản trị, và dẫn về các bài tập chính thức. Dùng sáu chương theo domain thi để ôn tập trọng tâm, rồi hoàn thành nội dung và bài thực hành trên Microsoft Learn.

| Mục tiêu ôn tập | Bản tóm tắt trong tài liệu | Tài nguyên Microsoft Learn chính thức |
| --- | --- | --- |
| Khái niệm cốt lõi, prompting, quản trị, SDLC và test | [Tóm tắt Phần 1](learning-path-part-1.md) | [GitHub Copilot Fundamentals Part 1](https://learn.microsoft.com/en-us/training/paths/copilot/) |
| Agent, MCP, review, JavaScript và Python | [Tóm tắt Phần 2](learning-path-part-2.md) | [GitHub Copilot Fundamentals Part 2](https://learn.microsoft.com/en-us/training/paths/gh-copilot-2/) |
| Vận hành có trách nhiệm | [Chương AI có trách nhiệm](responsible-ai.md) | [Responsible AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/) |
| Áp dụng Copilot trong SDLC | [Chương năng suất](productivity.md) | [Developer use cases for AI with GitHub Copilot](https://learn.microsoft.com/en-us/training/modules/developer-use-cases-for-ai-with-github-copilot/) |
| Tạo và review test | [Quy trình kiểm thử](productivity.md#testing-workflow) | [Develop unit tests using GitHub Copilot tools](https://learn.microsoft.com/en-us/training/modules/develop-unit-tests-using-github-copilot-tools/) |
| Kiểm tra mức sẵn sàng | [Bài thi thử có trọng số](mock-exam.md) và [kế hoạch sẵn sàng](exam-preparation.md) | [Bài đánh giá thực hành GitHub Copilot chính thức](https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/practice/assessment?assessment-type=practice) |

> **Mẹo:**
> Tài liệu phản ánh danh sách kỹ năng của bài thi tiếng Anh tính đến ngày 7/8/2026. Hãy xem [skills measured](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300) hiện hành trước khi đặt lịch thi.

## Kiểm tra trên máy

Bài lab Python chỉ dùng thư viện chuẩn. Tài liệu và nội dung học
được kiểm tra trên pull request; thay đổi đã kiểm tra trên nhánh main sẽ được deploy lên Pages.

```shell
python -m unittest discover -s labs/copilot-practice -p "test_*.py"
python scripts/validate_study_material.py
python -m pip install -r requirements.txt
mkdocs build --strict
python scripts/check_site.py
```

CI cũng chứng minh test ngưỡng phát hiện được một lỗi hồi quy có kiểm soát trong một
bản sao tạm thời cô lập; nó không bao giờ để lại phần triển khai lỗi trong lab.

<div class="product-visual certification-badge">
	<a href="https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/"><img src="https://raw.githubusercontent.com/Cloud2BR-MSFTLearningHub/GH-300StudyGuide/main/docs/assets/images/github-copilot-certification.svg" alt="Huy hiệu chứng chỉ GitHub Copilot chính thức từ Microsoft Learn" /></a>
	<p class="visual-caption">Nguồn ảnh: <a href="https://learn.microsoft.com/en-us/credentials/certifications/github-copilot/">Microsoft Learn, chứng chỉ GitHub Copilot</a>.</p>
</div>
