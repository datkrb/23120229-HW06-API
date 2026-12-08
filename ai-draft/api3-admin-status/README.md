# API 3 `PUT /api/admin/orders/:id/status`: bản AI đầu (P04)

Thư mục này chứa bản test case **do AI sinh lần đầu**. Bản này chưa audit, chưa extend và chưa chạy với SUT. Mỗi tệp bước lưu nguyên văn prompt và output của bước đó.

Audit, bản sửa và extend nằm ở `audit/` và `testcases/`. Không sửa các tệp trong thư mục này.

| Tệp | Nội dung |
|---|---|
| `inputs/assumptions-accepted.md` | Trích `openapi/openapi-audit.md` §B (A1–A15, SV đã chấp nhận), **bỏ cột "Thực tế probe"**. Tạo bằng `_tools/HW06/make_assumptions_extract.py` |
| `step1-partition.md` | Bước 1: mô hình tham số và domain partition (EP/BVA) |
| `step2-state.md` | Bước 2: bảng 5×5 = 25 cặp nguồn → đích, đường 0-switch/1-switch, fixture, BLOCKED |
| `step3-security.md` | Bước 3: ma trận SEC-01…07 và OWASP API Top 10 (2023) |
| `step4-schema.md` | Bước 4: schema và contract của response, kể cả read-back |
| `step5-test-cases.md` | Bước 5: gộp thành **70 case** `API3-AI-001…070` (10 cột). Trong đó có 4 case `[Quan sát]` |
| `api3-ai-draft.json` | Bảng ở bước 5 chuyển sang JSON bằng `_tools/HW06/ai_draft_table_to_json.py`. Nội dung từng ô giữ nguyên |
| `coverage-check.md` | Kiểm độ phủ do chat B làm, kể cả 25 cặp trạng thái. Chỉ liệt kê khoảng trống, không gán nhãn |

## Cách sinh

Bản này do một subagent Claude Code `general-purpose` riêng sinh ra:

- Ngữ cảnh trắng, model `claude-opus-5-5`.
- Chat B điều phối, log `EXEC-P04-001`.
- Subagent này **khác** với subagent của API 1 và API 2.

Quy trình:

- **5 prompt riêng.** Bước 1 tạo subagent bằng Agent tool. Bước 2–5 gửi tiếp cho cùng subagent bằng SendMessage.
- **Thời gian** (Asia/Saigon, 2026-12-08). Chi tiết ở đầu mỗi tệp bước.

  | Bước | Thời gian |
  |---|---|
  | 1 | 12:15:28 → 12:17:33 |
  | 2 | 12:19:04 → 12:20:09 |
  | 3 | 12:20:20 → 12:21:39 |
  | 4 | 12:21:49 → 12:23:03 |
  | 5 | 12:23:54 → 12:26:14 |

- **Trích output.** Output lấy nguyên văn từ transcript bằng `_tools/HW06/subagent_step_extract.py`.
- **Phần đầu tệp và kiểm prompt.** Phần đầu mỗi tệp bước được ghép bằng `_tools/HW06/build_ai_draft_step.py`. Script tự kiểm tra prompt đã gửi có trùng với prompt subagent nhận được không. Riêng SendMessage, harness bọc thêm một dòng đầu và một dòng cuối; tệp bước có ghi chú việc này.
- **Không có step5b.** Bước 5 đạt ngay: 70 case, đủ 10 cột, không trùng ID, không thiếu ID.
- **Chạy song song với API 2.** Subagent này được khởi động khi subagent API 2 đang ở bước 4. Commit `feat(api3)` vẫn đặt sau toàn bộ commit của API 2.

## Thay đổi prompt so với P02 (API 1)

Giống API 2, prompt bước 5 **không** còn bắt loại các ý tưởng chưa có oracle. Mỗi ý tưởng như vậy được xử lý theo một trong hai cách:

- Đưa vào bảng thành case `[Quan sát]`.
- Ghi vào mục "Không đưa vào bảng", kèm lý do.

Ngoài ra, prompt bước 2 yêu cầu bảng **đủ 25 cặp** và quy tắc **BLOCKED** cho fixture.

## Cô lập subagent

Phần này dựa trên transcript, không dựa vào lời tự khai của subagent.

- **Đọc tệp.** Qua 5 lượt, subagent chỉ gọi 5 lệnh `Read`, tất cả ở bước 1:
  - `eshop-sut/api_specification.md`
  - `eshop-sut/README.md`
  - `HW06/openapi/openapi.yaml`
  - `HW06/ai-draft/api3-admin-status/inputs/assumptions-accepted.md`
  - `HW06/docs/slide-notes.md`
- **Công cụ khác.** Bước 2–5 không gọi công cụ nào. Subagent không dùng Bash, Grep hay Glob và không ghi tệp.
- **Tự khai khớp quét.** Mục "Tệp đã đọc ở bước này" mà subagent tự khai ở cả 5 bước khớp với kết quả quét.
- **Không đọc tệp bị cấm:**
  - mã SUT;
  - `evidence/`, kể cả `api-contract.md`;
  - `_tools/`;
  - output probe hoặc Newman;
  - HW05;
  - collection;
  - `openapi-audit.md` bản gốc;
  - tệp của API 1 và API 2.
- **Lưu ý về OpenAPI mà subagent đọc.** Subagent đọc `openapi.yaml` bản 0.3.0, trước khi có commit `docs(openapi)` khai báo 403/409 cho API 2. Chỉnh sửa đó không chạm tới operation của API 3.
