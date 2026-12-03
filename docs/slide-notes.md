# HW06 — Ghi chú slide dùng cho bài (P00, chat B)

Lập 2026-12-03 (Asia/Saigon). Trang = **trang vật lý PDF** (đếm bằng pypdf). Text trích theo trang: `_tools/HW06/work/sources/paged/` (API, CI/CD) và `_tools/HW06/work/sources/S04…`, `S06.1…`, `S11.1…` (có dấu `=== PAGE n ===`). Một số trang chỉ là hình (không trích được text) — ghi rõ ở dưới. Đây là ghi chú nguồn để dẫn chiếu khi thiết kế/audit; không phải test case.

## 1. `slide/EN.API Testing (Redesigned) — Requirements, Techniques, Examples.pdf` (35 trang)

| Trang | Chủ đề | Ý chính dùng cho HW06 |
|---|---|---|
| 6 | Anatomy of an API call | Assert trên: status, body values, **schema** (tên + kiểu field), headers, latency, **side-effects** (state thực sự đổi) |
| 8 | Tools + environment | Cấu hình DB + server, **seed dữ liệu đã biết (fixture)**, base URL/token theo env, **smoke-call mỗi endpoint trước suite** |
| 9 | Functional | Positive & negative (id hợp lệ, id không tồn tại, không token); **Equivalence & BVA** trên input; assert status + schema + value, **không chỉ 200**; **đọc lại state** sau call thay đổi trạng thái. Ví dụ: unknown id → 404, no token → 401 |
| 10–13 | Contract testing | **Schema là yêu cầu**: mọi response khớp `openapi.yaml`; spec-as-tests (Dredd/Schemathesis); rename/đổi kiểu/nullability là thứ contract test bắt (tr.11, tr.13 ví dụ `price` phải là number) |
| 17 | Security (NFR 3) | AuthN/AuthZ matrix: **no token → 401, expired → 401, wrong role → 403**; **BOLA (API1:2023)**: user A không được đọc/sửa object của user B → 403 |
| 19 | Reliability | Idempotency: retry cùng thao tác không tạo hiệu ứng trùng (áp cho hủy đơn 2 lần / đổi status lặp) |
| 22 | Error handling | Mỗi failure mode một case âm; error body chuẩn hóa; **đúng HTTP status theo lỗi 400/401/403/404/429/500**; **không lộ stack trace** khi 500 |
| 24 | HTTP status codes | 200 OK; 400 input sai; 401 thiếu/sai auth; 403 đã xác thực nhưng không được phép (RBAC/BOLA); 404 không tồn tại; 429; 500 |
| 26 | OWASP API Security Top 10 (2023) | API1 BOLA, API2 Broken Authentication, API3 Broken Object Property Level Auth, API4 Unrestricted Resource Consumption, API5 Broken Function Level Auth, API6 Sensitive Flows, API7 SSRF, API8 Misconfiguration, API9 Inventory, API10 Unsafe Consumption |
| 27 | Strategy | Functional/contract (status, schema, values, OpenAPI) mỗi PR; security (authz, OWASP) nightly/release |
| 28–32 | Tooling | Postman/Newman cho functional + contract; OpenAPI, Schemathesis, Spectral; Postman Monitors (tr.30); mock: Prism/WireMock |
| 31 | AI-native tools | **Caution: test AI sinh có thể assert sai hoặc bỏ sót rủi ro thật — là bản nháp phải review** |
| 33 | API tests in CI/CD | Push/PR → **Newman** (functional + contract) → gate; test functional/contract hỏng chặn merge |
| 34 | AI-first | Đưa OpenAPI cho AI sinh khung test dương + âm để review; failure triage bằng AI |

## 2. `slide/S04_Domain Testing.pdf` (29 trang)

| Trang | Ý chính dùng cho HW06 |
|---|---|
| 3 | 4 bước: (1) xác định biến input/output; (2) lớp tương đương mỗi biến; (3) chọn đại diện tốt nhất; (4) với miền có thứ tự, đại diện thường là biên |
| 5–6 | Hai case cùng lớp nếu expected giống nhau; lớp **hợp lệ** và **không hợp lệ**; output cũng phân lớp |
| 8–10 | Quy tắc: miền giá trị → 1 hợp lệ + 2 không hợp lệ; **tập giá trị** xử lý khác nhau → mỗi giá trị 1 lớp hợp lệ + 1 lớp không hợp lệ (áp cho `status` ∈ {pending, confirmed, shipping, delivered, canceled}); điều kiện "must be" → 1 hợp lệ + 1 không hợp lệ (áp cho email format, kiểu JSON) |
| 11 | Nếu có lý do tin các phần tử một lớp xử lý khác nhau → tách lớp |
| 21 | Chọn case: lớp hợp lệ gộp nhiều lớp/case; **lớp không hợp lệ mỗi case đúng một lớp** |
| 24–27 | BVA: LB−1, LB, LB+1, UB−1, UB, UB+1 (áp cho số lần đăng nhập sai 2/3/4, thời gian khóa 30 s, `id` 0/1/âm/không tồn tại) |
| 28 | Điểm yếu: lỗi không nằm ở biên; miền thực thường không biết đủ |

