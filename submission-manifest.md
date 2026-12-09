# HW06 — Submission manifest (API Testing)

Lập ở P00 (chat thực hiện B) ngày 2026-12-03, Asia/Saigon. Nguồn: đề `2026.HW06.API Testing_En.pdf` (8 trang vật lý, đọc toàn bộ; text trang `_tools/HW06/work/sources/paged/HW06.txt`), quy định chung `___2026.Homework.Policies.md`, template `template/[AI-02]`, `[AI-03]`, `[AI-05]`. Đối chiếu với phân tích của chat A `docs/assignment-analysis.md` (sai lệch ở cuối tệp).

- SV: MSSV `23120229`. Exercise ID: `HW06-AI` (đề §1 tr.1).
- Bộ 3 API (SV chốt 2026-12-03): API 1 Pool A `POST /api/login` (FR-02); API 2 Pool B `PUT /api/orders/:id/cancel` (FR-10, FR-11); API 3 Pool C `PUT /api/admin/orders/:id/status` (FR-18, FR-10).
- Mức: **bắt buộc** = đề/quy định dùng "must/required/mandatory" hoặc liệt kê trong "Required contents"; **khuyến khích** = "encouraged/as many as you reasonably can"; **tùy chọn** = "optionally".
- Trạng thái: `chưa làm`, `đang làm`, `xong (AI)` = AI đã tạo, chờ SV review, `xong` = có bằng chứng + SV xác nhận, `SV làm` = chỉ SV được làm.

## 1. Yêu cầu theo mục đề

