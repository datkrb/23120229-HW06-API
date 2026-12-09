# AI Audit Report — HW06 API Testing (đề §9, mẫu AI-02)

| Mục | Giá trị |
|---|---|
| Sinh viên | MSSV 23120229 |
| Mã bài tập | HW06 — API Testing (EShop SUT) |
| Ngày làm bài | 2026-12-03 → 2026-12-09 (Asia/Saigon, +07:00) |
| Công cụ AI đã dùng | [x] Có  [ ] Không — Claude Code (desktop app, model `claude-opus-5-5`) |
| Người lập bản này | AI (Claude Code, chat thực hiện B), bước P08, 2026-12-09 |
| Human review của sinh viên | **[CHỜ SV]** — sinh viên đọc, sửa nếu cần và xác nhận toàn bộ báo cáo này (`review/final-student-checklist.md`) |

## Khai báo

**I use AI tools for the following tasks:**

- phân tích đề và điều phối từng bước (chat A — **không** gộp vào log, xem dưới);
- soạn OpenAPI bản nháp, audit OpenAPI và đề xuất giả định oracle A1–A15. SV đã quyết định chấp nhận cả 15 giả định;
- sinh test case cho 3 API bằng subagent cô lập, 5 bước mỗi API;
- đề xuất nhãn audit VALID/INVALID/INCOMPLETE, sửa case, thêm case extend kèm lý do "vì sao AI bỏ sót" (bản nháp);
- viết generator Postman collection, script helper, chạy Newman, triage, repro bug;
- dựng GitHub Actions CI;
- soạn pseudocode generator, brief sơ đồ (SV tự vẽ) và Agent Skill;
- soạn bug report, body issue và ảnh bằng chứng render từ dữ liệu thật;
- soạn báo cáo, Excel, README, bản nháp AI critique.

| Công cụ | Vai trò | Model |
|---|---|---|
| Claude Code, desktop app — **chat A** (AI điều phối) | Phân tích đề, soạn và gửi prompt P00–P08 cho chat B, đối soát checkpoint, tạo repo public và push, đăng issue khi SV cho phép. Hội thoại chat A **không** gộp vào log này (quy ước two-chat) | Claude (Claude Code) |
| Claude Code, desktop app — **chat B** (thực hiện, lập báo cáo này) | Thực hiện mọi bước kỹ thuật và tài liệu; tự ghi AI log | `claude-opus-5-5` |
| Claude Code **subagent** `general-purpose` (Agent tool, ngữ cảnh trắng, chat B gọi) | Sinh bản test case AI đầu: 5 bước × 3 API | `claude-opus-5-5` |
| Postman (collection v2.1), Newman 6.2.3, htmlextra 1.23.1, GitHub Actions, Node 22, Python, Playwright (headless) | Chạy test, CI, chụp trang, render ảnh/PDF. **Không phải AI** | — |
| LLM-testing tools (Promptfoo, DeepEval, Ragas) | Không dùng | — |

**Nguồn prompt:**

- Prompt P00–P08 cho chat B do **AI điều phối (chat A) soạn**, không phải sinh viên viết tay. Quyết định của SV được chat A chuyển lại trong prompt: chốt 3 API, chấp nhận A1–A15, không dùng Postman cloud, cho phép đăng issue.
- Prompt 15 bước subagent do **chat B soạn** theo yêu cầu P02/P04.
- Một prompt ngắn sinh viên gõ trực tiếp cho chat B trong P05: "cont" (tiếp tục sau khi ngắt một lệnh).

**Log nguyên văn:**

- `ai-log/execution/chat-b/prompt_log.jsonl` là bản chuẩn; `prompt_log.md` là bản để đọc. Prompt từng bước ở `EXEC-P0x-001.prompt.txt`, checkpoint ở `EXEC-P0x-001.checkpoint.md`.
- Bước subagent nằm ở `ai-draft/<api>/stepN-*.md`. Mỗi tệp có prompt nguyên văn, output nguyên văn trích từ transcript và thời gian.
- **Mọi record chat B có `capture_status: partial`.** Phần thiếu ghi trong trường `missing`, thường gồm:
  - phần bao do app thêm quanh prompt;
  - tool call nguyên văn;
  - dòng trạng thái trước lúc ngữ cảnh bị tóm tắt (P05);
  - thông điệp cuối lượt của P06, chỉ có bản tóm tắt.
- Bước "P07" (generator) được gộp vào P06 nên không có log riêng.

## Bảng audit — một hàng mỗi tương tác AI tạo sản phẩm bài (mẫu AI-02 §3)

