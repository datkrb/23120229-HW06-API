# HW06 P00 — Contract thật của SUT (probe 2026-12-03)

- Người chạy: chat thực hiện B (Claude Code, model Opus 5.5). Script: `D:/KI7/testing/_tools/HW06/probe_contract.py` (+ `jwt_claims.py`). Kết quả thô (JWT đã che): `_tools/HW06/work/api-probe/probe.json`, `probe.md`, `jwt-claims.txt`; bản sao JSON trong repo: `evidence/setup/api-probe-20261203.json`.
- SUT: `eshop-sut` HEAD `85af3ba`, khởi động `start.ps1` (không `-Mobile`) lúc 2026-12-03 09:30 +07:00 (DB vừa seed). Probe 09:31:46–09:31:47 +07:00, base `http://localhost:3000`. **Mọi request có header `X-Student-Id: 23120229`.**
- Oracle cho expected = SRS `eshop-sut/README.md` + `api_specification.md`. Bảng dưới là **quan sát thực tế**, không phải expected. Cột "So với SRS/spec" chỉ là **bug candidate** — chưa thành test case, chưa xác nhận, chưa kiểm trùng issue.

## 1. Seed, role, reset

| Mục | Thực tế |
|---|---|
| Seed account | id 1 `admin@eshop.com` / `Admin123!` role `admin`; id 2 `test@eshop.com` / `Test1234!` role `user` (khớp SRS §1) |
| Seed product | 5 sản phẩm id 1–5, `price` là **number** trong `GET /api/products` (30000000, 28000000, 45000000, 6000000, 4000000) |
| Seed order | **không có** — đơn đầu tiên sau restart có `orderId = 1` |
| JWT | HS256; payload `{id, role, iat}` — **không có `exp`** (token không hết hạn) |
| Reset | Restart backend (`stop.ps1` → `start.ps1`) → `database.js` DROP + seed lại: mất user đăng ký, đơn, giỏ; id đếm lại từ đầu. Fixture test phải tự tạo user/đơn trong collection (không phụ thuộc id cố định) |
| Trạng thái đơn tạo được | `pending` (checkout); `confirmed`, `shipping`, `delivered` (admin status tuần tự); `canceled` (user cancel hoặc admin) — cả 5 trạng thái đều dựng được qua API |
| Tài khoản probe (local, sẽ mất khi restart) | `p00a093146@hw06.test` (id 3), duplicate id 4, `p00b…` (id 5), `p00c…` (id 6, đang bị khóa) — mật khẩu test `Hw06Probe1!` |

## 2. API 1 — `POST /api/login` (FR-02)

| ID probe | Input | Status | Response body (rút gọn) |
|---|---|---|---|
| L1–L4 | email + password đúng (user đăng ký, seed user, admin) | 200 | `{"message":"Login successful","token":"<JWT>","user":{"id","name","email","password","role","login_attempts","locked_until","reset_token","shipping_address","phone"}}` |
| L5 | email không tồn tại | 401 | `{"error":"Invalid email or password"}` |
| L6 | `{}` | 401 | như L5 |
| L7 | thiếu `password` | 401 | như L5 (và **được tính là 1 lần sai**, xem L9–L10) |
| L8 | JSON hỏng `{"email": "x@y.z", ` | 400 | `text/html` trang lỗi Express có **stack trace + đường dẫn tuyệt đối máy chủ** |
| L9 | user C sai mật khẩu (lần sai thứ 2 tính cả L7) | 401 | như L5 |
| L10–L11 | user C sai tiếp | 403 | `{"error":"Tài khoản đã bị khóa. Vui lòng thử lại sau."}` |
| L12 | user C đúng mật khẩu ngay sau đó | 403 | như L10 |

Lỗi chung: `{"error": string}`; thành công: `{"message", "token", "user"}`.

## 3. Precondition

