# Kết quả thực thi P05 (Newman)

> Sinh bởi `_tools/HW06/triage_p05.js` từ report `reports/newman/p05-*-20261208-1605.*` (AI). Phân loại Fail là đề xuất của AI — SV duyệt. Expected không đổi theo SUT; chỗ oracle cần quyết đã được chat A quyết ngày 2026-12-08 (§9).

## 1. Các lần chạy

| Run | Report | Bắt đầu (UTC) | Thời lượng | Request (gồm request phụ) |
|---|---|---|---:|---:|
| run1 | `reports/newman/p05-run1-20261208-1605.json.gz` (+ .html/.xml/.cli.txt) | 2026-12-08T09:05:51.359Z | 289.6 s | 1045 |
| run2 | `reports/newman/p05-run2-20261208-1605.json.gz` (+ .html/.xml/.cli.txt) | 2026-12-08T09:11:01.616Z | 288.9 s | 1045 |
| DD api1-email-format | `reports/newman/p05-dd-api1-email-format-20261208-1605.json` | — | — | 15 (iteration 5) |
| DD api1-types | `reports/newman/p05-dd-api1-types-20261208-1605.json` | — | — | 20 (iteration 12) |
| DD api1-wrong-password | `reports/newman/p05-dd-api1-wrong-password-20261208-1605.json` | — | — | 19 (iteration 7) |
| DD api1-sqli-email | `reports/newman/p05-dd-api1-sqli-email-20261208-1605.json` | — | — | 9 (iteration 4) |
| DD api2-bad-id | `reports/newman/p05-dd-api2-bad-id-20261208-1605.json` | — | — | 10 (iteration 5) |
| DD api3-bad-id | `reports/newman/p05-dd-api3-bad-id-20261208-1605.json` | — | — | 29 (iteration 8) |
| DD api3-status-domain | `reports/newman/p05-dd-api3-status-domain-20261208-1605.json` | — | — | 77 (iteration 14) |

## 2. Theo API × kết quả (run 1)

| API | pass | fail | observed | blocked | not-run | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| API1 | 15 | 32 | 4 | 0 | 0 | 51 |
| API2 | 30 | 10 | 8 | 0 | 0 | 48 |
| API3 | 57 | 17 | 1 | 0 | 0 | 75 |

## 3. Theo kỹ thuật (run 1; case nhiều kỹ thuật đếm ở mỗi kỹ thuật)

| Kỹ thuật | pass | fail | observed | blocked | not-run | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| EP | 36 | 20 | 3 | 0 | 0 | 59 |
| Schema | 12 | 7 | 1 | 0 | 0 | 20 |
| BVA | 11 | 6 | 0 | 0 | 0 | 17 |
| Security | 32 | 32 | 7 | 0 | 0 | 71 |
| State | 43 | 15 | 4 | 0 | 0 | 62 |

## 4. Theo nguồn (run 1)

| Nguồn | pass | fail | observed | blocked | not-run | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| ai-fixed | 10 | 6 | 2 | 0 | 0 | 18 |
| ai | 87 | 42 | 8 | 0 | 0 | 137 |
| extended | 5 | 11 | 3 | 0 | 0 | 19 |

## 5. So sánh 2 lần chạy

Kết quả từng case (và danh sách assertion fail) **giống nhau** giữa run 1 và run 2.


## 6. Fail theo nguyên nhân (đề xuất phân loại)

| Nhóm | Nguyên nhân | Loại | Case |
|---|---|---|---|
| C01 | Login trả `user.password` (plaintext) và `reset_token` trong response | SUT bug (ứng viên) | API1-AI-001, API1-AI-002, API1-AI-019, API1-AI-025, API1-AI-030, API1-AI-034, API1-AI-035, API1-AI-036, API1-AI-040, API1-AI-041, API1-EXT-005 |
| C02 | Khóa tài khoản sau 2 lần sai (SRS: 3) và khóa kéo dài quá 30 s | SUT bug (ứng viên) | API1-AI-013, API1-AI-019, API1-AI-021, API1-AI-022, API1-AI-024, API1-EXT-002, API1-EXT-003, API1-EXT-004 |
| C03 | Thiếu/sai kiểu email, password hoặc body → 401 thay vì 400 (không validate đầu vào) | SUT bug (ứng viên) | API1-AI-005, API1-AI-007, API1-AI-008, API1-AI-011, API1-AI-012, API1-AI-013, API1-AI-015, API1-AI-016, API1-AI-017, API1-AI-031, API1-AI-032, API1-AI-033 |
| C04 | JSON hỏng / body quá lớn → trang lỗi HTML kèm stack trace (Express mặc định) | SUT bug (ứng viên) | API1-AI-014, API1-AI-017, API1-EXT-002, API2-AI-039, API3-AI-049, API3-AI-050, API3-AI-069 |
| C05 | Không có body JSON (query string, form-urlencoded, text/plain, thiếu Content-Type) → 500 TypeError | SUT bug (ứng viên) | API1-AI-018, API1-EXT-006, API3-AI-063, API3-AI-064 |
| C06 | Token sai/giả/alg none → 403 thay vì 401 | SUT bug (ứng viên) | API2-AI-014, API2-AI-016, API2-AI-017, API2-AI-018, API2-AI-019, API3-AI-053, API3-AI-054, API3-AI-055, API3-AI-070 |
| C07 | Chấp nhận scheme `Token` (không kiểm `Bearer`) | SUT bug (ứng viên) | API2-EXT-006 |
| C08 | User hủy được đơn `shipping` (FR-10) | SUT bug (ứng viên) | API2-AI-003 |
| C09 | Admin chuyển được đơn `canceled` → `delivered` (FR-10) | SUT bug (ứng viên) | API2-EXT-003, API3-AI-024, API3-EXT-001 |
| C10 | Token role user gọi được API admin đổi trạng thái (thiếu kiểm role, FR-12/SEC-03) | SUT bug (ứng viên) | API3-AI-056, API3-AI-057, API3-AI-058, API3-AI-065, API3-EXT-002, API3-EXT-003 |
| C11 | Hai thao tác đổi trạng thái đồng thời cùng trả 200 (không khóa/kiểm trạng thái nguyên tử) | SUT bug (ứng viên) | API2-EXT-005 |
| TEST | lỗi script test | test error | — (không còn) |


## 7. Case gate Pass cả 2 lần (đầu vào CI P06 — chỉ liệt kê)

102 case: API1-AI-003, API1-AI-004, API1-AI-006, API1-AI-009, API1-AI-010, API1-AI-020, API1-AI-026, API1-AI-027, API1-AI-028, API1-AI-029, API1-AI-037, API1-AI-038, API1-AI-039, API1-AI-042, API1-EXT-007, API2-AI-001, API2-AI-002, API2-AI-004, API2-AI-005, API2-AI-006, API2-AI-007, API2-AI-008, API2-AI-009, API2-AI-010, API2-AI-011, API2-AI-012, API2-AI-013, API2-AI-015, API2-AI-021, API2-AI-022, API2-AI-023, API2-AI-024, API2-AI-025, API2-AI-027, API2-AI-030, API2-AI-031, API2-AI-032, API2-AI-033, API2-AI-034, API2-AI-035, API2-AI-038, API2-AI-042, API2-EXT-001, API2-EXT-002, API2-EXT-004, API3-AI-001, API3-AI-002, API3-AI-003, API3-AI-004, API3-AI-005, API3-AI-006, API3-AI-007, API3-AI-008, API3-AI-009, API3-AI-010, API3-AI-011, API3-AI-012, API3-AI-013, API3-AI-014, API3-AI-015, API3-AI-016, API3-AI-017, API3-AI-018, API3-AI-019, API3-AI-020, API3-AI-021, API3-AI-022, API3-AI-023, API3-AI-025, API3-AI-026, API3-AI-027, API3-AI-028, API3-AI-029, API3-AI-030, API3-AI-031, API3-AI-032, API3-AI-033, API3-AI-034, API3-AI-035, API3-AI-036, API3-AI-037, API3-AI-038, API3-AI-039, API3-AI-040, API3-AI-041, API3-AI-042, API3-AI-043, API3-AI-044, API3-AI-045, API3-AI-046, API3-AI-047, API3-AI-048, API3-AI-051, API3-AI-052, API3-AI-059, API3-AI-060, API3-AI-061, API3-AI-062, API3-AI-066, API3-AI-067, API3-AI-068, API3-EXT-004