Nhãn: VALID = dùng nguyên; INCOMPLETE = dùng sau khi sửa; INVALID = loại bỏ. Cột "Con người đã sửa/quyết" chỉ ghi quyết định của **sinh viên**. Phần chat A (AI) sửa thì ghi là AI.

| # | Tương tác | Công cụ / model | Thời gian (+07) | Prompt (nguyên văn) | Output | Dùng vào | Nhãn | Ai sửa / quyết gì |
|---|---|---|---|---|---|---|---|---|
| 1 | EXEC-P00-001 — intake, setup Newman, OpenAPI nháp | chat B, Opus 5.5 | 2026-12-03 09:26 | `prompt_log.md` (P00) | `EXEC-P00-001.checkpoint.md` | `submission-manifest.md`, `openapi/openapi.ai-draft.yaml`, `evidence/setup/` | INCOMPLETE | OpenAPI nháp được audit ở P01 (16 INCOMPLETE). SV chốt bộ 3 API |
| 2 | EXEC-P01-001 — lockout, audit OpenAPI, khung collection | chat B | 2026-12-03 10:37 | `EXEC-P01-001.prompt.txt` | `EXEC-P01-001.checkpoint.md` | `openapi/openapi-audit.md`, `openapi/openapi.yaml`, `postman/` | INCOMPLETE | **SV chấp nhận A1–A15** (2026-12-03). Collection sinh lại ở P05 |
| 3–7 | Subagent API 1, bước 1–5 (partition, lockout state, security, schema, gộp 43 case) | subagent, Opus 5.5 | 2026-12-03 14:58–15:10 | `ai-draft/api1-login/step1…5-*.md` (mục Prompt) | cùng tệp (mục Output), `api1-ai-draft.json` | bản AI đầu API 1 | bước 1–4 VALID làm đầu vào; **bước 5 INCOMPLETE** | Audit: INVALID 2, INCOMPLETE 7. Prompt bước 5 có lỗi (loại case chưa có oracle) |
| 8 | EXEC-P02-001 — điều phối subagent API 1, coverage check | chat B | 2026-12-03 14:56 | `EXEC-P02-001.prompt.txt` | `EXEC-P02-001.checkpoint.md` | `ai-draft/api1-login/` | VALID | — |
| 9 | EXEC-P03-001 — audit + sửa + extend API 1 | chat B | 2026-12-08 10:48 | `EXEC-P03-001.prompt.txt` | `EXEC-P03-001.checkpoint.md` | `audit/api1-login-audit.md`, `testcases/api1-login.*` | INCOMPLETE (nhãn là đề xuất) | **[CHỜ SV]** duyệt nhãn, 8 case extend, đoạn "vì sao AI bỏ sót" |
| 10–14 | Subagent API 2, bước 1–5 (43 case, 11 quan sát) | subagent | 2026-12-08 12:12–12:22 | `ai-draft/api2-cancel/step1…5-*.md` | cùng tệp, `api2-ai-draft.json` | bản AI đầu API 2 | bước 5 INCOMPLETE | Audit: INVALID 1 (dropped), INCOMPLETE 5 |
| 15–19 | Subagent API 3, bước 1–5 (70 case) | subagent | 2026-12-08 12:15–12:26 | `ai-draft/api3-admin-status/step1…5-*.md` | cùng tệp, `api3-ai-draft.json` | bản AI đầu API 3 | bước 5 INCOMPLETE | Audit: INCOMPLETE 4, INVALID 0 (nghi audit dễ dãi) |
| 20 | EXEC-P04-001 — điều phối subagent API 2/3, audit + extend | chat B | 2026-12-08 12:09 | `EXEC-P04-001.prompt.txt` | `EXEC-P04-001.checkpoint.md` | `audit/api2-*`, `audit/api3-*`, `testcases/api2-*`, `testcases/api3-*` | INCOMPLETE (nhãn là đề xuất) | **[CHỜ SV]** duyệt như hàng 9 |
| 21 | EXEC-P05-001 — generator collection, Newman ×2, data-driven, triage, bug candidate | chat B | 2026-12-08 12:51–16:24 | `EXEC-P05-001.prompt.txt` | `EXEC-P05-001.checkpoint.md` | `postman/`, `reports/newman/`, `results/`, `bugs/bug-candidates.md` | INCOMPLETE | Lỗi công cụ tự phát hiện và sửa trước run chính thức (parser `;`, UTF-16, JSON reporter). Không đổi expected. SV nhập "cont" |
| 22 | EXEC-P06-001 — collection CI, workflow, local C1/C2, pseudocode, brief sơ đồ, skill | chat B | 2026-12-08 16:46–17:00 | `EXEC-P06-001.prompt.txt` | `EXEC-P06-001.checkpoint.md` | `.github/`, `ci/`, `generator/`, `skills/` | VALID | Run Actions khớp mô phỏng local. **[SV VẼ]** sơ đồ |
| 23 | EXEC-P08-001 — CI report, bug report + issue, Excel, báo cáo, audit, critique nháp, README, PDF, ZIP | chat B | 2026-12-09 09:22– | `EXEC-P08-001.prompt.txt` | `EXEC-P08-001.checkpoint.md` | `ci/ci-report.md`, `bugs/`, `report.md`, `ai-audit.md`, `ai-critique.md`, `README.md`, `testcases/*.xlsx`, `pdf/` | INCOMPLETE | **[CHỜ SV]** viết lại critique, chốt điểm, xác nhận |

