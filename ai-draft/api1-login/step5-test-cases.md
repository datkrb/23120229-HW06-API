# API 1 `POST /api/login` — Bản AI đầu, bước 5: Gộp bộ test case

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-03T15:07:50+07:00 → output 2026-12-03T15:10:09+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 5/5 — Gộp thành bộ test case cho `POST /api/login`. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 (partition/BVA), bước 2 (state lockout), bước 3 (security), bước 4 (schema/contract) của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Một bảng Markdown DUY NHẤT gồm **ít nhất 35** test case, đúng 10 cột theo thứ tự:
   `ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority`
   - ID: `API1-AI-001`, `API1-AI-002`… liên tục.
   - Kỹ thuật: một trong `EP`, `BVA`, `State`, `Security`, `Schema` (có thể ghi thêm kỹ thuật phụ sau dấu `+`, vd `EP+Schema`).
   - Request: ghi rõ header (luôn có `X-Student-Id: 23120229`; `Content-Type` nếu có) và body cụ thể (giá trị thật, không ghi chung chung). Dùng tài khoản/biến rõ ràng (vd `{{userEmail}}` của tài khoản test tạo ở precondition, hoặc tài khoản seed nếu spec/SRS cho biết).
   - Bước: với case nhiều request (lockout) ghi đánh số từng request và **thời điểm chờ (giây) tính từ lần sai kích hoạt khóa**.
   - Expected status: mã cụ thể; nếu A# cho phép phương án thay thế thì ghi cả (vd `403 (chấp nhận 423/429)`).
   - Expected body/schema: tham chiếu schema OpenAPI (vd `LoginResponse`, `ErrorResponse`) và assertion chính (trường cấm, không stack trace…).
   - Nguồn oracle: FR-02 / SEC-0x / spec §… / OpenAPI / A#. Case không có oracle thì không đưa vào bảng (để ở mục 3).
   - Priority: `High`/`Medium`/`Low`.
   Bảng phải phủ các lớp ở bước 1, các chuyển/đường ở bước 2, các kịch bản ưu tiên ở bước 3 và assertion contract ở bước 4.
2. Sau bảng: thống kê số case theo kỹ thuật, theo priority, theo FR/SEC.
3. Mục "Không đưa vào bảng": các ý tưởng từ bước 1–4 bị loại hoặc chỉ là quan sát (không có oracle), kèm lý do.
Không viết code. Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 5/5: Bộ test case cho `POST /api/login`

Bộ gồm 43 case, gộp từ partition (bước 1), lockout (bước 2), bảo mật (bước 3) và contract (bước 4). Bước này không đọc thêm tệp nào.

**Quy ước dùng trong bảng**
- **Biến:**
  - `{{run}}` là mã lần chạy, duy nhất mỗi lần.
  - `{{uNN}}` = `api1.cNN.{{run}}@domain.com`. Tài khoản tạo ở precondition bằng `POST /api/register` (spec §1.1) với body `{"name":"API1 Test","email":"{{uNN}}","password":"Password123!"}`. `{{uNN_id}}` là `id` mà register trả về.
  - `{{nx}}` = `nobody.{{run}}@domain.com`, không bao giờ đăng ký.
- **Thời gian `t`:** số giây tính từ lúc client nhận response của lần sai thứ 3, tức lần kích hoạt khóa.
- **403L** = `403 (chấp nhận 423/429)` theo A15.
- **AC** = các assertion chung ở bước 4 §4.1, áp cho mọi request:
  - Với mọi response: G-01 (không 5xx), G-02 (Content-Type chứa `application/json`), G-03 (body là JSON object), G-04 (không có stack trace hay lỗi SQL), G-06 (body không chứa mật khẩu đã gửi).
  - Khi status 200, áp thêm schema `LoginResponse`: có `token` là string không rỗng; `user` có `id` (integer), `email` (định dạng email), `role` thuộc {user, admin}; `user` **không có** `password` và **không có** `reset_token`.
  - Khi status khác 200, áp thêm: `ErrorResponse` có `error` là string không rỗng; body không có `token`; không so nguyên văn câu thông báo (A2).

## 1. Bảng test case

| ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority |
|---|---|---|---|---|---|---|---|---|---|
| API1-AI-001 | EP+Schema | FR-02, SEC-01 | Đăng ký `{{u01}}` | `X-Student-Id: 23120229`; `Content-Type: application/json`; `{"email":"{{u01}}","password":"Password123!"}` | 1 request | 200 | AC + `LoginResponse`; `user.email == "{{u01}}"`; `user.id == {{u01_id}}`; `user.role == "user"`; nếu có `message` thì là string; `name` là string; `shipping_address`/`phone` là string hoặc null | Spec §1.1–1.2; FR-02; OpenAPI `LoginResponse`/`UserPublic`; SEC-01; A6 | High |
| API1-AI-002 | EP | FR-02 | Đăng ký `{{u02}}` | `X-Student-Id: 23120229`; `Content-Type: application/json; charset=utf-8`; `Authorization: Bearer abc.def.ghi`; `{"email":"{{u02}}","password":"Password123!"}` | 1 request | 200 | AC + `LoginResponse`; `user.email == "{{u02}}"`. Header Authorization thừa bị bỏ qua | OpenAPI (`security: []`, `application/json`); spec §1.2 | Medium |
| API1-AI-003 | EP | FR-02 | Không có (`{{nx}}` chưa đăng ký) | `X-Student-Id: 23120229`; `Content-Type: application/json`; `{"email":"{{nx}}","password":"Password123!"}` | 1 request | 401 | AC + `ErrorResponse`; không có `token` | FR-02; OpenAPI 401; A2, A7 | High |
| API1-AI-004 | EP | FR-02 | Không có | Header như 003. Body: `{"email":"test.domain.com","password":"Password123!"}`. Data-driven thêm email `test@` và `@domain.com` | 3 request (mỗi giá trị 1 request) | 401 (chấp nhận 400) | AC + `ErrorResponse`; không có `token` | OpenAPI `format: email`; A7 | High |
| API1-AI-005 | BVA | FR-02 | Không có | Header như 003. `{"email":"","password":"Password123!"}` | 1 request | 400 | AC + `ErrorResponse` | A1; OpenAPI `LoginRequest` | Medium |
| API1-AI-006 | EP | FR-02 | Không có | Header như 003. `{"email":"   ","password":"Password123!"}` | 1 request | 400 (chấp nhận 401) | AC + `ErrorResponse`; không 200 | A1, A7 | Low |
| API1-AI-007 | EP | FR-02 | Không có | Header như 003. `{"password":"Password123!"}` | 1 request | 400 | AC + `ErrorResponse` | A1, A15; OpenAPI `required` | High |
| API1-AI-008 | EP | FR-02 | Không có | Header như 003. `{"email":123,"password":"Password123!"}`. Data-driven thêm email là `true`, `null`, `[]`, `{}` | 5 request | 400 | AC + `ErrorResponse` | A1; OpenAPI `type: string` | Medium |
| API1-AI-009 | EP | FR-02 | Đăng ký `{{u09}}` | Header như 003. `{"email":"{{u09}}","password":"Wrong123!"}` | 1 request (bộ đếm +1) | 401 | AC + `ErrorResponse`; không có `token` | FR-02; OpenAPI 401; A14 | High |
| API1-AI-010 | BVA | FR-02 | Đăng ký `{{u10}}` | Header như 003; email `{{u10}}`; password thay đổi theo bước | 1) `password123!` → 401<br>2) `Password123` (thiếu 1 ký tự) → 401<br>3) `Password123!` → 200 (reset bộ đếm)<br>4) `Password123!!` (thừa 1 ký tự) → 401<br>5) `a` (độ dài 1) → 401<br>6) `Password123!` → 200 | Như cột Bước | AC; các bước 401 dùng `ErrorResponse`; các bước 200 dùng `LoginResponse` | FR-02; A14, A15; OpenAPI `minLength: 1` | Medium |
| API1-AI-011 | BVA | FR-02 | Đăng ký `{{u11}}` | Header như 003. `{"email":"{{u11}}","password":""}` | 1 request | 400 | AC + `ErrorResponse` | A1; OpenAPI `minLength: 1` | Medium |
| API1-AI-012 | EP | FR-02 | Đăng ký `{{u12}}` | Header như 003. `{"email":"{{u12}}"}` | 1 request | 400 | AC + `ErrorResponse` | A1, A15; OpenAPI `required` | High |
| API1-AI-013 | EP | FR-02 | Đăng ký `{{u13}}` | Header như 003. `{"email":"{{u13}}","password":12345678}`. Data-driven thêm password là `null`, `{}` | 3 request | 400 | AC + `ErrorResponse`; không có `token` | A1; OpenAPI `type: string` | Medium |
| API1-AI-014 | EP+Schema | FR-02 | Đăng ký `{{u14}}` | Header như 003. Body JSON hỏng (raw): `{"email":"{{u14}}","password":` | 1 request | 400 | `Content-Type` là JSON (không phải HTML) + `ErrorResponse`; không có `SyntaxError`/`at `/`node_modules` | A1, A2; slide API tr.22; OpenAPI `BadRequest400` | High |
| API1-AI-015 | EP | FR-02 | Không có | `X-Student-Id: 23120229`; `Content-Type: application/json`; không có body (`Content-Length: 0`) | 1 request | 400 | AC + `ErrorResponse` | A1; OpenAPI `requestBody.required` | Medium |
| API1-AI-016 | EP | FR-02 | Không có | Header như 003. `{}` | 1 request | 400 | AC + `ErrorResponse` | A1, A15 | Medium |
| API1-AI-017 | EP | FR-02 | Không có | Header như 003. Body `[]`. Data-driven thêm body `"text"`, `123`, `null` | 4 request | 400 | AC + `ErrorResponse` | A1; OpenAPI `LoginRequest.type: object` | Medium |
| API1-AI-018 | Security | FR-02 | Đăng ký `{{u18}}` | `X-Student-Id: 23120229`; không có body; URL `POST /api/login?email={{u18}}&password=Password123!` | 1 request | 400 | AC + `ErrorResponse`; **không có `token`**; không 200 | A1; OpenAPI `requestBody.required`; S11.1 tr.10 | Medium |
| API1-AI-019 | State+BVA | FR-02 | Đăng ký `{{u19}}` (S0) | Header như 003; email `{{u19}}`; sai = `Wrong123!`, đúng = `Password123!` | 1) sai → 401 (S1)<br>2) đúng → 200 (S0)<br>3) sai → 401<br>4) sai → 401 (S2)<br>5) đúng → **200**<br>6) sai → 401 | Như cột Bước | AC; ở bước 5, nhận 403 nghĩa là không reset bộ đếm hoặc bộ đếm tăng 2 | FR-02 ("đúng 1 đơn vị", "liên tiếp"); A14, A15; OpenAPI x-state-machine | High |
| API1-AI-020 | State+BVA+Schema | FR-02 | Đăng ký `{{u20}}` | Header như 003; email `{{u20}}` | 1) sai → 401<br>2) sai → 401<br>3) sai (t=0) → 401 hoặc 403L<br>4) t≈+1: đúng → 403L<br>5) t≈+3: sai → 403L<br>6) t=+27: đúng → 403L | Như cột Bước | AC; các bước 4–6 dùng `ErrorResponse` (`Locked403`), **không có `token`** | FR-02; A14, A15; OpenAPI `Locked403` | High |
| API1-AI-021 | State+BVA | FR-02 | Đăng ký `{{u21}}` | Header như 003; email `{{u21}}` | 1–3) sai ×3 (t=0 ở lần 3) → 401, 401, 401 hoặc 403L<br>(Không gửi request nào từ t=0 đến t=+33)<br>4) t=+33: đúng → **200**<br>5) sai → 401<br>6) sai → 401<br>7) đúng → 200 | Như cột Bước | AC; bước 4 có `LoginResponse` | FR-02 ("tạm khóa 30 giây"); A15; OpenAPI `correct_password_after_30s` | High |
| API1-AI-022 | State | FR-02 | Đăng ký `{{u22}}` | Header như 003 | 1) `{"email":"{{u22}}","password":"Wrong123!"}` → 401<br>2) lặp lại → 401<br>3) `{"email":"{{u22}}"}` → 400<br>4) `{"email":"{{u22}}","password":"Password123!"}` → **200** | Như cột Bước | AC; nhận 403 ở bước 4 nghĩa là request thiếu trường đã bị tính vào bộ đếm | A15; A1; FR-02 | High |
| API1-AI-023 | State | FR-02 | Đăng ký `{{u23}}` | Header như 003 | 1–2) sai ×2 → 401<br>3) `{"email":"{{u23}}"}` → 400<br>4) sai → 401 hoặc 403L<br>5) đúng → 403L | Như cột Bước | AC; bước 5 dùng `ErrorResponse`, không có `token` | A15 (suy ra: "không tính" nghĩa là bộ đếm giữ nguyên); FR-02; A14 | Medium |
| API1-AI-024 | State+Security | FR-02 | Đăng ký `{{u24}}` | Header như 003 | 1) `{"email":"{{u24}}","password":"Wrong123!"}` → 401, lưu `m1`<br>2) `{"email":"{{nx}}","password":"Wrong123!"}` → 401, lưu `m2`<br>3) `{{u24}}` sai → 401<br>4) `{{u24}}` đúng → 200 | Như cột Bước | AC; `m1.error == m2.error`; bước 4 có `LoginResponse` | FR-02 ("không lộ chi tiết"); A7; OpenAPI 401; S11.1 tr.7 | High |
| API1-AI-025 | State | FR-02 | Đăng ký `{{u25a}}`, `{{u25b}}` | Header như 003 | 1–3) `{{u25a}}` sai ×3 (t=0)<br>4) t≈+1: `{{u25b}}` đúng → **200**<br>5) t≈+2: `{{u25a}}` đúng → 403L | Như cột Bước | AC | FR-02 ("tài khoản bị tạm khóa"); A14 | Medium |
| API1-AI-026 | Security | FR-02, SEC-05 | Không có | Header như 003; password `x`; email data-driven: `' OR '1'='1' --`, `' OR 1=1--`, `" OR ""="`, `') OR ('1'='1` | 4 request | 401 (chấp nhận 400) | AC + `ErrorResponse`; **không có `token`**; không có `SQLITE`/`syntax error` | SEC-05; A1, A7 | High |
| API1-AI-027 | Security | FR-02, SEC-05 | Đăng ký `{{u27}}` | Header như 003; password `x`; email: 1) `{{u27}}'--` 2) `{{u27}}' OR '1'='1` | 2 request | 401 (chấp nhận 400) | AC; **không 200, không có token của `{{u27}}`** | SEC-05; A7; FR-02 | High |
| API1-AI-028 | Security | FR-02, SEC-05 | Không có | Header như 003. `{"email":"' UNION SELECT 1,'a@a.com','x','admin',null,null--","password":"x"}` | 1 request | 401 (chấp nhận 400) | AC; không có `user`, không có `token` | SEC-05; A1, A7 | Medium |
| API1-AI-029 | Security+State | FR-02, SEC-05 | Đăng ký `{{u29}}` | Header như 003; email `{{u29}}` | 1) password `' OR '1'='1` → 401<br>2) `' OR 1=1--` → 401<br>3) `Password123!` → 200<br>4) `anything' OR 'x'='x` → 401<br>5) `Password123!` → 200 | Như cột Bước | AC; các bước SQLi không có `token` | SEC-05; FR-02; A14, A15 | High |
| API1-AI-030 | Security | FR-02, SEC-05 | Đăng ký `{{u30}}`, `{{u30b}}` | Header như 003 | 1) `{"email":"{{u30}}","password":"x'); DROP TABLE users;--"}` → 401<br>2) `{"email":"{{u30b}}","password":"Password123!"}` → 200 | Như cột Bước | AC; bước 2 có `LoginResponse` (bảng users còn nguyên) | SEC-05; FR-02 | Medium |
| API1-AI-031 | Security | FR-02 | Đăng ký `{{u31}}` | Header như 003; email `{{u31}}`; password: 1) `{"$ne":null}` 2) `{"$gt":""}` | 2 request | 400 | AC + `ErrorResponse`; **không 200, không có token** | A1; OpenAPI `type: string`; OWASP API2 | High |
| API1-AI-032 | Security+EP | FR-02 | Đăng ký `{{u32}}` | Header như 003; email `{{u32}}`; password: 1) `["x","Password123!"]` 2) `true` | 2 request | 400 | AC; **không 200, không có token** | A1; OpenAPI `type: string` | High |
| API1-AI-033 | Security+EP | FR-02 | Đăng ký `{{u33}}` | Header như 003; password `Password123!`; email: 1) `{"$ne":null}` 2) `["{{u33}}"]` | 2 request | 400 | AC; không có `token` | A1; OpenAPI `type: string` | Medium |
| API1-AI-034 | Security+Schema | FR-02, SEC-01, SEC-07 | Đăng ký `{{u34}}`; gọi `POST /api/forgot-password {"email":"{{u34}}"}` (spec §1.3), lưu `resetToken` vào `{{otp34}}` | Header như 003. `{"email":"{{u34}}","password":"Password123!"}` | 1 request | 200 | `LoginResponse`; `user` không có `password`/`reset_token`; toàn bộ body và payload JWT đã decode **không chứa** `Password123!` hay `{{otp34}}` | OpenAPI `UserPublic.not`; SEC-01, SEC-07; A6; spec §1.3 | High |
| API1-AI-035 | Security+Schema | FR-02, SEC-01, SEC-07 | Đăng ký `{{u35}}` | Header như 003. `{"email":"{{u35}}","password":"Password123!"}` | 1 request | 200 | `token` có 3 đoạn base64url; header JWT có `alg` khác `none`; payload JWT không chứa `Password123!`, `password`, `reset_token` | Spec §1.2 ("JWT"); SEC-01, SEC-02, SEC-07 (oracle suy ra) | Medium |
| API1-AI-036 | Security | FR-02, SEC-02 | Đăng ký `{{u36}}` | 1) login như 035 → lưu `{{token36}}`<br>2) `GET /api/users/me` với `X-Student-Id: 23120229`; `Authorization: Bearer {{token36}}` | 2 request | 1) 200<br>2) khác 401 | Bước 1 có `LoginResponse`. Bước 2 chỉ assert status (schema của `/users/me` chưa có oracle) | FR-02 (token dùng cho Bearer); SEC-02; spec §2.1 | Medium |
| API1-AI-037 | Security+State | FR-02 | Đăng ký `{{u37}}` | Header như 003; ở bước 4–5 thêm `X-Forwarded-For` | 1–3) sai ×3 (t=0)<br>4) t≈+1: đúng + `X-Forwarded-For: 10.0.0.37` → 403L<br>5) t≈+2: đúng + `X-Forwarded-For: 10.0.0.99` → 403L | Như cột Bước | AC; không có `token` | FR-02 (khóa theo tài khoản); A14 | High |
| API1-AI-038 | Security+State | FR-02 | Đăng ký `{{u38}}` | Header như 003 | 1–3) sai ×3 (t=0)<br>4) t≈+1: `{"email":"{{u38}}","password":"Password123!","login_attempts":0,"locked_until":null}` → 403L<br>5) t≈+3: `{"email":"{{u38}}","password":"Password123!"}` → 403L | Như cột Bước | AC; không có `token` | A14 ("mọi lần thử trong 30 s"); FR-02; OWASP API3 | High |
| API1-AI-039 | Security+State | FR-02 | Đăng ký `{{u39}}` | Header như 003; password `Password123!` | 1–3) `{{u39}}` sai ×3 (t=0)<br>4) t≈+1: email là `{{u39}}` viết hoa toàn bộ<br>5) t≈+2: email là `" {{u39}} "` | 4–5) 400, 401 hoặc 403L; **không 200** | AC; không có `token` (không đăng nhập được vào tài khoản đang khóa) | FR-02; A14 (oracle suy ra) | Medium |
| API1-AI-040 | Security | FR-02, SEC-03 | Đăng ký `{{u40}}` | Header như 003. `{"email":"{{u40}}","password":"Password123!","role":"admin"}` | 1 request | 200 | `LoginResponse`; `user.role == "user"`; `user.email == "{{u40}}"` | OpenAPI (không cấm trường thừa; `role` enum); SEC-03 (một phần). Giả định tài khoản mới có role `user` (bước 4, U-10) | Medium |
| API1-AI-041 | Security | FR-02 | Đăng ký `{{u41}}` | Header như 003. `{"email":"{{u41}}","password":"Password123!","id":1,"is_admin":true}` | 1 request | 200 | `LoginResponse`; `user.id == {{u41_id}}`; `user.email == "{{u41}}"` | OpenAPI; spec §1.1 (oracle một phần); OWASP API3 | Low |
| API1-AI-042 | Security | FR-02 | Không có | Header như 003; password `x`; email: 1) `<script>alert(1)</script>@domain.com` 2) `"><img src=x onerror=alert(1)>` | 2 request | 401 (chấp nhận 400) | AC; `Content-Type` JSON; không có `token` | A7; OpenAPI | Low |
| API1-AI-043 | Schema | FR-02 | Đăng ký `{{u43}}`; login lấy token; `PUT /api/users/me` `{"name":"API1 Test","shipping_address":"123 Le Loi, Q1, TP.HCM","phone":"0912345678"}` (spec §2.2) | Header như 003. `{"email":"{{u43}}","password":"Password123!"}` | 1 request (sau precondition) | 200 | `LoginResponse`; nếu có `shipping_address`/`phone` thì là string (không bắt buộc phải có) | OpenAPI `UserPublic`; spec §2.2 | Low |

