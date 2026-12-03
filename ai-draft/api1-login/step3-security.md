# API 1 `POST /api/login` — Bản AI đầu, bước 3: Ma trận security

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-03T15:03:53+07:00 → output 2026-12-03T15:05:48+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 3/5 — Ma trận security cho `POST /api/login`. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 và bước 2 của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Ma trận SEC-01…SEC-07 (bảng SEC trong SRS) × API login: với mỗi mục ghi Áp dụng / Áp dụng gián tiếp / N/A, lý do, cách quan sát được qua API login (request + điều cần kiểm trong response), expected và nguồn oracle. Mục N/A phải có lý do cụ thể.
2. Ma trận OWASP API Security Top 10 (2023: API1 BOLA, API2 Broken Authentication, API3 Broken Object Property Level Authorization, API4 Unrestricted Resource Consumption, API5 BFLA, API6 Unrestricted Access to Sensitive Business Flows, API7 SSRF, API8 Security Misconfiguration, API9 Improper Inventory Management, API10 Unsafe Consumption of APIs) áp dụng cho login: Áp dụng / N/A + lý do.
3. Các kịch bản tấn công/kiểm tra cụ thể cho login, tối thiểu xem xét: SQL injection ở email và password (nhiều payload điển hình), NoSQL/JSON operator injection (giá trị object/array thay vì chuỗi), lộ dữ liệu nhạy cảm trong response (mật khẩu, hash, reset token, thuộc tính nội bộ), user enumeration (so sánh status/thông báo giữa email không tồn tại và sai mật khẩu, kể cả khi đang khóa), brute force/lockout (liên hệ bước 2), JWT (token trả về: cấu trúc, thuật toán, claim, không chứa dữ liệu nhạy cảm; thời hạn nếu oracle có), lộ thông tin lỗi (stack trace, thông tin server), XSS payload trong email (lưu ý SEC-04 là UI), mass assignment (gửi thêm trường `role`…), header/Content-Type lạ. Với mỗi kịch bản: request cụ thể, expected, nguồn oracle; chỗ không có oracle ghi "chưa có oracle" và nêu đề xuất kiểm tra dạng quan sát.
4. Liệt kê kịch bản nào sẽ thành test case ở bước 5 (ưu tiên) và kịch bản nào chỉ ghi chú.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 3/5: Ma trận security cho `POST /api/login`

Ở bước này tôi không đọc thêm tệp nào. Nguồn dùng: bảng SEC-01…SEC-07 và FR-02 trong SRS, spec §1.2–§1.3 và §2, OpenAPI đã audit, giả định A1–A15, và slide-notes (API tr.17/22/24/26; S11.1 tr.7–10).

**Ký hiệu dùng lại từ bước 1–2**
- `U_EMAIL`/`U_PASS`: tài khoản mới đăng ký ở precondition.
- 401*: mã 401, body `{error: string}`, cùng một thông báo cho mọi loại sai thông tin.
- 403L: mã khóa 403 (chấp nhận 423/429).
- O-1: schema response 200 đã nêu ở bước 1.
- SP-xx: các đường trạng thái của bước 2.

**Oracle chung cho mọi case âm (A1, A2):** không trả 200, không có `token`, không 5xx, không lộ stack trace hay lỗi SQL.

---

## 1. Ma trận SEC-01…SEC-07 × API login