## 3. `slide/S06.1_State Transition Tesing.pdf` (20 trang)

| Trang | Ý chính dùng cho HW06 |
|---|---|
| 2 | Mô tả SUT như **FSM / sơ đồ chuyển trạng thái**; sinh case theo **độ phủ chuyển trạng thái**; dùng **bảng trạng thái** để đánh giá chuyển **không hợp lệ** |
| 4–5 | Ví dụ **Login**: 1st/2nd/3rd try → granted / blocked — mô hình trực tiếp cho lockout FR-02 (API 1) |
| 6 | Coverage % = số state/transition đã test / tổng; All States, All Transitions |
| 9 | **N-switch**: 0-switch (mọi chuyển đơn), 1-switch (mọi cặp 2 chuyển liên tiếp) |
| 15 | Bảng trạng thái liệt kê **mọi tổ hợp state × event**, không chỉ hợp lệ → bắt lỗi cho phép đường đi không hợp lệ (áp cho 5 status × sự kiện cancel/admin-set) |
| 17–19 | Mẫu test case từ bảng: `#TC | Precondition (State) | Condition (Event) | Expected | Note (Sx ⇒ Sy)` |
| 3, 7, 8, 10, 14, 16 | Chủ yếu là hình (sơ đồ, bảng ảnh) — không trích được text; xem PDF trực tiếp |

## 4. `slide/S11.1_Security Testing.pdf` (29 trang)

| Trang | Ý chính dùng cho HW06 |
|---|---|
| 6 | Nguyên tắc: Confidentiality, Integrity, Authentication, **Authorization (theo role/permission)**, Availability, Non-repudiation |
| 7 | Authentication: **username enumeration** (thông báo lỗi khác nhau khi user có/không tồn tại — áp FR-02 "không để lộ chi tiết nguyên nhân"), độ mạnh mật khẩu, **fail-open authentication** |
| 8 | Input validation: fuzz tham số, **SQL injection** (tham số bị xử lý như SQL — SEC-05) |
| 9 | Business logic: **bỏ qua bước trong quy trình nhiều bước** (vd hủy đơn ở trạng thái sai), **trust relationship — user truy cập chức năng admin** (SEC-03) |
| 10 | Khác: thiếu security header, **tham số URL chứa thông tin nhạy cảm** |
| 24–27 | SAST/DAST/IAST/SCA; DAST dùng fuzzing lúc chạy — bài này là kiểm thử động qua API |

## 5. `slide/EN_CICD_TestHarness.pdf` (22 trang)

| Trang | Ý chính dùng cho HW06 |
|---|---|
| 5 | Pipeline: trigger → build → test → report (artifact) → gate; fail fast; **lưu artifact report mỗi run** |
| 7 | GitHub Actions: event → workflow YAML trong `.github/workflows/` → job → step → runner |
| 8 | Ví dụ `ci.yml`: `on: push/pull_request`, `runs-on: ubuntu-latest`, `actions/checkout@v4`, `actions/setup-node@v4`, `npm ci`, chạy test |
| 9 | `actions/upload-artifact@v4` (lưu Newman HTML), matrix, branch protection |
| 12–14 | Flaky test (timing/ordering/environment) — liên quan lockout 30 s và dữ liệu reset khi restart backend |
| 21 | "Green ≠ correct": pipeline xanh chỉ chứng minh các test đã viết chạy — cần ghi trung thực khi chọn tập CI all-pass |

`slide/EN.CI-CD_Harness_Demo.pdf` không nằm trong danh sách đọc của P00 (A đã ghi tr.8 demo đỏ→xanh); text có sẵn ở `_tools/HW06/work/sources/EN.CI-CD_Harness_Demo.txt`.

## 6. Ánh xạ nhanh kỹ thuật → 3 API

| Trục (đề §6.1) | API 1 login | API 2 cancel | API 3 admin status |
|---|---|---|---|
| Domain partition (S04 tr.3–10, 24–27) | email (định dạng, rỗng, thiếu, kiểu), password (đúng/sai/rỗng/thiếu), body JSON | `:id` (tồn tại/không/âm/0/chữ), token | `:id`, `status` (5 giá trị hợp lệ + ngoài tập + rỗng/thiếu/kiểu sai/hoa thường), token |
| State transition (S06.1 tr.4–5, 15, 17–19) | lockout: đếm sai 1/2/3, khóa 30 s, reset sau thành công | 5 trạng thái × hủy bởi user: cho phép pending/confirmed; cấm shipping/delivered/canceled | bảng 5×5 trạng thái × đích; final states delivered/canceled |
| Security (S11.1 tr.7–9; API tr.17, 26; SRS SEC) | SEC-05 SQLi, enumeration, SEC-01 lộ password trong `user`, API2 Broken Auth | SEC-02 no token, **BOLA** hủy đơn người khác (API1), id không tồn tại | SEC-03/API5 user thường gọi admin, token giả/hết hạn |
| Schema (API tr.6, 10–13) | `{message?, token, user{…}}` kiểu field | response hủy (spec không ghi) | response đổi status (spec không ghi) |
