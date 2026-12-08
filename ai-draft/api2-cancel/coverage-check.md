# API 2 `PUT /api/orders/:id/cancel`: kiểm độ phủ bản AI đầu

Chat B thực hiện ở P04, ngày 2026-12-08 (giờ Asia/Saigon), log `EXEC-P04-001`.

**Phạm vi:**
- Chỉ đối chiếu nội bộ: bảng 43 case ở bước 5 (`api2-ai-draft.json`) so với các mô hình chính subagent đưa ra ở bước 1–4.
- **Không** gán VALID / INVALID / INCOMPLETE.
- **Không** đối chiếu với hành vi thật của SUT.
- Khoảng trống liệt kê ở đây là đầu vào cho audit, chưa phải kết luận.

**Quy ước:**
- Mã case viết tắt 3 số cuối, vd `009` là `API2-AI-009`.
- `B3` là bước 3 trong case.

## 1. Số liệu

| Kỹ thuật chính | Số case | Case |
|---|---|---|
| State | 8 | 001–008 |
| Security | 22 | 009–020, 030–037, 040, 041 |
| EP | 7 | 021, 024, 028, 029, 038, 039, 043 |
| BVA | 5 | 022, 023, 025, 026, 027 |
| Schema | 1 | 042 |
| **Tổng** | **43** | |

- **Priority:** High 13, Medium 16, Low 14.
- **Case quan sát:** 11 case (011, 019, 020, 027, 028, 029, 036, 037, 040, 041, 043). Còn 32 case có oracle.
- **Định dạng:** đủ 10 cột ở 43 dòng; ID liên tục 001–043, không trùng.
- **Schema có kiểm tường minh ở** 001, 003, 012, 021, 025, 042. Các case còn lại kiểm schema qua assertion chung CA (C-01…C-08).

## 2. Lớp tương đương / biên (bước 1) → case

| Lớp | Có case | Ghi chú |
|---|---|---|
| ID-V1 (`pending`), ID-V2 (`confirmed`) | 001, 002 | |
| ID-I1 (`shipping`), ID-I2 (`delivered`), ID-I3 (`canceled`) | 003, 004, 005 | 005 dùng đơn do admin hủy. Đơn do **user** hủy rồi hủy lại nằm ở 006 |
| ID-I4 (đơn của U2) | 009, 010, 035 | Chiều U1 → đơn U2. AU-I6 ở bước 1 là chiều U2 → đơn U1; bước 5 coi hai chiều là tương đương |
| ID-I5 (không tồn tại, `max_id+1`) | 025 | Giá trị đại diện `999999` không có case |
| ID-V3 (biên dưới `1`, biên trên `max_id`) | 026 (`1`), 001 (đơn mới nhất) | 026 có expected theo bảng điều kiện, thay đổi dữ liệu seed và phải chạy cuối suite |
| ID-I6…I9 (`abc`, `0`, `-1`, `1.5`) | 021–024 | |
| ID-I10 (SQLi) | 030, 031, 032 | |
| ID-I11 (số rất lớn), ID-I12 (`01`), ID-I13 (id rỗng) | 027, 028, 029 | Đều là case quan sát. ID-I12 **thiếu** biến thể `1e0` |
| AU-V1 | 001 | |
| AU-I1 (không token) | 012 | Chỉ ở `pending`. T11 (các trạng thái khác) bị loại với lý do cùng lớp |
| AU-I2 (sai scheme) | 013 (không có `Bearer`), 014 (`Basic`) | **Thiếu** biến thể `Token <T_U1>` |
| AU-I3 (`Bearer ` rỗng), AU-I4 (rác) | 015, 016 | 016 gồm 2 giá trị trong một case |
| AU-I5 (sai chữ ký) | 017; 018 (sửa payload sang U2) | |
| AU-X1 (admin), AU-X3 (`alg:none`) | 020, 019 | Đều là case quan sát. "Token của user đã xóa" ở mục Không đưa vào bảng |
| AU-X2 (hết hạn) | — | Không thiết kế (A13) |
| BD-V1 (không body), BD-V2 (`{}`) | 001, 038 | 038 có oracle yếu |
| BD-I1 (`status` thừa) | 033 | Chỉ dùng `delivered`. Biến thể `pending` bị loại vì cùng lớp |
| BD-I2 (`user_id` thừa trên đơn U2) | 035; 036 (trên đơn U1, quan sát) | |
| BD-I3 (JSON hỏng) | 039 | Expected 400 dựa trên A1 áp rộng, vì endpoint không khai `requestBody` |
| HD-V1/V2/V3 | 001, 038 | |
| HD-I1 (thiếu `X-Student-Id`) | — | Không thuộc spec SUT |
| HD-I2 (`text/plain`) | 043 | Case quan sát |
| (ngoài bước 1) mass assignment `total_amount`, `role` | 034, 037 | 037 là case quan sát |