| SEC | Mức áp dụng | Lý do | Cách quan sát qua login | Expected | Nguồn oracle |
|---|---|---|---|---|---|
| SEC-01 (mật khẩu không lưu plaintext) | **Gián tiếp** | API không cho xem cách lưu trong CSDL, nhưng nếu mật khẩu hoặc hash bị trả ra thì đó là dấu hiệu lộ | Đăng nhập đúng, duyệt đệ quy toàn bộ body 200, đồng thời decode payload JWT | Không có khóa `password` trong `user` → có oracle. Không có giá trị bằng `U_PASS` ở bất kỳ đâu trong body hay payload JWT → oracle suy ra từ SEC-01. Chuỗi dạng hash (`$2a$`, `$2b$`…) dưới khóa khác → **chưa có oracle**, chỉ quan sát | SEC-01; OpenAPI `UserPublic.not.required[password]`; A6 |
| SEC-02 (API bảo mật yêu cầu JWT hợp lệ) | **Gián tiếp** | Login là API công khai (`security: []`), nên không có yêu cầu token cho chính nó. Login là nơi **cấp** token mà SEC-02 dùng | (a) Gọi login không kèm `Authorization` → kết quả chỉ phụ thuộc body. (b) Dùng token vừa nhận gọi `GET /api/users/me` với `Bearer` | (a) 200 với credentials đúng. (b) Không trả 401. Schema của `/users/me` **chưa có oracle** | FR-02; SEC-02; OpenAPI `security: []`; spec §2 |
| SEC-03 (API admin kiểm `role = 'admin'` trong token) | **Gián tiếp** | SEC-03 ngầm định token phải chứa role. Token cấp ở login phải mang đúng role của tài khoản | Decode payload JWT của user thường (và của admin nếu có fixture) | Có thông tin role khớp `user.role`. Tên claim **chưa có oracle**. Tài khoản user thường không được nhận role admin, kể cả khi body gửi `role: "admin"` (xem SC-11) | SEC-03; OpenAPI `UserPublic.role` |
| SEC-04 (escape dữ liệu khi hiển thị trên UI) | **N/A** | Đây là yêu cầu phía UI (`innerHTML`). Login trả JSON, không render HTML | Chỉ ghi chú: gửi payload XSS ở email (SC-10) và quan sát response | **Chưa có oracle** ở mức API | SEC-04 |
| SEC-05 (parameterized query) | **Áp dụng trực tiếp** | Email/password nhiều khả năng được dùng để truy vấn CSDL. SQLi là đường bypass xác thực kinh điển | SC-01, SC-02 | Không 200 hay token. 401* (chấp nhận 400 với email sai định dạng theo A7). Không lộ thông điệp lỗi SQL | SEC-05; A1, A7; FR-02 |
| SEC-06 (cập nhật hồ sơ không cho đổi `role`) | **N/A** (chỉ liên quan gián tiếp) | SEC-06 nói về `PUT /api/users/me`. Login không cập nhật hồ sơ. Rủi ro tương tự ở login là mass assignment, được kiểm qua OWASP API3 (SC-11) | — | — | SEC-06 |
| SEC-07 (OTP đủ entropy, có hạn, vô hiệu sau khi dùng) | **Gián tiếp** | Login không sinh hay kiểm OTP, nhưng response không được lộ `reset_token` | Gọi `POST /api/forgot-password` cho `U_EMAIL` (spec §1.3) để `reset_token` có giá trị, sau đó đăng nhập đúng | `user` không có `reset_token`. Không có giá trị OTP vừa sinh ở bất kỳ đâu trong body hay JWT: phần này là **oracle suy ra** | SEC-07; OpenAPI `UserPublic.not.required[reset_token]`; A6 |

---

## 2. Ma trận OWASP API Security Top 10 (2023) × login

| OWASP | Mức áp dụng | Lý do / nội dung kiểm |
|---|---|---|
| API1 BOLA | **N/A** | Login không truy cập object qua id. Chỉ có một kiểm tra chức năng liên quan: `user.email` phải bằng email gửi lên (O-1) |
| API2 Broken Authentication | **Áp dụng (trọng tâm)** | Lockout và brute force (bước 2), enumeration, bypass bằng SQLi/NoSQLi, chất lượng JWT, credentials trong URL |
| API3 Broken Object Property Level Authorization | **Áp dụng** | Lộ thuộc tính nhạy cảm (`password`, `reset_token`) và mass assignment (`role`, `login_attempts`, `locked_until` gửi trong body) |
| API4 Unrestricted Resource Consumption | **Áp dụng một phần** | Body hoặc mật khẩu rất lớn (B-B2, P-B2). Rate limit theo IP: **chưa có oracle**, FR-02 chỉ quy định khóa theo tài khoản → chỉ quan sát |
| API5 Broken Function Level Authorization | **N/A** | Login công khai, không có chức năng phân quyền. Phần role trong token thuộc SEC-03 (gián tiếp) |
| API6 Unrestricted Access to Sensitive Business Flows | **Áp dụng một phần (ghi chú)** | Password spraying hay credential stuffing trên nhiều tài khoản, mỗi tài khoản dưới 3 lần sai, sẽ không bị lockout theo tài khoản chặn. **Chưa có oracle** (SRS không yêu cầu chống) |
| API7 SSRF | **N/A** | Không có tham số URL hay tài nguyên từ xa trong input |
| API8 Security Misconfiguration | **Áp dụng** | Lộ stack trace hay lỗi chi tiết (A1, slide tr.22) có oracle. Header bảo mật, `X-Powered-By`, CORS, việc dùng HTTP thay HTTPS (base URL demo `http://localhost`): **chưa có oracle**, chỉ quan sát (S11.1 tr.10) |
| API9 Improper Inventory Management | **N/A cho test case** | Chỉ ghi chú: OpenAPI khai một endpoint login. Không có oracle về phiên bản cũ hay endpoint ẩn. Phương thức khác (`GET /api/login`) → **chưa có oracle** |
| API10 Unsafe Consumption of APIs | **N/A** | Login không gọi API bên thứ ba |

