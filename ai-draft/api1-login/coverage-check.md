# API 1 `POST /api/login`: kiểm độ phủ bản AI đầu

Chat B thực hiện ở P02, 2026-12-03 (Asia/Saigon), log `EXEC-P02-001`.

**Phạm vi của tệp này**
- Chỉ đối chiếu nội bộ: bảng 43 case ở bước 5 (`api1-ai-draft.json`) được so với các mô hình mà chính subagent đưa ra ở bước 1–4.
- Không gán VALID / INVALID / INCOMPLETE.
- Không đối chiếu với hành vi thật của SUT.
- Khoảng trống liệt kê ở đây là đầu vào cho P03 (audit và extend), chưa phải kết luận.

**Cách đọc mã case**
- Mã case ghi 3 chữ số cuối, ví dụ `010` là `API1-AI-010`.
- `s4` là bước 4 trong case.
- Số liệu cột/ID lấy từ `_tools/HW06/ai_draft_table_to_json.py`. Ánh xạ lớp/chuyển trạng thái do chat B đọc bảng và gán tay.

## 1. Số case theo kỹ thuật

| Kỹ thuật chính (thành phần đầu cột "Kỹ thuật") | Số case | Case |
|---|---|---|
| EP | 14 | 001–004, 006–009, 012–017 |
| BVA | 3 | 005, 010, 011 |
| State | 7 | 019–025 |
| Security | 18 | 018, 026–042 |
| Schema | 1 | 043 |
| **Tổng** | **43** | |

**Tính cả kỹ thuật phụ (một case có thể đếm nhiều lần):**

| Kỹ thuật | Số case | Case |
|---|---|---|
| EP | 16 | 14 case chính, cộng 032, 033 |
| BVA | 6 | 005, 010, 011, 019, 020, 021 |
| State | 11 | 019–025, 029, 037, 038, 039 |
| Security | 19 | 018, 024, 026–042 |
| Schema | 6 | 001, 014, 020, 034, 035, 043 |

**Theo priority:** High 20, Medium 19, Low 4.

**Định dạng:**
- Đủ 10 cột ở cả 43 dòng.
- ID liên tục từ 001 đến 043, không trùng.

**Request/bước:** có 24 case gồm nhiều request, tức data-driven hoặc chuỗi lockout. Số request thật khi chạy sẽ lớn hơn 43.

## 2. Lớp tương đương / biên (bước 1) → case

| Lớp | Có case | Ghi chú |
|---|---|---|
| E-V1 email đã đăng ký, role user | 001 (và mọi bước 200) | |
| **E-V2 email admin** | **không** | Subagent loại vì 5 tệp được đọc không có fixture admin |
| E-I1 email chưa đăng ký | 003, 024 s2 | |
| E-I2 sai định dạng | 004 | Có 3 trên 5 giá trị biên; **thiếu** `test@@domain.com` và `te st@domain.com` |
| E-I3 email rỗng | 005 | |
| E-I4 chỉ khoảng trắng | 006 | **Thiếu** biến thể `"\t"` |
| E-I5 thiếu `email` | 007 | |
| E-I6 email sai kiểu | 008, 033 | |
| E-I7 SQLi ở email | 026, 027, 028 | |
| **E-B1 email có khoảng trắng đầu/cuối** | Chỉ trong lúc khóa (039 s5) | Không có case ở trạng thái bình thường vì chưa có oracle |
| **E-B2 email khác hoa/thường** | Chỉ trong lúc khóa (039 s4) | Như trên |
| **E-B3 email rất dài** | **không** | Chưa có oracle |
| P-V1 đúng mật khẩu | 001 (và mọi bước 200) | |
| P-I1 sai mật khẩu | 009 | |
| P-I2 khác hoa/thường | 010 s1 | |
| P-I3 thiếu/thừa 1 ký tự | 010 s2, s4 | |
| P-I4 password rỗng | 011 | |
| P-I5 thiếu `password` | 012; 022 s3; 023 s3 | |
| P-I6 password sai kiểu | 013, 031, 032 | |
| P-I7 SQLi ở password | 029, 030 | |
| P-I8 password 1 ký tự | 010 s5 | |
| **P-B1 password có khoảng trắng** | **không** | Chưa có oracle |
| **P-B2 password rất dài** | **không** | Chưa có oracle |
| B-V1 JSON đúng | 001 | |
| B-V2 có `charset=utf-8` | 002 | |
| B-V3 trường thừa | 040 (`role`), 041 (`id`, `is_admin`), 038 (`login_attempts`, `locked_until`, trong lúc khóa) | |
| B-I1 JSON hỏng | 014 | Chỉ 1 dạng. **Thiếu** biến thể dấu phẩy thừa và nháy đơn |
| B-I2 body rỗng | 015 | |
| B-I3 object rỗng `{}` | 016 | |
| B-I4 JSON không phải object | 017 | |
| **B-I5 Content-Type khác JSON** | **không** | Chưa có oracle (OpenAPI không khai 415) |
| **B-B1 trùng khóa JSON** | **không** | Chưa có oracle |
| **B-B2 body rất lớn** | **không** | Chưa có oracle |
| H-V1 có `X-Student-Id` | Mọi case | |
| **H-I1 thiếu `X-Student-Id`** | **không** | Header là yêu cầu của bài tập, không thuộc spec SUT |
| H-V2, H-V3 | 001 | |
| H-V4 `Authorization` thừa | 002 | Chỉ dùng token rác. **Thiếu** biến thể token của tài khoản khác |
| (ngoài bước 1) credentials trên query string | 018 | |

