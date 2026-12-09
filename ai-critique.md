# AI Critique — HW06 API Testing (SV 23120229, đề §10)

> **[NHÁP AI — SV VIẾT LẠI]** Đoạn dưới do AI (Claude Code, chat B) soạn để gợi ý. Đề §10 yêu cầu sinh viên tự viết, nên SV **viết lại theo lời mình** (200–300 từ), giữ hoặc bỏ luận điểm tùy ý, rồi xóa nhãn này.
>
> Số từ của đoạn nháp: xem dòng cuối (đếm bằng `_tools/HW06/count_words.py`).

## Đoạn nháp

<!-- CRITIQUE-START -->
AI sai nhiều nhất ở chỗ tài liệu im lặng. Ở API đăng nhập, prompt bước gộp yêu cầu loại các ý tưởng chưa có oracle. Kết quả là AI vừa bỏ ý tưởng, vừa tự gán expected nghe hợp lý: bắt buộc trường `name`, cho tài khoản mới role `user`, ép body lỗi dùng `error` dù giả định A2 cho phép `message`. Audit phải đánh hai case INVALID và bảy case INCOMPLETE. Lỗi này một phần do prompt của chúng tôi, nhưng nó cho thấy mô hình thích điền chỗ trống hơn là nói "không biết". Ở API 2 và 3, khi prompt cho phép đánh dấu case quan sát, tỉ lệ lỗi giảm rõ.

AI cũng thiếu ở các kịch bản cần nghĩ về lịch sử và đồng thời. Nó coi trạng thái đơn "không nhớ quá khứ", thử token user chỉ ở cạnh đầu tiên, và chỉ xét race của cùng một người. Chính các case tôi thêm đã lộ ra hai bug mới: chấp nhận scheme `Token`, và hủy cùng lúc với admin đổi trạng thái dẫn tới lost update. AI không thấy vì nó làm việc từ đặc tả, chọn một đại diện cho mỗi lớp, và không có trải nghiệm vận hành.

Điểm đáng lo nhất là khi AI tự audit sản phẩm của chính nó: API 3 có 66/70 case VALID và không case INVALID nào, một kết quả quá đẹp. Nguyên tắc tôi rút ra là AI nên sinh bản đầu và viết công cụ, còn con người phải chốt oracle trước khi sinh, kiểm mẫu những gì AI tự chấm là đúng, và không bao giờ sửa expected cho khớp hệ thống.
<!-- CRITIQUE-END -->

## Luận điểm và bằng chứng (để SV chọn khi viết lại)

| Luận điểm | Bằng chứng |
|---|---|
| Prompt bước 5 của API 1 loại case chưa có oracle, dẫn tới expected suy diễn | `ai-draft/api1-login/step5-test-cases.md` (mục Prompt, dòng "Case không có oracle thì không đưa vào bảng"); `audit/api1-login-audit.md` (API1-AI-001, 024 INVALID; E-01) |
| Sửa prompt cho API 2/3 (case `[Quan sát]`) thì lỗi giảm | `ai-draft/api2-cancel/README.md` "Thay đổi prompt so với P02"; INVALID: API 1 là 2/43, API 2 là 1/43, API 3 là 0/70 |
| Assertion chung sai dù bước 4 đã nêu mâu thuẫn | `audit/api1-login-audit.md` §2 (E-01, U-01) |
| AI bỏ sót kịch bản lịch sử/đồng thời/biến thể | `testcases/*-extend-why-missed.md` (API2-EXT-005, 006; API3-EXT-001, 002, 005) |
| Bug chỉ lộ nhờ case extend | `bugs/bug-report.md` BC-07 (API2-EXT-006), BC-11 (API2-EXT-005) |
| AI tự audit dễ dãi | `audit/api3-admin-status-audit.md`: VALID 66, INCOMPLETE 4, INVALID 0 |
| AI phát hiện bug thật khi oracle rõ | 11 bug, 0 lỗi test (`results/execution-summary.md`); BC-01, BC-08, BC-10 có trong bản AI đầu |
| Giới hạn công cụ AI không biết trước | Newman `pm.sendRequest`, JSON reporter (`results/execution-summary.md` §9) |
| Nguyên tắc: chốt oracle trước, không đổi expected theo SUT | `openapi/openapi-audit.md` §B (A1–A15 SV chấp nhận trước khi sinh); `report.md` §2 |

Số từ đoạn nháp (giữa `CRITIQUE-START` và `CRITIQUE-END`): **281**
