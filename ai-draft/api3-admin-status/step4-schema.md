# API 3 `PUT /api/admin/orders/:id/status` — Bản AI đầu, bước 4: Schema/contract response

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:21:49+07:00 → output 2026-12-08T12:23:03+07:00 |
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

# BƯỚC 4/5 — Schema/contract response cho `PUT /api/admin/orders/:id/status`

Nguồn chính là OpenAPI đã audit: operation `/api/admin/orders/{id}/status` (put), các component `MessageResponse`, `ErrorResponse`, `Unauthorized401`, `Forbidden403`, `OrderId`, `StatusUpdateRequest`, `OrderStatus`. Phần read-back dùng `/api/admin/orders` (get) với `AdminOrder`/`Order` và `/api/orders/{id}` (get) với `Order`/`NotFoundOrNotOwner404`.

Cách gọi tên case:
- Bước 1: lớp tương đương (ID-*, ST-*, BD-*, AU-*, XS-*, CT-*) và các case gộp G1…G8.
- Bước 2: bảng trạng thái ST-XY và các chuỗi PATH-*. Riêng ST-PC, ST-CS, ST-SD, ST-PX, ST-CX là 5 cặp hợp lệ, viết tắt là "5 cặp hợp lệ".
- Bước 3: kịch bản bảo mật SC-*.

## 1. Response OpenAPI khai báo cho API này

Tất cả response đều khai báo `content: application/json`. OpenAPI **không** khai báo header response nào.

| Mã | Nguồn trong OpenAPI | Content-Type mong đợi | Schema | Ví dụ body hợp lệ | Không chấm |
|---|---|---|---|---|---|
| **200** | `responses.200`, schema `MessageResponse` | `application/json` (xem điểm U-01) | `type: object`. Thuộc tính `message: string`. **Không có `required`**, không có `additionalProperties: false`. | `{"message":"Order status updated"}` hoặc `{}` | Nguyên văn câu `message`. Mọi trường khác, ví dụ đơn hàng được trả kèm. Spec §6.2 không mô tả body thành công. |
| **400** | Inline `ErrorResponse`, x-assumption A1, A9, A11, A2 | `application/json` | `ErrorResponse`, chi tiết ở hàng cuối bảng | `{"error":"Invalid status transition"}` | Nguyên văn câu lỗi (A2). Lỗi do validation hay do chuyển trạng thái đều trả 400 nên không phân biệt được qua mã (A2 không yêu cầu). |
| **401** | `Unauthorized401` → `ErrorResponse` (A3, A13, A2) | `application/json` | `ErrorResponse` | `{"error":"Unauthorized"}` | Nguyên văn câu lỗi. Header `WWW-Authenticate` (không khai báo). |
| **403** | `Forbidden403` → `ErrorResponse` (A3, A2) | `application/json` | `ErrorResponse` | `{"message":"Admin access required"}` | Nguyên văn câu lỗi |
| **404** | Inline `ErrorResponse` (A1, A2) | `application/json` | `ErrorResponse` | `{"error":"Order not found"}` | Nguyên văn câu lỗi |
| *(409)* | **Không khai báo** trong OpenAPI, nhưng A9 chấp nhận cho chuyển trạng thái không hợp lệ | — | — | — | Xem điểm U-02 |
| *(5xx)* | Không khai báo | — | — | — | Mọi 5xx đều trái contract (xem C-01) |

**Định nghĩa `ErrorResponse`** (dùng cho 400/401/403/404):
- `type: object`
- `error: string, minLength 1`
- `message: string, minLength 1`
- `anyOf: [required error] | [required message]`, tức phải có ít nhất một trong hai.
- Không có `additionalProperties: false`, nên body lỗi được phép có trường khác như `code`, `details`. Các trường này **không chấm**, trừ dấu hiệu stack trace (C-07).

**Schema của endpoint read-back:**

