# Bug candidates — P05 (HW06, SV 23120229)

Soạn bởi chat thực hiện B (AI) ngày 2026-12-08 từ run Newman chính thức `reports/newman/p05-run{1,2}-20261208-1605.*` (2 run giống nhau) và repro tối thiểu `evidence/p05/bug-repro-20261208.json` (sinh bởi `_tools/HW06/bug_repro_p05.js`, 16:18 +07:00; token che `eyJhbGciOiJI…(che)`). **Ứng viên — chưa xác nhận, chưa đăng issue.** Mức độ là đề xuất của AI, SV quyết định. Kiểm trùng ở đây chỉ với `HW05/bug-report.md` và `evidence/setup/api-contract.md` §6; chat A kiểm GitHub Issues `datkrb/SUT_Issue` ở P08.

Mọi request có `X-Student-Id: 23120229`, host `localhost:3000`. Expected lấy theo SRS/spec/OpenAPI đã audit và giả định A1–A15 (SV chấp nhận 2026-12-03), không theo SUT.

## Tổng hợp

| # | Tiêu đề | API | FR/SEC vi phạm | Mức đề xuất | Case (fail cả 2 run) | Trùng? |
|---|---|---|---|---|---|---|
| BC-01 | Login trả mật khẩu plaintext và `reset_token` trong `user` | 1 | SEC-01, SEC-07; OpenAPI `UserPublic` (A6) | Critical | API1-AI-001, 002, 019, 025, 030, 034, 035, 036, 040, 041, API1-EXT-005 | có thể trùng api-contract 6.1 (chưa có issue HW05) |
| BC-02 | Khóa tài khoản sau 2 lần sai (SRS ≥3) và khóa ~180 s (SRS 30 s) | 1 | FR-02 | Major | API1-AI-013, 019, 021, 022, 024, API1-EXT-002, 003, 004 | **có thể trùng HW05 #44** (issue datkrb/SUT_Issue#44); api-contract 6.2, §8 |
| BC-03 | Thiếu trường / sai kiểu email, password, body → 401 thay vì 400 | 1 | FR-02 + A1 (đầu vào sai → 400); OpenAPI login 400 | Minor | API1-AI-005, 007, 008, 011, 012, 013, 015, 016, 017, 031, 032, 033; DD api1-types (21 assertion fail) | mới (api-contract 6.2 chỉ ghi "thiếu password tính là sai") |
| BC-04 | JSON hỏng / body quá lớn → trang lỗi HTML kèm stack trace + đường dẫn tuyệt đối | 1, 2, 3 | A1 (không lộ lỗi nội bộ), slide API tr.22; OpenAPI `application/json` | Major | API1-AI-014, 017, API1-EXT-002 (bước 5), API2-AI-039, API3-AI-049, 050, 069 | có thể trùng api-contract 6.4 |
| BC-05 | Không có body JSON (query string, form-urlencoded, text/plain, thiếu Content-Type) → 500 TypeError + stack | 1, 3 | A1 (không bao giờ 5xx) | Major | API1-AI-018, API1-EXT-006 (kiểm cứng), API3-AI-063, 064 (kiểm cứng) | mới |
| BC-06 | Token sai/giả/sai chữ ký/`alg: none` → 403 thay vì 401 | 2, 3 | SEC-02 + A3 (token không hợp lệ → 401) | Minor | API2-AI-014, 016, 017, 018, 019, API3-AI-053, 054, 055, 070 | có thể trùng api-contract 6.11 |
| BC-07 | Chấp nhận `Authorization: Token <jwt>` (không kiểm scheme `Bearer`) | 2 | SEC-02 (spec: `Bearer`) | Minor | API2-EXT-006 | mới |
| BC-08 | User hủy được đơn `shipping` | 2 | FR-10 | Major | API2-AI-003 | có thể trùng api-contract 6.8 |
| BC-09 | Admin chuyển đơn `canceled` → `delivered` | 2, 3 | FR-10 (`canceled` là trạng thái kết thúc), FR-18 | Major | API3-AI-024, API3-EXT-001, API2-EXT-003 | có thể trùng api-contract 6.10 |
| BC-10 | Token role `user` gọi được API admin đổi trạng thái đơn | 3 | FR-12, SEC-03 (OWASP API5) | Critical | API3-AI-056, 057, 058, 065, API3-EXT-002, 003 | có thể trùng api-contract 6.9 |
| BC-11 | User hủy và admin đổi trạng thái đồng thời đều trả 200 — đơn đã "hủy" thành `shipping` (lost update) | 2, 3 | FR-10 | Major | API2-EXT-005 (kiểm cứng của case quan sát) | mới |

Không có Fail nào được phân loại là lỗi test (`results/execution-summary.md` §6, §9).

---

## BC-01 — Login trả mật khẩu plaintext và `reset_token`