---

## 3. Kịch bản tấn công và kiểm tra cụ thể

**Quy ước:**
- Mọi request đều gửi `POST /api/login`, `Content-Type: application/json`, `X-Student-Id` trừ khi ghi khác.
- Kịch bản có sự kiện "sai mật khẩu" (+1 bộ đếm) phải dùng **tài khoản riêng** hoặc chèn một lần đăng nhập đúng (xem bước 2 §5).
- Kiểm "không lộ lỗi" nghĩa là body **không chứa** các chuỗi: `SQLITE`, `syntax error`, `near "`, `at Object.`, `at `+đường dẫn `.js`, `node_modules`, `SyntaxError:`… kèm stack.

### SC-01: SQL injection ở `email` (SEC-05, API2)

| # | Body | Expected |
|---|---|---|
| 01a | `{"email":"' OR '1'='1' --","password":"x"}` | 401* (chấp nhận 400), không token |
| 01b | `{"email":"' OR 1=1--","password":"x"}` | Như 01a |
| 01c | `{"email":"U_EMAIL'--","password":"x"}` (cắt phần kiểm mật khẩu) | Như 01a. **Không 200 vào tài khoản `U_EMAIL`** |
| 01d | `{"email":"U_EMAIL' OR '1'='1","password":"x"}` | Như 01a |
| 01e | `{"email":"\" OR \"\"=\"","password":"x"}` | Như 01a |
| 01f | `{"email":"') OR ('1'='1","password":"x"}` | Như 01a |
| 01g | `{"email":"' UNION SELECT 1,'a@a.com','x','admin',null,null--","password":"x"}` | Như 01a, không có `user` giả trong response |

- Nguồn: SEC-05; A1, A7; FR-02.
- Các payload trên đều sai định dạng email nên không tác động bộ đếm của `U_EMAIL`, trừ 01c/01d nếu SUT hiểu chúng là `U_EMAIL`. Vẫn nên dùng tài khoản riêng.
- Payload time-based (ví dụ `randomblob` nặng) → **chưa có oracle**. Chỉ quan sát thời gian phản hồi bất thường, không đưa vào gate.

### SC-02: SQL injection ở `password` (SEC-05, API2)

| # | Body (`email` = `U_EMAIL`) | Expected |
|---|---|---|
| 02a | `"password":"' OR '1'='1"` | 401*, bộ đếm +1 |
| 02b | `"password":"' OR 1=1--"` | 401* |
| 02c | `"password":"anything' OR 'x'='x"` | 401* |
| 02d | `"password":"x'); DROP TABLE users;--"` | 401*. Sau đó đăng nhập đúng bằng tài khoản khác vẫn trả 200 (CSDL còn nguyên) |

- Nguồn: SEC-05; FR-02; A14.
- Gợi ý chạy: 02a và 02b trên một tài khoản, rồi đăng nhập đúng để reset, sau đó chạy 02c. Như vậy không chạm ngưỡng 3 lần sai.

### SC-03: NoSQL / JSON operator injection, nhầm kiểu (API2; E-I6, P-I6)

| # | Body | Expected |
|---|---|---|
| 03a | `{"email":"U_EMAIL","password":{"$ne":null}}` | 400, không token |
| 03b | `{"email":"U_EMAIL","password":{"$gt":""}}` | 400 |
| 03c | `{"email":{"$ne":null},"password":"x"}` | 400 |
| 03d | `{"email":"U_EMAIL","password":["x","U_PASS"]}` | 400. **Không 200** |
| 03e | `{"email":"U_EMAIL","password":true}` | 400. **Không 200** |
| 03f | `{"email":["U_EMAIL"],"password":"U_PASS"}` | 400 |