| ID | Yêu cầu | Nguồn §/trang | Sản phẩm dự kiến | Mức | Trạng thái |
|---|---|---|---|---|---|
| M01 | AI-first: dẫn AI qua **từng bước** kỹ thuật, không 1 prompt chung | §2 tr.1 | prompt từng bước trong AI log | bắt buộc | xong (AI): 5 prompt riêng/API × 3 API + P00–P08 từng bước (`ai-draft/*/step*.md`, `ai-log/`) |
| M02 | Human review mọi kết quả AI; không nộp output thô | §2 tr.1–2 | bảng audit + bản sửa + checklist SV | bắt buộc | AI soạn + đề xuất nhãn; **SV duyệt**: `review/final-student-checklist.md` mục 4–10 |
| M03 | Log đầy đủ quá trình dùng AI; khuyến khích Agent Skill tự động hóa | §2 tr.2 | `ai-log/execution/chat-b/` | bắt buộc (log) | xong (AI, partial): EXEC-P00…P06, P08 + 15 bước subagent (`ai-log/execution/chat-b/`, `ai-draft/`); skill `skills/api-test-generation-postman/` |
| M04 | Toàn bộ quy trình viết dạng text (Markdown) | §2 tr.2; Policies "File Format" | các `.md` | bắt buộc | xong |
| M05 | SUT EShop, spec `api_specification.md`, SEC-01…SEC-07 | §4 tr.2–3 | `evidence/setup/api-contract.md` | bối cảnh | xong (AI) P00 |
| M06 | Chọn 3 API, mỗi API 1 pool A/B/C (không Pool D); không trùng bộ ba với thành viên nhóm | §5 tr.3–4 | bảng chọn API trong report | bắt buộc | đã chốt; **SV xác nhận không trùng nhóm** |
| M07 | Mỗi API: AI sinh test case từng bước, mục tiêu **≥35/API**; phủ domain partition mọi tham số, state transition (FR-10 + hủy), security SEC-01…07 (SQLi, IDOR, role escalation), schema validation | §6.1 tr.4 | `ai-draft/` bản AI đầu nguyên văn ×3 | bắt buộc | xong (AI): API 1 43, API 2 43, API 3 70 case (`ai-draft/`), 5 bước/API |
| M08 | Audit: gắn VALID/INVALID/INCOMPLETE + lý do; sửa case sai/thiếu | §6.2 tr.4 | bảng audit ×3 + bản sửa | bắt buộc | xong nháp AI: V/I/INC API1 34/2/7, API2 37/1/5, API3 66/0/4 (`audit/`); **SV duyệt** (checklist cuối mục 5–7) |
| M09 | Extend: **≥5 case/API** tự thêm (nhất là security/state) + giải thích vì sao AI bỏ sót | §6.3 tr.4 | bảng extend ×3 | bắt buộc | xong nháp AI: 8/6/5 case extend + "vì sao AI bỏ sót" (`testcases/*-extend-why-missed.md`); **SV viết lại** lý do (mục 9) |
| M10 | Execute bằng Postman + Newman; **mọi request** có `X-Student-Id: 23120229` (pre-request script); Newman/HTML report | §6.4 tr.4 | collection `.json`, environment, Newman HTML | bắt buộc | xong (AI) P05: 174 case, 2 run (102/59/13, 1045 request, 100% header); HTML `reports/newman/p05-run1-20261208-1605.html`. Ảnh Console: **SV chụp** |
| M11 | Bug thật (kể cả bug AI bỏ sót) → Markdown + GitHub Issues, **mỗi issue có ảnh** | §6.5 tr.5 | `bug-report.md` + issue | bắt buộc | xong: `bugs/bug-report.md` 11 bug; 10 issue đã đăng số 47–56 (chat A, 2026-12-09), BC-02 trùng issue số 44; verify P09 10/10; receipts `bugs/issues/publication-receipts.json`; **SV đọc lại issue đã đăng** |
| M12 | Dùng càng nhiều tính năng Postman càng tốt (workspace, collection, variables, environment, data-driven Collection Runner + data file, monitor, mock server) và **liệt kê** trong report | §6 tr.5 | danh sách feature + bằng chứng | khuyến khích dùng; liệt kê bắt buộc (§14) | xong (AI): `postman/features.md` 24 mục; cloud không dùng (SV quyết 2026-12-08) |
| M13 | CI/CD: đưa test API vào pipeline (vd Newman trên GitHub Actions); CI report ngắn: cấu hình + 2 run, ảnh + link; 2 commit mẫu: 1 run all-pass, 1 run có 1 case fail | §6 tr.5; §14 tr.7 | `.github/workflows/*.yml`, `ci-report.md` | bắt buộc | xong: workflow + 3 run Actions (success / failure 1 case / success), `ci/ci-report.md`, ảnh `evidence/ci/` |
| M14 | Thiết kế AI-driven API test generator: **sơ đồ tự vẽ** + pseudocode | §7 tr.5; §11 tr.6 | PNG/Mermaid + `.md`/`.py` | bắt buộc (10đ) | pseudocode xong (AI); sơ đồ **SV vẽ** (`generator/diagram-brief.md`) |
| M15 | Agent Skill tái dùng + video demo YouTube sinh test cho 1 API | §7 tr.5 | skill + link | khuyến khích | skill xong (AI); video: SV (tùy chọn) |
| M16 | Khai báo công cụ (AI tool, Postman/Newman, LLM-testing tool nếu có) trong AI Audit Report | §8 tr.5 | mục công cụ trong audit | bắt buộc | xong (AI): `ai-audit.md` §Khai báo (AI tool, Postman/Newman, không dùng LLM-testing tool) |
| M17 | AI Audit Report (phụ lục): câu khai báo "I use AI tools for the following tasks" + mỗi tương tác: tên tool, ngày giờ, prompt, output | §9 tr.6; template AI-02 | `ai-audit.md` (+PDF) | bắt buộc | xong nháp AI: `ai-audit.md` (bảng 23 tương tác, AI-03, AI-05); **SV xác nhận + ký** |
| M18 | AI Critique 200–300 từ (AI sai/thiên lệch/thiếu ở đâu, vì sao, nguyên tắc rút ra) | §10 tr.6 | `ai-critique.md` (+PDF) | bắt buộc | nháp AI 281 từ `ai-critique.md` [NHÁP AI — SV VIẾT LẠI]; **SV viết lại** |
| M19 | Anti-cheat: ảnh console pre-request có `X-Student-Id`; Newman output hostname khớp deployment (localhost/127.0.0.1); sơ đồ generator tự vẽ | §11 tr.6 | ảnh console, Newman log | bắt buộc | Newman host localhost:3000 (xong); ảnh Console + sơ đồ: **SV làm** |
| M20 | Commit mỗi bước (generation, audit, extension, execution mỗi API); git log dạng text | §12 tr.6–7; Policies "Git" | `git-log.txt` | bắt buộc | xong: commit từng bước P00–P08; `git-log.txt` |
| M21 | Oral defense 5–7 phút (30% ngẫu nhiên) | §13 tr.7 | — | sự kiện | SV chuẩn bị |
| M22 | Tên ZIP `23120229_HW06_AI_API_<grade>.zip` (grade 3 chữ số 000–100) | §14 tr.7 | ZIP | bắt buộc | bản xem trước `HW06-submission/23120229_HW06_AI_API_XXX.zip`; tên cuối dùng điểm SV chốt |
| M23 | ZIP: report chính (MD + PDF) gồm báo cáo API testing + AI audit | §14 tr.7 | `report.md`, PDF | bắt buộc | xong (AI): `report.md` + `pdf/report.pdf` (bản xem trước, còn ô chờ SV) |
| M24 | ZIP: link repo GitHub public (collection, script, report) | §14 tr.7 | link trong README/report | bắt buộc | xong: https://github.com/datkrb/23120229-HW06-API (chat A tạo, push) |
| M25 | ZIP: Postman collection `.json` + Newman report HTML + danh sách feature Postman | §14 tr.7 | `postman/`, `reports/` | bắt buộc | xong: collection + HTML + `postman/features.md` |
| M26 | ZIP: CI/CD report ngắn + 2 run mẫu (ảnh, link) | §14 tr.7 | `ci-report.md` | bắt buộc | xong: `ci/ci-report.md` + ảnh + link 3 run |
| M27 | ZIP: **Excel** test case + test summary (Policies: bảng Excel phải chép vào Markdown) | §14 tr.7; Policies "Format Transitions" | `.xlsx` + bảng MD | bắt buộc | xong (AI): `testcases/23120229_HW06_testcases.xlsx` (Summary, 3 sheet API, Audit); Summary khớp JSON |
| M28 | ZIP: sơ đồ generator + pseudocode (PNG/Mermaid + `.md`/`.py`) | §14 tr.7 | `generator/` | bắt buộc | pseudocode xong; sơ đồ **SV vẽ** |
| M29 | ZIP: OpenAPI từ spec (`.yaml`/`.json`); nếu AI sinh thì **audit** | §14 tr.7 | `openapi/openapi.ai-draft.yaml` → bản audit | tùy chọn | xong (AI): draft P00 + audit `openapi/openapi-audit.md` + bản sửa `openapi/openapi.yaml` (P01); giả định A1–A15 SV chấp nhận cả 15 (2026-12-03, P02); audit §A chờ SV review; P03 sửa E1 ErrorResponse `error`|`message` (A2), E2 login 423/429 (A15) — `openapi-audit.md` §E; P04 F1 cancel khai 403/409 (A4/A9), F2 admin status khai 409 (A9) — `openapi-audit.md` §F, `evidence/setup/check-openapi-p04-api{2,3}.txt` |
| M30 | ZIP: bug report + ảnh issue trên GitHub Issues | §14 tr.7 | `bug-report.md`, ảnh | bắt buộc | xong: bug report + ảnh trang issue `evidence/issues/issue-47…56.png` (P09) + ảnh bằng chứng `evidence/issues/BC-xx.png` |
| M31 | ZIP: AI Critique + AI Audit Report (MD + PDF) | §14 tr.7 | `ai-critique.*`, `ai-audit.*` | bắt buộc | MD + PDF bản xem trước; critique **SV viết lại** |
| M32 | ZIP: git commit log (text) | §14 tr.7 | `git-log.txt` | bắt buộc | xong: `git-log.txt` (xuất lại khi đóng gói cuối) |
| M33 | ZIP: `README.md` có bảng tự đánh giá (§15) + test summary: số API; số case sinh, thêm, chạy, pass, fail; số bug | §14 tr.8; §15 tr.8 | `README.md` | bắt buộc | xong (AI): `README.md` test summary + bảng tự đánh giá (đề xuất 89, cột SV chốt trống) |
| M34 | Tài liệu hỗ trợ khác | §14 tr.8 | evidence, working-context | tùy chọn | xong: `ai-draft/`, `audit/`, `evidence/`, `skills/`, `ai-log/`, `review/` |
| M35 | Rubric: API1/API2/API3 mỗi API 30 (generate + audit + extend + execute + bugs), Agent Skills 10 | §15 tr.8 | self-assessment | — | SV chấm |
| M36 | Không nộp muộn; **thiếu tài liệu bắt buộc = 0 điểm**; chép bài/prompt giữa SV = 0 | §17 tr.8 | QA checklist cuối | bắt buộc | — |
| M37 | Policies: PDF "Save-As" cho mọi file Markdown; Moodle ≤20 tệp, ≤20 MB/tệp; lạm dụng link online = 0 | Policies | gói nộp | bắt buộc | ZIP xem trước có `package-qa.json` (số tệp, kích thước); PDF cho tài liệu chính |