| ID probe | Endpoint | Status | Response |
|---|---|---|---|
| R1, R3, R4 | `POST /api/register` | 200 | `{"message":"User registered successfully","id":<int>}` |
| R2 | `POST /api/register` email trùng | **200** | tạo id mới (4) |
| P1 | `GET /api/products` | 200 | mảng `{id,name,price,description,imageUrl,category_id}` |
| C1 | `POST /api/cart` không token | 401 | `{"error":"Unauthorized"}` |
| C-o1 | `POST /api/cart` `{id,name,price,quantity}` + Bearer | 200 | `{"message":"Added to cart"}` |
| C-o2g… | `GET /api/cart` | 200 | mảng item; **giỏ không bị xóa sau checkout**, cùng `id` thêm lần nữa tạo **dòng mới** |
| K0 | `POST /api/checkout` giỏ trống (user B), `total_amount: 1000` | **200** | `{"message":"Checkout successful","orderId":1}`, đơn có `total_amount` 1000 |
| K-o1… | checkout `{total_amount, shipping_address}` | 200 | `{"message":"Checkout successful","orderId":<int>}`; `total_amount` đơn = giá trị client gửi (30000000 dù giỏ có 2–5 dòng) |
| M1 | `GET /api/orders/my-orders` | 200 | mảng `{id,user_id,total_amount,status,shipping_address,created_at}`; `created_at` dạng `"2026-12-03 02:31:46"` (UTC, không có múi giờ) |
| M2 | my-orders không token | 401 | `{"error":"Unauthorized"}` |
| G1 | `GET /api/orders/:id` chủ đơn | 200 | object đơn như M1 |
| G2 | `GET /api/orders/:id` user khác | **200** | trả đơn của user A |
| G3 | id 999999 | 404 | `{"error":"Order not found"}` |
| G4 | **không token** | **200** | trả đơn |
| S3 | `GET /api/admin/orders` admin | 200 | mảng đơn + `user_name` |
| S3u | `GET /api/admin/orders` **token user** | **200** | trả toàn bộ đơn hệ thống |

## 4. API 2 — `PUT /api/orders/:id/cancel` (FR-10, FR-11)

Không body. Read-back bằng `GET /api/orders/:id`.

| ID probe | Trạng thái trước | Người gọi | Status | Response | Read-back |
|---|---|---|---|---|---|
| X1 | pending | không token | 401 | `{"error":"Unauthorized"}` | — |
| X2 | pending (đơn của A) | user B | 404 | `{"error":"Order not found"}` | vẫn `pending` |
| X3 | pending | chủ đơn A | 200 | `{"message":"Order canceled successfully"}` | `canceled` |
| X4 | canceled | chủ đơn | 400 | `{"error":"Cannot cancel this order."}` | — |
| S4c | confirmed | chủ đơn | 200 | như X3 | `canceled` |
| S6c | **shipping** | chủ đơn | **200** | như X3 | **`canceled`** |
| X5 | id 999999 | A | 404 | `{"error":"Order not found"}` | — |
| X6 | id `abc` | A | 404 | như X5 | — |

Chưa probe: hủy đơn `delivered` bởi user; admin gọi cancel trên đơn người khác — để thiết kế test.

## 5. API 3 — `PUT /api/admin/orders/:id/status` (FR-18, FR-10)

Body `{"status": string}`.

| ID probe | Trước → yêu cầu | Token | Status | Response | Read-back |
|---|---|---|---|---|---|
| S1 | pending → confirmed | không | 401 | `{"error":"Unauthorized"}` | — |
| S2 | pending → confirmed | **user (role user)** | **200** | `{"message":"Order status updated"}` | **`confirmed`** |
| S13 | — | chuỗi giả `invalid.token.value` | 403 | `{"error":"Forbidden"}` | — |
| S4, S5 | pending → confirmed | admin | 200 | như S2 | — |
| S6 | confirmed → shipping | admin | 200 | như S2 | — |
| S7 | **canceled** (sau S6c; trước đó shipping) → delivered | admin | 200 | như S2 | `delivered` (S8r) — xem 6.10 |
| S8 | delivered → pending | admin | 400 | `{"error":"Invalid state transition from delivered to pending"}` | giữ `delivered` |
| S12 | confirmed → delivered (bỏ bước) | admin | 400 | `{"error":"Invalid state transition from confirmed to delivered"}` | giữ `confirmed` |
| S9 | confirmed → `foo` | admin | 400 | `{"error":"Invalid state transition from confirmed to foo"}` | — |
| S10 | body `{}` | admin | 400 | `{"error":"Invalid state transition from confirmed to undefined"}` | — |
| S11 | id 999999 | admin | 404 | `{"error":"Order not found"}` | — |

Ghi chú: nhãn script của S12 là "pending→delivered" nhưng đơn o3 đã thành `confirmed` ở S2 (token user), nên thực chất là confirmed→delivered — bảng trên ghi theo read-back.

## 6. Điểm lệch SRS/spec quan sát được (bug candidate, chưa kiểm trùng, chưa xác nhận)

