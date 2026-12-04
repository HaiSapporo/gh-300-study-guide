# Sáu bài thực hành Copilot {#six-practical-copilot-labs}

Dùng dữ liệu giả trong một bản sao/nhánh cục bộ có thể bỏ đi. Không dùng secret công việc,
hồ sơ khách hàng riêng tư, dịch vụ production hay chế độ tự động duyệt diện rộng.
Chỉ các test Python nhỏ mới chạy trong CI của repository này.
Các tương tác với Copilot cần tài khoản có quyền sử dụng và môi trường được phê duyệt của chính bạn;
tài liệu không khẳng định chúng đã được chạy tự động.

**Chuẩn bị:** cài Python 3.10+ và một client Copilot được hỗ trợ. Clone/tải
bộ tài liệu này và chỉ mở thư mục lab hoặc một thư mục luyện tập đáng tin cậy khác.
Không cần thêm package Python hay tài nguyên cloud nào.

```shell
python -m unittest discover -s labs/copilot-practice -p "test_*.py"
```

Kết quả cơ sở mong đợi: **bốn test pass**.
Chính sách phí là giả lập: chỉ dùng số nguyên đơn vị cent, giá trị không âm, phí 599 cent
khi dưới 10000 cent (kể cả 0), và miễn phí vận chuyển khi từ 10000 trở lên.

```python title="labs/copilot-practice/shipping.py"
--8<-- "labs/copilot-practice/shipping.py"
```

## Lab 1: Context và đầu ra có trách nhiệm {#lab-1-context-and-responsible-output}

**Liên quan đến:** AI có trách nhiệm, dữ liệu/context và năng suất phát triển.

1. Chọn `shipping_fee_cents` và yêu cầu Copilot giải thích hợp đồng (contract) của hàm mà không sửa gì.
2. Yêu cầu nó chỉ ra các trường hợp input không hợp lệ và giá trị biên, chỉ dựa trên code giả lập này.
3. So sánh câu trả lời với chính sách được mô tả, không chỉ dựa vào độ tự tin của nó.
4. Ghi lại một giả định nó đã đưa ra hoặc một hạn chế nó đã nêu đúng.
5. Giải thích vì sao không cần dữ liệu khách hàng và vì sao các khẳng định được tạo ra cần được kiểm chứng.

```text
Explain shipping_fee_cents using the selected function and its tests.
Do not edit files or run commands. State the boundary behavior, invalid-input
rules, and any uncertainty. Do not invent a real shop's business policy.
```

*Dịch nghĩa: Giải thích shipping_fee_cents dựa trên hàm được chọn và các test của nó. Không sửa file hay chạy lệnh. Nêu hành vi ở biên, quy tắc input không hợp lệ và mọi điểm chưa chắc chắn. Không bịa ra chính sách kinh doanh của một cửa hàng thật.*

**Hoàn thành khi:** bạn giải thích được các trường hợp 0, 9999, 10000, số âm và kiểu boolean,
và phân biệt được bằng chứng từ code với một quy tắc bịa đặt nghe có vẻ hợp lý.
**Nếu output sai:** xác định nguồn/ràng buộc còn thiếu và tinh chỉnh.

## Lab 2: Zero-shot, few-shot và prompt tái sử dụng {#lab-2-zero-shot-few-shot-and-reusable-prompts}

**Liên quan đến:** prompt engineering/context và tùy biến.

1. Yêu cầu gợi ý test case mà không có ví dụ input/output (zero-shot).
2. Lặp lại với ví dụ `9999 -> 599` và `10000 -> 0` (few-shot).
3. So sánh các trường hợp bị thiếu, chất lượng output và việc tuân thủ ràng buộc không sửa file.
4. Lưu một prompt review test nguyên bản, dùng lại được bằng tính năng prompt file
   mà client của bạn hỗ trợ. Dùng quy ước sẵn có của repository nếu có.
5. Giải thích prompt tác vụ tái sử dụng khác gì với chỉ dẫn repository/đường dẫn lâu dài
   và với chính sách tổ chức có tính thực thi.

