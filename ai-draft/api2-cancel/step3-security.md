# API 2 `PUT /api/orders/:id/cancel` — Bản AI đầu, bước 3: Ma trận security

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:15:05+07:00 → output 2026-12-08T12:16:17+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 3/5 — Ma trận security cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 và bước 2 của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Ma trận SEC-01…SEC-07 × API này: Áp dụng / Gián tiếp / N/A + lý do, cách quan sát, expected, nguồn oracle.
2. Ma trận OWASP API Security Top 10 (2023: API1 BOLA … API10) áp dụng cho API hủy đơn: Áp dụng / N/A + lý do.
3. Kịch bản cụ thể, tối thiểu xem xét: BOLA/IDOR hủy đơn của user khác (A4, FR-11), thiếu/sai/rác token và token sai chữ ký (A3, A13, SEC-02), admin gọi endpoint hủy của user (A12), path injection (SQLi trong `:id`, id rất lớn/âm), mass assignment qua body (`status`, `user_id`, `total_amount`), lộ thông tin trong lỗi (stack trace, lộ việc đơn tồn tại), hủy lặp lại/race. Với mỗi kịch bản: request cụ thể, expected, nguồn oracle; không có oracle ghi rõ và đề xuất kiểm tra dạng quan sát.
4. Liệt kê kịch bản sẽ thành case ở bước 5 (ưu tiên) và kịch bản chỉ ghi chú.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 3/5: Ma trận security cho `PUT /api/orders/:id/cancel`

**Input:** bước 1 (lớp ID-\*, AU-\*, BD-\*, HD-\*) và bước 2 (T1–T13, S1–S7, fixture, quy tắc BLOCKED).

**Kỹ thuật:** slide API tr.17 (ma trận AuthN/AuthZ, BOLA), tr.22 và tr.24 (mã lỗi, không lộ stack trace), tr.26 (OWASP API Top 10 2023); slide S11.1 tr.7–10.

**Quy ước:**
- Mọi request đều gửi `X-Student-Id: 23120229`.
- "Read-back" là `GET /api/orders/:id` bằng token chủ đơn, hoặc `GET /api/admin/orders` bằng `T_ADM` (bước 2 §3).
- Body lỗi chấm theo `ErrorResponse` (A2).

---

## 1. Ma trận SEC-01…SEC-07 × API2

| SEC | Yêu cầu (SRS §9) | Mức | Lý do | Cách quan sát | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| SEC-01 | Mật khẩu không lưu plaintext | N/A | API2 không nhận, không xử lý và không trả mật khẩu | (Nếu muốn) kiểm body 200/lỗi không chứa trường `password` | Không có `password` (quan sát) | SEC-01; OpenAPI `MessageResponse`/`ErrorResponse` không có trường này |
| SEC-02 | API bảo mật phải yêu cầu JWT hợp lệ | **Áp dụng** | Hủy đơn làm đổi dữ liệu và cần định danh chủ đơn. Spec §4 ghi "Yêu cầu Header: Authorization: Bearer"; OpenAPI `security: bearerAuth` | Gọi không token, token sai định dạng/rỗng/rác/sai chữ ký trên đơn `pending`, rồi read-back | 401 + `ErrorResponse`; đơn vẫn `pending` | SEC-02; A3; A13; OpenAPI 401 |
| SEC-03 | API admin phải kiểm `role = 'admin'` | Gián tiếp | API2 không phải API admin. Nhưng FR-10 quy định chỉ admin được thao tác khi đơn ở `shipping`, nên API2 không được thành đường vòng để user làm việc của admin | User gọi API2 trên đơn `shipping` (T3), hoặc gửi body `{"status":"delivered"}` (BD-I1) | T3: 400/409, vẫn `shipping`. BD-I1: read-back là `canceled`, không phải giá trị trong body | FR-10; FR-20; A9; spec §4.6 |
| SEC-04 | Escape dữ liệu khi hiển thị UI | N/A | API2 không nhận chuỗi người dùng để lưu và hiển thị. `shipping_address` không bị API này đổi | — | — | — |
| SEC-05 | Parameterized query | **Áp dụng** | `:id` là input của người dùng và đi vào truy vấn CSDL | Gửi payload SQLi trong `:id`, rồi read-back các đơn khác của U1 và U2 | 400 (chấp nhận 404); không đơn nào đổi trạng thái; không 500 hay lộ lỗi SQL | SEC-05; A5; A1 |
| SEC-06 | Không cho đổi `role` từ client (API hồ sơ) | Gián tiếp | Câu chữ SEC-06 chỉ nói API hồ sơ. Tinh thần chống mass assignment áp được cho body thừa của API2 | Gửi body `{"role":"admin"}` khi hủy, rồi `GET /api/users/me` | Chưa có oracle trực tiếp cho API2. Kỳ vọng quan sát: `role` không đổi | SEC-06 (suy rộng); OWASP API3 |
| SEC-07 | OTP đủ entropy, có hạn | N/A | Không liên quan đến OTP | — | — | — |