## 3. Trạng thái (bước 2) → case

| Chuyển / đường | Có case | Ghi chú |
|---|---|---|
| T1–T5: chủ đơn hủy ở 5 trạng thái nguồn | 001–005 | Đủ 5/5 trạng thái nguồn (All States) |
| T6 / S1: hủy hai lần | 006 | |
| T7: U2 hủy đơn `pending` của U1 | 009 | Ngược chiều, xem ID-I4 |
| T8: BOLA ở `confirmed` | 010 | |
| T9: BOLA ở `shipping`/`delivered`/`canceled` | 011 | Case quan sát, chỉ ở `shipping` |
| T10 / S6: không token rồi chủ đơn hủy | 012 | |
| T11: không token ở các trạng thái khác | — | Bị loại, cùng lớp với 012 |
| T12: admin gọi API 2 | 020 | Case quan sát (A12) |
| T13: hủy đồng thời | 040 | Case quan sát. Bước 2 ghi "không thiết kế"; bước 5 đổi thành case quan sát |
| S2, S3: đơn đã hủy không đi tiếp qua API 3 | 007, 008 | **Bước chính là API 3.** Oracle thuộc FR-10 cho API 3, không phải API 2 |
| S4: hủy bị từ chối ở `shipping`, admin vẫn giao được | 003 B3–B4 | B3 là API 3 |
| S5: BOLA rồi chủ đơn hủy | 009 B3–B4 | |
| S7: đơn do admin hủy, user hủy lại | 005 | |

**Fixture:** FX-P/C/S/D/X. Precondition của mọi case có read-back trước bước chính; nếu sai thì BLOCKED. Khoảng trống:
- Body checkout `POST /api/checkout` trong FX-P chỉ có `shipping_address`. Không có `total_amount`, trong khi bước 3 của API 3 và spec §4.3 có trường này. Cần kiểm lại với spec.
- Fixture dùng API 3 để đưa đơn tới `confirmed`/`shipping`/`delivered`/`canceled`. Nếu API 3 sai, case chuyển sang BLOCKED, không FAIL.
- Đơn U2 cần `POST /api/register` và đăng nhập U2.

## 4. Security (bước 3) → case

| Kịch bản | Case |
|---|---|
| SC-01 BOLA | 009, 010, 011 |
| SC-02 BOLA qua body | 035 |
| SC-03a–d (thiếu, sai hoặc rác token) | 012–016 |
| SC-04a/b/c (sai chữ ký, giả danh, `alg:none`) | 017, 018, 019 |
| SC-05 admin gọi | 020 |
| SC-06 hủy khi `shipping` | 003 |
| SC-07a–c SQLi | 030–032 |
| SC-08 id biên | 022, 023, 025, 027 |
| SC-09a–e mass assignment | 033, 034, 035/036, 037 (SC-09b bị loại, cùng lớp với 033) |
| SC-10a lộ stack khi JSON hỏng | 039 |
| SC-10b so thông báo 404 | Chỉ so status (C-17: 009 với 025). Bỏ so nguyên văn (A2) |
| SC-10c thứ tự kiểm | 011 (case quan sát) |
| SC-11a/b/c | 006, 040, 005 |
| SC-12 method khác | 041 (gộp 3 method trong một case quan sát) |

**SEC theo mức áp dụng:**
- SEC-02: 012–019.
- SEC-05: 030–032.
- SEC-06 suy rộng: 037.
- SEC-01, SEC-04, SEC-07: N/A (bước 3).

