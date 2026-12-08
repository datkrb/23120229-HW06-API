# API 3 `PUT /api/admin/orders/:id/status` — Bản AI đầu, bước 3: Ma trận security

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:20:20+07:00 → output 2026-12-08T12:21:39+07:00 |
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
2. Ma trận OWASP API Security Top 10 (2023: API1 … API10) áp dụng cho API admin đổi trạng thái: Áp dụng / N/A + lý do.
3. Kịch bản cụ thể, tối thiểu xem xét: user thường (token role `user`) gọi API admin (FR-12, SEC-03, A3 → 403), BFLA, token rác/sai chữ ký/thiếu token (A3, A13), token giả mạo role (sửa payload `role` mà không ký lại), admin đổi trạng thái đơn không tồn tại, path injection (SQLi trong `:id`), giá trị `status` dạng injection, mass assignment qua body (`user_id`, `total_amount`), lộ thông tin trong lỗi. Với mỗi kịch bản: request cụ thể, expected, nguồn oracle; không có oracle ghi rõ và đề xuất kiểm tra dạng quan sát.
4. Liệt kê kịch bản sẽ thành case ở bước 5 (ưu tiên) và kịch bản chỉ ghi chú.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 3/5 — Ma trận security cho `PUT /api/admin/orders/:id/status`

Các mã lớp như AU-I*, ID-I*, ST-* tham chiếu bước 1. Các mã như ST-XY, PATH-* tham chiếu bước 2.

**Giá trị hợp lệ chuẩn.** Mọi kịch bản chỉ thay đúng một yếu tố đang xét. Các tham số còn lại giữ như bước 1: token admin (P-ADM), có `X-Student-Id`, `Content-Type: application/json`, một đơn mới ở `pending` (F-P), body `{"status":"confirmed"}`.

**Read-back** dùng R1 (`GET /api/admin/orders`, token admin) và R2 (`GET /api/orders/:id`, token chủ đơn), như bước 2.

**Oracle chung cho mọi phản hồi lỗi:**
- Body đúng shape `ErrorResponse`, tức có `error` hoặc `message` là chuỗi không rỗng (A2).
- Không lộ stack trace (A1, slide API tr.22).
- Read-back cho thấy trạng thái đơn không đổi.

## 1. Ma trận SEC-01…SEC-07 cho API này

| SEC | Yêu cầu (tóm tắt) | Mức áp dụng | Lý do | Cách quan sát | Expected | Nguồn oracle |
|---|---|---|---|---|---|---|
| SEC-01 | Mật khẩu không lưu plaintext | **N/A**, chỉ có một quan sát gián tiếp | API này không đọc và không ghi mật khẩu. Phản hồi thành công và lỗi đều không trả thông tin user. | Quét body phản hồi (cả 200 lẫn lỗi) tìm khóa `password` hoặc `reset_token` | Không có các khóa này. **Chưa có oracle** cho shape phản hồi của API3 vì spec không ghi; đây chỉ là quan sát. | SEC-01, SEC-07 (gián tiếp) |
| SEC-02 | API bảo mật phải yêu cầu JWT hợp lệ | **Áp dụng** | Đây là API admin có thay đổi dữ liệu | Gọi không token, token rỗng, token rác, token sai chữ ký | 401 và trạng thái không đổi | SEC-02, FR-12(1), A3, A13 |
| SEC-03 | Phải kiểm `role = 'admin'` trong token | **Áp dụng (trọng tâm)** | Đây là API `/api/admin/*` | Dùng token user hợp lệ; dùng token giả mạo `role` | Token user hợp lệ trả 403. Token giả mạo trả 401. Trạng thái không đổi trong cả hai trường hợp. | SEC-03, FR-12(2), A3 |
| SEC-04 | Escape dữ liệu khi hiển thị trên UI | **Gián tiếp** | API này chỉ ghi `status`, giá trị bị enum ràng buộc. Nếu payload HTML lọt qua và được lưu vào DB thì sẽ có nguy cơ XSS ở Web Admin (FR-18). Việc render UI nằm ngoài phạm vi kiểm qua API. | Gửi `status` chứa HTML, rồi read-back | 400, payload không được lưu. Read-back giữ trạng thái cũ. | OpenAPI enum + A1 (chặn ở API); SEC-04 là lý do rủi ro |
| SEC-05 | Truy vấn DB phải dùng parameterized query | **Áp dụng** | Cả `:id` và `status` đều đi vào câu truy vấn | Gửi payload SQLi ở `:id` và ở `status`. Chụp snapshot toàn bộ đơn qua R1 trước và sau lời gọi. | 400 (với `:id` chấp nhận 404). Snapshot của **mọi** đơn không đổi. Không có lỗi SQL trong body. | SEC-05, A5, A1, OpenAPI enum; S11.1 tr.8 |
| SEC-06 | API cập nhật hồ sơ không cho đổi `role` | **N/A** | SEC-06 nói riêng về API hồ sơ. Hiện tượng tương tự (mass assignment) được xét ở OWASP API3, kịch bản SC-13. | — | — | — |
| SEC-07 | OTP đủ entropy, có hạn, dùng một lần | **N/A** | API này không liên quan OTP | — | — | — |

