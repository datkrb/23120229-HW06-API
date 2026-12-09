# HW06 — Working context

Cập nhật bởi chat thực hiện B sau P09, 2026-12-09 (Asia/Saigon). Hỗ trợ tiếp tục công việc; không thay prompt/output nguyên văn trong AI log.

## Vai trò hai chat

- Chế độ: thực hiện (two-chat workflow, skill `software-testing-ai-first`).
- Chat A (phân tích/điều phối): Claude Code session `local_77d4195b-04cf-4afc-87f2-4042d3e1ee61`. Tài liệu của A: `docs/assignment-analysis.md`, `docs/prompt-plan.md`, `docs/prompts/` — **chưa commit, A quyết định**.
- Chat B (thực hiện, chat này): Claude Code, model Opus 5.5; ID theo `docs/prompt-plan.md` của A là `local_d719ec01-8eb6-4a58-8d04-2cc3e8a34642` (hw06-exec) — B chưa tự xác minh ID. Log B: `ai-log/execution/chat-b/`.
- Prompt cuối đã nhận/hoàn thành: **P09: verify 10 issue đã đăng (số 47–56), điền link, chụp ảnh trang issue, sinh lại git log/PDF/Excel/ZIP xem trước** — completed (chờ A đối soát + push). P00–P08 đã được A chấp nhận; A đã push `735610a`.

## Đề, quy định, đặc tả

- Đề `2026.HW06.API Testing_En.pdf` (8 trang; text `_tools/HW06/work/sources/paged/HW06.txt`). Quy định `___2026.Homework.Policies.md`. Template `template/[AI-02]`, `[AI-03]`, `[AI-05]`.
- Oracle: SRS `eshop-sut/README.md` (FR-01…FR-20, SEC-01…SEC-07) + `eshop-sut/api_specification.md`. `server.js` chỉ để biết contract, không làm expected.
- Manifest: `submission-manifest.md` (M01–M37, T01–T03, sai lệch D1–D8 so với phân tích A). Slide: `docs/slide-notes.md`.

## Phạm vi đã chốt

- MSSV `23120229`; header `X-Student-Id: 23120229` mọi request (pre-request script).
- API 1 Pool A `POST /api/login` (FR-02); API 2 Pool B `PUT /api/orders/:id/cancel` (FR-10, FR-11); API 3 Pool C `PUT /api/admin/orders/:id/status` (FR-18, FR-10).
- Công cụ: Postman (app đã cài) + Newman 6.2.3 + htmlextra 1.23.1 (local `HW06/node_modules`).
- Không ở chat B: tạo repo GitHub/push/issue (chat A, P06), đăng nhập Postman cloud, sửa SUT, vẽ sơ đồ generator, chụp ảnh console thay SV.

## Trạng thái

