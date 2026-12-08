# API 3 `PUT /api/admin/orders/:id/status`: kiểm độ phủ bản AI đầu

Người làm: chat B, P04, ngày 2026-12-08 (giờ Asia/Saigon), log `EXEC-P04-001`.

**Phạm vi**
- Chỉ đối chiếu nội bộ: bảng 70 case ở bước 5 (`api3-ai-draft.json`) so với mô hình mà subagent đưa ra ở bước 1–4.
- **Không** gán nhãn VALID/INVALID/INCOMPLETE và **không** so với hành vi thật của SUT.

**Quy ước:** mã case viết tắt bằng 3 số cuối, ví dụ `056` là `API3-AI-056`.

## 1. Số liệu

| Kỹ thuật chính | Số case | Case |
|---|---|---|
| State | 30 | 001–030 |
| EP | 19 | 034, 035, 037–050, 063, 064, 066 |
| Security | 15 | 051–062, 065, 069, 070 |
| BVA | 4 | 031, 032, 033, 036 |
| Schema | 2 | 067, 068 |
| **Tổng** | **70** | |

- **Priority:** High 17, Medium 44, Low 9.
- **Case quan sát:** 4 case (063, 064, 065, 069). Case 061 có thêm phần quan sát (`total_amount`, chủ đơn).
- **Định dạng:** đủ 10 cột ở cả 70 dòng; ID liên tục, không trùng.
- **Request viết tắt:** nhiều dòng ghi "Header như #001" hoặc "Header như #031" thay vì ghi đầy đủ, nên request của các dòng này không tự đứng riêng được.

## 2. Bảng 25 cặp nguồn → đích (bước 2) → case

| Nguồn \ Đích | pending | confirmed | shipping | delivered | canceled |
|---|---|---|---|---|---|
| **pending** | 006 (400, A11) | **001 (200)** | 007 | 008 | **004 (200)** |
| **confirmed** | 009 | 010 (400, A11) | **002 (200)** | 011 | **005 (200)** |
| **shipping** | 012 | 013 | 014 (400, A11) | **003 (200)** | 015 (A10) |
| **delivered** | 016 | 017 | 018 | 019 | 020 |
| **canceled** | 021 | 022 | 023 | 024 | 025 |

- **Đủ 25/25 cặp.** Mỗi cặp có đúng một case riêng (001–025) trên đơn mới. Có 5 cặp hợp lệ (in đậm) và 20 cặp không hợp lệ.
- **Mã HTTP chấp nhận khác nhau giữa các cặp:**
  - 3 cặp trùng trạng thái không kết thúc (006, 010, 014): chỉ chấp nhận 400 (A11).
  - Cặp trùng ở trạng thái kết thúc (019, 025) và các cặp không hợp lệ còn lại: chấp nhận 400 hoặc 409 (A9).
  - Bước 2 câu hỏi mở 1 để SV quyết; bước 5 giữ mặc định ở trên.
- **0-switch:** 5/5. **1-switch trên cạnh hợp lệ:** 3/3 (026: T1-T2, T2-T3; 027: T1-T5).
- **Chuỗi có bước không hợp lệ:** 028 (PATH-05), 029 (PATH-06), 030 (PATH-07).
- **Chuỗi bị loại vì trùng:**
  - PATH-03 trùng 022.
  - PATH-04 trùng 020.
  - PATH-08 trùng 010.
- **Fixture:**
  - F-X luôn dựng bằng P→X (cạnh T4). Đơn hủy theo đường khác (C→X, hoặc user hủy qua API 2) không làm nguồn cho các cặp `canceled → *`.
  - Bước 2 câu hỏi mở 2 (dựng F-X bằng T4 hay API 2) chưa được quyết.
  - Mọi cặp xuất phát từ `delivered`/`canceled` chỉ dùng **một** lịch sử đơn.
- **Chuỗi PATH (026–030):** chấm mọi bước nhưng không nói bước sau làm gì khi bước trước Fail (Not run?). Riêng 030 không có read-back `pending` trước bước đầu.

## 3. Lớp tương đương (bước 1) → case

| Lớp | Case | Ghi chú |
|---|---|---|
| ID-V1…V3 | 001–003 | |
| ID-V4, ID-V5 (trạng thái kết thúc) | 016–025 | |
| ID-I1 (id không tồn tại) | 031 | |
| ID-I2…I5 (`0`, `-1`, `1.5`, `abc`) | 032–035 | |
| ID-I6 (số quá lớn) | 036 | Gate với {400, 404} |
| ID `1`, `01`, ` 1`, `1e0` | — | Ở mục "Không đưa vào bảng" (chưa có oracle) |
| ST-V1…V4 | 001–005 | |
| ST-V5 (`pending` làm đích) | 006, 009, 012, 016, 021 | |
| ST-V6 (trường thừa) | 061 | `total_amount` và chủ đơn chỉ quan sát (U-05) |
| ST-I1…I11 | 037–047 | ST-I2 gộp `Confirmed`/`CONFIRMED` vào 038 |
| BD-I1…I3 | 048, 049, 050 | 050 gộp 2 body |
| AU-V1 | 001 | |
| AU-I1…I5 | 051–055 | |
| AU-I6 (user role) | 056, 057, 058 | Đích chỉ có `confirmed` và `canceled` |
| AU-I7 (sai scheme) | 062 | Oracle yếu |
| `alg: none` | 070 | Gate 401 |
| XS-I1 | — | Ở mục "Không đưa vào bảng" |
| CT-V1, CT-V2 | 001, 066 | |
| CT-I1, CT-I2 | 063, 064 | Quan sát |