| # | Quan sát | Yêu cầu | Liên quan API |
|---|---|---|---|
| 6.1 | Login trả `user.password` plaintext + `login_attempts`, `locked_until`, `reset_token` | SEC-01 (lưu plaintext), slide API tr.22 / OWASP API3 (lộ thuộc tính) | API 1 |
| 6.2 | Bị khóa ngay ở lần sai thứ 2 (L7 thiếu password tính là sai, L9 sai → L10 403); HW05 đo trước đó khóa ≈180 s — **chưa đo lại ở P00** | FR-02: khóa khi sai ≥3 lần, 30 s | API 1 |
| 6.3 | Thông báo lỗi giống nhau cho email không tồn tại và sai mật khẩu (tốt — không lộ enumeration); nhưng thông báo khóa chỉ trả cho email tồn tại → có thể dùng phân biệt tài khoản tồn tại | FR-02 "không để lộ chi tiết nguyên nhân"; S11.1 tr.7 | API 1 |
| 6.4 | JSON hỏng → 400 HTML kèm stack trace + đường dẫn tuyệt đối | slide API tr.22 "no leakage" | API 1 (và mọi POST/PUT) |
| 6.5 | Đăng ký email trùng → 200, tạo user mới | FR-01 email duy nhất | precondition |
| 6.6 | Checkout giỏ trống → 200 tạo đơn; `total_amount` lấy từ client; giỏ không xóa sau checkout; thêm cùng sản phẩm tạo dòng mới | FR-08, FR-07 | precondition (fixture phải tính) |
| 6.7 | `GET /api/orders/:id` không token → 200; user khác → 200 | SEC-02, FR-11, OWASP API1 BOLA | precondition / read-back |
| 6.8 | `PUT /api/orders/:id/cancel` đơn `shipping` bởi user → 200, đơn thành `canceled` | FR-10 (user không được hủy khi shipping) | **API 2** |
| 6.9 | `PUT /api/admin/orders/:id/status` với token role `user` → 200, đổi trạng thái; `GET /api/admin/orders` token user → 200 | SEC-03, FR-12 | **API 3** |
| 6.10 | Admin đặt `delivered` cho đơn đã `canceled` → 200, đơn thành `delivered` — **đã kiểm lại 2 lần** (§7): cả đơn hủy từ `pending` và từ `shipping`; còn canceled→`confirmed`/`pending`/`shipping` bị từ chối 400 | FR-10 `canceled` là trạng thái kết thúc | **API 3** |
| 6.11 | Token chuỗi giả → **403** (slide API tr.17/24: token sai → 401) | slide tr.17, tr.24 (không phải SRS) | API 3 |
| 6.12 | Hủy đơn người khác → 404 (không lộ tồn tại); spec/SRS không quy định 403 hay 404 | SRS không ghi mã — điểm mở | API 2 |
| 6.13 | `id` không phải số → 404 (không phải 400) | spec không ghi — điểm mở | API 2, 3 |
| 6.14 | JWT không có `exp` → không thể có "expired token" thật | SEC-02 "token hợp lệ" — điểm mở | 3 API |

## 7. Kiểm lại riêng (2026-12-03 09:33 +07:00)

Script `_tools/HW06/recheck_canceled_final.py`, `recheck_canceled_final2.py`; output `_tools/HW06/work/api-probe/recheck-canceled-final*.json` (bản sao `evidence/setup/recheck-canceled-final*.json`). Dùng seed user `test@eshop.com` + admin.

| Đơn | Chuỗi thao tác | Kết quả |
|---|---|---|
| 7 | pending → user cancel → admin `confirmed` | 400 `Invalid state transition from canceled to confirmed`; giữ `canceled` |
| 8 | pending → admin `canceled` → admin `pending` | admin hủy 200; sau đó 400 `…from canceled to pending` |
| 9 | pending → user cancel → admin `shipping` → admin `delivered` | `shipping` 400; **`delivered` 200**, read-back `delivered` |
| 10 | pending → confirmed → shipping → user cancel (200) → admin `delivered` | user hủy khi shipping 200 (6.8); **`delivered` 200**, read-back `delivered` |

Ghi chú: các đơn 8–10 checkout với giỏ còn tồn từ lượt trước và `total_amount: 1` → 200 (thêm bằng chứng cho 6.6).