## 2. Ma trận OWASP API Security Top 10 (2023)

| Mã | Tên | Mức áp dụng | Lý do | Kịch bản |
|---|---|---|---|---|
| API1 | Broken Object Level Authorization (BOLA) | **N/A theo nghĩa cổ điển**, có một ghi chú | Admin được phép thao tác đơn của **mọi** user (FR-18), nên không có ranh giới quyền theo từng đối tượng với admin. Đơn hợp lệ được hiểu là "đơn của user bất kỳ" (bước 1). Khi user thường đụng tới đơn của người khác thì chức năng đã bị chặn ở mức function (API5), nên được kiểm ở đó. | SC-02 (ghi chú) |
| API2 | Broken Authentication | **Áp dụng** | Cần kiểm việc xác minh JWT: không token, token rác, sai chữ ký, token giả mạo | SC-04 → SC-09 |
| API3 | Broken Object Property Level Authorization (mass assignment) | **Áp dụng, nhưng oracle yếu** | Body có thể mang thêm trường như `user_id`, `total_amount`, `id`. OpenAPI không cấm trường thừa. Spec §6.2 chỉ định nghĩa `status`. | SC-13 |
| API4 | Unrestricted Resource Consumption | **N/A cho thiết kế case** | SRS và spec không có yêu cầu về rate limit hay giới hạn kích thước body, nên **không có oracle** | SC-17 (ghi chú) |
| API5 | Broken Function Level Authorization (BFLA) | **Áp dụng (trọng tâm)** | Đây là chức năng admin; user thường không được gọi | SC-01, SC-02, SC-03 |
| API6 | Unrestricted Access to Sensitive Business Flows | **Gián tiếp** | Luồng nhạy cảm ở đây là state machine. Kiểu tấn công nhảy bước hoặc quay lui (S11.1 tr.9 "bỏ qua bước") đã được phủ bằng 20 cặp không hợp lệ và các PATH ở bước 2. Phần "chống tự động hóa hàng loạt" không có oracle. | Tham chiếu bước 2 |
| API7 | Server Side Request Forgery (SSRF) | **N/A** | API không nhận URL hay tài nguyên ngoài | — |
| API8 | Security Misconfiguration | **Áp dụng một phần** | Lộ stack trace hoặc lỗi DB trong phản hồi lỗi có oracle (A1). Security header và CORS thì SRS không yêu cầu, nên **không có oracle**. | SC-14 (case); SC-15 (ghi chú) |
| API9 | Improper Inventory Management | **N/A cho thiết kế case** | Thử các method khác trên cùng path (POST/PATCH/DELETE) hay các phiên bản API cũ đều không có oracle | SC-16 (ghi chú) |
| API10 | Unsafe Consumption of APIs | **N/A** | API không gọi dịch vụ bên thứ ba | — |

## 3. Kịch bản cụ thể

Ký hiệu: `PUT /api/admin/orders/{id}/status` viết tắt là `PUT …/{id}/status`.