| Endpoint | Mã | Schema | Trường được chấm (A8) | Không chấm |
|---|---|---|---|---|
| R1: `GET /api/admin/orders` (token admin) | 200 | `array` các `AdminOrder` (= `Order` + `user_name: string`) | `id: integer`, `status ∈ OrderStatus`, `total_amount: number` (các trường bắt buộc của `Order`) | `user_id`, `shipping_address`, `created_at`, `user_name` |
| R1 | 401 / 403 | `ErrorResponse` | — | — |
| R2: `GET /api/orders/{id}` (token chủ đơn) | 200 | `Order` | `id`, `status`, `total_amount` | Như R1 |
| R2 | 400 / 401 / 404 | `ErrorResponse` | — | — |

Enum `OrderStatus` = `[pending, confirmed, shipping, delivered, canceled]`. Đây là chữ thường, và `canceled` viết **một chữ `l`** (spec §6.2, FR-10).

## 2. Bảng assertion contract (tự động hóa được)

| Mã | Assertion | Áp dụng cho response | Nguồn oracle | Gắn vào case |
|---|---|---|---|---|
| C-01 | Mã HTTP bằng đúng expected của case. Được thay bằng mã thay thế chỉ khi giả định cho phép: 409 thay 400 (A9), 404 thay 400 (A5). Mọi mã khác, gồm mọi 5xx, là Fail. | Mọi response của API3 | OpenAPI `responses`, A5, A9; slide API tr.22, tr.24 | **Mọi case** |
| C-02 | Header `Content-Type` có media type là `application/json`. Chấp nhận có tham số, ví dụ `; charset=utf-8`. | 400/401/403/404 (chắc chắn). 200: xem U-01. | OpenAPI `content: application/json` | Mọi case âm. Case dương tùy theo quyết định U-01. |
| C-03 | Body parse được thành JSON và là **object** | Mọi response có body | OpenAPI (`type: object`) | Mọi case |
| C-04 | Khi mã 200: nếu body có khóa `message` thì giá trị là `string` | 200 | OpenAPI `MessageResponse` | G1–G4, G8, 5 cặp hợp lệ, các bước hợp lệ của PATH-01…08, AU-V1, SC-13 |
| C-05 | Khi mã lỗi: body có `error` **hoặc** `message`, là chuỗi không rỗng | 400/401/403/404 (và 409 nếu gặp) | OpenAPI `ErrorResponse` (anyOf), A2 | Mọi case âm ở bước 1–3 |
| C-06 | Khi mã lỗi: mỗi khóa `error`/`message` **nếu có mặt** đều là chuỗi có độ dài ≥ 1 | Như C-05 | OpenAPI `ErrorResponse` (`minLength: 1` trên từng thuộc tính) | Như C-05 (xem U-04) |
| C-07 | Body lỗi **không** có khóa `stack`. Chuỗi body không khớp mẫu stack trace hoặc thông tin nội bộ, ví dụ `at <x> (<file>.js:<n>`, đường dẫn tuyệt đối, `SQLITE_`. | Mọi mã lỗi | A1 ("không lộ stack trace"), slide API tr.22 | Mọi case âm. Trọng tâm: SC-14, BD-I2, SC-11, SC-12 |
| C-08 | Không có khóa `password` hay `reset_token` ở bất kỳ độ sâu nào trong body | Mọi response | SEC-01, SEC-07 (gián tiếp). **Chưa có oracle** cho shape phản hồi API3, nên chỉ là **quan sát**. | Mọi case (ghi nhận, không chấm) |
| C-09 | Mã 409 chỉ được chấp nhận ở case chuyển trạng thái không hợp lệ. Mã 404 thay 400 chỉ được chấp nhận ở ID-I2…I5 (và ID-I6). | Mã lỗi | A9, A5 | Các cặp không hợp lệ ST-XY; ID-I2…I6 |
| C-10 | R1 trả 200. Body là mảng. Mỗi phần tử có `id` integer, `status ∈ OrderStatus`, `total_amount` number. | Read-back R1 | OpenAPI `AdminOrder`/`Order`, A8 | Mọi case có read-back (bước dựng fixture, bước chính, mọi PATH) |
| C-11 | Trong R1 có **đúng một** phần tử mang `id` của đơn, và `status` của nó **bằng trạng thái mong đợi**. Case dương: trạng thái đích. Case âm: giữ nguyên trạng thái nguồn. | Read-back R1 trước và sau bước chính | FR-10, FR-18, OpenAPI 200 ("read-back có status mới"), slide API tr.6, tr.9 | Mọi case. Lần đọc trước bước chính là điều kiện BLOCKED (bước 2 §5.3). |
| C-12 | R2 với token chủ đơn trả 200, body khớp `Order` (đủ `id`, `status`, `total_amount` đúng kiểu), `status` bằng trạng thái mong đợi | Read-back R2 | spec §4.5, FR-11, OpenAPI `Order`, A8 | Mọi case có đơn của user test |
| C-13 | `status` lấy từ R1 bằng `status` lấy từ R2 | R1, R2 | **Chưa có oracle phân xử khi hai bên lệch**, xem bước 2 §3. Chỉ ghi nhận. | Mọi case (quan sát) |
| C-14 | `total_amount` của đơn sau lời gọi bằng giá trị trước lời gọi | R1 | spec §6.2 (body chỉ có `status`), A8 (cho phép chấm trường này). **Oracle yếu**, xem U-05. | SC-13 (chấm theo quyết định U-05). Các case khác: quan sát. |
| C-15 | Snapshot R1 (`id` → `status`, `total_amount`) của **mọi** đơn: sau lời gọi chỉ đơn đích được phép đổi `status` (case dương), hoặc không đơn nào đổi (case âm). Số lượng đơn không đổi. | R1 trước và sau | SEC-05, FR-10, slide API tr.9 | SC-11, SC-12 (bắt buộc), SC-10. Có thể thêm vào G1 nếu chạy tuần tự. |
| C-16 | Mọi `status` trong R1 luôn thuộc `OrderStatus`, tức payload injection không được lưu vào DB | R1 | OpenAPI enum, A1; SEC-04 (gián tiếp) | SC-12, ST-I1…I5, ST-I7…I11 |
| C-17 | Response của API3 khi mã là 200 không được đi kèm việc trạng thái giữ nguyên, và ngược lại. Cụ thể: 200 thì C-11 phải cho thấy trạng thái đích; mã lỗi thì C-11 phải cho thấy trạng thái nguồn. | Phối hợp response và R1 | OpenAPI 200 ("read-back có status mới"), slide API tr.9 | Mọi case |