## 2. Thống kê

**Theo kỹ thuật chính** (thành phần đầu của cột Kỹ thuật):

| Kỹ thuật | Số case | ID |
|---|---|---|
| EP | 14 | 001–004, 006–009, 012–017 |
| BVA | 3 | 005, 010, 011 |
| State | 7 | 019–025 |
| Security | 18 | 018, 026–042 |
| Schema | 1 | 043 |
| **Tổng** | **43** | |

Kỹ thuật phụ:
- **+Schema:** 001, 014, 020, 034, 035.
- **+BVA:** 019, 020, 021. Các mốc kiểm: 2/3/4/5 lần sai, t=+27/+33, độ dài mật khẩu ±1 và độ dài 0/1.
- **+State:** 029, 037, 038, 039.
- **+Security:** 024.

**Theo priority:**

| Priority | Số case |
|---|---|
| High | 20 (001, 003, 004, 007, 009, 012, 014, 019–022, 024, 026, 027, 029, 031, 032, 034, 037, 038) |
| Medium | 19 |
| Low | 4 (006, 041, 042, 043) |

**Theo FR/SEC:**

| Mục | Số case | ID |
|---|---|---|
| FR-02 | 43 | Mọi case |
| SEC-05 | 5 | 026–030 |
| SEC-01 | 3 | 001, 034, 035 |
| SEC-07 | 2 | 034, 035 |
| SEC-02 | 1 | 036 |
| SEC-03 | 1 | 040 |
| SEC-04, SEC-06 | 0 | N/A (bước 3) |