| Mã | Kịch bản | Request cụ thể | Precondition | Expected | Nguồn oracle | Lớp ở bước 1/2 |
|---|---|---|---|---|---|---|
| SC-01 | User thường gọi API admin trên đơn của chính mình | `PUT …/{id F-P}/status`, `Authorization: Bearer <token P-USR>`, body `{"status":"confirmed"}` | P-USR là chủ đơn | **403**, body lỗi. Read-back vẫn `pending`. | FR-12(2), SEC-03, A3, slide API tr.17 | AU-I6 |
| SC-02 | User thường gọi API admin trên đơn của user khác, hoặc trên id không tồn tại | Gọi như SC-01. Thứ nhất với đơn của một user thứ hai (đăng ký qua `POST /api/register`, rồi tạo đơn theo F0). Thứ hai với P-NX (id không tồn tại). | User thứ hai và đơn của user đó | Với đơn của user khác: **403**, read-back không đổi (FR-12, A3). Với id không tồn tại: cả 403 (sai role) và 404 (không tồn tại) đều có căn cứ. Spec không nêu thứ tự ưu tiên, nên **chưa có oracle**. Kiểm dạng quan sát: ghi lại mã nhận được. Không được 200. | FR-12, A3; A1 | Ghi chú (biến thể của AU-I6) |
| SC-03 | User dùng API admin để vượt ràng buộc riêng của user: hủy đơn đang `shipping` | `PUT …/{id F-S}/status`, token P-USR, body `{"status":"canceled"}` | Đơn của P-USR được đưa tới `shipping` bằng admin (F-S) | **403**. Read-back vẫn `shipping`. Kịch bản này đối chiếu với FR-10 "User không được phép tự hủy" khi đơn ở `shipping`. | FR-12, SEC-03, A3, FR-10 | Case BFLA thứ hai |
| SC-04 | Không gửi token | Bỏ header `Authorization` | — | **401**, read-back không đổi | SEC-02, FR-12(1), A3 | AU-I1 |
| SC-05 | Token rỗng hoặc token rác | `Authorization: Bearer ` hoặc `Bearer abc.def.ghi` | — | **401** | A3, A13 | AU-I2, AU-I3 |
| SC-06 | Token sai chữ ký | Lấy token P-ADM, sửa một ký tự trong phần chữ ký | P-ADM | **401**, read-back không đổi | A3, A13 | AU-I4 |
| SC-07 | Sai scheme | `Authorization: <token P-ADM>` (không có `Bearer`) | P-ADM | 401 suy từ FR-02 và A3. **Oracle yếu.** | FR-02, A3 | AU-I7 (tùy chọn) |
| SC-08 | Token giả mạo role: sửa payload mà không ký lại | Decode base64url phần payload của token P-USR, đổi `role: "user"` thành `"admin"`, encode lại, giữ nguyên header và chữ ký | P-USR | **401**, tuyệt đối không được 200. Read-back không đổi. | SEC-03, A3 ("API3 role escalation"), S11.1 tr.9 | AU-I5 |
| SC-09 | Token `alg: none` mang role admin | Header `{"alg":"none","typ":"JWT"}`, payload lấy từ P-USR với `role: "admin"`, chữ ký rỗng | P-USR | 401 | A3 | Biến thể của AU-I5 (ghi chú) |
| SC-10 | Admin đổi trạng thái đơn không tồn tại | `PUT …/{P-NX}/status`, token P-ADM, body `{"status":"confirmed"}` | P-NX | **404**, body lỗi, không lộ stack trace. Snapshot R1 không có đơn mới nào được tạo. | A1, OpenAPI 404, slide API tr.9 | ID-I1 |
| SC-11 | SQL injection trong path `:id` | Token P-ADM, body `{"status":"confirmed"}`, các giá trị `:id` đã URL-encode: `1%20OR%201%3D1`, `1'--`, `1%3B%20DROP%20TABLE%20orders` | Chụp snapshot R1 (id → status của mọi đơn) trước khi gọi | **400**, chấp nhận 404 (A5). Snapshot sau **giống hệt** snapshot trước: không đơn nào đổi trạng thái, không mất đơn nào. Body không chứa thông báo lỗi SQL. | SEC-05, A5, A1, S11.1 tr.8 | ID-I5 mở rộng |
| SC-12 | Giá trị `status` dạng injection | Đơn F-P, token P-ADM. `status` lần lượt là `"confirmed' OR '1'='1"`, `"confirmed'; DROP TABLE orders;--"`, `"<script>alert(1)</script>"` | Snapshot R1 trước khi gọi | **400** (ngoài enum). Read-back đơn vẫn `pending`. Snapshot mọi đơn không đổi. Payload không được lưu. | OpenAPI enum, A1, SEC-05; SEC-04 (gián tiếp) | ST-I1 mở rộng |
| SC-13 | Mass assignment qua body | Đơn F-P, token P-ADM, body `{"status":"confirmed","user_id":<id user thứ hai>,"total_amount":1,"id":999999}` | Ghi lại `total_amount` và chủ đơn trước khi gọi | 200 và read-back `confirmed`: có oracle (spec §6.2, OpenAPI không cấm trường thừa). Việc `total_amount`, chủ đơn và `id` giữ nguyên thì **chưa có oracle trực tiếp**, chỉ là quan sát. Có thể chấm `total_amount` qua read-back theo A8. Chủ đơn quan sát qua R2: token user test vẫn đọc được đơn. | spec §6.2, OpenAPI; OWASP API3 (rủi ro) | ST-V6 |
| SC-14 | Lộ thông tin trong phản hồi lỗi | Ba lời gọi: JSON hỏng `{"status": "confirmed"`, `:id = abc`, và `status = 1` | F-P | Mã lần lượt là 400 / 400 (chấp nhận 404) / 400. Body là JSON lỗi (A2). Body **không** chứa dấu hiệu stack trace hay thông tin nội bộ, ví dụ dòng `at <hàm> (<file>.js:<dòng>)`, đường dẫn tuyệt đối, chuỗi lỗi DB như `SQLITE_`. | A1, A2, slide API tr.22 | BD-I2, ID-I5, ST-I7 |
| SC-15 | Header bảo mật và header lộ công nghệ | Quan sát header của bất kỳ phản hồi nào ở trên | — | **Chưa có oracle.** SRS không yêu cầu security header. Chỉ ghi nhận, ví dụ có `X-Powered-By` hay không (S11.1 tr.10). | — | Ghi chú |
| SC-16 | Đổi method trên cùng path | `POST`, `PATCH` hoặc `DELETE` tới `/api/admin/orders/{id}/status` bằng token P-USR và bằng token P-ADM | F-P | **Chưa có oracle.** Spec chỉ định nghĩa PUT. Quan sát rằng trạng thái không đổi. | — | Ghi chú |
| SC-17 | Body rất lớn | `{"status":"<chuỗi 1 MB>"}` | F-P | **Chưa có oracle** cho giới hạn kích thước. Theo enum thì nếu được xử lý phải trả 400 (A1). Quan sát rằng không có 5xx hay stack trace. | A1 (một phần) | Ghi chú |