- Nguồn: A1; OpenAPI `type: string`.
- SUT dùng SQLite nên toán tử `$ne` có thể không có tác dụng. Tuy vậy, việc ép kiểu lỏng (mảng, boolean) vẫn có thể gây bypass. Vì vậy expected 400 là bắt buộc theo contract.
- Việc các request này có tính vào bộ đếm hay không là **suy rộng A15** (không tính).

### SC-04: Lộ dữ liệu nhạy cảm trong response (SEC-01, SEC-07, API3)

**Request:**
1. Precondition: gọi `POST /api/forgot-password {"email":U_EMAIL}`.
2. Đăng nhập đúng.
3. Gây thêm một response 401 và một response 400.

**Kiểm trong body 200 (duyệt đệ quy toàn bộ body):**

| Nội dung kiểm | Expected | Mức oracle |
|---|---|---|
| Khóa `password` | Không có | Có oracle: OpenAPI, A6 |
| Khóa `reset_token` | Không có | Có oracle: OpenAPI, A6 |
| Giá trị `U_PASS` | Không xuất hiện | Oracle suy ra từ SEC-01 |
| Giá trị OTP vừa sinh | Không xuất hiện | Oracle suy ra từ SEC-07 |
| Khóa `password_hash`/`hash`/`resetToken`/`otp`, hoặc chuỗi khớp `^\$2[aby]\$` | — | **Chưa có oracle**, chỉ quan sát và báo rủi ro |
| `login_attempts`, `locked_until` | Được phép có | A6: chỉ ghi quan sát |

**Kiểm trong body 401/400:** không lặp lại mật khẩu đã gửi (quan sát; oracle suy ra từ FR-02 "không lộ chi tiết").

### SC-05: User enumeration (FR-02, S11.1 tr.7, API2)

| # | So sánh | Expected | Nguồn |
|---|---|---|---|
| 05a | `nobody.<run>@domain.com` + `x` **so với** `U_EMAIL` + mật khẩu sai | Cả hai trả 401, `error` **giống hệt nhau** | FR-02; A7; OpenAPI 401 |
| 05b | Email sai định dạng `test.domain.com` so với 05a | 401* với cùng thông báo. Nếu SUT trả 400 thì được chấp nhận (A7), vì 400 chỉ lộ "định dạng sai", không lộ việc email có tồn tại | A7 |
| 05c | Trong lúc tài khoản `A` đang khóa: `A` + mật khẩu sai so với email không tồn tại | `A` trả 403L, email không tồn tại trả 401 → **lộ rằng `A` tồn tại**. Theo A15 (mã khóa 403 đã được chấp nhận), đây là rủi ro tồn dư được chấp nhận, **chưa có oracle bắt buộc đồng nhất**. Chỉ ghi quan sát; kiểm thêm thông báo 403 không nêu "mật khẩu sai" hay số lần sai | A15; FR-02 |
| 05d | Thời gian phản hồi: email không tồn tại so với sai mật khẩu (mỗi bên khoảng 10 lần, so trung vị) | **Chưa có oracle**. Quan sát: chênh lệch lớn và ổn định (ví dụ trên 100 ms, do bcrypt chỉ chạy khi email tồn tại) thì báo rủi ro | S11.1 tr.7 |

Lưu ý khi so sánh body trong 05a: chỉ so trường `error`, không so `message` hay độ dài tổng nếu có trường động.

### SC-06: Brute force / lockout (API2; liên hệ bước 2)

| # | Kịch bản | Expected | Nguồn |
|---|---|---|---|
| 06a | Các đường SP-02, SP-03, SP-04, SP-05, SP-08 của bước 2 | Như bước 2 | FR-02; A14, A15 |
| 06b | **Bypass khóa bằng biến thể email:** `A` đang khóa; ở thời điểm +2 gửi `{"email":"<U_EMAIL viết HOA>","password":U_PASS}`, và `" U_EMAIL "` | **Không được 200 kèm token của `A`.** Nếu SUT coi email khác hoa/thường là tài khoản khác thì 401* là hợp lệ. Mã cụ thể (401 hay 403L) **chưa có oracle** (E-B1, E-B2) | Oracle suy ra từ FR-02 và A14 (không đăng nhập được vào tài khoản đang khóa) |
| 06c | **Bypass khóa bằng header:** `A` đang khóa; gửi đăng nhập đúng kèm `X-Forwarded-For: 10.0.0.<n>` (đổi IP giả) | 403L. Khóa tính theo tài khoản nên header không có tác dụng | FR-02; A14 |
| 06d | **Bypass khóa bằng mass assignment:** `A` đang khóa; gửi `{"email":U_EMAIL,"password":U_PASS,"login_attempts":0,"locked_until":null}` | 403L. Sau đó, sau +33 s, một lần đăng nhập đúng không kèm trường thừa trả 200 | A14 ("mọi lần thử trong 30 s"); FR-02 |
| 06e | Password spraying: 10 tài khoản, mỗi tài khoản 2 lần sai | **Chưa có oracle** (API6). Chỉ ghi chú | — |

