# API 3 `PUT /api/admin/orders/:id/status` — Bản AI đầu, bước 2: Mô hình trạng thái 5×5

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-08T12:19:04+07:00 → output 2026-12-08T12:20:09+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 2/5 — Mô hình trạng thái đơn hàng theo FR-10 (state transition testing) cho hành động ADMIN ĐỔI TRẠNG THÁI qua API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 của bạn. Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Mô hình 5 trạng thái (`pending`, `confirmed`, `shipping`, `delivered`, `canceled`) theo sơ đồ FR-10; trạng thái kết thúc; áp A9, A10, A11.
2. Bảng ĐỦ 5×5 = 25 cặp (nguồn → đích, kể cả nguồn = đích) với: hợp lệ/không hợp lệ, expected status/body, trạng thái sau khi gọi, nguồn oracle (FR-10 / A9 / A10 / A11). Không được bỏ cặp nào; cặp nào không có oracle ghi rõ.
3. Read-back: sau mỗi lần gọi (thành công hay bị từ chối) kiểm trạng thái thật của đơn bằng endpoint theo spec (vd `GET /api/admin/orders`, `GET /api/orders/:id` bằng token chủ đơn) và expected trạng thái sau đó (không đổi nếu bị từ chối).
4. Đường cần phủ: mọi trạng thái, mọi chuyển hợp lệ (0-switch), các chuỗi 1-switch quan trọng (vd đường đầy đủ pending→confirmed→shipping→delivered; nhảy cóc; quay lui; từ trạng thái kết thúc), và mọi chuyển không hợp lệ.
5. Precondition/fixture: cách tạo đơn MỚI và đưa tới từng trạng thái nguồn (user tạo đơn qua giỏ hàng + checkout theo spec; admin chuyển qua chính API này theo các cạnh hợp lệ, dùng tài khoản admin mặc định trong SRS); mỗi case một đơn riêng; quy tắc **BLOCKED** (không tính pass/fail) khi fixture không đạt đúng trạng thái nguồn (kiểm bằng read-back trước bước chính).
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 2/5 — Mô hình chuyển trạng thái đơn hàng khi admin đổi trạng thái qua `PUT /api/admin/orders/:id/status`

Bước này dùng kỹ thuật state transition testing: sơ đồ FSM, bảng trạng thái đủ mọi tổ hợp trạng thái × sự kiện, độ phủ 0-switch và 1-switch (S06.1 tr.2, 6, 9, 15, 17–19).

Mọi lời gọi trong bước này đều dùng giá trị hợp lệ chuẩn của bước 1 cho các tham số khác: token admin (P-ADM), có `X-Student-Id`, `Content-Type: application/json`, `id` của đơn fixture. Chỉ trạng thái nguồn và giá trị `status` đích thay đổi.

## 1. Mô hình trạng thái

**Các trạng thái:** `pending` (P), `confirmed` (C), `shipping` (S), `delivered` (D), `canceled` (X). Tập này lấy từ spec §6.2, FR-10 và enum `OrderStatus` trong OpenAPI.

- Trạng thái đầu: `pending`, là trạng thái của đơn vừa checkout (OpenAPI checkout: "tạo đơn `pending`").
- Trạng thái kết thúc: `delivered` và `canceled`. Từ đây không được chuyển sang bất kỳ trạng thái nào (FR-10).

**Năm cạnh hợp lệ khi admin là người thao tác** (theo sơ đồ FR-10, khớp `x-state-machine.allowed` trong OpenAPI):

| # | Cạnh | Nhãn trong FR-10 |
|---|---|---|
| T1 | P → C | Admin xác nhận |
| T2 | C → S | Admin giao hàng |
| T3 | S → D | Admin hoàn tất |
| T4 | P → X | User/Admin hủy |
| T5 | C → X | User/Admin hủy |

**Ba giả định đã chấp nhận được áp vào mô hình:**
- **A9:** mọi chuyển không hợp lệ trả 400, chấp nhận 409. FR-10 yêu cầu "trả về lỗi với thông báo phù hợp".
- **A10:** S → X là không hợp lệ, kể cả khi admin làm. FR-10 có câu "chỉ Admin mới có thể thao tác" ở trạng thái `shipping`; A10 hiểu câu đó là admin được làm S → D, không phải được hủy.
- **A11:** đặt trùng trạng thái hiện tại (nguồn = đích) là không hợp lệ, trả 400.