## Tổng kết độ chính xác AI (mẫu AI-02 §4)

| Chỉ số | Số lượng |
|---|---|
| Case AI sinh (bản đầu) | 156 (43 + 43 + 70) |
| VALID (dùng nguyên) | 137 (34 + 37 + 66) — **87.8%** |
| INCOMPLETE (sửa rồi dùng) | 16 (7 + 5 + 4) — 10.3% |
| INVALID | 3 (2 + 1 + 0) — 1.9%. API 1: 2 case sửa thành `ai-fixed`. API 2: 1 case dropped |
| Case AI bỏ sót (thêm bằng extend) | 19 (8 + 6 + 5) |
| Bug thật | 11 (BC-01…BC-11). BC-07 và BC-11 chỉ có nhờ case extend |
| Fail do test (lỗi của bộ test) | 0 |

Nhãn audit là **đề xuất của AI** (chat B), chưa có human review của SV. Tỉ lệ VALID cao (API 3: 66/70) cần SV kiểm mẫu trước khi dùng làm kết luận.

## Kết luận — khi nào nên / không nên dùng AI (mẫu AI-02 §5, nháp 80–150 chữ)

> **[NHÁP AI — SV VIẾT LẠI]**

AI làm tốt phần việc nhiều mà có thể kiểm bằng máy: phân lớp đầu vào, liệt kê chuyển trạng thái, viết generator collection, chạy Newman và đối chiếu số liệu. Nó cũng phát hiện được nhiều bug thật khi oracle rõ. AI yếu ở những chỗ cần phán đoán về oracle. Khi tài liệu im lặng, AI có xu hướng tự đặt expected hợp lý thay vì đánh dấu "chưa có oracle". Khi tự audit sản phẩm của chính nó, AI dễ dãi. Vì vậy AI chỉ nên sinh bản đầu và công cụ. Con người phải chốt giả định oracle trước, duyệt nhãn audit, và quyết định khi oracle không rõ.

## Mandatory Disclosure (mẫu AI-02 §6)

> **[CHỜ SV]** đọc, sửa nếu cần và xác nhận.

> "Test case, Postman collection, script, workflow CI, báo cáo, AI Audit và bản nháp AI Critique của bài này được sinh phiên bản đầu bởi Claude Code (claude-opus-5-5). Tôi đã chốt bộ 3 API, chấp nhận các giả định oracle A1–A15, rà soát nhãn audit và case mở rộng, tự vẽ sơ đồ generator, tự chụp ảnh Postman Console và tự viết AI Critique. Tôi chịu trách nhiệm cuối cùng về bộ test case và toàn bộ bài nộp."

Danh mục không được AI sinh hay bịa (đề §11):

- Ảnh Postman Console có `X-Student-Id` — **[CHỜ SV]** chụp.
- Output Newman — sinh bởi Newman chạy thật, hostname `localhost:3000`, CI chạy trên runner GitHub.
- Sơ đồ generator — **[SV VẼ]**.

## Biểu mẫu Khai báo Sử dụng AI (mẫu AI-03)