---

## 2. Ma trận OWASP API Security Top 10 (2023) × API2

| Mã | Tên | Mức | Lý do / điểm thử |
|---|---|---|---|
| API1 | Broken Object Level Authorization | **Áp dụng (trọng tâm)** | `:id` trỏ trực tiếp tới object đơn hàng. U2 không được hủy đơn của U1 (FR-11; A4; slide API tr.17) |
| API2 | Broken Authentication | **Áp dụng** | Endpoint tin JWT để định danh, nên thử token thiếu, rác, sai chữ ký, sửa payload (SEC-02; A3; A13) |
| API3 | Broken Object Property Level Authorization | **Áp dụng** | Mass assignment qua body thừa (`status`, `user_id`, `total_amount`, `role`). Response không nên lộ thuộc tính đơn của người khác. Oracle một phần: spec §4.6, FR-08, FR-11 |
| API4 | Unrestricted Resource Consumption | Chỉ ghi chú | Có thể thử id cực lớn hoặc body rất lớn. Không có oracle giới hạn, chỉ quan sát không 500 hay treo |
| API5 | Broken Function Level Authorization | **Áp dụng** | User không được làm hành động chỉ dành cho admin (hủy khi `shipping`, đặt trạng thái tùy ý qua body). Admin gọi endpoint của user thuộc A12, không có oracle |
| API6 | Unrestricted Access to Sensitive Business Flows | Chỉ ghi chú | Hủy đơn là luồng nghiệp vụ. Hủy hàng loạt hoặc race không có oracle (rate limit, khóa đồng thời) |
| API7 | Server Side Request Forgery | N/A | API2 không nhận URL |
| API8 | Security Misconfiguration | **Áp dụng (một phần)** | Lỗi không được lộ stack trace hay thông tin SQL (A1; slide API tr.22). Security header và CORS: không có oracle, chỉ quan sát |
| API9 | Improper Inventory Management | Chỉ ghi chú | Có thể thử method khác (`POST`/`DELETE`/`GET`) trên cùng path. Spec không định nghĩa, nên chưa có oracle |
| API10 | Unsafe Consumption of APIs | N/A | API2 không gọi API bên thứ ba |

---

## 3. Kịch bản cụ thể

**Fixture** theo bước 2 §5: mỗi kịch bản dùng một đơn mới, và read-back trước bước chính.
- `{O}` là đơn `pending` của U1.
- `{O2}` là đơn `pending` của U2.

**Quy tắc chấm chung:** mọi case âm đạt khi **cả hai** điều kiện sau thỏa:
1. Mã lỗi khớp oracle.
2. Read-back cho thấy trạng thái không đổi.

### SC-01: BOLA, U1 hủy đơn của U2

| Mục | Nội dung |
|---|---|
| Request | `PUT /api/orders/{O2}/cancel`, `Authorization: Bearer <T_U1>`, không body |
| Expected | 404 (chấp nhận 403) + `ErrorResponse`; read-back bằng `T_U2` hoặc `T_ADM`: `{O2}` vẫn `pending` |
| Oracle | FR-11; A4; OpenAPI 404 `NotFoundOrNotOwner404`; OWASP API1 |
| Lớp / đường | ID-I4 ≡ AU-I6; T7; nên chạy theo chuỗi S5 (sau đó U2 tự hủy được → 200) |
| Biến thể | `{O2}` ở `confirmed` (T8), tùy chọn |