## 3. Chuyển trạng thái lockout (bước 2) → case

| Chuyển / đường | Có case | Ghi chú |
|---|---|---|
| T01 S0 –ok→ S0 | 001, 019 | |
| T02 S0 –wr→ S1 | 009, 019 s1 | |
| T03 S1 –wr→ S2 | 019 s4 | |
| T04 S2 –wr→ L (lần sai thứ 3) | 020 s3, 021, 023, 025, 037–039 | Expected chấp nhận 401 hoặc 403 (A14) |
| T05 S1 –ok→ S0 | 019 s2, 010 s3 | |
| T06 S2 –ok→ S0 | 019 s5 | |
| T07 L –ok (t<30)→ L = 403 | 020 s4, s6; 025 s5; 037; 038 s5 | |
| T07-C đăng nhập được khi đang khóa | 020, 025, 037, 038, 039 | |
| T08 L –wr→ L | 020 s5 | |
| T09, T10 hết khóa → ok = 200 | 021 s4 | |
| T10-C vẫn khóa sau 30 s | 021 s4 | |
| **T11 X –wr (sai ngay sau khi hết khóa)** | **không** | Chưa có oracle: bộ đếm có reset khi hết khóa không. Bước 2 SP-09 chỉ để quan sát |
| T12 thiếu trường không tính vào bộ đếm | 022 | |
| T12-C | 022 s4 | |
| **T13 rỗng / sai kiểu / JSON hỏng có tính vào bộ đếm không** | **không** | Case 400 chỉ có 1 request, không có bước đăng nhập kiểm tiếp. Chỉ suy rộng từ A15 |
| **T14 thiếu trường trong lúc khóa** | **không** | Chưa có oracle về thứ tự kiểm (validation hay khóa trước) |
| T15 email không tồn tại không tác động tài khoản A | 024 | |
| T16, T16-C khóa độc lập giữa các tài khoản | 025 | |
| **T17 thử trong lúc khóa có gia hạn khóa không** | **không** | Chưa có oracle (SP-11) |
| T18 không khóa ngay từ lần sai 1 | 019 s1 | |
| T19 bộ đếm không tăng 2 mỗi lần | 019 s5 | |
| SP-04 bộ đếm về 0 sau khi hết khóa và đăng nhập đúng | 021 s5–s7 | |
| SP-06 thiếu trường không reset chuỗi sai | 023 | Oracle suy ra từ A15; bước 2 ghi "cần SV xác nhận" |

**Biên thời gian:**
- Mốc có case: chỉ t=+27 (còn khóa, case 020) và t=+33 (hết khóa, case 021).
- **Mốc không có case:** t=+29, +30, +31. Bước 2 chỉ để quan sát vì chưa có oracle biên đóng/mở và dễ flaky.
- **Không có case** nào kiểm lần đăng nhập đúng ở t≈+31…+60 để phát hiện khóa kéo dài hơn 30 s, ngoài mốc +33.

**Bộ đếm:** BVA số lần sai 2/3/4 được phủ qua 019 (2 lần thì chưa khóa) và 020 (lần 3 khóa, lần 4 và 5 bị chặn).

## 4. SEC-01…SEC-07 → case

| SEC | Case | Ghi chú |
|---|---|---|
| SEC-01 | 001, 034, 035 | Cùng assertion chung AC: `user` không có `password`, body không chứa mật khẩu đã gửi (G-06) ở mọi case |
| SEC-02 | 035, 036 | 036 chỉ assert "khác 401" ở `GET /api/users/me` |
| SEC-03 | 040 | Oracle một phần: role của tài khoản mới là giả định U-10, không có A# |
| SEC-04 | — | N/A (yêu cầu UI). Case 042 chỉ kiểm mã trả về |
| SEC-05 | 026–030 | |
| SEC-06 | — | N/A (thuộc API hồ sơ). Rủi ro mass assignment đã kiểm ở 040, 041, 038 |
| SEC-07 | 034, 035 | 034 có precondition `forgot-password` |

**OWASP API Top 10:**
- API2: lockout, SQLi, NoSQLi, JWT.
- API3: 034, 038, 040, 041.
- API4: **không có case**.
- API6: **không có case**.
- API8: AC (G-04), 014.
- API1, API5, API7, API9, API10: N/A (lý do ở bước 3).

## 5. Schema / contract → case