| Bước | Trạng thái | Artifact |
|---|---|---|
| P00 intake + setup | completed, A đã chấp nhận | `submission-manifest.md`, `docs/slide-notes.md`, git local `main`, `package.json`/`package-lock.json`, `evidence/setup/{api-contract.md, newman-setup.md, api-probe-20261203.json, recheck-canceled-final*.json, jwt-claims.txt}`, `openapi/{openapi.ai-draft.yaml, README.md}` |
| P01 lockout + audit OpenAPI + khung collection | completed (chờ A đối soát) | lockout `evidence/setup/api-contract.md` §8 + `lockout-probe-20261203.json`; `openapi/openapi-audit.md` (36 phần tử: VALID 20, INVALID 0, INCOMPLETE 16; giả định A1–A15; bug C1–C9); `openapi/openapi.yaml`; `postman/` (collection, env, data template, README); smoke `evidence/setup/newman-smoke-p01.md`; `review/p01-student-checklist.md` |
| P02 API 1 login bản AI đầu | completed, A đã chấp nhận | quyết định SV A1–A15 accepted (checklist, audit §B, `openapi.yaml` `info.x-oracle-assumptions-status`, `evidence/setup/check-openapi-p02.txt`); `ai-draft/api1-login/` (README, `inputs/assumptions-accepted.md`, step1–5 nguyên văn, `api1-ai-draft.json` 43 case, `coverage-check.md`) |
| P03 API 1 audit + sửa + extend | completed (chờ A đối soát) | `audit/api1-login-audit.md` (VALID 34, INVALID 2, INCOMPLETE 7; gate 41/quan sát 2); OpenAPI E1/E2 (`openapi-audit.md` §E, `evidence/setup/check-openapi-p03.txt`); `testcases/api1-login.cases.json/.md` (51 case: ai 34, ai-fixed 9, extended 8; dropped 0); `testcases/api1-login-extend-why-missed.md`; `review/p03-student-checklist.md` |
| P04 API 2 + API 3 bản AI đầu, audit, sửa, extend | completed (chờ A đối soát) | API 2: `ai-draft/api2-cancel/` (43 case, 11 quan sát), `audit/api2-cancel-audit.md` (VALID 37/INVALID 1/INCOMPLETE 5), `testcases/api2-cancel.cases.json/.md` (49 case: ai 37, ai-fixed 6, extended 6; gate 39; dropped 1), `api2-cancel-extend-why-missed.md`. API 3: `ai-draft/api3-admin-status/` (70 case, 4 quan sát, đủ 25 cặp), `audit/api3-admin-status-audit.md` (VALID 66/INVALID 0/INCOMPLETE 4), `testcases/api3-admin-status.cases.json/.md` (75 case: ai 66, ai-fixed 4, extended 5; gate 71), `api3-admin-status-extend-why-missed.md`. OpenAPI F1/F2 0.4.1 (`openapi-audit.md` §F, `evidence/setup/check-openapi-p04-api{2,3}.txt`); `review/p04-student-checklist.md` |
| P05 thực thi Newman | completed (chờ A đối soát) | collection sinh từ case JSON (`postman/HW06-23120229.postman_collection.json`, 174 case: API1 51, API2 48, API3 75; 436 request; `postman/case-map.md`), data-driven `postman/data/*.json` (7 nhóm, 55 iteration), 2 run chính thức `reports/newman/p05-run{1,2}-20261208-1605.*` (giống nhau; pass 102, fail 59, observed 13, blocked 0; 1045 request/run, 100% `X-Student-Id`), DD `reports/newman/p05-dd-*`, triage `results/execution-summary.md` + `.json` (0 test error; 102 case gate pass cả 2 run cho CI), `bugs/bug-candidates.md` (BC-01…BC-11) + `evidence/p05/bug-repro-20261208.json`, `postman/features.md`, `review/p05-student-checklist.md` |
| P06 CI + generator | completed (chờ A push) | `.github/workflows/newman-ci.yml`; `ci/ci-cases.txt` (102 ID) + `postman/HW06-23120229.ci.postman_collection.json` (sinh từ generator, folder case giống hệt bản đầy đủ); `ci/ci-report.md` (khung, link/ảnh chờ push); local `_tools/HW06/work/p06/` (C1 0 fail; C2 đúng 1 case fail API2-AI-003); `generator/pseudocode.md`, `generator/diagram-brief.md` (SV vẽ `diagram.png`); `skills/api-test-generation-postman/`; prepush scan `_tools/HW06/work/p06/prepush-scan.md`; quyết định P05 của A ghi vào `results/execution-summary.md` §9, `bugs/bug-candidates.md` BC-11 |
| P08 hoàn thiện nộp | completed, A chấp nhận; đã push `735610a`; issue số 47–56 đã đăng | `ci/ci-report.md` (3 run, ảnh `evidence/ci/`, `evidence/repo/`); `bugs/bug-report.md`, `bugs/issues/BC-xx.md` (10 mới, BC-02 trùng issue số 44), `evidence/issues/BC-xx.png`; `report.md`, `ai-audit.md`, `ai-critique.md` (nháp), `README.md`, `testcases/23120229_HW06_testcases.xlsx`, `git-log.txt`, `pdf/`; ZIP xem trước `D:/KI7/testing/HW06-submission/`; `review/final-student-checklist.md` |
| P09 issue + đóng gói lại | completed (chờ A push) | `bugs/bug-report.md` (link issue), `bugs/issues/publication-receipts.json`, `evidence/issues/issue-47…56.png`, `report.md` §7, `README.md`, Excel, `pdf/`, `git-log.txt`, ZIP xem trước |


## Hạ tầng

