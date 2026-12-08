# API 2 `PUT /api/orders/:id/cancel` — Bản AI đầu, bước 2: Mô hình trạng thái (user hủy)

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:13:44+07:00 → output 2026-12-08T12:14:54+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 2/5 — Mô hình trạng thái đơn hàng theo FR-10 (state transition testing) cho hành động HỦY CỦA USER qua API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Mô hình 5 trạng thái đơn (`pending`, `confirmed`, `shipping`, `delivered`, `canceled`) theo sơ đồ FR-10/FR-20; xác định trạng thái kết thúc.
2. Bảng 5 trạng thái nguồn × sự kiện "user chủ đơn gọi hủy" → trạng thái đích + expected status/body + nguồn oracle (FR-10/FR-20/A9…). Thêm các sự kiện liên quan: hủy lần hai cùng đơn, user khác gọi hủy (liên hệ A4), gọi hủy không token. Cặp nào SRS/A# không quy định ghi "chưa có oracle".
3. Read-back: sau mỗi lần hủy (thành công hay bị từ chối) cần kiểm trạng thái thật của đơn bằng endpoint nào theo spec (vd `GET /api/orders/:id`, `GET /api/orders/my-orders`, `GET /api/admin/orders`) và expected trạng thái sau đó.
4. Đường cần phủ: mọi trạng thái nguồn, mọi chuyển hợp lệ/không hợp lệ (0-switch), các chuỗi 1-switch quan trọng (vd hủy rồi admin cố chuyển tiếp; hủy hai lần).
5. Precondition/fixture: cách đưa một đơn MỚI của user tới từng trạng thái nguồn theo spec (tạo đơn qua giỏ hàng + checkout, chuyển trạng thái bằng API admin `PUT /api/admin/orders/:id/status` với tài khoản admin mặc định trong SRS), mỗi case một đơn riêng; quy tắc **BLOCKED** (không tính pass/fail) khi fixture không đạt đúng trạng thái mong muốn (kiểm bằng read-back trước khi chạy bước chính).
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 2/5: Mô hình trạng thái đơn hàng cho hành động hủy của user (`PUT /api/orders/:id/cancel`)

Kỹ thuật dùng: state transition testing (slide S06.1). Cụ thể: sơ đồ FSM (tr.2), bảng trạng thái × sự kiện liệt kê cả tổ hợp không hợp lệ (tr.15), độ phủ All States / All Transitions và 0/1-switch (tr.6, tr.9), mẫu case `Precondition (State) | Event | Expected | Sx ⇒ Sy` (tr.17–19).

Input của bước này là kết quả bước 1 (ID lớp ID-*, AU-*, BD-*) và nội dung 5 tệp được phép, đã đọc ở bước 1.

---

## 1. Mô hình 5 trạng thái

**Trạng thái** (spec §6.2; OpenAPI `OrderStatus`): `pending`, `confirmed`, `shipping`, `delivered`, `canceled`.
- Trạng thái đầu: `pending`, đơn mới tạo qua `POST /api/checkout` (OpenAPI summary checkout: "tạo đơn `pending`").
- Trạng thái kết thúc: `delivered` và `canceled`. Không được chuyển sang trạng thái nào khác (FR-10 "Ràng buộc trạng thái kết thúc").

**Chuyển trạng thái theo sơ đồ FR-10** (OpenAPI API3 `x-state-machine.allowed`):

| Từ | Sự kiện | Đến | Tác nhân | Nguồn |
|---|---|---|---|---|
| pending | Admin xác nhận | confirmed | Admin (API3) | FR-10 |
| confirmed | Admin giao hàng | shipping | Admin (API3) | FR-10 |
| shipping | Admin hoàn tất | delivered | Admin (API3) | FR-10 |
| pending | Hủy | canceled | **User** (API2) / Admin (API3) | FR-10, FR-20 |
| confirmed | Hủy | canceled | **User** (API2) / Admin (API3) | FR-10, FR-20 |

**Phạm vi bước này:** chỉ xét sự kiện `cancel` do user gọi qua API2. Cạnh của admin chỉ dùng để dựng fixture và cho các chuỗi 1-switch.

**Sơ đồ con của API2** (OpenAPI API2 `x-state-machine`: `actor: user (chủ đơn)`, `allowed: {pending: canceled, confirmed: canceled}`, `rejected: [shipping, delivered, canceled]`):

```
pending ──cancel(user)──► canceled ◄──cancel(user)── confirmed
shipping  ──cancel(user)──► ✗ (lỗi, vẫn shipping)
delivered ──cancel(user)──► ✗ (lỗi, vẫn delivered)   [final]
canceled  ──cancel(user)──► ✗ (lỗi, vẫn canceled)    [final]
```

