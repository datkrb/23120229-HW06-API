# Checklist cuối cho sinh viên — HW06 (SV 23120229)

> AI (chat thực hiện B) soạn ở P08, 2026-12-09. Danh sách gom **mọi** việc còn lại của sinh viên từ các checklist `review/p01…p05-student-checklist.md` và các ô chờ trong tài liệu nộp. Bảng ô chờ ở mục C được sinh tự động bằng `_tools/HW06/list_pending.py`.
>
> Làm theo thứ tự. Mỗi mục ghi: việc cần làm, tệp liên quan, cách làm, và **B** (bắt buộc) hoặc **T** (tùy chọn).
>
> AI không làm thay các việc sau: chụp ảnh Postman Console, vẽ sơ đồ, viết critique bản cuối, chốt điểm.

## A. Các bước theo thứ tự

| # | Việc | Tệp | Cách làm | B/T |
|---|---|---|---|---|
| 1 | Báo nhóm bộ 3 API và xác nhận không trùng thành viên nào (đề §5) | `report.md` §1 | Gửi nhóm: login (Pool A), user hủy đơn (Pool B), admin đổi trạng thái đơn (Pool C). Nếu trùng thì báo lại chat A. Xong thì xóa ô [CHỜ SV] ở `report.md` §1 | B |
| 2 | Ảnh Postman Console có `X-Student-Id` (đề §11, AI không chụp thay) | `evidence/screenshots/postman-console-x-student-id.png` | Theo `review/p05-student-checklist.md` §1: bật SUT → Import collection + env → mở Console → chạy `00 Setup / S01` rồi một request case → chụp màn hình có header `X-Student-Id: 23120229` và URL `localhost:3000` | B |
| 3 | (Tùy) Ảnh Collection Runner data-driven | `evidence/screenshots/` | Runner, data file `postman/data/api3-status-domain.json`, folder `DD api3-status-domain` | T |
| 4 | Duyệt audit OpenAPI (36 phần tử) và các bản sửa E1/E2, F1/F2 | `openapi/openapi-audit.md` §A, §E, §F | Đọc verdict, ghi chỗ không đồng ý vào `review/p01-student-checklist.md` và `p03`, `p04` | B |
| 5 | Duyệt nhãn audit API 1: 43 case, assertion chung (AC), case quan sát (023, 035, 036, 039, 040, 041, 043) | `audit/api1-login-audit.md`, `review/p03-student-checklist.md` §1 | Tick hoặc ghi case không đồng ý. Đề §6.2: SV chịu trách nhiệm bộ case cuối | B |
| 6 | Duyệt nhãn audit API 2: fixture checkout, bỏ case 026, nâng 011/019/027 lên gate, các case VALID | `audit/api2-cancel-audit.md`, `review/p04-student-checklist.md` | Như mục 5 | B |
| 7 | Duyệt nhãn audit API 3, **kiểm mẫu** các case VALID (66/70 VALID, 0 INVALID: nghi dễ dãi), 25 cặp nguồn → đích, câu hỏi 006/010/014 (400 hay cả 409) | `audit/api3-admin-status-audit.md` §2–3, `review/p04-student-checklist.md` | Chọn ngẫu nhiên khoảng 10 case VALID, đối chiếu SRS/A#. Ghi kết quả | B |
| 8 | Duyệt 19 case extend (8 + 6 + 5): expected theo SRS/spec/A#, không theo SUT. (Tùy) tự thêm ít nhất 1 case của chính mình cho mỗi API (đề §6.3 "của chính bạn") | `testcases/*-extend-why-missed.md` | Đọc bảng, tick. Nếu thêm case: báo chat A để sinh lại collection và chạy lại | B (thêm case: T) |
| 9 | **Viết lại "vì sao AI bỏ sót"** của 3 API theo lời mình | `testcases/api1-login-extend-why-missed.md`, `api2-…`, `api3-…` | Giữ bằng chứng, viết lại phần giải thích. Lưu ý nêu trung thực phần lỗi do prompt (bước 5 API 1) | B |
| 10 | Duyệt phân loại bug: 59 Fail → 11 bug, 0 lỗi test; mức độ đề xuất; cách hiện thực lệch mô tả case | `bugs/bug-report.md`, `results/execution-summary.md` §5–§9, `review/p05-student-checklist.md` §2–3 | Đọc repro, expected/actual; so với report HTML `reports/newman/p05-run1-20261208-1605.html` | B |
| 11 | Sau khi chat A đăng 10 issue: kiểm issue trên `datkrb/SUT_Issue`, có ảnh trang issue trong `evidence/issues/github/` và link trong `bugs/bug-report.md` | `bugs/bug-report.md` | Nhắc chat A chạy `publish_issues.py publish`, sau đó chụp trang issue (đề §14: ảnh trang GitHub Issues) | B |
| 12 | **Vẽ sơ đồ AI test generator** (tự thiết kế; công cụ vẽ nào cũng được; không dùng AI sinh sơ đồ) | `generator/diagram.png`, brief `generator/diagram-brief.md` | Vẽ đủ thành phần T1–T17, luồng 1–9, điểm duyệt H1–H5. Lưu PNG, xóa ô [SV VẼ] ở `report.md` §10 | B |
| 13 | (Tùy) Video demo Agent Skill (YouTube) sinh test cho 1 API | `skills/api-test-generation-postman/` | Quay màn hình dùng skill. Gắn link vào `report.md` §10 và `README.md` | T |
| 14 | **Viết lại AI Critique** 200–300 từ theo lời mình | `ai-critique.md` | Dùng bảng luận điểm. Thay đoạn nháp, xóa nhãn [NHÁP AI — SV VIẾT LẠI], chạy `python -I -X utf8 _tools/HW06/count_words.py HW06/ai-critique.md` | B |
| 15 | Viết lại đoạn "Kết luận khi nào nên / không nên dùng AI" (80–150 chữ) | `ai-audit.md` | Thay đoạn nháp | B |
| 16 | Đọc và xác nhận `ai-audit.md`: Mandatory Disclosure, AI-03 (ngày ký), AI-05 (tick các mục "(SV tự tick)"), chữ ký | `ai-audit.md` | Sửa nếu cần, điền ngày, xóa các ô [CHỜ SV] | B |
| 17 | **Chốt điểm tự đánh giá** (cột "SV chốt") | `README.md` | Điểm AI đề xuất 89/100 chỉ để tham khảo. Điểm tổng (3 chữ số) dùng cho tên ZIP | B |
| 18 | Báo chat A để sinh lại PDF, git log và ZIP bản cuối với điểm đã chốt | `pdf/`, `git-log.txt`, `D:/KI7/testing/HW06-submission/` | Chat A/B chạy lại `_tools/HW06/render_pdfs.py`, `export_git_log.py`, `package_submission.py <điểm>` | B |
| 19 | Kiểm ZIP cuối: tên `23120229_HW06_AI_API_<điểm>.zip`, `package-qa.json` đạt, giới hạn Moodle (≤ 20 tệp, ≤ 20 MB/tệp) | `HW06-submission/` | Mở `contents.txt`, `package-qa.json` | B |
| 20 | Nộp Moodle đúng hạn (đề §17: thiếu tài liệu bắt buộc = 0 điểm) | — | Upload ZIP | B |
| 21 | Chuẩn bị oral defense 5–7 phút (đề §13) | `report.md`, `generator/pseudocode.md` | Ôn pipeline, lỗi prompt bước 5, ví dụ bug, CI | T |

