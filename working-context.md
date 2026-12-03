# HW06 — Working context

Cập nhật bởi chat thực hiện B sau P00, 2026-12-03 (Asia/Saigon). Hỗ trợ tiếp tục công việc; không thay prompt/output nguyên văn trong AI log.

## Vai trò hai chat

- Chế độ: thực hiện (two-chat workflow, skill `software-testing-ai-first`).
- Chat A (phân tích/điều phối): Claude Code session `local_77d4195b-04cf-4afc-87f2-4042d3e1ee61`. Tài liệu của A: `docs/assignment-analysis.md`, `docs/prompt-plan.md`, `docs/prompts/` — **chưa commit, A quyết định**.
- Chat B (thực hiện, chat này): Claude Code, model Opus 5.5; ID theo `docs/prompt-plan.md` của A là `local_d719ec01-8eb6-4a58-8d04-2cc3e8a34642` (hw06-exec) — B chưa tự xác minh ID. Log B: `ai-log/execution/chat-b/`.
- Prompt cuối đã nhận/hoàn thành: **P00 intake + setup** — completed (chờ A đối soát).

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
| P00 intake + setup | completed (chờ A đối soát) | `submission-manifest.md`, `docs/slide-notes.md`, git local `main`, `package.json`/`package-lock.json`, `evidence/setup/{api-contract.md, newman-setup.md, api-probe-20261203.json, recheck-canceled-final*.json, jwt-claims.txt}`, `openapi/{openapi.ai-draft.yaml, README.md}` |

## Hạ tầng

- Repo bài nộp: `D:/KI7/testing/HW06` (git local, branch `main`, chưa có remote). `.gitignore`: `node_modules/`, scratch/tmp; không ignore report Newman.
- SUT: `powershell -NoProfile -ExecutionPolicy Bypass -File eshop-sut/start.ps1` (không `-Mobile`), dừng `stop.ps1`. Đang chạy từ 09:30 (backend PID 19968, web 10748, admin 15604). **DB đang chứa dữ liệu probe** (user id 3–6, đơn 1–10; user `p00c…` bị khóa) → restart trước run chính thức.
- Git SUT đọc bằng `git -c safe.directory=D:/KI7/testing/eshop-sut …` (repo owner khác; không đổi config global). Baseline trước/sau P00: `_tools/HW06/work/sut-baseline/{before,after}.txt` — giống nhau (HEAD `85af3ba`; thay đổi có sẵn từ trước: `backend/database.sqlite`, `frontend-mobile/App.js`; untracked `.gitignore`, `LOCAL_SETUP.md`, `start.ps1`, `stop.ps1`). Hash `server.js`, `database.js`, `App.js` không đổi.
- Script `_tools/HW06/`: `extract_pdf_pages.py` (text PDF theo trang), `probe_contract.py` (probe 3 API + precondition, che JWT), `recheck_canceled_final.py`, `recheck_canceled_final2.py` (kiểm lại canceled là final), `jwt_claims.py` (in claim JWT), `check_openapi.js` (parse YAML bằng `yaml` 2.8.2 có sẵn ở npm global + kiểm `$ref`). Output tạm `_tools/HW06/work/` (`api-probe/`, `newman-smoke/`, `sut-baseline/`, `sources/`).

## Contract thật (tóm tắt — chi tiết `evidence/setup/api-contract.md`)

- Lỗi chung `{"error": string}`; thiếu token 401 `Unauthorized`; token chuỗi giả 403 `Forbidden`; id không tồn tại/không phải số 404 `Order not found`.
- Login 200 `{message, token, user{id,name,email,password,role,login_attempts,locked_until,reset_token,shipping_address,phone}}`; sai 401 `Invalid email or password`; khóa 403 (tiếng Việt). JSON hỏng → 400 HTML có stack trace.
- Cancel 200 `{"message":"Order canceled successfully"}`; đã canceled 400 `Cannot cancel this order.`; user khác 404.
- Admin status 200 `{"message":"Order status updated"}`; chuyển sai / status lạ / thiếu → 400 `Invalid state transition from X to Y`.
- JWT HS256 `{id, role, iat}`, không `exp`. Checkout → `{"message","orderId"}`; seed không có đơn.
- Bug candidate (chưa kiểm trùng issue): lộ password ở login (SEC-01); khóa từ lần sai thứ 2 (FR-02); stack trace JSON hỏng; đăng ký email trùng; checkout giỏ trống/total client/giỏ không xóa (FR-08); GET order không token / BOLA đọc (SEC-02, FR-11); **user hủy đơn shipping 200 (FR-10)**; **token user gọi admin status 200 (SEC-03)**; **admin đặt canceled→delivered 200 (FR-10 final state)**.

## Giả định / câu hỏi mở

- Lockout thời lượng: HW05 đo ≈180 s — **P00 chưa đo lại**.
- Mã mong đợi khi spec im lặng (403 vs 404 cho BOLA, 400 vs 404 cho id chữ, 401 vs 403 token giả): cần A/SV chốt quy ước oracle (SRS + slide API tr.17/22/24) ở P01.
- OpenAPI chỉ parse YAML + `$ref`; validator OpenAPI đầy đủ chưa có (cài cần SV cho phép).
- Duplicate email (R2) tạo 2 user cùng email — fixture nên dùng email duy nhất mỗi run.

## Việc của sinh viên

- Xác nhận bộ 3 API không trùng thành viên nhóm (đề §5).
- Postman cloud (workspace/monitor/mock) nếu muốn dùng — SV đăng nhập.
- Ảnh console pre-request `X-Student-Id` (đề §11), sơ đồ generator tự vẽ (§7), review audit, critique, điểm tự đánh giá, chữ ký disclosure.

## Bước kế tiếp (đề xuất, A quyết định)

- P01: audit `openapi.ai-draft.yaml` với probe → bản sửa; dựng collection/environment/pre-request + data file; restart SUT để có trạng thái sạch.