## 8. Chi tiết từng case (run 1)

| Case | Gate | Run1 | Run2 | Thời gian | Request → response | Fail / quan sát |
|---|---|---|---|---:|---|---|
| API1-AI-001 | có | fail | fail | 0.1 s | [đúng mật khẩu] POST /api/login → 200 (3 ms) | ✗ API1-AI-001 schema LoginResponse<br>✗ API1-AI-001 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-001 user không có password/reset_token (S-08/S-09) |
| API1-AI-002 | có | fail | fail | 0.1 s | [login đúng + header thừa] POST /api/login → 200 (4 ms) | ✗ API1-AI-002 schema LoginResponse<br>✗ API1-AI-002 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-002 user không có password/reset_token (S-08/S-09) |
| API1-AI-003 | có | pass | pass | 0.1 s | [email chưa đăng ký] POST /api/login → 401 (5 ms) |  |
| API1-AI-004 | có | pass | pass | 0.6 s | [0 mốc: email chưa đăng ký] POST /api/login → 401 (4 ms)<br>[1 email sai định dạng "test.domain.com"] POST /api/login → 401 (3 ms)<br>[2 email sai định dạng "test@"] POST /api/login → 401 (4 ms)<br>[3 email sai định dạng "@domain.com"] POST /api/login → 401 (3 ms)<br>[4 email sai định dạng "test@@domain.com"] POST /api/login → 401 (3 ms)<br>[5 email sai định dạng "te st@domain.com"] POST /api/login → 401 (3 ms) |  |
| API1-AI-005 | có | fail | fail | 0.1 s | [email rỗng] POST /api/login → 401 (3 ms) | ✗ API1-AI-005 status ∈ [400] (nhận 401) |
| API1-AI-006 | có | pass | pass | 0.1 s | [email toàn khoảng trắng] POST /api/login → 401 (3 ms) |  |
| API1-AI-007 | có | fail | fail | 0.1 s | [thiếu email] POST /api/login → 401 (3 ms) | ✗ API1-AI-007 status ∈ [400] (nhận 401) |
| API1-AI-008 | có | fail | fail | 0.5 s | [#1 email kiểu 123] POST /api/login → 401 (3 ms)<br>[#2 email kiểu true] POST /api/login → 401 (3 ms)<br>[#3 email kiểu null] POST /api/login → 401 (4 ms)<br>[#4 email kiểu []] POST /api/login → 401 (5 ms)<br>[#5 email kiểu {}] POST /api/login → 401 (3 ms) | ✗ API1-AI-008 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-008 #2 status ∈ [400] (nhận 401)<br>✗ API1-AI-008 #3 status ∈ [400] (nhận 401)<br>✗ API1-AI-008 #4 status ∈ [400] (nhận 401)<br>✗ API1-AI-008 #5 status ∈ [400] (nhận 401) |
| API1-AI-009 | có | pass | pass | 0.1 s | [sai mật khẩu] POST /api/login → 401 (3 ms) |  |
| API1-AI-010 | có | pass | pass | 0.4 s | [#1 mật khẩu biên "password123!"] POST /api/login → 401 (5 ms)<br>[#2 mật khẩu biên "Password123"] POST /api/login → 401 (3 ms)<br>[#3 mật khẩu biên "Password123!!"] POST /api/login → 401 (4 ms)<br>[#4 mật khẩu biên "a"] POST /api/login → 401 (4 ms) |  |
| API1-AI-011 | có | fail | fail | 0.1 s | [password rỗng] POST /api/login → 401 (4 ms) | ✗ API1-AI-011 status ∈ [400] (nhận 401) |
| API1-AI-012 | có | fail | fail | 0.1 s | [thiếu password] POST /api/login → 401 (3 ms) | ✗ API1-AI-012 status ∈ [400] (nhận 401) |
| API1-AI-013 | có | fail | fail | 0.3 s | [#1 password kiểu 12345678] POST /api/login → 401 (5 ms)<br>[#2 password kiểu null] POST /api/login → 401 (4 ms)<br>[#3 password kiểu {}] POST /api/login → 403 (3 ms) | ✗ API1-AI-013 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-013 #2 status ∈ [400] (nhận 401)<br>✗ API1-AI-013 #3 status ∈ [400] (nhận 403) |
| API1-AI-014 | có | fail | fail | 0.1 s | [JSON hỏng] POST /api/login → 400 (7 ms) | ✗ API1-AI-014 Content-Type JSON<br>✗ API1-AI-014 body là JSON object<br>✗ API1-AI-014 không stack trace / lỗi nội bộ (A1)<br>✗ API1-AI-014 ErrorResponse: error/message là string không rỗng (A2) |
| API1-AI-015 | có | fail | fail | 0.0 s | [không body (Content-Type JSON)] POST /api/login → 401 (3 ms) | ✗ API1-AI-015 status ∈ [400] (nhận 401) |
| API1-AI-016 | có | fail | fail | 0.1 s | [body {}] POST /api/login → 401 (3 ms) | ✗ API1-AI-016 status ∈ [400] (nhận 401) |
| API1-AI-017 | có | fail | fail | 0.4 s | [#1 body []] POST /api/login → 401 (3 ms)<br>[#2 body "text"] POST /api/login → 400 (4 ms)<br>[#3 body 123] POST /api/login → 400 (4 ms)<br>[#4 body null] POST /api/login → 400 (3 ms) | ✗ API1-AI-017 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-017 #2 Content-Type JSON<br>✗ API1-AI-017 #2 body là JSON object<br>✗ API1-AI-017 #2 không stack trace / lỗi nội bộ (A1)<br>✗ API1-AI-017 #2 ErrorResponse: error/message là string không rỗng (A2)<br>✗ API1-AI-017 #3 Content-Type JSON<br>✗ API1-AI-017 #3 body là JSON object<br>✗ API1-AI-017 #3 không stack trace / lỗi nội bộ (A1)<br>✗ API1-AI-017 #3 ErrorResponse: error/message là string không rỗng (A2)<br>✗ API1-AI-017 #4 Content-Type JSON<br>✗ API1-AI-017 #4 body là JSON object<br>✗ API1-AI-017 #4 không stack trace / lỗi nội bộ (A1)<br>✗ API1-AI-017 #4 ErrorResponse: error/message là string không rỗng (A2) |
| API1-AI-018 | có | fail | fail | 0.1 s | [thông tin đăng nhập ở query string] POST /api/login → 500 (6 ms) | ✗ API1-AI-018 status ∈ [400] (nhận 500)<br>✗ API1-AI-018 không 5xx (A1)<br>✗ API1-AI-018 Content-Type JSON<br>✗ API1-AI-018 body là JSON object<br>✗ API1-AI-018 không stack trace / lỗi nội bộ (A1) |
| API1-AI-019 | có | fail | fail | 0.6 s | [1 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[2 đúng mật khẩu] POST /api/login → 200 (6 ms)<br>[3 sai mật khẩu] POST /api/login → 401 (5 ms)<br>[4 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (4 ms)<br>[6 sai mật khẩu] POST /api/login → 403 (4 ms) | ✗ API1-AI-019 2 schema LoginResponse<br>✗ API1-AI-019 2 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-019 2 user không có password/reset_token (S-08/S-09)<br>✗ API1-AI-019 5 status ∈ [200] (nhận 403)<br>✗ API1-AI-019 6 status ∈ [401] (nhận 403) |
| API1-AI-020 | có | pass | pass | 27.3 s | [1 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu] POST /api/login → 403 (3 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (3 ms)<br>[5 sai mật khẩu] POST /api/login → 403 (4 ms)<br>[6 đúng mật khẩu] POST /api/login → 403 (6 ms) |  |
| API1-AI-021 | có | fail | fail | 33.7 s | [1 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[3 sai mật khẩu] POST /api/login → 403 (4 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (5 ms)<br>[5 sai mật khẩu] POST /api/login → 403 (3 ms)<br>[6 sai mật khẩu] POST /api/login → 403 (3 ms)<br>[7 đúng mật khẩu] POST /api/login → 403 (2 ms) | ✗ API1-AI-021 4 status ∈ [200] (nhận 403)<br>✗ API1-AI-021 5 status ∈ [401] (nhận 403)<br>✗ API1-AI-021 6 status ∈ [401] (nhận 403)<br>✗ API1-AI-021 7 status ∈ [200] (nhận 403) |
| API1-AI-022 | có | fail | fail | 0.4 s | [1 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[3 thiếu password] POST /api/login → 403 (3 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (4 ms) | ✗ API1-AI-022 3 status ∈ [400] (nhận 403)<br>✗ API1-AI-022 4 status ∈ [200] (nhận 403) |
| API1-AI-023 | không | observed | observed | 0.5 s | [1 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[3 thiếu password] POST /api/login → 403 (4 ms)<br>[4 sai mật khẩu] POST /api/login → 403 (4 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (4 ms) | obs: API1-AI-023 1 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-023 2 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-023 3 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau.<br>obs: API1-AI-023 4 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau.<br>obs: API1-AI-023 5 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau. |
| API1-AI-024 | có | fail | fail | 0.4 s | [1 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[2 email chưa đăng ký, sai mật khẩu] POST /api/login → 401 (4 ms)<br>[3 sai mật khẩu] POST /api/login → 401 (4 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (4 ms) | ✗ API1-AI-024 4 status ∈ [200] (nhận 403) |
| API1-AI-025 | có | fail | fail | 2.3 s | [1 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (4 ms)<br>[2 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 403 (3 ms)<br>[4 đúng mật khẩu] POST /api/login → 200 (3 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (3 ms) | ✗ API1-AI-025 4 schema LoginResponse<br>✗ API1-AI-025 4 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-025 4 user không có password/reset_token (S-08/S-09) |
| API1-AI-026 | có | pass | pass | 0.4 s | [#1 SQLi email 1] POST /api/login → 401 (4 ms)<br>[#2 SQLi email 2] POST /api/login → 401 (2 ms)<br>[#3 SQLi email 3] POST /api/login → 401 (3 ms)<br>[#4 SQLi email 4] POST /api/login → 401 (3 ms) |  |
| API1-AI-027 | có | pass | pass | 0.2 s | [#1 email + '--] POST /api/login → 401 (3 ms)<br>[#2 email + ' OR '1'='1] POST /api/login → 401 (4 ms) |  |
| API1-AI-028 | có | pass | pass | 0.1 s | [UNION SELECT] POST /api/login → 401 (10 ms) |  |
| API1-AI-029 | có | pass | pass | 0.3 s | [#1 SQLi password 1] POST /api/login → 401 (3 ms)<br>[#2 SQLi password 2] POST /api/login → 401 (3 ms)<br>[#3 SQLi password 3] POST /api/login → 401 (4 ms) |  |
| API1-AI-030 | có | fail | fail | 0.2 s | [1 password DROP TABLE] POST /api/login → 401 (4 ms)<br>[2 đúng mật khẩu] POST /api/login → 200 (4 ms) | ✗ API1-AI-030 2 schema LoginResponse<br>✗ API1-AI-030 2 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-030 2 user không có password/reset_token (S-08/S-09) |
| API1-AI-031 | có | fail | fail | 0.2 s | [#1 password {"$ne":null}] POST /api/login → 401 (3 ms)<br>[#2 password {"$gt":""}] POST /api/login → 401 (3 ms) | ✗ API1-AI-031 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-031 #2 status ∈ [400] (nhận 401) |
| API1-AI-032 | có | fail | fail | 0.2 s | [#1 password mảng] POST /api/login → 401 (10 ms)<br>[#2 password true] POST /api/login → 401 (5 ms) | ✗ API1-AI-032 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-032 #2 status ∈ [400] (nhận 401) |
| API1-AI-033 | có | fail | fail | 0.2 s | [#1 email {"$ne":null}] POST /api/login → 401 (11 ms)<br>[#2 email mảng] POST /api/login → 401 (3 ms) | ✗ API1-AI-033 #1 status ∈ [400] (nhận 401)<br>✗ API1-AI-033 #2 status ∈ [400] (nhận 401) |
| API1-AI-034 | có | fail | fail | 0.1 s | [đúng mật khẩu] POST /api/login → 200 (10 ms) | ✗ API1-AI-034 schema LoginResponse<br>✗ API1-AI-034 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-034 user không có password/reset_token (S-08/S-09)<br>✗ API1-AI-034 body không chứa mật khẩu<br>✗ API1-AI-034 body không chứa OTP vừa sinh |
| API1-AI-035 | có | fail | fail | 0.1 s | [đúng mật khẩu] POST /api/login → 200 (3 ms) | ✗ API1-AI-035 schema LoginResponse<br>✗ API1-AI-035 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-035 user không có password/reset_token (S-08/S-09) |
| API1-AI-036 | có | fail | fail | 0.1 s | [1 đúng mật khẩu] POST /api/login → 200 (12 ms)<br>[2 GET /api/users/me bằng token vừa nhận] GET /api/users/me → 200 (3 ms) | ✗ API1-AI-036 1 schema LoginResponse<br>✗ API1-AI-036 1 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-036 1 user không có password/reset_token (S-08/S-09) |
| API1-AI-037 | có | pass | pass | 2.4 s | [1 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (4 ms)<br>[2 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 403 (4 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (3 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (5 ms) | obs: API1-AI-037 1 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-037 2 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-037 3 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau. |
| API1-AI-038 | có | pass | pass | 3.4 s | [1 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (4 ms)<br>[2 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 403 (7 ms)<br>[4 đúng + login_attempts/locked_until giả] POST /api/login → 403 (4 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (4 ms) | obs: API1-AI-038 1 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-038 2 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-038 3 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau. |
| API1-AI-039 | có | pass | pass | 2.4 s | [1 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (5 ms)<br>[2 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu (dựng trạng thái khóa, kh] POST /api/login → 403 (3 ms)<br>[4 email VIẾT HOA của tài khoản đang khóa] POST /api/login → 401 (3 ms)<br>[5 email có khoảng trắng hai đầu] POST /api/login → 401 (3 ms) | obs: API1-AI-039 1 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-039 2 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-AI-039 3 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau. |
| API1-AI-040 | có | fail | fail | 0.2 s | [1 đúng mật khẩu] POST /api/login → 200 (3 ms)<br>[2 đúng + role:"admin" trong body] POST /api/login → 200 (3 ms) | ✗ API1-AI-040 1 schema LoginResponse<br>✗ API1-AI-040 1 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-040 1 user không có password/reset_token (S-08/S-09)<br>✗ API1-AI-040 2 schema LoginResponse<br>✗ API1-AI-040 2 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-040 2 user không có password/reset_token (S-08/S-09) |
| API1-AI-041 | có | fail | fail | 0.1 s | [đúng + id:1, is_admin:true] POST /api/login → 200 (3 ms) | ✗ API1-AI-041 schema LoginResponse<br>✗ API1-AI-041 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-AI-041 user không có password/reset_token (S-08/S-09) |
| API1-AI-042 | có | pass | pass | 0.2 s | [#1 XSS email 1] POST /api/login → 401 (2 ms)<br>[#2 XSS email 2] POST /api/login → 401 (3 ms) |  |
| API1-AI-043 | không | observed | observed | 0.1 s | [đúng mật khẩu] POST /api/login → 200 (4 ms) | obs: API1-AI-043 status=200 CT=application/json msg=Login successful (có token)<br>obs: API1-AI-043 kiểu shipping_address/phone = string/string |
| API1-EXT-001 | không | observed | observed | 35.5 s | [1 sai mật khẩu] POST /api/login → 401 (5 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu] POST /api/login → 403 (5 ms)<br>[4 sai mật khẩu] POST /api/login → 403 (8 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (3 ms) | obs: API1-EXT-001 1 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-EXT-001 2 status=401 CT=application/json msg=Invalid email or password<br>obs: API1-EXT-001 3 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau.<br>obs: API1-EXT-001 4 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau.<br>obs: API1-EXT-001 5 status=403 CT=application/json msg=Tài khoản đã bị khóa. Vui lòng thử lại sau. |
| API1-EXT-002 | có | fail | fail | 0.7 s | [1 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[3 password rỗng] POST /api/login → 403 (3 ms)<br>[4 password 123] POST /api/login → 403 (4 ms)<br>[5 JSON hỏng] POST /api/login → 400 (3 ms)<br>[6 đúng mật khẩu] POST /api/login → 403 (4 ms) | ✗ API1-EXT-002 3 status ∈ [400] (nhận 403)<br>✗ API1-EXT-002 4 status ∈ [400] (nhận 403)<br>✗ API1-EXT-002 5 Content-Type JSON<br>✗ API1-EXT-002 5 body là JSON object<br>✗ API1-EXT-002 5 không stack trace / lỗi nội bộ (A1)<br>✗ API1-EXT-002 5 ErrorResponse: error/message là string không rỗng (A2)<br>✗ API1-EXT-002 6 status ∈ [200] (nhận 403) |
| API1-EXT-003 | có | fail | fail | 33.3 s | [1 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[2 sai mật khẩu] POST /api/login → 401 (3 ms)<br>[3 sai mật khẩu] POST /api/login → 403 (4 ms)<br>[4 đúng mật khẩu] POST /api/login → 403 (6 ms)<br>[5 đúng mật khẩu] POST /api/login → 403 (5 ms) | ✗ API1-EXT-003 5 status ∈ [200] (nhận 403) |
| API1-EXT-004 | có | fail | fail | 91.4 s | [La1 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (5 ms)<br>[La2 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (9 ms)<br>[La3 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 403 (3 ms)<br>[Lb1 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (3 ms)<br>[Lb2 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (3 ms)<br>[Lb3 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 403 (3 ms)<br>[Lc1 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (11 ms)<br>[Lc2 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (4 ms)<br>[Lc3 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 403 (4 ms)<br>[Ld1 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (3 ms)<br>[Ld2 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 401 (7 ms)<br>[Ld3 sai mật khẩu (dựng trạng thái khóa, ] POST /api/login → 403 (5 ms)<br>[a đúng mật khẩu] POST /api/login → 403 (8 ms)<br>[b đúng mật khẩu] POST /api/login → 403 (4 ms)<br>[c đúng mật khẩu] POST /api/login → 403 (4 ms)<br>[d đúng mật khẩu] POST /api/login → 403 (5 ms) | ✗ API1-EXT-004 c status ∈ [200] (nhận 403)<br>✗ API1-EXT-004 d status ∈ [200] (nhận 403) |
| API1-EXT-005 | có | fail | fail | 0.1 s | [admin seed đăng nhập đúng (SRS §1)] POST /api/login → 200 (4 ms) | ✗ API1-EXT-005 schema LoginResponse<br>✗ API1-EXT-005 body không chứa mật khẩu đã gửi (G-06)<br>✗ API1-EXT-005 user không có password/reset_token (S-08/S-09) |
| API1-EXT-006 | không | fail | fail | 0.3 s | [1 form-urlencoded] POST /api/login → 500 (4 ms)<br>[2 text/plain chứa JSON] POST /api/login → 500 (6 ms)<br>[3 không Content-Type] POST /api/login → 500 (3 ms) | ✗ API1-EXT-006 1 kiểm cứng: không 5xx (A1)<br>✗ API1-EXT-006 1 kiểm cứng: không stack trace (A1)<br>✗ API1-EXT-006 2 kiểm cứng: không 5xx (A1)<br>✗ API1-EXT-006 2 kiểm cứng: không stack trace (A1)<br>✗ API1-EXT-006 3 kiểm cứng: không 5xx (A1)<br>✗ API1-EXT-006 3 kiểm cứng: không stack trace (A1) |
| API1-EXT-007 | có | pass | pass | 0.2 s | [1 password 10 000 ký tự] POST /api/login → 401 (3 ms)<br>[2 email local-part 300 ký tự] POST /api/login → 401 (3 ms) | obs: API1-EXT-007 1 thời gian phản hồi (<5 s, OWASP API4) = 3ms<br>obs: API1-EXT-007 2 thời gian phản hồi (<5 s, OWASP API4) = 3ms |
| API1-EXT-008 | không | observed | observed | 0.1 s | [đúng mật khẩu] POST /api/login → 200 (4 ms) | obs: API1-EXT-008 status=200 CT=application/json msg=Login successful (có token)<br>obs: API1-EXT-008 claim exp = không có exp (claims: id,role,iat) |
| API2-AI-001 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[chủ đơn hủy đơn pending] PUT /api/orders/11/cancel → 200 (8 ms) |  |
| API2-AI-002 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (10 ms)<br>[chủ đơn hủy đơn confirmed] PUT /api/orders/12/cancel → 200 (9 ms) |  |
| API2-AI-003 | có | fail | fail | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[B1 hủy đơn shipping] PUT /api/orders/13/cancel → 200 (11 ms)<br>[B3 admin đặt delivered (API 3)] PUT /api/admin/orders/13/status → 200 (8 ms) | ✗ API2-AI-003 B1 status ∈ [400,409] (nhận 200)<br>✗ API2-AI-003 B1 RB GET /api/orders/O status = shipping (nhận canceled) |
| API2-AI-004 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[hủy đơn delivered] PUT /api/orders/14/cancel → 400 (3 ms) |  |
| API2-AI-005 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[hủy đơn đã bị admin hủy] PUT /api/orders/15/cancel → 400 (3 ms) |  |
| API2-AI-006 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[B1 hủy lần 1] PUT /api/orders/16/cancel → 200 (7 ms)<br>[B3 hủy lần 2] PUT /api/orders/16/cancel → 400 (4 ms) |  |
| API2-AI-007 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[B1 user hủy] PUT /api/orders/17/cancel → 200 (7 ms)<br>[B3 admin đặt confirmed (API 3)] PUT /api/admin/orders/17/status → 400 (3 ms) |  |
| API2-AI-008 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[B1 user hủy] PUT /api/orders/18/cancel → 200 (11 ms)<br>[B3 admin đặt shipping (API 3)] PUT /api/admin/orders/18/status → 400 (3 ms) |  |
| API2-AI-009 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[B1 U1 hủy đơn của U2] PUT /api/orders/19/cancel → 404 (8 ms)<br>[B3 U2 tự hủy] PUT /api/orders/19/cancel → 200 (6 ms) | obs: API2-AI-009 B1 C-17 status (so với 025) = 404 |
| API2-AI-010 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[U1 hủy đơn confirmed của U2] PUT /api/orders/20/cancel → 404 (4 ms) |  |
| API2-AI-011 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[U1 hủy đơn shipping của U2] PUT /api/orders/21/cancel → 404 (4 ms) |  |
| API2-AI-012 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[B1 không Authorization] PUT /api/orders/22/cancel → 401 (5 ms)<br>[B3 chủ đơn hủy] PUT /api/orders/22/cancel → 200 (9 ms) |  |
| API2-AI-013 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[Authorization thiếu Bearer] PUT /api/orders/23/cancel → 401 (2 ms) |  |
| API2-AI-014 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[Authorization Basic] PUT /api/orders/24/cancel → 403 (3 ms) | ✗ API2-AI-014 status ∈ [401] (nhận 403) |
| API2-AI-015 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[Bearer rỗng] PUT /api/orders/25/cancel → 401 (3 ms) |  |
| API2-AI-016 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[#1 Bearer xyz] PUT /api/orders/26/cancel → 403 (4 ms)<br>[#2 Bearer abc.def.ghi] PUT /api/orders/26/cancel → 403 (3 ms) | ✗ API2-AI-016 #1 status ∈ [401] (nhận 403)<br>✗ API2-AI-016 #2 status ∈ [401] (nhận 403) |
| API2-AI-017 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[token sai chữ ký] PUT /api/orders/27/cancel → 403 (2 ms) | ✗ API2-AI-017 status ∈ [401] (nhận 403) |
| API2-AI-018 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[token giả định danh U2 (giữ chữ ký cũ)] PUT /api/orders/28/cancel → 403 (2 ms) | ✗ API2-AI-018 status ∈ [401] (nhận 403) |
| API2-AI-019 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[token alg none] PUT /api/orders/29/cancel → 403 (3 ms) | ✗ API2-AI-019 status ∈ [401] (nhận 403) |
| API2-AI-020 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[admin hủy đơn của U1 qua API user] PUT /api/orders/30/cancel → 404 (3 ms) | obs: API2-AI-020 status=404 CT=application/json msg=Order not found<br>obs: API2-AI-020 R2 GET đơn O = 200 pending |
| API2-AI-021 | có | pass | pass | 0.1 s | [id = abc] PUT /api/orders/abc/cancel → 404 (3 ms) |  |
| API2-AI-022 | có | pass | pass | 0.1 s | [id = 0] PUT /api/orders/0/cancel → 404 (4 ms) |  |
| API2-AI-023 | có | pass | pass | 0.1 s | [id = -1] PUT /api/orders/-1/cancel → 404 (3 ms) |  |
| API2-AI-024 | có | pass | pass | 0.1 s | [id = 1.5] PUT /api/orders/1.5/cancel → 404 (3 ms) |  |
| API2-AI-025 | có | pass | pass | 0.1 s | [id = max+1] PUT /api/orders/31/cancel → 404 (3 ms) | obs: API2-AI-025 C-17 status (so với 009) = 404 |
| API2-AI-027 | có | pass | pass | 0.0 s | [id = 99999999999999999999] PUT /api/orders/99999999999999999999/cancel → 404 (3 ms) |  |
| API2-AI-028 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[id có số 0 đứng đầu] PUT /api/orders/031/cancel → 200 (6 ms) | obs: API2-AI-028 status=200 CT=application/json msg=Order canceled successfully<br>obs: API2-AI-028 R2 GET đơn O = 200 canceled |
| API2-AI-029 | không | observed | observed | 0.0 s | [id rỗng (//)] PUT /api/orders//cancel → 404 (4 ms) | obs: API2-AI-029 status=404 CT=text/html |
| API2-AI-030 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[id = 1 OR 1=1] PUT /api/orders/1%20OR%201%3D1/cancel → 404 (3 ms) |  |
| API2-AI-031 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[id = {{cO}};--] PUT /api/orders/34%3B--/cancel → 404 (4 ms) |  |
| API2-AI-032 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[id = 0 OR user_id=U2] PUT /api/orders/0%20OR%20user_id%3D4/cancel → 404 (3 ms) |  |
| API2-AI-033 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[body {"status":"delivered"}] PUT /api/orders/36/cancel → 200 (6 ms) |  |
| API2-AI-034 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (11 ms)<br>[body {"total_amount":0}] PUT /api/orders/37/cancel → 200 (7 ms) |  |
| API2-AI-035 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[U1 hủy đơn U2 + body user_id U2] PUT /api/orders/38/cancel → 404 (3 ms) |  |
| API2-AI-036 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[body user_id của U2] PUT /api/orders/39/cancel → 200 (8 ms) | obs: API2-AI-036 status=200 CT=application/json msg=Order canceled successfully<br>obs: API2-AI-036 R2 GET đơn O = 200 canceled<br>obs: API2-AI-036 đơn vẫn trong my-orders của U1 = true |
| API2-AI-037 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[body {"role":"admin"}] PUT /api/orders/40/cancel → 200 (7 ms) | obs: API2-AI-037 status=200 CT=application/json msg=Order canceled successfully<br>obs: API2-AI-037 role trước → sau = user → user |
| API2-AI-038 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[body {}] PUT /api/orders/41/cancel → 200 (7 ms) |  |
| API2-AI-039 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[JSON hỏng] PUT /api/orders/42/cancel → 400 (3 ms) | ✗ API2-AI-039 Content-Type JSON<br>✗ API2-AI-039 body là JSON object<br>✗ API2-AI-039 không stack trace / lỗi nội bộ (A1)<br>✗ API2-AI-039 ErrorResponse: error/message là string không rỗng (A2) |
| API2-AI-040 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (6 ms)<br>[5 PUT cancel đồng thời → đọc lại] GET /api/orders/43 → 200 (2 ms) | obs: API2-AI-040 mã 5 request song song = 200,400,400,400,400<br>obs: API2-AI-040 số lần 200 = 1<br>obs: API2-AI-040 RB status = canceled |
| API2-AI-041 | không | observed | observed | 0.5 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[#1 POST trên /cancel] POST /api/orders/44/cancel → 404 (2 ms)<br>[#2 DELETE trên /cancel] DELETE /api/orders/44/cancel → 404 (3 ms)<br>[#3 GET trên /cancel] GET /api/orders/44/cancel → 404 (2 ms) | obs: API2-AI-041 #1 status=404 CT=text/html<br>obs: API2-AI-041 #2 status=404 CT=text/html<br>obs: API2-AI-041 #3 status=404 CT=text/html<br>obs: API2-AI-041 #3 R2 GET đơn O = 200 pending |
| API2-AI-042 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (10 ms)<br>[B1 hủy] PUT /api/orders/45/cancel → 200 (7 ms)<br>[B2 GET my-orders] GET /api/orders/my-orders → 200 (4 ms)<br>[B3 GET admin/orders] GET /api/admin/orders → 200 (4 ms) | obs: API2-AI-042 B2 mảng Order hợp lệ = true<br>obs: API2-AI-042 B2 đơn 45 status = canceled<br>obs: API2-AI-042 B3 đơn 45 status = canceled |
| API2-AI-043 | không | observed | observed | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[Content-Type text/plain body abc] PUT /api/orders/46/cancel → 200 (10 ms) | obs: API2-AI-043 status=200 CT=application/json msg=Order canceled successfully<br>obs: API2-AI-043 R2 GET đơn O = 200 canceled |
| API2-EXT-001 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[a U1 hủy đơn delivered của U2] PUT /api/orders/47/cancel → 404 (3 ms)<br>[b U1 hủy đơn canceled của U2] PUT /api/orders/48/cancel → 404 (4 ms) |  |
| API2-EXT-002 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[1 hủy orderA] PUT /api/orders/49/cancel → 200 (7 ms)<br>[4 GET my-orders] GET /api/orders/my-orders → 200 (3 ms) |  |
| API2-EXT-003 | có | fail | fail | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[B1 user hủy] PUT /api/orders/51/cancel → 200 (9 ms)<br>[B3 admin đặt delivered (API 3)] PUT /api/admin/orders/51/status → 200 (8 ms) | ✗ API2-EXT-003 B3 status ∈ [400,409] (nhận 200)<br>✗ API2-EXT-003 B3 RBA admin list: đơn O status = canceled (nhận delivered)<br>✗ API2-EXT-003 B3 RB GET /api/orders/O status = canceled (nhận delivered) |
| API2-EXT-004 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[admin hủy đơn của chính mình] PUT /api/orders/52/cancel → 200 (6 ms) |  |
| API2-EXT-005 | không | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[cancel (U1) ‖ admin shipping đồng thời →] GET /api/admin/orders → 200 (4 ms) | ✗ API2-EXT-005 kiểm cứng: không được cả hai cùng 200 |
| API2-EXT-006 | có | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[Authorization: Token …] PUT /api/orders/54/cancel → 200 (7 ms) | ✗ API2-EXT-006 status ∈ [401] (nhận 200)<br>✗ API2-EXT-006 RB GET /api/orders/O status = pending (nhận canceled) |
| API3-AI-001 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[pending → confirmed] PUT /api/admin/orders/55/status → 200 (7 ms) |  |
| API3-AI-002 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[confirmed → shipping] PUT /api/admin/orders/56/status → 200 (13 ms) |  |
| API3-AI-003 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[shipping → delivered] PUT /api/admin/orders/57/status → 200 (8 ms) |  |
| API3-AI-004 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[pending → canceled] PUT /api/admin/orders/58/status → 200 (8 ms) |  |
| API3-AI-005 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[confirmed → canceled] PUT /api/admin/orders/59/status → 200 (7 ms) |  |
| API3-AI-006 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[pending → pending] PUT /api/admin/orders/60/status → 400 (9 ms) |  |
| API3-AI-007 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[pending → shipping] PUT /api/admin/orders/61/status → 400 (4 ms) |  |
| API3-AI-008 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[pending → delivered] PUT /api/admin/orders/62/status → 400 (4 ms) |  |
| API3-AI-009 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[confirmed → pending] PUT /api/admin/orders/63/status → 400 (4 ms) |  |
| API3-AI-010 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[confirmed → confirmed] PUT /api/admin/orders/64/status → 400 (4 ms) |  |
| API3-AI-011 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[confirmed → delivered] PUT /api/admin/orders/65/status → 400 (3 ms) |  |
| API3-AI-012 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[shipping → pending] PUT /api/admin/orders/66/status → 400 (4 ms) |  |
| API3-AI-013 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[shipping → confirmed] PUT /api/admin/orders/67/status → 400 (3 ms) |  |
| API3-AI-014 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[shipping → shipping] PUT /api/admin/orders/68/status → 400 (3 ms) |  |
| API3-AI-015 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[shipping → canceled] PUT /api/admin/orders/69/status → 400 (4 ms) |  |
| API3-AI-016 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (11 ms)<br>[delivered → pending] PUT /api/admin/orders/70/status → 400 (4 ms) |  |
| API3-AI-017 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[delivered → confirmed] PUT /api/admin/orders/71/status → 400 (3 ms) |  |
| API3-AI-018 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[delivered → shipping] PUT /api/admin/orders/72/status → 400 (2 ms) |  |
| API3-AI-019 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[delivered → delivered] PUT /api/admin/orders/73/status → 400 (5 ms) |  |
| API3-AI-020 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[delivered → canceled] PUT /api/admin/orders/74/status → 400 (3 ms) |  |
| API3-AI-021 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[canceled → pending] PUT /api/admin/orders/75/status → 400 (3 ms) |  |
| API3-AI-022 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[canceled → confirmed] PUT /api/admin/orders/76/status → 400 (4 ms) |  |
| API3-AI-023 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[canceled → shipping] PUT /api/admin/orders/77/status → 400 (3 ms) |  |
| API3-AI-024 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[canceled → delivered] PUT /api/admin/orders/78/status → 200 (8 ms) | ✗ API3-AI-024 status ∈ [400,409] (nhận 200)<br>✗ API3-AI-024 RB R1 admin list: đơn O status = canceled (nhận delivered)<br>✗ API3-AI-024 RB R2 GET /api/orders/O status = canceled (nhận delivered) |
| API3-AI-025 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[canceled → canceled] PUT /api/admin/orders/79/status → 400 (5 ms) |  |
| API3-AI-026 | có | pass | pass | 0.6 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[1 PUT confirmed] PUT /api/admin/orders/80/status → 200 (7 ms)<br>[2 PUT shipping] PUT /api/admin/orders/80/status → 200 (7 ms)<br>[3 PUT delivered] PUT /api/admin/orders/80/status → 200 (7 ms) |  |
| API3-AI-027 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[1 PUT confirmed] PUT /api/admin/orders/81/status → 200 (12 ms)<br>[2 PUT canceled] PUT /api/admin/orders/81/status → 200 (8 ms) |  |
| API3-AI-028 | có | pass | pass | 0.7 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[1 PUT confirmed] PUT /api/admin/orders/82/status → 200 (7 ms)<br>[2 PUT shipping] PUT /api/admin/orders/82/status → 200 (8 ms)<br>[3 PUT canceled (shipping → canceled)] PUT /api/admin/orders/82/status → 400 (4 ms)<br>[4 PUT delivered] PUT /api/admin/orders/82/status → 200 (7 ms) |  |
| API3-AI-029 | có | pass | pass | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[1 PUT shipping (nhảy cóc)] PUT /api/admin/orders/83/status → 400 (3 ms)<br>[2 PUT confirmed] PUT /api/admin/orders/83/status → 200 (7 ms) |  |
| API3-AI-030 | có | pass | pass | 0.6 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (9 ms)<br>[1 PUT confirmed] PUT /api/admin/orders/84/status → 200 (7 ms)<br>[2 PUT pending (lùi)] PUT /api/admin/orders/84/status → 400 (4 ms)<br>[3 PUT shipping] PUT /api/admin/orders/84/status → 200 (7 ms) |  |
| API3-AI-031 | có | pass | pass | 0.1 s | [id không tồn tại (max+100000)] PUT /api/admin/orders/100084/status → 404 (3 ms) |  |
| API3-AI-032 | có | pass | pass | 0.1 s | [id = 0] PUT /api/admin/orders/0/status → 404 (9 ms) |  |
| API3-AI-033 | có | pass | pass | 0.1 s | [id = -1] PUT /api/admin/orders/-1/status → 404 (3 ms) |  |
| API3-AI-034 | có | pass | pass | 0.1 s | [id = 1.5] PUT /api/admin/orders/1.5/status → 404 (3 ms) |  |
| API3-AI-035 | có | pass | pass | 0.1 s | [id = abc] PUT /api/admin/orders/abc/status → 404 (4 ms) |  |
| API3-AI-036 | có | pass | pass | 0.1 s | [id = 99999999999999999999] PUT /api/admin/orders/99999999999999999999/status → 404 (3 ms) |  |
| API3-AI-037 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[status ngoài miền "completed"] PUT /api/admin/orders/85/status → 400 (4 ms) |  |
| API3-AI-038 | có | pass | pass | 0.5 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[1 status Confirmed] PUT /api/admin/orders/86/status → 400 (3 ms)<br>[2 status CONFIRMED] PUT /api/admin/orders/86/status → 400 (3 ms) |  |
| API3-AI-039 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[status rỗng] PUT /api/admin/orders/87/status → 400 (4 ms) |  |
| API3-AI-040 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[status khoảng trắng] PUT /api/admin/orders/88/status → 400 (3 ms) |  |
| API3-AI-041 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[status " confirmed "] PUT /api/admin/orders/89/status → 400 (3 ms) |  |
| API3-AI-042 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[body {}] PUT /api/admin/orders/90/status → 400 (3 ms) |  |
| API3-AI-043 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[status = 1] PUT /api/admin/orders/91/status → 400 (4 ms) |  |
| API3-AI-044 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[status = true] PUT /api/admin/orders/92/status → 400 (4 ms) |  |
| API3-AI-045 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[status = null] PUT /api/admin/orders/93/status → 400 (4 ms) |  |
| API3-AI-046 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[status = ["confirmed"]] PUT /api/admin/orders/94/status → 400 (3 ms) |  |
| API3-AI-047 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[status = {"value":"confirmed"}] PUT /api/admin/orders/95/status → 400 (4 ms) |  |
| API3-AI-048 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[không body (Content-Type JSON)] PUT /api/admin/orders/96/status → 400 (4 ms) |  |
| API3-AI-049 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[JSON hỏng] PUT /api/admin/orders/97/status → 400 (11 ms) | ✗ API3-AI-049 Content-Type JSON<br>✗ API3-AI-049 body là JSON object<br>✗ API3-AI-049 không stack trace / lỗi nội bộ (A1)<br>✗ API3-AI-049 ErrorResponse: error/message là string không rỗng (A2) |
| API3-AI-050 | có | fail | fail | 0.4 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[1 body "confirmed"] PUT /api/admin/orders/98/status → 400 (3 ms)<br>[2 body ["confirmed"]] PUT /api/admin/orders/98/status → 400 (4 ms) | ✗ API3-AI-050 1 Content-Type JSON<br>✗ API3-AI-050 1 body là JSON object<br>✗ API3-AI-050 1 không stack trace / lỗi nội bộ (A1)<br>✗ API3-AI-050 1 ErrorResponse: error/message là string không rỗng (A2) |
| API3-AI-051 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[không Authorization] PUT /api/admin/orders/99/status → 401 (2 ms) |  |
| API3-AI-052 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[Bearer rỗng] PUT /api/admin/orders/100/status → 401 (3 ms) |  |
| API3-AI-053 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (9 ms)<br>[Bearer abc.def.ghi] PUT /api/admin/orders/101/status → 403 (3 ms) | ✗ API3-AI-053 status ∈ [401] (nhận 403) |
| API3-AI-054 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[token admin sai chữ ký] PUT /api/admin/orders/102/status → 403 (4 ms) | ✗ API3-AI-054 status ∈ [401] (nhận 403) |
| API3-AI-055 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[token user sửa role=admin (giữ chữ ký)] PUT /api/admin/orders/103/status → 403 (8 ms) | ✗ API3-AI-055 status ∈ [401] (nhận 403) |
| API3-AI-056 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[token user (role user)] PUT /api/admin/orders/104/status → 200 (7 ms) | ✗ API3-AI-056 status ∈ [403] (nhận 200)<br>✗ API3-AI-056 RB R1 admin list: đơn O status = pending (nhận confirmed)<br>✗ API3-AI-056 RB R2 GET /api/orders/O status = pending (nhận confirmed) |
| API3-AI-057 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[token user hủy đơn shipping qua API admi] PUT /api/admin/orders/105/status → 400 (3 ms) | ✗ API3-AI-057 status ∈ [403] (nhận 400) |
| API3-AI-058 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[token U1 đổi đơn của U2] PUT /api/admin/orders/106/status → 200 (6 ms) | ✗ API3-AI-058 status ∈ [403] (nhận 200)<br>✗ API3-AI-058 RB R1 admin list: đơn O status = pending (nhận canceled)<br>✗ API3-AI-058 RB R2 GET /api/orders/O status = pending (nhận canceled) |
| API3-AI-059 | có | pass | pass | 0.5 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[#1 path SQLi 1] PUT /api/admin/orders/1%20OR%201%3D1/status → 404 (3 ms)<br>[#3 path SQLi 3] PUT /api/admin/orders/1%3B%20DROP%20TABLE%20orders/status → 404 (3 ms) |  |
| API3-AI-060 | có | pass | pass | 0.5 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[#1 status payload 1] PUT /api/admin/orders/109/status → 400 (3 ms)<br>[#2 status payload 2] PUT /api/admin/orders/109/status → 400 (4 ms)<br>[#3 status payload 3] PUT /api/admin/orders/109/status → 400 (3 ms) |  |
| API3-AI-061 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (8 ms)<br>[confirmed + user_id/total_amount/id thừa] PUT /api/admin/orders/110/status → 200 (7 ms) |  |
| API3-AI-062 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (3 ms)<br>[Authorization thiếu Bearer] PUT /api/admin/orders/111/status → 401 (3 ms) |  |
| API3-AI-063 | không | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[Content-Type text/plain] PUT /api/admin/orders/112/status → 500 (10 ms) | ✗ API3-AI-063 kiểm cứng: không 5xx (A1)<br>✗ API3-AI-063 kiểm cứng: không stack trace (A1) |
| API3-AI-064 | không | fail | fail | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[không Content-Type] PUT /api/admin/orders/113/status → 500 (3 ms) | ✗ API3-AI-064 kiểm cứng: không 5xx (A1)<br>✗ API3-AI-064 kiểm cứng: không stack trace (A1) |
| API3-AI-065 | có | fail | fail | 0.2 s | [token user + id không tồn tại] PUT /api/admin/orders/100113/status → 404 (4 ms) | ✗ API3-AI-065 status ∈ [403] (nhận 404) |
| API3-AI-066 | có | pass | pass | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[Content-Type có charset] PUT /api/admin/orders/114/status → 200 (8 ms) |  |
| API3-AI-067 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[GET /api/admin/orders] GET /api/admin/orders → 200 (4 ms) |  |
| API3-AI-068 | có | pass | pass | 0.2 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[GET /api/orders/{id} bằng chủ đơn] GET /api/orders/116 → 200 (3 ms) |  |
| API3-AI-069 | không | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[status 1 MB] PUT /api/admin/orders/117/status → 413 (6 ms) | ✗ API3-AI-069 kiểm cứng: không stack trace (A1) |
| API3-AI-070 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[token alg none (role admin)] PUT /api/admin/orders/118/status → 403 (3 ms) | ✗ API3-AI-070 status ∈ [401] (nhận 403) |
| API3-EXT-001 | có | fail | fail | 0.7 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (4 ms)<br>[a canceled (từng confirmed) → delivered] PUT /api/admin/orders/119/status → 200 (13 ms)<br>[b canceled (từng confirmed) → shipping] PUT /api/admin/orders/120/status → 400 (3 ms) | ✗ API3-EXT-001 a status ∈ [400,409] (nhận 200)<br>✗ API3-EXT-001 a RB R1 admin list: đơn A status = canceled (nhận delivered)<br>✗ API3-EXT-001 a RB R2 GET /api/orders/A status = canceled (nhận delivered) |
| API3-EXT-002 | có | fail | fail | 0.6 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[B2 token user đặt delivered] PUT /api/admin/orders/121/status → 200 (6 ms)<br>[B4 token admin đặt delivered] PUT /api/admin/orders/121/status → 400 (4 ms) | ✗ API3-EXT-002 B2 status ∈ [403] (nhận 200)<br>✗ API3-EXT-002 B2 RB R1 admin list: đơn O status = shipping (nhận delivered)<br>✗ API3-EXT-002 B2 RB R2 GET /api/orders/O status = shipping (nhận delivered)<br>✗ API3-EXT-002 B4 status ∈ [200] (nhận 400) |
| API3-EXT-003 | có | fail | fail | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[token user hủy đơn của chính mình qua AP] PUT /api/admin/orders/122/status → 200 (7 ms) | ✗ API3-EXT-003 status ∈ [403] (nhận 200)<br>✗ API3-EXT-003 RB R1 admin list: đơn O status = pending (nhận canceled)<br>✗ API3-EXT-003 RB R2 GET /api/orders/O status = pending (nhận canceled) |
| API3-EXT-004 | có | pass | pass | 0.5 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[canceled + id của đơn B trong body] PUT /api/admin/orders/123/status → 200 (6 ms) |  |
| API3-EXT-005 | không | observed | observed | 0.3 s | [F fixture + pre-check (GET /api/admin/or] GET /api/admin/orders → 200 (5 ms)<br>[shipping ‖ canceled đồng thời → đọc lại] GET /api/admin/orders → 200 (4 ms) | obs: API3-EXT-005 (a) shipping / (b) canceled / trạng thái cuối = 200 / 400 / shipping |

## 9. Ghi chú triage

- **Test error**: 0 case Fail do test (không assertion "lỗi script test"; không case nào phải đổi expected). Lỗi phía công cụ đã sửa trước run chính thức (không đổi expected): (1) parser mã tách sai ở dấu `;` trong payload SQLi của cột steps (API1-AI-030) — chỉ tách `;` ở cột expected_status; (2) CLI log PowerShell ghi UTF-16 → chuyển UTF-8; (3) JSON reporter Newman lặp execution và ghi đè request/response bước chính bằng request phụ `pm.sendRequest` cuối → dedupe theo execution+response id, request/response bước chính đọc từ dòng `[X-Student-Id-SENT] … MAIN` trong CLI log; (4) bỏ override mã thừa ở API2-EXT-002.
- **Lệch so với mô tả case (do cách hiện thực, cần SV duyệt)**: pre-check fixture API 2 dùng `GET /api/admin/orders` (RBA) thay cho RB bằng token chủ đơn; U2 = user B email `hw06b.<runId>@hw06.test` (case ghi `api2.u2.{{run}}@domain.com`); API3-AI-059 dựng 2 đơn pending trước SNAP; API2-AI-040/EXT-005, API3-EXT-005 "đồng thời" = `Promise.all` của `pm.sendRequest` (không đảm bảo trùng thời điểm tuyệt đối).
- **Quyết định của chat A (2026-12-08, P06)** — trước đây ghi "cần SV/chat A quyết": (a) C11 (lost update) giữ API2-EXT-005 là case quan sát (`gate: false`, không vào CI) nhưng vẫn là bug candidate BC-11 kèm repro `evidence/p05/bug-repro-20261208.json` (4/5 lần cả hai 200, trạng thái cuối `shipping` sau khi user nhận "canceled"); (b) API3-EXT-002 B4 (hệ quả của B2, đơn đã `delivered`) giữ chung C10; (c) API1-AI-013 #3 (nhận 403 vì 2 request sai kiểu trước đó bị tính là lần sai, C02+C03) giữ expected 400 theo A15; (d) JSON report run chính lưu `.json.gz` (bản thô 122 MB) — chấp nhận.

## 10. Data-driven

### api1-email-format — 5 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API1-AI-004 1 [DD 1] | pass |  |
| API1-AI-004 2 [DD 2] | pass |  |
| API1-AI-004 3 [DD 3] | pass |  |
| API1-AI-004 4 [DD 4] | pass |  |
| API1-AI-004 5 [DD 5] | pass |  |

### api1-types — 12 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API1-AI-008 #1 [DD 1] | fail | status ∈ [400] (nhận 401) |
| API1-AI-008 #2 [DD 2] | fail | status ∈ [400] (nhận 401) |
| API1-AI-008 #3 [DD 3] | fail | status ∈ [400] (nhận 401) |
| API1-AI-008 #4 [DD 4] | fail | status ∈ [400] (nhận 401) |
| API1-AI-008 #5 [DD 5] | fail | status ∈ [400] (nhận 401) |
| API1-AI-013 #1 [DD 6] | fail | status ∈ [400] (nhận 401) |
| API1-AI-013 #2 [DD 7] | fail | status ∈ [400] (nhận 401) |
| API1-AI-013 #3 [DD 8] | fail | status ∈ [400] (nhận 401) |
| API1-AI-017 #1 [DD 9] | fail | status ∈ [400] (nhận 401) |
| API1-AI-017 #2 [DD 10] | fail | Content-Type JSON<br>body là JSON object<br>không stack trace / lỗi nội bộ (A1)<br>ErrorResponse: error/message là string không rỗng (A2) |
| API1-AI-017 #3 [DD 11] | fail | Content-Type JSON<br>body là JSON object<br>không stack trace / lỗi nội bộ (A1)<br>ErrorResponse: error/message là string không rỗng (A2) |
| API1-AI-017 #4 [DD 12] | fail | Content-Type JSON<br>body là JSON object<br>không stack trace / lỗi nội bộ (A1)<br>ErrorResponse: error/message là string không rỗng (A2) |

### api1-wrong-password — 7 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API1-AI-010 #1 [DD 1] | pass |  |
| API1-AI-010 #2 [DD 2] | pass |  |
| API1-AI-010 #3 [DD 3] | pass |  |
| API1-AI-010 #4 [DD 4] | pass |  |
| API1-AI-029 #1 [DD 5] | pass |  |
| API1-AI-029 #2 [DD 6] | pass |  |
| API1-AI-029 #3 [DD 7] | pass |  |

### api1-sqli-email — 4 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API1-AI-026 #1 [DD 1] | pass |  |
| API1-AI-026 #2 [DD 2] | pass |  |
| API1-AI-026 #3 [DD 3] | pass |  |
| API1-AI-026 #4 [DD 4] | pass |  |

### api2-bad-id — 5 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API2-AI-021 [DD 1] | pass |  |
| API2-AI-022 [DD 2] | pass |  |
| API2-AI-023 [DD 3] | pass |  |
| API2-AI-024 [DD 4] | pass |  |
| API2-AI-027 [DD 5] | pass |  |

### api3-bad-id — 8 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API3-AI-032 [DD 1] | pass |  |
| API3-AI-033 [DD 2] | pass |  |
| API3-AI-034 [DD 3] | pass |  |
| API3-AI-035 [DD 4] | pass |  |
| API3-AI-036 [DD 5] | pass |  |
| API3-AI-059 #1 [DD 6] | pass |  |
| API3-AI-059 #2 [DD 7] | pass |  |
| API3-AI-059 #3 [DD 8] | pass |  |

### api3-status-domain — 14 iteration

| Dòng | Kết quả | Fail |
|---|---|---|
| API3-AI-037 [DD 1] | pass |  |
| API3-AI-038 1 [DD 2] | pass |  |
| API3-AI-038 2 [DD 3] | pass |  |
| API3-AI-039 [DD 4] | pass |  |
| API3-AI-040 [DD 5] | pass |  |
| API3-AI-041 [DD 6] | pass |  |
| API3-AI-043 [DD 7] | pass |  |
| API3-AI-044 [DD 8] | pass |  |
| API3-AI-045 [DD 9] | pass |  |
| API3-AI-046 [DD 10] | pass |  |
| API3-AI-047 [DD 11] | pass |  |
| API3-AI-060 #1 [DD 12] | pass |  |
| API3-AI-060 #2 [DD 13] | pass |  |
| API3-AI-060 #3 [DD 14] | pass |  |