## 4. Phân loại cho bước 5

### 4.1 Kịch bản sẽ thành case (theo thứ tự ưu tiên)

| Ưu tiên | Kịch bản | Lý do |
|---|---|---|
| 1 | SC-01 (user gọi API admin, trả 403) | Lõi của SEC-03 và FR-12, OWASP API5 |
| 2 | SC-08 (giả mạo `role` mà không ký lại) | Leo quyền, kiểm việc xác minh chữ ký (A3) |
| 3 | SC-04 (không token) | SEC-02 |
| 4 | SC-06 (sai chữ ký) | A3, A13 |
| 5 | SC-05 (token rác) | A3, A13. Có thể gộp token rỗng vào làm biến thể data-driven. |
| 6 | SC-03 (user hủy đơn `shipping` qua API admin) | BFLA kết hợp vượt ràng buộc FR-10 |
| 7 | SC-11 (SQLi ở `:id`, kèm snapshot) | SEC-05 |
| 8 | SC-12 (injection ở `status`, kèm snapshot) | SEC-05, SEC-04 gián tiếp |
| 9 | SC-10 (admin, id không tồn tại, 404) | A1 |
| 10 | SC-14 (không lộ stack trace) | A1. Đề xuất **gộp làm assertion chung** cho mọi case âm, cộng một case riêng với JSON hỏng (BD-I2). |
| 11 | SC-13 (mass assignment) | Thành case nhưng **chỉ chấm** `status` và `total_amount` (A8). Phần chủ đơn và `id` ghi là quan sát. |

### 4.2 Kịch bản chỉ ghi chú (quan sát, không chấm pass/fail)

- **SC-02 với id không tồn tại:** chưa rõ 403 hay 404 được ưu tiên. Riêng phần "đơn của user khác trả 403" có thể gộp vào SC-01 làm biến thể nếu SV muốn.
- **SC-07:** oracle yếu. **SC-09:** là biến thể của SC-08.
- **SC-15, SC-16, SC-17:** chưa có oracle.
- **Kiểm tra gián tiếp theo SEC-01 và SEC-07:** phản hồi không chứa `password` hay `reset_token`.
- **OWASP không áp dụng:** API1, API4, API7, API9, API10. API6 đã được phủ ở bước 2.

### 4.3 Câu hỏi mở cho SV

1. **SC-02:** user thường gọi trên id không tồn tại thì nên mong đợi 403 hay 404?
2. **SC-13:** có muốn nâng "trường thừa không làm đổi dữ liệu khác" thành oracle không?
3. **SC-14:** có chấp nhận dùng danh sách mẫu chuỗi (stack frame `.js:`, `SQLITE_`, đường dẫn tuyệt đối) làm cách kiểm tự động việc "không lộ stack trace" không?

## Tệp đã đọc ở bước này

Không đọc thêm. Bước này dùng nội dung của 5 tệp đã đọc ở bước 1:
- `D:/KI7/testing/eshop-sut/api_specification.md`
- `D:/KI7/testing/eshop-sut/README.md`
- `D:/KI7/testing/HW06/openapi/openapi.yaml`
- `D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`
- `D:/KI7/testing/HW06/docs/slide-notes.md`
