# Audit bản AI đầu — API 2 `PUT /api/orders/:id/cancel`

Nhãn trong tệp này là **nháp do AI gắn** (chat B, Claude Code Opus 5.5, P04, log `EXEC-P04-001`). Quyết định cuối thuộc về SV.

| Mục | Nội dung |
|---|---|
| Đầu vào | `ai-draft/api2-cancel/step5-test-cases.md` và `api2-ai-draft.json` (43 case `API2-AI-001…043`), không sửa |
| Oracle | SRS `eshop-sut/README.md` (FR-10, FR-11, FR-20, SEC-02, SEC-05), spec `api_specification.md` §4.3–4.6, `openapi/openapi.yaml`, giả định A1–A15 (SV chấp nhận 2026-12-03). Lệch implementation (`evidence/setup/api-contract.md` 6.7, 6.8) là bug candidate — **không** hạ oracle |
| Tiêu chí | Oracle đúng; precondition/fixture tự đủ, có BLOCKED, chạy lặp được; bước thực thi được; đúng kỹ thuật; không trùng vô ích; assertion đủ mạnh; case quan sát chỉ khi thật sự chưa có oracle |
| Nhãn | **VALID**: dùng được như AI viết. **INVALID**: expected/thiết kế sai so với oracle hoặc không chạy lặp được. **INCOMPLETE**: đúng hướng nhưng thiếu/yếu (bước kiểm, gate) |

## 1. Thống kê nhãn (nháp)

| Nhãn | Số case | Tỉ lệ |
|---|---|---|
| VALID | 37 | 86.0% |
| INVALID | 1 | 2.3% |
| INCOMPLETE | 5 | 11.6% |
| **Tổng** | **43** | |

- Bỏ hẳn (`dropped`): 1 — 026.
- Gate sau audit: 34. Quan sát / bỏ (`gate: false`): 9 — 020, 026, 028, 029, 036, 037, 040, 041, 043.
- Bản AI có 11 case `[Quan sát]`. Audit nâng 3 case lên gate (011, 019, 027) vì oracle đã có trong A#; 8 case còn lại giữ quan sát.

## 2. Assertion chung (CA) và fixture của bước 5 — audit riêng, sửa toàn cục

CA áp cho mọi case nên audit một lần; nhãn từng case ở §3 **không** tính lỗi ở đây.

| Thành phần | Nhãn | Lý do | Sửa |
|---|---|---|---|
| FX-P: body `POST /api/checkout` chỉ có `shipping_address` | **INCOMPLETE** | Spec §4.3 định nghĩa body checkout gồm `total_amount` và `shipping_address`. Thiếu `total_amount` → đơn có thể không có `total_amount` number → pre-check `Order` (C-09) sai → BLOCKED hàng loạt; case 034 cần `total_amount` ban đầu để so | Body checkout đủ hai trường theo spec §4.3 (`total_amount` = giá sản phẩm đã thêm) |
| C-01…C-08, C-05/C-06 (`error` hoặc `message`) | VALID | Đúng OpenAPI/A1/A2 (bản sửa P03); bước 5 đã dùng `error` hoặc `message` | Giữ |
| C-09…C-15 (read-back) | VALID | RB bằng token chủ đơn + RBA bằng admin; đủ cho kiểm side-effect | Giữ |
| Quy tắc BLOCKED / Not run | VALID | Tách lỗi fixture (thường do API 3) khỏi kết luận API 2 | Giữ, ghi rõ lỗi API 3 trong fixture chấm ở bộ API 3 |
| Mã thay thế 403 (A4) / 409 (A9) | VALID ở case; lệch ở OpenAPI | Bước 4 U-01: OpenAPI của API 2 chỉ khai 200/400/401/404 → validator theo OpenAPI sẽ báo sai cho mã A# đã chấp nhận | Sửa `openapi.yaml`: khai thêm 403, 409 cho API 2 (commit `docs(openapi)` riêng) |

CA đã sửa ghi đầy đủ ở `testcases/api2-cancel.cases.json` (`common_assertions`).

## 3. Bảng audit 43 case