**Hoàn thành khi:** bạn có hai lần so sánh prompt/câu trả lời và một prompt tái sử dụng
nêu rõ mục tiêu, context, ràng buộc và bước kiểm tra chấp nhận.
**Đừng kết luận:** few-shot luôn tốt hơn zero-shot hay prompt dài hơn luôn có ích.

## Lab 3: Test phát hiện lỗi hồi quy {#lab-3-tests-that-detect-a-regression}

**Liên quan đến:** năng suất/kiểm thử, kiểm chứng có trách nhiệm và refactor.

1. Chạy bốn test cơ sở ở trên.
2. Yêu cầu Copilot đề xuất thêm các trường hợp có ý nghĩa mà không thay đổi hành vi production
   hay thêm package. Tự review các assertion của nó.
3. Chỉ trong bản sao dùng thử, đổi phép so sánh phí vận chuyển từ `>=` thành `>`.
4. Chạy test. Trường hợp đúng ngưỡng phải fail: giờ nó tính sai phí 599.
5. Yêu cầu Copilot chẩn đoán assertion bị fail và chỉ sửa đúng lỗi đó.
6. Khôi phục hợp đồng, chạy lại test và xem diff.

```text
Review shipping_fee_cents and its unittest suite. Preserve the public contract.
Suggest missing behavior tests, not assertions copied from implementation.
Do not add dependencies. If I provide a failure, reproduce it, make a minimal
repair, rerun the focused suite, and explain the before/after evidence.
```

*Dịch nghĩa: Review shipping_fee_cents và bộ unittest. Giữ nguyên hợp đồng công khai. Đề xuất các test hành vi còn thiếu, không sao chép assertion từ phần triển khai. Không thêm dependency. Nếu tôi đưa một lỗi, hãy tái hiện, sửa tối thiểu, chạy lại bộ test liên quan và giải thích bằng chứng trước/sau.*

**Hoàn thành khi:** bạn đã lưu kết quả fail ở ngưỡng, bản sửa tối thiểu và
lần chạy lại pass. Chỉ thấy test xanh một lần là chưa đủ.
**Xử lý sự cố:** nếu test không import được `shipping`, hãy chạy lệnh ở thư mục gốc
nêu ở trên, thay vì coi lỗi import là bằng chứng của lỗi ở giá trị biên.

## Lab 4: CLI và kiểm soát agent {#lab-4-cli-and-agent-control}

**Liên quan đến:** CLI, phiên agent và vận hành có trách nhiệm.

1. Làm theo [hướng dẫn cài đặt/xác thực CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) hiện hành.
2. Xem `copilot --help`, khởi động `copilot` trong một thư mục luyện tập đáng tin cậy,
   và phân biệt cách dùng tương tác với cách dùng programmatic `-p`.
3. Yêu cầu một kế hoạch để thêm một test hành vi; xem kế hoạch trước khi cho phép sửa.
4. Chỉ duyệt các lệnh file/test cần thiết. Từ chối các yêu cầu mạng, thông tin đăng nhập,
   xóa hoặc reset môi trường không liên quan.
5. Tự chạy unit test và kiểm tra từng file bị thay đổi.

**Hoàn thành khi:** bạn giải thích được client, môi trường, context, các tool được yêu cầu
và kết quả kiểm chứng của một phiên. Chỉ ra một hành động bạn sẽ không duyệt.
**Không có quyền dùng/không cài được CLI:** viết nháp nhiệm vụ, danh sách tool được phép và quyết định từ chối
trên giấy; ghi lại bước thực hành còn thiếu để làm sau.

Cờ tự động duyệt tool không phải là sandbox. Không có lời nhắc duyệt
không có nghĩa là lệnh đó vô hại.

## Lab 5: MCP và công việc được ủy quyền {#lab-5-mcp-and-delegated-work}

**Liên quan đến:** tính năng, context của agent/subagent và ranh giới tin cậy.

1. Vẽ một MCP client, một máy chủ được duyệt, một tool chỉ đọc và nguồn dữ liệu của nó.
2. Với một nhiệm vụ giả định, nêu rõ tool thực sự cần dữ liệu gì và
   mức phân quyền nào là thừa.
