# Audit OpenAPI bản AI đầu (`openapi.ai-draft.yaml`) — P01

- Ngày 2026-12-03 (Asia/Saigon). Người audit: **AI** (Claude Code, Opus 5.5, chat thực hiện B, log `EXEC-P01-001`). Đây là **audit nháp của AI**; human review của SV chưa có (xem `review/p01-student-checklist.md`).
- Đối tượng: `openapi/openapi.ai-draft.yaml` (SHA-256 `ed3c9731…607b`, giữ nguyên). Bản sửa: `openapi/openapi.yaml`.
- Nguồn đối chiếu: spec `eshop-sut/api_specification.md` (§x.y), SRS `eshop-sut/README.md` (FR/SEC), slide API Testing (trang vật lý, `docs/slide-notes.md`), probe P00/P01 (`evidence/setup/api-contract.md`, ID probe như L1, X3, S2…).
- Quy tắc audit:
  1. **Oracle = spec + SRS**. Bản sửa chỉ thay đổi khi bản AI lệch/thiếu so với spec/SRS.
  2. Implementation lệch spec/SRS → **không** sửa OpenAPI theo bug; ghi ở mục C là bug candidate.
  3. Chỗ spec/SRS im lặng (mã lỗi, shape lỗi, 403 vs 404…) → **không tự chốt**; đưa vào mục B "Giả định oracle cần SV quyết định". Trong `openapi.yaml` các chỗ này có `x-assumption: Ax` và giá trị theo **phương án đề xuất** để test chạy được, đổi khi SV quyết định.
- Verdict: **VALID** đúng với spec/SRS, dùng nguyên; **INVALID** sai so với spec/SRS, phải bỏ/thay; **INCOMPLETE** đúng hướng nhưng thiếu, đã bổ sung.

## A. Bảng audit theo phần tử

