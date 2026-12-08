# API 3 `PUT /api/admin/orders/:id/status` — Bản AI đầu, bước 1: Mô hình tham số và domain partition

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:15:28+07:00 → output 2026-12-08T12:17:33+07:00 |
| Kênh gửi | Agent tool (tạo subagent); output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | `D:/KI7/testing/eshop-sut/api_specification.md`<br>`D:/KI7/testing/eshop-sut/README.md`<br>`D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`<br>`D:/KI7/testing/HW06/openapi/openapi.yaml`<br>`D:/KI7/testing/HW06/docs/slide-notes.md` |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |

## Prompt (nguyên văn)

~~~~text
Bạn là kỹ sư kiểm thử API. Nhiệm vụ: thiết kế test case cho MỘT API `PUT /api/admin/orders/:id/status` (admin cập nhật trạng thái đơn; SRS FR-18, FR-10, FR-12, SEC-03) của hệ thống EShop, theo từng bước; đây là BƯỚC 1/5. Trả lời bằng tiếng Việt, định dạng Markdown.

QUY TẮC CÔ LẬP (bắt buộc, áp dụng cho cả 5 bước):
- Chỉ được ĐỌC đúng các tệp sau (dùng công cụ Read; không dùng Bash/Grep/Glob, không liệt kê thư mục, không ghi/sửa tệp nào):
  1. D:/KI7/testing/eshop-sut/api_specification.md — đặc tả API.
  2. D:/KI7/testing/eshop-sut/README.md — SRS (cả tệp; đặc biệt FR-10, FR-11, FR-12, FR-18, FR-20, bảng SEC-01…SEC-07 và mục tài khoản mặc định).
  3. D:/KI7/testing/HW06/openapi/openapi.yaml — OpenAPI đã audit (oracle schema/contract).
  4. D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md — giả định oracle A1–A15 SV đã chấp nhận (dùng cho chỗ SRS/spec im lặng).
  5. D:/KI7/testing/HW06/docs/slide-notes.md — ghi chú kỹ thuật kiểm thử của môn.
- CẤM đọc: `eshop-sut/backend/` (gồm `server.js`) và mọi mã nguồn SUT (`frontend*/`), `HW06/evidence/` (đặc biệt `evidence/setup/api-contract.md`), `D:/KI7/testing/_tools/` (gồm `_tools/HW06/work/`), mọi kết quả probe/Newman, thư mục HW05, Postman collection (`HW06/postman/`), `HW06/openapi/openapi-audit.md` (đã có bản trích ở mục 4), mọi tệp của API khác trong `HW06/ai-draft/`, `HW06/audit/`, `HW06/testcases/`, và mọi tệp khác ngoài 5 tệp trên.
- Không gọi SUT, không chạy lệnh mạng. Expected result chỉ lấy từ SRS/spec/OpenAPI/giả định A#; không đoán theo "hành vi thường gặp" của implementation. Chỗ không có oracle thì ghi rõ "chưa có oracle".
- Cuối câu trả lời của MỖI bước, thêm mục "Tệp đã đọc ở bước này" liệt kê đường dẫn tuyệt đối mọi tệp bạn đã đọc (ghi "không đọc thêm" nếu không đọc).