| Response | Case kiểm schema tường minh | Ngoài ra (qua AC) |
|---|---|---|
| 200 `LoginResponse` + trường cấm `password`/`reset_token` | 001 (đầy đủ), 034 (khi có `reset_token`), 035 (cấu trúc JWT), 043 (trường nullable có giá trị) | Mọi bước trả 200: 002, 010, 019, 021, 022, 024, 029, 030, 036, 040, 041 |
| 400 `BadRequest400` / `ErrorResponse` | 014 (JSON hỏng: kiểm Content-Type JSON, không HTML) | 005, 007, 008, 011–013, 015–018, 022 s3, 023 s3, 031–033 |
| 401 `ErrorResponse`, cùng thông báo | 024 (`m1.error == m2.error`) | 003, 004, 009, 026–029, 042 |
| 403 `Locked403` | 020 s4–s6 | 023 s5, 025 s5, 037, 038, 039 (cho phép 400/401/403) |
| Content-Type `application/json` | 014, 042 | Mọi case (G-02) |

**Khoảng trống contract**
- Assertion E-03 "cùng thông báo cho email không tồn tại và sai mật khẩu" chỉ có ở 024. Case 003 và 004 không so sánh với một response sai mật khẩu.
- **Không có case** so thông báo 403 khi khóa với thông báo 401. Bước 2 ghi "chưa có oracle".
- **U-01:** A2 cho phép `message` thay cho `error`, nhưng bảng chấm theo `error` của OpenAPI. Mâu thuẫn này chưa được SV quyết.
- **U-02:** A15 chấp nhận 423/429 nhưng OpenAPI chỉ khai 403.
- Bước 4 §4.3 đề xuất tự kiểm assertion bằng body sai mẫu, nhưng không thành case. Đây là việc kiểm harness, P03/P05 có thể làm.

## 6. Giả định A# → case

Đếm theo các case có nhắc A# trong cột "Nguồn oracle", "Expected body/schema" hoặc "Bước".

| A# | Số case | Case |
|---|---|---|
| A1 | 18 | 005–008, 011–018, 022, 026, 028, 031–033 |
| A2 | 2 tường minh, còn lại qua AC | 003, 014 |
| A6 | 2 | 001, 034 |
| A7 | 8 | 003, 004, 006, 024, 026, 027, 028, 042 |
| A13 | 0 | Chỉ ở mục "Không đưa vào bảng" (07f, 07h) |
| A14 | 10 | 009, 010, 019, 020, 023, 025, 029, 037, 038, 039 |
| A15 | 10 | 007, 010, 012, 016, 019, 020, 021, 022, 023, 029 |
| A3, A4, A5, A8–A12 | 0 | Thuộc API 2/3. Không áp dụng cho login |

**Case có expected là oracle suy ra hoặc một phần, không trực tiếp từ SRS/spec/A#** (subagent tự ghi):

| Case | Căn cứ |
|---|---|
| 023 | Suy từ A15 |
| 035 | JWT 3 đoạn, `alg` khác `none` |
| 036 | |
| 039 | |
| 040 | U-10: role mặc định |
| 041 | |
| 043 | |

P03 nên quyết từng case này có giữ làm gate hay không.

## 7. Tổng hợp khoảng trống chính (đầu vào P03)

1. **Không có case cho lớp "chưa có oracle":**
   - E-B1, E-B2 ở trạng thái thường; E-B3; P-B1, P-B2.
   - B-I5 (Content-Type khác); B-B1, B-B2.
   - H-I1; `GET /api/login`.
   - Bộ AI loại toàn bộ các lớp này thay vì thiết kế case quan sát.
2. **Lockout:**
   - Không phủ T11 (sai ngay sau khi hết khóa), T13 (input 400 có tính vào bộ đếm), T14, T17 (gia hạn khóa).
   - Không có mốc quanh biên 30 s (+29…+31).
   - Không có case quan sát độ dài khóa thực tế, ví dụ đăng nhập đúng ở nhiều mốc sau 30 s.
3. **Fixture:** không có admin (E-V2), nên chưa kiểm `user.role = admin` và role trong JWT của admin.
4. **Enumeration:**
   - Chỉ một cặp so sánh (024).
   - Không so sánh email sai định dạng với sai mật khẩu.
   - Không so sánh thông báo 403 khi khóa.
   - Không đo thời gian phản hồi.
5. **Biến thể data-driven bị rút gọn so với bước 1:** E-I2 (2 giá trị), E-I4 (`\t`), B-I1 (2 dạng), H-V4 (token tài khoản khác).
6. **Oracle chưa thống nhất (cần SV/P03):** U-01 (`error` hay `message`), U-02 (423/429 với OpenAPI), U-10 (role mặc định), SP-06 / case 023 (diễn giải A15).
7. **Phụ thuộc thời gian:** các case 020, 021, 025, 037, 038, 039 cần chờ thật (tới +33 s) và mỗi case một tài khoản riêng. Bước 5 đề xuất chạy sau cùng.
8. **Precondition có gọi API khác:**
   - `POST /api/register` ở gần như mọi case.
   - `POST /api/forgot-password` ở 034.
   - `PUT /api/users/me` ở 043.
   - Khi triển khai collection cần kiểm các precondition này trong Setup.