## 4. Security (bước 3) → case

| Kịch bản | Case |
|---|---|
| SC-01 user gọi API admin trên đơn của mình | 056 |
| SC-02a đơn của user khác | 058 |
| SC-02b user + id không tồn tại | 065 (quan sát; bước 3 coi 403 và 404 đều có căn cứ) |
| SC-03 user hủy `shipping` qua API admin | 057 |
| SC-04…SC-06 | 051–054 |
| SC-07 sai scheme | 062 |
| SC-08 giả mạo role | 055 |
| SC-09 `alg: none` | 070 |
| SC-10 id không tồn tại | 031 |
| SC-11 SQLi ở `:id` | 059 (3 payload) |
| SC-12 injection ở `status` | 060 (3 payload) |
| SC-13 mass assignment | 061 |
| SC-14 không lộ stack trace | 035, 049, C-07 trong `AS-ERR` |
| SC-15, SC-16 | Không đưa vào bảng |
| SC-17 body lớn | 069 (quan sát) |

**BFLA (OWASP API5) với token user:** chỉ thử từ `pending` (→ `confirmed`, → `canceled` trên đơn U2) và từ `shipping` → `canceled`. Không thử cạnh hợp lệ cho admin ở trạng thái khác (ví dụ `confirmed → shipping`, `shipping → delivered`). Cũng không có case nào tách riêng "chủ đơn dùng API admin để làm thao tác mà FR-10 cho user làm" (`pending → canceled`).

**Mass assignment:** 061 gửi `id` là `999999`, một đơn không tồn tại. Không có case nào gửi `id` của một đơn **có thật** khác để kiểm tra việc đổi nhầm đơn.

## 5. Contract (bước 4) → case

- `AS-OK` và `AS-ERR` gắn cho mọi case.
- C-02 cho response 200 phụ thuộc U-01. C-06 phụ thuộc U-04.
- Case schema riêng:

  | Mã | Case |
  |---|---|
  | SCH-01 | 001 |
  | SCH-02 | 007, 037 |
  | SCH-03 | 051 |
  | SCH-04 | 056 |
  | SCH-05 | 031 |
  | SCH-06 | 067 |
  | SCH-07 | 068 |
  | SCH-08 | 049 |

- `SNAP` (C-15, C-16): 031–036, 059, 060.
- C-13 (R1 so với R2) và C-08 chỉ là quan sát.
- **U-02:** OpenAPI của API 3 không khai báo 409, trong khi A9 chấp nhận 409.

## 6. Giả định A# → case

| A# | Nơi dùng |
|---|---|
| A1 | 031, 035–050, 059, 060; C-07 |
| A2 | `AS-ERR` (C-05) |
| A3 | 051–058, 062, 065, 070 |
| A5 | 032–036, 059 |
| A8 | Lấy id ở fixture; read-back 061, 067, 068 |
| A9 | 007–025 (trừ 010, 014), 028–030 |
| A10 | 015, 028 |
| A11 | 006, 010, 014, 019, 025, 038 |
| A13 | Chỉ ở mục "Không đưa vào bảng" |
| A4, A6, A7, A12, A14, A15 | Không dùng; thuộc API 1/API 2 |

## 7. Tổng hợp khoảng trống (đầu vào audit)

1. **Lịch sử đơn ở trạng thái kết thúc:** `canceled` chỉ dựng từ `pending`. Không có `canceled` dựng từ `confirmed` hay do user hủy qua API 2 làm nguồn cho X→*.
2. **BFLA với token user** chỉ thử ít cạnh. Không thử cạnh hợp lệ cho admin ở `confirmed`/`shipping`, và không có case "chủ đơn hủy `pending` qua API admin".
3. **Mass assignment `id`** chỉ dùng id không tồn tại.
4. **Chuỗi PATH** thiếu quy tắc Not run.
5. **Request viết tắt "Header như #…"** cần ghi đầy đủ khi đưa vào collection.
6. **Case quan sát có thể đã có oracle:**
   - 065 (A3 không đặt điều kiện theo việc đơn có tồn tại).
   - Phần `total_amount` của 061 (FR-08: tổng tiền do backend tính, không nhận giá trị từ client).
7. **Race giữa hai thao tác admin** trên cùng đơn (ví dụ `shipping` và `canceled` cùng lúc từ `confirmed`): không có case nào.
8. **OpenAPI:** chưa khai báo 409 cho API 3 (U-02).