| Mục | Nội dung |
|---|---|
| Môn học | CS423 / CSC13003 – Kiểm chứng Phần mềm |
| Mã / tên bài | HW06 — API Testing |
| Cấp độ AI (1–5) | Cấp 4 — AI soạn gần như toàn bộ artifact theo hướng AI-first. Sinh viên định hướng, ra quyết định review và chịu trách nhiệm |
| Ngày | **[CHỜ SV]** ngày ký |
| 1. Công cụ AI đã dùng | Claude Code (desktop app): chat A điều phối, chat B thực hiện, subagent sinh case. Model `claude-opus-5-5` |
| 2. Giai đoạn có dùng AI | [x] brainstorm  [x] outline  [x] viết nháp  [x] phản hồi  [x] sửa chữa  [x] code  [x] phân tích dữ liệu  [x] thiết kế đồ hoạ (chỉ ảnh bằng chứng render từ dữ liệu; **không** vẽ sơ đồ generator)  [ ] khác |
| 3. Prompt chính (xem tệp) | `ai-draft/api2-cancel/step5-test-cases.md` (prompt bước 5 đã sửa), `ai-log/execution/chat-b/EXEC-P05-001.prompt.txt` (thực thi), `EXEC-P06-001.prompt.txt` (CI + generator); đầy đủ ở `prompt_log.md` |
| 4. Phần AI đóng góp | Bản đầu và bản cuối của: `openapi/`, `ai-draft/`, `audit/`, `testcases/`, `postman/`, `results/`, `bugs/`, `ci/`, `.github/`, `generator/pseudocode.md`, `skills/`, `report.md`, `README.md`, `ai-audit.md`; bản nháp `ai-critique.md` |
| 5. Cách rà soát / xác minh | Hai run Newman giống nhau; header được đếm 100%. Mã mong đợi parse từ case JSON (`postman/case-map.md`). Repro từng bug ngoài suite (`evidence/p05/bug-repro-20261208.json`). Mô phỏng CI local, sau đó chạy thật 3 run Actions. Cô lập subagent kiểm bằng quét transcript. **[CHỜ SV]** human review nhãn audit |
| 6. Trích dẫn (IEEE) | [1] Anthropic, "Claude Code (claude-opus-5-5)," [Large language model / agentic coding tool], 2026. [2] Postman, Inc., "Newman 6.2.3 — command-line collection runner." |

## Privacy & Responsible AI Use Checklist (mẫu AI-05)

Chỉ tick mục có căn cứ trong repo. Mục ghi "(SV tự tick)" do sinh viên tự quyết.

**1. Before I use AI**

- [ ] I confirmed the AI Use Category assigned to this assignment. — (SV tự tick)
- [x] I have declared which AI tool(s) I will use in my prompt log. — mọi record JSONL có trường `tool`, `model`
- [ ] I have read the AI Use Agreement for this course. — (SV tự tick)
- [ ] I understand which artifacts MUST NOT be AI-generated. — (SV tự tick; đề §11)

**2. While I am using AI**

- [x] I did not enter personal data of classmates, customers, or patients. — Dữ liệu test dùng tài khoản seed và email `@hw06.test`. Email cá nhân của SV không được gửi ra dịch vụ ngoài. Tác giả commit git dùng email của SV, giữ nguyên theo quyết định 2026-12-09.
- [x] I did not paste copyrighted reading materials wholesale into the AI. — slide chỉ trích ý và số trang (`docs/slide-notes.md`)
- [ ] I did not paste proprietary employer or open-source license-restricted code. — (SV tự tick; mã SUT do giảng viên cung cấp)
- [x] I logged each prompt + AI response into prompt_log.md with timestamp. — `ai-log/execution/chat-b/prompt_log.md` (P00–P08, partial)

**3. Before I submit my work**

- [x] All AI-generated artifacts are tagged in the AI Audit Report. — bảng trên; bản AI đầu ở `ai-draft/`
- [ ] All citations from AI have been verified (sources actually exist). — (SV tự tick)
- [x] All AI-generated code has been executed and tested. — generator chạy lại không đổi byte; 2 run Newman; 3 run CI; dry-run issue
- [ ] My 200–300-word AI Critique is included in the report. — bản nháp AI ở `ai-critique.md`; **[CHỜ SV]** viết lại
- [ ] The Mandatory Disclosure paragraph is at the end of my report. — **[CHỜ SV]** xác nhận đoạn trên
- [x] I attached the AI Use Disclosure Form. — mục AI-03 ở trên (còn ngày ký)
- [ ] I am ready for a 5–7-min random oral defense the week after submission. — (SV tự tick)

**4. Final Statement:** Final responsibility for the accuracy, originality, and integrity of this submission rests with me. Any undisclosed AI use is treated as academic misconduct.

## Chữ ký

| | |
|---|---|
| Sinh viên | MSSV 23120229 |
| Môn học | CS423 / CSC13003 – Kiểm chứng Phần mềm |
| Ngày | **[CHỜ SV]** |
| Chữ ký | **[CHỜ SV]** |
