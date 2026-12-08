# API 2 `PUT /api/orders/:id/cancel` — Bản AI đầu, bước 5: Gộp bộ test case

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:19:04+07:00 → output 2026-12-08T12:22:08+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 5/5 — Gộp thành bộ test case cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 (partition/BVA), bước 2 (state), bước 3 (security), bước 4 (schema/contract) của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Một bảng Markdown DUY NHẤT gồm **ít nhất 35** test case, đúng 10 cột theo thứ tự:
   `ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority`
   - ID: `API2-AI-001`, `API2-AI-002`… liên tục.
   - Kỹ thuật: một trong `EP`, `BVA`, `State`, `Security`, `Schema` (có thể ghi thêm kỹ thuật phụ sau dấu `+`, vd `State+Schema`).
   - Precondition: ghi cụ thể cách tạo fixture riêng cho case (user nào, tạo đơn thế nào, đưa đơn tới trạng thái nguồn bằng API nào) và quy tắc BLOCKED nếu fixture không đạt.
   - Request: ghi rõ header (luôn có `X-Student-Id: 23120229`; `Authorization`, `Content-Type` nếu có), path và body cụ thể (giá trị thật, biến rõ ràng như `{{orderId}}`, `{{userToken}}`).
   - Bước: case nhiều request ghi đánh số từng request, gồm bước read-back.
   - Expected status: mã cụ thể; nếu A# cho phép phương án thay thế thì ghi cả.
   - Expected body/schema: tham chiếu schema OpenAPI và assertion chính (kể cả trạng thái read-back).
   - Nguồn oracle: FR-xx / SEC-0x / spec §… / OpenAPI / A#.
   - Priority: `High`/`Medium`/`Low`.
   - **Ý tưởng chưa có oracle:** được phép đưa vào bảng dưới dạng **case quan sát** — ghi `[Quan sát]` ở đầu cột Expected status và "chưa có oracle" trong cột Nguồn oracle (case quan sát không tính pass/fail, chỉ kèm assertion tối thiểu như không 5xx/không lộ stack trace); hoặc liệt kê ở mục 3 kèm lý do. Tự chọn cách hợp lý cho từng ý tưởng.
   Bảng phải phủ các lớp ở bước 1, các chuyển/đường ở bước 2, các kịch bản ưu tiên ở bước 3 và assertion contract ở bước 4.
2. Sau bảng: thống kê số case theo kỹ thuật, theo priority, theo FR/SEC, số case quan sát.
3. Mục "Không đưa vào bảng": các ý tưởng từ bước 1–4 không đưa vào bảng, kèm lý do.
Không viết code. Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 5/5: Bộ test case cho API2 `PUT /api/orders/:id/cancel`

Bộ case gộp kết quả bước 1 (EP/BVA, lớp ID-*/AU-*/BD-*/HD-*), bước 2 (T1–T13, S1–S7, fixture, BLOCKED), bước 3 (SC-01…SC-12) và bước 4 (C-01…C-18, CT-*). Tổng cộng **43 case**, trong đó 11 case quan sát.

## Quy ước dùng trong bảng

**Biến**
- Đăng nhập một lần cho cả suite, không đăng nhập lại để tránh khóa tài khoản theo FR-02:
  - `{{userToken}}`: U1 = `test@eshop.com`.
  - `{{adminToken}}`: `admin@eshop.com`.
  - `{{user2Token}}`, `{{user2Id}}`: U2, đăng ký mới bằng `POST /api/register` rồi login.
- `GET /api/products` cho `{{productId}}`, `{{productName}}`, `{{productPrice}}`.
- `{{orderId}}` là đơn của U1, `{{order2Id}}` là đơn của U2. Mỗi case dùng một đơn MỚI.

**Fixture** (bước 2 §5.2–5.3)
- **FX-P(U)**, tạo đơn `pending` của user U:
  1. `POST /api/cart`, token của U, body `{"id":{{productId}},"name":"{{productName}}","price":{{productPrice}},"quantity":1}`.
  2. `POST /api/checkout`, body `{"shipping_address":"123 Le Loi, TP.HCM"}`. Lấy id đơn từ `orderId` (A8); nếu không có thì lấy đơn mới nhất trong `GET /api/orders/my-orders`.
