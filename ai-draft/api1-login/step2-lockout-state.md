# API 1 `POST /api/login` — Bản AI đầu, bước 2: Mô hình trạng thái lockout

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-03T15:01:28+07:00 → output 2026-12-03T15:03:30+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 2/5 — Mô hình trạng thái lockout cho `POST /api/login` (state transition testing). Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1 của bạn (các lớp tương đương). Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Mô hình trạng thái theo FR-02 (sai từ 3 lần liên tiếp → khóa 30 giây; bộ đếm tăng mỗi lần sai; đăng nhập đúng; điều gì xảy ra khi hết 30 giây) kết hợp giả định đã chấp nhận A14, A15 (và A1/A2/A7 nếu liên quan, vd request thiếu trường có tính vào bộ đếm không). Định nghĩa rõ từng trạng thái (ví dụ số lần sai liên tiếp hiện tại, đang khóa, hết khóa…) và các sự kiện (đúng mật khẩu, sai mật khẩu, thiếu/rỗng trường, email không tồn tại, thử trong lúc khóa, thời gian trôi qua ≥30 s / <30 s…).
2. Bảng chuyển trạng thái (state table): trạng thái nguồn × sự kiện → trạng thái đích + expected status/body + nguồn oracle (FR-02 / A#). Ghi rõ cặp (trạng thái, sự kiện) nào hợp lệ, cặp nào là chuyển "không hợp lệ/không được xảy ra" (ví dụ đăng nhập thành công khi đang khóa), và cặp nào SRS/A# không quy định ("chưa có oracle").
3. Các đường cần phủ: phủ mọi trạng thái, mọi chuyển hợp lệ (0-switch), các cặp chuyển liên tiếp quan trọng (1-switch), và các chuyển không hợp lệ cần thử. Với mỗi đường: chuỗi bước cụ thể (thứ tự request, mật khẩu đúng/sai, thời điểm chờ tính bằng giây so với lần sai kích hoạt khóa), expected sau từng bước.
4. Biên thời gian: các mốc nên kiểm quanh 30 giây (trước, ngay biên, sau) và độ chính xác thực tế cần chấp nhận khi đo qua mạng; ghi rõ giả định khi oracle không nói.
5. Ghi chú precondition/isolation: mỗi đường dùng tài khoản riêng hay chung, cách tránh ảnh hưởng giữa các case.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 2/5: Mô hình trạng thái lockout cho `POST /api/login` (FR-02)

Nguồn oracle là FR-02, OpenAPI `/api/login` (`x-state-machine` và `Locked403`), cùng giả định A1, A2, A7, A14, A15. Kỹ thuật theo slide S06.1 tr.2, 4–5, 9, 15, 17–19.

Ở bước này tôi không đọc thêm tệp nào. Toàn bộ trích dẫn lấy từ nội dung đã đọc ở bước 1.

---

## 1. Mô hình trạng thái

### 1.1 Phạm vi mô hình
- Lockout tính **theo tài khoản (theo email đã đăng ký)**. Căn cứ: FR-02 viết "tài khoản bị tạm khóa".
- Mô hình mô tả trạng thái của **một tài khoản mục tiêu** `A`, được tạo mới qua `POST /api/register`.

### 1.2 Trạng thái

| ID | Tên | Định nghĩa | Nguồn |
|---|---|---|---|
| S0 | Chưa sai | Không khóa, số lần sai liên tiếp = 0. Đây là trạng thái đầu của tài khoản mới đăng ký. Việc tài khoản mới có bộ đếm = 0 là giả định tự nhiên, **SRS không nói rõ** | OpenAPI `S0_no_failure` |
| S1 | Sai 1 lần | Không khóa, đếm = 1 | OpenAPI `S1_one_failure` |
| S2 | Sai 2 lần | Không khóa, đếm = 2 | OpenAPI `S2_two_failures` |
| L | Đang khóa | Thời gian kể từ lần sai thứ 3 (gọi là `t0`) nhỏ hơn 30 s | FR-02; OpenAPI `LOCKED`; A14 |
| X | Hết khóa | Đã qua ≥ 30 s kể từ lần kích hoạt khóa và chưa có request nào. Giá trị bộ đếm ở trạng thái này **chưa có oracle** | FR-02 "tạm khóa 30 giây"; OpenAPI `correct_password_after_30s` |

Tôi tách riêng X vì OpenAPI chỉ quy định sự kiện "đúng mật khẩu sau 30 s" từ LOCKED. Với sự kiện "sai mật khẩu sau 30 s", SRS và A# đều im lặng.

### 1.3 Sự kiện (ánh xạ về các lớp của bước 1)

| ID | Sự kiện | Lớp bước 1 | Ghi chú |
|---|---|---|---|
| ok | `A` + đúng mật khẩu | E-V1 + P-V1 | |
| wr | `A` + sai mật khẩu, đúng kiểu | P-I1; P-I2, P-I3, P-I7, P-I8 cũng tương đương | Mỗi lần +1 (FR-02, "đúng 1 đơn vị") |
| mis | `A` + thiếu `password` | P-I5 | A15: bị validation từ chối (400), **không tính** vào bộ đếm |
| inv | `A` + password rỗng hoặc sai kiểu, hoặc body hỏng | P-I4, P-I6, B-I1…B-I4 | Coi như `mis`. Đây là **suy rộng từ A15**, không có oracle trực tiếp. Chỉ dùng làm quan sát |
| nx | Email không tồn tại hoặc sai định dạng | E-I1, E-I2 | Không có tài khoản nào bị tác động. Trả 401* (A7) |
| oth | Tài khoản khác `B` đăng nhập đúng | — | Kiểm tính độc lập giữa các tài khoản |
| τ<30 / τ≥30 | Thời gian trôi qua kể từ `t0` | — | Sự kiện thời gian, không gửi request |

**Ký hiệu expected:**
- 401* = 401, `{error: string}`, cùng thông báo cho sai email và sai mật khẩu (FR-02, A2, A7).
- 403L = mã khóa 403 (chấp nhận 423/429), thông báo không lộ nguyên nhân cụ thể (A15, OpenAPI `Locked403`).
- Mọi phản hồi khác 200 đều **không được chứa `token`**.

---

## 2. Bảng chuyển trạng thái (state table: trạng thái × sự kiện)

**Ghi chú cột "Phân loại":**
- **H** = chuyển hợp lệ, có oracle.
- **C** = chuyển bị cấm. Đây là kết quả **không được xảy ra**; nếu SUT làm vậy thì là lỗi.
- **?** = SRS và A# không quy định (chưa có oracle).

| # | Nguồn | Sự kiện | Đích | Expected | Phân loại | Nguồn oracle |
|---|---|---|---|---|---|---|
| T01 | S0 | ok | S0 | 200 + `LoginResponse` | H | Spec §1.2; FR-02; OpenAPI |
| T02 | S0 | wr | S1 | 401* | H | FR-02; A14 |
| T03 | S1 | wr | S2 | 401* | H | FR-02; A14 |
| T04 | S2 | wr | L (bắt đầu đếm từ `t0`) | 401* **hoặc** 403L, cả hai đều chấp nhận ở chính lần này | H | FR-02 "từ 3 lần trở lên"; A14 |
| T05 | S1 | ok | S0 | 200 | H | A15 (đăng nhập đúng thì reset bộ đếm, vì FR-02 nói "liên tiếp") |
| T06 | S2 | ok | S0 | 200 | H | A15; OpenAPI `any_unlocked → correct_password → S0` |
| T07 | L | ok (τ<30) | L | **403L**, không có token | H (khi đúng 403L) | A14 ("kể cả đúng MK"); A15; OpenAPI |
| T07-C | L | ok (τ<30) | S0 | 200 | **C** | FR-02; A14 |
| T08 | L | wr (τ<30) | L | 403L | H | A15 "mọi lần thử trong 30 s"; OpenAPI |
| T09 | L | τ≥30 (không request) | X | (không có response) | H | FR-02 "tạm khóa 30 giây" |
| T10 | X | ok | S0 | 200 | H | OpenAPI `correct_password_after_30s → S0` |
| T10-C | X | ok | L | 403L (khóa vĩnh viễn hoặc khóa quá 30 s) | **C** | FR-02 |
| T11 | X | wr | S1 (401*) **hoặc** L mới (401*/403L) | — | **?** | Chưa có oracle: FR-02 "từ 3 lần trở lên" có thể hiểu là bộ đếm chưa reset |
| T12 | S0/S1/S2 | mis | Giữ nguyên | 400 | H | A1, A15 |
| T12-C | S2 | mis | L | Lần `ok` kế tiếp trả 403L | **C** | A15 |
| T13 | S0/S1/S2 | inv | Giữ nguyên | 400 | ? (suy rộng) | Mã 400 có oracle từ A1. Việc **không tính vào bộ đếm** chỉ là suy rộng từ A15 |
| T14 | L | mis / inv (τ<30) | L | 400 hoặc 403L (thứ tự kiểm validation hay khóa trước **chưa có oracle**). Bắt buộc không 200 | ? | A1 và A14 xung đột |
| T15 | S0/S1/S2/L | nx | Giữ nguyên | 401* | H | A7; FR-02. Lockout theo tài khoản nên `A` không bị tác động |
| T16 | L | oth (`B` ok, τ<30) | `A` vẫn L; `B` ở S0 | `B` nhận 200 | H | FR-02 "tài khoản bị tạm khóa" |
| T16-C | L | oth | — | `B` nhận 403L | **C** | FR-02 |
| T17 | L | ok/wr ở τ<30, rồi chờ ≥30 s tính từ `t0` | ? | Khóa có được gia hạn bởi các lần thử trong lúc khóa hay không | **?** | Chưa có oracle (FR-02 không nói) |
| T18 | S0 | wr ×1 | L | 403L ngay lần 1 | **C** | A14 (lần sai 1–2 trả 401) |
| T19 | S1 | wr | L | Lần `ok` kế tiếp trả 403L (bộ đếm tăng 2) | **C** | FR-02 "đúng 1 đơn vị"; A14 |

Không quy định thêm: thông báo 403L có giống thông báo 401* hay không. FR-02 chỉ yêu cầu "không lộ chi tiết nguyên nhân". Phần này **chưa có oracle**, chỉ kiểm `error` là chuỗi không rỗng.

---

## 3. Các đường cần phủ

Thời gian `t` tính bằng giây so với `t0`, là lúc client **nhận được response** của lần sai thứ 3. Các bước trước `t0` gửi liên tiếp, không chờ.

**Phủ:**
- **All states:** S0, S1, S2, L, X.
- **0-switch:** T01–T10, T12, T15, T16.
- **1-switch quan trọng:**
  - wr→ok→wr (reset rồi đếm lại)
  - wr→wr→wr→ok (BVA 2/3/4 lần)
  - L→τ≥30→ok→wr (sau khi hết khóa, bộ đếm phải về 0)
  - wr→wr→mis→wr (`mis` không reset và không đếm)
- **Chuyển cấm cần thử:** T07-C, T10-C, T12-C, T16-C, T18, T19, và trường hợp không reset sau `ok`.

### SP-01: Đường thành công cơ bản (T01)
| Bước | Request | Expected | Trạng thái |
|---|---|---|---|
| 1 | ok | 200, khớp schema O-1 | S0 |

Có thể gộp với TC-gộp-V1 của bước 1.

### SP-02: Đếm đúng 1 đơn vị, reset sau đăng nhập đúng, BVA "2 lần sai thì chưa khóa"
Phủ T02, T05, T03, T06 và chuyển cấm T18, T19.
| Bước | Request | Expected | Trạng thái | Bắt lỗi gì |
|---|---|---|---|---|
| 1 | wr | 401* | S1 | T18: khóa ngay lần 1 |
| 2 | ok | 200 | S0 | Phủ T05 |
| 3 | wr | 401* | S1 | |
| 4 | wr | 401* | S2 | Nếu bước 2 không reset, đây là lần sai thứ 3 tích lũy và có thể kích hoạt khóa |
| 5 | ok | **200** | S0 | Trả 403L nghĩa là có một trong ba lỗi: không reset ở bước 2, bộ đếm tăng 2 (T19), hoặc khóa khi mới 2 lần sai |
| 6 | wr | 401* | S1 | Bộ đếm về 0 sau bước 5 |

### SP-03: Kích hoạt khóa và thử trong lúc khóa (BVA lần 3/4/5, biên trong 30 s)
Phủ T02, T03, T04, T07, T08 và chuyển cấm T07-C.
| Bước | `t` | Request | Expected | Trạng thái |
|---|---|---|---|---|
| 1 | — | wr | 401* | S1 |
| 2 | — | wr | 401* | S2 |
| 3 | 0 (`t0`) | wr | 401* hoặc 403L (A14) | L |
| 4 | ≈ +1 | **ok** | **403L**, không có token. Nếu 200 thì vi phạm T07-C | L |
| 5 | ≈ +3 | wr | 403L | L |
| 6 | **+27** | ok | 403L (trước biên, còn khóa) | L |

Kiểm thêm: body 403L có `error` là chuỗi, không chứa "sai mật khẩu" hay số lần sai cụ thể (A15). Đây là kiểm tra mềm, không kiểm nguyên văn câu (A2).

Bước 6 vẫn có expected 403L dù khóa có được gia hạn hay không (T17), nên gộp được vào đường này.

### SP-04: Hết khóa, đăng nhập đúng, sau đó bộ đếm về 0
Phủ T09, T10 và chuyển cấm T10-C.
| Bước | `t` | Request | Expected | Trạng thái |
|---|---|---|---|---|
| 1–3 | ≤ 0 | wr ×3 | 401*, 401*, 401*/403L | L |
| — | 0 → +33 | **Không gửi request nào** (tránh rủi ro gia hạn khóa ở T17) | — | X |
| 4 | +33 | ok | **200**. Nếu 403L thì vi phạm T10-C | S0 |
| 5 | — | wr | 401* | S1 |
| 6 | — | wr | 401* (chưa khóa lại, vì bộ đếm đã reset sau bước 4 theo A15) | S2 |
| 7 | — | ok | 200 (dọn trạng thái về S0) | S0 |

### SP-05: `mis` không tính vào bộ đếm
Phủ T12 và chuyển cấm T12-C.
| Bước | Request | Expected | Trạng thái |
|---|---|---|---|
| 1 | wr | 401* | S1 |
| 2 | wr | 401* | S2 |
| 3 | mis (`{"email": A}`) | 400 | S2 (không đổi) |
| 4 | ok | **200**. Nếu 403L thì `mis` đã bị tính là lần sai thứ 3 | S0 |

### SP-06: `mis` không reset chuỗi sai liên tiếp
Đây là 1-switch S2 →mis→ S2 →wr→ L.
| Bước | Request | Expected | Trạng thái |
|---|---|---|---|
| 1–2 | wr ×2 | 401*, 401* | S2 |
| 3 | mis | 400 | S2 |
| 4 | wr | 401* hoặc 403L | L |
| 5 | ok | 403L | L |

Oracle **suy ra** từ A15: "không tính vào bộ đếm" được hiểu là bộ đếm giữ nguyên, không bị reset. Cần SV xác nhận. Nếu SV không chấp nhận cách hiểu này thì chuyển đường sang dạng quan sát.

### SP-07: Email không tồn tại không ảnh hưởng tài khoản `A`, và thông báo không lộ nguyên nhân
Phủ T15.
| Bước | Request | Expected |
|---|---|---|
| 1 | `A` wr | 401*, lưu thân lỗi `m1` |
| 2 | nx (`nobody.<run>@domain.com`) | 401*, lưu thân lỗi `m2`. Yêu cầu `m2.error == m1.error` (FR-02, A7) |
| 3 | `A` wr | 401* (S2) |
| 4 | `A` ok | 200 |

### SP-08: Khóa độc lập giữa các tài khoản
Phủ T16 và chuyển cấm T16-C.
| Bước | `t` | Request | Expected |
|---|---|---|---|
| 1–3 | ≤ 0 | `A` wr ×3 | `A` vào trạng thái L |
| 4 | ≈ +1 | `B` ok | 200 |
| 5 | ≈ +2 | `A` ok | 403L |

### SP-09 đến SP-11: Đường quan sát (chưa có oracle, không chấm Pass/Fail theo mã)

| Đường | Chuỗi bước | Quan sát | Assert tối thiểu |
|---|---|---|---|
| SP-09 (T11) | wr ×3 (`t0`), chờ đến +33 không gửi gì, rồi wr | Lần sai đầu tiên sau khi hết khóa trả 401* (bộ đếm reset) hay 403L (khóa lại ngay) | Không 200, không có token |
| SP-10 (T14) | wr ×3 (`t0`), ở +1 gửi mis | Trả 400 hay 403L | Không 200, không 5xx |
| SP-11 (T17) | wr ×3 (`t0`), ở +20 gửi ok (phải 403L), ở +33 gửi ok | Ở +33 trả 200 (khóa cố định tính từ `t0`) hay 403L (khóa được gia hạn từ lần thử ở +20) | Bước +20 phải 403L (có oracle A14) |

---

## 4. Biên thời gian 30 giây

**Oracle hiện có:** FR-02 nói "tạm khóa 30 giây". A14 và A15 nói mọi lần thử trong 30 s thì trả mã khóa.

**Điểm chưa có oracle:**
- Mốc bắt đầu: tính từ lúc nhận request hay lúc trả response của lần sai thứ 3.
- Tại đúng 30,0 s thì còn khóa hay đã hết (biên đóng hay mở).
- Độ phân giải đồng hồ phía server (giây hay mili giây).

**Mốc đề xuất** (BVA theo S04 tr.24–27, có điều chỉnh vì phép đo qua mạng):

| Mốc `t` | Vai trò | Expected | Có chấm (gate)? |
|---|---|---|---|
| +1 | Ngay sau khi khóa | 403L | Có (SP-03, SP-08) |
| +27 | Trước biên trừ biên an toàn 3 s | 403L | Có (SP-03) |
| +29 | Biên − 1 | 403L theo lý thuyết | **Không**: chỉ quan sát, dễ flaky |
| +30 | Ngay biên | **Chưa có oracle** (biên đóng hay mở) | Không |
| +31 | Biên + 1 | 200 theo lý thuyết | **Không**: chỉ quan sát |
| +33 | Sau biên cộng biên an toàn 3 s | 200 | Có (SP-04) |

**Giả định về độ chính xác:**
- Chấp nhận sai số **±2 s**, gồm độ trễ request và response, jitter của delay trong Newman hoặc Postman, việc server có thể làm tròn theo giây, và độ lệch giữa đồng hồ client với server.
- Vì vậy chỉ các mốc +27 và +33 được dùng để kết luận Pass/Fail. Vùng [+28, +32] chỉ ghi quan sát. Lý do: slide CI tr.12–14 cảnh báo test phụ thuộc timing dễ flaky.
- Đo `t` bằng đồng hồ phía client, tính từ lúc nhận response lần sai thứ 3. Ghi timestamp thật của từng request vào evidence để người chấm thấy khoảng chờ thực tế.
- Giữa `t0` và mốc +33 **không gửi request nào tới `A`**, vì khóa có thể được gia hạn (T17 chưa có oracle). Trong SP-03, mốc +27 nằm sau các lần thử ở +1 và +3; điều này không ảnh hưởng vì expected ở +27 vẫn là 403L.

---

## 5. Precondition và cách ly giữa các case

1. **Mỗi đường SP dùng một tài khoản riêng, mới tạo.** Đăng ký qua `POST /api/register` ở precondition với email duy nhất theo đường và theo lần chạy, ví dụ `lock.sp03.<runId>@domain.com`, mật khẩu `Password123!`. Tài khoản mới được giả định ở S0. SP-08 cần thêm tài khoản `B`.
2. **Không dùng tài khoản dùng chung** (tài khoản test hay admin dùng cho các API khác) cho bất kỳ sự kiện `wr` nào. Nếu dùng, các case khác có thể nhận 403L ngoài dự kiến.
3. **Dọn trạng thái cuối đường:** kết thúc bằng một lần `ok` khi tài khoản chưa khóa (như SP-02, SP-04). Nếu đường kết thúc ở L, coi tài khoản đó là bỏ đi và không tái sử dụng.
4. **Thứ tự chạy:** chạy các đường không chờ trước (SP-01, 02, 05, 06, 07, 08), sau đó đến các đường có chờ (SP-03, 04, 09, 10, 11).
   - Để rút ngắn thời gian, có thể kích hoạt khóa cho nhiều tài khoản trước rồi kiểm từng tài khoản ở đúng mốc `t` của nó.
   - Cách chạy xen kẽ này chỉ hợp lệ nếu SP-08 (khóa độc lập theo tài khoản) đã Pass. Nếu SP-08 Fail thì chạy tuần tự.
5. **Các case domain của bước 1 làm bộ đếm +1** (P-I1, P-I2, P-I3, P-I7, P-I8) khi gộp ở bước 5 phải dùng tài khoản riêng, hoặc chèn một lần `ok` sau tối đa 2 lần sai liên tiếp.
6. **Trạng thái sau khi restart backend:** khóa và bộ đếm có còn hay không thì **chưa có oracle**. Dùng email duy nhất theo `runId` để không phụ thuộc vào dữ liệu còn sót từ lần chạy trước.

---

### Tệp đã đọc ở bước này
Không đọc thêm. Tôi dùng nội dung đã đọc ở bước 1 từ 5 tệp được phép.