**Ký hiệu body:**
- `OK`: 200; nếu body có `message` thì `message` là chuỗi (`MessageResponse` trong OpenAPI).
- `ERR`: JSON có `error` hoặc `message` là chuỗi không rỗng, không kiểm nguyên văn câu, không lộ stack trace (A2, A1, `ErrorResponse`).

## 2. Bảng trạng thái đủ 5×5 = 25 cặp

| Mã | Nguồn → Đích | Hợp lệ? | Mã HTTP mong đợi | Body | Trạng thái sau khi gọi (read-back) | Nguồn oracle |
|---|---|---|---|---|---|---|
| ST-PP | P → P | Không (trùng) | 400 | ERR | P | A11; FR-10 không có cạnh vào P |
| ST-PC | P → C | **Có** (T1) | 200 | OK | **C** | FR-10, FR-18 |
| ST-PS | P → S | Không (nhảy cóc) | 400 (chấp nhận 409) | ERR | P | FR-10 (không có cạnh), A9 |
| ST-PD | P → D | Không (nhảy cóc) | 400 (chấp nhận 409) | ERR | P | FR-10, A9 |
| ST-PX | P → X | **Có** (T4) | 200 | OK | **X** | FR-10 "Admin hủy" |
| ST-CP | C → P | Không (quay lui) | 400 (chấp nhận 409) | ERR | C | FR-10, A9 |
| ST-CC | C → C | Không (trùng) | 400 | ERR | C | A11 |
| ST-CS | C → S | **Có** (T2) | 200 | OK | **S** | FR-10 |
| ST-CD | C → D | Không (nhảy cóc) | 400 (chấp nhận 409) | ERR | C | FR-10, A9 |
| ST-CX | C → X | **Có** (T5) | 200 | OK | **X** | FR-10 |
| ST-SP | S → P | Không (quay lui) | 400 (chấp nhận 409) | ERR | S | FR-10, A9 |
| ST-SC | S → C | Không (quay lui) | 400 (chấp nhận 409) | ERR | S | FR-10, A9 |
| ST-SS | S → S | Không (trùng) | 400 | ERR | S | A11 |
| ST-SD | S → D | **Có** (T3) | 200 | OK | **D** | FR-10 |
| ST-SX | S → X | Không (admin hủy đơn đang giao) | 400 (chấp nhận 409) | ERR | S | **A10**, FR-10 sơ đồ, FR-20, A9 |
| ST-DP | D → P | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | D | FR-10 final state, A9 |
| ST-DC | D → C | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | D | FR-10 final state, A9 |
| ST-DS | D → S | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | D | FR-10 final state, A9 |
| ST-DD | D → D | Không (trùng, từ trạng thái kết thúc) | 400 (chấp nhận 409, xem câu hỏi mở 1) | ERR | D | FR-10 final state, A11, A9 |
| ST-DX | D → X | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | D | FR-10 final state, A9 |
| ST-XP | X → P | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | X | FR-10 final state, A9 |
| ST-XC | X → C | Không (mở lại đơn đã hủy) | 400 (chấp nhận 409) | ERR | X | FR-10 final state, A9 |
| ST-XS | X → S | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | X | FR-10 final state, A9 |
| ST-XD | X → D | Không (từ trạng thái kết thúc) | 400 (chấp nhận 409) | ERR | X | FR-10 final state, A9 |
| ST-XX | X → X | Không (trùng, từ trạng thái kết thúc) | 400 (chấp nhận 409, xem câu hỏi mở 1) | ERR | X | FR-10 final state, A11, A9 |

**Tổng kết bảng:** 5 cặp hợp lệ và 20 cặp không hợp lệ. Cả 25 cặp đều có oracle.

Có một điểm mở về mã HTTP cho ba cặp trùng không ở trạng thái kết thúc là ST-PP, ST-CC, ST-SS. A11 chỉ ghi "→ 400" và không nói chấp nhận 409. Mặc định tôi chỉ chấp nhận 400 cho ba cặp này, xem câu hỏi mở 1. ST-DD và ST-XX vừa là cặp trùng vừa xuất phát từ trạng thái kết thúc nên có thêm A9, vì vậy chấp nhận 409.

Lần gọi lặp lại cùng một chuyển hợp lệ chính là các cặp trùng ở trên, nên các cặp này cũng phủ kiểm tính idempotent (slide API tr.19).

