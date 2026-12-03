# P01 — Checklist cho sinh viên (23120229)

AI (chat B) đã chuẩn bị; các mục dưới **chỉ SV** được quyết định/thực hiện. Đánh dấu `[x]` và ghi ngày khi làm. AI không tick thay.

## (a) Duyệt giả định oracle — `openapi/openapi-audit.md` §B

Với mỗi dòng: chấp nhận phương án đề xuất hoặc ghi phương án khác. Sau khi quyết định, chỉ cần sửa biến `oracle` (generator `_tools/HW06/build_collection.js` → sinh lại collection) và `info.x-oracle-assumptions` trong `openapi/openapi.yaml`.

**Trạng thái: SV chấp nhận cả 15 — 2026-12-03, trả lời trong chat A** (nguyên văn: "Chấp nhận cả 15"; chat A chuyển cho chat B trong prompt P02, B ghi lại vào bảng dưới, không đổi nội dung oracle).

| ID | Đề xuất của AI (tóm tắt) | Quyết định SV (chấp nhận / khác: …) | Ngày |
|---|---|---|---|
| A1 | input sai/thiếu/JSON hỏng → 400; không tồn tại → 404; không stack trace | chấp nhận | 2026-12-03 |
| A2 | body lỗi `{error: string}`, không kiểm nguyên văn câu | chấp nhận | 2026-12-03 |
| A3 | không/sai token → 401; sai role → 403 | chấp nhận | 2026-12-03 |
| A4 | đơn của người khác → 404 (chấp nhận 403) | chấp nhận | 2026-12-03 |
| A5 | id không phải số nguyên dương → 400 (chấp nhận 404) | chấp nhận | 2026-12-03 |
| A6 | `user` login: chỉ cấm `password`, `reset_token` | chấp nhận | 2026-12-03 |
| A7 | login email sai định dạng → 401 (chấp nhận 400) | chấp nhận | 2026-12-03 |
| A8 | shape checkout/order chỉ dùng cho fixture | chấp nhận | 2026-12-03 |
| A9 | chuyển trạng thái sai → 400 (chấp nhận 409) | chấp nhận | 2026-12-03 |
| A10 | admin `shipping → canceled` không hợp lệ | chấp nhận | 2026-12-03 |
| A11 | trạng thái trùng / sai hoa-thường → 400 | chấp nhận | 2026-12-03 |
| A12 | admin dùng endpoint hủy của user: không làm oracle | chấp nhận | 2026-12-03 |
| A13 | không có case token hết hạn thật; token rác → 401 | chấp nhận | 2026-12-03 |
| A14 | sai lần 1–2 → 401; sai lần 3 kích hoạt khóa | chấp nhận | 2026-12-03 |
| A15 | mã khóa 403; đăng nhập đúng reset bộ đếm; thiếu password không tính là sai | chấp nhận | 2026-12-03 |

Ghi chú: lockout thật đo ở `evidence/setup/api-contract.md` §8 (khóa sau 2 lần sai, ≈180 s) — oracle vẫn là FR-02 (3 lần, 30 s).

- [ ] Đã duyệt bảng audit 36 phần tử (`openapi/openapi-audit.md` §A) và đồng ý/ghi sửa verdict.

## (b) Ảnh Postman Console có `X-Student-Id` (đề §11 — AI không chụp thay)

1. [ ] Bật SUT: `powershell -NoProfile -ExecutionPolicy Bypass -File D:\KI7\testing\_tools\HW06\reset_sut.ps1 -Log reset-log.txt` (hoặc `eshop-sut\start.ps1`).
2. [ ] Postman app → **Import** → chọn `HW06/postman/HW06-23120229.postman_collection.json` và `HW06/postman/local.postman_environment.json`.
3. [ ] Chọn environment **HW06 local (localhost:3000)** ở góc phải trên.
4. [ ] Mở collection → folder `00 Setup` → `S01 Init run + products` → **Send**.
5. [ ] Mở **Console** (góc trái dưới, hoặc View → Show Postman Console). Mở dòng request vừa gửi → mục **Request Headers** thấy `X-Student-Id: 23120229`; dòng log `[X-Student-Id] 23120229 | GET http://localhost:3000/api/products`.
6. [ ] Chụp ảnh màn hình (thấy cả script pre-request ở tab Scripts của collection nếu được) → lưu `HW06/evidence/screenshots/postman-console-x-student-id.png`.
7. [ ] (Tùy) Chạy cả folder `00 Setup` bằng Collection Runner để xem 10 đơn fixture.

## (c) Postman cloud

- [ ] Quyết định có dùng Postman cloud không: workspace (chia sẻ collection), **Monitor**, **Mock server** (đề §6 khuyến khích nhiều tính năng). Cần SV tự đăng nhập Postman; AI không đăng nhập thay. Ghi lại lựa chọn: ______
- [ ] Nếu dùng: monitor không gọi được `localhost` từ cloud — cần mock server hoặc chỉ dùng monitor cho mock; ghi giới hạn này trong báo cáo.

## (d) Khác

- [ ] Xác nhận bộ 3 API (login / cancel / admin status) không trùng thành viên nhóm (đề §5).