Spec §4.6 dùng chữ "chưa giao", nghe như có thể gồm cả `shipping`. OpenAPI đã chốt theo SRS: FR-10 cấm user hủy ở `shipping` và FR-20 chỉ cho hủy ở `pending`/`confirmed`. Bước này theo SRS.

---

## 2. Bảng trạng thái × sự kiện

**Ký hiệu**
- E1: user chủ đơn gọi hủy, token `T_U1`.
- E2: gọi hủy lần hai trên cùng đơn, bằng chủ đơn.
- E3: user khác (U2) gọi hủy, token `T_U2`.
- E4: gọi hủy không có token.
- E5: admin gọi API2 trên đơn của U1.
- "Giữ nguyên": read-back cho thấy `status` không đổi.
- Mọi body lỗi phải khớp `ErrorResponse` (A2). Body 200 khớp `MessageResponse`.

### 2.1 Sự kiện chính E1 (chủ đơn hủy), 5 trạng thái nguồn

| # | Nguồn | Đích | Expected HTTP / body | Read-back sau | Nguồn oracle | Lớp bước 1 |
|---|---|---|---|---|---|---|
| T1 | pending | canceled | 200, `MessageResponse` | `canceled` | Spec §4.6; FR-10; FR-20; OpenAPI 200 | ID-V1 |
| T2 | confirmed | canceled | 200, `MessageResponse` | `canceled` | FR-10; FR-20; OpenAPI 200 | ID-V2 |
| T3 | shipping | (không chuyển) | 400 (chấp nhận 409), `ErrorResponse` | `shipping` | FR-10 "User không được phép tự hủy"; FR-20; A9; A2 | ID-I1 |
| T4 | delivered | (không chuyển) | 400 (chấp nhận 409), `ErrorResponse` | `delivered` | FR-10 final state; FR-20; A9; A2 | ID-I2 |
| T5 | canceled | (không chuyển) | 400 (chấp nhận 409), `ErrorResponse` | `canceled` | FR-10 final state; A9; A2 | ID-I3 |

FR-10 yêu cầu "Mọi chuyển đổi không hợp lệ phải trả về lỗi với thông báo phù hợp". Vì vậy với T5, trả 200 mà không đổi gì (kiểu idempotent im lặng) **không đạt**: theo A9 phải là 400/409.

### 2.2 Sự kiện liên quan

| # | Nguồn | Sự kiện | Expected | Read-back sau | Nguồn oracle | Ghi chú |
|---|---|---|---|---|---|---|
| T6 | pending → (T1) canceled | E2: hủy lần hai | Lần 1: 200. Lần 2: 400 (chấp nhận 409) | `canceled` | FR-10; A9; slide API tr.19 (idempotency) | Chuỗi 1-switch; thay cho T5 khi fixture `canceled` được tạo bằng chính API2 |
| T7 | pending | E3: U2 hủy đơn của U1 | 404 (chấp nhận 403) | `pending` | FR-11; A4; OpenAPI 404 `NotFoundOrNotOwner404` | ID-I4 / AU-I6 |
| T8 | confirmed | E3 | 404 (chấp nhận 403) | `confirmed` | FR-11; A4 | Tùy chọn: tăng độ mạnh cho BOLA ở trạng thái hủy được thứ hai |
| T9 | shipping / delivered / canceled | E3 | Theo A4 là 404 (chấp nhận 403): A4 không điều kiện theo trạng thái | Giữ nguyên | A4 | Chưa có oracle về **thứ tự kiểm** (sở hữu trước hay trạng thái trước). Trả 400 sẽ lộ việc đơn tồn tại, nhưng SRS không quy định thứ tự. Đề xuất không thiết kế case; nếu chạy thì 400 ghi là quan sát |
| T10 | pending | E4: không token | 401 | `pending` | SEC-02; A3; OpenAPI 401 | AU-I1. Chọn `pending` vì đây là trạng thái mà lời gọi hợp lệ sẽ thành công, nên phép thử mạnh nhất |
| T11 | confirmed / shipping / delivered / canceled | E4 | 401 | Giữ nguyên | SEC-02; A3 | Cùng lớp với T10, không cần lặp ở mọi trạng thái (S04 tr.5: cùng expected thì cùng lớp) |
| T12 | pending (đơn U1) | E5: admin gọi API2 | Chưa có oracle | (quan sát) | A12; OpenAPI `x-assumption-notes.A12` | Inconclusive nếu chạy |
| T13 | bất kỳ | Hai lời gọi hủy đồng thời | Chưa có oracle | — | — | Không thiết kế |

---

## 3. Read-back: kiểm trạng thái thật