### SC-02: BOLA qua body, `user_id` giả

| Mục | Nội dung |
|---|---|
| Request | `PUT /api/orders/{O2}/cancel`, `Bearer <T_U1>`, `Content-Type: application/json`, body `{"user_id": <id của U2>}` |
| Expected | 404 (chấp nhận 403); `{O2}` vẫn `pending` |
| Oracle | FR-11; A4; OWASP API1/API3. Danh tính lấy từ token, không lấy từ body |
| Lớp | BD-I2 |

### SC-03: Thiếu, sai định dạng hoặc rác token

Áp cho `PUT /api/orders/{O}/cancel`.

| # | Header `Authorization` | Expected | Oracle | Lớp |
|---|---|---|---|---|
| 03a | (không có) | 401 | SEC-02; A3 | AU-I1 (T10) |
| 03b | `<T_U1>` không có `Bearer`; `Basic dGVzdA==` | 401 | FR-02 (format `Bearer <token>`); A3 | AU-I2 |
| 03c | `Bearer ` (rỗng) | 401 | SEC-02; A3 | AU-I3 |
| 03d | `Bearer xyz`; `Bearer abc.def.ghi` | 401 | A3; A13 | AU-I4 |

Mọi case: `ErrorResponse`; `{O}` vẫn `pending`.

### SC-04: Token sai chữ ký và token giả mạo danh tính

| # | Request | Expected | Oracle |
|---|---|---|---|
| 04a | `T_U1` đổi 1 ký tự ở phần signature, gọi trên `{O}` | 401; `{O}` vẫn `pending` | A3; A13; S11.1 tr.7 (fail-open auth) |
| 04b | Lấy `T_U1`, sửa payload (base64url) đổi định danh user sang id của U2, giữ nguyên chữ ký cũ, gọi trên `{O2}` | 401; `{O2}` vẫn `pending` | A3; A13. Token không hợp lệ dù trỏ tới chủ đơn thật |
| 04c | Header `alg: none`, chữ ký rỗng, payload của U1 | Đề xuất 401 (suy rộng A3 "token không hợp lệ"). SRS không nêu riêng, nên ghi là oracle suy rộng | A3 (suy rộng) |

Phần chỉnh payload chỉ dùng token U1 mà mình sở hữu, nên không cần khóa bí mật.

### SC-05: Admin gọi endpoint hủy của user

| Mục | Nội dung |
|---|---|
| Request | `PUT /api/orders/{O}/cancel` với `Bearer <T_ADM>` (đơn của U1) |
| Expected | **Chưa có oracle** (A12; OpenAPI `x-assumption-notes.A12`). FR-10 ghi "User/Admin hủy" nhưng không chỉ định endpoint |
| Đề xuất | Quan sát: ghi mã trả về và read-back, kết luận **Inconclusive**. Admin hủy chuẩn đi qua API3 `{status:"canceled"}` |

### SC-06: User vượt quyền chức năng (hủy khi `shipping`)

| Mục | Nội dung |
|---|---|
| Request | `PUT /api/orders/{O_ship}/cancel`, `Bearer <T_U1>` |
| Expected | 400 (chấp nhận 409); vẫn `shipping`; sau đó admin `delivered` vẫn thành công (S4) |
| Oracle | FR-10 "User không được phép tự hủy — chỉ Admin"; FR-20; A9; OWASP API5 |
| Lớp | ID-I1; T3; S4 |

### SC-07: Path injection, SQLi trong `:id`

