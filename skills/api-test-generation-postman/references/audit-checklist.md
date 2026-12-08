# Checklist audit bản AI và kiểm collection/run

## A. Audit từng case (AI đề xuất, người duyệt)

| Kết luận | Khi nào |
|---|---|
| **VALID** | Expected status/body đúng oracle đã nêu; precondition dựng được bằng endpoint trong spec; có read-back khi API đổi trạng thái; một case âm chỉ chứa một lớp không hợp lệ |
| **INVALID** | Oracle sai/không tồn tại; expected suy từ "hành vi thường gặp" hoặc từ implementation; mâu thuẫn giả định A# đã duyệt |
| **INCOMPLETE** | Đúng hướng nhưng thiếu: assertion schema, read-back, fixture riêng, quy tắc BLOCKED, phương án mã thay thế A# cho phép, hoặc trùng ý với case khác mà không thêm điểm mới |

Với mỗi case ghi: kết luận, lý do, nguồn oracle, hành động (giữ / sửa / chuyển quan sát / bỏ), `gate`.

- [ ] Audit riêng **assertion chung** (vd body lỗi: chấp nhận `error` hoặc `message` nếu A# cho phép).
- [ ] Mọi case có nguồn oracle; case không có oracle → `gate:false`.
- [ ] Không có expected lấy từ kết quả probe hay mã SUT.
- [ ] Đủ phủ: mọi lớp bước 1, mọi chuyển bước 2, kịch bản ưu tiên bước 3, assertion contract bước 4 (`coverage-check.md`).
- [ ] Extend: case bị bỏ sót, mỗi case có "vì sao AI bỏ sót".
- [ ] Không xóa case: dùng `status: dropped` + lý do.

## B. Kiểm collection sinh ra

- [ ] Số case active trong collection = số case `status: active` trong case JSON (generator báo lỗi nếu lệch).
- [ ] Mã mong đợi parse từ `expected_status`; bảng `case-map.md` để đối chiếu; override có ghi lý do.
- [ ] Header bắt buộc gắn ở pre-request cấp collection; test cấp collection kiểm header đã gửi.
- [ ] Mỗi case có bước `F` (fixture + pre-check → BLOCKED) nếu cần trạng thái nguồn.
- [ ] Self-test âm: một assertion schema cố ý sai phải Fail; một request thiếu fixture phải thành BLOCKED.

## C. Kiểm run

- [ ] Reset SUT trước mỗi run chính thức; ≥ 2 run; so sánh kết quả từng case giữa các run.
- [ ] 100% request có header (đếm log SENT = `run.stats.requests.total`).
- [ ] 0 BLOCKED ngoài dự kiến; 0 lỗi script.
- [ ] Mỗi Fail được phân loại (SUT bug + nguyên nhân / test error); không sửa expected theo SUT.
- [ ] Tập CI = case gate pass mọi run; chạy local mô phỏng CI: tập CI 0 fail, thêm 1 case fail vì bug thật → đúng 1 fail.
