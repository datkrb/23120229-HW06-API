# OpenAPI — HW06

| Tệp | Vai trò | Trạng thái |
|---|---|---|
| `openapi.ai-draft.yaml` | **Bản AI đầu, nguyên văn** (Claude Code Opus 5.5, chat B, P00, 2026-12-03 ~09:36 +07:00; log `EXEC-P00-001`). Sinh **chỉ từ** `eshop-sut/api_specification.md` + SRS `eshop-sut/README.md`, không từ `server.js`. SHA-256 `ed3c9731e49d97bae706f5c8cb2115ad12e346df6b1516564cdc9623ba50607b` | bản AI đầu — giữ nguyên, không sửa |
| `openapi-audit.md` | Audit nháp của AI (P01, `EXEC-P01-001`): 36 phần tử, VALID 20 / INVALID 0 / INCOMPLETE 16; bảng giả định oracle A1–A15 chờ SV; bug candidate C1–C9 | §B: SV chấp nhận cả 15 (2026-12-03); §A chờ SV review |
| `openapi.yaml` | **Bản đã sửa** theo audit (P01): login 200 theo SRS (cấm `password`, `reset_token`), response lỗi dùng lại có `x-assumption`, `x-state-machine` FR-02/FR-10. `check_openapi.js`: parse OK, 11 operation, 15 schema, 63 `$ref`, 0 hỏng (sau P03: ErrorResponse `error` hoặc `message` (A2), login khai 423/429 (A15) — `openapi-audit.md` §E; sau P04 (0.4.1, 66 `$ref`): cancel khai 403/409 (A4/A9), admin status khai 409 (A9) — §F) | chờ SV review; giả định A1–A15 **accepted** (SV, 2026-12-03) |

Kiểm tra cú pháp (P00): `node _tools/HW06/check_openapi.js HW06/openapi/openapi.ai-draft.yaml` — parser `yaml` 2.8.2 (bản có sẵn trong npm global của máy, không cài mới): parse OK, OpenAPI 3.0.3, 11 operation, 11 schema, 39 `$ref`, 0 `$ref` không phân giải, mọi operation có `responses`. **Chưa** chạy validator OpenAPI đầy đủ (chưa có trên máy; cài thêm cần SV cho phép).

Lưu ý trung thực: chat B đã chạy probe contract trước khi viết bản này. Để bản nháp đúng nghĩa "từ spec", các điểm spec không nói được để `default: UnspecifiedError` + `x-spec-gap`, không điền theo probe.

## Điểm spec/SRS không nói rõ — cần P01 audit với probe (`evidence/setup/api-contract.md`)

| # | Điểm mở | Vị trí trong draft | Probe P00 thấy (để audit, chưa phải expected) |
|---|---|---|---|
| G1 | Mã HTTP lỗi của mọi endpoint (spec chỉ ghi 200 cho register/login) | `responses.default` | 400/401/403/404 tùy trường hợp |
| G2 | Cấu trúc body lỗi | `components.responses.UnspecifiedError` | `{"error": string}` (trừ JSON hỏng: HTML) |
| G3 | Shape `user` trong login; có/không `password` | `UserPublic` (AI suy, đặt `not required [password]`) | có `password`, `login_attempts`, `locked_until`, `reset_token` |
| G4 | Response thành công login có `message` không | `LoginResponse` | có `message: "Login successful"` |
| G5 | Kiểu `price` khi trả về (number/string) | `Product.price` | list: number (HW05 thấy chuỗi ở detail id chẵn — chưa probe lại) |
| G6 | Shape giỏ hàng, có gộp dòng cùng sản phẩm | `CartItem`, `GET /api/cart` | mảng; tạo dòng mới |
| G7 | Response checkout + tên trường id đơn | `POST /api/checkout` | `{"message","orderId"}` |
| G8 | Shape đơn hàng, định dạng `created_at` | `Order` | `{id,user_id,total_amount,status,shipping_address,created_at}`, `created_at` "YYYY-MM-DD HH:MM:SS"; admin list thêm `user_name` |
| G9 | Response body thành công của cancel / admin status | 2 operation | `{"message": "..."}` |
| G10 | Mã khi hủy/đổi trạng thái không hợp lệ | cancel, admin status | 400 |
| G11 | Mã khi đơn của user khác (BOLA) | cancel, `GET /api/orders/{id}` | cancel 404; GET 200 |
| G12 | Mã khi user thường gọi API admin | admin status, admin orders | 200 (SEC-03 nghi lỗi) |
| G13 | Mã khi token sai/thiếu | mọi endpoint có `bearerAuth` | thiếu 401; chuỗi giả 403 |
| G14 | Kiểu/miền `id` path | `OrderId` (AI giả định integer ≥1) | `abc` → 404 |
| G15 | Spec §4.6 "chưa giao" vs SRS FR-10 cấm user hủy khi `shipping` | cancel `x-spec-gap` | user hủy shipping → 200 |
| G16 | Admin hủy đơn `shipping`? Đặt trạng thái trùng? Hoa/thường? | admin status `x-spec-gap` | chưa probe |
| G17 | Thời hạn JWT / claim | `bearerAuth` | payload `{id, role, iat}`, không `exp` |
| G18 | Bộ đếm khóa reset khi nào; lần thứ 3 bị từ chối vì sai hay vì khóa | login `x-spec-gap` | khóa từ lần sai thứ 2 (thiếu password cũng tính) |
| G19 | Header `X-Student-Id` | `parameters.XStudentId` | yêu cầu đề HW06, không phải spec SUT |
| G20 | Trường xác nhận mật khẩu ở register | register `x-spec-gap` | không probe |