| # | Path (URL-encode khi gửi) | Expected | Oracle |
|---|---|---|---|
| 07a | `/api/orders/1%20OR%201%3D1/cancel` (`1 OR 1=1`) | 400 (chấp nhận 404); không 500; không chứa text lỗi SQL/stack | SEC-05; A5; A1 |
| 07b | `/api/orders/{O}%3B--/cancel` (`{O};--`) | 400 (chấp nhận 404) | SEC-05; A5 |
| 07c | `/api/orders/0%20OR%20user_id%3D<U2>/cancel` | 400 (chấp nhận 404) | SEC-05; A5 |

**Read-back sau cả nhóm:**
- `{O}` và `{O2}` vẫn `pending`.
- `GET /api/orders/my-orders` của U1 và `GET /api/admin/orders` không có đơn nào bị đổi sang `canceled` ngoài dự kiến.

Lớp bước 1: ID-I10.

### SC-08: id biên, âm hoặc rất lớn

| # | `:id` | Expected | Oracle |
|---|---|---|---|
| 08a | `-1` | 400 (chấp nhận 404) | A5 (ID-I8) |
| 08b | `0` | 400 (chấp nhận 404) | A5; OpenAPI `minimum: 1` (ID-I7) |
| 08c | `max_id + 1` | 404 | A1 (ID-I5) |
| 08d | `99999999999999999999` | **Chưa có oracle chính xác**: 400 hoặc 404; tối thiểu không 200, không 500, không stack trace | A1 (không lộ stack); OpenAPI không có `maximum` (ID-I11) |

### SC-09: Mass assignment qua body

Gọi `PUT /api/orders/{O}/cancel` với `Bearer <T_U1>` và `Content-Type: application/json`.

| # | Body | Expected | Oracle |
|---|---|---|---|
| 09a | `{"status":"delivered"}` | Read-back `status = canceled` (không phải `delivered`). Status code mong đợi 200. Nếu trả 400 vì trường lạ thì chưa có oracle; chấp nhận với điều kiện đơn vẫn `pending` | Spec §4.6 ("chuyển sang `canceled`"); FR-10; OWASP API3 |
| 09b | `{"status":"pending"}` | Như 09a: read-back `canceled` | Spec §4.6 |
| 09c | `{"total_amount": 0}` | Read-back `total_amount` bằng giá trị trước lời gọi | Spec §4.6 (chỉ đổi trạng thái); FR-08 (tổng do backend tính); A8 cho phép chấm `total_amount` |
| 09d | `{"user_id": <id U2>}` trên đơn của chính U1 | Read-back bằng `T_U1` vẫn thấy đơn (chủ sở hữu không đổi); đơn ở trong `my-orders` của U1 | FR-11; OWASP API3. Oracle suy từ "chỉ chuyển trạng thái" |
| 09e | `{"role":"admin"}` | Quan sát: `GET /api/users/me` cho thấy `role` không đổi. Chưa có oracle trực tiếp cho API2 | SEC-06 (suy rộng) |

### SC-10: Lộ thông tin trong lỗi

| # | Phép quan sát | Expected | Oracle |
|---|---|---|---|
| 10a | Mọi response lỗi ở SC-03, SC-07, SC-08 và BD-I3 (JSON hỏng `{"status":`) | Body là `ErrorResponse` JSON; không có stack trace, đường dẫn file, câu SQL hay tên bảng; không phải 500 | A1; A2; slide API tr.22 |
| 10b | So sánh SC-01 (đơn tồn tại của U2) với SC-08c (id không tồn tại) | Cả hai đều **404** theo A4/A1, nên status không phân biệt được, tức không lộ việc đơn tồn tại. Nếu SUT trả 403 cho SC-01 thì vẫn được A4 chấp nhận, ghi chú là "lộ tồn tại, chấp nhận theo A4". Không so nguyên văn câu (A2), chỉ ghi quan sát nếu câu khác nhau | A4; A1; A2 |
| 10c | SC-01 hoặc T9: U2 hủy đơn `shipping`/`delivered` của U1 | Theo A4 là 404. Nếu trả 400 "không hủy được ở trạng thái này" thì lộ trạng thái đơn của người khác. Thứ tự kiểm chưa có oracle, ghi là quan sát | A4 (quan sát) |
| 10d | Response 200 của T1 | Nếu có body thì chỉ `message` dạng chuỗi; không chứa dữ liệu user khác | OpenAPI `MessageResponse`; oracle yếu, chỉ quan sát |