- **API:** `POST /api/login`. **Vi phạm:** SEC-01 (mật khẩu không được lưu/lộ dạng plaintext), SEC-07 (OTP), OpenAPI `UserPublic` không có `password`/`reset_token` (A6). **Mức:** Critical.
- **Case:** 11 case trên (mọi bước login thành công); `schema LoginResponse`, `body không chứa mật khẩu đã gửi (G-06)`, `user không có password/reset_token (S-08/S-09)` fail.
- **Repro tối thiểu:**
  1. `POST /api/register` `{"name":"Repro C01","email":"repro.C01.<run>@hw06.test","password":"Password123!"}` → 200.
  2. `POST /api/login` `{"email":"repro.C01.<run>@hw06.test","password":"Password123!"}`.
- **Expected:** 200, `user` chỉ gồm trường công khai; body không chứa mật khẩu đã gửi.
- **Actual:** 200, `user` có khóa `id,name,email,password,role,login_attempts,locked_until,reset_token,shipping_address,phone`; `"password":"Password123!"` (plaintext). API1-AI-034: OTP vừa sinh qua forgot-password nằm trong `user.reset_token`.
- **Bằng chứng:** `evidence/p05/bug-repro-20261208.json` (tag `C01 …`); `reports/newman/p05-run1-20261208-1605.html` (API1-AI-001).

## BC-02 — Khóa sau 2 lần sai, khóa ~180 s

- **API:** `POST /api/login`. **Vi phạm:** FR-02 (khóa khi sai ≥3 lần liên tiếp, 30 s). **Mức:** Major.
- **Repro:** đăng ký user mới → login sai `Wrong123!` ×2 (401, 401) → login **đúng** ngay sau đó.
- **Expected:** 200 (mới 2 lần sai). Sau khi khóa ở lần sai thứ 3: đăng nhập đúng tại t ≥ 30 s → 200.
- **Actual:** 403 `{"error":"Tài khoản đã bị khóa. Vui lòng thử lại sau."}` ngay lần 3; API1-AI-021 (+33 s), API1-EXT-003 (+33 s), API1-EXT-004 c (+45 s), d (+90 s) vẫn 403. Thời gian chờ thật ghi ở `[WAIT]` trong `.cli.txt`.
- **Bằng chứng:** repro tag `C02 …`; `reports/newman/p05-run1-20261208-1605.cli.txt` (API1-EXT-004); đo P01 `evidence/setup/api-contract.md` §8.
- **Trùng:** **có thể trùng HW05 #44** (cùng nguyên nhân).

## BC-03 — Đầu vào thiếu/sai kiểu → 401 thay vì 400

