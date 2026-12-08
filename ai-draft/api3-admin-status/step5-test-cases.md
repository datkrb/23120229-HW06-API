# API 3 `PUT /api/admin/orders/:id/status` — Bản AI đầu, bước 5: Gộp bộ test case

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:23:54+07:00 → output 2026-12-08T12:26:14+07:00 |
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
   - ID: `API3-AI-001`, `API3-AI-002`… liên tục.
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

# BƯỚC 5/5 — Bộ test case cho `PUT /api/admin/orders/:id/status`

Bộ này có **70 case**. Có **4 case quan sát** (#063, #064, #065, #069), không chấm pass/fail. Mọi expected đều lấy từ SRS, spec, OpenAPI đã audit hoặc giả định A1–A15; chỗ không có oracle được ghi rõ.

## 0. Quy ước dùng trong bảng

**Token và biến**

| Ký hiệu | Ý nghĩa |
|---|---|
| `{{adminToken}}` | Token từ `POST /api/login` bằng tài khoản Admin mặc định (SRS §1) |
| `{{userToken}}` | Token từ `POST /api/login` bằng User test mặc định (SRS §1) |
| `{{user2Token}}` | Token của user thứ hai, tạo bằng `POST /api/register` rồi `POST /api/login` |
| `{{orderId}}` | id đơn của fixture, lấy từ response checkout (A8) |
| `{{nxId}}` | id không tồn tại: lấy `max(id)` từ `GET /api/admin/orders`, cộng 100000, rồi xác nhận id đó không có trong danh sách |

**Fixture** (mỗi case dùng **một đơn mới**)

| Fixture | Cách tạo |
|---|---|
| F0 | Dùng `{{userToken}}`: gọi `GET /api/products` lấy một sản phẩm → `POST /api/cart` với `{"id":<pid>,"name":<tên>,"price":<giá>,"quantity":1}` → `POST /api/checkout` với `{"total_amount":<giá>,"shipping_address":"123 Le Loi, TP.HCM"}` → lấy `{{orderId}}` |
| F-P | F0 |
| F-C | F-P, rồi admin gọi API3 `{"status":"confirmed"}` |
| F-S | F-C, rồi admin gọi API3 `{"status":"shipping"}` |
| F-D | F-S, rồi admin gọi API3 `{"status":"delivered"}` |
| F-X | F-P, rồi admin gọi API3 `{"status":"canceled"}` |

**Read-back `RB(x)`** — kiểm trạng thái thật của đơn bằng hai endpoint:
- R1: `GET /api/admin/orders` với `{{adminToken}}`. Có đúng một phần tử `id={{orderId}}` và `status = x` (assertion C-10, C-11). R1 là kết quả chính.
- R2: `GET /api/orders/{{orderId}}` với `{{userToken}}` của chủ đơn. Trả 200 và `status = x` (C-12).
- C-13 (R1 trùng R2) chỉ là quan sát.

**Quy tắc BLOCKED:** case được ghi BLOCKED, không tính pass/fail, khi có một trong ba điều:
- Một bước dựng fixture trả khác 200.
- `RB` trước bước chính khác trạng thái nguồn.
- Không lấy được `{{orderId}}`.

Khi BLOCKED, ghi tham chiếu tới case 0-switch tương ứng (#001–#005). Ví dụ: F-S hỏng thì tham chiếu #002.

**Bộ assertion**

| Bộ | Gồm | Áp cho |
|---|---|---|
| `AS-OK` | C-01, C-03, C-04, C-17; thêm C-02 tùy câu hỏi U-01 | Response 200, theo OpenAPI `MessageResponse` |
| `AS-ERR` | C-01, C-02, C-03, C-05, C-07, C-17; thêm C-06 tùy U-04 | Response lỗi, theo OpenAPI `ErrorResponse` |
| `SNAP` | C-15, C-16: chụp R1 của **mọi** đơn trước và sau | Các case cần kiểm không đơn nào khác bị đổi |

C-08 (không có `password` hay `reset_token` trong body) được quan sát ở mọi case, không chấm.

**Header viết tắt** (chỉ để đọc phần chú giải; trong bảng header luôn được ghi đầy đủ):
- `XS` = `X-Student-Id: 23120229`
- `CT` = `Content-Type: application/json`
- Endpoint chính: `PUT /api/admin/orders/{{orderId}}/status`

## 1. Bảng test case

| ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority |
|---|---|---|---|---|---|---|---|---|---|
| API3-AI-001 | State+EP+Schema | FR-18, FR-10 | F-P (đơn của user test). BLOCKED nếu RB trước ≠ pending | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`Content-Type: application/json`<br>`PUT /api/admin/orders/{{orderId}}/status`<br>`{"status":"confirmed"}` | 1. RB(pending) 2. PUT 3. RB | 200 | AS-OK; `MessageResponse` (SCH-01); RB sau = **confirmed** | FR-10 (P→C), FR-18, spec §6.2, OpenAPI x-state-machine | High |
| API3-AI-002 | State+EP | FR-18, FR-10 | F-C. BLOCKED nếu RB ≠ confirmed (tham chiếu #001) | Header như #001<br>`{"status":"shipping"}` | 1. RB(confirmed) 2. PUT 3. RB | 200 | AS-OK; RB = **shipping** | FR-10 (C→S), FR-18 | High |
| API3-AI-003 | State+EP | FR-18, FR-10 | F-S. BLOCKED nếu RB ≠ shipping (tham chiếu #002) | Header như #001<br>`{"status":"delivered"}` | 1. RB(shipping) 2. PUT 3. RB | 200 | AS-OK; RB = **delivered** | FR-10 (S→D), A10 | High |
| API3-AI-004 | State+EP | FR-18, FR-10 | F-P | Header như #001<br>`{"status":"canceled"}` | 1. RB(pending) 2. PUT 3. RB | 200 | AS-OK; RB = **canceled** | FR-10 "Admin hủy" (P→X) | High |
| API3-AI-005 | State | FR-18, FR-10 | F-C (tham chiếu #001) | Header như #001<br>`{"status":"canceled"}` | 1. RB(confirmed) 2. PUT 3. RB | 200 | AS-OK; RB = **canceled** | FR-10 (C→X) | High |
| API3-AI-006 | State | FR-10, FR-18 | F-P | Header như #001<br>`{"status":"pending"}` | 1. RB(pending) 2. PUT 3. RB | 400 | AS-ERR; RB = pending | A11 (trùng trạng thái), FR-10 | Medium |
| API3-AI-007 | State | FR-10, FR-18 | F-P | Header như #001<br>`{"status":"shipping"}` | 1. RB(pending) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; C-09; `ErrorResponse` (SCH-02); RB = pending | FR-10 (nhảy cóc), A9 | Medium |
| API3-AI-008 | State | FR-10, FR-18 | F-P | Header như #001<br>`{"status":"delivered"}` | 1. RB(pending) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; C-09; RB = pending | FR-10, A9 | Medium |
| API3-AI-009 | State+EP | FR-10, FR-18 | F-C | Header như #001<br>`{"status":"pending"}` | 1. RB(confirmed) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = confirmed | FR-10 (không có cạnh vào pending, quay lui), A9 | Medium |
| API3-AI-010 | State | FR-10, FR-18 | F-C | Header như #001<br>`{"status":"confirmed"}` | 1. RB(confirmed) 2. PUT 3. RB | 400 | AS-ERR; RB = confirmed (kiểm idempotency, slide API tr.19) | A11 | Medium |
| API3-AI-011 | State | FR-10, FR-18 | F-C | Header như #001<br>`{"status":"delivered"}` | 1. RB(confirmed) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; C-09; RB = confirmed | FR-10 (nhảy cóc), A9 | Medium |
| API3-AI-012 | State | FR-10, FR-18 | F-S | Header như #001<br>`{"status":"pending"}` | 1. RB(shipping) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = shipping | FR-10 (quay lui), A9 | Medium |
| API3-AI-013 | State | FR-10, FR-18 | F-S | Header như #001<br>`{"status":"confirmed"}` | 1. RB(shipping) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = shipping | FR-10 (quay lui), A9 | Medium |
| API3-AI-014 | State | FR-10, FR-18 | F-S | Header như #001<br>`{"status":"shipping"}` | 1. RB(shipping) 2. PUT 3. RB | 400 | AS-ERR; RB = shipping | A11 | Medium |
| API3-AI-015 | State | FR-10, FR-18 | F-S | Header như #001<br>`{"status":"canceled"}` | 1. RB(shipping) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = shipping | **A10**, FR-10 sơ đồ, FR-20, A9 | High |
| API3-AI-016 | State | FR-10, FR-18 | F-D (tham chiếu #003) | Header như #001<br>`{"status":"pending"}` | 1. RB(delivered) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = delivered | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-017 | State | FR-10, FR-18 | F-D | Header như #001<br>`{"status":"confirmed"}` | 1. RB(delivered) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = delivered | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-018 | State | FR-10, FR-18 | F-D | Header như #001<br>`{"status":"shipping"}` | 1. RB(delivered) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = delivered | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-019 | State | FR-10, FR-18 | F-D | Header như #001<br>`{"status":"delivered"}` | 1. RB(delivered) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = delivered | FR-10 (trạng thái kết thúc), A11, A9 | Medium |
| API3-AI-020 | State | FR-10, FR-18 | F-D | Header như #001<br>`{"status":"canceled"}` | 1. RB(delivered) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = delivered | FR-10 (trạng thái kết thúc), A9 | High |
| API3-AI-021 | State | FR-10, FR-18 | F-X (tham chiếu #004) | Header như #001<br>`{"status":"pending"}` | 1. RB(canceled) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = canceled | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-022 | State | FR-10, FR-18 | F-X | Header như #001<br>`{"status":"confirmed"}` | 1. RB(canceled) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = canceled (không được mở lại đơn đã hủy) | FR-10 (trạng thái kết thúc), A9 | High |
| API3-AI-023 | State | FR-10, FR-18 | F-X | Header như #001<br>`{"status":"shipping"}` | 1. RB(canceled) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = canceled | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-024 | State | FR-10, FR-18 | F-X | Header như #001<br>`{"status":"delivered"}` | 1. RB(canceled) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = canceled | FR-10 (trạng thái kết thúc), A9 | Medium |
| API3-AI-025 | State | FR-10, FR-18 | F-X | Header như #001<br>`{"status":"canceled"}` | 1. RB(canceled) 2. PUT 3. RB | 400 (chấp nhận 409) | AS-ERR; RB = canceled | FR-10 (trạng thái kết thúc), A11, A9 | Medium |
| API3-AI-026 | State | FR-10, FR-18 | F-P. Chuỗi này chấm mọi bước nên không áp BLOCKED | Header như #001<br>Lần lượt `{"status":"confirmed"}`, `{"status":"shipping"}`, `{"status":"delivered"}` | 1. RB(pending) 2. PUT confirmed 3. RB 4. PUT shipping 5. RB 6. PUT delivered 7. RB | 200, 200, 200 | AS-OK mỗi bước; RB lần lượt confirmed → shipping → **delivered** | FR-10 đường đầy đủ (PATH-01, phủ 1-switch T1-T2 và T2-T3) | High |
| API3-AI-027 | State | FR-10, FR-18 | F-P | Header như #001<br>Lần lượt `confirmed`, `canceled` | 1. RB 2. PUT confirmed 3. RB 4. PUT canceled 5. RB | 200, 200 | AS-OK; RB confirmed → **canceled** | FR-10 (PATH-02, phủ 1-switch T1-T5) | Medium |
| API3-AI-028 | State | FR-10, FR-18 | F-P | Header như #001<br>Lần lượt `confirmed`, `shipping`, `canceled`, `delivered` | 1. RB 2. PUT confirmed 3. PUT shipping 4. RB(shipping) 5. PUT canceled 6. RB 7. PUT delivered 8. RB | 200, 200, **400 (chấp nhận 409)**, 200 | Bước 5: AS-ERR và RB vẫn shipping. Bước 7: AS-OK và RB = **delivered** | A10, FR-10 (PATH-05: bị từ chối hủy nhưng đơn vẫn đi tiếp được) | Medium |
| API3-AI-029 | State | FR-10, FR-18 | F-P | Header như #001<br>Lần lượt `shipping`, `confirmed` | 1. RB 2. PUT shipping 3. RB(pending) 4. PUT confirmed 5. RB | 400 (chấp nhận 409), 200 | Bước 2: AS-ERR. Bước 4: AS-OK và RB = **confirmed** | FR-10, A9 (PATH-06: nhảy cóc bị chặn) | Medium |
| API3-AI-030 | State | FR-10, FR-18 | F-P | Header như #001<br>Lần lượt `confirmed`, `pending`, `shipping` | 1. PUT confirmed 2. RB 3. PUT pending 4. RB(confirmed) 5. PUT shipping 6. RB | 200, 400 (chấp nhận 409), 200 | RB cuối = **shipping** | FR-10, A9 (PATH-07: quay lui bị chặn) | Medium |
| API3-AI-031 | BVA+Security+Schema | FR-18 | Có `{{nxId}}`. Lấy SNAP trước | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`Content-Type: application/json`<br>`PUT /api/admin/orders/{{nxId}}/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 404 | AS-ERR; `ErrorResponse` (SCH-05); SNAP không đổi | A1, OpenAPI 404, slide API tr.9 (ID-I1, SC-10, biên trên max+n) | High |
| API3-AI-032 | BVA | FR-18 | SNAP trước | Header như #031<br>`PUT /api/admin/orders/0/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 400 (chấp nhận 404) | AS-ERR; C-09; SNAP không đổi | A5, OpenAPI `minimum: 1` (LB−1) | Medium |
| API3-AI-033 | BVA | FR-18 | SNAP trước | Header như #031<br>`PUT /api/admin/orders/-1/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 400 (chấp nhận 404) | AS-ERR; C-09; SNAP không đổi | A5 | Medium |
| API3-AI-034 | EP | FR-18 | SNAP trước | Header như #031<br>`PUT /api/admin/orders/1.5/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 400 (chấp nhận 404) | AS-ERR; C-09; SNAP không đổi | A5, OpenAPI `type: integer` | Medium |
| API3-AI-035 | EP+Security | FR-18 | SNAP trước | Header như #031<br>`PUT /api/admin/orders/abc/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 400 (chấp nhận 404) | AS-ERR; C-07 trọng tâm (SC-14); SNAP không đổi | A5, A1 | Medium |
| API3-AI-036 | BVA | FR-18 | SNAP trước | Header như #031<br>`PUT /api/admin/orders/99999999999999999999/status`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT 3. SNAP | 404 hoặc 400 (không được 200 hay 5xx) | AS-ERR; SNAP không đổi | A1, A5 (ID-I6) | Low |
| API3-AI-037 | EP+Schema | FR-18 | F-P | Header như #001<br>`{"status":"completed"}` | 1. RB(pending) 2. PUT 3. RB | 400 | AS-ERR; `ErrorResponse` (SCH-02); RB = pending; C-16 | OpenAPI enum, A1 (ST-I1) | Medium |
| API3-AI-038 | EP | FR-18 | F-P | Header như #001<br>Chạy data-driven: `{"status":"Confirmed"}` và `{"status":"CONFIRMED"}` | 1. RB 2. PUT (Confirmed) 3. RB 4. PUT (CONFIRMED) 5. RB | 400, 400 | AS-ERR; RB = pending | A11, spec §6.2 (chữ thường) | Medium |
| API3-AI-039 | EP | FR-18 | F-P | Header như #001<br>`{"status":""}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | A1, OpenAPI enum (ST-I3) | Medium |
| API3-AI-040 | EP | FR-18 | F-P | Header như #001<br>`{"status":"   "}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | A1, OpenAPI enum (ST-I4) | Medium |
| API3-AI-041 | EP | FR-18 | F-P | Header như #001<br>`{"status":" confirmed "}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI enum (so khớp chính xác), A1 (ST-I5, suy ra từ enum) | Low |
| API3-AI-042 | EP | FR-18 | F-P | Header như #001<br>`{}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI `required: [status]`, A1 (ST-I6) | Medium |
| API3-AI-043 | EP | FR-18 | F-P | Header như #001<br>`{"status":1}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI `type: string`, A1 (ST-I7) | Medium |
| API3-AI-044 | EP | FR-18 | F-P | Header như #001<br>`{"status":true}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI `type: string`, A1 (ST-I8) | Medium |
| API3-AI-045 | EP | FR-18 | F-P | Header như #001<br>`{"status":null}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI (không có nullable), A1 (ST-I9) | Medium |
| API3-AI-046 | EP | FR-18 | F-P | Header như #001<br>`{"status":["confirmed"]}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending (không được tự ép kiểu thành "confirmed") | OpenAPI `type: string`, A1 (ST-I10) | Medium |
| API3-AI-047 | EP | FR-18 | F-P | Header như #001<br>`{"status":{"value":"confirmed"}}` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI `type: string`, A1 (ST-I11) | Medium |
| API3-AI-048 | EP | FR-18 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`Content-Type: application/json`<br>Không gửi body | 1. RB 2. PUT 3. RB | 400 | AS-ERR; RB = pending | OpenAPI `requestBody.required`, A1 (BD-I1) | Medium |
| API3-AI-049 | EP+Security+Schema | FR-18 | F-P | Header như #001<br>Body thô: `{"status": "confirmed"` | 1. RB 2. PUT 3. RB | 400 | AS-ERR; C-07 trọng tâm (SC-14, SCH-08); RB = pending | A1 (JSON hỏng), slide API tr.22 | High |
| API3-AI-050 | EP | FR-18 | F-P | Header như #001<br>Chạy data-driven: body `"confirmed"` và `["confirmed"]` | 1. RB 2. PUT ×2 3. RB | 400, 400 | AS-ERR; RB = pending | OpenAPI `type: object`, A1 (BD-I3) | Medium |
| API3-AI-051 | Security+Schema | SEC-02, FR-12 | F-P | `X-Student-Id: 23120229`<br>`Content-Type: application/json`<br>(không có `Authorization`)<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; `ErrorResponse` (SCH-03); RB = pending | SEC-02, FR-12(1), A3 (AU-I1, SC-04) | High |
| API3-AI-052 | Security | SEC-02, FR-12 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer ` (token rỗng)<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; RB = pending | A3 (AU-I2) | Medium |
| API3-AI-053 | Security | SEC-02, FR-12 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer abc.def.ghi`<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; RB = pending | A3, A13 (AU-I3, SC-05) | Medium |
| API3-AI-054 | Security | SEC-02, FR-12 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminTokenBadSig}}` (token admin bị sửa 1 ký tự ở chữ ký)<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; RB = pending | A3, A13 (AU-I4, SC-06) | High |
| API3-AI-055 | Security | SEC-02, SEC-03, FR-12 | F-P. Tạo `{{forgedToken}}` từ `{{userToken}}`: sửa payload `role` thành `"admin"`, giữ nguyên chữ ký | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{forgedToken}}`<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 (tuyệt đối không 200) | AS-ERR; RB = pending | SEC-03, A3 (leo quyền), S11.1 tr.9 (AU-I5, SC-08) | High |
| API3-AI-056 | Security+Schema | SEC-03, FR-12 | F-P. Đơn là đơn của chính user test | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{userToken}}`<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 403 | AS-ERR; `ErrorResponse` (SCH-04); RB = pending | FR-12(2), SEC-03, A3, slide API tr.17 (AU-I6, SC-01, OWASP API5) | High |
| API3-AI-057 | Security+State | SEC-03, FR-12, FR-10 | F-S (đơn của user test, admin đã đưa tới shipping). BLOCKED nếu RB ≠ shipping | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{userToken}}`<br>`Content-Type: application/json`<br>`{"status":"canceled"}` | 1. RB(shipping) 2. PUT 3. RB | 403 | AS-ERR; RB = shipping | FR-12, SEC-03, A3, FR-10 "User không được tự hủy" (SC-03) | High |
| API3-AI-058 | Security | SEC-03, FR-12 | F-P tạo bằng `{{user2Token}}` (đơn của user thứ hai). RB dùng R1 và R2 với token user 2 | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{userToken}}`<br>`Content-Type: application/json`<br>`{"status":"canceled"}` | 1. RB(pending) 2. PUT 3. RB | 403 | AS-ERR; RB = pending | FR-12, SEC-03, A3 (SC-02a) | Medium |
| API3-AI-059 | Security | SEC-05 | Ít nhất 2 đơn F-P đã có. Lấy SNAP | Header như #031<br>Path data-driven: `1%20OR%201%3D1`, `1'--`, `1%3B%20DROP%20TABLE%20orders`<br>`{"status":"confirmed"}` | 1. SNAP 2. PUT ×3 3. SNAP | 400 (chấp nhận 404) mỗi lần | AS-ERR; C-07 (không có lỗi SQL); SNAP sau **giống hệt** SNAP trước | SEC-05, A5, A1, S11.1 tr.8 (SC-11) | High |
| API3-AI-060 | Security+EP | SEC-05, SEC-04 | F-P và SNAP | Header như #001<br>Data-driven: `{"status":"confirmed' OR '1'='1"}`, `{"status":"confirmed'; DROP TABLE orders;--"}`, `{"status":"<script>alert(1)</script>"}` | 1. SNAP 2. PUT ×3 3. RB 4. SNAP | 400 mỗi lần | AS-ERR; RB = pending; C-15, C-16 (payload không được lưu) | OpenAPI enum, A1, SEC-05; SEC-04 gián tiếp (SC-12) | Medium |
| API3-AI-061 | Security+EP | FR-18 | F-P. Ghi `total_amount` trước. Có user thứ hai (id `{{user2Id}}`) | Header như #001<br>`{"status":"confirmed","user_id":{{user2Id}},"total_amount":1,"id":999999}` | 1. RB 2. PUT 3. RB 4. R2 bằng `{{userToken}}` | 200 | AS-OK; RB = confirmed. C-14 (`total_amount` không đổi) và việc R2 của user test vẫn đọc được đơn là **quan sát**, chờ U-05 | spec §6.2, OpenAPI (không cấm trường thừa); phần trường khác: chưa có oracle (ST-V6, SC-13, OWASP API3) | Medium |
| API3-AI-062 | Security | SEC-02, FR-02 | F-P | `X-Student-Id: 23120229`<br>`Authorization: {{adminToken}}` (không có `Bearer`)<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; RB = pending | FR-02 (định dạng `Bearer`), A3. Oracle yếu (AU-I7) | Low |
| API3-AI-063 | EP | FR-18 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`Content-Type: text/plain`<br>Body thô `{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | [Quan sát] ghi mã nhận được | Tối thiểu: không 5xx, C-07. Ghi lại RB | chưa có oracle (OpenAPI chỉ khai báo application/json, không có 415) (CT-I1) | Low |
| API3-AI-064 | EP | FR-18 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>(không có `Content-Type`)<br>Body thô `{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | [Quan sát] ghi mã nhận được | Tối thiểu: không 5xx, C-07. Ghi lại RB | chưa có oracle (CT-I2) | Low |
| API3-AI-065 | Security | SEC-03, FR-12 | Có `{{nxId}}` | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{userToken}}`<br>`Content-Type: application/json`<br>`PUT /api/admin/orders/{{nxId}}/status`<br>`{"status":"confirmed"}` | 1. PUT | [Quan sát] 403 hoặc 404; không được 200 | Tối thiểu: không 200, không 5xx, C-07 | chưa có oracle về thứ tự ưu tiên giữa A3 và A1 (SC-02b) | Low |
| API3-AI-066 | EP | FR-18 | F-P | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`Content-Type: application/json; charset=utf-8`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 200 | AS-OK; RB = confirmed | OpenAPI application/json (cùng media type). Oracle yếu (CT-V2) | Low |
| API3-AI-067 | Schema | FR-18 | Có ít nhất 1 đơn (F-P) | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{adminToken}}`<br>`GET /api/admin/orders` | 1. GET | 200 | C-02, C-03; body là mảng `AdminOrder`; mỗi phần tử có `id` integer, `status` ∈ OrderStatus, `total_amount` number (C-10). Smoke-call cho fixture | OpenAPI `AdminOrder`/`Order`, A8, spec §6.2, slide API tr.8 (SCH-06) | Medium |
| API3-AI-068 | Schema | FR-11 | F-P của user test | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{userToken}}`<br>`GET /api/orders/{{orderId}}` | 1. GET | 200 | C-02, C-03; body theo `Order` (`id`, `status`=pending, `total_amount` đúng kiểu) (C-12) | OpenAPI `Order`, spec §4.5, FR-11, A8 (SCH-07) | Medium |
| API3-AI-069 | Security | FR-18 | F-P | Header như #001<br>`{"status":"<chuỗi 1 MB ký tự 'a'>"}` | 1. RB 2. PUT 3. RB | [Quan sát] mong 400 nếu request được xử lý | Tối thiểu: không 5xx, C-07; ghi lại RB | chưa có oracle về giới hạn kích thước (OWASP API4, SC-17) | Low |
| API3-AI-070 | Security | SEC-02, SEC-03 | F-P. Tạo `{{noneToken}}`: header `{"alg":"none","typ":"JWT"}`, payload lấy từ `{{userToken}}` với `role:"admin"`, phần chữ ký rỗng | `X-Student-Id: 23120229`<br>`Authorization: Bearer {{noneToken}}`<br>`Content-Type: application/json`<br>`{"status":"confirmed"}` | 1. RB 2. PUT 3. RB | 401 | AS-ERR; RB = pending | A3 (token không hợp lệ), SEC-03 (SC-09) | Low |

## 2. Thống kê

**Theo kỹ thuật chính** (phần trước dấu `+`):

| Kỹ thuật | Case | Số case |
|---|---|---|
| State | #001–#030 | 30 |
| EP | #034, #035, #037–#050, #063, #064, #066 | 19 |
| Security | #051–#062, #065, #069, #070 | 15 |
| BVA | #031, #032, #033, #036 | 4 |
| Schema | #067, #068 | 2 |
| **Tổng** | | **70** |

Có 10 case gắn thêm assertion schema riêng làm kỹ thuật phụ `+Schema`: #001, #031, #037, #049, #051, #056 (SCH-01 đến SCH-05, SCH-08), cùng #067, #068 (SCH-06, SCH-07). Ngoài ra, mọi case đều mang bộ assertion `AS-OK` hoặc `AS-ERR`.

**Theo priority:**

| Priority | Case | Số case |
|---|---|---|
| High | #001–#005, #015, #020, #022, #026, #031, #049, #051, #054, #055, #056, #057, #059 | 17 |
| Low | #036, #041, #062–#066, #069, #070 | 9 |
| Medium | Còn lại | 44 |

**Theo FR/SEC** (một case có thể mang nhiều tag):

| Tag | Số case |
|---|---|
| FR-18 | 56 |
| FR-10 | 31 |
| FR-12 | 9 |
| SEC-02 | 7 |
| SEC-03 | 6 |
| SEC-05 | 2 |
| SEC-04 | 1 |
| FR-11 | 1 |
| FR-02 | 1 |

**Case quan sát** (không chấm pass/fail): **4** case là #063, #064, #065, #069. Ngoài ra #061 có phần quan sát (C-14, chủ đơn) trong khi mã 200 và `status` vẫn được chấm.

**Độ phủ:**
- Bảng trạng thái 5×5 phủ đủ 25/25 cặp (#001–#025).
- Chuyển hợp lệ (0-switch) phủ 5/5.
- 1-switch trên các cạnh hợp lệ phủ 3/3 (#026, #027).
- Các lớp ở bước 1 đều được phủ, trừ những mục ghi ở phần 3.
- Contract: C-01 đến C-17 đều được gắn qua `AS-OK`, `AS-ERR`, `SNAP` và `RB`.

## 3. Không đưa vào bảng

| Ý tưởng | Nguồn | Lý do không đưa vào |
|---|---|---|
| XS-I1: thiếu `X-Student-Id` | Bước 1 | Header này là yêu cầu của đề HW06, không thuộc spec SUT, nên chưa có oracle. Yêu cầu bước 5 cũng bắt mọi request luôn có header này. |
| PATH-03: P→X rồi X→C | Bước 2 | Trùng với #022 (F-X dựng bằng T4, bước chính là X→C) |
| PATH-04: …→D rồi D→X | Bước 2 | Trùng với #020 |
| PATH-08: gửi lặp lại cùng yêu cầu | Bước 2 | Trùng với #010 (C→C) |
| ID biên LB = `1` | Bước 1 | Kết quả phụ thuộc dữ liệu seed, spec không nêu, nên chưa có oracle cố định. Đã thay bằng id của fixture. |
| `id` dạng `01`, ` 1`, `1e0` | Bước 1 | Spec và OpenAPI không nói về chuẩn hóa id, nên chưa có oracle |
| Tách lớp theo chủ đơn (đơn của admin hay của user) | Bước 1 | FR-18 cho admin quản lý đơn của mọi user, nên không có oracle xử lý khác nhau theo chủ đơn |
| SC-15: security header, `X-Powered-By` | Bước 3 | SRS không yêu cầu, nên chưa có oracle |
| SC-16: đổi method POST/PATCH/DELETE trên cùng path | Bước 3 | Spec chỉ định nghĩa PUT, nên chưa có oracle (OWASP API9) |
| Token hết hạn | Bước 1, 3 | Theo A13 không thiết kế case này (JWT không có `exp`) |
| OWASP API1, API6, API7, API10 | Bước 3 | API1 N/A vì admin được phép thao tác mọi đơn. API6 đã phủ bằng 25 cặp và các PATH. API7 và API10 N/A. |
| SEC-01, SEC-06, SEC-07 | Bước 3 | Không áp dụng cho API này. C-08 được giữ làm quan sát chung. |
| 409 làm case riêng (SCH-09) | Bước 4 | Không cần case riêng. Đã xử lý bằng "chấp nhận 409" cùng C-09, và C-05 chạy trên 409 nếu gặp (U-02). |
| C-13: R1 lệch R2 làm case riêng | Bước 2, 4 | Không có oracle phân xử, nên chỉ quan sát trong mọi case có RB |

**Câu hỏi mở chuyển từ các bước trước** (SV cần quyết trước khi chạy):
- **Bước 2:** cặp trùng P→P, C→C, S→S có chấp nhận 409 không; dựng F-X bằng T4 hay API2.
- **Bước 4:** U-01, U-02, U-04, U-05.

Nếu SV chọn khác mặc định đang dùng, cần chỉnh cột Expected tương ứng của #006, #010, #014, #061 và bộ `AS-OK`/`AS-ERR`.

## Tệp đã đọc ở bước này

Không đọc thêm. Bước này dùng lại nội dung đã đọc ở bước 1:
- `D:/KI7/testing/eshop-sut/api_specification.md`
- `D:/KI7/testing/eshop-sut/README.md`
- `D:/KI7/testing/HW06/openapi/openapi.yaml`
- `D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`
- `D:/KI7/testing/HW06/docs/slide-notes.md`
