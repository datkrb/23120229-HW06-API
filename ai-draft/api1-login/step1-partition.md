# API 1 `POST /api/login` — Bản AI đầu, bước 1: Mô hình tham số + domain partition

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-03T14:58:10+07:00 → output 2026-12-03T15:00:36+07:00 |
| Kênh gửi | Agent tool (tạo subagent); output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | `D:/KI7/testing/eshop-sut/api_specification.md`<br>`D:/KI7/testing/eshop-sut/README.md`<br>`D:/KI7/testing/HW06/openapi/openapi.yaml`<br>`D:/KI7/testing/HW06/ai-draft/api1-login/inputs/assumptions-accepted.md`<br>`D:/KI7/testing/HW06/docs/slide-notes.md` |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |

## Prompt (nguyên văn)

~~~~text
Bạn là kỹ sư kiểm thử API. Nhiệm vụ: thiết kế test case cho MỘT API `POST /api/login` của hệ thống EShop (FR-02), theo từng bước; đây là BƯỚC 1/5. Trả lời bằng tiếng Việt, định dạng Markdown.

QUY TẮC CÔ LẬP (bắt buộc, áp dụng cho cả 5 bước):
- Chỉ được ĐỌC đúng các tệp sau (dùng công cụ Read; không dùng Bash/Grep/Glob, không liệt kê thư mục, không ghi/sửa tệp nào):
  1. D:/KI7/testing/eshop-sut/api_specification.md — đặc tả API.
  2. D:/KI7/testing/eshop-sut/README.md — SRS; chỉ dùng mục FR-02 và bảng SEC-01…SEC-07 (đọc tệp để tìm đúng các mục này).
  3. D:/KI7/testing/HW06/openapi/openapi.yaml — OpenAPI đã audit (oracle schema/contract).
  4. D:/KI7/testing/HW06/ai-draft/api1-login/inputs/assumptions-accepted.md — giả định oracle A1–A15 SV đã chấp nhận (dùng cho chỗ SRS/spec im lặng).
  5. D:/KI7/testing/HW06/docs/slide-notes.md — ghi chú kỹ thuật kiểm thử của môn.
- CẤM đọc: `eshop-sut/backend/server.js` và mọi mã nguồn SUT (backend/, frontend*/), `HW06/evidence/` (đặc biệt `evidence/setup/api-contract.md`), `D:/KI7/testing/_tools/` (gồm `_tools/HW06/work/`), mọi kết quả probe/Newman, thư mục HW05, Postman collection (`HW06/postman/`), `HW06/openapi/openapi-audit.md` (đã có bản trích ở mục 4), và mọi tệp khác ngoài 5 tệp trên.
- Không gọi SUT, không chạy lệnh mạng. Expected result chỉ lấy từ SRS/spec/OpenAPI/giả định A#; không đoán theo "hành vi thường gặp" của implementation. Chỗ không có oracle thì ghi rõ "chưa có oracle".
- Cuối câu trả lời của MỖI bước, thêm mục "Tệp đã đọc ở bước này" liệt kê đường dẫn tuyệt đối mọi tệp bạn đã đọc (ghi "không đọc thêm" nếu không đọc).

