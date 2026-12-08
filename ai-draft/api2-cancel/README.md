# API 2 `PUT /api/orders/:id/cancel`: bản AI đầu (P04)

Thư mục này chứa bản test case **do AI sinh lần đầu**: chưa audit, chưa extend, chưa chạy với SUT. Mỗi tệp bước lưu nguyên văn prompt và output. Audit, bản sửa và extend làm ở các tệp khác (`audit/`, `testcases/`); không sửa các tệp ở đây.

| Tệp | Nội dung |
|---|---|
| `inputs/assumptions-accepted.md` | Bản trích `openapi/openapi-audit.md` §B (A1–A15 SV đã chấp nhận), **bỏ cột "Thực tế probe"**. Tạo bằng `_tools/HW06/make_assumptions_extract.py`; các dòng A# giống bản của API 1 |
| `step1-partition.md` | Bước 1: mô hình tham số và domain partition (EP/BVA) |
| `step2-state.md` | Bước 2: mô hình trạng thái cho hành động user hủy (FR-10/FR-20), fixture, quy tắc BLOCKED |
| `step3-security.md` | Bước 3: ma trận SEC-01…07 và OWASP API Top 10 (2023) |
| `step4-schema.md` | Bước 4: schema và contract của response, gồm read-back |
| `step5-test-cases.md` | Bước 5: gộp thành **43 case** `API2-AI-001…043` (10 cột), trong đó 11 case `[Quan sát]` |
| `api2-ai-draft.json` | Bảng bước 5 chuyển sang JSON bằng `_tools/HW06/ai_draft_table_to_json.py`. Nội dung từng ô giữ nguyên |
| `coverage-check.md` | Kiểm độ phủ do chat B làm. Chỉ liệt kê khoảng trống làm đầu vào cho audit, không gán nhãn |

## Cách sinh

Bản này do một subagent Claude Code `general-purpose` sinh, chạy với ngữ cảnh trắng và model `claude-opus-5-5`. Chat B điều phối (log `EXEC-P04-001`). Subagent này **khác** subagent của API 1 và API 3.

- **5 prompt riêng.** Bước 1 tạo subagent bằng Agent tool. Bước 2–5 gửi tiếp cho cùng subagent bằng SendMessage. Đầu vào của mỗi bước là output của bước trước, nằm sẵn trong ngữ cảnh subagent.
- **Thời gian** (Asia/Saigon, 2026-12-08), chi tiết ở đầu mỗi tệp bước:

  | Bước | Thời gian |
  |---|---|
  | 1 | 12:12:02 → 12:13:23 |
  | 2 | 12:13:44 → 12:14:54 |
  | 3 | 12:15:05 → 12:16:17 |
  | 4 | 12:16:27 → 12:17:33 |
  | 5 | 12:19:04 → 12:22:08 |

- **Trích output.** Output lấy nguyên văn từ transcript JSONL của subagent bằng `_tools/HW06/subagent_step_extract.py`.
- **Phần đầu tệp và kiểm prompt.** Phần đầu mỗi tệp được ghép bằng `_tools/HW06/build_ai_draft_step.py`. Script này cũng kiểm tự động rằng prompt đã gửi trùng với prompt subagent nhận được. Riêng SendMessage, harness bọc thêm một dòng đầu và một dòng cuối; tệp có ghi chú hai dòng này.
- **Không có step5b.** Bước 5 đạt ngay: 43 case, đủ 10 cột, không trùng ID, không thiếu ID.
- **Chạy song song.** Subagent API 3 được khởi động khi API 2 đang ở bước 4. Hai subagent tách biệt nên không thấy ngữ cảnh của nhau. Commit vẫn theo thứ tự API 2 trước, API 3 sau.

## Thay đổi prompt so với P02 (API 1)

Prompt bước 5 của API 1 yêu cầu **loại** các ý tưởng chưa có oracle. Theo P04, prompt bước 5 ở đây **không** còn yêu cầu đó. Thay vào đó, có hai cách cho từng ý tưởng:

1. Đưa vào bảng dưới dạng **case quan sát**: cột Expected status ghi `[Quan sát]`, cột Nguồn oracle ghi "chưa có oracle". Case quan sát chỉ kèm assertion tối thiểu (không 5xx, không lộ stack trace).
2. Liệt kê ở mục "Không đưa vào bảng", kèm lý do.

Prompt bước 1–5 cũng yêu cầu ghi rõ fixture riêng cho từng case và quy tắc **BLOCKED**, tức không tính pass/fail khi fixture không đạt trạng thái nguồn.

## Cô lập subagent

Bằng chứng dưới đây lấy từ transcript, không dựa vào lời subagent tự khai.

- **Tệp đã đọc.** Quét toàn bộ `tool_use` trong transcript qua 5 lượt chỉ thấy 5 lệnh `Read`, tất cả ở bước 1:
  - `eshop-sut/api_specification.md`
  - `eshop-sut/README.md`
  - `HW06/openapi/openapi.yaml`
  - `HW06/ai-draft/api2-cancel/inputs/assumptions-accepted.md`
  - `HW06/docs/slide-notes.md`
- **Công cụ khác.** Bước 2–5 không gọi công cụ nào. Subagent không dùng Bash, Grep hay Glob, và không ghi tệp. Mục "Tệp đã đọc ở bước này" subagent tự khai ở cả 5 bước khớp với kết quả quét.
- **Tệp bị cấm không bị đọc:**
  - Mã SUT.
  - `evidence/`, gồm cả `evidence/api-contract.md`.
  - `_tools/`.
  - Kết quả probe và Newman.
  - HW05.
  - Postman collection.
  - `openapi-audit.md` bản gốc.
  - Mọi tệp của API 1/API 3 trong `ai-draft/`, `audit/`, `testcases/`.
- **Rò rỉ nhỏ còn lại** (đã ghi ở P02). Comment đầu `openapi.yaml` gợi ý về lỗi lộ `password` ở login. Comment này không liên quan API 2.