- Repo bài nộp: `D:/KI7/testing/HW06` (git local, branch `main`); repo public `datkrb/23120229-HW06-API` do chat A tạo/push; remote `origin` đã có (A thêm), B không push. Tác giả commit dùng email cá nhân SV → xem prepush scan. `.gitignore`: `node_modules/`, scratch/tmp; không ignore report Newman.
- SUT: reset bằng `powershell -NoProfile -ExecutionPolicy Bypass -File _tools/HW06/reset_sut.ps1 -Log <log>` (stop → start → chờ :3000 → kiểm 5 sản phẩm; tệp UTF-8 có BOM cho PowerShell 5.1). Lần reset cuối 2026-12-03 ~10:44 trước smoke P01; DB hiện chứa dữ liệu smoke + negative self-test → reset trước run chính thức.
- Git SUT đọc bằng `git -c safe.directory=D:/KI7/testing/eshop-sut …` (repo owner khác; không đổi config global). Baseline trước/sau P00: `_tools/HW06/work/sut-baseline/{before,after}.txt` — giống nhau (HEAD `85af3ba`; thay đổi có sẵn từ trước: `backend/database.sqlite`, `frontend-mobile/App.js`; untracked `.gitignore`, `LOCAL_SETUP.md`, `start.ps1`, `stop.ps1`). Hash `server.js`, `database.js`, `App.js` không đổi.
- Script `_tools/HW06/`: `extract_pdf_pages.py` (text PDF theo trang), `probe_contract.py` (probe 3 API + precondition, che JWT), `recheck_canceled_final.py`, `recheck_canceled_final2.py` (kiểm lại canceled là final), `jwt_claims.py` (in claim JWT), `check_openapi.js` (parse YAML bằng `yaml` 2.8.2 có sẵn ở npm global + kiểm `$ref`); P01: `probe_lockout.py`, `reset_sut.ps1`, `build_collection.js` (sinh collection/env/data template từ `openapi.yaml`; `--negative-selftest` sinh bản tạm có ca âm), `newman_report_check.js` (đọc JSON report: header coverage, host, assertion); P02: `subagent_step_extract.py` (trích prompt/output/tool_use một lượt từ transcript subagent), `build_ai_draft_step.py` (ghép `ai-draft/.../stepN-*.md`, kiểm prompt gửi = prompt nhận), `ai_draft_table_to_json.py` (bảng case Markdown → JSON, kiểm cột/ID); P03: `build_api1_p03.py --stage audit|fixed|extended` (dữ liệu audit/sửa/extend API 1 → audit md, cases json/md, why-missed). Prompt đã gửi lưu `_tools/HW06/work/p02/stepN.prompt.txt`. Output tạm `_tools/HW06/work/` (`api-probe/`, `newman-smoke/`, `sut-baseline/`, `sources/`).

## Contract thật (tóm tắt — chi tiết `evidence/setup/api-contract.md`)

- Lỗi chung `{"error": string}`; thiếu token 401 `Unauthorized`; token chuỗi giả 403 `Forbidden`; id không tồn tại/không phải số 404 `Order not found`.
- Login 200 `{message, token, user{id,name,email,password,role,login_attempts,locked_until,reset_token,shipping_address,phone}}`; sai 401 `Invalid email or password`; khóa 403 (tiếng Việt). JSON hỏng → 400 HTML có stack trace.
- Cancel 200 `{"message":"Order canceled successfully"}`; đã canceled 400 `Cannot cancel this order.`; user khác 404.
- Admin status 200 `{"message":"Order status updated"}`; chuyển sai / status lạ / thiếu → 400 `Invalid state transition from X to Y`.
- JWT HS256 `{id, role, iat}`, không `exp`. Checkout → `{"message","orderId"}`; seed không có đơn.
- Bug candidate (chưa kiểm trùng issue): lộ password ở login (SEC-01); khóa từ lần sai thứ 2 (FR-02); stack trace JSON hỏng; đăng ký email trùng; checkout giỏ trống/total client/giỏ không xóa (FR-08); GET order không token / BOLA đọc (SEC-02, FR-11); **user hủy đơn shipping 200 (FR-10)**; **token user gọi admin status 200 (SEC-03)**; **admin đặt canceled→delivered 200 (FR-10 final state)**.

## P05 — ghi chú kỹ thuật

- Script: `_tools/HW06/build_collection.js` (case JSON → collection; parse `expected_status`), `case_specs.js` (cách gửi từng case), `postman_helpers.js` (helper nhúng biến `helpers`), `run_p05_official.ps1` (reset → newman ×2 → DD; CLI log UTF-8; JSON run chính nén `.json.gz`, bản thô ở `_tools/HW06/work/p05/raw/`), `newman_report_check.js` (dedupe execution; đối chiếu dòng `[X-Student-Id-SENT]` trong CLI log với `run.stats.requests.total`), `triage_p05.js <stamp>`, `bug_repro_p05.js`.
- Newman 6.2.3: `pm.sendRequest` không trả promise (bọc callback); JSON reporter lặp và ghi đè execution khi script gọi `pm.sendRequest` → request/response bước chính lấy từ CLI log. Redirect `*>` của PowerShell 5.1 ghi UTF-16.
- Commit P05 lệch thứ tự: report run chính + DD API1/API2 ở `e8c704f` "test(api2)"; `13633ca` "test(api1)" chỉ `.gitignore`; `73b5f27` bổ sung check.json + ghi chú. Không viết lại lịch sử.

