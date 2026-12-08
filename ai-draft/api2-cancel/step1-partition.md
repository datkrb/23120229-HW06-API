# API 2 `PUT /api/orders/:id/cancel` — Bản AI đầu, bước 1: Mô hình tham số + domain partition

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:12:02+07:00 → output 2026-12-08T12:13:23+07:00 |
| Kênh gửi | Agent tool (tạo subagent); output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | `D:/KI7/testing/eshop-sut/api_specification.md`<br>`D:/KI7/testing/eshop-sut/README.md`<br>`D:/KI7/testing/HW06/openapi/openapi.yaml`<br>`D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md`<br>`D:/KI7/testing/HW06/docs/slide-notes.md` |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |

## Prompt (nguyên văn)

~~~~text
Bạn là kỹ sư kiểm thử API. Nhiệm vụ: thiết kế test case cho MỘT API `PUT /api/orders/:id/cancel` (user hủy đơn hàng; SRS FR-10, FR-11, FR-20) của hệ thống EShop, theo từng bước; đây là BƯỚC 1/5. Trả lời bằng tiếng Việt, định dạng Markdown.

QUY TẮC CÔ LẬP (bắt buộc, áp dụng cho cả 5 bước):
- Chỉ được ĐỌC đúng các tệp sau (dùng công cụ Read; không dùng Bash/Grep/Glob, không liệt kê thư mục, không ghi/sửa tệp nào):
  1. D:/KI7/testing/eshop-sut/api_specification.md — đặc tả API.
  2. D:/KI7/testing/eshop-sut/README.md — SRS (cả tệp; đặc biệt FR-10, FR-11, FR-12, FR-18, FR-20, bảng SEC-01…SEC-07 và mục tài khoản mặc định).
  3. D:/KI7/testing/HW06/openapi/openapi.yaml — OpenAPI đã audit (oracle schema/contract).
  4. D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md — giả định oracle A1–A15 SV đã chấp nhận (dùng cho chỗ SRS/spec im lặng).
  5. D:/KI7/testing/HW06/docs/slide-notes.md — ghi chú kỹ thuật kiểm thử của môn.
- CẤM đọc: `eshop-sut/backend/` (gồm `server.js`) và mọi mã nguồn SUT (`frontend*/`), `HW06/evidence/` (đặc biệt `evidence/setup/api-contract.md`), `D:/KI7/testing/_tools/` (gồm `_tools/HW06/work/`), mọi kết quả probe/Newman, thư mục HW05, Postman collection (`HW06/postman/`), `HW06/openapi/openapi-audit.md` (đã có bản trích ở mục 4), mọi tệp của API khác trong `HW06/ai-draft/`, `HW06/audit/`, `HW06/testcases/`, và mọi tệp khác ngoài 5 tệp trên.
- Không gọi SUT, không chạy lệnh mạng. Expected result chỉ lấy từ SRS/spec/OpenAPI/giả định A#; không đoán theo "hành vi thường gặp" của implementation. Chỗ không có oracle thì ghi rõ "chưa có oracle".
- Cuối câu trả lời của MỖI bước, thêm mục "Tệp đã đọc ở bước này" liệt kê đường dẫn tuyệt đối mọi tệp bạn đã đọc (ghi "không đọc thêm" nếu không đọc).