## 3. Điểm OpenAPI/SRS chưa rõ hoặc mâu thuẫn (chỉ ghi nhận, SV quyết)

| Mã | Điểm | Ảnh hưởng tới assertion |
|---|---|---|
| U-01 | Response 200 khai báo `content: application/json` với `MessageResponse`, nhưng mô tả của chính schema ghi "Spec không ghi body thành công; chỉ kiểm nếu có". Spec §6.2 không nói gì về body thành công. | Nếu body 200 rỗng hoặc không phải JSON thì có tính là Fail contract không? Áp C-02 và C-03 cho 200 hay chỉ áp C-04 có điều kiện? |
| U-02 | A9 chấp nhận 409 nhưng OpenAPI **không khai báo** 409 cho operation này | Validator schema tự động có thể báo "mã không khai báo" khi gặp 409. Cần quyết định: bổ sung 409 vào OpenAPI, hoặc để C-01/C-09 xử lý ngoại lệ và chạy C-05 trên 409. |
| U-03 | A5 chấp nhận 404 cho `:id` sai kiểu. OpenAPI có khai báo 404 nhưng mô tả là "Đơn không tồn tại", không nhắc trường hợp id sai kiểu. | Không gây lỗi schema, chỉ lệch về mặt ngữ nghĩa. C-09 giới hạn phạm vi chấp nhận. |
| U-04 | `ErrorResponse` đặt `minLength: 1` trên **từng** thuộc tính. Body `{"error":"x","message":""}` sẽ fail schema dù đã có `error` hợp lệ. A2 chỉ yêu cầu có một thông báo dạng chuỗi. | C-06 có thể chặt hơn ý định của A2. Có giữ C-06 không, hay chỉ dùng C-05? |
| U-05 | Không có câu SRS/spec nào **trực tiếp** nói "đổi trạng thái không được đổi `total_amount` hay chủ đơn". OpenAPI không cấm trường thừa trong request. | C-14 và phần chủ đơn của SC-13 hiện là oracle yếu hoặc quan sát (bước 1 ST-V6, bước 3 SC-13) |
| U-06 | `MessageResponse` và `ErrorResponse` đều không có `additionalProperties: false` | Không chấm các trường thừa. Riêng C-07 vẫn chặn khóa `stack` theo A1. |
| U-07 | R1 (danh sách admin) và R2 (chi tiết theo chủ đơn) đều trả `status`, nhưng không có oracle cho trường hợp chúng lệch nhau | C-13 chỉ là quan sát |
| U-08 | Kiểu `id` (integer) và `total_amount` (number) là ràng buộc của OpenAPI. Spec chỉ cho ví dụ, không ghi kiểu. A8 cho phép chấm ba trường này. | Nếu SUT trả `total_amount` dạng chuỗi thì C-10 fail. Đây là lỗi contract theo OpenAPI đã audit, nhưng nguồn gốc là OpenAPI chứ không phải spec. |
| U-09 | Response không khai báo header nào (CORS, security header, `WWW-Authenticate`) | Không có assertion header ngoài C-02. SC-15 vẫn là ghi chú. |