## 2. Từ template (khuyến nghị dùng — đề §9, §10 "Use the content of the given AI Templates if needed")

| ID | Nội dung | Nguồn | Sản phẩm | Mức | Trạng thái |
|---|---|---|---|---|---|
| T01 | AI-02: thông tin SV; 1 hàng/artifact (prompt+tool+time, output, verdict, lý do dẫn slide/ISTQB/RFC, bản sửa tô sáng); thống kê verdict; kết luận | `template/[AI-02]` | `ai-audit.md` | khuyến khích (template) | chưa làm |
| T02 | AI-03 Disclosure: công cụ, giai đoạn, 2–3 prompt chính nguyên văn, phần AI đóng góp, cách xác minh, trích dẫn IEEE, cam đoan + chữ ký | `template/[AI-03]` | mục disclosure | khuyến khích (template) | SV ký |
| T03 | AI-05 Privacy checklist: log prompt+response có timestamp (prompt_log.md), artifact AI đã tag, code AI đã chạy, critique, disclosure paragraph, sẵn sàng oral | `template/[AI-05]` | checklist cuối | khuyến khích (template) | SV tick |

## 3. Sai lệch so với phân tích chat A (`docs/assignment-analysis.md`)

Đối chiếu lại với PDF đề và slide trong P00; A giữ quyền quyết định sửa tài liệu của A.