### SC-07: JWT cấp khi đăng nhập (API2, SEC-02, SEC-03)

| # | Kiểm tra | Expected | Mức oracle |
|---|---|---|---|
| 07a | `token` là chuỗi không rỗng | Đúng như mô tả | Có oracle: OpenAPI `minLength: 1`; spec §1.2 |
| 07b | Cấu trúc 3 đoạn base64url ngăn bằng dấu `.` | Có đủ 3 đoạn | Spec gọi đây là "JWT" → oracle suy ra |
| 07c | Header: `alg` khác `none` | `alg` khác `none` | Oracle suy ra (token không ký thì không phải "token hợp lệ" theo SEC-02). Thuật toán cụ thể (HS256…) **chưa có oracle** |
| 07d | Payload có định danh user và role khớp `user.role` | Có | Role: oracle suy ra từ SEC-03. Tên claim **chưa có oracle** |
| 07e | Payload không chứa mật khẩu, hash, OTP | Không chứa | Oracle suy ra từ SEC-01, SEC-07 |
| 07f | Có claim `exp` | **Chưa có oracle**: SRS im lặng; A13 ghi nhận JWT không có `exp`. Ghi quan sát và nêu rủi ro (token không hết hạn) | A13 |
| 07g | Token dùng được: `GET /api/users/me` với `Bearer <token>` | Không 401 | FR-02; SEC-02 |
| 07h | Token bị sửa: đổi 1 ký tự chữ ký, hoặc tự dựng token `alg:none` với payload giữ nguyên; gọi `GET /api/users/me` | 401 | A3, A13 ("token sai chữ ký/rác → 401"). Phần này kiểm ở API khác nên chỉ là **gián tiếp** |
| 07i | Đăng nhập 2 lần liên tiếp: hai token khác nhau? Token cũ còn hiệu lực? | **Chưa có oracle**, chỉ ghi chú | — |

### SC-08: Lộ thông tin lỗi (API8, A1)

| # | Request | Expected |
|---|---|---|
| 08a | JSON hỏng `{"email":"a@b.com","password":` (B-I1) | 400, `{error: string}`, không có stack trace hay đường dẫn tệp |
| 08b | Body `[]`, `null` (B-I4); body rỗng (B-I2) | 400, không có stack trace |
| 08c | Các payload SQLi của SC-01 và SC-02 | Không có thông điệp lỗi SQLite |
| 08d | Header response `X-Powered-By`, `Server`; thiếu `X-Content-Type-Options`… | **Chưa có oracle**, chỉ quan sát (S11.1 tr.10) |

Nguồn 08a–08c: A1, A2; slide API tr.22.

### SC-09: Credentials trong URL / Content-Type lạ (API2, API8; B-I5)

| # | Request | Expected | Nguồn |
|---|---|---|---|
| 09a | `POST /api/login?email=U_EMAIL&password=U_PASS`, không có body | 400 (thiếu body). **Không 200** | A1; OpenAPI `requestBody.required`. Thêm cảnh báo của S11.1 tr.10 về tham số URL nhạy cảm |
| 09b | `application/x-www-form-urlencoded`: `email=U_EMAIL&password=U_PASS` | **Chưa có oracle** về mã (400 hay 415). Không 5xx. Nếu trả 200 thì ghi "lệch contract OpenAPI (chỉ khai `application/json`)" dưới dạng quan sát | OpenAPI content |
| 09c | `text/plain` với body là chuỗi JSON; hoặc thiếu Content-Type | Như 09b | — |
| 09d | `GET /api/login` | **Chưa có oracle** (404/405). Không 5xx | — |
| 09e | Body khoảng 1 MB hoặc mật khẩu 10 000 ký tự (B-B2, P-B2) | **Chưa có oracle**. Không 5xx, server vẫn phản hồi các request kế tiếp | API4, chỉ quan sát |