| # | Phần tử | Nội dung bản AI | Verdict | Lý do có nguồn | Bản sửa (`openapi.yaml`) |
|---|---|---|---|---|---|
| 1 | `info`, `x-provenance` | Ghi nguồn spec + SRS, `audited: false` | VALID | Đúng thực tế sinh (log EXEC-P00-001) | Giữ; thêm `x-provenance.audit` trỏ tệp này, `x-oracle-assumptions` (A1–A15) |
| 2 | `servers` | `http://localhost:3000` | VALID | spec đầu tệp "Base URL"; đề §11 chấp nhận localhost | Giữ |
| 3 | `securitySchemes.bearerAuth` | HTTP bearer JWT | VALID | spec §2, §4, §6 "Authorization: Bearer <token>"; SRS FR-02 | Giữ; thêm mô tả: spec/SRS không nêu `exp` (A13) |
| 4 | `parameters.XStudentId` | header bắt buộc, nguồn đề HW06 | VALID | đề §6.4 (yêu cầu của bài, không phải SUT) | Giữ |
| 5 | `parameters.OrderId` | `integer, minimum 1`, gap kiểu id | INCOMPLETE | spec chỉ ghi `:id` (§4.5, §4.6, §6.2), không nêu kiểu/miền; giả định của AI chưa được đánh dấu là giả định oracle; probe X6 `abc` → 404 | Giữ `integer ≥1`, thêm `x-assumption: A5` (id sai kiểu/≤0 trả gì) |
| 6 | `responses.UnspecifiedError` | `default`, schema rỗng | INCOMPLETE | SRS FR-02, FR-10 chỉ yêu cầu "thông báo lỗi phù hợp", không định nghĩa shape; schema rỗng không cho test kiểm được gì; slide API tr.22 khuyến nghị error body chuẩn hóa | Thay bằng `ErrorResponse {error: string}` + các response dùng lại `BadRequest400`, `Unauthorized401`, `Forbidden403`, `NotFound404`, `InvalidTransition400`, `Locked403` — tất cả `x-assumption` (A1, A2) |
| 7 | `POST /api/register` | 200 `{message,id}`; gap mã lỗi, trường xác nhận MK | INCOMPLETE | 200 đúng spec §1.1; thiếu phản hồi lỗi cho email sai/trùng, MK yếu (SRS FR-01 yêu cầu từ chối) | Thêm `400`/`409` lỗi validation/trùng (`x-assumption: A1, A2`); precondition-only, không audit sâu |
| 8 | `RegisterRequest` | `name,email,password` bắt buộc; pattern MK FR-01 | VALID | SRS FR-01 (đủ 4 lớp ký tự, ký tự đặc biệt `@$!%*?&`, ≥8); spec §1.1 body | Giữ |
| 9 | `RegisterResponse` | `{message, id}` bắt buộc | VALID | spec §1.1 nguyên văn | Giữ |
| 10 | `POST /api/login` — mô tả | khóa 30 s sau ≥3 lần sai liên tiếp; không lộ nguyên nhân | VALID | SRS FR-02 | Giữ; thêm mô hình trạng thái lockout (A14, A15) |
| 11 | `POST /api/login` — `200` | `LoginResponse` | VALID | spec §1.2 "trả về chuỗi JWT `token` và thông tin `user`" | Giữ |
| 12 | `POST /api/login` — lỗi | chỉ `default` không shape | INCOMPLETE | FR-02 yêu cầu từ chối khi sai và khi bị khóa, "không để lộ chi tiết nguyên nhân" (→ cùng thông báo cho email không tồn tại/sai MK; S11.1 tr.7 username enumeration); mã không có trong spec | Thêm `401` sai thông tin đăng nhập (A3), `403` bị khóa (A15), `400` body sai/JSON hỏng (A1) |
| 13 | `LoginRequest` | `email` `format: email`, `password` string, cả hai bắt buộc | INCOMPLETE | spec §1.2 body; SRS FR-02 `type="email"` là ràng buộc **UI**, spec không nói API validate định dạng → gửi email sai định dạng thì API trả gì là chưa rõ | Giữ schema; thêm `x-assumption: A7` |
| 14 | `LoginResponse` | `token`,`user` bắt buộc; gap `message` | INCOMPLETE | spec §1.2 không cấm trường khác; bản AI không cho phép kiểm `message` (probe L1 có `message`) — trường thêm không vi phạm spec | `message` tùy chọn; `token` `minLength 1` |
| 15 | `UserPublic` | `id,name,email,role,shipping_address,phone`; `not required [password]` | INCOMPLETE | Cấm `password` đúng theo SRS SEC-01 (không lưu plaintext → không thể/không được trả về), FR-19 (không lộ mật khẩu), slide API tr.26 OWASP API3; **thiếu** cấm `reset_token` (SEC-07: OTP phải bí mật/vô hiệu sau dùng — lộ ra là vô hiệu hóa cơ chế); `login_attempts`/`locked_until` không có quy định → giả định A6 | `not.anyOf [required password, required reset_token]`; `id,email,role` bắt buộc (SRS FR-12 role trong token/tài khoản); `x-assumption: A6` cho trường nội bộ |
| 16 | `GET /api/products` | mảng `Product`, `search` query | VALID | spec §3.1 | Giữ (precondition) |
| 17 | `Product` | `price` number > 0, `name` ≤255 | VALID | SRS FR-15; spec §3.3 ví dụ `price: 100000` (number); slide API tr.13 (`price` phải là number) | Giữ |
| 18 | `GET /api/cart` | mảng `CartItem` | VALID | spec §4.1 (shape không ghi — mảng là suy luận hợp lý, chỉ precondition) | Giữ, thêm `401` (A3) |
| 19 | `POST /api/cart` | body `CartItem`, 200 không body | INCOMPLETE | spec §4.2 body có 4 trường; bản AI chỉ bắt buộc `id,quantity` (không có nguồn); thiếu 401 cho không token (SEC-02) | `required` theo ví dụ spec `id,name,price,quantity`; 200 `MessageResponse` tùy chọn; `401` (A3) |
| 20 | `CartItem` | `quantity ≥1` | VALID | hợp lý từ FR-07 (nút +/-), không mâu thuẫn spec | Giữ |
| 21 | `POST /api/checkout` | body; 200 không body | INCOMPLETE | spec §4.3; precondition cần id đơn mới mà spec không định nghĩa response | 200 `CheckoutResponse {message?, orderId}` với `x-assumption: A8` (chỉ phục vụ fixture); `401` (A3); mô tả FR-08 giữ |
| 22 | `CheckoutRequest` | `shipping_address` bắt buộc; `total_amount` mô tả "backend phải bỏ qua" | VALID | spec §4.3; SRS FR-08 | Giữ |
| 23 | `GET /api/orders/my-orders` | mảng `Order` | INCOMPLETE | spec §4.4; thiếu 401 (SEC-02) | Thêm `401` (A3) |
| 24 | `GET /api/orders/{id}` | `Order`; gap BOLA/404 | INCOMPLETE | spec §4.5; SRS FR-11 "chỉ xem được đơn của chính mình", SEC-02 cần token → không token phải bị từ chối, đơn của người khác phải bị từ chối; mã cụ thể không có | Thêm `401` (A3), `403|404` cho đơn của người khác (A4), `404` không tồn tại (A1) |
| 25 | `Order` | `id,user_id,total_amount,status,shipping_address,created_at` (AI giả định tên) | INCOMPLETE | spec không định nghĩa object đơn (§4.4–4.6); SRS FR-11 chỉ nêu nội dung hiển thị (mã, ngày, tổng, trạng thái). Tên trường là giả định → chỉ bắt buộc phần có cơ sở: `id`, `status` (FR-10), `total_amount` (spec §4.3) | `required [id, status, total_amount]`; thêm `AdminOrder` (`user_name` tùy chọn); `x-assumption: A8` |
| 26 | `OrderStatus` | enum 5 giá trị | VALID | spec §6.2; SRS FR-10 | Giữ |
| 27 | `PUT /api/orders/{id}/cancel` — mô tả | chỉ hủy khi `pending`/`confirmed`; `shipping` user không được hủy; final states; chỉ đơn của mình | VALID | SRS FR-10 (sơ đồ + ràng buộc), FR-11, FR-20 ("chỉ được hủy khi pending hoặc confirmed"); spec §4.6 | Giữ; thêm bảng chuyển `x-state-machine` |
| 28 | cancel — gap "chưa giao" vs FR-10 | ghi mâu thuẫn tiềm ẩn | VALID | spec §4.6 "chưa giao" mơ hồ; SRS FR-10 và FR-20 rõ: không hủy khi `shipping` → SRS là oracle (đề §4: SRS là đặc tả yêu cầu đúng) | Ghi kết luận: user hủy `shipping` phải bị từ chối |
| 29 | cancel — responses | `200` không body + `default` | INCOMPLETE | FR-10 "mọi chuyển đổi không hợp lệ phải trả về lỗi với thông báo phù hợp"; SEC-02 cần token; FR-11 chỉ đơn của mình | `200` `MessageResponse` (body tùy chọn); `400` chuyển không hợp lệ (A9); `401` (A3); `403|404` đơn người khác (A4); `404` không tồn tại (A1) |
| 30 | cancel — admin dùng endpoint user | gap | INCOMPLETE | FR-10 sơ đồ "User/Admin hủy" nhưng spec §4.6 nằm ở nhóm user; không rõ admin được hủy đơn người khác qua endpoint này | `x-assumption: A12` |
| 31 | `GET /api/admin/orders` | mảng `Order`; gap mã khi user thường | INCOMPLETE | spec §6, SRS FR-12, SEC-03: phải yêu cầu token + `role=admin` | `200` mảng `AdminOrder`; `401` (A3); `403` sai role (A3) |
| 32 | `PUT /api/admin/orders/{id}/status` — mô tả | chuyển hợp lệ theo FR-10, final states, role admin | VALID | SRS FR-10, FR-12, FR-18, SEC-03; spec §6.2 | Giữ; thêm `x-state-machine` |
| 33 | admin status — responses | `200` không body + `default` | INCOMPLETE | như #29 + SEC-03 (token role user phải bị từ chối) | `200` `MessageResponse`; `400` status ngoài tập/thiếu (A1), chuyển không hợp lệ (A9); `401`; `403` role user (A3); `404` không tồn tại |
| 34 | admin status — gap shipping→canceled | ghi mơ hồ | VALID | SRS FR-10: sơ đồ không có cạnh `shipping→canceled`, nhưng câu "khi shipping … chỉ Admin mới có thể thao tác" | Đưa vào A10 |
| 35 | admin status — gap trạng thái trùng / hoa-thường | ghi mơ hồ | VALID | SRS không nêu | A11 |
| 36 | `StatusUpdateRequest` | `status` bắt buộc, enum | VALID | spec §6.2 | Giữ |