## 3. Read-back: kiểm trạng thái thật của đơn

Mỗi case đọc trạng thái đơn ở hai thời điểm. Lần **trước** bước chính kiểm precondition; lần **sau** bước chính kiểm kết quả. Mỗi thời điểm dùng hai endpoint theo spec:

| Endpoint | Token | Chấm gì | Nguồn |
|---|---|---|---|
| R1: `GET /api/admin/orders` | admin | Tìm phần tử có `id` của đơn, lấy `status`. **Đây là kết quả chính.** | spec §6.2, FR-18, OpenAPI `AdminOrder`, A8 |
| R2: `GET /api/orders/:id` | user test (chủ đơn) | 200 và `status`. Dùng để đối chiếu. | spec §4.5, FR-11, OpenAPI, A8 |

**Kết quả mong đợi:**
- Lần đọc trước bước chính: R1 và R2 đều trả đúng trạng thái nguồn. Nếu không đúng, case bị BLOCKED (xem mục 5).
- Lần đọc sau bước chính:
  - Với 5 cặp hợp lệ, trạng thái là đích mới.
  - Với 20 cặp không hợp lệ, trạng thái **giữ nguyên** trạng thái nguồn.
  - Nếu bước chính trả mã lỗi nhưng read-back cho thấy trạng thái đã đổi, case là **Fail**. Đây là side-effect sai (slide API tr.6, tr.9).
- R1 và R2 phải cho cùng một `status`. Spec không có câu nào nói hai endpoint có thể khác nhau. Nếu chúng lệch nhau, ghi bất thường. Khi đó pass/fail vẫn chấm theo R1, vì không có oracle để phân xử endpoint nào đúng.
- Chỉ chấm các trường `id`, `status`, `total_amount` (A8). `total_amount` phải giữ nguyên sau mọi lần gọi; đây là quan sát phụ.

## 4. Các đường cần phủ

### 4.1 Phủ mọi trạng thái (All States)

Đường PATH-01 đi qua P, C, S, D. Case ST-PX hoặc PATH-02 đi qua X. Như vậy đủ 5/5 trạng thái.

### 4.2 Phủ mọi chuyển hợp lệ (0-switch)

Năm case ST-PC, ST-CS, ST-SD, ST-PX, ST-CX phủ đủ 5/5 cạnh, tức 100% 0-switch.

### 4.3 Phủ mọi chuyển không hợp lệ

Hai mươi case không hợp lệ trong bảng ở mục 2. Mỗi case chạy trên một đơn riêng.

### 4.4 Chuỗi 1-switch quan trọng

Mỗi chuỗi chạy trên **một đơn mới**. Bước nào cũng có read-back ngay sau, và mọi bước đều được chấm.

| Mã | Chuỗi | Trạng thái cuối mong đợi | Mục đích | Oracle |
|---|---|---|---|---|
| PATH-01 | P→C (200), C→S (200), S→D (200) | D | Đường đầy đủ (happy path), phủ T1-T2 và T2-T3 | FR-10, FR-18 |
| PATH-02 | P→C (200), C→X (200) | X | Hủy sau khi xác nhận, phủ T1-T5 | FR-10 |
| PATH-03 | P→X (200), X→C (400) | X | Mở lại đơn đã hủy | FR-10 final state, A9 |
| PATH-04 | P→C→S→D (200), D→X (400) | D | Hủy đơn đã giao | FR-10 final state, A9 |
| PATH-05 | P→C→S (200), S→X (400), S→D (200) | D | Bị từ chối hủy nhưng đơn vẫn đi tiếp được, chứng minh đơn không bị kẹt | A10, FR-10 |
| PATH-06 | P→S (400), P→C (200) | C | Nhảy cóc bị chặn, sau đó cạnh đúng vẫn chạy | FR-10, A9 |
| PATH-07 | P→C (200), C→P (400), C→S (200) | S | Quay lui bị chặn, sau đó đi tiếp | FR-10, A9 |
| PATH-08 | P→C (200), P→C lần 2 (thực chất là C→C, 400) | C | Gửi lặp lại cùng yêu cầu | A11, slide API tr.19 |

### 4.5 Độ phủ 1-switch

**Các cặp hai chuyển hợp lệ liên tiếp:**
- Có tất cả 3 cặp: T1-T2 (P→C→S), T1-T5 (P→C→X), T2-T3 (C→S→D).
- PATH-01 và PATH-02 phủ đủ 3/3 cặp, tức 100% 1-switch trên các chuyển hợp lệ.