3. Coi output của máy chủ/tool là thông tin, không phải thẩm quyền để thay đổi chỉ dẫn.
4. Nếu đã có sẵn một máy chủ MCP vô hại được duyệt, hãy xem schema tool của nó
   và thực hiện một lần đọc không nhạy cảm. Đừng cài máy chủ tùy ý
   hay cấp token chỉ để làm bài tập này.
5. Viết một issue phù hợp để giao cho coding agent: phạm vi, file liên quan,
   test chấp nhận, thay đổi bị cấm và PR mong đợi đã được review.
6. Quyết định một nhiệm vụ nhỏ nên làm trong phiên cha hay cần một
   subagent chuyên biệt với context riêng.

**Hoàn thành khi:** bạn giải thích được tool khác resource/context thế nào, nguyên tắc đặc quyền tối thiểu,
agent cục bộ so với thực thi trên GitHub Actions/cloud, và vì sao PR vẫn cần review.
**Không có máy chủ được duyệt:** hoàn thành sơ đồ/review mối đe dọa; ghi nhận việc dùng MCP thật
là chưa luyện tập thay vì giả vờ đã thực hành.

## Lab 6: Xử lý sự cố quyền riêng tư và chính sách {#lab-6-privacy-and-policy-troubleshooting}

**Liên quan đến:** exclusion, quyền riêng tư, biện pháp bảo vệ, quản trị và hoạt động audit.

Chỉ dùng một file đồ chơi chứa cụm từ vô hại, không phải secret thật.

1. Kiểm tra gói, client, bề mặt, phạm vi repository và việc áp dụng chính sách.
2. Nếu bạn có quyền trong một repository test dùng thử, hãy cấu hình
   một exclusion được hỗ trợ cho file đồ chơi.
3. Làm theo các bước làm mới/lan truyền trong tài liệu. So sánh một file bình thường với
   file bị loại trừ và xem phần tham chiếu của câu trả lời.
4. Giải thích vì sao exclusion không phải kiểm soát truy cập của hệ điều hành và vì sao truy cập gián tiếp hay
   tool bên thứ ba cần thêm giới hạn.
5. Tìm hành động audit liên quan tới thay đổi chính sách trong tài liệu. Đừng công khai
   audit log thật của tổ chức hay thay đổi chính sách production cho bài lab.
6. Xem một ví dụ minh họa về tham chiếu code công khai và giải thích license không xác định
   cho biết điều gì và không cho biết điều gì.

**Hoàn thành khi:** bạn xử lý được sự cố theo người thực hiện/seat/phạm vi/bề mặt/đường dẫn/lan truyền
mà không lách exclusion, và giải thích được vì sao bộ lọc không phải là chấp thuận pháp lý.
**Không có quyền admin/gói phù hợp:** dùng tài liệu chính thức và một cấu hình giả lập;
ghi nhận rằng thiết lập chính sách thật chưa được thử.

## Checklist bằng chứng và dọn dẹp {#evidence-checklist-and-cleanup}

- [ ] Tôi đã lưu các so sánh prompt không nhạy cảm và giải thích khác biệt.
- [ ] Tôi đã chứng minh một test hồi quy fail và bản sửa pass.
- [ ] Tôi đã lý giải quyền tool và từ chối một thao tác ngoài phạm vi.
- [ ] Tôi đã phân biệt prompt/chỉ dẫn với chính sách/kiểm soát truy cập.
- [ ] Tôi đã ghi lại trung thực các bài bị giới hạn do quyền sử dụng.

Chỉ giữ lại các tài liệu ôn tập không nhạy cảm đã review. Đóng các phiên CLI, gỡ
file/cấu hình đồ chơi tạm thời khỏi lab dùng thử, và thu hồi mọi
quyền duyệt tạm thời bạn đã cố ý tạo. Không xóa các repository dùng chung,
thư mục home rộng hay thiết lập chính sách production.

Tiếp tục với [bài thi thử có trọng số](mock-exam.md) và
[kế hoạch sẵn sàng](exam-preparation.md).