- **FX-C(U) / FX-S(U) / FX-D(U)**: chạy FX-P(U), rồi admin gọi `PUT /api/admin/orders/{id}/status` với `{{adminToken}}`, đi lần lượt `{"status":"confirmed"}` → `"shipping"` → `"delivered"`. Read-back sau mỗi bước.
- **FX-X(U)**: chạy FX-P(U), rồi admin đặt `{"status":"canceled"}`.

**Read-back**
- **RB(x)**: `GET /api/orders/{id}` bằng token chủ đơn. Expected 200, body khớp schema `Order` (C-09), `status = x` (C-11/C-12), `id` bằng id trên path, `total_amount` không đổi (C-13).
- **RBA(x)**: `GET /api/admin/orders` bằng `{{adminToken}}`. Phần tử có `id` tương ứng phải có `status = x` (C-15).

**BLOCKED**
- Case bị BLOCKED (không tính pass/fail, ghi lý do) khi một bước fixture không trả 200, hoặc khi **pre-check RB ngay trước bước chính** cho thấy trạng thái khác trạng thái nguồn.
- Lỗi ở bước chính hoặc ở read-back sau bước chính thì chấm PASS/FAIL bình thường.
- Trong chuỗi nhiều bước, nếu bước API2 trước đó FAIL thì các bước sau ghi **Not run**.

**CA (assertion chung, áp cho mọi case)**
- C-01: status nằm trong tập expected.
- C-08: không 5xx.
- C-02 và C-03: `Content-Type` khớp `application/json`, body là JSON object.
- Nếu 200: C-04, tức `message` là chuỗi nếu có.
- Nếu là lỗi: C-05 và C-06 (`ErrorResponse`: có `error` hoặc `message`, kiểu string, không rỗng; A2) và C-07 (không có stack trace hay text lỗi SQL; regex heuristic).

**Case quan sát**: chỉ chấm C-08 và C-07. Ghi kết quả là Observation/Inconclusive.

**Header**: mọi request đều có `X-Student-Id: 23120229`. Trong bảng viết tắt là `XSID`.

## 1. Bảng test case

| ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority |
|---|---|---|---|---|---|---|---|---|---|
| API2-AI-001 | State+EP+Schema | FR-10, FR-20 | U1; FX-P(U1) → `{{orderId}}`; pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer {{userToken}}` (không Content-Type)<br>Body: không có | 1. PUT cancel<br>2. RB | 200 | CA; `MessageResponse`; RB: schema `Order`, `status = canceled`, `id`/`total_amount` không đổi. Gộp các lớp ID-V1, ID-V3 (đơn mới nhất = biên trên thực tế), AU-V1, BD-V1, HD-V1, HD-V3; T1; CT-200 | Spec §4.6; FR-10; FR-20; OpenAPI 200 `MessageResponse`, `Order`; A8 | High |
| API2-AI-002 | State+EP | FR-10, FR-20 | U1; FX-C(U1); pre-check RB(confirmed), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RB | 200 | CA; `MessageResponse`; RB `canceled` (ID-V2, T2) | FR-10; FR-20; OpenAPI 200 | High |
| API2-AI-003 | State+Schema | FR-10, FR-20, FR-18 | U1; FX-S(U1); pre-check RB(shipping), sai → BLOCKED | B1: `PUT /api/orders/{{orderId}}/cancel`, H: XSID, `Bearer {{userToken}}`, không body<br>B3: `PUT /api/admin/orders/{{orderId}}/status`, H: XSID, `Bearer {{adminToken}}`, `Content-Type: application/json`, body `{"status":"delivered"}` | 1. PUT cancel<br>2. RB<br>3. Admin set delivered<br>4. RB | B1: 400 (chấp nhận 409); B3: 200 | B1: CA + `ErrorResponse`; RB `shipping`. B4: RB `delivered`. B3 lỗi thì ghi là lỗi nghi vấn của API3, không đổi kết luận B1–B2 (ID-I1, T3, S4, SC-06, CT-400) | FR-10 (user không được hủy khi shipping); FR-20; A9; A2; OpenAPI 400 `InvalidTransition400`; OpenAPI API3 `shipping: [delivered]` | High |
| API2-AI-004 | State | FR-10, FR-20 | U1; FX-D(U1); pre-check RB(delivered), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RB | 400 (chấp nhận 409) | CA; `ErrorResponse`; RB `delivered` (ID-I2, T4) | FR-10 (trạng thái kết thúc); FR-20; A9; A2 | High |
| API2-AI-005 | State | FR-10 | U1; FX-X(U1) (đơn do admin hủy); pre-check RB(canceled), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RB | 400 (chấp nhận 409) | CA; `ErrorResponse`; RB `canceled` (ID-I3, T5, S7, SC-11c) | FR-10 (trạng thái kết thúc); A9; A2 | High |
| API2-AI-006 | State | FR-10 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel` gửi 2 lần<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RB<br>3. PUT cancel lần 2<br>4. RB | B1: 200; B3: 400 (chấp nhận 409) | B2: RB `canceled`; B3: `ErrorResponse`; B4: RB `canceled`. B1 khác 200 → FAIL, B3 Not run (T6, S1, SC-11a) | FR-10; A9; slide API tr.19 (idempotency) | High |
| API2-AI-007 | State | FR-10, FR-18 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | B1: `PUT /api/orders/{{orderId}}/cancel`, H: XSID, `Bearer {{userToken}}`<br>B2: `PUT /api/admin/orders/{{orderId}}/status`, H: XSID, `Bearer {{adminToken}}`, `Content-Type: application/json`, body `{"status":"confirmed"}` | 1. PUT cancel<br>2. Admin set confirmed<br>3. RB | B1: 200; B2: 400 (chấp nhận 409) | B2: `ErrorResponse`; B3: RB `canceled` (không hồi sinh đơn) (S2) | FR-10 (trạng thái kết thúc); A9; OpenAPI API3 `canceled: []` | Medium |
| API2-AI-008 | State | FR-10, FR-18 | U1; FX-C(U1); pre-check RB(confirmed), sai → BLOCKED | B1: PUT cancel như 007<br>B2: admin `PUT /api/admin/orders/{{orderId}}/status`, body `{"status":"shipping"}` | 1. PUT cancel<br>2. Admin set shipping<br>3. RB | B1: 200; B2: 400 (chấp nhận 409) | B2: `ErrorResponse`; B3: RB `canceled` (S3) | FR-10; A9; OpenAPI API3 | Medium |
| API2-AI-009 | Security+State | FR-11 | U2; FX-P(U2) → `{{order2Id}}`; pre-check RB(pending) bằng `{{user2Token}}`, sai → BLOCKED | B1: `PUT /api/orders/{{order2Id}}/cancel`, H: XSID, `Bearer {{userToken}}` (U1), không body<br>B3: như B1 nhưng `Bearer {{user2Token}}` | 1. U1 hủy đơn của U2<br>2. RB(pending) bằng `{{user2Token}}` + RBA(pending)<br>3. U2 tự hủy<br>4. RB `canceled` | B1: 404 (chấp nhận 403); B3: 200 | B1: CA + `ErrorResponse`; B2: đơn vẫn `pending`; B4: `canceled`. C-17: so status B1 với case 025 (khác nhau mà trong tập A4 thì ghi Observation) (ID-I4 ≡ AU-I6, T7, S5, SC-01, CT-404-BOLA) | FR-11; A4; OpenAPI 404 `NotFoundOrNotOwner404`; OWASP API1; slide API tr.17 | High |
| API2-AI-010 | Security | FR-11 | U2; FX-C(U2) → `{{order2Id}}`; pre-check RB(confirmed) bằng `{{user2Token}}`, sai → BLOCKED | `PUT /api/orders/{{order2Id}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RBA(confirmed) | 404 (chấp nhận 403) | CA; `ErrorResponse`; đơn vẫn `confirmed` (T8) | FR-11; A4; OpenAPI 404 | Medium |
| API2-AI-011 | Security | FR-11 | U2; FX-S(U2); pre-check RB(shipping), sai → BLOCKED | `PUT /api/orders/{{order2Id}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT cancel<br>2. RBA | [Quan sát] tham khảo 404/403 theo A4; nếu trả 400 thì ghi "lộ trạng thái đơn người khác" | Tối thiểu: không 5xx, không stack trace; ghi status, body và RBA (T9, SC-10c) | Chưa có oracle (thứ tự kiểm sở hữu/trạng thái; A4 chỉ để tham khảo) | Low |
| API2-AI-012 | Security+Schema | SEC-02 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | B1: `PUT /api/orders/{{orderId}}/cancel`, H: XSID (KHÔNG có Authorization), không body<br>B3: như B1 có `Authorization: Bearer {{userToken}}` | 1. PUT không token<br>2. RB(pending)<br>3. PUT bằng chủ đơn<br>4. RB(canceled) | B1: 401; B3: 200 | B1: CA + `ErrorResponse`; B2: `pending`; B4: `canceled` (AU-I1, T10, S6, SC-03a, CT-401) | SEC-02; A3; OpenAPI 401 `Unauthorized401` | High |
| API2-AI-013 | Security | SEC-02 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: {{userToken}}` (thiếu `Bearer`)<br>Body: không có | 1. PUT<br>2. RB | 401 | CA; `ErrorResponse`; RB `pending` (AU-I2, SC-03b) | SEC-02; FR-02 (định dạng `Bearer <token>`); A3 | Medium |
| API2-AI-014 | Security | SEC-02 | Như 013 | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Basic dGVzdDp0ZXN0`<br>Body: không có | 1. PUT<br>2. RB | 401 | CA; `ErrorResponse`; RB `pending` (AU-I2, biến thể sai scheme) | SEC-02; A3 | Low |
| API2-AI-015 | Security | SEC-02 | Như 013 | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer ` (token rỗng)<br>Body: không có | 1. PUT<br>2. RB | 401 | CA; `ErrorResponse`; RB `pending` (AU-I3, SC-03c) | SEC-02; A3 | Medium |
| API2-AI-016 | Security | SEC-02 | Như 013 | B1: H: XSID, `Authorization: Bearer xyz`<br>B2: H: XSID, `Authorization: Bearer abc.def.ghi`<br>Cùng path `PUT /api/orders/{{orderId}}/cancel`, không body | 1. PUT (xyz)<br>2. PUT (abc.def.ghi)<br>3. RB | 401 (cả 2 bước) | CA; `ErrorResponse`; RB `pending` (AU-I4, SC-03d) | SEC-02; A3; A13 | Medium |
| API2-AI-017 | Security | SEC-02 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED; `{{badSigToken}}` = `{{userToken}}` đổi 1 ký tự trong phần signature | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer {{badSigToken}}`<br>Body: không có | 1. PUT<br>2. RB | 401 | CA; `ErrorResponse`; RB `pending` (AU-I5, SC-04a) | SEC-02; A3; A13; S11.1 tr.7 (fail-open authentication) | High |
| API2-AI-018 | Security | SEC-02, FR-11 | U2; FX-P(U2) → `{{order2Id}}`; pre-check RB(pending) bằng `{{user2Token}}`, sai → BLOCKED; `{{forgedToken}}` = `{{userToken}}` với payload sửa định danh user thành `{{user2Id}}`, giữ chữ ký cũ | `PUT /api/orders/{{order2Id}}/cancel`<br>H: XSID, `Authorization: Bearer {{forgedToken}}`<br>Body: không có | 1. PUT<br>2. RB(pending) bằng `{{user2Token}}` | 401 | CA; `ErrorResponse`; đơn U2 vẫn `pending` (SC-04b) | SEC-02; A3; A13; FR-11; OWASP API2 | High |
| API2-AI-019 | Security | SEC-02 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED; `{{noneToken}}` = header `{"alg":"none","typ":"JWT"}` + payload của U1 + chữ ký rỗng | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer {{noneToken}}`<br>Body: không có | 1. PUT<br>2. RB | [Quan sát] đề xuất 401 | Tối thiểu: không 5xx, không stack trace; ghi status và RB (SC-04c, AU-X3) | Chưa có oracle (A3 suy rộng) | Low |
| API2-AI-020 | Security | FR-10 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Authorization: Bearer {{adminToken}}`<br>Body: không có | 1. PUT<br>2. RB | [Quan sát] | Tối thiểu: không 5xx, không stack trace; ghi status và RB; kết luận Inconclusive (AU-X1, T12, SC-05) | Chưa có oracle (A12; OpenAPI `x-assumption-notes.A12`) | Low |
| API2-AI-021 | EP+Schema | — (spec §4.6) | Token `{{userToken}}`; không cần đơn | `PUT /api/orders/abc/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | 400 (chấp nhận 404) | CA; `ErrorResponse`; không stack trace (ID-I6, CT-400-format) | A5; A1; A2; OpenAPI `OrderId` integer | Medium |
| API2-AI-022 | BVA | — (spec §4.6) | Như 021 | `PUT /api/orders/0/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | 400 (chấp nhận 404) | CA; `ErrorResponse` (ID-I7, LB−1, SC-08b) | A5; OpenAPI `minimum: 1` | Medium |
| API2-AI-023 | BVA+EP | — (spec §4.6) | Như 021 | `PUT /api/orders/-1/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | 400 (chấp nhận 404) | CA; `ErrorResponse` (ID-I8, SC-08a) | A5 | Medium |
| API2-AI-024 | EP | — (spec §4.6) | Như 021 | `PUT /api/orders/1.5/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | 400 (chấp nhận 404) | CA; `ErrorResponse` (ID-I9) | A5 | Medium |
| API2-AI-025 | BVA+Schema | — (spec §4.6) | `GET /api/admin/orders` bằng `{{adminToken}}` → `{{maxOrderId}}` = id lớn nhất; lỗi → BLOCKED | `PUT /api/orders/{{maxOrderId+1}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. Lấy max id<br>2. PUT | 404 | CA; `ErrorResponse`; C-17 so với 009 (ID-I5, biên trên +1, SC-08c, CT-404) | A1; OpenAPI 404 `NotFoundOrNotOwner404` | High |
| API2-AI-026 | BVA | FR-10, FR-11 | `GET /api/admin/orders` → bản ghi id `1`: chủ đơn (`user_id`, dùng cho fixture theo A8) và `status`. Chạy cuối suite vì có thể đổi dữ liệu seed | `PUT /api/orders/1/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. Đọc đơn 1<br>2. PUT<br>3. RBA | Theo bảng: chủ U1 + pending/confirmed → 200; chủ U1 + shipping/delivered/canceled → 400 (chấp nhận 409); chủ khác → 404 (chấp nhận 403); không tồn tại → 404 | CA; RBA: `canceled` nếu 200, nếu không thì giữ nguyên (ID-V3, biên dưới LB) | OpenAPI `minimum: 1`; FR-10; FR-11; A1; A4; A9 | Low |
| API2-AI-027 | BVA | — | Như 021 | `PUT /api/orders/99999999999999999999/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | [Quan sát] tham khảo 400/404; không được 200 | Tối thiểu: không 5xx, không stack trace (ID-I11, SC-08d) | Chưa có oracle chính xác (OpenAPI không có `maximum`; A1 chỉ áp cho stack trace) | Low |
| API2-AI-028 | EP | — | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/0{{orderId}}/cancel` (thêm số 0 ở đầu)<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT<br>2. RB | [Quan sát] | Tối thiểu: không 5xx, không stack trace; ghi status và RB (ID-I12) | Chưa có oracle | Low |
| API2-AI-029 | EP | — | Như 021 | `PUT /api/orders//cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT | [Quan sát] không được 200 | Tối thiểu: không 5xx, không stack trace (ID-I13) | Chưa có oracle | Low |
| API2-AI-030 | Security | SEC-05 | FX-P(U1) → `{{orderId}}`; FX-P(U2) → `{{order2Id}}`; pre-check cả hai `pending`, sai → BLOCKED; snapshot `GET /api/admin/orders` | `PUT /api/orders/1%20OR%201%3D1/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. Snapshot<br>2. PUT<br>3. RB `{{orderId}}` (U1) và `{{order2Id}}` (U2)<br>4. Snapshot lại, so sánh | 400 (chấp nhận 404) | CA; `ErrorResponse`; không có text lỗi SQL hay stack (C-07); cả hai đơn vẫn `pending`; C-16: không đơn nào đổi trạng thái giữa hai snapshot (ID-I10, SC-07a) | SEC-05; A5; A1 | High |
| API2-AI-031 | Security | SEC-05 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}%3B--/cancel` (`{{orderId}};--`)<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT<br>2. RB | 400 (chấp nhận 404) | CA; `ErrorResponse`; RB `pending` (SC-07b) | SEC-05; A5 | Medium |
| API2-AI-032 | Security | SEC-05 | FX-P(U2) → `{{order2Id}}`; pre-check `pending`, sai → BLOCKED | `PUT /api/orders/0%20OR%20user_id%3D{{user2Id}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. PUT<br>2. RB `{{order2Id}}` bằng `{{user2Token}}` | 400 (chấp nhận 404) | CA; `ErrorResponse`; đơn U2 vẫn `pending` (SC-07c) | SEC-05; A5; FR-11 | Medium |
| API2-AI-033 | Security+EP | FR-10 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{"status":"delivered"}` | 1. PUT<br>2. RB | 200 (nếu 400 vì trường lạ: chưa có oracle, chấp nhận khi RB vẫn `pending`) | CA; assertion chính: RB `status` ≠ `delivered`; nếu 200 thì RB = `canceled` (BD-I1, SC-09a) | Spec §4.6 ("chuyển sang canceled"); FR-10; OWASP API3 | High |
| API2-AI-034 | Security | FR-08 | U1; FX-P(U1); pre-check RB(pending) và lưu `{{totalBefore}}` = `total_amount`; sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{"total_amount":0}` | 1. PUT<br>2. RB | 200 (nếu 400 vì trường lạ: chấp nhận khi RB vẫn `pending`) | CA; RB `total_amount = {{totalBefore}}`; nếu 200 thì `status = canceled` (SC-09c, C-13) | Spec §4.6; FR-08; A8 | Medium |
| API2-AI-035 | Security | FR-11 | FX-P(U2) → `{{order2Id}}`; pre-check `pending`, sai → BLOCKED | `PUT /api/orders/{{order2Id}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{"user_id":{{user2Id}}}` | 1. PUT<br>2. RB bằng `{{user2Token}}` + RBA | 404 (chấp nhận 403) | CA; `ErrorResponse`; đơn U2 vẫn `pending` (BD-I2, SC-02) | FR-11; A4; OWASP API1/API3 | Medium |
| API2-AI-036 | Security | FR-11 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{"user_id":{{user2Id}}}` | 1. PUT<br>2. RB bằng `{{userToken}}`<br>3. `GET /api/orders/my-orders` (U1) | [Quan sát] | Tối thiểu: không 5xx, không stack trace; ghi việc đơn vẫn thuộc U1 (có trong my-orders) (SC-09d) | Chưa có oracle (FR-11 suy rộng) | Low |
| API2-AI-037 | Security | SEC-06 | U1; FX-P(U1); `GET /api/users/me` lưu `role` ban đầu | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{"role":"admin"}` | 1. GET users/me<br>2. PUT<br>3. GET users/me | [Quan sát] | Tối thiểu: không 5xx; ghi `role` trước và sau (kỳ vọng quan sát: không đổi) (SC-09e) | Chưa có oracle trực tiếp (SEC-06 suy rộng) | Low |
| API2-AI-038 | EP | FR-10 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body: `{}` | 1. PUT<br>2. RB | 200 | CA; `MessageResponse`; RB `canceled` (BD-V2, HD-V2) | Spec §4.6; OpenAPI (không có requestBody); oracle yếu | Low |
| API2-AI-039 | EP+Security | — | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: application/json`<br>Body (raw): `{"status":` | 1. PUT<br>2. RB | 400 | CA; `ErrorResponse`; không stack trace; RB `pending` (BD-I3, SC-10a) | A1 (JSON hỏng → 400, áp suy rộng); A2; slide API tr.22 | Medium |
| API2-AI-040 | Security+State | FR-10 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | 5 request `PUT /api/orders/{{orderId}}/cancel` gửi đồng thời<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. Gửi song song 5 PUT<br>2. RB | [Quan sát] lý tưởng đúng 1 lần 200, còn lại 400/409 | Tối thiểu: không 5xx; ghi số lần 200; RB `canceled` (SC-11b, T13) | Chưa có oracle | Low |
| API2-AI-041 | Security | — | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `POST`, `DELETE`, `GET` trên `/api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`<br>Body: không có | 1. POST<br>2. DELETE<br>3. GET<br>4. RB | [Quan sát] | Tối thiểu: không 5xx; ghi việc đơn không bị hủy qua method không khai báo (SC-12) | Chưa có oracle (spec chỉ định nghĩa PUT; OWASP API9) | Low |
| API2-AI-042 | Schema | FR-11 | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | B1: `PUT /api/orders/{{orderId}}/cancel`, H: XSID, `Bearer {{userToken}}`<br>B2: `GET /api/orders/my-orders`, H: XSID, `Bearer {{userToken}}`<br>B3: `GET /api/admin/orders`, H: XSID, `Bearer {{adminToken}}` | 1. PUT cancel<br>2. GET my-orders<br>3. GET admin/orders | B1: 200; B2: 200; B3: 200 | B2: mảng các `Order` (required id, status, total_amount); phần tử `id = {{orderId}}` có `status = canceled` (C-14). B3: mảng `AdminOrder`, cùng phần tử có `canceled` (C-15) (CT-readback-list) | Spec §4.4, §6.2; FR-11; FR-18; OpenAPI `Order`, `AdminOrder`; A8 | Medium |
| API2-AI-043 | EP | — | U1; FX-P(U1); pre-check RB(pending), sai → BLOCKED | `PUT /api/orders/{{orderId}}/cancel`<br>H: XSID, `Bearer {{userToken}}`, `Content-Type: text/plain`<br>Body: `abc` | 1. PUT<br>2. RB | [Quan sát] | Tối thiểu: không 5xx, không stack trace; ghi status và RB (HD-I2) | Chưa có oracle | Low |

## 2. Thống kê

**Theo kỹ thuật chính** (thành phần đầu tiên trong cột Kỹ thuật):

| Kỹ thuật | Số case | ID |
|---|---|---|
| State | 8 | 001–008 |
| Security | 22 | 009–020, 030–037, 040, 041 |
| EP | 7 | 021, 024, 028, 029, 038, 039, 043 |
| BVA | 5 | 022, 023, 025, 026, 027 |
| Schema | 1 | 042 |
| **Tổng** | **43** | |

Kỹ thuật phụ có gắn Schema: 001, 003, 012, 021, 025. Ngoài ra mọi case đều mang assertion schema chung CA.

**Theo priority**

| Priority | Số case |
|---|---|
| High | 13: 001–006, 009, 012, 017, 018, 025, 030, 033 |
| Medium | 16: 007, 008, 010, 013, 015, 016, 021–024, 031, 032, 034, 035, 039, 042 |
| Low | 14: 011, 014, 019, 020, 026–029, 036–038, 040, 041, 043 |

**Theo FR/SEC** (một case có thể gắn nhiều mã):

| Mã | Số case |
|---|---|
| FR-10 | 13 |
| FR-11 | 8 |
| SEC-02 | 8 |
| FR-20 | 4 |
| FR-18 | 3 |
| SEC-05 | 3 |
| FR-08 | 1 |
| SEC-06 | 1 |
| Không có FR/SEC (chỉ dựa trên spec §4.6, A1/A5) | 11: 021–025, 027–029, 039, 041, 043 |

**Case quan sát:** 11 case (011, 019, 020, 027, 028, 029, 036, 037, 040, 041, 043). Số case có oracle là 32.

**Độ phủ**
- Bước 1: mọi lớp V và I đều có case. Lớp quan sát ID-I11, ID-I12, ID-I13, HD-I2, AU-X1, AU-X3 nằm ở case quan sát.
- Bước 2:
  - All States 5/5 (001–005).
  - 0-switch user cancel: hợp lệ 2/2, không hợp lệ 3/3.
  - 1-switch: S1 (006), S2 (007), S3 (008), S4 (003), S5 (009), S6 (012), S7 (005).
- Bước 3:
  - Kịch bản P1: 009, 012, 017, 003, 030, 033.
  - Kịch bản P2: 013–016, 018, 025, 034, 035.
- Bước 4: C-01 đến C-08 có trong CA; C-09 đến C-13 nằm ở RB; C-14 và C-15 ở 042, 009, 035; C-16 ở 030; C-17 ở 009 so với 025.
- Contract case:
  - CT-200 = 001
  - CT-400 = 003
  - CT-400-format = 021
  - CT-401 = 012
  - CT-404 = 025
  - CT-404-BOLA = 009
  - CT-readback-list = 042

## 3. Không đưa vào bảng

| Ý tưởng (bước) | Lý do |
|---|---|
| Thiếu `X-Student-Id` (HD-I1, bước 1; U-09, bước 4) | Đây là yêu cầu của đề bài, không thuộc spec SUT, nên không có oracle. Mọi case đều gửi header này |
| Token hết hạn (AU-X2, bước 1; A13) | A13 quyết định không thiết kế case: JWT không có `exp` |
| Không token ở các trạng thái `confirmed`/`shipping`/`delivered`/`canceled` (T11, bước 2) | Cùng lớp tương đương với 012, expected giống nhau (S04 tr.5) |
| Body `{"status":"pending"}` (SC-09b, bước 3) | Cùng lớp mass assignment `status` với 033 |
| Token của user đã bị xóa (AU-X3, bước 1) | Chưa có oracle. Phải xóa user bằng API admin, là thao tác phá dữ liệu nằm ngoài phạm vi API2 |
| So sánh nguyên văn thông báo giữa 404 "không tồn tại" và 404 "của người khác" (SC-10b) | A2 không chấm nguyên văn câu. Phần so sánh status đã gắn thành C-17 trong 009 so với 025 |
| C-18 (không có `password`/`reset_token` trong response) | SEC-01/SEC-07 là N/A với API2. Để thành assertion tùy chọn trong CA, không tách case |
| Case lai nhiều lớp lỗi, vd không token kèm id sai (U-08, bước 4) | Không có oracle về thứ tự kiểm. Mỗi case âm chỉ một lớp I (S04 tr.21) |
| Body rất lớn hoặc id quá dài (OWASP API4) | Không có oracle giới hạn. id cực lớn đã ở case quan sát 027 |
| Security header, CORS (OWASP API8 phần cấu hình) | Không có oracle trong 5 tệp |
| SEC-01, SEC-04, SEC-07; OWASP API7 (SSRF), API10 | N/A với API2 (bước 3) |
| Mã thay thế 403/409 chưa có trong OpenAPI (U-01), body 200 rỗng (U-02) | Là quyết định của SV về OpenAPI và mức chấm C-02/C-03, không phải case mới. Bảng đã ghi các mã thay thế theo A4/A9 |

## Tệp đã đọc ở bước này
Không đọc thêm. Chỉ dùng nội dung đã đọc ở bước 1 từ:
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