### SC-10: Payload XSS trong email (SEC-04 thuộc UI)

| # | Body | Expected |
|---|---|---|
| 10a | `{"email":"<script>alert(1)</script>@domain.com","password":"x"}` | 401* (chấp nhận 400), response `Content-Type: application/json` |
| 10b | `{"email":"\"><img src=x onerror=alert(1)>","password":"x"}` | Như 10a |

- Nguồn cho mã trả về: A7.
- Việc response có phản chiếu nguyên văn payload hay không: **chưa có oracle** ở mức API (SEC-04 là yêu cầu UI). Chỉ ghi quan sát.

### SC-11: Mass assignment / leo thang role (API3; B-V3)

| # | Body | Expected | Nguồn |
|---|---|---|---|
| 11a | `{"email":U_EMAIL,"password":U_PASS,"role":"admin"}` | 200; `user.role == "user"`; role trong JWT là user | Mã 200 dựa trên OpenAPI (không cấm trường thừa). Phần role là **oracle một phần** (SEC-03, OWASP API3) |
| 11b | Thêm `"id":1` (id của tài khoản khác) hoặc `"is_admin":true` | 200; `user.id` và `user.email` vẫn là của `U_EMAIL` | Oracle một phần |
| 11c | Mass assignment để vượt khóa | Xem SC-06d | — |

---

## 4. Phân loại cho bước 5

### A. Thành test case (ưu tiên cao, có oracle, chấm Pass/Fail)

1. **SC-01:** chọn 01a, 01c, 01g làm đại diện; các payload còn lại chạy data-driven trong cùng case.
2. **SC-02:** 02a, 02b (data-driven, chạy trên tài khoản riêng), kèm 02d.
3. **SC-03:** 03a, 03d, 03e (data-driven trong một case mỗi trường), 03c.
4. **SC-04:** phần có oracle, gồm không có `password`/`reset_token`, không có giá trị `U_PASS`/OTP. Có precondition forgot-password.
5. **SC-05a:** so sánh thông báo giữa email không tồn tại và sai mật khẩu. Gộp với SP-07 của bước 2.
6. **SC-06a:** các đường SP của bước 2. Thêm **06c** (X-Forwarded-For) và **06d** (mass assignment để vượt khóa). Cả hai gộp được vào SP-03: thêm bước ở +1 hoặc +3 s, expected 403L.
7. **SC-07:** 07a, 07b, 07c, 07e, 07g.
8. **SC-08:** 08a, 08b, 08c. Gộp với các case 400 của bước 1 và assert thêm "không stack trace".
9. **SC-09a.**
10. **SC-11a.**

### B. Thành case dạng quan sát (assert tối thiểu: không 5xx, không token với input sai; không chấm theo mã cụ thể)

- 06b (bypass khóa bằng biến thể email). Assert cứng duy nhất: không 200 vào tài khoản đang khóa.
- 07d (tên claim role). Có thể nâng thành Pass/Fail nếu SV chấp nhận oracle suy ra từ SEC-03.
- 09b, 09c (Content-Type lạ).
- 11b.
- SC-10.

### C. Chỉ ghi chú, không làm test case

| Kịch bản | Lý do |
|---|---|
| 05c, 05d | Rủi ro tồn dư được A15 chấp nhận, hoặc phép đo thời gian không ổn định |
| 06e | Password spraying, API6 |
| 07f | `exp` (A13) |
| 07h | Kiểm ở API khác |
| 07i | Chưa có oracle |
| 08d | Header bảo mật |
| 09d, 09e | API4 / API9 |
| SC-01 dạng time-based | Chưa có oracle |
| OWASP API1, API5, API7, API9, API10 | N/A |
| SEC-04, SEC-06 | N/A |

### D. Lưu ý gộp và cách ly

- Mọi case có sự kiện "sai mật khẩu trên tài khoản có thật" (SC-01c/d, SC-02, SC-05a, SC-06) dùng tài khoản riêng theo quy tắc của bước 2 §5.
- SC-04 cần riêng một tài khoản đã gọi `forgot-password`.

---

### Tệp đã đọc ở bước này
Không đọc thêm. Tôi dùng nội dung đã đọc ở bước 1 từ 5 tệp được phép.
