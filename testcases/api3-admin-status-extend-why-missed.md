# API 3 — Case mở rộng và vì sao AI bỏ sót (nháp)

Nháp do AI viết (chat B, P04). **SV đọc rồi viết lại phần "vì sao AI bỏ sót" theo lời mình** (`review/p04-student-checklist.md`).

| Mục | Nội dung |
|---|---|
| Nguồn khoảng trống | `ai-draft/api3-admin-status/coverage-check.md` §2–§7 |
| Expected | Theo SRS/spec/A# |
| Tham khảo | Rủi ro thật trong `evidence/setup/api-contract.md` §5, §6. Chỉ dùng để chọn case (EXT-001), **không** dùng làm expected |

Có **5 case**:

| Loại | Số case | Case |
|---|---|---|
| Gate | 4 | 001, 002, 003, 004 |
| Quan sát | 1 | 005 |

| ID | Kỹ thuật | Gate | Nguồn oracle | Vì sao AI bỏ sót (nháp) |
|---|---|---|---|---|
| API3-EXT-001 | State | gate | FR-10 (`canceled` là trạng thái kết thúc); A9; OpenAPI `canceled: []` | AI dựng F-X luôn bằng đường ngắn nhất P→X và coi trạng thái là "không nhớ lịch sử", nên 021–025 chỉ kiểm một lịch sử đơn. Câu hỏi mở bước 2 (F-X bằng T4 hay API 2) cũng cho thấy AI thấy vấn đề nguồn gốc fixture nhưng không biến thành case. Chọn ở P04 vì rủi ro thật (đọc `evidence/setup/api-contract.md` 6.10, chỉ để chọn): implementation có thể kiểm trạng thái kết thúc theo trạng thái trước đó. Expected vẫn theo FR-10 |
| API3-EXT-002 | Security+State | gate | FR-12(2); SEC-03; A3; FR-10 (S→D là cạnh hợp lệ của admin) | AI chỉ thử token user ở cạnh xuất phát `pending` (056) và ở cạnh vốn không hợp lệ (057). Nó coi kiểm role độc lập với trạng thái nên không thử cạnh hợp lệ cho admin ở giữa luồng (`shipping → delivered`), trong khi đây là thao tác có giá trị nghiệp vụ cao nhất mà user có thể muốn tự làm |
| API3-EXT-003 | Security | gate | FR-12(2) (mọi `/api/admin/*` cần role admin); SEC-03; A3 | AI chọn `confirmed` làm đại diện cho lớp "token user" (056). Không tách lớp "chủ đơn làm qua API admin đúng thao tác mà FR-10 cho phép user" — đây là chỗ implementation dễ nới lỏng kiểu "là chủ đơn và đích là `canceled` thì cho qua" |
| API3-EXT-004 | Security+EP | gate | Spec §6.2 (cập nhật đơn `:id` trên path); FR-18; FR-10. Mã 200/400 với trường thừa: OpenAPI không cấm, không quy định | 061 có `id` thừa nhưng dùng id không tồn tại (`999999`), nên không thể phát hiện việc server lấy id từ body thay cho path. AI coi mass assignment là "đổi thuộc tính của chính đơn" (OWASP API3), không nghĩ tới "đổi nhầm đơn khác" |
| API3-EXT-005 | State+Security | quan sát | FR-10 (theo mọi thứ tự tuần tự chỉ một chuyển hợp lệ); thứ tự đồng thời chưa có oracle | Bước 2 và 3 không xét đồng thời; OWASP API6 được coi là "đã phủ bằng 25 cặp". Hai cạnh hợp lệ cùng xuất phát từ `confirmed` (T2, T5) là chỗ duy nhất máy trạng thái có nhánh rẽ, nên race ở đây cho ra trạng thái cuối khác nhau |

## Nguyên nhân chung

1. **Phủ bảng trạng thái đủ nhưng "một lịch sử":** AI làm đủ 25 cặp (điểm mạnh so với yêu cầu), nhưng mỗi trạng thái nguồn chỉ dựng bằng một đường (EXT-001).
2. **Kiểm quyền tách rời trạng thái và nghiệp vụ:** token user chỉ thử ở ít cạnh; không xét cạnh hợp lệ cho admin giữa luồng (EXT-002) hay thao tác user được phép ở API khác (EXT-003).
3. **Mass assignment hiểu hẹp:** chỉ "đổi thuộc tính", không "đổi nhầm đối tượng" (EXT-004).
4. **Không xét đồng thời** ở chỗ máy trạng thái rẽ nhánh (EXT-005).
5. **Thận trọng quá mức với oracle:** 065 và phần `total_amount` của 061 có oracle (A3, FR-08) nhưng bị để quan sát — đã nâng ở audit.