## 4. Đề xuất cho bước 5

### 4.1 Assertion chung áp cho mọi case

- **Mọi lời gọi tới API3:** C-01, C-03, C-17. Thêm C-08 dạng quan sát.
- **Case dương:** C-04. Thêm C-02 nếu SV chọn áp cho 200 (U-01).
- **Case âm:** C-02, C-05, C-07. Thêm C-06 tùy quyết định U-04. Thêm C-09 khi nhận mã thay thế.
- **Read-back** (trước và sau bước chính): C-10, C-11, C-12. Thêm C-13 dạng quan sát.

### 4.2 Case schema riêng

Đề xuất ít case, phần lớn gắn vào case có sẵn để tránh trùng lặp.

| Mã | Nội dung | Cách làm |
|---|---|---|
| SCH-01 | Contract 200 của API3 | Gắn vào G1 (`pending → confirmed`). Validate body theo `MessageResponse` và ghi lại shape thực tế. |
| SCH-02 | Contract 400 | Gắn vào ST-I1 (`status` ngoài miền) và một cặp chuyển không hợp lệ ST-PS. Validate `ErrorResponse`. |
| SCH-03 | Contract 401 | Gắn vào AU-I1 / SC-04 |
| SCH-04 | Contract 403 | Gắn vào AU-I6 / SC-01 |
| SCH-05 | Contract 404 | Gắn vào ID-I1 / SC-10 |
| SCH-06 | Contract read-back R1 | Case riêng một lần: gọi `GET /api/admin/orders` bằng token admin, validate toàn bộ mảng theo `AdminOrder` (C-10). Dùng làm smoke-call cho fixture (slide API tr.8). |
| SCH-07 | Contract read-back R2 | Case riêng một lần: gọi `GET /api/orders/{id F-P}` bằng token chủ đơn, validate theo `Order` (C-12) |
| SCH-08 | Không lộ stack trace | Gắn vào BD-I2 / SC-14 (C-07 trọng tâm) |
| SCH-09 (tùy U-02) | Contract cho 409 nếu SUT trả 409 | Không phải case riêng. Chỉ chạy C-05 trên các cặp không hợp lệ khi nhận 409. |

### 4.3 Câu hỏi cần SV trả lời trước bước 5

1. **U-01:** có áp C-02 và C-03 cho response 200 không?
2. **U-02:** bổ sung 409 vào OpenAPI hay xử lý 409 như ngoại lệ?
3. **U-04:** có giữ C-06 không?
4. **U-05:** chấm C-14 hay chỉ ghi quan sát?

## Tệp đã đọc ở bước này

Không đọc thêm. Bước này dùng lại nội dung đã đọc ở bước 1, chủ yếu là `D:/KI7/testing/HW06/openapi/openapi.yaml`, cùng `D:/KI7/testing/eshop-sut/api_specification.md`, `D:/KI7/testing/eshop-sut/README.md`, `D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`, `D:/KI7/testing/HW06/docs/slide-notes.md`.