- **API:** `POST /api/login`. **Vi phạm:** A1 (request sai định dạng → 400), OpenAPI login khai 400. **Mức:** Minor (nhưng làm BC-02 nặng hơn: request sai kiểu bị tính là lần sai, xem API1-AI-013 #3, API1-EXT-002 bước 3–4 → 403).
- **Repro:** `{"email":"<user>"}` (thiếu password) → 401; `{"email":123,"password":"Password123!"}` → 401.
- **Expected:** 400 `ErrorResponse`. **Actual:** 401 `{"error":"Invalid email or password"}`.
- **Bằng chứng:** repro tag `C03 …`; `reports/newman/p05-dd-api1-types-20261208-1605.html`.

## BC-04 — Body hỏng → HTML + stack trace

- **API:** mọi POST/PUT có body JSON (login, cancel, admin status). **Vi phạm:** A1, slide API tr.22 (không lộ chi tiết nội bộ), OpenAPI `application/json`. **Mức:** Major (lộ stack, đường dẫn tuyệt đối máy chủ).
- **Repro:** `POST /api/login` `Content-Type: application/json`, body thô `{"email":"x@y.z","password":`.
- **Expected:** 400 JSON `ErrorResponse`, không stack.
- **Actual:** 400 `text/html` `<pre>SyntaxError: Unexpected end of JSON input<br> … at … node_modules …`. Tương tự `PUT /api/orders/{id}/cancel` (API2-AI-039), `PUT /api/admin/orders/{id}/status` body `{"status": "confirmed"` (API3-AI-049) hoặc body `"confirmed"` (API3-AI-050); body 1 MB → 413 HTML `PayloadTooLargeError` + stack (API3-AI-069).
- **Bằng chứng:** repro tag `C04 JSON hỏng`; `reports/newman/p05-run1-20261208-1605.cli.txt`.

## BC-05 — Không có body JSON → 500 TypeError

- **API:** `POST /api/login`, `PUT /api/admin/orders/:id/status`. **Vi phạm:** A1 (không bao giờ 5xx). **Mức:** Major.
- **Repro:** `POST /api/login?email=<user>&password=Password123!` không body.
- **Expected:** 400 JSON. **Actual:** 500 `text/html` `TypeError: Cannot destructure property 'email' of 'req.body' as it is undefined` + stack. Cũng xảy ra với form-urlencoded / text/plain / thiếu Content-Type (API1-EXT-006) và admin status `text/plain` / thiếu Content-Type (API3-AI-063, 064 → 500).
- **Bằng chứng:** repro tag `C05 …`; report run1 (API1-AI-018, API3-AI-063).

## BC-06 — Token không hợp lệ → 403 thay vì 401

- **API:** `PUT /api/orders/:id/cancel`, `PUT /api/admin/orders/:id/status`. **Vi phạm:** SEC-02 + A3 (thiếu/sai token → 401; 403 dành cho đúng token nhưng sai quyền). **Mức:** Minor.
- **Repro:** `PUT /api/orders/<id>/cancel` `Authorization: Bearer abc.def.ghi` → 403 `{"error":"Forbidden"}`. Cùng kết quả với Basic, token sai chữ ký, token sửa payload, `alg: none`. Đơn không bị đổi (read-back pass).
- **Bằng chứng:** repro tag `C06 …`; report run1.

## BC-07 — Chấp nhận scheme `Token`

- **API:** `PUT /api/orders/:id/cancel`. **Vi phạm:** SEC-02 (spec dùng `Authorization: Bearer <token>`). **Mức:** Minor.
- **Repro:** đơn pending của test@eshop.com; `Authorization: Token eyJhbGciOiJI…(che)` → 200 `Order canceled successfully`, read-back `canceled`.
- **Expected:** 401. **Bằng chứng:** repro tag `C07 …`; API2-EXT-006.

## BC-08 — User hủy được đơn `shipping`

- **API:** `PUT /api/orders/:id/cancel`. **Vi phạm:** FR-10 (user chỉ hủy khi `pending`/`confirmed`). **Mức:** Major.
- **Repro:** test@eshop.com tạo đơn (cart → checkout) → admin `confirmed` → `shipping` → user `PUT /api/orders/<id>/cancel`.
- **Expected:** 400 (chấp nhận 409, A9), đơn vẫn `shipping`. **Actual:** 200, read-back `canceled`.
- **Bằng chứng:** repro tag `C08 …`; API2-AI-003.

## BC-09 — `canceled` → `delivered`

- **API:** `PUT /api/admin/orders/:id/status`. **Vi phạm:** FR-10 (`canceled` kết thúc). **Mức:** Major.
- **Repro:** đơn pending → admin `{"status":"canceled"}` → admin `{"status":"delivered"}`.
- **Expected:** 400 (chấp nhận 409), đơn vẫn `canceled`. **Actual:** 200 `Order status updated`, read-back `delivered`. Các đích khác từ `canceled` bị từ chối 400 đúng (API3-AI-021…023, 025 pass). Cũng xảy ra khi đơn do user hủy (API2-EXT-003) và đơn từng `confirmed` (API3-EXT-001 a).
- **Bằng chứng:** repro tag `C09 …`; API3-AI-024.

## BC-10 — Token user dùng được API admin

- **API:** `PUT /api/admin/orders/:id/status`. **Vi phạm:** FR-12, SEC-03. **Mức:** Critical (leo thang quyền).
- **Repro:** đơn pending của test@eshop.com; `PUT /api/admin/orders/<id>/status` `Authorization: Bearer <token test@eshop.com>` `{"status":"confirmed"}`.
- **Expected:** 403, đơn vẫn `pending`. **Actual:** 200, read-back `confirmed`. Đổi được cả đơn của user khác (API3-AI-058 → `canceled`), đặt `delivered` (API3-EXT-002). Với id không tồn tại trả 404 (API3-AI-065) và chuyển sai trả 400 (API3-AI-057) — tức kiểm dữ liệu trước, không kiểm quyền.
- **Bằng chứng:** repro tag `C10 …`; API3-AI-056/058.

## BC-11 — Cập nhật đồng thời đều thành công (lost update)

- **API:** `PUT /api/orders/:id/cancel` ‖ `PUT /api/admin/orders/:id/status`. **Vi phạm:** FR-10 (đơn đã hủy không thể chuyển tiếp). **Mức:** Major.
- **Repro:** đơn `confirmed`; gửi đồng thời (a) user cancel và (b) admin `{"status":"shipping"}`; đọc lại.
- **Expected:** đúng một request 200, trạng thái cuối khớp request đó. **Actual:** 4/5 lần cả hai 200 và trạng thái cuối `shipping` (user đã nhận "Order canceled successfully"). Chạy tuần tự thì (b) bị từ chối 400 đúng.
- **Bằng chứng:** repro tag `C11#1…#5`, `C11 đối chứng tuần tự`; API2-EXT-005 (case quan sát, kiểm cứng "không được cả hai cùng 200" fail). **Quyết định chat A (2026-12-08):** giữ API2-EXT-005 là case quan sát (`gate: false`, không vào CI), BC-11 vẫn là bug candidate kèm repro.
