# Bug report — HW06 API Testing (SV 23120229)

> Soạn bởi chat thực hiện B (AI), P08, 2026-12-09 (P09: điền issue đã đăng + ảnh trang issue), từ 2 run Newman chính thức P05 (`reports/newman/p05-run{1,2}-20261208-1605.*`, giống nhau) và repro tối thiểu `evidence/p05/bug-repro-20261208.json` (token che). Expected theo SRS/spec/OpenAPI đã audit và giả định A1–A15 (SV chấp nhận 2026-12-03), không theo SUT. Mức độ là **đề xuất**, SV duyệt. Nguồn tổng hợp ứng viên: `bugs/bug-candidates.md`. Sinh bởi `_tools/HW06/make_bug_report.py`.

**Môi trường chung:** EShop `eshop-sut` HEAD `85af3ba` (ttbhanh/eshop-sut), backend Express + SQLite `http://localhost:3000`, Node v22.21.0, Windows 11; Newman 6.2.3 + newman-reporter-htmlextra 1.23.1; SUT khởi động lại (DB seed lại) trước mỗi run chính thức. Mọi request có header `X-Student-Id: 23120229`.

**Kiểm trùng:** đọc toàn bộ issue công khai của `datkrb/SUT_Issue` (46 issue, HW02–HW05) qua API GitHub không token ngày 2026-12-09 (`_tools/HW06/work/p08/sut-issues-all.json`); so theo endpoint + hành vi + FR. Kết quả: **1 trùng** (BC-02 ↔ issue số 44), **10 mới**. Gần nhất nhưng không trùng: BC-10 cùng lớp lỗi phân quyền với issue số 43 (HW04, API tạo coupon) nhưng khác endpoint; BC-01 khác issue số 12 (HW03, ô mật khẩu trên GUI không che ký tự, không phải response API).

## Tổng hợp