| # | Phân tích A ghi | Thực tế đối chiếu | Ảnh hưởng |
|---|---|---|---|
| D1 | Slide API Testing "36 tr." | PDF có **35 trang vật lý** (pypdf); số trang chủ đề A dẫn (contract 10–13, security 17, error 22, status 24, OWASP 26, strategy 27, CI 33, AI-first 34) khớp | thấp — chỉ số tổng trang |
| D2 | `EN_CICD_TestHarness.pdf` "23 tr." | **22 trang vật lý**; GitHub Actions ở tr.7–9 khớp | thấp |
| D3 | Bảng nguồn A không liệt kê template AI-03/AI-05 | Đề §9/§10 cho dùng template; AI-05 yêu cầu đính kèm Disclosure Form và đoạn Mandatory Disclosure | thêm T02–T03 (khuyến khích) |
| D4 | R2 ví dụ partition có "price > 0" | Ví dụ của đề (§6.1); 3 API đã chọn không có tham số `price` trực tiếp (chỉ gián tiếp qua checkout fixture) | không áp ví dụ price cho 3 API |
| D5 | R7 "bắt buộc liệt kê" | Đề: dùng feature là "as many as you reasonably can" (khuyến khích); §14 bắt buộc nộp "list of Postman features you used" | khớp ý A, ghi rõ hai mức |
| D6 | R14 không nhắc §17 "missing any required document → 0" và Policies giới hạn Moodle 20 tệp/20 MB, "online links misuse → 0" | Có trong đề §17 và Policies | thêm M36–M37 |
| D7 | §1 bảng nguồn: spec "không ghi mã lỗi/schema đầy đủ" | Đúng: spec chỉ ghi 200 cho register/login/forgot, không ghi mã lỗi, không ghi response của cancel/admin status | xác nhận; danh sách điểm mở ở `openapi/README.md` |
| D8 | Không có sai lệch về phạm vi §5–§15 | Bản đồ R1–R16 của A phủ đúng §5–§15 | — |

Phát hiện contract thật lệch spec/SRS (từ probe) ở `evidence/setup/api-contract.md`.