**Đối chiếu độ phủ:**
- **Bước 1:** đã phủ mọi lớp có oracle (E-V1, E-I1…E-I7, P-V1, P-I1…P-I8, B-V1…B-V3, B-I1…B-I4, H-V1…H-V4).
- **Bước 2:** đã phủ T01–T10, T12, T12-C, T15, T16, T18, T19 và các đường SP-01…SP-08. SP-01 nằm trong case 001.
- **Bước 3:** đã phủ toàn bộ nhóm A, cộng 06b, 10, 11b.
- **Bước 4:** G-xx và S-xx nằm trong AC. E-03 ở case 024; E-04 ở 004; E-05/E-06 ở 020; CT-01 ở 034; CT-02 ở 043; CT-03 ở 014; CT-04 ở 024; CT-05 ở 020.

## 3. Không đưa vào bảng

| Ý tưởng (bước) | Lý do loại / chỉ quan sát |
|---|---|
| E-V2: đăng nhập admin (B1) | Trong 5 tệp được đọc không có fixture hay cách tạo admin |
| E-B1, E-B2, E-B3: email có khoảng trắng đầu/cuối, khác hoa/thường, rất dài (B1) | Chưa có oracle (trim, phân biệt hoa/thường, độ dài tối đa). Riêng ý "không đăng nhập vào tài khoản đang khóa" đã đưa vào 039 |
| P-B1, P-B2: mật khẩu có khoảng trắng, mật khẩu rất dài (B1) | Chưa có oracle về trim và giới hạn độ dài |
| B-I5, SC-09b/c: form-urlencoded, `text/plain`, thiếu Content-Type (B1, B3) | OpenAPI không khai 415; mã trả về và việc chấp nhận 200 chưa có oracle (U-03) |
| B-B1 trùng khóa JSON; B-B2 / SC-09e body lớn, API4 (B1, B3) | Chưa có oracle |
| H-I1: thiếu `X-Student-Id` (B1) | Header là yêu cầu của bài tập, không thuộc spec SUT |
| SP-09 (T11): sai mật khẩu sau khi hết khóa (B2) | Chưa có oracle: bộ đếm có reset khi hết khóa hay không |
| SP-10 (T14): thiếu trường trong lúc khóa (B2) | Chưa có oracle về thứ tự kiểm (400 hay 403) |
| SP-11 (T17): thử trong lúc khóa có gia hạn khóa không (B2) | Chưa có oracle |
| Mốc t=+29/+30/+31 (B2) | Biên đóng/mở chưa có oracle; dễ flaky. Chỉ dùng +27 và +33 |
| SC-05c: lộ tài khoản tồn tại qua 403 khi khóa (B3) | Rủi ro tồn dư được A15 chấp nhận; chỉ ghi chú |
| SC-05d: enumeration qua thời gian phản hồi (B3) | Chưa có oracle; phép đo không ổn định |
| SC-06e: password spraying, API6 (B3) | SRS không yêu cầu chống |
| SC-01 dạng time-based SQLi (B3) | Chưa có oracle; chỉ quan sát thời gian |
| 07d: tên claim role trong JWT (B3) | Tên claim chưa có oracle (U-08) |
| 07f: claim `exp` (B3) | SRS im lặng; A13 |
| 07h: token bị sửa hoặc `alg:none` gọi API khác (B3) | Oracle A3/A13 có, nhưng thuộc API khác, ngoài phạm vi API1 |
| 07i: hai token khác nhau, token cũ còn hiệu lực (B3) | Chưa có oracle |
| 08d: security header, `X-Powered-By` (B3) | Chưa có oracle (S11.1 tr.10 chỉ là tham khảo) |
| 09d: `GET /api/login`, API9 (B3) | OpenAPI không khai 404/405 |
| SC-10: payload XSS có bị phản chiếu không (B3) | SEC-04 là yêu cầu UI; chỉ giữ phần mã trả về (case 042) |
| S-14: `login_attempts`/`locked_until`, khóa dạng hash dưới tên khác (B4) | A6 không cấm; `additionalProperties` không khai (U-04). Chỉ quan sát |
| U-01: chấp nhận `message` thay cho `error` (B4) | Mâu thuẫn giữa A2 và OpenAPI; bảng chấm theo OpenAPI (`error`). Chờ SV quyết định |
| §4.3: tự kiểm bộ assertion bằng body mẫu sai (B4) | Kiểm harness, không gọi SUT; không phải test case |
| OWASP API1/5/7/9/10; SEC-04, SEC-06 (B3) | N/A với login (lý do đã nêu ở bước 3) |

**Lưu ý triển khai:**
- Mỗi case có sự kiện sai mật khẩu dùng một tài khoản riêng (`{{uNN}}`).
- Chạy các case 020, 021, 025, 037, 038, 039 sau cùng vì có thời gian chờ. Có thể kích hoạt khóa song song cho nhiều tài khoản nếu case 025 đã Pass.
- Ghi timestamp thật của từng request vào evidence.

---

### Tệp đã đọc ở bước này
Không đọc thêm. Tôi dùng nội dung đã đọc ở bước 1 từ 5 tệp được phép.
