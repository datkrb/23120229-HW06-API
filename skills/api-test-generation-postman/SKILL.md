---
name: api-test-generation-postman
description: Sinh bộ test case API có kiểm soát bằng AI rồi chuyển thành Postman collection chạy Newman/CI. Dùng khi cần thiết kế test cho một REST endpoint từ SRS/spec/OpenAPI (EP/BVA, state transition, security OWASP API, schema/contract), audit bản AI sinh, mở rộng case bị bỏ sót, sinh collection Postman có header bắt buộc, fixture và trạng thái BLOCKED, chạy Newman với report htmlextra/junit/json và dựng GitHub Actions regression.
---

# API test generation → Postman / Newman / CI

Quy trình đã dùng thật cho 3 endpoint EShop (login, user hủy đơn, admin đổi trạng thái đơn): 174 case active → 102 case regression trong CI.
Chi tiết pipeline và bài học: `generator/pseudocode.md` của repo gốc. Tệp tham chiếu trong skill:

- `references/prompt-templates.md` — 5 prompt mẫu (bước 5 là bản đã sửa lỗi).
- `references/audit-checklist.md` — checklist audit V / I / INC và kiểm collection/run.
- `references/case-json.md` — quy ước case JSON 15 trường và cách parse mã mong đợi.

## Khi nào dùng

- Có một (hoặc vài) endpoint cần bộ test có nguồn oracle rõ, phải chứng minh phần nào AI sinh, phần nào người sửa.
- Cần collection Postman sinh tự động từ dữ liệu case (không gõ tay assertion), chạy được bằng Newman và CI.

Không dùng cho: test tải (dùng skill hiệu năng), test GUI, hoặc khi chưa có tài liệu yêu cầu làm oracle.

## Đầu vào cần có

1. SRS/spec (oracle nghiệp vụ). 2. OpenAPI **đã audit** (oracle schema). 3. Danh sách giả định oracle `A#` cho chỗ tài liệu im lặng — **người duyệt trước** khi sinh case. 4. Ghi chú kỹ thuật kiểm thử (tùy chọn).
Không đưa cho AI sinh case: mã nguồn SUT, kết quả probe/Newman, bug đã biết — để tránh "chép" hành vi thật thành expected.

## Quy trình

1. **Cô lập**: tạo subagent ngữ cảnh trắng; prompt bước 1 liệt kê đúng các tệp được đọc và các tệp cấm; mỗi bước kết thúc bằng "Tệp đã đọc ở bước này". Sau đó quét `tool_use` trong transcript để chứng minh — không tin lời tự khai.
2. **5 bước nối tiếp** trong cùng subagent (bước 1 tạo, bước 2–5 gửi tiếp): partition EP/BVA → state transition → security (SEC × OWASP API Top 10) → schema/contract → gộp bảng case 10 cột. Lưu prompt + output **nguyên văn** từng bước.
3. **Chuyển bảng sang JSON** không sửa ô; kiểm ID liên tục, không trùng, đủ cột. Lỗi định dạng → gửi bước 5b.
4. **Audit** từng case (AI đề xuất, người duyệt): VALID / INVALID (oracle sai) / INCOMPLETE (thiếu assertion, fixture, read-back). Audit riêng assertion chung. Ghi nguồn oracle cho mọi kết luận.
5. **Sửa + extend**: `ai-fixed` cho I/INC, `extended` cho case bị bỏ sót (mỗi case ghi "vì sao AI bỏ sót"), `dropped` thay vì xóa. Case chưa có oracle → `gate:false` (quan sát).
6. **Sinh collection** từ case JSON: mã mong đợi parse từ `expected_status`; mỗi case một sub-folder: bước `F` dựng fixture + pre-check (sai → BLOCKED, skip), các bước chính có assertion mã + schema + read-back; header bắt buộc gắn ở pre-request cấp collection; folder `99 Report` liệt kê BLOCKED/NOT-RUN.
7. **Chạy Newman** ít nhất 2 lần, reset SUT trước mỗi lần; reporter `cli,htmlextra,json,junit`; đếm header trên 100% request (kể cả `pm.sendRequest`).
8. **Triage**: mỗi Fail là SUT bug (nhóm theo nguyên nhân → bug candidate có repro) hoặc test error (sửa test, không sửa expected). Oracle không rõ → ghi "cần quyết", người quyết.
9. **CI**: tập regression = case `gate` pass ở mọi run → `ci/ci-cases.txt`; generator sinh collection CI giống hệt folder case của bản đầy đủ; workflow dựng SUT trong runner, chạy Newman, upload report `if: always()`, job đỏ khi có assertion fail. Minh họa: 1 commit xanh, 1 commit thêm đúng 1 case fail vì bug thật, 1 commit khôi phục.

## Quy tắc cứng

- Không đổi expected cho khớp SUT. Không dùng hành vi đo được làm oracle.
- Mỗi case có fixture riêng (dữ liệu hậu tố runId), không phụ thuộc id cố định hay thứ tự case.
- Không gửi sai mật khẩu vào tài khoản seed dùng chung (khóa tài khoản làm hỏng case khác).
- Che token/JWT khi lưu bằng chứng. Không đưa secret vào workflow (chỉ dùng dữ liệu seed công khai).
- Case quan sát vẫn có assertion tối thiểu: không 5xx, không lộ stack trace.

## Bẫy công cụ đã gặp (Newman 6.2.3)

- `pm.sendRequest` không trả promise → tự bọc callback; mọi async IIFE cần `.catch` (unhandled rejection làm Newman dừng).
- JSON reporter lặp/ghi đè execution khi script gọi `pm.sendRequest` → log `MAIN` ở test cấp collection và đọc bước chính từ CLI log.
- JSON report rất lớn (byte array của response) → nén `.json.gz` trước khi commit.
- PowerShell 5.1 `*>` ghi UTF-16 → pipe qua `Out-File -Encoding utf8`.

## Video demo

Video demo dùng skill (tùy chọn theo đề) do **SV** quay; skill này không kèm video.