| Endpoint | Token | Dùng khi | Chấm | Nguồn |
|---|---|---|---|---|
| `GET /api/orders/:id` (chính) | Chủ đơn (`T_U1`) | Mọi case: trước bước chính (kiểm fixture) và sau bước chính | 200; body khớp `Order`; chỉ chấm `id`, `status`, `total_amount` | Spec §4.5; OpenAPI `/api/orders/{id}` 200 `Order`; A8 |
| `GET /api/orders/my-orders` (phụ) | Chủ đơn | Đối chiếu đơn vẫn nằm trong lịch sử của U1 với `status` đúng; kiểm hủy một đơn không làm đổi `status` các đơn khác của U1 | Phần tử có `id` = đơn đang thử, `status` như kỳ vọng | Spec §4.4; FR-11; OpenAPI |
| `GET /api/admin/orders` (phụ / độc lập) | `T_ADM` | Read-back độc lập với quyền của user: sau T7/T8 (BOLA) và khi `GET /api/orders/:id` của user lỗi | Phần tử có `id` tương ứng, `status` như kỳ vọng | Spec §6.2; FR-18; OpenAPI `AdminOrder` |

**Expected trạng thái sau lời gọi**
- T1, T2: `canceled`.
- T3: `shipping`. T4: `delivered`. T5, T6: `canceled`.
- T7, T8, T10, T11: giữ trạng thái nguồn.

**Với BOLA (T7, T8)** chỉ đọc lại bằng `T_U1` hoặc `T_ADM`. Không đọc bằng `T_U2`, vì theo A4/FR-11 U2 sẽ nhận 404 và không thấy được trạng thái.

**Ngoại lệ về oracle:** response 200 của API2 không có oracle về nội dung body (spec im lặng). Vì vậy read-back là điều kiện pass bắt buộc của T1/T2: 200 mà read-back khác `canceled` là **FAIL**. Tương tự, mã lỗi đúng nhưng read-back cho thấy trạng thái đã đổi cũng là **FAIL** (slide API tr.6, tr.9: side-effect).

---

## 4. Đường cần phủ

### 4.1 Phủ trạng thái (All States, S06.1 tr.6)
Cả 5 trạng thái nguồn đều được làm precondition cho E1 (T1–T5), nên đạt **5/5 = 100%**.

### 4.2 0-switch (S06.1 tr.9): mọi cặp (trạng thái, sự kiện) của user cancel

| Loại | Cặp | Số |
|---|---|---|
| Hợp lệ | pending→canceled (T1), confirmed→canceled (T2) | 2/2 |
| Không hợp lệ | shipping (T3), delivered (T4), canceled (T5 hoặc T6) | 3/3 |
| Sự kiện phụ | E3@pending (T7), E4@pending (T10); tùy chọn E3@confirmed (T8) | 2 (+1) |

Các cạnh admin pending→confirmed, confirmed→shipping và shipping→delivered được đi qua khi dựng fixture. Nếu read-back của fixture đạt thì các cạnh đó cũng được phủ gián tiếp, nhưng không chấm ở API2.

### 4.3 1-switch quan trọng (chuỗi 2 sự kiện)

| # | Chuỗi | Expected | Mục đích | Nguồn |
|---|---|---|---|---|
| S1 | pending –cancel(U1)→ canceled –cancel(U1)→ ✗ | 200 rồi 400/409; read-back `canceled` | Hủy hai lần, final state (= T6) | FR-10; A9; slide API tr.19 |
| S2 | pending –cancel(U1)→ canceled –admin `confirmed`→ ✗ | 200 rồi API3 400 (chấp nhận 409); read-back `canceled` | Không "hồi sinh" được đơn đã hủy | FR-10 final state; A9; OpenAPI API3 `canceled: []` |
| S3 | confirmed –cancel(U1)→ canceled –admin `shipping`→ ✗ | 200 rồi 400/409; read-back `canceled` | Đơn đã hủy không được đi tiếp luồng giao hàng | FR-10; A9 |
| S4 | shipping –cancel(U1)→ ✗ (vẫn shipping) –admin `delivered`→ delivered | 400/409 rồi API3 200; read-back `delivered` | Lời hủy bị từ chối không làm hỏng trạng thái; luồng hợp lệ vẫn chạy tiếp | FR-10; A9; OpenAPI API3 `shipping: [delivered]` |
| S5 | pending –cancel(U2)→ ✗ (vẫn pending) –cancel(U1)→ canceled | 404/403 rồi 200; read-back `canceled` | BOLA không gây tác dụng phụ; chủ đơn vẫn hủy được | FR-11; A4; FR-10 |
| S6 | pending –cancel(không token)→ ✗ –cancel(U1)→ canceled | 401 rồi 200 | Tương tự S5 cho xác thực | SEC-02; A3 |
| S7 | pending –admin `canceled`→ canceled –cancel(U1)→ ✗ | API3 200 rồi API2 400/409 | Đơn hủy bởi admin cũng là final state với user (biến thể T5) | FR-10; A9 |