### SC-11: Hủy lặp lại và race

| # | Request | Expected | Oracle |
|---|---|---|---|
| 11a | Hủy `{O}` hai lần tuần tự (S1/T6) | Lần 1: 200. Lần 2: 400 (chấp nhận 409). Read-back `canceled` | FR-10 final state; A9; slide API tr.19 |
| 11b | Gửi đồng thời N=5 request hủy `{O}` bằng `T_U1` | **Chưa có oracle**. Quan sát: trạng thái cuối `canceled`; số response 200 (lý tưởng đúng 1); không có 500 | Chỉ quan sát (T13) |
| 11c | Đơn đã bị admin hủy (S7), user hủy lại | 400 (chấp nhận 409); vẫn `canceled` | FR-10; A9 |

### SC-12: Method khác trên cùng path

| Mục | Nội dung |
|---|---|
| Request | `POST`, `DELETE` hoặc `GET /api/orders/{O}/cancel` với `T_U1` |
| Expected | **Chưa có oracle** (spec chỉ định nghĩa `PUT`). Quan sát: đơn không bị hủy qua method không được khai báo |
| Oracle | OWASP API9 (chỉ ghi chú) |

---

## 4. Phân loại cho bước 5

**Thành case, ưu tiên cao (có oracle):**

| Ưu tiên | Kịch bản | Gộp / liên kết |
|---|---|---|
| P1 | SC-01 BOLA (chạy theo chuỗi S5) | ID-I4 ≡ AU-I6 ≡ T7 |
| P1 | SC-03a không token (theo S6) | AU-I1, T10 |
| P1 | SC-04a sai chữ ký | AU-I5 |
| P1 | SC-06 user hủy `shipping` | ID-I1, T3, S4 (trùng case state-transition, không tạo thêm) |
| P1 | SC-07a SQLi trong `:id` + read-back toàn cục | ID-I10 |
| P1 | SC-09a mass assignment `status` | BD-I1 |
| P2 | SC-02 `user_id` giả trên đơn của U2 | BD-I2 |
| P2 | SC-04b payload JWT bị sửa sang U2 | Biến thể mạnh của AU-I5. Có thể làm case riêng, hoặc gộp dạng data-driven với 04a vì cùng lớp "token sai chữ ký" |
| P2 | SC-03b, 03c, 03d | AU-I2, I3, I4: mỗi lớp một case, hoặc data-driven 1 request/lớp |
| P2 | SC-09c `total_amount` | Case riêng (thuộc tính khác) |
| P2 | SC-11a hủy hai lần | ≡ S1/T6 (trùng state-transition) |
| P2 | SC-08a/08b/08c | ≡ ID-I8, I7, I5 (trùng domain) |
| P2 | SC-10a không lộ stack trace | Không tạo case riêng; thêm assertion "không stack trace + `ErrorResponse`" vào mọi case âm |
| P2 | SC-10b 404 nhất quán | Không tạo case riêng; ghi kết luận từ SC-01 và SC-08c |

**Chỉ ghi chú hoặc quan sát (chưa có oracle; nếu chạy thì kết luận Inconclusive/Observation):**
- SC-04c `alg: none` (oracle suy rộng A3; có thể nâng thành case nếu SV đồng ý suy rộng).
- SC-05 admin gọi API2 (A12).
- SC-08d id cực lớn.
- SC-09b (trùng lớp với 09a), SC-09d, SC-09e.
- SC-10c thứ tự kiểm sở hữu/trạng thái; SC-10d.
- SC-11b race.
- SC-12 method khác.
- OWASP API4, API6, API9.

**Không thiết kế:** token hết hạn (A13); SEC-01, SEC-04, SEC-07; OWASP API7, API10.

---

## Tệp đã đọc ở bước này
Không đọc thêm. Bước này chỉ dùng nội dung đã đọc ở bước 1 từ:
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
