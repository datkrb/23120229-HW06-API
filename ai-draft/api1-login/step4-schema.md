# API 1 `POST /api/login` — Bản AI đầu, bước 4: Schema/contract response

| Mục | Giá trị |
|---|---|
| Công cụ / model | Claude Code — subagent `general-purpose` (ngữ cảnh trắng, cô lập), model `claude-opus-5-5`; điều phối bởi chat B (Claude Code, Opus 5.5) |
| Thời gian (Asia/Saigon) | prompt gửi 2026-12-03T15:06:01+07:00 → output 2026-12-03T15:07:36+07:00 |
| Kênh gửi | SendMessage tới cùng subagent; output nhận qua `SubagentHandback` |
| Tệp subagent đã đọc (từ transcript tool_use) | không đọc tệp nào |
| Công cụ khác subagent đã gọi | không |
| Chỉnh sửa | Không — Prompt và Output dưới đây là nguyên văn (Output trích từ transcript subagent bằng `_tools/HW06/subagent_step_extract.py`) |
| Bao gói của harness | SendMessage được harness bọc thêm dòng đầu "The coordinator sent a message while you were working:" và dòng cuối "Address this before completing your current task."; phần giữa trùng khớp nguyên văn prompt dưới đây (đã kiểm tự động) |

## Prompt (nguyên văn)

~~~~text
BƯỚC 4/5 — Schema/contract response cho `POST /api/login`. Giữ nguyên QUY TẮC CÔ LẬP của bước 1 (chỉ đọc 5 tệp đã cho, cấm các tệp đã liệt kê, liệt kê "Tệp đã đọc ở bước này" ở cuối). Input: kết quả bước 1–3 của bạn và `HW06/openapi/openapi.yaml` (operation `POST /api/login` cùng các `components` nó tham chiếu). Trả lời tiếng Việt, Markdown.

