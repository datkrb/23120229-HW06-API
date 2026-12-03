# P01 — Smoke Newman của khung collection (không phải report nộp)

Ngày 2026-12-03 (Asia/Saigon). Chạy bởi chat B (AI). Report đầy đủ ở `_tools/HW06/work/newman-smoke-p01/` (JWT đã che sau khi chạy); tóm tắt kiểm tra lưu ở đây.

## 1. Run chính (collection chính thức)

- Reset SUT trước: `_tools/HW06/reset_sut.ps1` → `evidence/setup/reset-log-p01-smoke.txt` (5 sản phẩm sau seed).
- Lệnh: `npx newman run postman/HW06-23120229.postman_collection.json -e postman/local.postman_environment.json -r cli,htmlextra,json` (report: `smoke-p01.html`, `smoke-p01.json`, `newman-cli.txt`).
- Kết quả Newman: **41 request, 82 test-script, 66 pre-request script, 110 assertion, 0 failed**, thời gian 5.3 s. Exit code 0.
- `node _tools/HW06/newman_report_check.js` trên JSON report (`newman-smoke-p01-check.json`): 41/41 request có header `X-Student-Id: 23120229` (**100%**), host duy nhất `localhost:3000`, 0 request bị skip.
- Setup: S01 products, S02–S03 register A/B, S04–S06 login A/B/admin, S07↔S08 lặp 10 lần (thêm giỏ → checkout, 10 đơn pending), S09 lặp 14 bước admin status, S10 đọc lại. **Đủ 5 trạng thái × 2 bộ**: `api2_pending`=1, `api2_confirmed`=2, `api2_shipping`=3, `api2_delivered`=4, `api2_canceled`=5, `api3_pending`=6 … `api3_canceled`=10 — tất cả `ok: true`, `fixtureOk = true`.
- Schema helper chạy dương ở S01 (`ProductList`), S02/S03 (`RegisterResponse`), S08 (`CheckoutResponse` ×10), S10 (`AdminOrderList`).

## 2. Ca âm tạm thời (đã bỏ khỏi collection chính thức)

- `node _tools/HW06/build_collection.js --negative-selftest <tmp>` sinh **bản tạm** (`_tools/HW06/work/newman-smoke-p01/negative-selftest.postman_collection.json`) thêm: (a) ở S10 assertion `H.expectSchema('ErrorResponse')` trên danh sách đơn (mảng — phải sai); (b) request `T99` yêu cầu fixture không tồn tại (`api9_missing_fixture`) + `T98` đọc biến `blocked`. Collection chính thức không chứa (grep `NEGATIVE|T99` = 0).
- Kết quả (`newman-negative-selftest-p01-check.json`): 113 assertion, **đúng 1 failed**: `NEGATIVE-SELFTEST — response matches schema ErrorResponse :: expected data to satisfy schema but found following errors: data should be object` → helper schema bắt được ca âm. `T99` **không được gửi** (bị `skipRequest`), console `[BLOCKED] T99 …`; `T98 blocked list records T99` pass → cơ chế Blocked hoạt động. 42/42 request có header.

## Giới hạn

- Không có ảnh console Postman app (SV tự chụp — `review/p01-student-checklist.md`).
- Setup dùng API 3 để dựng trạng thái; ở run này API 3 trả 200 cho mọi cạnh hợp lệ nên không có case blocked thật.
- Setup không kiểm schema `user` của login (để API1 kiểm; bản hiện tại của SUT sẽ fail schema vì lộ `password` — bug candidate C1).