**Thống kê verdict (36 phần tử):** VALID 20 (55.6%), INVALID 0 (0%), INCOMPLETE 16 (44.4%). Không có INVALID vì bản AI đã để mọi điểm spec im lặng ở `default`/`x-spec-gap` thay vì đoán; điểm yếu chính là **thiếu** (không có phản hồi lỗi nào kiểm được, chưa cấm `reset_token`, chưa ràng buộc bắt buộc cho `Order`, `CartItem` bắt buộc trường không có nguồn).

## B. Giả định oracle cần SV quyết định

> **Quyết định SV (2026-12-03, trả lời trong chat A, nguyên văn: "Chấp nhận cả 15"):** cả 15 giả định A1–A15 được chấp nhận theo đúng phương án đề xuất → trạng thái `accepted`; từ đây A1–A15 là oracle cho phần spec/SRS im lặng. Nội dung các dòng không đổi.

Mỗi mục: spec/SRS **không** quy định → không phải oracle cho tới khi SV chọn. `openapi.yaml` và biến `oracle` trong collection đang dùng **phương án đề xuất** để chạy được; đổi một chỗ (biến collection `oracle`, xem `postman/README.md`) khi SV chọn khác.

| ID | Câu hỏi | Phương án đề xuất | Căn cứ | Thực tế probe | Test phụ thuộc | Trạng thái |
|---|---|---|---|---|---|---|
| A1 | Mã cho input sai định dạng / thiếu trường / JSON hỏng / không tồn tại | 400 cho body/tham số sai; 404 cho tài nguyên không tồn tại; lỗi không lộ stack trace | slide API tr.22, tr.24; RFC 9110 §15.5.1, §15.5.5 | L6/L7 thiếu trường → 401; L8 JSON hỏng → 400 HTML có stack trace; G3/X5/S11 → 404 | API1 partition thiếu/rỗng trường, JSON hỏng; API2/3 id không tồn tại | accepted (SV, 2026-12-03) |
| A2 | Shape body lỗi | JSON `{error: string}` (hoặc có `message`) — chỉ kiểm có thông báo dạng chuỗi, **không** kiểm nguyên văn câu | FR-02, FR-10 "thông báo phù hợp"; slide tr.22 "standardized error body" | `{"error": "..."}`; JSON hỏng trả HTML | mọi case âm có kiểm schema lỗi | accepted (SV, 2026-12-03) |
| A3 | Mã xác thực / phân quyền | không token hoặc token không hợp lệ (sai chữ ký, rác) → **401**; token hợp lệ nhưng sai role → **403** | slide API tr.17 (no token/expired → 401, wrong role → 403), tr.24; RFC 9110 §15.5.2, §15.5.4 | không token 401; token rác 403; role user gọi admin → 200 | API2/3 SEC-02, SEC-03; API3 role escalation | accepted (SV, 2026-12-03) |
| A4 | Đơn của user khác (BOLA): hủy / xem | **404** (không lộ đơn tồn tại) — chấp nhận 403 nếu SV chọn | slide API tr.17 ví dụ BOLA → 403; OWASP API1:2023 (phép thử là "không được truy cập", mã tùy) | hủy → 404; xem `GET /api/orders/:id` → 200 | API2 IDOR; read-back | accepted (SV, 2026-12-03) |
| A5 | `:id` không phải số nguyên dương (`abc`, `0`, `-1`, `1.5`) | 400 (tham số sai kiểu) — chấp nhận 404 | slide tr.24; S04 tr.10 (lớp "must be") | `abc` → 404 | API2/3 partition id | accepted (SV, 2026-12-03) |
| A6 | `user` trong login có được chứa `login_attempts`, `locked_until` không | Không bắt buộc cấm (SRS im lặng); chỉ cấm `password`, `reset_token` | SEC-01, SEC-07, FR-19; OWASP API3 | có cả 4 trường | API1 schema; case "lộ thuộc tính nội bộ" chỉ là quan sát | accepted (SV, 2026-12-03) |
| A7 | Login với email sai định dạng | 401 cùng thông báo như sai thông tin (không lộ nguyên nhân) — chấp nhận 400 | FR-02 "không để lộ chi tiết"; `type=email` là UI | chưa probe | API1 partition email | accepted (SV, 2026-12-03) |
| A8 | Shape thành công của checkout/order (`orderId`, tên trường đơn) | Dùng shape probe **chỉ cho fixture/read-back**, không chấm pass/fail trên các trường ngoài `id`,`status`,`total_amount` | spec §4.3–4.5 im lặng | `{message, orderId}`; Order 6 trường | Setup, read-back API2/3 | accepted (SV, 2026-12-03) |
| A9 | Mã cho chuyển trạng thái không hợp lệ | **400** — chấp nhận 409 | FR-10 "trả về lỗi"; slide tr.22 (một case/failure mode), tr.24 không có 409 | 400 `Invalid state transition…`/`Cannot cancel this order.` | API2 hủy shipping/delivered/canceled; API3 bảng 5×5 | accepted (SV, 2026-12-03) |
| A10 | Admin có được `shipping → canceled` không | **Không** (theo sơ đồ FR-10 chỉ có cạnh hủy từ pending/confirmed); câu "chỉ Admin thao tác" hiểu là admin chuyển tiếp `shipping→delivered` | SRS FR-10 sơ đồ; FR-20 "chỉ được hủy khi pending hoặc confirmed" | chưa probe | API3 1 case | accepted (SV, 2026-12-03) |
| A11 | Đặt trạng thái trùng hiện tại (vd `pending→pending`); giá trị hoa/thường (`Confirmed`) | Cả hai là không hợp lệ → 400 | FR-10 chỉ liệt kê các cạnh hợp lệ; spec §6.2 liệt kê chữ thường | chưa probe | API3 2–3 case | accepted (SV, 2026-12-03) |
| A12 | Admin hủy đơn người khác qua `PUT /api/orders/:id/cancel` | Không dùng làm oracle; admin hủy qua API3 (`status: canceled`) | FR-10 "User/Admin hủy" không chỉ định endpoint; spec §4.6 thuộc nhóm user | chưa probe | API2 0–1 case (ghi Inconclusive nếu SV không chọn) | accepted (SV, 2026-12-03) |
| A13 | Token hết hạn | Không thiết kế case "expired" bằng token thật (JWT không có `exp`); kiểm token sai chữ ký/rác → 401 | SRS im lặng về thời hạn; slide tr.17 có "expired → 401" | payload `{id, role, iat}` | API2/3 SEC-02 | accepted (SV, 2026-12-03) |
| A14 | Lần sai thứ mấy bị khóa; lần sai thứ 3 tự nó trả gì | Lần sai 1, 2 → 401; lần sai **thứ 3** → bị khóa (trả mã khóa hoặc 401 đều chấp nhận ở chính lần đó); lần thử thứ 4 (kể cả đúng MK) trong 30 s → mã khóa | FR-02 "sai từ 3 lần trở lên liên tiếp → khóa 30 s"; S06.1 tr.4–5 (mô hình 1st/2nd/3rd try → blocked) | xem §D (khóa từ lần sai thứ 2) | API1 state transition, BVA 2/3/4 lần | accepted (SV, 2026-12-03) |
| A15 | Mã + thông báo khi đang bị khóa; bộ đếm có reset khi đăng nhập đúng; thiếu `password` có tính là sai | Mã khóa **403** (chấp nhận 423/429), thông báo không lộ nguyên nhân cụ thể; đăng nhập đúng (khi không khóa) **reset** bộ đếm ("liên tiếp"); request thiếu trường bị từ chối do validation, **không** tính vào bộ đếm | FR-02 "liên tiếp", "+1 mỗi lần sai"; slide tr.24 | 403 tiếng Việt; xem §D | API1 state, partition thiếu trường | accepted (SV, 2026-12-03) |