## B. Đã có quyết định (không cần làm lại)

| Việc | Quyết định |
|---|---|
| Giả định oracle A1–A15 | SV chấp nhận cả 15 (2026-12-03) |
| Bộ 3 API | SV chốt (2026-12-03); còn phải xác nhận không trùng nhóm (mục 1) |
| Postman cloud (workspace, monitor, mock) | Không dùng (SV quyết định 2026-12-08; `postman/features.md` dòng 19–21) |
| Đăng issue | SV cho phép chat A đăng sau khi kiểm trùng (2026-12-08) |
| BC-11 / API2-EXT-005, API3-EXT-002, API1-AI-013, report `.json.gz` | Chat A quyết (2026-12-08; `results/execution-summary.md` §9) |
| Email tác giả commit, JWT trong report Newman gốc | Giữ nguyên (chat A, 2026-12-09) |

## C. Ô chờ trong tài liệu nộp (tự động)

<!-- PENDING-START -->
Sinh lúc 2026-12-09T09:35:27+07:00 bằng `_tools/HW06/list_pending.py`. **Tổng: 28 ô.**

| Tệp:dòng | Ô | Ngữ cảnh |
|---|---|---|
| `README.md:81` | [CHỜ A ĐĂNG] | - Issue: `datkrb/SUT_Issue` — BC-02 trùng issue số 44 (HW05); 10 issue mới **[CHỜ A ĐĂNG]** (link điền vào `bugs/bug-report.md` sau khi đăng). |
| `report.md:5` | [CHỜ SV] | > Các ô **[CHỜ SV]** / **[SV VẼ]** là việc sinh viên phải tự làm. Danh sách đầy đủ ở `review/final-student-checklist.md`. |
| `report.md:5` | [SV VẼ] | > Các ô **[CHỜ SV]** / **[SV VẼ]** là việc sinh viên phải tự làm. Danh sách đầy đủ ở `review/final-student-checklist.md`. |
| `report.md:37` | [CHỜ SV] | - **[CHỜ SV]** xác nhận bộ ba không trùng với thành viên nhóm (đề §5). |
| `report.md:68` | [CHỜ SV] | - **[CHỜ SV]** duyệt nhãn audit, case extend và các đoạn "vì sao AI bỏ sót" (`review/final-student-checklist.md`). |
| `report.md:77` | [CHỜ SV] | - **[CHỜ SV]** ảnh Postman Console thể hiện header (`evidence/screenshots/postman-console-x-student-id.png`; đề §11, AI không chụp thay). |
| `report.md:141` | [CHỜ SV] | Audit API 3 có 0 INVALID trên 70 case: tỉ lệ VALID cao bất thường, xem §11 bài học 3. **[CHỜ SV]** kiểm lại một mẫu case VALID của API 3. |
| `report.md:196` | [CHỜ A ĐĂNG] | - **[CHỜ A ĐĂNG]** Chat A push ảnh rồi đăng 10 issue (SV đã cho phép 2026-12-08). Sau đó chụp trang issue → `evidence/issues/github/` và điền link vào |
| `report.md:246` | [SV VẼ] | - **Sơ đồ:** `generator/diagram.png` — **[SV VẼ]** theo [`generator/diagram-brief.md`](generator/diagram-brief.md). Đề §11 yêu cầu sơ đồ tự vẽ; AI khô |
| `report.md:251` | [CHỜ SV] | - **Video demo:** tùy chọn, **[CHỜ SV]** quyết định có quay hay không. |
| `report.md:286` | [SV VẼ] | / Sơ đồ + pseudocode generator / `generator/diagram.png` **[SV VẼ]**, `generator/pseudocode.md` / |
| `ai-audit.md:10` | [CHỜ SV] | / Human review của sinh viên / **[CHỜ SV]** — sinh viên đọc, sửa nếu cần và xác nhận toàn bộ báo cáo này (`review/final-student-checklist.md`) / |
| `ai-audit.md:61` | [CHỜ SV] | / 9 / EXEC-P03-001 — audit + sửa + extend API 1 / chat B / 2026-12-08 10:48 / `EXEC-P03-001.prompt.txt` / `EXEC-P03-001.checkpoint.md` / `audit/api1-l |
| `ai-audit.md:64` | [CHỜ SV] | / 20 / EXEC-P04-001 — điều phối subagent API 2/3, audit + extend / chat B / 2026-12-08 12:09 / `EXEC-P04-001.prompt.txt` / `EXEC-P04-001.checkpoint.md |
| `ai-audit.md:66` | [SV VẼ] | / 22 / EXEC-P06-001 — collection CI, workflow, local C1/C2, pseudocode, brief sơ đồ, skill / chat B / 2026-12-08 16:46–17:00 / `EXEC-P06-001.prompt.tx |
| `ai-audit.md:67` | [CHỜ SV] | / 23 / EXEC-P08-001 — CI report, bug report + issue, Excel, báo cáo, audit, critique nháp, README, PDF, ZIP / chat B / 2026-12-09 09:22– / `EXEC-P08-0 |
| `ai-audit.md:85` | [NHÁP AI — SV VIẾT LẠI] | > **[NHÁP AI — SV VIẾT LẠI]** |
| `ai-audit.md:91` | [CHỜ SV] | > **[CHỜ SV]** đọc, sửa nếu cần và xác nhận. |
| `ai-audit.md:97` | [CHỜ SV] | - Ảnh Postman Console có `X-Student-Id` — **[CHỜ SV]** chụp. |
| `ai-audit.md:99` | [SV VẼ] | - Sơ đồ generator — **[SV VẼ]**. |
| `ai-audit.md:108` | [CHỜ SV] | / Ngày / **[CHỜ SV]** ngày ký / |
| `ai-audit.md:113` | [CHỜ SV] | / 5. Cách rà soát / xác minh / Hai run Newman giống nhau; header được đếm 100%. Mã mong đợi parse từ case JSON (`postman/case-map.md`). Repro từng bug |
| `ai-audit.md:139` | [CHỜ SV] | - [ ] My 200–300-word AI Critique is included in the report. — bản nháp AI ở `ai-critique.md`; **[CHỜ SV]** viết lại |
| `ai-audit.md:140` | [CHỜ SV] | - [ ] The Mandatory Disclosure paragraph is at the end of my report. — **[CHỜ SV]** xác nhận đoạn trên |
| `ai-audit.md:152` | [CHỜ SV] | / Ngày / **[CHỜ SV]** / |
| `ai-audit.md:153` | [CHỜ SV] | / Chữ ký / **[CHỜ SV]** / |
| `ai-critique.md:3` | [NHÁP AI — SV VIẾT LẠI] | > **[NHÁP AI — SV VIẾT LẠI]** Đoạn dưới do AI (Claude Code, chat B) soạn để gợi ý. Đề §10 yêu cầu sinh viên tự viết, nên SV **viết lại theo lời mình** |
| `generator/diagram-brief.md:7` | [SV VẼ] | **Ảnh sơ đồ:** `generator/diagram.png` — **[SV VẼ]** |
<!-- PENDING-END -->
