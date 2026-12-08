# HW06 — Submission manifest (API Testing)

Lập ở P00 (chat thực hiện B) ngày 2026-12-03, Asia/Saigon. Nguồn: đề `2026.HW06.API Testing_En.pdf` (8 trang vật lý, đọc toàn bộ; text trang `_tools/HW06/work/sources/paged/HW06.txt`), quy định chung `___2026.Homework.Policies.md`, template `template/[AI-02]`, `[AI-03]`, `[AI-05]`. Đối chiếu với phân tích của chat A `docs/assignment-analysis.md` (sai lệch ở cuối tệp).

- SV: MSSV `23120229`. Exercise ID: `HW06-AI` (đề §1 tr.1).
- Bộ 3 API (SV chốt 2026-12-03): API 1 Pool A `POST /api/login` (FR-02); API 2 Pool B `PUT /api/orders/:id/cancel` (FR-10, FR-11); API 3 Pool C `PUT /api/admin/orders/:id/status` (FR-18, FR-10).
- Mức: **bắt buộc** = đề/quy định dùng "must/required/mandatory" hoặc liệt kê trong "Required contents"; **khuyến khích** = "encouraged/as many as you reasonably can"; **tùy chọn** = "optionally".
- Trạng thái: `chưa làm`, `đang làm`, `xong (AI)` = AI đã tạo, chờ SV review, `xong` = có bằng chứng + SV xác nhận, `SV làm` = chỉ SV được làm.

## 1. Yêu cầu theo mục đề