## E. Sửa sau P03 (audit test case API 1) — 2026-12-08

Hai lệch giữa `openapi.yaml` và giả định đã được SV chấp nhận, phát hiện khi audit bản AI đầu API 1 (`audit/api1-login-audit.md` §2; `ai-draft/api1-login/step4-schema.md` U-01, U-02). Sửa theo A2/A15, không hỏi lại SV:

| # | Phần tử | Trước | Sau | Căn cứ |
|---|---|---|---|---|
| E1 (U-01) | `components.schemas.ErrorResponse` | `required: [error]` | `anyOf: [required [error], required [message]]`, cả hai là string không rỗng | A2: "JSON `{error: string}` (hoặc có `message`)" |
| E2 (U-02) | `POST /api/login` responses | chỉ khai 403 cho khóa | thêm `423`, `429` → `Locked403` | A15: "Mã khóa 403 (chấp nhận 423/429)" |

`info.version` 0.2.0 → 0.3.0. Collection Postman sinh từ bản cũ — sinh lại ở P05.

## F. Sửa sau P04 (audit test case API 2, API 3) — 2026-12-08

Lệch giữa `openapi.yaml` và giả định đã chấp nhận, phát hiện khi audit bản AI đầu API 2 và API 3 (`audit/api2-cancel-audit.md` §2, `audit/api3-admin-status-audit.md` §3; U-01 ở `ai-draft/api2-cancel/step4-schema.md`, U-02 ở `ai-draft/api3-admin-status/step4-schema.md`). Sửa theo A4/A9, không hỏi lại SV:

