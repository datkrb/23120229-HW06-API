# Audit bản AI đầu — API 1 `POST /api/login`

Nhãn trong tệp này là **nháp do AI gắn** (chat B, Claude Code Opus 5.5, P03, log `EXEC-P03-001`). Quyết định cuối thuộc về SV.

| Mục | Nội dung |
|---|---|
| Đầu vào | `ai-draft/api1-login/step5-test-cases.md` và `api1-ai-draft.json` (43 case `API1-AI-001…043`), không sửa |
| Oracle | SRS `eshop-sut/README.md` (FR-02, SEC-01…07), spec `api_specification.md`, `openapi/openapi.yaml`, giả định A1–A15 (SV chấp nhận 2026-12-03) |
| Tiêu chí | Oracle đúng; precondition tự đủ và chạy lặp được; bước và thời gian thực thi được; đúng kỹ thuật; không trùng vô ích; assertion đủ mạnh |
| Nhãn | **VALID**: dùng được như AI viết. **INVALID**: có expected/assertion sai so với oracle, có thể Fail sai. **INCOMPLETE**: đúng hướng nhưng thiếu hoặc yếu (assertion, cách ly, nguồn) |

## 1. Thống kê nhãn (nháp)

| Nhãn | Số case | Tỉ lệ |
|---|---|---|
| VALID | 34 | 79.1% |
| INVALID | 2 | 4.7% |
| INCOMPLETE | 7 | 16.3% |
| **Tổng** | **43** | |

- Gate (tính Pass/Fail): 41. Quan sát (`gate: false`): 2 — 023, 043.
- Bỏ hẳn (`dropped`): 0. Không case nào sai hướng tới mức phải bỏ; các chỗ trùng một phần (009/019/024, 008/033, 013/032) có mục đích khác nhau nên giữ.

## 2. Assertion chung (AC) của bước 5 — audit riêng, sửa toàn cục

AC áp cho mọi case nên audit một lần; nhãn từng case ở §3 **không** tính lỗi AC này.

| Thành phần AC | Nhãn | Lý do | Sửa |
|---|---|---|---|
| E-01 body lỗi phải có `error` | **INVALID** | A2 (SV đã chấp nhận) cho phép `{error}` **hoặc** có `message`; bước 4 đã ghi mâu thuẫn U-01 nhưng bước 5 chọn chấm theo `error` → Fail sai nếu SUT trả `message` | Chấp nhận `error` hoặc `message` là string không rỗng; dùng `msgOf(body)` khi so thông báo |
| Mã khóa 403L | VALID | Bước 5 đã ghi `403 (chấp nhận 423/429)` đúng A15. Lệch U-02 nằm ở OpenAPI (chỉ khai 403) → sửa `openapi.yaml` (commit `docs(openapi)` riêng) | Khai thêm 423, 429 cho login |
| G-01…G-06, S-01…S-09 | VALID | Đúng OpenAPI/A1/A6; S-08/S-09 viết tường minh (không chỉ dựa `not` của validator) | Giữ |
| Precondition register | INCOMPLETE | Không nói phải làm gì khi register thất bại → một lỗi register làm Fail hàng loạt case login | Register phải 200 + có `id`, nếu không → BLOCKED |

AC đã sửa ghi đầy đủ ở `testcases/api1-login.cases.json` (`common_assertions`).

## 3. Bảng audit 43 case

