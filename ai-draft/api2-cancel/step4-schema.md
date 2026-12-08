# API 2 `PUT /api/orders/:id/cancel` — Bản AI đầu, bước 4: Schema/contract response

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:16:27+07:00 → output 2026-12-08T12:17:33+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 4/5 — Schema/contract response cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1–3 của bạn và `HW06/openapi/openapi.yaml` (operation của API này cùng các `components` nó tham chiếu, và schema của endpoint dùng để read-back). Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Với từng response mà OpenAPI khai báo cho API này (200 và các mã lỗi): Content-Type mong đợi; schema (trường bắt buộc, kiểu, enum, ràng buộc); ví dụ body hợp lệ; các trường SRS/A# không bắt buộc hay cấm (ghi rõ "không chấm").
2. Bảng kiểm tra contract: mỗi dòng = một assertion có thể tự động hóa, kèm response áp dụng, nguồn oracle (spec/OpenAPI/SRS/A#), và case nào ở bước 1–3 sẽ gắn assertion này. Gồm cả assertion read-back trạng thái đơn.
3. Các điểm OpenAPI/SRS chưa rõ hoặc mâu thuẫn ảnh hưởng tới assertion (chỉ ghi nhận, không tự quyết thay SV).
4. Đề xuất các case schema riêng ở bước 5 và assertion schema chung áp cho mọi case.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 4/5: Schema và contract response cho `PUT /api/orders/:id/cancel`

Input là kết quả bước 1–3 và `HW06/openapi/openapi.yaml`, gồm operation `/api/orders/{id}/cancel`, các `components` nó tham chiếu, và schema của các endpoint read-back. Tất cả đã đọc ở bước 1.

Căn cứ kỹ thuật là slide API tr.6, tr.10–13: schema là yêu cầu, assert tên và kiểu trường, assert header, assert side-effect.

---

## 1. Các response OpenAPI khai báo cho API2

Operation có `security: [bearerAuth]`, tham số `XStudentId` (header, bắt buộc) và `OrderId` (path, `integer`, `minimum: 1`, A5). Operation **không** có `requestBody`.

### 1.1 `200`: hủy thành công

| Mục | Nội dung |
|---|---|
| Content-Type | `application/json` (OpenAPI `content: application/json`) |
| Schema | `MessageResponse`: `type: object`; `properties.message: string`; **không có `required`** |
| Ràng buộc chấm | Body là JSON object. **Nếu** có `message` thì là chuỗi |
| Ví dụ hợp lệ | `{"message": "Order canceled"}`, hoặc `{}` |
| Không chấm | Nội dung câu trong `message`. Có hay không có `message`. Các trường thêm (schema không có `additionalProperties: false`). Lý do: spec §4.6 không ghi body thành công; OpenAPI ghi "chỉ kiểm nếu có thì `message` là chuỗi" |
| Oracle chính | Read-back trạng thái `canceled` (mục 1.5), không phải body |

### 1.2 `400`: `InvalidTransition400`

| Mục | Nội dung |
|---|---|
| Content-Type | `application/json` |
| Schema | `ErrorResponse`: `type: object`; `error: string, minLength 1`; `message: string, minLength 1`; `anyOf: [required: [error], required: [message]]` |
| Áp dụng | Chuyển trạng thái không hợp lệ (T3, T4, T5, T6, S1, S7; A9). Theo A1/A5, mã này cũng dùng cho `:id` sai định dạng (ID-I6–I10) và JSON hỏng (BD-I3) |
| Ví dụ hợp lệ | `{"error": "Không thể hủy đơn ở trạng thái shipping"}`, hoặc `{"message": "..."}` |
| Không chấm | Nguyên văn câu (A2). Trường thêm. Ngôn ngữ của thông báo |

### 1.3 `401`: `Unauthorized401`

| Mục | Nội dung |
|---|---|
| Content-Type | `application/json` |
| Schema | `ErrorResponse` (như trên) |
| Áp dụng | AU-I1…I5, SC-03, SC-04 (SEC-02, A3, A13) |
| Ví dụ | `{"error": "Unauthorized"}` |
| Không chấm | Nguyên văn câu. Header `WWW-Authenticate` (không có oracle) |

### 1.4 `404`: `NotFoundOrNotOwner404`

| Mục | Nội dung |
|---|---|
| Content-Type | `application/json` |
| Schema | `ErrorResponse` |
| Áp dụng | id không tồn tại (ID-I5, SC-08c; A1). Đơn của user khác (ID-I4, SC-01, SC-02; A4). Có thể là `:id` sai định dạng nếu SUT chọn 404 (A5 chấp nhận) |
| Ví dụ | `{"error": "Order not found"}` |
| Không chấm | Nguyên văn câu. Việc câu cho trường hợp "không tồn tại" và "của người khác" giống hay khác nhau chỉ ghi là quan sát (bước 3, SC-10b) |

### 1.5 Schema của các endpoint read-back

| Endpoint | Response | Schema | Trường chấm (A8) | Không chấm |
|---|---|---|---|---|
| `GET /api/orders/{id}` | 200 `application/json` | `Order`: `required: [id, status, total_amount]`; `id: integer`; `status: OrderStatus` (enum `pending, confirmed, shipping, delivered, canceled`); `total_amount: number` | `id` = id trên path; `status` ∈ enum và bằng giá trị kỳ vọng; `total_amount` là number và không đổi qua lời gọi hủy | `user_id`, `shipping_address`, `created_at` (tùy chọn theo A8). Trường thêm |
| `GET /api/orders/{id}` (lỗi) | 400 / 401 / 404 | `ErrorResponse` | Dùng khi read-back thất bại: trước bước chính thì case BLOCKED, sau bước chính thì FAIL (bước 2 §5.4) | — |
| `GET /api/orders/my-orders` | 200 | `array` of `Order` | Phần tử có `id` = đơn thử, `status` kỳ vọng; mọi phần tử thuộc U1 (FR-11) | Thứ tự phần tử; trường ngoài A8 |
| `GET /api/admin/orders` | 200 | `array` of `AdminOrder` (= `Order` + `user_name: string`) | Như trên | `user_name` |

---

## 2. Bảng kiểm tra contract

**Ký hiệu nhóm case:**
- "Mọi case": tất cả case của API2 ở bước 5.
- "Case âm": những case expected là 400/401/404 (hoặc mã thay thế đã được chấp nhận).

| ID | Assertion (tự động hóa được) | Response áp dụng | Nguồn oracle | Gắn vào case (bước 1–3) |
|---|---|---|---|---|
| C-01 | `status code` thuộc tập expected của case (vd 400 hoặc 409 cho T3; 404 hoặc 403 cho SC-01) | Mọi | Bước 1–3; A1, A3, A4, A5, A9 | Mọi case |
| C-02 | Header `Content-Type` khớp `^application/json` (cho phép `; charset=...`) | 200, 400, 401, 404 | OpenAPI `content: application/json` | Mọi case. Riêng 200: xem U-02 |
| C-03 | Body parse được thành JSON **object** | 200, 400, 401, 404 | OpenAPI (`type: object`) | Mọi case |
| C-04 | 200: nếu có `message` thì `typeof message === "string"` | 200 | OpenAPI `MessageResponse` | T1, T2, G1, G2, SC-09a/c, bước 1 của S1–S7 |
| C-05 | Lỗi: có `error` **hoặc** `message`, kiểu string, độ dài ≥ 1 | 400, 401, 404 | OpenAPI `ErrorResponse` (`anyOf`, `minLength 1`); A2 | Mọi case âm |
| C-06 | Lỗi: validate toàn bộ body theo `ErrorResponse` bằng JSON-schema validator (vd `tv4`/`ajv` trong Postman) | 400, 401, 404 | OpenAPI; A2 | Mọi case âm |
| C-07 | Lỗi: body (dạng text) không chứa dấu hiệu stack trace hay lỗi CSDL, vd regex `/\bat .+\.js:\d+/`, `"stack"`, `SQLITE`, `SQL syntax`. Đây là regex heuristic | 400, 401, 404, và mọi 5xx nếu có | A1 ("không lộ stack trace"); slide API tr.22; SEC-05 | Mọi case âm. Bắt buộc ở SC-07, SC-08d, BD-I3, ID-I6–I9 |
| C-08 | Status ≠ 500 (và mọi 5xx) | Mọi | A1; slide API tr.22, tr.24 | Mọi case (đặc biệt ID-I11, SC-08d, SC-11b) |
| C-09 | Read-back `GET /api/orders/{id}` (token chủ đơn) trả 200 và body khớp schema `Order` (`required` id/status/total_amount; kiểu; enum) | 200 của read-back | OpenAPI `Order`, `OrderStatus`; spec §4.5; A8 | Mọi case có đơn fixture (pre-check và post-check) |
| C-10 | Read-back **trước** bước chính: `status` = trạng thái nguồn mong muốn. Nếu sai thì BLOCKED | Read-back | Bước 2 §5.4 | Mọi case dùng fixture |
| C-11 | Read-back **sau** hủy thành công: `status === "canceled"` (đúng chính tả enum, chữ thường) | Read-back | Spec §4.6; FR-10; OpenAPI 200 + `OrderStatus` | T1, T2, SC-09a/b, bước cuối S5/S6 |
| C-12 | Read-back **sau** case âm: `status` = trạng thái nguồn (không đổi) | Read-back | FR-10; FR-11; A9; slide API tr.6, tr.9 | T3–T11, SC-01–SC-04, SC-07, SC-08 |
| C-13 | Read-back: `id` trong body = id trên path; `total_amount` bằng giá trị đọc ở pre-check | Read-back | A8; spec §4.6 (chỉ đổi trạng thái); FR-08 | Mọi case, bắt buộc ở SC-09c |
| C-14 | Read-back chéo: đơn vẫn có trong `GET /api/orders/my-orders` của chủ đơn với `status` kỳ vọng | 200 my-orders | Spec §4.4; FR-11; OpenAPI | SC-02, SC-09d, SC-07 (toàn cục) |
| C-15 | Read-back bằng `T_ADM` (`GET /api/admin/orders`): đơn của U2 vẫn ở trạng thái nguồn | 200 admin/orders | Spec §6.2; FR-18; OpenAPI `AdminOrder` | SC-01, SC-02, SC-04b, SC-07 |
| C-16 | Sau SQLi: không đơn nào **khác** đơn đang thử chuyển sang `canceled` (so snapshot `my-orders`/`admin/orders` trước và sau) | Read-back | SEC-05; A5 | SC-07a–c |
| C-17 | Status của SC-01 (đơn của người khác) bằng status của SC-08c (không tồn tại), cùng là 404. Nếu khác nhau mà nằm trong tập A4 chấp nhận thì ghi quan sát, không FAIL | 404/403 | A4; A1 | SC-01 + SC-08c (assertion liên case, SC-10b) |
| C-18 | Body 200/lỗi không chứa khóa `password` hay `reset_token` | Mọi | SEC-01, SEC-07 (suy rộng, chỉ quan sát) | Tùy chọn cho mọi case |

---

## 3. Điểm chưa rõ hoặc mâu thuẫn ảnh hưởng tới assertion

Chỉ ghi nhận, không tự quyết thay SV.

| ID | Điểm | Ảnh hưởng |
|---|---|---|
| U-01 | **Mã thay thế không được khai báo.** A4 chấp nhận 403 cho BOLA, A9 chấp nhận 409 cho chuyển không hợp lệ, nhưng operation API2 chỉ khai báo `200/400/401/404`. Validator kiểu "status phải thuộc tập response trong OpenAPI" (Dredd/Schemathesis) sẽ đánh FAIL các mã A# đã chấp nhận | C-01 phải dùng tập theo A#, không dùng tập OpenAPI. Hoặc SV bổ sung `403`/`409` vào OpenAPI |
| U-02 | **Body 200 có thể rỗng.** `MessageResponse` không có `required`, spec im lặng. Nếu SUT trả 200 với body rỗng hoặc không phải JSON (hay 204), thì C-02 và C-03 có FAIL không? | Cần SV chọn: chấm C-02/C-03 cho 200 hay hạ xuống quan sát |
| U-03 | **Mô tả `400` của API2 chỉ nói "chuyển trạng thái không hợp lệ"** (`InvalidTransition400`), trong khi A1/A5 cũng dùng 400 cho `:id` sai định dạng và JSON hỏng. `GET /api/orders/{id}` dùng `BadRequest400`. Schema giống nhau (`ErrorResponse`) nên assertion không đổi, chỉ lệch về mô tả | Không ảnh hưởng C-05/C-06. Có thể ghi vào audit OpenAPI |
| U-04 | **Mô tả A2 không nhất quán.** Phần `x-oracle-assumptions.A2` ở đầu OpenAPI ghi `{error: string}`. `ErrorResponse` (sửa P03, U-01 cũ) và `assumptions-accepted.md` cho phép `error` **hoặc** `message` | C-05/C-06 theo schema `ErrorResponse` (lỏng hơn). Không chấm bắt buộc `error` |
| U-05 | **`:id` dạng `01`, `1e0`, id rất lớn**: OpenAPI `integer, minimum: 1`, không có `maximum`, không có quy tắc chuẩn hóa | C-01 cho ID-I11/I12 chỉ là quan sát (bước 1) |
| U-06 | **Không khai báo 5xx** cho API2. C-08 dựa vào A1/slide, không dựa vào OpenAPI | Giữ C-08 với nguồn A1 |
| U-07 | **Không có `additionalProperties: false`** ở mọi schema liên quan | Không chấm trường thừa. Lộ dữ liệu thừa chỉ quan sát (OWASP API3, bước 3) |
| U-08 | **Thứ tự kiểm tra** (401 so với 400/404; sở hữu so với trạng thái, T9/SC-10c) không có trong OpenAPI hay SRS | Không thiết kế case lai nhiều lớp lỗi; C-01 chỉ áp cho case có một lớp lỗi |
| U-09 | **Header `X-Student-Id`** là tham số bắt buộc trong OpenAPI nhưng không khai báo response khi thiếu | Không có assertion cho thiếu header (HD-I1, chưa có oracle) |
| U-10 | **Read-back phụ thuộc chính SUT.** `GET /api/orders/{id}` cũng có thể sai, vd trả đơn người khác | Khi C-09 FAIL ở pre-check thì case BLOCKED (bước 2). Đối chiếu bằng `GET /api/admin/orders` (C-15) khi nghi ngờ |
| U-11 | **Regex C-07 là heuristic**, có thể báo nhầm hoặc bỏ sót | Ghi rõ là heuristic trong case. Kết quả nghi ngờ thì đọc tay body |

---

## 4. Đề xuất cho bước 5

### 4.1 Assertion schema chung áp cho mọi case API2

Đặt ở mức collection/folder dạng test script dùng chung:
1. **C-01**: status thuộc tập expected của case (khai báo theo từng case).
2. **C-08**: không 5xx.
3. **C-02 + C-03**: `Content-Type` JSON và body là JSON object. Riêng 200 tùy quyết định của SV ở U-02.
4. Theo status code:
   - 200: **C-04**.
   - 400/401/404/403/409: **C-05 + C-06** (`ErrorResponse`).
5. **C-07** cho mọi response lỗi.
6. Với case có đơn fixture: **C-09 + C-10** ở pre-request, sai thì BLOCKED. **C-09 + (C-11 hoặc C-12) + C-13** ở bước read-back sau.

### 4.2 Case schema riêng (contract case)

Mỗi case xác nhận đúng một response khai báo trong OpenAPI. Có thể trùng request với case chức năng; nếu SV muốn tiết kiệm thì gộp, khi đó case chức năng mang thêm nhãn "contract".

| Case đề xuất | Request (từ bước 1–3) | Assertion trọng tâm |
|---|---|---|
| CT-200 | T1/G1: chủ đơn hủy đơn `pending` | C-02–C-04; read-back C-09, C-11, C-13 (schema `Order` + enum `canceled`) |
| CT-400 | T3: hủy đơn `shipping` | C-05, C-06, C-07; C-12 |
| CT-400-format | ID-I6: `:id = abc` | C-05–C-07 (400 hoặc 404 theo A5). Kiểm U-03 |
| CT-401 | SC-03a: không token | C-05–C-07; C-12 |
| CT-404 | SC-08c: `max_id + 1` | C-05–C-07 |
| CT-404-BOLA | SC-01: đơn của U2 | C-05–C-07, C-15, C-17 (so với CT-404) |
| CT-readback-list (tùy chọn) | Sau CT-200: `GET /api/orders/my-orders` | C-14; mỗi phần tử khớp `Order`; mọi phần tử thuộc U1 (FR-11) |

Các assertion chỉ quan sát (C-17 khi status khác nhau nhưng được A4 chấp nhận, C-18, và U-02 nếu SV chọn hạ mức) được ghi kết quả "Observation", không tính PASS/FAIL.

---

## Tệp đã đọc ở bước này
Không đọc thêm. Bước này chỉ dùng nội dung đã đọc ở bước 1 từ:
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
