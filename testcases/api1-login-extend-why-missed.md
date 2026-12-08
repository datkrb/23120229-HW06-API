# API 1 — Case mở rộng và vì sao AI bỏ sót (nháp)

Nháp do AI viết (chat B, P03). **SV đọc rồi viết lại phần "vì sao AI bỏ sót" theo lời mình** (`review/p03-student-checklist.md` (c)).

| Mục | Nội dung |
|---|---|
| Nguồn khoảng trống | `ai-draft/api1-login/coverage-check.md` §2–§7 |
| Expected | Theo SRS/spec/A# |
| Tham khảo | Rủi ro thật trong `evidence/setup/api-contract.md`. Chỉ dùng để chọn case, **không** dùng làm expected |

Có **8 case**:

| Loại | Số case | Case |
|---|---|---|
| Gate | 5 | 002, 003, 004, 005, 007 |
| Quan sát | 3 | 001, 006, 008 |

| ID | Kỹ thuật | Gate | Nguồn oracle | Vì sao AI bỏ sót (nháp) |
|---|---|---|---|---|
| API1-EXT-001 | State | quan sát | FR-02 ("sai từ 3 lần trở lên liên tiếp" — có thể hiểu bộ đếm không reset khi hết khóa); A14, A15 không nói về hết khóa → không có oracle | Bước 2 subagent đã nêu T11 nhưng xếp "chưa có oracle"; prompt bước 5 do chat B viết yêu cầu "case không có oracle thì không đưa vào bảng" nên T11 bị loại thay vì thành case quan sát. Ngoài ra AI coi đây là ẩn số, không nhận ra câu "từ 3 lần trở lên" trong FR-02 có thể đọc thành khóa lại ngay |
| API1-EXT-002 | State+EP | gate | A1 (rỗng/sai kiểu/JSON hỏng → 400); A15 (request bị từ chối do validation không tính vào bộ đếm); FR-02 | Bước 2 subagent ghi T13 là "suy rộng A15" và không thiết kế đường kiểm; các case 400 ở bước 5 (005, 011, 013, 014) chỉ có 1 request nên không quan sát được tác dụng phụ lên bộ đếm. AI tách rời partition và state, không ghép "lớp không hợp lệ" với "trạng thái bộ đếm" |
| API1-EXT-003 | State+BVA | gate | FR-02 ("tạm khóa 30 giây"); A14 (khung 30 s tính từ lần sai thứ 3; "mọi lần thử trong 30 s sau đó → mã khóa"); A15 | Bước 2 subagent đặt T17 là "chưa có oracle" (SP-11) nên bị loại theo quy tắc bước 5. AI không đọc kỹ A14: khung 30 s neo vào lần sai thứ 3, và lần thử ở bước 4 dùng mật khẩu đúng (không phải lần sai) nên không có lý do gia hạn |
| API1-EXT-004 | State+BVA | gate | FR-02 ("tạm khóa 30 giây"); A14; bước 2 §4 (sai số ±2 s) | AI cố ý chỉ giữ 2 mốc +27/+33 để tránh flaky và ràng sai số ±2 s; không có thông tin rủi ro thật (cô lập không cho đọc probe) nên không nghĩ tới khả năng khóa dài hơn 30 s nhiều lần, và không thiết kế phép đo độ dài khóa bằng nhiều tài khoản song song |
| API1-EXT-005 | EP+Security | gate | SRS §1 (tài khoản mặc định Admin); OpenAPI `UserPublic.role` enum; SEC-03 (API admin kiểm `role = admin` trong token → token admin phải mang role admin); SEC-01, SEC-07; A6 | Giới hạn đầu vào cô lập do chat B đặt: prompt chỉ cho subagent dùng FR-02 và bảng SEC trong SRS, nên nó không thấy tài khoản admin mặc định ở SRS §1 và tự loại lớp E-V2 vì "không có fixture" |
| API1-EXT-006 | EP | quan sát | OpenAPI requestBody content `application/json`; A1 (chỉ phần không stack trace); không có oracle về mã | OpenAPI không khai 415 và A# không nói về media type nên AI xếp "chưa có oracle" (B-I5, SC-09b/c); quy tắc bước 5 của chat B buộc loại khỏi bảng thay vì giữ làm quan sát |
| API1-EXT-007 | BVA+Security | gate | FR-02 (mật khẩu dài vẫn chỉ là mật khẩu sai → 401); OpenAPI không có maxLength cho password; A7 (email vượt giới hạn RFC 5321 = sai định dạng → 401, chấp nhận 400); A1 | Không có `maxLength` trong OpenAPI nên AI kết luận "chưa có oracle" cho P-B2/E-B3 và loại khỏi bảng. AI không nhận ra mật khẩu dài vẫn thuộc lớp "sai mật khẩu" (oracle FR-02) và email quá dài thuộc lớp "sai định dạng" (A7) |
| API1-EXT-008 | Security | quan sát | SRS im lặng về thời hạn token; A13 (không làm case token hết hạn); slide API tr.17 (expired → 401) — chỉ tham khảo → quan sát | A13 đã chấp nhận "không thiết kế case token hết hạn", AI làm theo và đẩy 07f (`exp`) xuống "chỉ ghi chú". Không có oracle bắt buộc, nhưng rủi ro vẫn cần ghi lại để báo cáo |

## Nguyên nhân chung

1. **Do cách chat B viết prompt:**
   - Prompt bước 5 yêu cầu "case không có oracle thì không đưa vào bảng". Vì vậy AI loại hẳn các ý tưởng quan sát thay vì giữ chúng với `gate: false` (EXT-001, 006, 008).
   - Điều kiện cô lập chỉ cho AI đọc FR-02 và bảng SEC của SRS. AI không thấy tài khoản admin mặc định nên bỏ case admin (EXT-005).
2. **Do AI tách rời các kỹ thuật:**
   - Partition (bước 1) và state (bước 2) được làm riêng. Các case 400 chỉ có một request nên không kiểm được tác dụng phụ lên bộ đếm (EXT-002).
3. **Do AI đọc oracle quá hẹp:**
   - Thấy thiếu `maxLength` thì kết luận "không có oracle", trong khi lớp đó vẫn có oracle FR-02 và A7 (EXT-007).
   - Không suy ra được A14 neo khung 30 s vào lần sai thứ 3 (EXT-003).
4. **Do ưu tiên tránh flaky và không có dữ liệu rủi ro thật:**
   - AI chỉ giữ hai mốc thời gian.
   - Nó không xét khả năng khóa kéo dài lâu hơn 30 s nhiều lần (EXT-004).