| ID | Nhãn nháp | Lý do (thiếu/sai gì) | Nguồn | Hành động sửa | Gate / quan sát |
|---|---|---|---|---|---|
| API1-AI-001 | INVALID | Phần lớn đúng (200 + LoginResponse + trường cấm), nhưng 2 assertion sai/không nguồn: (1) "`name` là string" bắt buộc có `name` trong khi OpenAPI `UserPublic` để `name` không bắt buộc → có thể Fail sai; (2) `user.role == "user"` cho tài khoản tự đăng ký không có trong SRS/spec/A# (U-10) | OpenAPI `UserPublic` (required id, email, role); spec §1.1 (register trả `id`); A6; bước 4 U-10 | Sửa: `name` "nếu có thì là string"; bỏ `role == "user"` khỏi gate, giữ `role ∈ {user, admin}` (gate) và ghi `role` thực tế làm quan sát | gate |
| API1-AI-002 | VALID | Gộp 2 lớp hợp lệ (charset, `Authorization` thừa) đúng quy tắc gộp lớp hợp lệ; oracle `security: []` đủ cho "header bị bỏ qua". Rủi ro chẩn đoán: nếu Fail phải tách nguyên nhân bằng tay | OpenAPI login `security: []`, content `application/json`; S04 tr.21 (gộp lớp hợp lệ) | Giữ nguyên; P05 ghi rõ request nào Fail nếu có | gate |
| API1-AI-003 | VALID | Lớp E-I1, expected 401 + không token đúng FR-02/A7 | FR-02; OpenAPI 401; A2, A7 | Giữ nguyên | gate |
| API1-AI-004 | INCOMPLETE | Expected status đúng A7 (401, chấp nhận 400) nhưng thiếu assertion "nếu 401 thì cùng thông báo với sai thông tin đăng nhập" (bước 4 E-04; mô tả 401 OpenAPI) — case không có response tham chiếu để so; 2/5 giá trị biên của bước 1 bị bỏ | A7; OpenAPI 401 ("cùng thông báo"); FR-02 "không lộ chi tiết"; S11.1 tr.7 | Thêm request tham chiếu (email chưa đăng ký `{{nx}}`) lưu `m0`; với mỗi giá trị nếu 401 thì `msgOf == m0`; bổ sung `test@@domain.com`, `te st@domain.com` | gate |
| API1-AI-005 | VALID | Biên độ dài 0 của email → 400 theo A1 ("rỗng trường") | A1; OpenAPI `LoginRequest`; S04 tr.24–27 | Giữ nguyên | gate |
| API1-AI-006 | VALID | Chỉ khoảng trắng: A1 (rỗng) và A7 (sai định dạng) cùng áp dụng, case chấp nhận cả 400/401 và cấm 200 — đúng | A1, A7 | Giữ nguyên | gate |
| API1-AI-007 | VALID | Thiếu `email` → 400 | A1, A15; OpenAPI `required` | Giữ nguyên | gate |
| API1-AI-008 | VALID | Email sai kiểu (number/bool/null/array/object) → 400 | A1; OpenAPI `type: string` | Giữ nguyên | gate |
| API1-AI-009 | VALID | Sai mật khẩu đơn lẻ → 401, không token; dùng tài khoản riêng nên không nhiễm trạng thái | FR-02; OpenAPI 401; A14 | Giữ nguyên | gate |
| API1-AI-010 | INCOMPLETE | Gắn 4 giá trị mật khẩu "gần đúng" vào một chuỗi phụ thuộc reset bộ đếm (bước 3, 6 đăng nhập đúng): nếu reset (A15) hỏng thì bước 4–5 thành lần sai thứ 3 → 403 và case BVA Fail vì lý do trạng thái, không phải vì lớp giá trị. Lỗi trạng thái đã có case 019 kiểm riêng. Ngoài ra mật khẩu là so khớp chuỗi, "±1 ký tự" là đại diện lớp sai (EP) hơn là biên số | FR-02; A14, A15; S04 tr.21 (mỗi case âm một lớp không hợp lệ); S06.1 (tách kiểm trạng thái) | Sửa thành data-driven 4 lần lặp, mỗi lần một tài khoản mới đăng ký, 1 request sai → 401; bỏ các bước đăng nhập đúng; kỹ thuật `EP+BVA` | gate |
| API1-AI-011 | VALID | Mật khẩu rỗng = biên dưới minLength → 400. (Việc request này có bị tính vào bộ đếm không: xem EXT-002) | A1; OpenAPI `minLength: 1` | Giữ nguyên | gate |
| API1-AI-012 | VALID | Thiếu `password` → 400 | A1, A15; OpenAPI `required` | Giữ nguyên | gate |
| API1-AI-013 | VALID | Password sai kiểu → 400 | A1; OpenAPI `type: string` | Giữ nguyên | gate |
| API1-AI-014 | VALID | JSON hỏng → 400 JSON, không HTML/stack trace — assertion đủ mạnh (kiểm Content-Type và chuỗi stack) | A1, A2; slide API tr.22; OpenAPI `BadRequest400` | Giữ nguyên | gate |
| API1-AI-015 | VALID | Không có body → 400 | A1; OpenAPI `requestBody.required` | Giữ nguyên | gate |
| API1-AI-016 | VALID | Object rỗng `{}` → 400 (khác tầng với 015, không trùng) | A1, A15 | Giữ nguyên | gate |
| API1-AI-017 | VALID | JSON không phải object → 400 | A1; OpenAPI `LoginRequest.type: object` | Giữ nguyên | gate |
| API1-AI-018 | VALID | Credentials trên query string, không body → 400, không token | A1; OpenAPI `requestBody.required`; S11.1 tr.10 | Giữ nguyên | gate |
| API1-AI-019 | VALID | Phủ T02/T03/T05/T06/T18/T19 trong 6 bước, mỗi bước có expected; đúng FR-02 + A14/A15 | FR-02; A14, A15; OpenAPI x-state-machine; S06.1 tr.4–5 | Giữ nguyên | gate |
| API1-AI-020 | VALID | Kích hoạt khóa lần sai 3, kiểm 403L ở +1/+3/+27 kể cả mật khẩu đúng; oracle FR-02 (không hạ theo SUT) | FR-02; A14, A15; OpenAPI `Locked403` | Giữ nguyên; P05 ghi timestamp thật từng request | gate |
| API1-AI-021 | VALID | Hết khóa ở +33 → 200, sau đó bộ đếm về 0 (2 lần sai chưa khóa). Oracle FR-02 30 s; SUT đo ≈180 s → dự kiến Fail = bug candidate, không đổi oracle | FR-02; A15; OpenAPI `correct_password_after_30s` | Giữ nguyên; tài khoản riêng (SUT khóa ≈180 s) | gate |
| API1-AI-022 | VALID | Thiếu `password` giữa chuỗi sai không bị tính (A15 nói rõ) → lần đúng sau đó 200 | A15; A1; FR-02 | Giữ nguyên | gate |
| API1-AI-023 | INCOMPLETE | Bước 1–3 trùng 022; điểm mới duy nhất (bước 4–5: request thiếu trường có làm đứt chuỗi "liên tiếp" không) dựa trên cách hiểu A15 "không tính" = bộ đếm giữ nguyên. A15 chỉ nói không tăng bộ đếm, FR-02 không định nghĩa "liên tiếp" với request bị validation từ chối → oracle suy ra, không đủ làm gate | A15; FR-02 ("liên tiếp"); coverage-check §5 | Chuyển thành case quan sát (`gate: false`): ghi status bước 4–5, không tính Pass/Fail; vẫn kiểm cứng: không 200 kèm token ở bước 5 nếu bước 4 là 403L | quan sát |
| API1-AI-024 | INVALID | Oracle enumeration đúng (FR-02, A7) nhưng assertion `m1.error == m2.error` buộc trường `error`: theo A2 đã chấp nhận, body lỗi có thể dùng `message` → Fail sai nếu SUT trả `message` (U-01). Thiếu so sánh status hai bên | FR-02; A2, A7; OpenAPI 401; S11.1 tr.7; coverage-check §5 U-01 | So `msgOf(m1) == msgOf(m2)` và `status1 == status2 == 401` | gate |
| API1-AI-025 | VALID | Khóa độc lập theo tài khoản (T16/T16-C) | FR-02; A14 | Giữ nguyên | gate |
| API1-AI-026 | VALID | SQLi ở email: 401 (chấp nhận 400), không token, không lỗi SQL — đủ mạnh | SEC-05; A1, A7; S11.1 tr.8 | Giữ nguyên | gate |
| API1-AI-027 | VALID | SQLi cắt điều kiện mật khẩu nhắm tài khoản có thật — kiểm "không vào được tài khoản" | SEC-05; A7; FR-02 | Giữ nguyên | gate |
| API1-AI-028 | VALID | UNION payload: không trả `user`/`token` giả — expected đúng bất kể số cột thật | SEC-05; A1, A7 | Giữ nguyên | gate |
| API1-AI-029 | INCOMPLETE | Trộn SQLi với chuỗi trạng thái trên cùng tài khoản: bước 4 chỉ đúng nếu reset bộ đếm (A15) hoạt động; nếu khóa sớm hơn FR-02 thì bước 2/4 nhận 403 và case SQLi Fail vì lý do lockout → che mất kết quả SEC-05 | SEC-05; FR-02; A14, A15; S04 tr.21 | Sửa thành data-driven 3 payload, mỗi payload một tài khoản mới, 1 request → 401, không token; bỏ bước đăng nhập đúng xen kẽ | gate |
| API1-AI-030 | VALID | Payload phá bảng; kiểm sau đó tài khoản khác vẫn đăng nhập được. Rủi ro thực thi: nếu SQLi thành công DB hỏng → các case sau bị chặn | SEC-05; FR-02 | Giữ nguyên; P05 chạy case này cuối cùng rồi reset SUT | gate |
| API1-AI-031 | VALID | Toán tử NoSQL trong password → 400, không token | A1; OpenAPI `type: string`; OWASP API2 | Giữ nguyên | gate |
| API1-AI-032 | VALID | Password là mảng chứa mật khẩu đúng / boolean → 400, không token (không trùng 013: khác giá trị và mục đích bypass) | A1; OpenAPI `type: string` | Giữ nguyên | gate |
| API1-AI-033 | VALID | Email là object toán tử / mảng chứa email thật → 400 (mục đích injection, khác 008) | A1; OpenAPI `type: string` | Giữ nguyên | gate |
| API1-AI-034 | VALID | Có precondition forgot-password để `reset_token` có giá trị rồi mới kiểm vắng mặt — đúng cách làm assertion trường cấm có ý nghĩa | OpenAPI `UserPublic.not`; SEC-01, SEC-07; A6; spec §1.3 | Giữ nguyên | gate |
| API1-AI-035 | VALID | Oracle suy ra nhưng chặt: spec §1.2 gọi `token` là JWT (RFC 7519/7515 → 3 đoạn, có chữ ký); `alg: none` không thể là "JWT Token hợp lệ" theo SEC-02; payload không được chứa mật khẩu/OTP theo SEC-01/SEC-07. → giữ gate | Spec §1.2; SEC-01, SEC-02, SEC-07 | Giữ nguyên, gate | gate |
| API1-AI-036 | INCOMPLETE | Expected "khác 401" quá yếu: 403/404/500 cũng Pass. Spec §2 nói các API Users dùng token Bearer, `GET /api/users/me` là đọc thành công → phải 2xx. Schema `/users/me` không có trong OpenAPI nên không kiểm body | FR-02 (token dùng cho Bearer); SEC-02; spec §2, §2.1 | Bước 2 expected 200 (chấp nhận 2xx), không 401/403; body chỉ quan sát. Giữ gate (oracle suy ra từ spec §2) | gate |
| API1-AI-037 | VALID | Đổi `X-Forwarded-For` không vượt khóa theo tài khoản | FR-02; A14 | Giữ nguyên | gate |
| API1-AI-038 | VALID | Gửi `login_attempts`/`locked_until` không vượt khóa (mass assignment) | A14; FR-02; OWASP API3 | Giữ nguyên | gate |
| API1-AI-039 | VALID | Oracle suy ra nhưng chắc: dù SUT coi email khác hoa/thường hay có khoảng trắng là cùng hay khác tài khoản, kết quả 200 chỉ có thể là đăng nhập vào tài khoản đang khóa → vi phạm FR-02/A14. Assertion "không 200" không phụ thuộc cách chuẩn hóa email → giữ gate | FR-02; A14 | Giữ nguyên, gate | gate |
| API1-AI-040 | INCOMPLETE | Mục tiêu đúng (mass assignment `role`), nhưng expected `user.role == "user"` dựa trên giả định role mặc định của tài khoản đăng ký (U-10, không có A#). SEC-03 dẫn không đúng chỗ (nói về API admin) | OWASP API3 (mass assignment); OpenAPI `UserPublic.role`; bước 4 U-10 | So với chính tài khoản đó: bước 1 đăng nhập sạch lấy `role0` (và role trong JWT), bước 2 gửi thêm `"role":"admin"` → `user.role == role0`, JWT không đổi role. Không cần biết role mặc định | gate |
| API1-AI-041 | VALID | Oracle suy ra từ spec §1.1 (register trả `id`) — `user.id`/`email` phải là của tài khoản đăng nhập; chắc chắn nên giữ gate | OpenAPI; spec §1.1; OWASP API3 | Giữ nguyên, gate | gate |
| API1-AI-042 | VALID | Payload XSS ở email: mã 401/400 và Content-Type JSON (không render HTML) — kiểm được ở mức API; phần phản chiếu payload chỉ quan sát | A7; OpenAPI; SEC-04 (UI, chỉ tham khảo) | Giữ nguyên | gate |
| API1-AI-043 | INCOMPLETE | Phụ thuộc API khác (`PUT /api/users/me`) chỉ để kiểm kiểu trường không bắt buộc; nếu PUT lỗi thì case bị chặn; assertion "nếu có thì là string" trùng AC của mọi case 200 → giá trị thấp | OpenAPI `UserPublic`; spec §2.2 | Chuyển thành case quan sát (`gate: false`); P05 có thể bỏ qua nếu PUT không chạy | quan sát |

## 4. Case có oracle suy ra / một phần — giữ gate hay quan sát

| Case | Quyết định nháp | Lý do |
|---|---|---|
| 023 | quan sát | A15 chỉ nói "không tính vào bộ đếm"; FR-02 không định nghĩa "liên tiếp" với request bị validation từ chối |
| 035 | gate | Spec gọi `token` là JWT; `alg: none` hoặc lộ mật khẩu/OTP trong payload trái SEC-01/02/07 |
| 036 | gate (sửa expected 2xx) | Spec §2: các API Users dùng token Bearer → token mới phải truy cập được `/users/me` |
| 039 | gate | "Không 200 khi tài khoản đang khóa" đúng với mọi cách chuẩn hóa email |
| 040 | gate (sửa) | Bỏ phụ thuộc role mặc định (U-10): so với role của chính tài khoản khi đăng nhập sạch |
| 041 | gate | `id` do register trả về (spec §1.1) là định danh của tài khoản đăng nhập |
| 043 | quan sát | Phụ thuộc `PUT /users/me`; assertion trùng AC |

## 5. Rủi ro thực thi (cho P05)

- **Oracle lockout giữ theo FR-02** (3 lần sai, khóa 30 s). Probe P01 cho thấy SUT khóa từ lần sai thứ 2 và khóa ≈180 s (`evidence/setup/api-contract.md` §8). Đó là bug candidate, không hạ oracle. Dự kiến các case 019, 020, 021, 022, 025 và EXT-002, EXT-003, EXT-004 sẽ Fail. Khi Fail phải ghi đúng bước lệch.
- **Mỗi case có lần sai dùng một tài khoản riêng** đăng ký theo `{run}`. Vì SUT khóa ≈180 s, dùng chung tài khoản sẽ làm nhiễm trạng thái sang case sau. Riêng 010 và 029 (bản sửa) mỗi lần lặp dùng một tài khoản.
- **Không gửi mật khẩu sai cho tài khoản seed** (`admin@eshop.com`, user mặc định). Các tài khoản này dùng chung với API 2/3.
- **Case chờ thời gian** (020, 021, 025, 037, 038, 039, EXT-001, EXT-003, EXT-004) chạy sau cùng. Có thể khóa nhiều tài khoản song song, nhưng chỉ khi 025 (khóa độc lập theo tài khoản) đã Pass. Ghi timestamp thật của từng request.
- **030 (`DROP TABLE`) chạy cuối cùng, sau đó reset SUT.** Nếu SQLi thành công, DB hỏng và mọi case sau sẽ bị chặn.
- **Collection hiện có** (`postman/`) sinh từ `openapi.yaml` cũ. Sau khi sửa `ErrorResponse` (U-01) và mã 423/429 (U-02), P05 phải sinh lại collection.