BƯỚC 1 — Mô hình tham số + domain partition (equivalence partitioning + boundary value analysis) cho `POST /api/login`:
- Tham số cần mô hình: (a) `email` trong body, (b) `password` trong body, (c) body/Content-Type nói chung (JSON hợp lệ, JSON hỏng, body rỗng, sai kiểu dữ liệu, trường thừa, Content-Type khác…), (d) header (header bắt buộc theo bài tập `X-Student-Id`, `Content-Type`, `Authorization` không cần cho login…).
- Với mỗi tham số: bảng các lớp tương đương HỢP LỆ và KHÔNG HỢP LỆ (đặt ID lớp, vd `E-V1`, `E-I1`, `P-V1`…), mô tả, giá trị đại diện cụ thể, giá trị biên (nếu tham số có biên: độ dài, rỗng/khoảng trắng, ký tự đặc biệt…), expected status/kết quả theo oracle và nguồn oracle (FR-02 / spec mục … / OpenAPI / A#). Lớp nào không có oracle ghi "chưa có oracle".
- Cuối bước: danh sách các lớp sẽ cần test case ở bước gộp (bước 5) và các lớp đề xuất gộp vào cùng case (nếu có).
~~~~

## Output (nguyên văn)

# BƯỚC 1/5: Mô hình tham số và domain partition cho `POST /api/login` (FR-02)

## 0. Phạm vi, quy ước và fixture

**Nguồn oracle được phép dùng**
- **Spec**: `api_specification.md` §1.2. Body gồm `{email, password}`; trả 200 kèm JWT `token` và `user`.
- **FR-02**: mỗi lần sai làm bộ đếm tăng đúng 1. Sai từ 3 lần liên tiếp thì khóa 30 giây. Thông báo lỗi không để lộ chi tiết nguyên nhân. Token trả về được dùng trong `Authorization: Bearer`.
- **SEC**: SEC-01 (không lưu mật khẩu plaintext), SEC-05 (dùng parameterized query), SEC-07 (`reset_token`/OTP).
- **OpenAPI đã audit**:
  - Request: `LoginRequest` có `required: [email, password]`; `email` là `string` với `format: email`; `password` là `string` với `minLength: 1`.
  - Response 200 dùng `LoginResponse`; 400 dùng `BadRequest400`; 401 cùng một thông báo; 403 dùng `Locked403`.
  - Login có `security: []`; header `X-Student-Id` là `required`.
  - `UserPublic` cấm `password` và `reset_token`.
- **Giả định A1–A15** đã được chấp nhận.
- **Slide-notes**: S04 tr.3–10, 21, 24–27; S11.1 tr.7–8; API tr.6, 17, 22, 24, 26.

**Fixture.** Theo quy tắc cô lập, SRS chỉ được dùng mục FR-02 và bảng SEC, nên tôi không dựa vào tài khoản mặc định ở SRS §1.
- Tài khoản user được tạo ở bước precondition qua `POST /api/register` (spec §1.1, `RegisterRequest` trong OpenAPI).
- Ký hiệu: `U_EMAIL` là email định dạng chuẩn, duy nhất cho mỗi lần chạy, ví dụ `login.<run>@domain.com`. `U_PASS` là mật khẩu khớp pattern của `RegisterRequest`, ví dụ `Password123!` (lấy từ ví dụ trong spec).
- Không tìm thấy oracle để tạo tài khoản **admin** trong 5 tệp được phép đọc. Vì vậy lớp E-V2 cần SV cung cấp fixture.

**Tiền điều kiện chung của bước này:** tài khoản chưa bị khóa và bộ đếm sai bằng 0 (S0). Phần bộ đếm và khóa 30 giây (số lần sai 2/3/4, thời gian 30 giây) thuộc kỹ thuật state transition, để cho bước sau. Ở bước này tôi chỉ ghi cột "ảnh hưởng bộ đếm" để bước 5 sắp thứ tự case.

**Quy ước cho expected:**
- "401*" nghĩa là 401 với cùng một thông báo cho mọi kiểu sai thông tin đăng nhập (FR-02, OpenAPI 401). Thân lỗi có dạng `{error: string}` (A2) và không kiểm nguyên văn câu.
- "400" nghĩa là 400 với `ErrorResponse` và không lộ stack trace (A1, A2).
- Với mọi case âm, oracle chung là: **không được 200, không trả token, không 5xx, không có stack trace** (A1; slide API tr.22).

---

## 1. Tham số (a): `email` trong body

Mặc định khi xét lớp email: `password` = `U_PASS`, body là JSON hợp lệ, có header bắt buộc.

| ID | Loại | Mô tả lớp | Giá trị đại diện | Giá trị biên / biến thể | Expected | Ảnh hưởng bộ đếm | Nguồn oracle |
|---|---|---|---|---|---|---|---|
| E-V1 | Hợp lệ | Email đã đăng ký, đúng định dạng, role `user` | `U_EMAIL` | — | 200, khớp `LoginResponse`: `token` là chuỗi không rỗng; `user` có `id`, `email`, `role`; `user.email` = email gửi lên; `user` không có `password`, `reset_token` | Reset về 0 | Spec §1.2; FR-02; OpenAPI `LoginResponse`, `UserPublic`; SEC-01, SEC-07; A6, A15 |
| E-V2 | Hợp lệ | Email đã đăng ký, role `admin` (phân lớp theo output `user.role`) | email admin do SV cung cấp | — | 200, `user.role = "admin"` | Reset | OpenAPI `UserPublic.role` enum; **chưa có fixture/oracle tạo admin trong phạm vi đọc** |
| E-I1 | Không hợp lệ | Đúng định dạng nhưng chưa đăng ký | `nobody.<run>@domain.com` | `user+tag@domain.com` (ký tự đặc biệt hợp lệ, chưa đăng ký) | 401*, **thông báo giống hệt P-I1** (chống username enumeration) | Không có tài khoản để đếm | FR-02 "không để lộ chi tiết"; OpenAPI 401; slide S11.1 tr.7; A2, A7 |
| E-I2 | Không hợp lệ | Sai định dạng email | `test.domain.com` (thiếu `@`) | `test@`, `@domain.com`, `test@@domain.com`, `te st@domain.com` | 401* (chấp nhận 400) | Không có tài khoản | OpenAPI `format: email`; A7; S04 tr.10 (điều kiện "must be") |
| E-I3 | Không hợp lệ | Chuỗi rỗng | `""` | Độ dài 0 (biên dưới) | 400 | Không tính (suy rộng từ A15) | A1 ("thiếu/rỗng trường" của API1); OpenAPI `required` + `format` |
| E-I4 | Không hợp lệ | Chỉ có khoảng trắng | `"   "` | `"\t"` | 400 hoặc 401* (là rỗng theo A1 hay sai định dạng theo A7 thì chưa phân định được; cả hai mã đều nằm trong tập chấp nhận). Không được 200 | Không tính | A1, A7 |
| E-I5 | Không hợp lệ | Thiếu trường `email` | `{"password": U_PASS}` | — | 400 | **Không tính** | A1, A15; OpenAPI `required: [email, …]` |
| E-I6 | Không hợp lệ | Sai kiểu dữ liệu | `123` | `true`, `null`, `[]`, `{}`, `["U_EMAIL"]` | 400 | Không tính (suy rộng từ A15; A15 chỉ nói rõ trường hợp "thiếu") | A1; OpenAPI `type: string` |
| E-I7 | Không hợp lệ (bảo mật) | Payload SQL injection ở email | `' OR '1'='1' --` | `U_EMAIL' --`, `U_EMAIL' OR 1=1 --` | 401* (chấp nhận 400 vì payload sai định dạng). **Tuyệt đối không 200/token**; không lộ lỗi SQL hay stack trace | Không tính | SEC-05; A1, A7; S11.1 tr.8 |
| E-B1 | Biên chưa phân loại | Email đã đăng ký kèm khoảng trắng đầu/cuối | `" U_EMAIL "` | Chỉ đầu, hoặc chỉ cuối | **chưa có oracle**: spec/SRS không nói có trim hay không (A7 không phủ trường hợp này). Chỉ assert không 5xx | ? | — |
| E-B2 | Biên chưa phân loại | Email đã đăng ký nhưng khác hoa/thường | `U_EMAIL` viết hoa toàn bộ | Chỉ hoa phần domain | **chưa có oracle** (SRS không nói email có phân biệt hoa/thường không). Chỉ assert không 5xx | ? | — |
| E-B3 | Biên chưa phân loại | Email rất dài | local-part 64 ký tự, tổng độ dài 254 / 255 | 10 000 ký tự | **chưa có oracle** về độ dài tối đa (SRS/OpenAPI không có `maxLength`). Chỉ assert không 200, không 5xx | ? | — |

---

## 2. Tham số (b): `password` trong body

Mặc định khi xét lớp password: `email` = `U_EMAIL` (đã đăng ký), body là JSON hợp lệ.

| ID | Loại | Mô tả lớp | Giá trị đại diện | Giá trị biên / biến thể | Expected | Ảnh hưởng bộ đếm | Nguồn oracle |
|---|---|---|---|---|---|---|---|
| P-V1 | Hợp lệ | Đúng mật khẩu của tài khoản | `U_PASS` | — | 200 (như E-V1) | Reset về 0 | Spec §1.2; FR-02; A15 |
| P-I1 | Không hợp lệ | Sai mật khẩu, đúng kiểu, độ dài bình thường | `Wrong123!` | — | 401*, thông báo **giống E-I1** | **+1** | FR-02; OpenAPI 401; A14; S11.1 tr.7 |
| P-I2 | Không hợp lệ | Chỉ khác hoa/thường | `password123!` (chữ `P` đổi thành `p`) | Đảo hoa/thường toàn bộ | 401* | +1 | FR-02 (mật khẩu không khớp nên là "đăng nhập sai"); OpenAPI 401 |
| P-I3 | Không hợp lệ | Thiếu hoặc thừa 1 ký tự so với mật khẩu đúng (biên ±1 ký tự) | `Password123` (đúng−1) | `Password123!!` (đúng+1) | 401* | +1 | FR-02; S04 tr.24–27 (BVA) |
| P-I4 | Không hợp lệ | Chuỗi rỗng | `""` | Độ dài 0, là biên `minLength: 1` | 400 | Không tính (suy rộng từ A15) | A1; OpenAPI `minLength: 1` |
| P-I5 | Không hợp lệ | Thiếu trường `password` | `{"email": U_EMAIL}` | — | 400 | **Không tính**. Lớp này cần thêm một quan sát ở bước state | A1, A15 (nói rõ "không tính vào bộ đếm") |
| P-I6 | Không hợp lệ | Sai kiểu dữ liệu | `12345678` (number) | `true`, `null`, `[]`, `{}`, `["U_PASS"]` | 400 | Không tính (suy rộng từ A15) | A1; OpenAPI `type: string` |
| P-I7 | Không hợp lệ (bảo mật) | Payload SQL injection ở password | `' OR '1'='1` | `' OR 1=1 --`, `x' --` | 401*. **Tuyệt đối không 200/token**; không lộ lỗi SQL | +1 (đúng kiểu, chỉ là sai mật khẩu) | SEC-05; FR-02; S11.1 tr.8 |
| P-I8 | Không hợp lệ | Mật khẩu 1 ký tự (biên dưới `minLength`, hợp lệ về schema nhưng sai) | `a` | — | 401* (login không kiểm độ mạnh mật khẩu; schema chỉ yêu cầu `minLength: 1`) | +1 | OpenAPI `LoginRequest.password`; FR-02 |
| P-B1 | Biên chưa phân loại | Mật khẩu đúng kèm khoảng trắng đầu/cuối | `"Password123! "` | `" Password123!"` | **chưa có oracle** (SRS không nói có trim). Đề xuất 401* nếu coi mật khẩu là chuỗi nguyên văn. Cần SV xác nhận | ? | — |
| P-B2 | Biên chưa phân loại | Mật khẩu rất dài | 10 000 ký tự | 1 MB | **chưa có oracle** (không có `maxLength`). Chỉ assert không 200, không 5xx (slide API tr.26, OWASP API4) | ? | — |

Ghi chú về FR-01: quy tắc mật khẩu mạnh chỉ áp cho đăng ký và đặt lại mật khẩu. Login không có oracle kiểm độ mạnh. Vì vậy chiều "đủ/không đủ chính sách" không phải là một partition riêng ở đây. P-I8 đủ đại diện cho "mật khẩu yếu nhưng đúng kiểu" và cho kết quả 401*.

---

## 3. Tham số (c): body và Content-Type

Mặc định: các trường dùng giá trị hợp lệ (`U_EMAIL`, `U_PASS`) trừ khi lớp nói khác.

| ID | Loại | Mô tả lớp | Giá trị đại diện | Biến thể | Expected | Ảnh hưởng bộ đếm | Nguồn oracle |
|---|---|---|---|---|---|---|---|
| B-V1 | Hợp lệ | JSON object đủ 2 trường, `Content-Type: application/json` | `{"email":U_EMAIL,"password":U_PASS}` | — | 200 | Reset | Spec §1.2; OpenAPI requestBody |
| B-V2 | Hợp lệ | Media type kèm tham số charset | `Content-Type: application/json; charset=utf-8` | — | 200 (tương đương B-V1) | Reset | OpenAPI `application/json`. Oracle yếu: SRS im lặng, chỉ dựa vào media type chuẩn |
| B-V3 | Hợp lệ (bảo mật) | Có trường thừa | `{…,"role":"admin"}` | `{…,"remember":true}` | 200; `user.role` vẫn là role của tài khoản (`user`), trường thừa không có tác dụng | Reset | OpenAPI `LoginRequest` không cấm `additionalProperties`, nên 200. Riêng phần "role không đổi" chỉ có **oracle một phần** (`UserPublic.role`; slide API tr.26 OWASP API3). SEC-06 nói về API hồ sơ, không trực tiếp về login |
| B-I1 | Không hợp lệ | JSON hỏng cú pháp | `{"email":"U_EMAIL","password":` | Thiếu `}`; dấu phẩy thừa ở cuối; dùng nháy đơn | 400, không lộ stack trace hay đường dẫn tệp | Không tính | A1 (JSON hỏng → 400); slide API tr.22 |
| B-I2 | Không hợp lệ | Body rỗng (không có body, có header JSON) | `Content-Length: 0` | — | 400 | Không tính | A1; OpenAPI `requestBody.required: true` |
| B-I3 | Không hợp lệ | Object rỗng | `{}` | — | 400 | Không tính | A1, A15; OpenAPI `required` |
| B-I4 | Không hợp lệ | JSON hợp lệ nhưng không phải object | `[]` | `[{"email":…,"password":…}]`, `"text"`, `123`, `null` | 400 | Không tính | A1; OpenAPI `LoginRequest.type: object` |
| B-I5 | Không hợp lệ | Content-Type không phải JSON, credentials vẫn đúng | `application/x-www-form-urlencoded`, body `email=…&password=…` | `text/plain` với body là chuỗi JSON; thiếu hẳn header Content-Type | **chưa có oracle về mã**. OpenAPI chỉ khai `application/json`; RFC đề xuất 415, còn A1 nghiêng về 400. Tối thiểu: không 5xx, không stack trace. Việc có trả 200 hay không cũng **chưa có oracle** | ? | OpenAPI (chỉ phần content); không có A# |
| B-B1 | Biên chưa phân loại | Trùng khóa trong JSON | `{"email":"x","email":U_EMAIL,"password":U_PASS}` | — | **chưa có oracle** | ? | — |
| B-B2 | Biên chưa phân loại | Body rất lớn | Khoảng 1 MB+ | — | **chưa có oracle** (413?). Chỉ assert không 5xx | ? | Slide API tr.26 (API4), chỉ có tính tham khảo |

---

## 4. Tham số (d): header

| ID | Loại | Mô tả lớp | Giá trị đại diện | Expected | Nguồn oracle |
|---|---|---|---|---|---|
| H-V1 | Hợp lệ | Có `X-Student-Id` | `X-Student-Id: <MSSV>` | Gửi trong **mọi** request; kết quả do body quyết định | OpenAPI `XStudentId` (`required: true`, "yêu cầu đề HW06 §6.4") |
| H-I1 | Không hợp lệ (theo bài tập) | Thiếu `X-Student-Id` | Không gửi header | **chưa có oracle** về phản ứng của SUT: header này là yêu cầu của bài tập, không thuộc spec/SRS của SUT. Không chấm pass/fail, chỉ ghi quan sát nếu có chạy | OpenAPI (mô tả "không thuộc spec SUT") |
| H-V2 | Hợp lệ | `Content-Type: application/json` | Như B-V1 | Như B-V1 | Phần content của OpenAPI |
| H-I2 | Không hợp lệ | Content-Type khác hoặc thiếu | Đã mô hình ở **B-I5** | Xem B-I5 | — |
| H-V3 | Hợp lệ | Không gửi `Authorization` (trường hợp chuẩn) | — | Login không đòi token; kết quả do body quyết định | OpenAPI: login có `security: []`; spec §2 chỉ đòi Bearer từ nhóm Users trở đi |
| H-V4 | Hợp lệ | Gửi thừa `Authorization` | `Bearer <token của tài khoản khác>`, hoặc `Bearer abc.def.ghi` (token rác) | 200 với credentials của `U_EMAIL`; `user.email = U_EMAIL`; header bị bỏ qua, không trả 401 | **Oracle một phần**: OpenAPI `security: []`. SRS không nói rõ cách xử lý header thừa |

---

## 5. Phân lớp output (dùng cho assert ở mọi case)

| ID | Lớp output | Điều kiện assert | Nguồn |
|---|---|---|---|
| O-1 | Thành công | Status 200. Schema `LoginResponse`: `token` là chuỗi có `minLength: 1`; `user` có `id` (integer), `email`, `role` ∈ {user, admin}; `message` nếu có thì là chuỗi. **Không có** `user.password`, `user.reset_token`. `login_attempts`/`locked_until` không bị cấm | Spec §1.2; OpenAPI; SEC-01, SEC-07; A6 |
| O-2 | Sai thông tin đăng nhập | Status 401, `{error: string}`, **cùng thông báo** cho E-I1, E-I2 và P-I1…P-I8 | FR-02; OpenAPI 401; A2, A7 |
| O-3 | Input sai | Status 400, `{error: string}`, không có stack trace | A1, A2 |
| O-4 | Đang khóa | Status 403 (chấp nhận 423/429). Thuộc **bước state transition**, không thuộc partition ở bước này | A14, A15; OpenAPI `Locked403` |
| O-5 | Dùng được token (side-effect) | Token trả về được dùng trong `Authorization: Bearer` | FR-02. Read-back qua `GET /api/users/me` có trong spec §2.1 nhưng **chưa có oracle schema** cho response của nó trong OpenAPI. Nếu dùng thì chỉ assert "không phải 401" |

---

## 6. Danh sách lớp cần test case ở bước 5, và đề xuất gộp

**Nguyên tắc** (slide S04 tr.21): các lớp hợp lệ có thể gộp chung một case; mỗi case âm chỉ chứa đúng **một** lớp không hợp lệ, các tham số còn lại lấy giá trị hợp lệ.

**A. Case dương, gộp nhiều lớp hợp lệ**
1. **TC-gộp-V1**: E-V1 + P-V1 + B-V1 + H-V1 + H-V2 + H-V3, assert O-1. Có thể gắn thêm O-5 dưới dạng quan sát.
2. **TC-gộp-V2**: B-V2 + H-V4 (charset và Authorization thừa đều là "thứ phụ không được làm đổi kết quả"), assert O-1 với `user.email = U_EMAIL`.
3. **TC-V3**: B-V3 (trường thừa `role: admin`) để **riêng**. Có ý nghĩa bảo mật (OWASP API3), không nên trộn vào case khác. Assert O-1 và `user.role = "user"`.
4. **TC-V4**: E-V2 (admin), chỉ làm khi có fixture admin. Nếu không có thì ghi "Inconclusive/không có fixture".

**B. Case âm, mỗi case một lớp** (chọn 1 đại diện chính; các biến thể có thể chạy data-driven trong cùng case)
- **Nhóm 401\*:**
  - **E-I1 và P-I1** thành một cặp case. Bước 5 phải **so sánh thông báo hai bên giống nhau** (enumeration).
  - E-I2: đại diện `test.domain.com`.
  - E-I7: SQLi ở email.
  - P-I2: khác hoa/thường.
  - P-I3: biên ±1 ký tự (gộp 2 giá trị đúng−1 và đúng+1 thành data-driven của cùng lớp).
  - P-I7: SQLi ở password.
  - P-I8: mật khẩu 1 ký tự.
  - Đề xuất **gộp P-I2, P-I3, P-I8** thành một case data-driven "mật khẩu sai dạng chuỗi". Cả ba cùng expected (401*, +1); khác nhau chỉ ở giá trị biên.
- **Nhóm 400:**
  - Lớp trường: E-I3, E-I5, E-I6, P-I4, P-I5, P-I6.
  - Lớp body: B-I1, B-I2, B-I3, B-I4.
  - E-I6 và P-I6: chạy dạng data-driven theo từng kiểu (number/bool/null/array/object) trong một case cho mỗi trường.
  - B-I2 và B-I3 cùng expected nhưng khác tầng xử lý (không có body so với object rỗng), nên **giữ 2 case**.
- **Nhóm 400 hoặc 401:** E-I4 (chỉ khoảng trắng).

**C. Lớp "chưa có oracle"**: thiết kế case chỉ để quan sát (assert tối thiểu là không 5xx và không trả token khi input không hợp lệ), không chấm Pass/Fail theo mã cụ thể. Hoặc để SV quyết định bỏ.
- E-B1, E-B2, E-B3
- P-B1, P-B2
- B-I5, B-B1, B-B2
- H-I1

Đề xuất ưu tiên B-I5 (form-urlencoded) và E-B2 (hoa/thường), vì đây là các chỗ dễ gây khác biệt hành vi.

**D. Lưu ý sắp xếp cho bước 5**
- Các case làm **+1 bộ đếm** trên `U_EMAIL` gồm P-I1, P-I2, P-I3, P-I7, P-I8. Chạy 3 case liên tiếp trên cùng tài khoản sẽ kích hoạt khóa (A14), làm các case sau nhận 403 thay vì 401.
- Vì vậy cần một trong hai cách:
  - Mỗi case âm có +1 dùng một tài khoản riêng đăng ký ở precondition.
  - Hoặc chen một lần đăng nhập đúng (reset bộ đếm theo A15) sau mỗi tối đa 2 lần sai.
- Các case 400 (A15) và case email không tồn tại không ảnh hưởng bộ đếm. Riêng việc "case 400 không tính vào bộ đếm" (P-I5) sẽ được kiểm chính thức ở bước state transition.

---

### Tệp đã đọc ở bước này
- D:/KI7/testing/eshop-sut/api_specification.md
- D:/KI7/testing/eshop-sut/README.md (chỉ dùng FR-02 và bảng SEC-01…SEC-07)
- D:/KI7/testing/HW06/openapi/openapi.yaml
- D:/KI7/testing/HW06/ai-draft/api1-login/inputs/assumptions-accepted.md
- D:/KI7/testing/HW06/docs/slide-notes.md
