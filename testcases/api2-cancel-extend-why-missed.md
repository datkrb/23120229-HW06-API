# API 2 — Case mở rộng và vì sao AI bỏ sót (nháp)

Nháp do AI viết (chat B, P04). **SV đọc rồi viết lại phần "vì sao AI bỏ sót" theo lời mình** (`review/p04-student-checklist.md`).

| Mục | Nội dung |
|---|---|
| Nguồn khoảng trống | `ai-draft/api2-cancel/coverage-check.md` §2–§7 |
| Expected | Theo SRS/spec/A# |
| Tham khảo | Rủi ro thật trong `evidence/setup/api-contract.md` §4, §6. Chỉ dùng để chọn case (EXT-003), **không** dùng làm expected |

Có **6 case**:

| Loại | Số case | Case |
|---|---|---|
| Gate | 5 | 001, 002, 003, 004, 006 |
| Quan sát | 1 | 005 |

| ID | Kỹ thuật | Gate | Nguồn oracle | Vì sao AI bỏ sót (nháp) |
|---|---|---|---|---|
| API2-EXT-001 | Security+State | gate | FR-11; A4 (không điều kiện theo trạng thái); OWASP API1 | Bước 2 AI gộp ba trạng thái không hủy được (`shipping`/`delivered`/`canceled`) vào một ý T9 và chỉ dựng `shipping` thành case quan sát 011. AI coi "thứ tự kiểm sở hữu/trạng thái" là ẩn số, không nhận ra A4 đã quy định không điều kiện; với trạng thái kết thúc, kiểm trạng thái trước sở hữu là đường lộ thông tin dễ xảy ra nhất |
| API2-EXT-002 | State+Security | gate | Spec §4.6 (chuyển **đơn hàng :id** sang `canceled`); FR-10; FR-11 | AI kiểm tác dụng phụ sang đơn của user khác (SQLi snapshot 030, BOLA) nhưng không kiểm đơn khác của **cùng** user — lỗi điều kiện WHERE theo `user_id` thay vì `id` chỉ lộ ra khi user có từ hai đơn. Mọi fixture của AI chỉ tạo một đơn cho mỗi user |
| API2-EXT-003 | State | gate | FR-10 (`canceled` là trạng thái kết thúc); A9; OpenAPI API 3 `canceled: []` | AI chọn bước tiếp theo "kề" trong sơ đồ (S2 → `confirmed`, S3 → `shipping`) làm đại diện cho lớp "rời trạng thái `canceled`", coi mọi đích là tương đương. Chọn ở P04 vì rủi ro thật (đọc `evidence/setup/api-contract.md` 6.10, chỉ để chọn): đích `delivered` (không kề) có thể bị kiểm khác các đích còn lại. Expected vẫn theo FR-10 |
| API2-EXT-004 | EP | gate | Spec §4.6; FR-10 ("User/Admin hủy" khi `pending`); FR-11 (đơn của chính tài khoản). A12 chỉ loại trường hợp admin hủy đơn **người khác** | AI chỉ xét admin như bên thứ ba (A12, case quan sát 020), không tách lớp "chủ đơn có role admin". Ranh giới role của endpoint user là rủi ro hai chiều: endpoint có thể từ chối admin dù là chủ đơn |
| API2-EXT-005 | State+Security | quan sát | FR-10 (theo mọi thứ tự tuần tự, chỉ một trong hai chuyển hợp lệ); thứ tự đồng thời chưa có oracle | AI chỉ xét race cùng tác nhân (040: 5 lần hủy của user) và để "không thiết kế"/quan sát. Không ghép hai tác nhân (user hủy và admin giao hàng) cạnh tranh trên cùng đơn `confirmed` — đây là chỗ máy trạng thái dễ hỏng nhất khi không khóa bản ghi |
| API2-EXT-006 | Security | gate | SEC-02; FR-02 (header `Bearer <token>`); A3 | Bước 1 lớp AU-I2 có ba giá trị (thiếu `Bearer`, `Basic …`, `Token …`) nhưng bước 5 chỉ giữ hai; biến thể "token hợp lệ đặt sau scheme khác" là biến thể dễ bị server chấp nhận nhất nếu chỉ cắt bỏ 7 ký tự đầu |

## Nguyên nhân chung

1. **AI gộp lớp quá rộng khi dựng bảng trạng thái:** coi mọi trạng thái không hủy được (EXT-001) hoặc mọi đích từ `canceled` (EXT-003) là tương đương, nên chỉ dựng một đại diện.
2. **AI chỉ nghĩ tới tác dụng phụ ở "người khác":** kiểm đơn của user khác và toàn hệ thống, bỏ qua đơn khác của cùng user (EXT-002).
3. **AI xếp tác nhân theo vai, không theo quan hệ với đơn:** admin luôn là bên thứ ba (A12), không xét admin là chủ đơn (EXT-004); race chỉ xét một tác nhân (EXT-005).
4. **Rút gọn biến thể từ bước 1 sang bước 5** (EXT-006).
5. **So với API 1:** prompt bước 5 đã cho phép case quan sát nên AI không còn loại ý tưởng chưa có oracle; ngược lại AI lại **thận trọng quá mức** — 3 case có oracle trong A# bị để quan sát (011, 019, 027, đã nâng ở audit).