BƯỚC 1 — Mô hình tham số + domain partition (equivalence partitioning + boundary value analysis):
- Tham số cần mô hình: (a) path `:id` — đơn tồn tại ở từng trạng thái, id không tồn tại, id không phải số nguyên dương (A5); (b) body `status` — 5 giá trị trong miền, ngoài miền, sai hoa/thường (A11), rỗng, chỉ khoảng trắng, thiếu trường, sai kiểu (number/bool/null/array/object), trường thừa; body rỗng, JSON hỏng; (c) header `Authorization` — không có, token rác/sai chữ ký, token hợp lệ role `user`, token hợp lệ role `admin`; (d) header `X-Student-Id`, `Content-Type`.
- Với mỗi tham số: bảng các lớp tương đương HỢP LỆ và KHÔNG HỢP LỆ (đặt ID lớp), mô tả, giá trị đại diện cụ thể, giá trị biên (nếu có), expected status/kết quả theo oracle và nguồn oracle (FR/SEC / spec mục … / OpenAPI / A#). Lớp nào không có oracle ghi "chưa có oracle".
- Ghi rõ precondition cần cho từng lớp (vd cần một đơn của user ở trạng thái nào, cần token loại nào).
- Cuối bước: danh sách các lớp sẽ cần test case ở bước gộp (bước 5) và các lớp đề xuất gộp vào cùng case (nếu có).
~~~~

## Output (nguyên văn)

# BƯỚC 1/5 — Mô hình tham số và domain partition cho `PUT /api/admin/orders/:id/status`

**Kỹ thuật dùng:** chia lớp tương đương và phân tích giá trị biên (S04 tr.3–10, 21, 24–27). Bước 1 chỉ mô hình **từng tham số**. Chuyển trạng thái đầy đủ 5×5 để cho bước sau (S06.1 tr.15). Ở đây chỉ chọn trạng thái của đơn sao cho mỗi lớp kiểm được đúng một yếu tố.

## 0. Quy ước chung (áp cho mọi lớp)

**Oracle chung cho case âm.** Lớp không hợp lệ phải có đủ ba điều sau:
- Body lỗi là JSON, có `error` hoặc `message` là chuỗi không rỗng. Không kiểm nguyên văn câu (A2, OpenAPI `ErrorResponse`).
- Không lộ stack trace (A1, slide API tr.22).
- Đọc lại thì trạng thái đơn **không đổi**. Đây là kiểm side-effect (slide API tr.6, tr.9).

**Oracle chung cho case dương.**
- Trả **200**. Nếu body có `message` thì đó là chuỗi (OpenAPI `MessageResponse`; spec không quy định body thành công).
- Đọc lại thì đơn có `status` mới (OpenAPI 200: "read-back có status mới").

**Cách đọc lại trạng thái.** Dùng `GET /api/admin/orders` bằng token admin. Không dùng `GET /api/orders/:id` vì endpoint này chỉ trả đơn của chính user (OpenAPI `NotFoundOrNotOwner404`, A4). A8 chỉ cho chấm `id`, `status`, `total_amount`.

**Dữ liệu dựng sẵn (fixture/precondition):**

| Mã | Precondition | Cách tạo (nguồn) |
|---|---|---|
| P-ADM | Token admin hợp lệ | `POST /api/login` bằng tài khoản Admin mặc định (SRS §1) |
| P-USR | Token user hợp lệ, role `user` | `POST /api/login` bằng User test mặc định (SRS §1) |
| P-O(pending) | Đơn **của user test** ở `pending` | P-USR → `POST /api/cart` → `POST /api/checkout`. Đơn mới là `pending` theo OpenAPI checkout. Lấy `id` theo A8. |
| P-O(confirmed) | Đơn ở `confirmed` | P-O(pending), rồi admin đặt `confirmed` (cạnh hợp lệ FR-10) |
| P-O(shipping) | Đơn ở `shipping` | P-O(confirmed), rồi admin đặt `shipping` |
| P-O(delivered) | Đơn ở `delivered` | P-O(shipping), rồi admin đặt `delivered` |
| P-O(canceled) | Đơn ở `canceled` | P-O(pending), rồi admin đặt `canceled`. Có thể dùng API2 user hủy thay thế, để fixture không phụ thuộc vào chính API đang test. |
| P-NX | Một `id` nguyên dương **không tồn tại** | Lấy `max(id)` từ `GET /api/admin/orders` rồi cộng một khoảng lớn, xác nhận id đó không có trong danh sách |

**Ghi chú về precondition:**
- Các case làm đổi dữ liệu đều "tiêu" mất đơn, nên mỗi case cần một đơn mới.
- Các fixture `confirmed`/`shipping`/`delivered`/`canceled` được tạo bằng chính API đang test. Đây là phụ thuộc vòng: nếu bước dựng fixture lỗi thì kết quả case phải ghi **Blocked/Inconclusive**, không ghi Fail.
- Theo FR-18, admin quản lý đơn của **mọi** user. Vì vậy đơn dùng để test là đơn của user test, không phải đơn của admin. Không tách lớp theo chủ đơn vì không có oracle nào xử lý khác nhau theo chủ đơn.

**Quy tắc kết hợp lớp (S04 tr.21).**
- Khi kiểm một lớp không hợp lệ, mọi tham số khác lấy giá trị hợp lệ chuẩn: P-ADM, `X-Student-Id` có giá trị, `Content-Type: application/json`, đơn P-O(pending), body `{"status":"confirmed"}`.
- Lý do: nếu case có hai lỗi cùng lúc thì không biết server ưu tiên lỗi nào, và spec/SRS không nêu thứ tự ưu tiên. Thứ tự đó **chưa có oracle**.

---

## 1. (a) Path `:id`

OpenAPI `OrderId`: `type: integer, minimum: 1`, required (x-assumption A5).

| ID lớp | Loại | Mô tả | Giá trị đại diện | Biên | Precondition | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|---|
| ID-V1 | Hợp lệ | Đơn tồn tại, `pending` | id của P-O(pending) | — | P-ADM, P-O(pending), body `confirmed` | 200; đọc lại `confirmed` | FR-10, FR-18, OpenAPI x-state-machine `pending:[confirmed,canceled]` |
| ID-V2 | Hợp lệ | Đơn tồn tại, `confirmed` | id của P-O(confirmed) | — | body `shipping` | 200; đọc lại `shipping` | FR-10, OpenAPI `confirmed:[shipping,canceled]` |
| ID-V3 | Hợp lệ | Đơn tồn tại, `shipping` | id của P-O(shipping) | — | body `delivered` | 200; đọc lại `delivered` | FR-10, OpenAPI `shipping:[delivered]`, A10 |
| ID-V4 | Hợp lệ về tham số, nghiệp vụ từ chối mọi đích | Đơn tồn tại, `delivered` (trạng thái kết thúc) | id của P-O(delivered) | — | body bất kỳ trong miền, vd `canceled` | 400 (chấp nhận 409); trạng thái giữ `delivered` | FR-10 "trạng thái kết thúc", A9 |
| ID-V5 | Hợp lệ về tham số, nghiệp vụ từ chối mọi đích | Đơn tồn tại, `canceled` (trạng thái kết thúc) | id của P-O(canceled) | — | body vd `confirmed` | 400 (chấp nhận 409); trạng thái giữ `canceled` | FR-10, A9 |
| ID-I1 | Không hợp lệ | Số nguyên dương **không tồn tại** | P-NX (vd `max_id + 100000`) | Biên trên: `max_id` (V) / `max_id+1` (I) | P-ADM, body `confirmed` | **404** | A1; OpenAPI 404 "Đơn không tồn tại"; slide API tr.9 |
| ID-I2 | Không hợp lệ | `0` | `0` | **LB−1** (LB = 1) | P-ADM, body `confirmed` | **400** (chấp nhận 404) | A5; OpenAPI `minimum: 1` |
| ID-I3 | Không hợp lệ | Số nguyên âm | `-1` | LB−2 | như trên | 400 (chấp nhận 404) | A5 |
| ID-I4 | Không hợp lệ | Số thập phân | `1.5` | — | như trên | 400 (chấp nhận 404) | A5; OpenAPI `type: integer` |
| ID-I5 | Không hợp lệ | Không phải số | `abc` | — | như trên | 400 (chấp nhận 404) | A5 |
| ID-I6 (tùy chọn) | Không hợp lệ | Số vượt phạm vi số nguyên thông thường | `99999999999999999999` | Cực trên | như trên | 404 (không tồn tại, A1) hoặc 400 (A5). **Không** được 200 hay 5xx. | A1, A5, slide API tr.22 (không lộ stack trace khi lỗi). Không có oracle chọn riêng 400 hay 404. |

**Biên của `id`:**
- LB−1 = `0` là ID-I2.
- LB = `1`: chỉ là lớp hợp lệ về **kiểu**. Kết quả phụ thuộc đơn id 1 có tồn tại và đang ở trạng thái nào. Spec/SRS không nêu dữ liệu seed đơn, nên id `1` **chưa có oracle cố định**. Đề xuất không dùng làm case riêng, chỉ dùng id của fixture.
- Biên trên: `max_id` tồn tại (thuộc lớp V) và `max_id+1` không tồn tại (thuộc ID-I1, có thể dùng `max_id+1` làm giá trị đại diện cho ID-I1).

**Không mô hình:** `01`, ` 1`, `1e0`. Spec/OpenAPI không nói gì về cách chuẩn hóa các dạng này, nên **chưa có oracle**.

---

## 2. (b) Body `status` và cấu trúc body

OpenAPI `StatusUpdateRequest`: `type: object`, `required: [status]`, `status` có enum `[pending, confirmed, shipping, delivered, canceled]`. **Không** khai báo `additionalProperties: false`. requestBody `required: true`, content `application/json`.

### 2.1 Giá trị `status`

Theo S04 tr.8–10, mỗi giá trị trong tập được xử lý khác nhau nên mỗi giá trị là một lớp hợp lệ. Precondition được chọn để cạnh chuyển trạng thái là hợp lệ.

| ID lớp | Loại | Mô tả | Giá trị đại diện | Precondition | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| ST-V1 | Hợp lệ | `confirmed` | `{"status":"confirmed"}` | P-ADM, P-O(pending) | 200; đọc lại `confirmed` | spec §6.2, FR-10, FR-18 |
| ST-V2 | Hợp lệ | `shipping` | `{"status":"shipping"}` | P-O(confirmed) | 200; đọc lại `shipping` | như trên |
| ST-V3 | Hợp lệ | `delivered` | `{"status":"delivered"}` | P-O(shipping) | 200; đọc lại `delivered` | như trên |
| ST-V4 | Hợp lệ | `canceled` | `{"status":"canceled"}` | P-O(pending). Cạnh từ `confirmed` để cho bước bảng trạng thái. | 200; đọc lại `canceled` | FR-10 "User/Admin hủy" |
| ST-V5 | Hợp lệ theo schema, **luôn bị nghiệp vụ từ chối** | `pending` | `{"status":"pending"}` | P-O(confirmed) | 400 (chấp nhận 409); trạng thái giữ nguyên | FR-10 không có cạnh nào đi **vào** `pending`; A9. Với đơn đang `pending` thì thêm A11 (đặt trùng). |
| ST-I1 | Không hợp lệ | Ngoài miền | `{"status":"completed"}` | P-O(pending) | **400** | OpenAPI enum; A1; OpenAPI 400 "status ngoài tập" |
| ST-I2 | Không hợp lệ | Sai hoa/thường | `{"status":"Confirmed"}`. Biến thể `CONFIRMED`, đề xuất gộp vào cùng lớp. | P-O(pending) | **400** | A11; spec §6.2 liệt kê chữ thường |
| ST-I3 | Không hợp lệ | Chuỗi rỗng | `{"status":""}` | P-O(pending) | 400 | A1; OpenAPI enum |
| ST-I4 | Không hợp lệ | Chỉ khoảng trắng | `{"status":"   "}` | P-O(pending) | 400 | A1; OpenAPI enum |
| ST-I5 | Không hợp lệ | Giá trị đúng nhưng có khoảng trắng đầu/cuối | `{"status":" confirmed "}` | P-O(pending) | 400 | OpenAPI enum so khớp chính xác, A1. Suy ra từ enum; spec không nói gì về trim. |
| ST-I6 | Không hợp lệ | Thiếu trường `status` | `{}` | P-O(pending) | 400 | OpenAPI `required: [status]`; A1; OpenAPI 400 "status thiếu" |
| ST-I7 | Không hợp lệ | Sai kiểu: number | `{"status":1}` | P-O(pending) | 400 | OpenAPI `type: string`; A1 |
| ST-I8 | Không hợp lệ | Sai kiểu: boolean | `{"status":true}` | P-O(pending) | 400 | như trên |
| ST-I9 | Không hợp lệ | Sai kiểu: null | `{"status":null}` | P-O(pending) | 400 | như trên (OpenAPI không có `nullable`) |
| ST-I10 | Không hợp lệ | Sai kiểu: array | `{"status":["confirmed"]}` | P-O(pending) | 400 | như trên. Tách lớp riêng (S04 tr.11) vì mảng một phần tử có thể bị ép thành chuỗi `"confirmed"`. |
| ST-I11 | Không hợp lệ | Sai kiểu: object | `{"status":{"value":"confirmed"}}` | P-O(pending) | 400 | như trên |
| ST-V6 | Hợp lệ (có trường thừa) | Trường thừa kèm `status` hợp lệ | `{"status":"confirmed","total_amount":1,"user_id":999}` | P-O(pending) | 200; đọc lại `confirmed`. Về `total_amount` và chủ đơn **không đổi**: **chưa có oracle trực tiếp**. Spec §6.2 chỉ định nghĩa `status`, OpenAPI không cấm trường thừa. Ghi là quan sát (OWASP API3, slide tr.26). Chấm được `total_amount` theo A8. | OpenAPI (không có `additionalProperties: false`), spec §6.2 |

### 2.2 Cấu trúc body

| ID lớp | Loại | Mô tả | Giá trị đại diện | Precondition | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| BD-I1 | Không hợp lệ | Body rỗng (không gửi body, `Content-Type: application/json`) | *(rỗng)* | P-O(pending) | 400 | OpenAPI `requestBody.required: true`; A1 |
| BD-I2 | Không hợp lệ | JSON hỏng | `{"status": "confirmed"` | P-O(pending) | 400; không lộ stack trace | A1 ("JSON hỏng → 400"); slide API tr.22 |
| BD-I3 | Không hợp lệ | JSON hợp lệ nhưng không phải object | `"confirmed"` hoặc `["confirmed"]` | P-O(pending) | 400 | OpenAPI `type: object`; A1. Lớp này nằm ngoài danh sách bắt buộc, đề xuất bổ sung. |

---

## 3. (c) Header `Authorization`

FR-12, SEC-02, SEC-03, A3, A13. Mọi lớp dưới đây dùng giá trị hợp lệ chuẩn cho các tham số khác: P-O(pending), body `confirmed`.

| ID lớp | Loại | Mô tả | Giá trị đại diện | Precondition | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| AU-V1 | Hợp lệ | Token JWT hợp lệ, role `admin` | `Bearer <token P-ADM>` | P-ADM | 200; đọc lại `confirmed` | FR-12 (1)(2), SEC-03 |
| AU-I1 | Không hợp lệ | Không có header | *(bỏ header)* | — | **401**; trạng thái không đổi | SEC-02, FR-12(1), A3, slide API tr.17 |
| AU-I2 | Không hợp lệ | Có scheme, token rỗng | `Bearer ` | — | 401 | A3 (token không hợp lệ) |
| AU-I3 | Không hợp lệ | Token rác | `Bearer abc.def.ghi` | — | 401 | A3, A13 |
| AU-I4 | Không hợp lệ | Token sai chữ ký | Token P-ADM bị sửa 1 ký tự ở phần chữ ký | P-ADM | 401 | A3, A13 ("token sai chữ ký → 401") |
| AU-I5 | Không hợp lệ | Leo quyền bằng token giả: payload token user bị sửa `role` thành `admin`, giữ chữ ký cũ | Token P-USR với payload đã sửa | P-USR | 401 (chữ ký không còn khớp); **không được 200** | SEC-03, A3 ("API3 role escalation"), S11.1 tr.9 |
| AU-I6 | Không hợp lệ | Token hợp lệ, role `user` | `Bearer <token P-USR>` | P-USR. Đơn là đơn **của chính user này**, để chứng minh việc sở hữu đơn không thay thế được quyền admin. | **403**; trạng thái không đổi | FR-12(2), SEC-03, A3, slide API tr.17 |
| AU-I7 (tùy chọn) | Không hợp lệ | Sai scheme hoặc thiếu chữ `Bearer` | `<token P-ADM>` (không có tiền tố) hoặc `Token <token P-ADM>` | P-ADM | Theo FR-02 header phải là `Bearer <token>`, nên coi là token không hợp lệ → 401 (A3). **Oracle yếu**: SRS chỉ mô tả định dạng, không nêu cách xử lý khi sai định dạng. | FR-02, A3 |
| — | Không thiết kế | Token hết hạn | — | — | **Không có case** (JWT không có `exp`) | A13 |

**Biến thể alg=`none`** (header `alg:none`, payload `role: admin`): thuộc cùng lớp với AU-I5 (token không hợp lệ → 401). Đề xuất chỉ dùng làm biến thể của AU-I5 nếu muốn.

---

## 4. (d) Header `X-Student-Id` và `Content-Type`

| ID lớp | Loại | Mô tả | Giá trị đại diện | Precondition | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| XS-V1 | Hợp lệ | Có `X-Student-Id` | `X-Student-Id: 23120229` (theo example OpenAPI) | — | Không ảnh hưởng kết quả: 200 với case dương chuẩn | OpenAPI `XStudentId` required. Đây là yêu cầu đề HW06 §6.4, **không thuộc spec SUT**. |
| XS-I1 | Không hợp lệ (theo yêu cầu của bài) | Thiếu `X-Student-Id` | *(bỏ header)* | — | **Chưa có oracle.** Spec/SRS của SUT không định nghĩa header này. Đây là ràng buộc của harness/bài nộp, không phải hành vi SUT. Đề xuất không chấm pass/fail, chỉ dùng để kiểm collection luôn gửi header. | OpenAPI ghi "không thuộc spec SUT" |
| CT-V1 | Hợp lệ | `application/json` | `Content-Type: application/json` | — | 200 với case dương chuẩn | OpenAPI requestBody `application/json`; spec §6.2 "Body (JSON)" |
| CT-V2 (tùy chọn) | Hợp lệ | `application/json` có tham số charset | `application/json; charset=utf-8` | — | 200. Suy ra vì vẫn cùng media type `application/json`. **Oracle yếu**: OpenAPI không nói về tham số charset. | OpenAPI |
| CT-I1 | Không hợp lệ | Sai media type, body vẫn là chuỗi JSON đúng | `Content-Type: text/plain`, body `{"status":"confirmed"}` | P-O(pending) | **Chưa có oracle về mã.** OpenAPI chỉ khai báo `application/json`, không có 415; spec im lặng. Có thể lập luận theo A1 rằng server không đọc được body nên tương đương thiếu `status` → 400, nhưng **cần SV quyết**. Việc trạng thái có bị đổi hay không cũng chưa có oracle trực tiếp, nên ghi là quan sát. | — |
| CT-I2 | Không hợp lệ | Thiếu `Content-Type`, body là JSON | *(bỏ header)* | P-O(pending) | **Chưa có oracle**, giống CT-I1 | — |

---

## 5. Tổng hợp cho bước gộp (bước 5)

### 5.1 Lớp cần test case

- **Hợp lệ** (gộp được): ID-V1, ID-V2, ID-V3, ST-V1, ST-V2, ST-V3, ST-V4, ST-V6, AU-V1, XS-V1, CT-V1. Tùy chọn: CT-V2.
- **Hợp lệ theo schema nhưng nghiệp vụ từ chối** (mỗi lớp 1 case): ID-V4, ID-V5, ST-V5.
- **Không hợp lệ** (mỗi lớp đúng 1 case, theo S04 tr.21):
  - `:id`: ID-I1, ID-I2, ID-I3, ID-I4, ID-I5. Tùy chọn: ID-I6.
  - `status`: ST-I1 đến ST-I11.
  - Body: BD-I1, BD-I2, BD-I3.
  - Auth: AU-I1 đến AU-I6. Tùy chọn: AU-I7.
- **Chưa có oracle** (chỉ quan sát, không chấm pass/fail cho tới khi SV quyết): XS-I1, CT-I1, CT-I2, phần "trường khác không đổi" của ST-V6.

### 5.2 Đề xuất gộp

| Case gộp | Các lớp | Ghi chú |
|---|---|---|
| G1: case dương chuẩn `pending → confirmed` | AU-V1 + XS-V1 + CT-V1 + ID-V1 + ST-V1 | Một case phủ 5 lớp hợp lệ |
| G2: `confirmed → shipping` | ID-V2 + ST-V2 (+ AU-V1, XS-V1, CT-V1) | |
| G3: `shipping → delivered` | ID-V3 + ST-V3 (+ …) | |
| G4: `pending → canceled` | ST-V4 + ID-V1 (+ …) | Dùng đơn `pending` mới, khác với đơn của G1 |
| G5: đặt `pending` vào đơn `confirmed` | ST-V5 | Có thể trùng với ô `confirmed → pending` của bảng 5×5 ở bước trạng thái; nên khử trùng ở bước 5 |
| G6, G7: đơn ở trạng thái kết thúc | ID-V4, ID-V5 | Gộp với các ô `delivered → *` và `canceled → *` của bảng 5×5 ở bước trạng thái, không làm case riêng |
| G8: trường thừa | ST-V6 | Có thể gộp vào G1 nếu SV chấp nhận một case dương có trường thừa. Đề xuất **tách riêng** để G1 giữ sạch. |
| Biến thể trong lớp | ST-I2 gồm `Confirmed` và `CONFIRMED` (chung một lớp) | Một case, hoặc hai bước data-driven |
| Có thể gộp có điều kiện | AU-I2 với AU-I3 (cùng lớp "token không hợp lệ dạng rác") | Chỉ gộp nếu SV muốn giảm số case; mặc định để riêng |

**Không gộp các lớp không hợp lệ với nhau.** Mỗi case âm chỉ được sai đúng một lớp; các tham số còn lại dùng giá trị hợp lệ chuẩn như ở mục 0.

### 5.3 Câu hỏi mở cần SV quyết trước bước 5

1. **CT-I1, CT-I2:** áp A1 (400) hay để "chưa có oracle"?
2. **XS-I1:** có đưa vào bộ test không?
3. **ST-V6:** có đưa "trường thừa không làm đổi `total_amount`" vào oracle không? SRS/spec hiện im lặng.
4. **ID-I6, AU-I7, CT-V2:** có giữ các lớp tùy chọn này không?

---

## Tệp đã đọc ở bước này

- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
