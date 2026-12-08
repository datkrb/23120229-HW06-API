# P03 — Checklist cho sinh viên (23120229): API 1 `POST /api/login`

**Đây là việc của SV.** AI (chat B) chỉ soạn nháp: nhãn audit, bản sửa, case mở rộng và phần "vì sao AI bỏ sót". SV tự đánh dấu `[x]` và tự ghi quyết định; AI không tick thay.

Tệp cần đọc:
- `audit/api1-login-audit.md` (nhãn nháp + lý do)
- `testcases/api1-login.cases.md` (bản sửa + mở rộng)
- `testcases/api1-login-extend-why-missed.md`
- Bản AI đầu nguyên văn: `ai-draft/api1-login/step5-test-cases.md`

## (a) Duyệt nhãn audit

Tối thiểu phải duyệt các case INVALID/INCOMPLETE và các case quan sát. Các case VALID có thể duyệt theo nhóm ở cuối mục.

| ID | Nhãn nháp AI | Gate | Thay đổi | SV: đồng ý / khác (ghi nhãn + lý do) |
|---|---|---|---|---|
| API1-AI-001 | INVALID | gate | Sửa: `name` "nếu có thì là string"; bỏ `role == "user"` khỏi gate, giữ `role ∈ {user, admin}` (gate) và ghi `role` thực tế làm quan sát | |
| API1-AI-004 | INCOMPLETE | gate | Thêm request tham chiếu (email chưa đăng ký `{{nx}}`) lưu `m0`; với mỗi giá trị nếu 401 thì `msgOf == m0`; bổ sung `test@@domain.com`, `te st@domain.com` | |
| API1-AI-010 | INCOMPLETE | gate | Sửa thành data-driven 4 lần lặp, mỗi lần một tài khoản mới đăng ký, 1 request sai → 401; bỏ các bước đăng nhập đúng; kỹ thuật `EP+BVA` | |
| API1-AI-023 | INCOMPLETE | quan sát | Chuyển thành case quan sát (`gate: false`): ghi status bước 4–5, không tính Pass/Fail; vẫn kiểm cứng: không 200 kèm token ở bước 5 nếu bước 4 là 403L | |
| API1-AI-024 | INVALID | gate | So `msgOf(m1) == msgOf(m2)` và `status1 == status2 == 401` | |
| API1-AI-029 | INCOMPLETE | gate | Sửa thành data-driven 3 payload, mỗi payload một tài khoản mới, 1 request → 401, không token; bỏ bước đăng nhập đúng xen kẽ | |
| API1-AI-036 | INCOMPLETE | gate | Bước 2 expected 200 (chấp nhận 2xx), không 401/403; body chỉ quan sát. Giữ gate (oracle suy ra từ spec §2) | |
| API1-AI-040 | INCOMPLETE | gate | So với chính tài khoản đó: bước 1 đăng nhập sạch lấy `role0` (và role trong JWT), bước 2 gửi thêm `"role":"admin"` → `user.role == role0`, JWT không đổi role. Không cần biết role mặc định | |
| API1-AI-043 | INCOMPLETE | quan sát | Chuyển thành case quan sát (`gate: false`); P05 có thể bỏ qua nếu PUT không chạy | |

- [ ] AC chung: đồng ý sửa E-01 theo A2 (`error` hoặc `message`), 403L = 403/423/429, register lỗi → BLOCKED (`audit/api1-login-audit.md` §2).
- [ ] Đồng ý sửa `openapi.yaml` E1/E2 (`openapi/openapi-audit.md` §E).
- [ ] Đã xem 34 case VALID; ghi case nào không đồng ý: ______
- [ ] Quyết định gate/quan sát cho case oracle suy ra (audit §4: 023, 035, 036, 039, 040, 041, 043): ______

## (b) Duyệt case mở rộng (≥5)

| ID | Kỹ thuật | Gate | SV: giữ / sửa / bỏ |
|---|---|---|---|
| API1-EXT-001 | State | quan sát | |
| API1-EXT-002 | State+EP | gate | |
| API1-EXT-003 | State+BVA | gate | |
| API1-EXT-004 | State+BVA | gate | |
| API1-EXT-005 | EP+Security | gate | |
| API1-EXT-006 | EP | quan sát | |
| API1-EXT-007 | BVA+Security | gate | |
| API1-EXT-008 | Security | quan sát | |

- [ ] Expected của case mở rộng lấy theo SRS/spec/A#, không theo hành vi SUT. SV kiểm lại điểm này.
- [ ] (Tùy) Tự thêm case của chính mình. Đề §6.3 yêu cầu ≥5 case tự thêm; nếu muốn chắc chắn là "tự thêm" thì nên có ít nhất một case do SV nghĩ ra.

## (c) Viết lại "vì sao AI bỏ sót"

- [ ] Đọc `testcases/api1-login-extend-why-missed.md` và viết lại theo lời mình (dùng cho báo cáo §6.3 và AI critique).
- [ ] Lưu ý trung thực: một phần nguyên nhân đến từ cách chat B viết prompt (quy tắc "không có oracle thì không đưa vào bảng"; cô lập chỉ cho đọc FR-02 và bảng SEC). Phần này nên giữ trong critique.

## (d) Mục còn mở từ trước

- [ ] P01 (b): ảnh Postman Console có `X-Student-Id`.
- [ ] P01 (c): quyết định dùng Postman cloud.
- [ ] P01 (d): xác nhận không trùng API trong nhóm.