Yêu cầu:
1. Với từng response mà OpenAPI khai báo cho login (200, 400, 401, 403 khóa, và response khác nếu có): Content-Type mong đợi; schema (trường bắt buộc, kiểu, format, enum, `additionalProperties`, ràng buộc `not`/trường cấm như `password`, `reset_token`); ví dụ body hợp lệ; các trường SRS/A# không bắt buộc hay cấm (ghi rõ "không chấm").
2. Bảng kiểm tra contract: mỗi dòng = một assertion có thể tự động hóa (ví dụ "status 200 → body có `token` kiểu string không rỗng", "`user` không có `password`", "body lỗi là JSON có `error` kiểu string", "Content-Type là application/json", "lỗi không chứa stack trace"), kèm response áp dụng, nguồn oracle (spec/OpenAPI/SRS/A#), và case nào ở bước 1–3 sẽ gắn assertion này.
3. Các điểm OpenAPI/SRS chưa rõ hoặc mâu thuẫn ảnh hưởng tới assertion (chỉ ghi nhận, không tự quyết thay SV).
4. Đề xuất các case schema riêng ở bước 5 (case nào chỉ để kiểm contract) và assertion schema chung áp cho mọi case.
Cuối: "Tệp đã đọc ở bước này".
~~~~

## Output (nguyên văn)

# BƯỚC 4/5: Schema và contract của response `POST /api/login`

Bước này không đọc thêm tệp nào. Nguồn dùng:
- `openapi.yaml`: operation `/api/login` cùng `LoginRequest`, `LoginResponse`, `UserPublic`, `ErrorResponse`, `BadRequest400`, `Locked403`, `XStudentId`.
- Spec §1.1–1.2, FR-02, SEC-01/SEC-07, A1/A2/A6/A7/A14/A15, slide API tr.6, 10–13, 22.

Lưu ý: OpenAPI ghi `audited: true, human_reviewed: false`. Mọi assertion bên dưới kế thừa rủi ro này (xem mục 3, điểm U-15).

---

## 1. Các response OpenAPI khai cho login

OpenAPI khai 4 mã: **200, 400, 401, 403**. Không khai 404/405/413/415/423/429/5xx. Mọi response đều có `content: application/json`.

### 1.1 Response 200: `LoginResponse`

| Thành phần | Ràng buộc | Nguồn |
|---|---|---|
| Content-Type | `application/json` (chấp nhận thêm tham số `; charset=utf-8`) | OpenAPI |
| Body | `type: object`, `required: [token, user]`. Không khai `additionalProperties`, nên trường thừa ở cấp đầu **được phép** | OpenAPI `LoginResponse` |
| `token` | `string`, `minLength: 1`. Schema không khai cấu trúc JWT | OpenAPI; spec §1.2 ("JWT") |
| `message` | Không bắt buộc. Nếu có thì là `string` | OpenAPI |
| `user` | `$ref UserPublic`: `type: object`, `required: [id, email, role]` | OpenAPI |
| `user.id` | `integer` | OpenAPI |
| `user.email` | `string`, `format: email` | OpenAPI |
| `user.role` | `string`, `enum: [user, admin]` | OpenAPI |
| `user.name` | Không bắt buộc. Nếu có thì `string`, **không nullable** | OpenAPI |
| `user.shipping_address`, `user.phone` | Không bắt buộc. `string`, `nullable: true` | OpenAPI; spec §2.2 |
| Trường cấm | `not: anyOf [required: [password], required: [reset_token]]` | OpenAPI; SEC-01, SEC-07; A6 |
| `user` có `additionalProperties`? | Không khai, nên **được phép** | OpenAPI |

**Không chấm** (SRS/A# không bắt buộc cũng không cấm):
- `message` có hay không, và nội dung của nó.
- `user.name`, `user.shipping_address`, `user.phone` có hay không.
- Thuộc tính nội bộ `login_attempts`, `locked_until` (A6 nói rõ: không bị cấm). Gặp thì chỉ ghi quan sát.
- Các trường khác như `created_at`.
- Trường thừa ở cấp đầu body.
- Claim cụ thể trong JWT và thuật toán ký (bước 3, 07c–07f).

**Ví dụ body hợp lệ** (minh họa; token rút gọn):
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Nywicm9sZSI6InVzZXIifQ.sig",
  "user": {
    "id": 7,
    "name": "Nguyen Van A",
    "email": "login.sp01.run1@domain.com",
    "role": "user",
    "shipping_address": null,
    "phone": null
  }
}
```

**Ví dụ vi phạm contract:**
- `user` có `"password": "..."` hoặc `"reset_token": "123456"`.
- `token` là `""`.
- `user.id` là `"7"` (chuỗi).
- `role` là `"Admin"`.
- Thiếu `user`.

### 1.2 Response 400: `BadRequest400`, dùng `ErrorResponse`

| Thành phần | Ràng buộc | Nguồn |
|---|---|---|
| Content-Type | `application/json` | OpenAPI |
| Body | `type: object`, `required: [error]`; `error` là `string`, `minLength: 1`. Không khai `additionalProperties`, nên trường thừa được phép | OpenAPI `ErrorResponse`; A2 |
| Nội dung | Không lộ stack trace | A1; slide API tr.22 |

- **Không chấm:** nguyên văn câu thông báo (A2); trường thừa như `details`, `code`.
- **Ví dụ hợp lệ:** `{"error": "Email và mật khẩu là bắt buộc"}`.

### 1.3 Response 401: sai thông tin đăng nhập, dùng `ErrorResponse`

- Schema giống 1.2. Ngữ nghĩa bổ sung: **cùng một thông báo** cho email không tồn tại và sai mật khẩu (mô tả trong OpenAPI; FR-02; A7).
- Ràng buộc này **không biểu diễn được bằng schema**. Phải dùng assertion so sánh giữa 2 request.
- **Không chấm:** nguyên văn câu; việc câu có tiếng Việt hay không.

### 1.4 Response 403: `Locked403`, dùng `ErrorResponse`

- Schema giống 1.2. Ngữ nghĩa: tài khoản đang khóa, thông báo không lộ chi tiết (A14, A15).
- A15 chấp nhận thêm **423/429**, nhưng OpenAPI **không khai** hai mã này (xem điểm U-02).
- **Không chấm:** nguyên văn câu; thời gian còn lại; số lần sai.

### 1.5 Request (để gắn assertion phía request)

- `LoginRequest`: `required: [email, password]`; `email` là `string` với `format: email`; `password` là `string` với `minLength: 1`.
- `XStudentId` là header `required`.
- Đây là ràng buộc cho **test gửi đi**. Case dương phải tuân thủ chúng. Case âm cố ý vi phạm chúng (bước 1).

---

## 2. Bảng assertion contract có thể tự động hóa

Phạm vi áp dụng: **Mọi** = mọi response login; **200** / **Lỗi** (400/401/403) / **cặp** = so sánh giữa 2 response.

### 2.1 Assertion chung

| ID | Assertion | Áp dụng | Nguồn oracle | Gắn vào case (bước 1–3) |
|---|---|---|---|---|
| G-01 | Status thuộc tập được phép của case: 200/400/401/403. Riêng case khóa chấp nhận thêm 423/429 (A15). **Không bao giờ 5xx** | Mọi | OpenAPI responses; A1, A15 | Tất cả |
| G-02 | Header `Content-Type` chứa `application/json` | Mọi (khai trong OpenAPI) | OpenAPI content | Tất cả. Riêng B-I1 (JSON hỏng) và B-I5/SC-09 dễ trả HTML hoặc text nhất |
| G-03 | Body parse được thành JSON object | Mọi | OpenAPI (`type: object`) | Tất cả |
| G-04 | Body (dạng text) không chứa dấu hiệu stack trace hay lỗi nội bộ: `at Object.`, `at `+đường dẫn `.js:`, `node_modules`, `SQLITE`, `syntax error`, `SyntaxError:` kèm stack | Mọi | A1; slide API tr.22 | Tất cả. Trọng tâm là B-I1…B-I4, SC-01, SC-02, SC-03, SC-08 |
| G-05 | Status khác 200 thì body **không có** khóa `token` | Lỗi | OpenAPI (`token` chỉ có trong `LoginResponse`); FR-02 | Mọi case âm; SP-03 bước 4 (đúng mật khẩu trong lúc khóa) |
| G-06 | Body không chứa giá trị mật khẩu đã gửi (khi mật khẩu dài ≥ 4 ký tự, để tránh trùng ngẫu nhiên) | Mọi | Oracle suy ra từ SEC-01 và FR-02 ("không lộ chi tiết") | Tất cả; SC-04 |

### 2.2 Assertion cho response 200

| ID | Assertion | Nguồn oracle | Gắn vào case |
|---|---|---|---|
| S-01 | Body có `token` và `user` | OpenAPI `required` | E-V1/P-V1 (TC-gộp-V1), TC-gộp-V2, B-V3, SP-01/02/04/05, SC-11 |
| S-02 | `token` là string, độ dài ≥ 1 | OpenAPI; spec §1.2 | Như S-01 |
| S-03 | `token` có 3 đoạn base64url ngăn bởi `.`; header decode ra JSON có `alg` khác `none` | Oracle suy ra từ spec ("JWT") và SEC-02 | SC-07 (07b, 07c); gắn thêm vào TC-gộp-V1 |
| S-04 | Nếu có `message` thì là string | OpenAPI | Như S-01 |
| S-05 | `user` là object có `id` (integer), `email` (string), `role` thuộc {user, admin} | OpenAPI `UserPublic` | Như S-01 |
| S-06 | `user.email` khớp định dạng email (regex tường minh, không phụ thuộc validator có hỗ trợ `format` hay không) | OpenAPI `format: email` | Như S-01 |
| S-07 | Nếu có `name` thì là string. Nếu có `shipping_address`/`phone` thì là string hoặc null | OpenAPI | Như S-01; CT-02 |
| S-08 | `user` **không có** khóa `password` | OpenAPI `not`; SEC-01; A6 | Mọi case 200; trọng tâm SC-04 |
| S-09 | `user` **không có** khóa `reset_token` | OpenAPI `not`; SEC-07; A6 | Mọi case 200; trọng tâm SC-04 (có precondition forgot-password) |
| S-10 | `user.email` bằng email trong request | Oracle suy ra (spec §1.2 "thông tin user"). Phân biệt hoa/thường **chưa có oracle** (E-B2) | TC-gộp-V1, TC-gộp-V2 (Authorization thừa), SC-11b |
| S-11 | `user.id` bằng `id` mà `POST /api/register` trả về cho tài khoản đó | Oracle suy ra từ `RegisterResponse` (spec §1.1) | TC-gộp-V1; SC-11b |
| S-12 | `user.role == "user"` với tài khoản mới đăng ký | Oracle một phần: OpenAPI có enum, nhưng việc tài khoản đăng ký mới có role `user` là giả định, không có A# | TC-gộp-V1; SC-11a (gửi `role: admin`) |
| S-13 | Payload JWT không chứa giá trị mật khẩu hay OTP | Oracle suy ra từ SEC-01, SEC-07 | SC-07e; SC-04 |
| S-14 (quan sát) | Ghi lại sự có mặt của `login_attempts`, `locked_until`, các khóa dạng hash, và claim `exp` | A6; A13. **Không chấm** | SC-04; SC-07f |

### 2.3 Assertion cho response lỗi (400/401/403)

| ID | Assertion | Áp dụng | Nguồn oracle | Gắn vào case |
|---|---|---|---|---|
| E-01 | Body có `error` là string, độ dài ≥ 1 | Lỗi | OpenAPI `ErrorResponse`; A2 (xem U-01) | Mọi case âm |
| E-02 | Không so nguyên văn `error` với một chuỗi cố định | Lỗi | A2. Đây là quy tắc "không assert", ghi vào thiết kế | — |
| E-03 | `error` của "email không tồn tại" **bằng** `error` của "sai mật khẩu" | cặp 401 | FR-02; A7; mô tả 401 trong OpenAPI | E-I1 với P-I1; SC-05a; SP-07 |
| E-04 | Email sai định dạng: status thuộc {401, 400}. Nếu 401 thì `error` bằng thông báo ở E-03 | 401/400 | A7 | E-I2; SC-05b; SC-01; SC-10 |
| E-05 | Trong lúc khóa: status thuộc {403, 423, 429} và có `error` | 403 | A14, A15; `Locked403` | SP-03 bước 4–6, SP-06, SP-08; SC-06c/d |
| E-06 | Lần sai thứ 3: status thuộc {401, 403 (423/429)} | 401/403 | A14 | SP-03, SP-04, SP-06 (bước kích hoạt khóa) |
| E-07 | Input sai (thiếu trường, rỗng, sai kiểu, JSON hỏng): status 400 | 400 | A1; `BadRequest400` | E-I3, E-I5, E-I6, P-I4, P-I5, P-I6, B-I1…B-I4, SC-03, SC-09a |

---

## 3. Điểm chưa rõ hoặc mâu thuẫn ảnh hưởng tới assertion

Mục này chỉ ghi nhận, SV quyết định.

| # | Điểm | Ảnh hưởng | Phương án SV có thể chọn |
|---|---|---|---|
| U-01 | A2 viết "`{error: string}` (hoặc có `message`)", nhưng `ErrorResponse` trong OpenAPI **bắt buộc `error`** | Nếu SUT trả `{message: "..."}` thì E-01 fail theo OpenAPI nhưng pass theo A2 | (a) Chấm chặt theo OpenAPI; (b) chấp nhận `error` hoặc `message` và ghi lệch contract |
| U-02 | A15 chấp nhận 423/429 cho khóa, nhưng OpenAPI chỉ khai 403 | Nếu dùng validator kiểu "status phải được khai" thì 423/429 bị coi là lỗi contract | Bổ sung 423/429 vào OpenAPI, hoặc ghi rõ E-05 dùng tập của A15 |
| U-03 | OpenAPI không khai 413/415/404/405/5xx | Các case B-I5, SC-09b–d, B-B2 không có oracle contract. Nếu SUT trả 415 thì vừa đúng theo RFC vừa "ngoài contract" | Để các case này ở dạng quan sát (như bước 1, bước 3) |
| U-04 | Không khai `additionalProperties`, nên lớp lộ dữ liệu chỉ bắt được `password` và `reset_token` | Hash dưới tên khóa khác (`password_hash`…) không bị schema bắt | Giữ S-14 ở dạng quan sát, hoặc thêm danh sách khóa cấm (cần SV duyệt) |
| U-05 | `user.name` không bắt buộc nhưng **không nullable** | Nếu SUT trả `name: null` thì fail. SRS (FR-01) bắt buộc họ tên khi đăng ký, nhưng mục này nằm ngoài phạm vi đọc ở bước này | Giữ nguyên, hoặc thêm `nullable` |
| U-06 | `nullable` (OAS 3.0), `x-assumption`, `format: email`, `exclusiveMinimum: true` không phải JSON Schema chuẩn cho ajv hoặc Postman | Validator có thể báo lỗi schema, bỏ qua `nullable`, hoặc bỏ qua `format` | Chuyển đổi schema trước khi dùng (`nullable` thành `type: [string, null]`, bỏ `x-*`); giữ S-06 dạng regex tường minh |
| U-07 | `not: anyOf required` cần validator hỗ trợ `not` | Nếu không hỗ trợ thì S-08/S-09 im lặng pass | Viết S-08/S-09 thành assertion tường minh (`pm.expect(user).to.not.have.property(...)`), không chỉ dựa vào validator |
| U-08 | Token chỉ có ràng buộc `minLength: 1`; cấu trúc JWT, `alg`, claim role chỉ là suy ra | S-03, S-13, 07d dựa trên oracle suy ra | SV xác nhận có chấm Pass/Fail cho S-03 hay chỉ quan sát |
| U-09 | Phân biệt hoa/thường và trim của email chưa rõ | S-10 có thể fail sai nếu SUT chuẩn hóa email | Chỉ chạy S-10 với email chữ thường, không có khoảng trắng |
| U-10 | Role mặc định của tài khoản mới không có trong A# | S-12 là oracle một phần | SV chấp nhận giả định "tài khoản đăng ký mới có role `user`", hoặc để S-12 dạng quan sát |
| U-11 | Mô tả 401 nói "cùng thông báo", nhưng A7 cho phép email sai định dạng trả 400 với thông báo khác | E-04 chấp nhận hai nhánh | Giữ như E-04 |
| U-12 | A14: lần sai thứ 3 trả 401 hoặc 403 | E-06 không quyết định được trạng thái ngay tại lần đó | Kết luận trạng thái ở lần thử kế tiếp (bước 2) |
| U-13 | Thứ tự kiểm validation và khóa (T14) | Status khi gửi `mis` trong lúc khóa có thể là 400 hoặc 403 | Để quan sát (SP-10) |
| U-14 | `X-Student-Id` khai `required` ở request nhưng không thuộc spec SUT | Validator request có thể đánh dấu case H-I1 | H-I1 chỉ quan sát (bước 1) |
| U-15 | OpenAPI do AI audit, `human_reviewed: false` | Mọi assertion phụ thuộc vào chất lượng audit (slide API tr.31) | SV review OpenAPI trước khi coi là gate |
| U-16 | `user` không có giới hạn trên số trường, `message` không có ràng buộc nội dung | Không phát hiện được thông báo thành công sai nghĩa | Không chấm (A2) |

---

## 4. Đề xuất cho bước 5

### 4.1 Assertion chung gắn vào **mọi** case login (pre-script hoặc test chung)

1. **Mọi response:** G-01 (với tập status riêng của case), G-02, G-03, G-04, G-06.
2. **Nhánh theo status:**
   - Status 200: S-01, S-02, S-04, S-05, S-06, S-07, **S-08, S-09** (viết tường minh, U-07).
   - Status khác 200: G-05, E-01.
3. **Không** gắn S-10, S-11, S-12, E-03 vào assertion chung. Chúng cần ngữ cảnh của từng case.

### 4.2 Case chuyên kiểm contract (chỉ để kiểm schema)

| ID | Nội dung | Precondition | Assertion trọng tâm | Ghi chú gộp |
|---|---|---|---|---|
| CT-01 | Login thành công, kiểm đầy đủ `LoginResponse` và trường cấm khi `reset_token` có giá trị | Đăng ký tài khoản mới; gọi `POST /api/forgot-password` (spec §1.3) | S-01…S-13 | Gộp với SC-04 và SC-07 (07a/b/c/e). Có thể coi là bản "đậm" của TC-gộp-V1 |
| CT-02 | Kiểm kiểu các trường nullable khi chúng có giá trị | Đăng ký; `PUT /api/users/me` với `shipping_address`, `phone` (spec §2.2; response của PUT không chấm) | S-07 (string, không phải null) | Tùy chọn, ưu tiên thấp |
| CT-03 | Schema lỗi 400 khi JSON hỏng (nơi dễ trả HTML nhất) | — | G-02, G-03, G-04, E-01, E-07 | Gộp với B-I1 / SC-08a |
| CT-04 | Cặp 401: email không tồn tại so với sai mật khẩu | Tài khoản mới (sai mật khẩu làm bộ đếm +1) | E-01, E-03, G-05 | Gộp với E-I1 + P-I1 / SC-05a / SP-07 |
| CT-05 | Schema 403 khi khóa | Tài khoản mới, sai 3 lần | E-05, E-01, G-05 | Gộp với SP-03 bước 4 |

Đề xuất **gộp CT-03, CT-04, CT-05** vào các case chức năng và bảo mật đã có. Chỉ **CT-01** (và CT-02 nếu làm) đứng riêng như case contract.

### 4.3 Tự kiểm bộ assertion (đề xuất, không gọi SUT)

Chạy các assertion S-08, S-09, E-01, G-05 trên vài body mẫu sai cố ý:
- `user` có `password`.
- `user` có `reset_token`.
- Lỗi chỉ có `message`, không có `error`.
- 401 nhưng có `token`.

Mục đích là chứng minh assertion **thực sự fail** khi gặp các body đó, tránh trường hợp validator bỏ qua `not` hay `format` (U-06, U-07; slide API tr.31). Đây là kiểm tra harness, không phải test case của SUT.

---

### Tệp đã đọc ở bước này
Không đọc thêm. Tôi dùng nội dung đã đọc ở bước 1 từ 5 tệp được phép, trong đó có `D:/KI7/testing/HW06/openapi/openapi.yaml`.
