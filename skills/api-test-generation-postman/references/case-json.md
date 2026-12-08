# Quy ước case JSON (15 trường) và sinh collection

## Tệp `testcases/<api>.cases.json`

Cấp tệp: `api`, `api_no`, `student_id`, `generated_by`, `base`, `audit`, `variables`, `common_assertions`, `summary`, `cases[]`.

Mỗi case có 15 trường. 10 trường đầu là 10 cột bảng bước 5, cộng thêm `source` ở vị trí thứ hai. 5 trường cuối do audit/extend thêm.

| Trường | Ý nghĩa |
|---|---|
| `id` | `<API>-AI-nnn` (AI sinh) hoặc `<API>-EXT-nnn` (extend) |
| `source` | `ai` (giữ nguyên) / `ai-fixed` (đã sửa sau audit) / `extended` |
| `technique` | `EP`, `BVA`, `State`, `Security`, `Schema` (+ phụ) |
| `fr_sec` | FR/SEC liên quan |
| `precondition` | Fixture riêng + quy tắc BLOCKED |
| `request` | Method, path, header, body (biến `{{…}}`) |
| `steps` | Các request đánh số, gồm read-back (`→ mã` khi mỗi bước có mã riêng) |
| `expected_status` | Mã mong đợi — **nguồn duy nhất** cho assertion mã trong collection |
| `expected_body` | Schema + assertion chính |
| `oracle_source` | FR / SEC / spec § / OpenAPI / A# |
| `priority` | High / Medium / Low |
| `gate` | `true` = chấm pass/fail; `false` = quan sát |
| `audit_verdict` | VALID / INVALID / INCOMPLETE (trống với extended) |
| `change_note` | Thay đổi so với bản AI và lý do |
| `status` | `active` / `dropped` |

## Cú pháp `expected_status` mà generator hiểu

- Một mã `200`; nhiều mã chấp nhận `400 hoặc 404` / `400|404`.
- Theo bước: `B1: 403; B2: 200` hoặc `1) 401 2) 200` hoặc `a) … b) …`; khoảng nhãn `B2–B4: 400`.
- Lớp mã: `2xx` = 200|201|202|204; `403L` = 403|423|429 (khóa tài khoản theo giả định).
- `Như cột Bước` → đọc `→ <mã>` trong cột `steps`.
- `[Quan sát]` ở đầu → không chấm mã (ghi nhận), chỉ assertion tối thiểu.

Generator dừng với lỗi nếu một bước chấm không parse được mã — không có giá trị mặc định ngầm.

## Sinh collection

- Một tệp spec cách gửi từng case (`case_specs.js`): method/path/body/auth từng bước, loại fixture. Mã **không** ở đây (trừ override có lý do).
- Generator (`build_collection.js`): đọc case JSON + spec, kiểm tập ID active khớp spec, sinh: `00 Setup` → folder mỗi API (một sub-folder mỗi case) → `DD …` (data-driven, `newman -d`) → `99 Report`; ghi `case-map.md`.
- Collection CI: đọc `ci/ci-cases.txt` (một ID một dòng), lấy nguyên folder case từ bản đầy đủ (assertion không đổi), báo lỗi nếu ID lạ/trùng.

## Workflow CI tối thiểu

checkout repo → checkout SUT (pin commit) → setup Node → `npm ci` + chạy SUT nền → chờ cổng (timeout, in log) → `npm ci` repo → `newman run <ci collection> -e <env> -r cli,htmlextra,junit,json` → `upload-artifact` với `if: always()`. Không secret; Newman exit ≠ 0 làm job đỏ.
