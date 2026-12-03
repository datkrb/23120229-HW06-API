# API 1 `POST /api/login` — bản AI đầu (P02)

Thư mục này chứa bản test case **AI sinh lần đầu**, chưa audit, chưa extend, chưa chạy với SUT. Mỗi tệp bước lưu nguyên văn prompt và output. Audit/extend làm ở P03 trong một tệp khác, không sửa các tệp ở đây.

| Tệp | Nội dung |
|---|---|
| `inputs/assumptions-accepted.md` | Bản trích `openapi/openapi-audit.md` §B (A1–A15 đã được SV chấp nhận), **bỏ cột "Thực tế probe"**. Đây là đầu vào cho subagent thay cho việc đọc cả tệp audit (xem phần cô lập bên dưới) |
| `step1-partition.md` | Bước 1: mô hình tham số và domain partition (EP/BVA) |
| `step2-lockout-state.md` | Bước 2: mô hình trạng thái lockout (FR-02, A14/A15) |
| `step3-security.md` | Bước 3: ma trận SEC-01…07 và OWASP API Top 10 |
| `step4-schema.md` | Bước 4: schema/contract của response |
| `step5-test-cases.md` | Bước 5: gộp thành **43 case** `API1-AI-001…043` (10 cột) |
| `api1-ai-draft.json` | Bảng bước 5 chuyển sang JSON bằng `_tools/HW06/ai_draft_table_to_json.py`. Nội dung từng ô giữ nguyên, không sửa |
| `coverage-check.md` | Kiểm độ phủ do chat B làm, chỉ liệt kê khoảng trống làm đầu vào cho P03. Không phải audit |

## Cách sinh

Bản này do một subagent Claude Code `general-purpose` sinh ra. Subagent bắt đầu với ngữ cảnh trắng, model `claude-opus-5-5`, và được điều phối bởi chat B (log `EXEC-P02-001`).

- Có 5 prompt riêng. Bước 1 tạo subagent bằng Agent tool; các bước 2–5 gửi tiếp cho cùng subagent bằng SendMessage. Đầu vào của mỗi bước là output của bước trước, nằm sẵn trong ngữ cảnh của subagent.
- Thời gian (Asia/Saigon), 2026-12-03:

  | Bước | Thời gian |
  |---|---|
  | 1 | 14:58:10 → 15:00:36 |
  | 2 | 15:01:28 → 15:03:30 |
  | 3 | 15:03:53 → 15:05:48 |
  | 4 | 15:06:01 → 15:07:36 |
  | 5 | 15:07:50 → 15:10:09 |

  Thời gian chi tiết ghi ở đầu mỗi tệp bước.
- Output được trích nguyên văn từ transcript JSONL của subagent bằng `_tools/HW06/subagent_step_extract.py`.
- Phần đầu mỗi tệp bước được ghép bằng `_tools/HW06/build_ai_draft_step.py`. Script này kiểm tự động rằng prompt đã gửi trùng với prompt subagent nhận được. Riêng SendMessage, harness bọc thêm một dòng đầu và một dòng cuối; hai dòng này được ghi chú trong tệp.
- Không có step5b. Bước 5 đạt ngay: 43 case, đủ 10 cột, không trùng ID, không thiếu ID.

## Cô lập subagent

Phần này là bằng chứng lấy từ transcript, không dựa vào lời tự khai của subagent.

- **Quét toàn bộ `tool_use` trong transcript qua cả 5 lượt.** Chỉ có 5 lệnh `Read`, tất cả ở bước 1:
  - `eshop-sut/api_specification.md`
  - `eshop-sut/README.md`
  - `HW06/openapi/openapi.yaml`
  - `HW06/ai-draft/api1-login/inputs/assumptions-accepted.md`
  - `HW06/docs/slide-notes.md`
- Bước 2–5 không gọi công cụ nào. Subagent không dùng Bash/Grep/Glob và không ghi tệp. Mục "Tệp đã đọc ở bước này" mà subagent tự khai ở cả 5 bước cũng khớp với kết quả quét.
- **Không đọc tệp bị cấm:** `server.js` và mã SUT, `evidence/`, `_tools/`, kết quả probe/Newman, HW05, Postman collection, `openapi-audit.md` nguyên bản.
- **Lệch so với prompt P02.** P02 cho phép đọc `openapi-audit.md` §B. Chat B thay bằng bản trích `inputs/assumptions-accepted.md` vì §B có cột "Thực tế probe" và trỏ tới §D, tức hành vi thật đã đo. Nếu để nguyên thì mục đích cô lập không đạt.
- **Rò rỉ nhỏ còn lại.** `openapi.yaml` là tệp được phép đọc, nhưng comment đầu tệp có câu "Không chép bug của implementation vào đây (vd login KHÔNG được có password/reset_token)". Câu này gợi ý rằng implementation đang lộ `password`. Kiểm `user` không có `password`/`reset_token` vốn đã là oracle của SRS/OpenAPI, nên ảnh hưởng thấp, nhưng P03 cần ghi nhận.