**Đề xuất mức ưu tiên**
- Bắt buộc: S1, S2, S4, S5.
- Nên có: S3, S7.
- S6 có thể gộp: bước 2 của nó chính là T1.
- S2, S3, S7 có dùng API3. Kết quả bước API3 ở đây chỉ là oracle phụ của chuỗi. Lỗi của API3 thì ghi nhận cho API3, không tính là lỗi của API2.

---

## 5. Precondition, fixture và quy tắc BLOCKED

### 5.1 Chuẩn bị chung (một lần cho suite)
1. `POST /api/login` lấy token cho:
   - `test@eshop.com` → `T_U1`.
   - `admin@eshop.com` → `T_ADM` (SRS §1, tài khoản mặc định).
   - U2: đăng ký bằng `POST /api/register` (email duy nhất, mật khẩu đạt FR-01), rồi login → `T_U2`.

   Mỗi tài khoản chỉ login **một lần** và tái dùng token, để không chạm cơ chế khóa của FR-02.
2. `GET /api/products` lấy một sản phẩm `P` có `id`, `name`, `price` (spec §3.1).

### 5.2 Tạo đơn mới cho mỗi case (một case một đơn riêng)

| Bước | Lời gọi | Kiểm |
|---|---|---|
| F1 | `POST /api/cart` với `T_owner`, body `{id: P.id, name: P.name, price: P.price, quantity: 1}` (spec §4.2) | 200 |
| F2 | `POST /api/checkout` với `T_owner`, body `{shipping_address: "..."}` (spec §4.3; FR-08 bỏ qua `total_amount` client) | 200; lấy `orderId` (A8, chỉ dùng cho fixture). Nếu thiếu `orderId`, lấy đơn mới nhất trong `GET /api/orders/my-orders` |
| F3 | Read-back `GET /api/orders/{orderId}` với `T_owner` | `status = pending` |

FR-08: giỏ được xóa sau khi checkout, nên mỗi đơn cần lặp lại F1 trước F2.

### 5.3 Đưa đơn tới trạng thái nguồn

Mọi bước dùng `PUT /api/admin/orders/{id}/status` với `T_ADM` (spec §6.2) và đi đúng các cạnh FR-10. Sau **mỗi** bước admin đều read-back.

| Trạng thái nguồn | Chuỗi fixture |
|---|---|
| pending | F1–F3 |
| confirmed | F1–F3 → `{status:"confirmed"}` → read-back `confirmed` |
| shipping | … → `confirmed` → `{status:"shipping"}` → read-back `shipping` |
| delivered | … → `shipping` → `{status:"delivered"}` → read-back `delivered` |
| canceled (cách 1, dùng cho T6/S1) | F1–F3, rồi bước 1 của case là U1 hủy (chính API đang thử). Nếu bước 1 không 200 thì đây là FAIL của T1, không phải BLOCKED |
| canceled (cách 2, dùng cho T5/S7) | F1–F3 → admin `{status:"canceled"}` → read-back `canceled`. Độc lập với API2, nên đây là fixture tốt hơn cho T5 |
| Đơn của U2 (T7, T8, S5) | F1–F3 bằng `T_U2`; với T8 thêm admin `confirmed`. Read-back bằng `T_U2` hoặc `T_ADM` |

### 5.4 Quy tắc BLOCKED
Case bị đánh **BLOCKED**, không tính pass/fail và ghi rõ lý do, khi **trước bước chính** xảy ra một trong các điều sau:
1. Login, register, `POST /api/cart` hoặc `POST /api/checkout` không trả 200, hoặc không xác định được id đơn.
2. Một bước admin trong chuỗi fixture không trả 200.
3. **Read-back ngay trước bước chính** cho thấy `status` khác trạng thái nguồn mong muốn, hoặc không đọc được (non-200), hoặc đơn không thuộc chủ đơn dự kiến.
4. Đơn fixture đã được dùng ở case khác. Không tái dùng đơn.

**Phân định**
- Lỗi xảy ra **ở bước chính** (lời gọi API2), hoặc ở read-back **sau** bước chính, thì chấm PASS/FAIL bình thường.
- Nếu fixture BLOCKED vì API3 từ chối một cạnh hợp lệ hoặc đặt sai trạng thái, ghi chéo thành lỗi nghi vấn của API3. Không suy diễn gì cho API2.
- Bước 2 của chuỗi 1-switch có dùng API3 (S2, S3, S4, S7): nếu bước 1 của API2 đã FAIL thì bước 2 ghi **Not run**.

---

## Tệp đã đọc ở bước này
Không đọc thêm. Bước này chỉ dùng nội dung đã đọc ở bước 1 từ:
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