| ID | Tiêu đề | API | Vi phạm | Mức (đề xuất) | Số case fail | Issue |
|---|---|---|---|---|---|---|
| BC-01 | POST /api/login trả mật khẩu plaintext và reset_token trong user | `POST /api/login` | SEC-01, SEC-07; OpenAPI `UserPublic` (A6) | Critical / High | 11 | [số 47](https://github.com/datkrb/SUT_Issue/issues/47) |
| BC-02 | Khóa tài khoản sau 2 lần đăng nhập sai và khóa ~180 giây (SRS: ≥ 3 lần, 30 giây) | `POST /api/login` | FR-02 | Major / Medium | 8 | trùng số 44 |
| BC-03 | POST /api/login thiếu trường hoặc sai kiểu trả 401 thay vì 400 (và bị tính là lần sai) | `POST /api/login` | FR-02 + A1; OpenAPI login 400 | Minor / Medium | 12 | [số 48](https://github.com/datkrb/SUT_Issue/issues/48) |
| BC-04 | Body JSON hỏng trả trang HTML kèm stack trace và đường dẫn tuyệt đối máy chủ | `POST /api/login`, `PUT /api/orders/:id/cancel`, `PUT /api/admin/orders/:id/status` | A1 (không lộ lỗi nội bộ), slide API tr.22; OpenAPI `application/json` | Major / Medium | 7 | [số 49](https://github.com/datkrb/SUT_Issue/issues/49) |
| BC-05 | Request không có body JSON làm server lỗi 500 TypeError kèm stack trace | `POST /api/login`, `PUT /api/admin/orders/:id/status` | A1 (không bao giờ 5xx) | Major / Medium | 4 | [số 50](https://github.com/datkrb/SUT_Issue/issues/50) |
| BC-06 | Token không hợp lệ (giả, sai chữ ký, alg none) trả 403 thay vì 401 | `PUT /api/orders/:id/cancel`, `PUT /api/admin/orders/:id/status` | SEC-02 + A3 | Minor / Low | 9 | [số 51](https://github.com/datkrb/SUT_Issue/issues/51) |
| BC-07 | API hủy đơn chấp nhận Authorization: Token <jwt> (không kiểm scheme Bearer) | `PUT /api/orders/:id/cancel` | SEC-02 (spec: `Authorization: Bearer <token>`) | Minor / Low | 1 | [số 52](https://github.com/datkrb/SUT_Issue/issues/52) |
| BC-08 | User hủy được đơn đang shipping | `PUT /api/orders/:id/cancel` | FR-10, FR-20 | Major / High | 1 | [số 53](https://github.com/datkrb/SUT_Issue/issues/53) |
| BC-09 | Admin chuyển được đơn canceled sang delivered | `PUT /api/admin/orders/:id/status` | FR-10 (`canceled` là trạng thái kết thúc), FR-18 | Major / High | 3 | [số 54](https://github.com/datkrb/SUT_Issue/issues/54) |
| BC-10 | Token role user gọi được API admin đổi trạng thái đơn | `PUT /api/admin/orders/:id/status` | FR-12, SEC-03 (OWASP API5:2023) | Critical / High | 6 | [số 55](https://github.com/datkrb/SUT_Issue/issues/55) |
| BC-11 | User hủy và admin đổi trạng thái đồng thời đều trả 200 — đơn đã hủy thành shipping (lost update) | `PUT /api/orders/:id/cancel` ‖ `PUT /api/admin/orders/:id/status` | FR-10 | Major / Medium | 1 | [số 56](https://github.com/datkrb/SUT_Issue/issues/56) |

Không có Fail nào được phân loại là lỗi test (`results/execution-summary.md` §6, §9). 59 case gate fail + kiểm cứng của case quan sát API2-EXT-005 gom thành 11 bug; một case có thể thuộc nhiều bug (cột Số case fail cộng lại > 59).

---

## BC-01 — POST /api/login trả mật khẩu plaintext và reset_token trong user

| Trường | Nội dung |
|---|---|
| API | `POST /api/login` |
| FR/SEC vi phạm | SEC-01, SEC-07; OpenAPI `UserPublic` (A6) |
| Severity / Priority (đề xuất) | Critical / High |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 47](https://github.com/datkrb/SUT_Issue/issues/47) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-47.png`](../evidence/issues/issue-47.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. `POST /api/register` `{"name":"Repro C01","email":"repro.C01.<run>@hw06.test","password":"Password123!"}` → 200.
2. `POST /api/login` cùng email + mật khẩu đó.

**Expected:** 200; `user` chỉ có trường công khai (OpenAPI `UserPublic`); body **không** chứa mật khẩu đã gửi, không có `reset_token` (SEC-01: mật khẩu không lưu/lộ plaintext; SEC-07).

**Actual:** 200; `user` có `password` = `"Password123!"` (đúng mật khẩu plaintext đã gửi) và `reset_token`, `login_attempts`, `locked_until`. Case API1-AI-034: OTP vừa sinh qua forgot-password nằm trong `user.reset_token`.

**Case ID (fail cả 2 run):** API1-AI-001 (gate; run1 fail, run2 fail); API1-AI-002 (gate; run1 fail, run2 fail); API1-AI-019 (gate; run1 fail, run2 fail); API1-AI-025 (gate; run1 fail, run2 fail); API1-AI-030 (gate; run1 fail, run2 fail); API1-AI-034 (gate; run1 fail, run2 fail); API1-AI-035 (gate; run1 fail, run2 fail); API1-AI-036 (gate; run1 fail, run2 fail); API1-AI-040 (gate; run1 fail, run2 fail); API1-AI-041 (gate; run1 fail, run2 fail); API1-EXT-005 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C01 register`, `C01 login đúng` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-01.png`](../evidence/issues/BC-01.png).

![BC-01](../evidence/issues/BC-01.png)

Ảnh trang GitHub issue số 47 (chụp headless, không đăng nhập):

![issue 47](../evidence/issues/issue-47.png)

---

## BC-02 — Khóa tài khoản sau 2 lần đăng nhập sai và khóa ~180 giây (SRS: ≥ 3 lần, 30 giây)

| Trường | Nội dung |
|---|---|
| API | `POST /api/login` |
| FR/SEC vi phạm | FR-02 |
| Severity / Priority (đề xuất) | Major / Medium |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Trùng** [issue số 44](https://github.com/datkrb/SUT_Issue/issues/44) của `datkrb/SUT_Issue` (HW05) — không tạo mới. Lý do: Issue HW05 BC-P04-1 cùng hành vi: khóa sau 2 lần sai, khóa ~180 s (FR-02), cùng SUT 85af3ba; HW06 tái hiện đúng hành vi đó — không tạo issue mới. |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Đăng ký user mới.
2. `POST /api/login` mật khẩu sai 2 lần (401, 401).
3. `POST /api/login` mật khẩu **đúng** ngay sau đó.

**Expected:** 200 (mới 2 lần sai); khóa chỉ khi sai ≥ 3 lần liên tiếp, mở sau 30 s (FR-02).

**Actual:** 403 `{"error":"Tài khoản đã bị khóa. Vui lòng thử lại sau."}` ngay lần 3; +33 s, +45 s, +90 s vẫn 403 (API1-AI-021, API1-EXT-003, API1-EXT-004). Đo P01: thời lượng khóa ∈ (178; 180] s.

**Case ID (fail cả 2 run):** API1-AI-013 (gate; run1 fail, run2 fail); API1-AI-019 (gate; run1 fail, run2 fail); API1-AI-021 (gate; run1 fail, run2 fail); API1-AI-022 (gate; run1 fail, run2 fail); API1-AI-024 (gate; run1 fail, run2 fail); API1-EXT-002 (gate; run1 fail, run2 fail); API1-EXT-003 (gate; run1 fail, run2 fail); API1-EXT-004 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C02 register`, `C02 sai 1`, `C02 sai 2`, `C02 đúng ngay sau 2 lần sai` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`.

---

## BC-03 — POST /api/login thiếu trường hoặc sai kiểu trả 401 thay vì 400 (và bị tính là lần sai)

| Trường | Nội dung |
|---|---|
| API | `POST /api/login` |
| FR/SEC vi phạm | FR-02 + A1; OpenAPI login 400 |
| Severity / Priority (đề xuất) | Minor / Medium |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 48](https://github.com/datkrb/SUT_Issue/issues/48) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-48.png`](../evidence/issues/issue-48.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Đăng ký user mới.
2. `POST /api/login` `{"email":"<user>"}` (thiếu password).
3. `POST /api/login` `{"email":123,"password":"Password123!"}`.

**Expected:** 400 `ErrorResponse` (A1: request sai định dạng → 400; OpenAPI khai 400 cho login); request bị từ chối do validation không tăng bộ đếm sai (A15).

**Actual:** 401 `{"error":"Invalid email or password"}` cho cả hai; request sai kiểu được tính là lần đăng nhập sai (API1-AI-013 lần 3, API1-EXT-002 bước 3–4 → 403 khóa). Data-driven `api1-types`: 21 assertion fail.

**Case ID (fail cả 2 run):** API1-AI-005 (gate; run1 fail, run2 fail); API1-AI-007 (gate; run1 fail, run2 fail); API1-AI-008 (gate; run1 fail, run2 fail); API1-AI-011 (gate; run1 fail, run2 fail); API1-AI-012 (gate; run1 fail, run2 fail); API1-AI-013 (gate; run1 fail, run2 fail); API1-AI-015 (gate; run1 fail, run2 fail); API1-AI-016 (gate; run1 fail, run2 fail); API1-AI-017 (gate; run1 fail, run2 fail); API1-AI-031 (gate; run1 fail, run2 fail); API1-AI-032 (gate; run1 fail, run2 fail); API1-AI-033 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C03 register`, `C03 thiếu password`, `C03 email là số` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-03.png`](../evidence/issues/BC-03.png).

![BC-03](../evidence/issues/BC-03.png)

Ảnh trang GitHub issue số 48 (chụp headless, không đăng nhập):

![issue 48](../evidence/issues/issue-48.png)

---

## BC-04 — Body JSON hỏng trả trang HTML kèm stack trace và đường dẫn tuyệt đối máy chủ

| Trường | Nội dung |
|---|---|
| API | `POST /api/login`, `PUT /api/orders/:id/cancel`, `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | A1 (không lộ lỗi nội bộ), slide API tr.22; OpenAPI `application/json` |
| Severity / Priority (đề xuất) | Major / Medium |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 49](https://github.com/datkrb/SUT_Issue/issues/49) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-49.png`](../evidence/issues/issue-49.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. `POST /api/login` với `Content-Type: application/json`, body thô `{"email":"x@y.z","password":` (JSON bị cắt).

**Expected:** 400 JSON `ErrorResponse`, không stack trace, không đường dẫn nội bộ.

**Actual:** 400 `text/html` `<pre>SyntaxError: Unexpected end of JSON input … at … node_modules …` (stack + đường dẫn tuyệt đối). Tương tự ở cancel (API2-AI-039), admin status (API3-AI-049, 050); body 1 MB → 413 HTML `PayloadTooLargeError` + stack (API3-AI-069).

**Case ID (fail cả 2 run):** API1-AI-014 (gate; run1 fail, run2 fail); API1-AI-017 (gate; run1 fail, run2 fail); API1-EXT-002 (gate; run1 fail, run2 fail); API2-AI-039 (gate; run1 fail, run2 fail); API3-AI-049 (gate; run1 fail, run2 fail); API3-AI-050 (gate; run1 fail, run2 fail); API3-AI-069 (quan sát; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C04 JSON hỏng` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-04.png`](../evidence/issues/BC-04.png).

![BC-04](../evidence/issues/BC-04.png)

Ảnh trang GitHub issue số 49 (chụp headless, không đăng nhập):

![issue 49](../evidence/issues/issue-49.png)

---

## BC-05 — Request không có body JSON làm server lỗi 500 TypeError kèm stack trace

| Trường | Nội dung |
|---|---|
| API | `POST /api/login`, `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | A1 (không bao giờ 5xx) |
| Severity / Priority (đề xuất) | Major / Medium |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 50](https://github.com/datkrb/SUT_Issue/issues/50) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-50.png`](../evidence/issues/issue-50.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. `POST /api/login?email=<user>&password=Password123!` không body (hoặc form-urlencoded / text/plain / thiếu Content-Type).

**Expected:** 400 JSON `ErrorResponse`.

**Actual:** 500 `text/html` `TypeError: Cannot destructure property 'email' of 'req.body' as it is undefined` + stack. Admin status với `text/plain` / thiếu Content-Type cũng 500 (API3-AI-063, 064).

**Case ID (fail cả 2 run):** API1-AI-018 (gate; run1 fail, run2 fail); API1-EXT-006 (quan sát; run1 fail, run2 fail); API3-AI-063 (quan sát; run1 fail, run2 fail); API3-AI-064 (quan sát; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C05 query string, không body` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-05.png`](../evidence/issues/BC-05.png).

![BC-05](../evidence/issues/BC-05.png)

Ảnh trang GitHub issue số 50 (chụp headless, không đăng nhập):

![issue 50](../evidence/issues/issue-50.png)

---

## BC-06 — Token không hợp lệ (giả, sai chữ ký, alg none) trả 403 thay vì 401

| Trường | Nội dung |
|---|---|
| API | `PUT /api/orders/:id/cancel`, `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | SEC-02 + A3 |
| Severity / Priority (đề xuất) | Minor / Low |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 51](https://github.com/datkrb/SUT_Issue/issues/51) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-51.png`](../evidence/issues/issue-51.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Tạo đơn pending của test@eshop.com (cart → checkout).
2. `PUT /api/orders/<id>/cancel` với `Authorization: Bearer abc.def.ghi`.

**Expected:** 401 (A3: thiếu/sai token → 401; 403 chỉ dành cho token đúng nhưng sai quyền). Đơn không đổi.

**Actual:** 403 `{"error":"Forbidden"}`; cùng kết quả với Basic, token sai chữ ký, token sửa payload, `alg: none`. Đơn không đổi (read-back pass).

**Case ID (fail cả 2 run):** API2-AI-014 (gate; run1 fail, run2 fail); API2-AI-016 (gate; run1 fail, run2 fail); API2-AI-017 (gate; run1 fail, run2 fail); API2-AI-018 (gate; run1 fail, run2 fail); API2-AI-019 (gate; run1 fail, run2 fail); API3-AI-053 (gate; run1 fail, run2 fail); API3-AI-054 (gate; run1 fail, run2 fail); API3-AI-055 (gate; run1 fail, run2 fail); API3-AI-070 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C06 token giả abc.def.ghi` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-06.png`](../evidence/issues/BC-06.png).

![BC-06](../evidence/issues/BC-06.png)

Ảnh trang GitHub issue số 51 (chụp headless, không đăng nhập):

![issue 51](../evidence/issues/issue-51.png)

---

## BC-07 — API hủy đơn chấp nhận Authorization: Token <jwt> (không kiểm scheme Bearer)

| Trường | Nội dung |
|---|---|
| API | `PUT /api/orders/:id/cancel` |
| FR/SEC vi phạm | SEC-02 (spec: `Authorization: Bearer <token>`) |
| Severity / Priority (đề xuất) | Minor / Low |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 52](https://github.com/datkrb/SUT_Issue/issues/52) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-52.png`](../evidence/issues/issue-52.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Tạo đơn pending của test@eshop.com.
2. `PUT /api/orders/<id>/cancel` với `Authorization: Token <jwt hợp lệ của chủ đơn>`.
3. Đọc lại `GET /api/orders/<id>`.

**Expected:** 401 (scheme không phải `Bearer`); đơn vẫn `pending`.

**Actual:** 200 `Order canceled successfully`; read-back `canceled`.

**Case ID (fail cả 2 run):** API2-EXT-006 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C07 scheme Token`, `C07 read-back` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-07.png`](../evidence/issues/BC-07.png).

![BC-07](../evidence/issues/BC-07.png)

Ảnh trang GitHub issue số 52 (chụp headless, không đăng nhập):

![issue 52](../evidence/issues/issue-52.png)

---

## BC-08 — User hủy được đơn đang shipping

| Trường | Nội dung |
|---|---|
| API | `PUT /api/orders/:id/cancel` |
| FR/SEC vi phạm | FR-10, FR-20 |
| Severity / Priority (đề xuất) | Major / High |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 53](https://github.com/datkrb/SUT_Issue/issues/53) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-53.png`](../evidence/issues/issue-53.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. test@eshop.com tạo đơn (cart → checkout).
2. Admin `PUT /api/admin/orders/<id>/status` `confirmed` rồi `shipping`.
3. User `PUT /api/orders/<id>/cancel`.
4. Đọc lại đơn.

**Expected:** 400 (chấp nhận 409, A9); đơn vẫn `shipping` (FR-10: user chỉ hủy khi `pending`/`confirmed`).

**Actual:** 200 `Order canceled successfully`; read-back `canceled`. Case API2-AI-003 fail ổn định (2 run P05 + run GitHub Actions số 2 của repo HW06 dùng làm mẫu run đỏ).

**Case ID (fail cả 2 run):** API2-AI-003 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C08 user hủy đơn shipping`, `C08 read-back` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-08.png`](../evidence/issues/BC-08.png).

![BC-08](../evidence/issues/BC-08.png)

Ảnh trang GitHub issue số 53 (chụp headless, không đăng nhập):

![issue 53](../evidence/issues/issue-53.png)

---

## BC-09 — Admin chuyển được đơn canceled sang delivered

| Trường | Nội dung |
|---|---|
| API | `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | FR-10 (`canceled` là trạng thái kết thúc), FR-18 |
| Severity / Priority (đề xuất) | Major / High |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 54](https://github.com/datkrb/SUT_Issue/issues/54) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-54.png`](../evidence/issues/issue-54.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Tạo đơn pending.
2. Admin `{"status":"canceled"}`.
3. Admin `{"status":"delivered"}`.
4. Đọc lại đơn.

**Expected:** 400 (chấp nhận 409); đơn vẫn `canceled`.

**Actual:** 200 `Order status updated`; read-back `delivered`. Các đích khác từ `canceled` bị từ chối 400 đúng (API3-AI-021…023, 025 pass); lỗi cũng xảy ra với đơn do user hủy (API2-EXT-003) và đơn từng `confirmed` (API3-EXT-001).

**Case ID (fail cả 2 run):** API2-EXT-003 (gate; run1 fail, run2 fail); API3-AI-024 (gate; run1 fail, run2 fail); API3-EXT-001 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `fixture admin -> canceled`, `C09 admin canceled -> delivered`, `C09 read-back` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-09.png`](../evidence/issues/BC-09.png).

![BC-09](../evidence/issues/BC-09.png)

Ảnh trang GitHub issue số 54 (chụp headless, không đăng nhập):

![issue 54](../evidence/issues/issue-54.png)

---

## BC-10 — Token role user gọi được API admin đổi trạng thái đơn

| Trường | Nội dung |
|---|---|
| API | `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | FR-12, SEC-03 (OWASP API5:2023) |
| Severity / Priority (đề xuất) | Critical / High |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 55](https://github.com/datkrb/SUT_Issue/issues/55) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-55.png`](../evidence/issues/issue-55.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Tạo đơn pending của test@eshop.com.
2. `PUT /api/admin/orders/<id>/status` với `Authorization: Bearer <token test@eshop.com (role user)>`, body `{"status":"confirmed"}`.
3. Đọc lại đơn.

**Expected:** 403; đơn vẫn `pending` (FR-12: `/api/admin/*` yêu cầu `role = 'admin'`).

**Actual:** 200 `Order status updated`; read-back `confirmed`. Đổi được cả đơn của user khác (API3-AI-058 → `canceled`), đặt `delivered` (API3-EXT-002). Id không tồn tại → 404, chuyển sai → 400: kiểm dữ liệu trước, không kiểm quyền. (Cùng lớp lỗi với issue HW04 về API coupon nhưng khác endpoint.)

**Case ID (fail cả 2 run):** API3-AI-056 (gate; run1 fail, run2 fail); API3-AI-057 (gate; run1 fail, run2 fail); API3-AI-058 (gate; run1 fail, run2 fail); API3-AI-065 (gate; run1 fail, run2 fail); API3-EXT-002 (gate; run1 fail, run2 fail); API3-EXT-003 (gate; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C10 token user gọi API admin`, `C10 read-back` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-10.png`](../evidence/issues/BC-10.png).

![BC-10](../evidence/issues/BC-10.png)

Ảnh trang GitHub issue số 55 (chụp headless, không đăng nhập):

![issue 55](../evidence/issues/issue-55.png)

---

## BC-11 — User hủy và admin đổi trạng thái đồng thời đều trả 200 — đơn đã hủy thành shipping (lost update)

| Trường | Nội dung |
|---|---|
| API | `PUT /api/orders/:id/cancel` ‖ `PUT /api/admin/orders/:id/status` |
| FR/SEC vi phạm | FR-10 |
| Severity / Priority (đề xuất) | Major / Medium |
| Môi trường | SUT `85af3ba`, `http://localhost:3000`, Newman 6.2.3; header `X-Student-Id: 23120229` |
| Trạng thái issue | **Đã đăng** [issue số 56](https://github.com/datkrb/SUT_Issue/issues/56) ngày 2026-12-09 09:41 +07:00 (chat A, SV cho phép 2026-12-08); verify P09: marker, tiêu đề, ảnh raw khớp. Ảnh trang issue [`evidence/issues/issue-56.png`](../evidence/issues/issue-56.png). |

**Bước tái hiện tối thiểu** (token che `eyJhbGciOiJI…(che)`):

1. Tạo đơn của test@eshop.com, admin đặt `confirmed`.
2. Gửi **đồng thời** (a) user `PUT /api/orders/<id>/cancel` và (b) admin `PUT /api/admin/orders/<id>/status` `{"status":"shipping"}`.
3. Đọc lại đơn. Lặp 5 lần; đối chứng: gửi (a) rồi (b) tuần tự.

**Expected:** Đúng một request thành công; trạng thái cuối khớp request đó (đơn đã `canceled` thì không thể chuyển tiếp — FR-10).

**Actual:** 4/5 lần cả hai 200 và trạng thái cuối `shipping` dù user đã nhận "Order canceled successfully". Chạy tuần tự thì (b) bị từ chối 400 đúng. Case API2-EXT-005 là case **quan sát** (`gate: false`, không vào CI) — báo kèm repro theo quyết định điều phối 2026-12-08.

**Case ID (fail cả 2 run):** API2-EXT-005 (quan sát; run1 fail, run2 fail)

**Bằng chứng:** repro tag `C11#2 (a) user cancel`, `C11#2 (b) admin shipping`, `C11#2 read-back`, `C11#1 tóm tắt`, `C11#2 tóm tắt`, `C11#3 tóm tắt`, `C11#4 tóm tắt`, `C11#5 tóm tắt`, `C11 tổng`, `C11 đối chứng tuần tự (a) user cancel`, `C11 đối chứng tuần tự (b) admin shipping` trong `evidence/p05/bug-repro-20261208.json`; `reports/newman/p05-run1-20261208-1605.html`; ảnh [`evidence/issues/BC-11.png`](../evidence/issues/BC-11.png).

![BC-11](../evidence/issues/BC-11.png)

Ảnh trang GitHub issue số 56 (chụp headless, không đăng nhập):

![issue 56](../evidence/issues/issue-56.png)