## Lockout (đo P01)

- Khóa sau **2** lần sai (lần thử thứ 3 → 403 kể cả MK đúng); thời lượng ∈ (178.0; 180.0] s; đăng nhập đúng reset bộ đếm; thiếu/rỗng `password` tính là sai; hết khóa không reset bộ đếm (1 lần sai khóa lại); thử trong lúc khóa không kéo dài khóa. Oracle FR-02: 3 lần, 30 s.
- Test lockout cần user riêng mỗi case và chờ ≥181 s nếu muốn quan sát hết khóa (hoặc reset SUT).

## Giả định / câu hỏi mở

- Giả định oracle A1–A15 (`openapi/openapi-audit.md` §B): **SV chấp nhận cả 15** (2026-12-03, trả lời trong chat A); giá trị biến `oracle` trong collection đã đúng (không cần đổi); chú thích trong `build_collection.js` (dòng 39, 41, 207) vẫn ghi "chờ SV" — sửa chữ khi sinh lại collection ở P03 (P02 không đụng collection).
- U-01/U-02 (từ bước 4 bản AI đầu API 1) đã xử lý ở P03 theo A2/A15: `ErrorResponse` chấp nhận `error` hoặc `message`; login khai 423/429 (`openapi-audit.md` §E, openapi 0.3.0). U-10 (role mặc định) tránh bằng cách so với đăng nhập sạch (case 040). Case 023 (diễn giải A15) chuyển quan sát.
- OpenAPI chỉ parse YAML + `$ref`; validator OpenAPI đầy đủ chưa có (cài cần SV cho phép).
- Duplicate email (R2) tạo 2 user cùng email — fixture nên dùng email duy nhất mỗi run.

## Việc của sinh viên

- Xác nhận bộ 3 API không trùng thành viên nhóm (đề §5).
- Postman cloud (workspace/monitor/mock) nếu muốn dùng — SV đăng nhập.
- Checklist P01 `review/p01-student-checklist.md`: duyệt giả định A1–A15, import collection + chụp Postman Console, quyết định Postman cloud.
- Ảnh console pre-request `X-Student-Id` (đề §11), sơ đồ generator tự vẽ (§7), review audit, critique, điểm tự đánh giá, chữ ký disclosure.

## P06 — ghi chú kỹ thuật

- Generator `build_collection.js` đọc `HW06/ci/ci-cases.txt` (một ID một dòng, `#` là chú thích) → `postman/HW06-23120229.ci.postman_collection.json` = `00 Setup` + đúng các case đó + `99 Report`; báo lỗi nếu ID trùng/lạ. Sinh lại bộ đầy đủ không đổi byte.
- Local CI: `_tools/HW06/run_p06_ci_local.ps1 -Tag <c1|c2>` (reset SUT → Newman CI → kiểm header). Bộ CI chạy ~72 s (không có case chờ khóa).
- Workflow pin SUT `85af3ba`; không secret; artifact `newman-report-<run>`; `actionlint` không có trên máy → chỉ parse YAML.
- Quyết định A cho P05 (2026-12-08): C11 giữ quan sát; API3-EXT-002 chung C10; API1-AI-013 giữ 400 (A15); JSON `.json.gz` chấp nhận.

## P08 — ghi chú kỹ thuật

- Script mới `_tools/HW06/`: `shoot_ci.js` (chụp repo + run Actions headless), `issue_evidence_p08.py` (HTML bằng chứng + body issue từ repro thật), `render_issue_png.js`, `publish_issues.py` (dry-run/publish/verify), `make_bug_report.py`, `make_excel.py` (chạy không `-I` vì openpyxl ở user site), `count_words.py`, `list_pending.py`, `render_pdfs.py` + `print_pdfs.js` (sao chép HW05), `export_git_log.py`, `package_submission.py`.
- Actions: artifact/log cần đăng nhập (401/403) → không tải được; annotation công khai chỉ "exit code 1".
- Issue body tránh `#số` ngoài code (GitHub tự liên kết) — dry-run kiểm.

## Bước kế tiếp (đề xuất, A quyết định)

- Chat A push các commit P09. SV làm `review/final-student-checklist.md`; khi SV chốt điểm thì chạy `export_git_log.py` + `package_submission.py --grade NNN --final`.