| ID | Yêu cầu | Nguồn §/trang | Sản phẩm dự kiến | Mức | Trạng thái |
|---|---|---|---|---|---|
| M01 | AI-first: dẫn AI qua **từng bước** kỹ thuật, không 1 prompt chung | §2 tr.1 | prompt từng bước trong AI log | bắt buộc | chưa làm |
| M02 | Human review mọi kết quả AI; không nộp output thô | §2 tr.1–2 | bảng audit + bản sửa + checklist SV | bắt buộc | SV làm (AI soạn nháp); checklist P01 `review/p01-student-checklist.md` |
| M03 | Log đầy đủ quá trình dùng AI; khuyến khích Agent Skill tự động hóa | §2 tr.2 | `ai-log/execution/chat-b/` | bắt buộc (log) | đang làm (EXEC-P00…P04; prompt/output subagent ở `ai-draft/{api1-login,api2-cancel,api3-admin-status}/step*.md`) |
| M04 | Toàn bộ quy trình viết dạng text (Markdown) | §2 tr.2; Policies "File Format" | các `.md` | bắt buộc | đang làm |
| M05 | SUT EShop, spec `api_specification.md`, SEC-01…SEC-07 | §4 tr.2–3 | `evidence/setup/api-contract.md` | bối cảnh | xong (AI) P00 |
| M06 | Chọn 3 API, mỗi API 1 pool A/B/C (không Pool D); không trùng bộ ba với thành viên nhóm | §5 tr.3–4 | bảng chọn API trong report | bắt buộc | đã chốt; **SV xác nhận không trùng nhóm** |
| M07 | Mỗi API: AI sinh test case từng bước, mục tiêu **≥35/API**; phủ domain partition mọi tham số, state transition (FR-10 + hủy), security SEC-01…07 (SQLi, IDOR, role escalation), schema validation | §6.1 tr.4 | `ai-draft/` bản AI đầu nguyên văn ×3 | bắt buộc | đang làm: API 1 bản AI đầu xong (P02) — `ai-draft/api1-login/` 5 bước nguyên văn, 43 case `API1-AI-001…043`, `api1-ai-draft.json`, `coverage-check.md`; subagent cô lập (chỉ đọc spec/SRS/openapi.yaml/A1–A15 trích/slide-notes). P04: API 2 `ai-draft/api2-cancel/` 43 case `API2-AI-001…043` (11 quan sát), API 3 `ai-draft/api3-admin-status/` 70 case `API3-AI-001…070` (4 quan sát, đủ 25 cặp nguồn→đích) — mỗi API một subagent cô lập riêng; prompt bước 5 cho phép case `[Quan sát]` |
| M08 | Audit: gắn VALID/INVALID/INCOMPLETE + lý do; sửa case sai/thiếu | §6.2 tr.4 | bảng audit ×3 + bản sửa | bắt buộc | đang làm: API 1 xong nháp AI (P03) — `audit/api1-login-audit.md` (VALID 34 / INVALID 2 / INCOMPLETE 7, nhãn nháp chờ SV), bản sửa `testcases/api1-login.cases.json/.md` (ai 34, ai-fixed 9, dropped 0); P04: API 2 `audit/api2-cancel-audit.md` (VALID 37 / INVALID 1 / INCOMPLETE 5; bản sửa ai 37, ai-fixed 6, dropped 1), API 3 `audit/api3-admin-status-audit.md` (VALID 66 / INVALID 0 / INCOMPLETE 4; ai 66, ai-fixed 4) — nhãn nháp chờ SV (`review/p04-student-checklist.md`) |
| M09 | Extend: **≥5 case/API** tự thêm (nhất là security/state) + giải thích vì sao AI bỏ sót | §6.3 tr.4 | bảng extend ×3 | bắt buộc | đang làm: API 1 nháp 8 case `API1-EXT-001…008` (gate 5, quan sát 3) + `testcases/api1-login-extend-why-missed.md` — SV duyệt và viết lại phần vì sao AI bỏ sót (`review/p03-student-checklist.md`); P04: API 2 nháp 6 case `API2-EXT-001…006` (gate 5, quan sát 1) + `testcases/api2-cancel-extend-why-missed.md`; API 3 nháp 5 case `API3-EXT-001…005` (gate 4, quan sát 1) + `testcases/api3-admin-status-extend-why-missed.md` — SV duyệt (`review/p04-student-checklist.md`) |
| M10 | Execute bằng Postman + Newman; **mọi request** có `X-Student-Id: 23120229` (pre-request script); Newman/HTML report | §6.4 tr.4 | collection `.json`, environment, Newman HTML | bắt buộc | xong (AI) P05: collection đầy đủ 174 case (`postman/`), 2 run Newman chính thức `reports/newman/p05-run{1,2}-20261208-1605.{html,xml,json.gz,cli.txt}` + 7 run data-driven; 100% request (gồm request phụ) có `X-Student-Id` (`*.check.json`); kết quả `results/execution-summary.md` — SV import + chụp Console (`review/p05-student-checklist.md`) |
| M11 | Bug thật (kể cả bug AI bỏ sót) → Markdown + GitHub Issues, **mỗi issue có ảnh** | §6.5 tr.5 | `bug-report.md` + issue | bắt buộc | đang làm: P05 `bugs/bug-candidates.md` 11 ứng viên BC-01…BC-11 + repro `evidence/p05/bug-repro-20261208.json` (chưa xác nhận, chưa issue); kiểm trùng GitHub + đăng issue ở P08 khi SV đồng ý |
| M12 | Dùng càng nhiều tính năng Postman càng tốt (workspace, collection, variables, environment, data-driven Collection Runner + data file, monitor, mock server) và **liệt kê** trong report | §6 tr.5 | danh sách feature + bằng chứng | khuyến khích dùng; liệt kê bắt buộc (§14) | đang làm: `postman/features.md` (22 mục, bằng chứng); workspace/monitor/mock chờ SV quyết định |
| M13 | CI/CD: đưa test API vào pipeline (vd Newman trên GitHub Actions); CI report ngắn: cấu hình + 2 run, ảnh + link; 2 commit mẫu: 1 run all-pass, 1 run có 1 case fail | §6 tr.5; §14 tr.7 | `.github/workflows/*.yml`, `ci-report.md` | bắt buộc | đang làm: P06 (AI) workflow `.github/workflows/newman-ci.yml` (push + dispatch, dựng SUT `ttbhanh/eshop-sut@85af3ba`, Newman cli/htmlextra/junit/json, artifact `if: always()`), collection CI 102 case từ `ci/ci-cases.txt`; local: tập CI 0 fail, thêm API2-AI-003 → đúng 1 case fail; 3 commit mẫu C1/C2/C3 chờ chat A push từng commit |
| M14 | Thiết kế AI-driven API test generator: **sơ đồ tự vẽ** + pseudocode | §7 tr.5; §11 tr.6 | PNG/Mermaid + `.md`/`.py` | bắt buộc (10đ) | pseudocode: xong (AI) P06 `generator/pseudocode.md`; brief cho SV vẽ `generator/diagram-brief.md`; sơ đồ `generator/diagram.png`: **SV vẽ** |
| M15 | Agent Skill tái dùng + video demo YouTube sinh test cho 1 API | §7 tr.5 | skill + link | khuyến khích | skill: xong (AI) P06 `skills/api-test-generation-postman/` (SKILL.md + references prompt/audit/case JSON); video demo: SV (tùy chọn) |
| M16 | Khai báo công cụ (AI tool, Postman/Newman, LLM-testing tool nếu có) trong AI Audit Report | §8 tr.5 | mục công cụ trong audit | bắt buộc | đang làm |
| M17 | AI Audit Report (phụ lục): câu khai báo "I use AI tools for the following tasks" + mỗi tương tác: tên tool, ngày giờ, prompt, output | §9 tr.6; template AI-02 | `ai-audit.md` (+PDF) | bắt buộc | chưa làm |
| M18 | AI Critique 200–300 từ (AI sai/thiên lệch/thiếu ở đâu, vì sao, nguyên tắc rút ra) | §10 tr.6 | `ai-critique.md` (+PDF) | bắt buộc | chưa làm; SV duyệt |
| M19 | Anti-cheat: ảnh console pre-request có `X-Student-Id`; Newman output hostname khớp deployment (localhost/127.0.0.1); sơ đồ generator tự vẽ | §11 tr.6 | ảnh console, Newman log | bắt buộc | SV làm (ảnh, sơ đồ); hướng dẫn chụp console ở `review/p01-student-checklist.md` (b) |
| M20 | Commit mỗi bước (generation, audit, extension, execution mỗi API); git log dạng text | §12 tr.6–7; Policies "Git" | `git-log.txt` | bắt buộc | đang làm (repo local P00) |
| M21 | Oral defense 5–7 phút (30% ngẫu nhiên) | §13 tr.7 | — | sự kiện | SV chuẩn bị |
| M22 | Tên ZIP `23120229_HW06_AI_API_<grade>.zip` (grade 3 chữ số 000–100) | §14 tr.7 | ZIP | bắt buộc | chưa làm |
| M23 | ZIP: report chính (MD + PDF) gồm báo cáo API testing + AI audit | §14 tr.7 | `report.md`, PDF | bắt buộc | chưa làm |
| M24 | ZIP: link repo GitHub public (collection, script, report) | §14 tr.7 | link trong README/report | bắt buộc | chưa làm (chat A) |
| M25 | ZIP: Postman collection `.json` + Newman report HTML + danh sách feature Postman | §14 tr.7 | `postman/`, `reports/` | bắt buộc | đang làm: collection + Newman HTML (`reports/newman/p05-run1-20261208-1605.html`) + `postman/features.md` có (P05); chờ SV duyệt |
| M26 | ZIP: CI/CD report ngắn + 2 run mẫu (ảnh, link) | §14 tr.7 | `ci-report.md` | bắt buộc | đang làm: khung `ci/ci-report.md` (cấu hình, lý do tập 102 case, ma trận C1/C2/C3, kết quả local); link run + ảnh **[CHỜ A PUSH]** |
| M27 | ZIP: **Excel** test case + test summary (Policies: bảng Excel phải chép vào Markdown) | §14 tr.7; Policies "Format Transitions" | `.xlsx` + bảng MD | bắt buộc | chưa làm Excel; bảng Markdown kết quả `results/execution-summary.md` (P05) làm nguồn |
| M28 | ZIP: sơ đồ generator + pseudocode (PNG/Mermaid + `.md`/`.py`) | §14 tr.7 | `generator/` | bắt buộc | pseudocode xong (AI) P06 `generator/pseudocode.md`; sơ đồ: SV vẽ theo `generator/diagram-brief.md` |
| M29 | ZIP: OpenAPI từ spec (`.yaml`/`.json`); nếu AI sinh thì **audit** | §14 tr.7 | `openapi/openapi.ai-draft.yaml` → bản audit | tùy chọn | xong (AI): draft P00 + audit `openapi/openapi-audit.md` + bản sửa `openapi/openapi.yaml` (P01); giả định A1–A15 SV chấp nhận cả 15 (2026-12-03, P02); audit §A chờ SV review; P03 sửa E1 ErrorResponse `error`|`message` (A2), E2 login 423/429 (A15) — `openapi-audit.md` §E; P04 F1 cancel khai 403/409 (A4/A9), F2 admin status khai 409 (A9) — `openapi-audit.md` §F, `evidence/setup/check-openapi-p04-api{2,3}.txt` |
| M30 | ZIP: bug report + ảnh issue trên GitHub Issues | §14 tr.7 | `bug-report.md`, ảnh | bắt buộc | chưa làm |
| M31 | ZIP: AI Critique + AI Audit Report (MD + PDF) | §14 tr.7 | `ai-critique.*`, `ai-audit.*` | bắt buộc | chưa làm |
| M32 | ZIP: git commit log (text) | §14 tr.7 | `git-log.txt` | bắt buộc | chưa làm |
| M33 | ZIP: `README.md` có bảng tự đánh giá (§15) + test summary: số API; số case sinh, thêm, chạy, pass, fail; số bug | §14 tr.8; §15 tr.8 | `README.md` | bắt buộc | chưa làm |
| M34 | Tài liệu hỗ trợ khác | §14 tr.8 | evidence, working-context | tùy chọn | đang làm |
| M35 | Rubric: API1/API2/API3 mỗi API 30 (generate + audit + extend + execute + bugs), Agent Skills 10 | §15 tr.8 | self-assessment | — | SV chấm |
| M36 | Không nộp muộn; **thiếu tài liệu bắt buộc = 0 điểm**; chép bài/prompt giữa SV = 0 | §17 tr.8 | QA checklist cuối | bắt buộc | — |
| M37 | Policies: PDF "Save-As" cho mọi file Markdown; Moodle ≤20 tệp, ≤20 MB/tệp; lạm dụng link online = 0 | Policies | gói nộp | bắt buộc | chưa làm |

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