**Cặp có một chuyển không hợp lệ:** PATH-03 đến PATH-08 phủ các cặp chọn lọc. Phủ đầy đủ mọi tổ hợp này sẽ quá lớn, nên chỉ chọn những cặp rủi ro nhất: quay lui, nhảy cóc, đi ra từ trạng thái kết thúc, và đi tiếp sau khi bị từ chối.

## 5. Precondition, fixture và quy tắc BLOCKED

### 5.1 Tạo đơn mới (F0)

Mỗi case cần **một đơn riêng**, không dùng chung đơn giữa các case.

1. Đăng nhập user test mặc định (SRS §1) bằng `POST /api/login`, lấy token. Đây là P-USR.
2. Gọi `GET /api/products` để lấy một sản phẩm có sẵn.
3. Gọi `POST /api/cart` với body `{id, name, price, quantity: 1}` (spec §4.2).
4. Gọi `POST /api/checkout` với body `{shipping_address, total_amount}` (spec §4.3). Backend tự tính tổng nên `total_amount` gửi lên không ảnh hưởng (FR-08). Lấy `id` của đơn từ response; A8 chỉ cho dùng shape của response này để dựng fixture.
5. Đọc lại bằng R1 và R2. Mong đợi trạng thái là `pending`.

### 5.2 Đưa đơn tới trạng thái nguồn

Đăng nhập admin mặc định (SRS §1) để có P-ADM. Sau đó gọi chính API này theo các cạnh hợp lệ. Sau **mỗi** bước dựng fixture đều đọc lại bằng R1.

| Fixture | Chuỗi dựng | Dùng cho case |
|---|---|---|
| F-P | F0 | ST-P* (5 case) |
| F-C | F0 rồi T1 | ST-C* (5 case) |
| F-S | F0 rồi T1, T2 | ST-S* (5 case) |
| F-D | F0 rồi T1, T2, T3 | ST-D* (5 case) |
| F-X | F0 rồi T4 | ST-X* (5 case) |

Có thể dựng F-X bằng `PUT /api/orders/:id/cancel` của user (API2) thay cho T4. Cách này tránh việc fixture phụ thuộc vào chính API đang test, nhưng lại phụ thuộc vào API2. Đề xuất dùng T4 và ghi rõ lựa chọn này trong phần precondition.

### 5.3 Quy tắc BLOCKED

Một case bị đánh dấu **BLOCKED** (không chấm pass/fail) khi xảy ra bất kỳ điều nào sau đây **trước** bước chính:
- (a) Một lời gọi dựng fixture không trả 200, gồm login, cart, checkout hoặc các bước T1 đến T4.
- (b) Read-back R1 ngay trước bước chính không bằng đúng trạng thái nguồn.
- (c) Không lấy được `id` của đơn.

Khi BLOCKED, case ghi lý do và tham chiếu tới case 0-switch tương ứng. Ví dụ: F-D bị BLOCKED do T3 lỗi thì tham chiếu ST-SD. Lỗi đó được chấm Fail **ở chính ST-SD**, không bị tính lại ở các case phụ thuộc. Với các chuỗi PATH, mọi bước đều được chấm nên không áp quy tắc BLOCKED.

## 6. Câu hỏi mở cho SV

1. **Mã 409 cho ba cặp trùng ST-PP, ST-CC, ST-SS.** A11 chỉ ghi 400, không nói chấp nhận 409. Hiện tôi chỉ chấp nhận 400. Có muốn mở rộng việc chấp nhận 409 của A9 sang ba cặp này không?
2. **Cách dựng F-X.** Dùng T4 (chính API này) hay API2 (user tự hủy)?
3. **Khi R1 và R2 lệch nhau.** Hiện tôi chỉ ghi bất thường và chấm theo R1. Có muốn xem đây là một lỗi riêng không? Hiện chưa có oracle cho việc này.

## Tệp đã đọc ở bước này

Không đọc thêm. Bước này dùng nội dung của 5 tệp đã đọc ở bước 1: `D:/KI7/testing/eshop-sut/api_specification.md`, `D:/KI7/testing/eshop-sut/README.md`, `D:/KI7/testing/HW06/openapi/openapi.yaml`, `D:/KI7/testing/HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`, `D:/KI7/testing/HW06/docs/slide-notes.md`.