| # | Phần tử | Trước | Sau | Căn cứ |
|---|---|---|---|---|
| F1 (API 2 U-01) | `PUT /api/orders/{id}/cancel` responses | chỉ 200/400/401/404 | thêm `403` (đơn của user khác, thay 404) và `409` (chuyển không hợp lệ, thay 400), cả hai `ErrorResponse` | A4: "404 (chấp nhận 403)"; A9: "400 (chấp nhận 409)" |
| F2 (API 3 U-02) | `PUT /api/admin/orders/{id}/status` responses | 200/400/401/403/404 | thêm `409` (chuyển không hợp lệ, thay 400), `ErrorResponse` | A9 (`audit/api3-admin-status-audit.md` §3) |

`info.version` 0.3.0 → 0.4.0 (F1) → 0.4.1 (F2). Collection Postman sinh lại ở P05.

## C. Lệch implementation so với spec/SRS (bug candidate — không sửa OpenAPI)

Chi tiết + ID probe ở `evidence/setup/api-contract.md` §6, §7, §8. Chưa kiểm trùng issue, chưa xác nhận bằng test case chính thức.

| # | Phần tử OpenAPI | Quan sát | Vi phạm |
|---|---|---|---|
| C1 | `UserPublic` | login trả `password` plaintext, `reset_token` (L1–L4) | SEC-01, FR-19, OWASP API3 |
| C2 | login lockout | khóa từ lần sai thứ 2; thời lượng khóa ≫ 30 s (§D) | FR-02 |
| C3 | `400` JSON hỏng | HTML + stack trace + đường dẫn tuyệt đối (L8) | slide tr.22 (A1 nếu SV chọn) |
| C4 | `GET /api/orders/{id}` | không token → 200 (G4); user khác → 200 (G2) | SEC-02, FR-11 |
| C5 | cancel | user hủy `shipping` → 200 (S6c, đơn 10) | FR-10 |
| C6 | admin status, admin orders | token role user → 200 (S2, S3u) | SEC-03, FR-12 |
| C7 | admin status | `canceled → delivered` → 200 (S7, đơn 9, 10) | FR-10 final state |
| C8 | register | email trùng → 200 (R2) | FR-01 |
| C9 | checkout | giỏ trống → 200; `total_amount` client; giỏ không xóa (K0, K-o1…) | FR-08 |

## D. Lockout (P01) — dùng cho A14/A15

Xem `evidence/setup/api-contract.md` §8 (số liệu đo 2026-12-03 10:39–10:42). Tóm tắt quan sát: lần thử thứ 3 sau 2 lần sai đã bị 403 (kể cả mật khẩu đúng); thời lượng khóa ∈ (178.0; 180.0] s; đăng nhập đúng reset bộ đếm; thiếu/rỗng `password` được tính là sai; hết khóa không reset bộ đếm (1 lần sai khóa lại). So với FR-02 (oracle): ngưỡng và thời lượng lệch → C2; quy tắc thiếu `password` thuộc giả định A15.