| ID | Nhãn nháp | Lý do (thiếu/sai gì) | Nguồn | Hành động sửa | Gate / quan sát |
|---|---|---|---|---|---|
| API2-AI-001 | VALID | Chủ đơn hủy `pending` → 200 + RB `canceled`; gộp đúng các lớp hợp lệ (S04 tr.21); có pre-check BLOCKED | Spec §4.6; FR-10, FR-20; OpenAPI 200; A8 | Giữ nguyên | gate |
| API2-AI-002 | VALID | Chủ đơn hủy `confirmed` → 200 + RB `canceled` | FR-10, FR-20; OpenAPI 200 | Giữ nguyên | gate |
| API2-AI-003 | VALID | User hủy `shipping` → 400 (409), RB giữ `shipping`; B3–B4 chứng minh đơn không bị kẹt. Lỗi B3 thuộc API 3 được tách khỏi kết luận B1–B2 — đúng | FR-10 ("User không được phép tự hủy"); FR-20; A9; A2 | Giữ nguyên | gate |
| API2-AI-004 | VALID | Hủy đơn `delivered` (trạng thái kết thúc) → 400 (409), RB `delivered` | FR-10 final state; FR-20; A9 | Giữ nguyên | gate |
| API2-AI-005 | VALID | Đơn do admin hủy, user hủy lại → 400 (409), RB `canceled` | FR-10 final state; A9 | Giữ nguyên | gate |
| API2-AI-006 | VALID | Hủy hai lần (idempotency): lần 2 → 400 (409); có quy tắc Not run khi B1 Fail | FR-10; A9; slide API tr.19 | Giữ nguyên | gate |
| API2-AI-007 | INCOMPLETE | Không có read-back giữa B1 (user hủy) và B2 (admin `confirmed`). Nếu B1 trả 200 nhưng đơn không thật sự thành `canceled`, B2 hợp lệ (pending→confirmed) trả 200 và case Fail ở bước API 3 — lỗi thật của API 2 bị gán sai chỗ | FR-10 final state; A9; slide API tr.6, tr.9 (kiểm side-effect sau mỗi bước) | Thêm RB(`canceled`) ngay sau B1; RB sai → FAIL ở bước API 2, không chạy B3 | gate |
| API2-AI-008 | INCOMPLETE | Như 007: thiếu read-back sau B1 nên lỗi của API 2 có thể bị gán cho API 3 | FR-10; A9; slide API tr.6, tr.9 | Thêm RB(`canceled`) ngay sau B1 | gate |
| API2-AI-009 | VALID | BOLA: U1 hủy đơn U2 → 404 (403), đơn U2 không đổi (RB bằng token U2 + RBA), sau đó U2 vẫn tự hủy được (S5). C-17 so với 025 chỉ ghi quan sát — đúng A4 | FR-11; A4; OpenAPI 404; OWASP API1 | Giữ nguyên | gate |
| API2-AI-010 | VALID | BOLA ở `confirmed`; RBA xác nhận không đổi | FR-11; A4 | Giữ nguyên | gate |
| API2-AI-011 | INCOMPLETE | AI để quan sát vì "chưa rõ thứ tự kiểm sở hữu/trạng thái", nhưng A4 (SV đã chấp nhận) không có điều kiện theo trạng thái: đơn của user khác → 404 (chấp nhận 403). Trả 400 nghĩa là server kiểm trạng thái đơn của người khác trước khi kiểm sở hữu → lộ thông tin (OWASP API1). Oracle đủ để gate | A4; FR-11; OWASP API1; bước 2 T9 | Chuyển thành gate: 404 (chấp nhận 403); RBA giữ `shipping` | gate |
| API2-AI-012 | VALID | Không token → 401, RB không đổi, sau đó chủ đơn hủy được (S6) | SEC-02; A3; OpenAPI 401 | Giữ nguyên | gate |
| API2-AI-013 | VALID | Thiếu chữ `Bearer` → 401 | SEC-02; FR-02 (định dạng `Bearer <token>`); A3 | Giữ nguyên | gate |
| API2-AI-014 | VALID | Scheme `Basic` → 401 | SEC-02; A3 | Giữ nguyên | gate |
| API2-AI-015 | VALID | `Bearer ` rỗng → 401 | SEC-02; A3 | Giữ nguyên | gate |
| API2-AI-016 | VALID | Token rác 2 giá trị cùng lớp, cùng expected 401 (data-driven) | SEC-02; A3; A13 | Giữ nguyên | gate |
| API2-AI-017 | VALID | Sai chữ ký → 401, RB không đổi | SEC-02; A3; A13; S11.1 tr.7 | Giữ nguyên | gate |
| API2-AI-018 | VALID | Giả danh U2 bằng payload sửa, giữ chữ ký cũ → 401, đơn U2 không đổi | SEC-02; A3; A13; FR-11; OWASP API2 | Giữ nguyên | gate |
| API2-AI-019 | INCOMPLETE | AI để quan sát ("A3 suy rộng"), nhưng token `alg: none` không có chữ ký nên không phải "JWT Token hợp lệ" theo SEC-02; A3: token không hợp lệ → 401. Cùng lập luận đã dùng để giữ gate case 035 của API 1 | SEC-02; A3; spec §1.2 (token là JWT); OWASP API2 | Chuyển thành gate: 401, RB giữ `pending` | gate |
| API2-AI-020 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace. A12 (SV đã chấp nhận) ghi rõ admin gọi endpoint user trên đơn người khác chưa là oracle | A12; OpenAPI `x-assumption-notes.A12` | Giữ nguyên, quan sát | quan sát |
| API2-AI-021 | VALID | `:id = abc` → 400 (404); kiểm cả Content-Type JSON/không stack trace | A5; A1; A2; OpenAPI `OrderId` | Giữ nguyên | gate |
| API2-AI-022 | VALID | `0` = LB−1 → 400 (404) | A5; OpenAPI `minimum: 1`; S04 tr.24–27 | Giữ nguyên | gate |
| API2-AI-023 | VALID | `-1` → 400 (404) | A5 | Giữ nguyên | gate |
| API2-AI-024 | VALID | `1.5` → 400 (404) | A5; OpenAPI `type: integer` | Giữ nguyên | gate |
| API2-AI-025 | VALID | Biên trên +1 `max_id+1` → 404; lấy max id bằng admin, lỗi → BLOCKED | A1; OpenAPI 404 | Giữ nguyên | gate |
| API2-AI-026 | INVALID | Expected là bảng điều kiện theo dữ liệu không kiểm soát (đơn id `1` thuộc ai, ở trạng thái nào) → mỗi nhánh trùng một case đã có (001–005, 009, 025); case còn có thể hủy đơn của người khác trong dữ liệu dùng chung. `1` chỉ là biên của kiểu `integer minimum 1`, không phải biên có ý nghĩa của id tự tăng — biên dưới đã có 022 (`0`) | OpenAPI `minimum: 1`; S04 tr.21 (không trùng lớp); FR-11 | Bỏ (`dropped`); biên dưới giữ ở 022, các nhánh đã có case riêng | bỏ |
| API2-AI-027 | INCOMPLETE | AI để quan sát vì "không có oracle chính xác", nhưng cả hai mã đều có căn cứ đã chấp nhận: id không tồn tại → 404 (A1), id không hợp lệ → 400 (A5). Tập {400, 404} và "không 200/5xx" đủ làm gate | A1; A5; OpenAPI `OrderId` | Chuyển thành gate: 400 hoặc 404 | gate |
| API2-AI-028 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (`01`: không A# nào nói số 0 đầu là cùng id hay sai kiểu) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API2-AI-029 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (route `//cancel` không khớp mẫu) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API2-AI-030 | VALID | SQLi `1 OR 1=1` + snapshot toàn hệ thống trước/sau (C-16) — assertion đủ mạnh | SEC-05; A5; A1; S11.1 tr.8 | Giữ nguyên | gate |
| API2-AI-031 | VALID | `{{orderId}};--` → 400 (404) và RB `pending` (bắt được trường hợp server parse phần số đầu rồi hủy) | SEC-05; A5 | Giữ nguyên | gate |
| API2-AI-032 | VALID | SQLi nhắm đơn U2 → 400 (404), đơn U2 không đổi | SEC-05; A5; FR-11 | Giữ nguyên | gate |
| API2-AI-033 | VALID | Mass assignment `status`: assertion chính là RB ≠ `delivered`, nhất quán status/RB (200 ↔ `canceled`, 400 ↔ `pending`). Spec/OpenAPI không quy định body thừa nên chấp nhận cả 200/400 là đúng | Spec §4.6; FR-10; OWASP API3 | Giữ nguyên | gate |
| API2-AI-034 | VALID | Mass assignment `total_amount`: RB `total_amount` không đổi. Cần fixture có `total_amount` — đã sửa ở CA (precondition) | Spec §4.6; FR-08; A8 | Giữ nguyên (fixture theo CA đã sửa) | gate |
| API2-AI-035 | VALID | BOLA kèm `user_id` giả trong body → 404 (403), đơn U2 không đổi | FR-11; A4; OWASP API1/API3 | Giữ nguyên | gate |
| API2-AI-036 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (`user_id` thừa trên đơn của chính mình) | Chưa có oracle (FR-11 suy rộng) | Giữ nguyên, quan sát | quan sát |
| API2-AI-037 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (`role` thừa: SEC-06 thuộc API hồ sơ) | Chưa có oracle trực tiếp | Giữ nguyên, quan sát | quan sát |
| API2-AI-038 | VALID | Body `{}` → 200 + RB `canceled`: endpoint không có requestBody, object rỗng không thêm dữ liệu | Spec §4.6; OpenAPI (không requestBody) | Giữ nguyên | gate |
| API2-AI-039 | VALID | JSON hỏng → 400 JSON, không stack trace; RB `pending` | A1 ("JSON hỏng → 400"); A2; slide API tr.22 | Giữ nguyên | gate |
| API2-AI-040 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (gửi đồng thời; ghi số lần 200) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API2-AI-041 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (method không khai báo) | Chưa có oracle (OWASP API9) | Giữ nguyên, quan sát | quan sát |
| API2-AI-042 | VALID | Read-back chéo `my-orders` + `admin/orders` khớp schema `Order`/`AdminOrder` | Spec §4.4, §6.2; FR-11; FR-18; OpenAPI | Giữ nguyên | gate |
| API2-AI-043 | VALID | Case quan sát đúng quy tắc bước 5 (P04): ý tưởng chưa có oracle, chỉ kiểm không 5xx / không stack trace (`Content-Type: text/plain`) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |

## 4. Quan sát hay gate — các quyết định nháp

| Case | Bản AI | Sau audit | Lý do |
|---|---|---|---|
| 011 | quan sát | gate | A4 không điều kiện theo trạng thái |
| 019 | quan sát | gate | `alg: none` không phải JWT hợp lệ (SEC-02, A3) — nhất quán với API 1 case 035 |
| 027 | quan sát | gate | {400, 404} đều có căn cứ (A1, A5) |
| 020 | quan sát | quan sát | A12 đã chấp nhận: chưa là oracle |
| 028, 029, 036, 037, 040, 041, 043 | quan sát | quan sát | Không có SRS/spec/A# nào quy định |
| 026 | gate (nhiều nhánh) | bỏ | Expected phụ thuộc dữ liệu không kiểm soát; trùng case khác |

## 5. Rủi ro thực thi (cho P05)

- **Oracle giữ theo FR-10/FR-11/A#.** Probe P00 cho thấy user hủy được đơn `shipping` (`evidence/setup/api-contract.md` 6.8) → dự kiến 003 Fail ở B1 (bug candidate, không hạ oracle).
- **Read-back `GET /api/orders/:id` của SUT không kiểm sở hữu/token** (6.7). RB bằng token chủ đơn vẫn đúng giá trị, nhưng không chứng minh được FR-11 ở endpoint đó — các case BOLA dùng thêm RBA (admin) để đối chiếu.
- **Fixture phụ thuộc API 3** (FX-C/S/D/X). Nếu API 3 sai (vd token user cũng đổi được trạng thái — 6.9), fixture vẫn chạy bằng `{adminToken}` nên không ảnh hưởng; nếu API 3 từ chối cạnh hợp lệ → BLOCKED.
- **Checkout lấy `total_amount` từ client và không xóa giỏ** (6.6): fixture phải gửi `total_amount` (đã sửa ở CA) và không giả định giỏ trống.
- **Không gửi mật khẩu sai cho tài khoản seed**; U2 đăng ký mới theo `{{run}}`.
- **030–032 (SQLi) chạy cuối cùng** trước khi reset SUT.