**OWASP API Top 10:**
- API1: 009–011, 035.
- API2: 012–019.
- API3: 033–037.
- API5: 020.
- API8: 039.
- API9: 041.
- API4 (giới hạn kích thước/tần suất): không có case vì chưa có oracle.

## 5. Contract (bước 4) → case

| Assertion / case contract | Case |
|---|---|
| CA: C-01…C-08 | Mọi case. Case quan sát chỉ dùng C-07, C-08 |
| C-09…C-13 (read-back `GET /api/orders/:id`) | Mọi case có fixture |
| C-14 (my-orders), C-15 (admin/orders) | 042, 009, 035; C-15 cũng có ở 010, 011 |
| C-16 (snapshot sau SQLi) | 030 (chỉ ở 030, không có ở 031, 032) |
| C-17 (status 404 so với BOLA) | 009 ↔ 025 |
| C-18 (`password`/`reset_token`) | Tùy chọn, không thành case |
| CT-200 / 400 / 400-format / 401 / 404 / 404-BOLA / readback-list | 001 / 003 / 021 / 012 / 025 / 009 / 042 |

**Oracle chưa thống nhất** (bước 4 §3; bước 5 không quyết):
- U-01: OpenAPI của API 2 chỉ khai 200/400/401/404, không có 403 (A4) và 409 (A9).
- U-02: body 200 rỗng hoặc không phải JSON có tính FAIL ở C-02/C-03 không.
- U-03: mô tả 400 của API 2 chỉ nói chuyển trạng thái không hợp lệ.

## 6. Giả định A# → case

| A# | Nơi dùng |
|---|---|
| A1 | 025, 027 (tham khảo), 039; C-07, C-08 ở mọi case |
| A2 | CA (C-05/C-06) ở mọi case âm |
| A3 | 012–018 |
| A4 | 009, 010, 011 (tham khảo), 035 |
| A5 | 021–024, 030–032 |
| A8 | Lấy id đơn ở fixture; read-back 001, 034, 042 |
| A9 | 003–008 |
| A12 | 020 (case quan sát) |
| A13 | Chỉ ở mục Không đưa vào bảng |
| A6, A7, A10, A11, A14, A15 | Không dùng; thuộc API 1/API 3 |

## 7. Tổng hợp khoảng trống (đầu vào audit)

1. **Case kiểm API khác.** 007 và 008 có bước chính là API 3, nên kết luận của chúng là về FR-10 của API 3. B3 của 003 cũng vậy. Cần quyết giữ trong bộ API 2, chuyển sang API 3, hay đổi thành bước phụ.
2. **Expected nhiều nhánh.**
   - 026 phụ thuộc đơn id `1` của seed và đổi dữ liệu seed.
   - 033 và 034 chấp nhận 200 hoặc 400 "khi RB vẫn `pending`". Trường hợp 400 không có oracle.
   - 038 (`{}`) có oracle yếu.
   - 039 dựa trên A1 áp rộng.
3. **Gộp nhiều biến thể trong một case.** 016 (2 token), 041 (3 method). Một bước FAIL sẽ che kết quả các bước còn lại.
4. **Thiếu biến thể.** AU-I2 `Token <T_U1>`, ID-I12 `1e0`, ID-I5 `999999`. C-16 (snapshot) chỉ có ở 030.
5. **BOLA một chiều.** Có U1 → đơn U2; không có U2 → đơn U1 (AU-I6 theo bước 1). BOLA ở `delivered`/`canceled` chỉ là quan sát gộp ở 011.
6. **Fixture checkout thiếu `total_amount`** (spec §4.3). 034 cần `total_amount` ban đầu để so sánh.
7. **Thông báo lỗi.** Không có case kiểm FR-10 "trả về lỗi với thông báo phù hợp" ngoài việc thông báo không rỗng (A2). Đây là giới hạn đã chấp nhận ở A2.
8. **OpenAPI.** U-01: OpenAPI không khai 403/409 cho API 2, trong khi A4/A9 chấp nhận hai mã này. Cần quyết có sửa OpenAPI không.
