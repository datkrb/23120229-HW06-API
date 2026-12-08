# Checklist sinh viên — P05 (thực thi Newman)

Soạn bởi chat thực hiện B (AI) ngày 2026-12-08. Đánh dấu `[x]` khi xong; ghi quyết định vào cột/ô ghi chú. Chat B **không** chụp ảnh, không đăng nhập Postman cloud, không đăng issue thay SV.

## 1. Import collection vào Postman app và chụp Postman Console (đề §11 — bắt buộc)

- [ ] Bật SUT: `powershell -NoProfile -ExecutionPolicy Bypass -File D:\KI7\testing\_tools\HW06\reset_sut.ps1 -Log reset-log.txt` (hoặc `eshop-sut\start.ps1`).
- [ ] Postman → **Import** → chọn `HW06/postman/HW06-23120229.postman_collection.json` và `HW06/postman/local.postman_environment.json`. Chọn environment **HW06 local (localhost:3000)** ở góc phải.
- [ ] Mở **Console** (View → Show Postman Console, hoặc `Ctrl+Alt+C`).
- [ ] Chạy `00 Setup / S01 Init run + products`, rồi một request case, vd `API2 Cancel / API2-AI-001 … / API2-AI-001 F fixture + pre-check` rồi `API2-AI-001 chủ đơn hủy đơn pending`.
- [ ] Trong Console mở request vừa gửi → mục **Request Headers** thấy `X-Student-Id: 23120229`; log `[X-Student-Id] 23120229 | PUT http://localhost:3000/...` và `[X-Student-Id-SENT] 23120229 | MAIN …`.
- [ ] Chụp màn hình (thấy cả header lẫn URL `localhost:3000`) → lưu `HW06/evidence/screenshots/postman-console-x-student-id.png`.
- [ ] (Tùy chọn) Collection Runner trong app với data file `postman/data/api3-status-domain.json` + folder `DD api3-status-domain` để có ảnh data-driven.

Ghi chú: collection lớn (~1.1 MB, 436 request); case lockout trong `API1 Login` chờ tới 90 s — không cần chạy cả folder trong app.

## 2. Duyệt Fail được phân loại "SUT bug" (`results/execution-summary.md` §6, `bugs/bug-candidates.md`)

| Nhóm | Nội dung | Case | Đồng ý là bug? | Mức (đề xuất → SV chốt) |
|---|---|---|---|---|
| BC-01 | Login lộ password plaintext + reset_token | 11 case API1 | [ ] | Critical → |
| BC-02 | Khóa sau 2 lần sai, ~180 s (có thể trùng HW05 #44) | 8 case API1 | [ ] | Major → |
| BC-03 | Thiếu/sai kiểu → 401 thay 400 | 12 case API1 + DD | [ ] | Minor → |
| BC-04 | Body hỏng/quá lớn → HTML + stack | 7 case (3 API) | [ ] | Major → |
| BC-05 | Không body JSON → 500 | 4 case | [ ] | Major → |
| BC-06 | Token sai → 403 thay 401 (A3) | 9 case | [ ] | Minor → |
| BC-07 | Chấp nhận scheme `Token` | API2-EXT-006 | [ ] | Minor → |
| BC-08 | User hủy đơn shipping | API2-AI-003 | [ ] | Major → |
| BC-09 | canceled → delivered | 3 case | [ ] | Major → |
| BC-10 | Token user dùng API admin | 6 case | [ ] | Critical → |
| BC-11 | Cập nhật đồng thời đều 200 (lost update) | API2-EXT-005 (quan sát) | [ ] | Major → |

- [ ] Đọc mỗi bug: repro + expected/actual khớp report HTML (`reports/newman/p05-run1-20261208-1605.html`) và `evidence/p05/bug-repro-20261208.json`.
- [ ] Chọn bug nào đăng GitHub Issue ở P08 (chat A kiểm trùng `datkrb/SUT_Issue`; mỗi issue cần ảnh).

## 3. Mục "cần SV/chat A quyết"

- [x] *(chat A quyết 2026-12-08: giữ quan sát, không vào CI; BC-11 vẫn là bug candidate)* **BC-11 / API2-EXT-005**: case đang là quan sát (gate:false) nhưng repro cho 4/5 lần lost update → có nâng thành case gate (và đưa vào CI) không?
- [x] *(chat A quyết 2026-12-08: giữ chung C10)* **API3-EXT-002 B4** Fail là hệ quả của B2 (token user đã đặt `delivered`) → giữ chung BC-10 (đề xuất) hay tách?
- [x] *(chat A quyết 2026-12-08: giữ expected 400 theo A15)* **API1-AI-013 #3** nhận 403 do 2 request sai kiểu trước đó bị tính là lần sai → giữ expected 400 theo A15 (đề xuất).
- [ ] Cách hiện thực lệch mô tả case (`results/execution-summary.md` §9): pre-check fixture API 2 bằng admin list (RBA) thay vì token chủ đơn; email U2 `hw06b.<runId>@hw06.test`; "đồng thời" = `Promise.all` của `pm.sendRequest` → chấp nhận?
- [x] *(chat A chấp nhận 2026-12-08)* JSON report run chính nộp dạng `.json.gz` (bản thô 122 MB vượt giới hạn GitHub 100 MB và Moodle 20 MB); report HTML 12.8 MB là bản đọc chính → đồng ý?
- [ ] Postman cloud (workspace, monitor, mock server) — dùng hay ghi "không dùng" trong `postman/features.md`.

## 4. Đầu vào P06 (CI)

- [ ] Xem danh sách 102 case gate Pass cả 2 run (`results/execution-summary.md` §7); chat A chọn tập chạy CI và case cố ý Fail cho commit mẫu.