Spec không ghi mã lỗi/response của cancel và admin status → các mã 400/401/403/404 ở trên là **contract thực tế**, dùng để audit OpenAPI nháp ở P01, không tự động thành expected.

## 8. Lockout đo lại (P01, 2026-12-03 10:39:09–10:42:33 +07:00)

- **Đây là quan sát implementation; oracle vẫn là SRS FR-02 (khóa khi sai ≥3 lần liên tiếp, 30 giây).**
- SUT reset ngay trước đo bằng `_tools/HW06/reset_sut.ps1` (log `evidence/setup/reset-log-p01-lockout.txt`, backend khởi động 10:38:58). Script `_tools/HW06/probe_lockout.py`; kết quả `evidence/setup/lockout-probe-20261203.json` (bản gốc `_tools/HW06/work/lockout/`). Mỗi phép đo dùng **một user tự đăng ký riêng** (email `lk<tag>103909@hw06.test`), không dùng tài khoản seed; mọi request có `X-Student-Id: 23120229`. Sai = mật khẩu `Wrong1234!`.
- t0 = thời điểm gửi lần sai thứ 2. Đo thời lượng khóa: mỗi user chỉ thử **đúng một lần** ở mốc d giây sau t0 (để lần thử không ảnh hưởng phép đo khác).

| Phép đo | Chuỗi thao tác | Status quan sát | Kết luận quan sát |
|---|---|---|---|
| E1 | sai ×4 → đúng | 401, 401, **403**, 403, 403 | Khóa sau **2** lần sai: lần thử thứ 3 bị từ chối vì khóa (SRS: lần sai thứ 3 mới khóa) |
| E3d | sai → đúng | 401, 200 | 1 lần sai không khóa |
| D5 | sai ×2 → đúng sau 5 s | 401, 401, **403** | Sau 2 lần sai, mật khẩu đúng cũng bị từ chối (SRS: 2 lần sai chưa khóa → phải 200) |
| E2 | sai → đúng → sai → đúng | 401, 200, 401, 200 | Đăng nhập đúng **reset** bộ đếm |
| E3a | thiếu trường `password` → sai → đúng | 401, 401, **403** | Request thiếu `password` **được tính** là 1 lần sai |
| E3b | `password: ""` → sai → đúng | 401, 401, **403** | Mật khẩu rỗng được tính là 1 lần sai |
| D5…D178 | khóa → đúng ở 5, 25, 29, 31, 35, 60, 120, 170, 175, 178.0 s | 403 tất cả | còn khóa tới ít nhất 178.0 s |
| D180…D190 | khóa → đúng ở 180.0, 182, 185, 190 s | 200 tất cả | đã hết khóa tại 180.0 s |
| **Thời lượng khóa** | | | **∈ (178.0 s; 180.0 s]** (≈180 s; SRS 30 s). Khớp đo HW05 (175.5; 180.6] |
| W1 | khóa → sai ở 60 s (403) → đúng ở 200 s | 403, **200** | Lần thử trong lúc khóa không kéo dài khóa quá 200 s (nếu reset mốc 60 s thì phải khóa tới ≈240 s) |
| X1 | khóa → hết hạn → sai ở 200 s → đúng ở 201 s | 401, **403** | Hết khóa **không reset** bộ đếm: chỉ 1 lần sai nữa là khóa lại |
| X2 | khóa → hết hạn → đúng (200) → sai → sai → đúng | 200, 401, 401, 403 | Sau đăng nhập đúng, lại khóa sau 2 lần sai |

Thông báo: sai `{"error":"Invalid email or password"}` (401); khóa `{"error":"Tài khoản đã bị khóa. Vui lòng thử lại sau."}` (403). Mô hình implementation quan sát được: bộ đếm +1 mỗi request có email tồn tại mà mật khẩu không khớp (kể cả thiếu/rỗng); khóa ≈180 s khi bộ đếm ≥2; đăng nhập đúng (khi không khóa) đưa bộ đếm về 0; hết khóa không đưa bộ đếm về 0.

Bug candidate (so với FR-02, chưa kiểm trùng issue): (a) ngưỡng khóa 2 thay vì 3; (b) thời lượng ≈180 s thay vì 30 s; (c) hết khóa không reset bộ đếm → 1 lần sai khóa lại ngay (SRS: "sai từ 3 lần trở lên **liên tiếp**"). Việc thiếu `password` bị tính là sai: SRS im lặng → giả định A15 trong `openapi/openapi-audit.md`.