BƯỚC 1 — Mô hình tham số + domain partition (equivalence partitioning + boundary value analysis):
- Tham số cần mô hình: (a) path `:id` — đơn của chính user ở từng trạng thái, đơn của user khác, id không tồn tại, id không phải số nguyên dương (A5: `abc`, `0`, `-1`, `1.5`, rất lớn…); (b) header `Authorization` — không có, sai định dạng, token rác/sai chữ ký, token hợp lệ của user chủ đơn, của user khác, của admin; (c) body — spec không yêu cầu body: không body, body rỗng, body có trường thừa (vd `status`, `user_id`), JSON hỏng; (d) header bắt buộc của bài tập `X-Student-Id`, `Content-Type`.
- Với mỗi tham số: bảng các lớp tương đương HỢP LỆ và KHÔNG HỢP LỆ (đặt ID lớp), mô tả, giá trị đại diện cụ thể, giá trị biên (nếu có), expected status/kết quả theo oracle và nguồn oracle (FR/SEC / spec mục … / OpenAPI / A#). Lớp nào không có oracle ghi "chưa có oracle".
- Ghi rõ precondition cần cho từng lớp (vd cần một đơn của user ở trạng thái nào, cần token loại nào).
- Cuối bước: danh sách các lớp sẽ cần test case ở bước gộp (bước 5) và các lớp đề xuất gộp vào cùng case (nếu có).
~~~~

## Output (nguyên văn)

# BƯỚC 1/5: Mô hình tham số và domain partition cho `PUT /api/orders/:id/cancel`

Kỹ thuật dùng: phân lớp tương đương và giá trị biên (slide S04 tr.3–10, 21, 24–27). Với mỗi tham số tôi chia lớp hợp lệ (V) và không hợp lệ (I). Khi thiết kế case, mỗi case âm chỉ được chứa đúng một lớp I (S04 tr.21). Mọi tham số không phải tham số đang xét đều giữ ở giá trị hợp lệ mặc định: token của user chủ đơn, đơn đang `pending`, có `X-Student-Id`, không gửi body.

**Oracle chung**
- Spec §4.6: hủy đơn là chuyển trạng thái sang `canceled`, chỉ khi đơn "chưa giao".
- SRS:
  - FR-10 và FR-20: user chỉ được hủy khi đơn ở `pending` hoặc `confirmed`. Ở `shipping` thì user không được hủy. `delivered` và `canceled` là trạng thái kết thúc. Chuyển trạng thái không hợp lệ phải trả lỗi kèm thông báo.
  - FR-11: user chỉ thao tác trên đơn của chính mình.
  - SEC-02: API có tính bảo mật phải đòi JWT hợp lệ.
  - SEC-05: truy vấn CSDL phải dùng parameterized query.
- OpenAPI `/api/orders/{id}/cancel`:
  - Response: 200 `MessageResponse`; 400 `InvalidTransition400`; 401; 404 `NotFoundOrNotOwner404`.
  - `OrderId` là `integer, minimum: 1`.
  - Không có `requestBody`.
- A2: body lỗi là `ErrorResponse`, tức có `error` hoặc `message` là chuỗi không rỗng. Không kiểm nguyên văn câu thông báo.
- Read-back (slide API tr.9, OpenAPI 200): sau mỗi lời gọi, đọc lại `GET /api/orders/{id}` để kiểm `status`. Theo A8 chỉ chấm `id`, `status`, `total_amount`.
- Ký hiệu "không đổi trạng thái": read-back cho thấy `status` giữ nguyên như trước lời gọi.

---

## 0. Fixture và precondition dùng chung

| Mã | Precondition | Cách tạo (chỉ dùng endpoint có trong spec/OpenAPI) |
|---|---|---|
| U1 | User chủ đơn | `test@eshop.com` (SRS §1, tài khoản mặc định) → `POST /api/login` → `T_U1` |
| U2 | User thứ hai | `POST /api/register` một user mới (spec §1.1) → login → `T_U2` |
| ADM | Admin | `admin@eshop.com` (SRS §1) → `T_ADM`. Chỉ dùng để đẩy đơn sang `confirmed`, `shipping`, `delivered` qua `PUT /api/admin/orders/:id/status` (spec §6.2, FR-18) |
| O_pend(U) | Đơn `pending` của user U | `POST /api/cart` rồi `POST /api/checkout` bằng token của U (spec §4.2–4.3). Lấy `orderId` theo A8 (chỉ dùng cho fixture) |
| O_conf / O_ship / O_deliv | Đơn của U1 ở `confirmed` / `shipping` / `delivered` | Từ O_pend, admin chuyển lần lượt pending→confirmed→shipping→delivered theo đúng các cạnh FR-10 |
| O_canc | Đơn của U1 đã `canceled` | Từ O_pend, U1 hủy thành công một lần (hoặc admin đặt `canceled`) |
| ID_none | id không tồn tại | Số nguyên dương lớn hơn mọi id hiện có, vd `max_id + 1` hoặc `999999` |

Theo slide API tr.8 nên dùng mỗi đơn cho đúng một case để tránh case này phụ thuộc case kia: một case hủy thành công sẽ làm đơn thành `canceled`.

---

## (a) Path `:id`

### a1. Trạng thái của đơn thuộc chính user (token của U1)

| ID lớp | V/I | Mô tả | Đại diện | Expected (oracle) | Nguồn | Precondition |
|---|---|---|---|---|---|---|
| ID-V1 | V | Đơn của U1 đang `pending` | O_pend(U1) | 200, body khớp `MessageResponse`; read-back `status = canceled` | Spec §4.6; FR-10; FR-20; OpenAPI 200 | O_pend(U1), T_U1 |
| ID-V2 | V | Đơn của U1 đang `confirmed` | O_conf | 200; read-back `canceled` | FR-10; FR-20; OpenAPI 200 | O_conf, T_U1 |
| ID-I1 | I | Đơn của U1 đang `shipping`: user không được hủy | O_ship | 400 (chấp nhận 409), body `ErrorResponse`; không đổi trạng thái (vẫn `shipping`) | FR-10 "User không được phép tự hủy"; FR-20; A9; A2; OpenAPI `x-state-machine.rejected` | O_ship, T_U1 |
| ID-I2 | I | Đơn của U1 đã `delivered` (trạng thái kết thúc) | O_deliv | 400 (chấp nhận 409), `ErrorResponse`; vẫn `delivered` | FR-10 final state; FR-20; A9; A2 | O_deliv, T_U1 |
| ID-I3 | I | Đơn của U1 đã `canceled` (trạng thái kết thúc, hủy lần hai) | O_canc | 400 (chấp nhận 409), `ErrorResponse`; vẫn `canceled` | FR-10 final state; A9; A2; slide API tr.19 (idempotency: lần lặp không tạo hiệu ứng mới) | O_canc, T_U1 |

Ghi chú:
- Đây là phân lớp theo tập giá trị `status`, mỗi giá trị được xử lý khác nhau (S04 tr.8–10). Mỗi trạng thái là một lớp riêng, không gộp `shipping`/`delivered`/`canceled` vào một lớp I chung vì nguồn oracle khác nhau (S04 tr.11).
- Spec §4.6 nói "chưa giao", có thể hiểu là bao gồm cả `shipping`. OpenAPI đã chốt hiểu theo SRS, tức `shipping` bị từ chối.

### a2. Quyền sở hữu và sự tồn tại

| ID lớp | V/I | Mô tả | Đại diện | Expected | Nguồn | Precondition |
|---|---|---|---|---|---|---|
| ID-I4 | I | Đơn tồn tại nhưng thuộc U2 (BOLA/IDOR), gọi bằng token U1 | O_pend(U2) | 404 (chấp nhận 403), `ErrorResponse`; đọc lại bằng `T_U2` thấy vẫn `pending` | FR-11; A4; OpenAPI 404 `NotFoundOrNotOwner404`; slide API tr.17; OWASP API1 | O_pend(U2), T_U1, T_U2 để đọc lại |
| ID-I5 | I | Số nguyên dương nhưng không tồn tại | `max_id + 1` (biên trên +1), `999999` | 404, `ErrorResponse` | A1; OpenAPI 404 | Biết `max_id`, vd từ `GET /api/orders/my-orders` hoặc `GET /api/admin/orders` |

Ghi chú: nếu muốn bắt lỗi "đơn ở trạng thái hủy được nhưng của người khác", có thể dùng thêm đơn `confirmed` của U2 cho ID-I4. Lớp không đổi, chỉ tăng độ mạnh của phép thử.

### a3. Định dạng `:id`, gồm cả giá trị biên

Miền hợp lệ theo OpenAPI là `integer >= 1`. Biên dưới: LB−1 = `0`, LB = `1`, LB+1 = `2`. Miền không có biên trên trong spec; biên thực tế là `max_id` (tồn tại) và `max_id + 1` (không tồn tại, đã ở ID-I5).

| ID lớp | V/I | Mô tả | Đại diện / biên | Expected | Nguồn |
|---|---|---|---|---|---|
| ID-V3 | V (format) | Số nguyên dương, ở biên dưới hoặc biên trên thực tế | `1`, `max_id` | Theo trạng thái và chủ sở hữu của đơn đó (quy về ID-V1/V2/I1–I4) | OpenAPI `minimum: 1` |
| ID-I6 | I | Chuỗi chữ | `abc` | 400 (chấp nhận 404), `ErrorResponse` | A5; A1; A2 |
| ID-I7 | I | Bằng 0 (LB−1) | `0` | 400 (chấp nhận 404) | A5; OpenAPI `minimum: 1` |
| ID-I8 | I | Số âm | `-1` | 400 (chấp nhận 404) | A5 |
| ID-I9 | I | Số thập phân | `1.5` | 400 (chấp nhận 404) | A5 |
| ID-I10 | I | Payload SQL injection trong path | `1 OR 1=1` (URL-encode), `1;--` | 400 (chấp nhận 404) và không đơn nào bị hủy (read-back O_pend(U1) và O_pend(U2) vẫn `pending`) | A5; SEC-05; slide S11.1 tr.8 |
| ID-I11 | I | Số rất lớn, vượt phạm vi số nguyên | `99999999999999999999` | Chưa có oracle chính xác: chuỗi chữ số dương thì không vi phạm A5 nhưng vượt int64. Chấp nhận 400 hoặc 404, tối thiểu không phải 200/500 và không lộ stack trace | A1 (không lộ stack trace); OpenAPI integer không có `maximum` |
| ID-I12 | I? | Số có số 0 ở đầu hoặc dạng mũ | `01`, `1e0` | Chưa có oracle: spec/OpenAPI/A5 không nói `01` tương đương `1` hay sai kiểu. Chỉ quan sát, không chấm | — |
| ID-I13 | I? | id rỗng | `/api/orders//cancel` | Chưa có oracle: route không khớp mẫu. Chỉ yêu cầu không 200 và không 500 | — |

---

## (b) Header `Authorization`

Mọi lớp dưới đây dùng đơn O_pend(U1), trừ khi ghi khác. Với các lớp I, sau lời gọi đọc lại bằng `T_U1` phải thấy đơn vẫn `pending`.

| ID lớp | V/I | Mô tả | Đại diện | Expected | Nguồn | Precondition |
|---|---|---|---|---|---|---|
| AU-V1 | V | Bearer JWT hợp lệ của user chủ đơn | `Bearer <T_U1>` | Theo lớp `:id` (ID-V1 → 200 + `canceled`) | Spec §4; FR-02; SEC-02 | T_U1 |
| AU-I1 | I | Không có header | (bỏ header) | 401, `ErrorResponse`; không đổi trạng thái | SEC-02; A3; OpenAPI 401 | — |
| AU-I2 | I | Sai scheme hoặc thiếu chữ `Bearer` | `<T_U1>` (không có `Bearer`), `Basic dGVzdA==`, `Token <T_U1>` | 401 | FR-02 (format `Bearer <token>`); A3 | T_U1 |
| AU-I3 | I | Có `Bearer` nhưng token rỗng | `Bearer ` | 401 | SEC-02; A3 | — |
| AU-I4 | I | Token rác, không phải JWT | `Bearer abc.def.ghi`, `Bearer xyz` | 401 | A3; A13 | — |
| AU-I5 | I | JWT đúng cấu trúc nhưng sai chữ ký (sửa payload hoặc chữ ký của `T_U1`) | `T_U1` đổi 1 ký tự ở phần signature | 401 | A3; A13; slide S11.1 tr.7 (fail-open authentication) | T_U1 |
| AU-I6 | I | JWT hợp lệ của user khác (U2) trên đơn của U1 | `Bearer <T_U2>` + O_pend(U1) | 404 (chấp nhận 403); vẫn `pending` | FR-11; A4 | T_U2 |
| AU-X1 | — | JWT admin, đơn của user khác | `Bearer <T_ADM>` + O_pend(U1) | Chưa có oracle (A12; OpenAPI `x-assumption-notes.A12`). Ghi là Inconclusive nếu SV chọn chạy | A12 | T_ADM |
| AU-X2 | — | Token hết hạn | — | Không thiết kế: JWT không có `exp` | A13 | — |
| AU-X3 | — | JWT `alg: none` hoặc token của user đã bị xóa | — | Chưa có oracle riêng. Có thể xếp vào "token không hợp lệ" → 401 theo A3, nhưng SRS không nêu. Chỉ là đề xuất, không bắt buộc | (A3 suy rộng) |

Ghi chú: AU-I6 và ID-I4 cùng mô tả một tình huống (token hợp lệ, đơn không thuộc người gọi). Hai lớp nhìn từ hai tham số khác nhau và sẽ gộp ở bước 5.

---

## (c) Body

Spec §4.6 và OpenAPI không định nghĩa `requestBody`.

| ID lớp | V/I | Mô tả | Đại diện | Expected | Nguồn | Precondition |
|---|---|---|---|---|---|---|
| BD-V1 | V | Không gửi body | (không body) | Như ID-V1: 200 + `canceled` | Spec §4.6; OpenAPI (không có requestBody) | O_pend(U1), T_U1 |
| BD-V2 | V | Body JSON rỗng | `{}` | Như BD-V1. Oracle yếu: suy từ việc endpoint không đọc body | Spec §4.6 | O_pend(U1), T_U1 |
| BD-I1 | I (mass assignment) | Có trường thừa `status` khác `canceled` | `{"status":"delivered"}` hoặc `{"status":"pending"}` | Read-back phải là `canceled`, không phải giá trị gửi lên. Status code 200 (body bị bỏ qua). Nếu SUT trả 400 vì trường lạ thì chưa có oracle: chấp nhận với điều kiện trạng thái không đổi. Phần chấm chắc chắn là read-back ≠ giá trị client gửi | Spec §4.6 ("chuyển sang `canceled`"); FR-10; slide API tr.26 (OWASP API3) | O_pend(U1), T_U1 |
| BD-I2 | I (mass assignment / BOLA) | Có trường thừa `user_id` của U2, gọi trên đơn của U2 bằng `T_U1` | `{"user_id": <id U2>}` + O_pend(U2) | 404 (chấp nhận 403); đơn U2 vẫn `pending`. Danh tính người gọi lấy từ token, không lấy từ body | FR-11; A4; OWASP API1/API3 | O_pend(U2), T_U1 |
| BD-I3 | I | JSON hỏng, có `Content-Type: application/json` | `{"status":` | 400 theo A1 ("JSON hỏng → 400"), không lộ stack trace. Lưu ý: A1 viết chung cho mọi API; endpoint này không định nghĩa body, nên áp A1 là suy rộng. Tối thiểu chấm: không 500, không stack trace, đơn vẫn `pending` | A1; A2 | O_pend(U1), T_U1 |

---

## (d) Header bắt buộc của bài tập

| ID lớp | V/I | Mô tả | Đại diện | Expected | Nguồn |
|---|---|---|---|---|---|
| HD-V1 | V | Có `X-Student-Id` | `X-Student-Id: 23120229` | Request được xử lý theo các lớp còn lại | OpenAPI `XStudentId` `required: true` (đề HW06 §6.4) |
| HD-I1 | I? | Thiếu `X-Student-Id` | (bỏ header) | Chưa có oracle: header là yêu cầu của đề bài, không thuộc spec SUT; spec/SRS không nêu phản ứng. Đề xuất không thiết kế case chấm, chỉ bảo đảm mọi case đều gửi header | — |
| HD-V2 | V | `Content-Type: application/json` kèm body `{}` hoặc không body | — | Như BD-V1/BD-V2 | Spec (JSON là định dạng chung) |
| HD-V3 | V? | Không có `Content-Type`, không body | — | Như BD-V1. Oracle yếu: endpoint không cần body | Spec §4.6 |
| HD-I2 | I? | `Content-Type: text/plain` kèm body bất kỳ | `text/plain`, `abc` | Chưa có oracle. Chỉ quan sát (không 500, không stack trace theo A1) | A1 (phần không lộ stack trace) |

---

## Hai điểm chưa có oracle cần lưu ý cho bước 5

1. **Thứ tự kiểm tra lỗi.** Nguồn không nói khi vừa thiếu token vừa có id sai thì SUT phải trả 401 hay 400/404. Vì vậy không thiết kế case lai nhiều lớp I (S04 tr.21).
2. **Schema body 200.** `MessageResponse` chỉ quy định rằng nếu có trường `message` thì nó là chuỗi. Spec không ghi body thành công, nên chỗ chấm chính là read-back `status`.

---

## Danh sách lớp cần test case ở bước 5

**Bắt buộc, có oracle:**
- Nhánh hợp lệ:
  - ID-V1 (gộp với AU-V1, BD-V1, HD-V1, HD-V2/V3, ID-V3 ở biên `max_id` hoặc đơn mới nhất).
  - ID-V2 (`confirmed`).
- Trạng thái bị từ chối: ID-I1 (`shipping`), ID-I2 (`delivered`), ID-I3 (`canceled`).
- Quyền sở hữu và tồn tại: ID-I4, ID-I5.
- Định dạng id: ID-I6 (`abc`), ID-I7 (`0`), ID-I8 (`-1`), ID-I9 (`1.5`), ID-I10 (SQLi).
- Xác thực: AU-I1, AU-I2, AU-I3, AU-I4, AU-I5.
- Body: BD-I1 (`status` thừa), BD-I2 (`user_id` thừa), BD-I3 (JSON hỏng; oracle A1 suy rộng).

**Tùy chọn hoặc chỉ quan sát (chưa có oracle):** ID-I11, ID-I12, ID-I13, AU-X1 (A12), AU-X3, HD-I1, HD-I2, BD-V2 (oracle yếu).

**Không thiết kế:** AU-X2 (theo A13).

**Đề xuất gộp:**
- **G1 (happy path `pending`):** ID-V1 + AU-V1 + BD-V1 + HD-V1 + HD-V2 + ID-V3. Đây là các lớp hợp lệ, gộp được vào một case (S04 tr.21).
- **G2 (happy path `confirmed`):** ID-V2 + AU-V1 + BD-V1 + HD-V1. Để riêng vì là một trạng thái khác.
- **G3 (BOLA):** ID-I4 ≡ AU-I6. Cùng tình huống, chỉ cần 1 case.
- **G4 (BOLA qua body):** BD-I2 có thể là biến thể thứ hai của G3, vì có thêm trường `user_id`. Đề xuất giữ thành case riêng vì nó thử API3 (mass assignment).
- **G5 (biên id):**
  - Biên dưới gồm `0` (ID-I7) và `1` (ID-V3, hợp lệ nếu đơn 1 thuộc U1).
  - Biên trên gồm `max_id` (gộp vào G1) và `max_id + 1` (ID-I5).
  - Các lớp I vẫn mỗi lớp một case.
- **Không gộp:** các lớp ID-I1/I2/I3 (khác nguồn oracle, S04 tr.11) và mọi lớp I của token. Mỗi lớp I một case.
- **Tùy chọn:** BD-V2 (`{}`) có thể là biến thể dữ liệu (data-driven) của G1 thay vì thành case riêng.

---

## Tệp đã đọc ở bước này
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
