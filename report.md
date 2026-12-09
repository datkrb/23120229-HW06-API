# HW06 — API Testing: báo cáo chính (SV 23120229)

> Báo cáo API testing + AI audit (đề §14). Phần lớn nội dung do **AI soạn** (Claude Code, Opus 5.5, chat thực hiện B, log `EXEC-P08-001`) từ các tệp có thật trong repo. Mọi số liệu đều kèm đường dẫn tới tệp nguồn.
>
> Các ô **[CHỜ SV]** / **[SV VẼ]** là việc sinh viên phải tự làm. Danh sách đầy đủ ở `review/final-student-checklist.md`.
>
> - Repo public: https://github.com/datkrb/23120229-HW06-API
> - Phụ lục AI audit: [`ai-audit.md`](ai-audit.md)
> - AI critique: [`ai-critique.md`](ai-critique.md)

## Mục lục

1. API đã chọn
2. Phương pháp
3. API 1 — `POST /api/login`
4. API 2 — `PUT /api/orders/:id/cancel`
5. API 3 — `PUT /api/admin/orders/:id/status`
6. Thực thi (Newman) — tổng hợp
7. Bug và GitHub Issues
8. Tính năng Postman đã dùng
9. CI/CD
10. AI test generator (Agent Skill)
11. Hạn chế và bài học
12. Danh mục tệp nộp

---

## 1. API đã chọn (đề §5)

| API | Pool | Endpoint | FR/SEC chính | Lý do chọn |
|---|---|---|---|---|
| API 1 | A | `POST /api/login` | FR-02, SEC-01, SEC-07 | API cửa ngõ của mọi luồng có token. Có cả domain đầu vào (email/password), máy trạng thái khóa tài khoản (đếm lần sai, thời lượng khóa) và rủi ro lộ dữ liệu trong response |
| API 2 | B | `PUT /api/orders/:id/cancel` | FR-10, FR-11, FR-20 | API ghi dữ liệu theo trạng thái đơn (chỉ hủy khi `pending`/`confirmed`), gắn với quyền sở hữu (BOLA/IDOR) |
| API 3 | C | `PUT /api/admin/orders/:id/status` | FR-18, FR-10, FR-12, SEC-03 | API quản trị: kiểm tra đủ đồ thị chuyển trạng thái 5×5 và phân quyền theo role (leo thang quyền) |

- Bộ 3 API do SV chốt ngày 2026-12-03 (`submission-manifest.md` M06).
- **[CHỜ SV]** xác nhận bộ ba không trùng với thành viên nhóm (đề §5).

**SUT:** EShop `ttbhanh/eshop-sut`, commit `85af3ba`, backend Express + SQLite chạy `http://localhost:3000`. Mỗi lần khởi động backend, DB bị DROP và seed lại.

**Công cụ:**
- Postman (collection v2.1), Newman 6.2.3, newman-reporter-htmlextra 1.23.1 (`package.json`), GitHub Actions.
- AI: Claude Code (Opus 5.5), chi tiết ở `ai-audit.md`.

## 2. Phương pháp

**Oracle.** Expected chỉ lấy từ các nguồn sau:
- SRS `eshop-sut/README.md` (FR-01…FR-20, SEC-01…SEC-07);
- `eshop-sut/api_specification.md`;
- OpenAPI đã audit `openapi/openapi.yaml`.

`server.js` và hành vi đo được (probe) **không** dùng làm expected; chúng chỉ giúp biết contract kỹ thuật và hỗ trợ triage. Không có expected nào bị đổi cho khớp SUT.

**OpenAPI.**
- AI soạn bản nháp `openapi/openapi.ai-draft.yaml` (P00), sau đó AI audit 36 phần tử: VALID 20, INVALID 0, INCOMPLETE 16 (`openapi/openapi-audit.md`). Kết quả là bản sửa `openapi/openapi.yaml`.
- P03 bổ sung E1/E2: khai báo thêm mã 423/429 cho login.

**Giả định oracle A1–A15.** Đây là các chỗ SRS/spec im lặng: shape lỗi, 400 với 401, 403 với 404, mã khóa tài khoản, `UserPublic`… Danh sách ở `openapi/openapi-audit.md` §B. **SV đã chấp nhận cả 15 giả định ngày 2026-12-03.**

**Sinh case bằng AI có cô lập** (P02, P04):
- Mỗi API dùng một subagent Claude Code ngữ cảnh trắng, chạy 5 prompt nối tiếp: (1) partition EP/BVA → (2) state → (3) security (SEC × OWASP API Top 10 2023) → (4) schema/contract → (5) gộp bảng case 10 cột.
- Subagent chỉ được đọc 5 tệp: spec, SRS, `openapi.yaml`, bản trích giả định (bỏ cột kết quả probe) và slide notes.
- Bằng chứng cô lập là kết quả quét `tool_use` trong transcript, ghi ở `ai-draft/<api>/README.md`.

**Audit → sửa → extend** (P03, P04):
- AI đề xuất nhãn VALID / INVALID / INCOMPLETE cho từng case, kèm lý do và nguồn. Case sai được sửa thành `ai-fixed`; case AI bỏ sót được thêm thành `extended`, mỗi case có lý do "vì sao AI bỏ sót".
- Case chưa có oracle là **case quan sát** (`gate: false`).
- **[CHỜ SV]** duyệt nhãn audit, case extend và các đoạn "vì sao AI bỏ sót" (`review/final-student-checklist.md`).

**Thực thi** (P05):
- Collection được sinh từ `testcases/*.cases.json` bởi generator. Mã mong đợi được parse từ `expected_status`, không gõ tay (`postman/case-map.md`).
- Mỗi case dựng fixture riêng. Nếu pre-check fixture sai, case bị đánh **BLOCKED** và không chấm.
- Có 2 run chính thức, mỗi run sau khi reset SUT.

**Header bài tập.** Pre-request script cấp collection gắn `X-Student-Id: 23120229` cho **mọi** request, kể cả request phụ `pm.sendRequest`. Script đếm số request mang header và so với `run.stats`: kết quả 100% ở cả 2 run (1045/1045). Hostname là `localhost:3000`.

- **[CHỜ SV]** ảnh Postman Console thể hiện header (`evidence/screenshots/postman-console-x-student-id.png`; đề §11, AI không chụp thay).

## 3. API 1 — `POST /api/login` (Pool A)

| Giai đoạn | Kết quả | Tệp |
|---|---|---|
| Sinh (P02, 2026-12-03 14:58–15:10) | 5 bước, **43 case** `API1-AI-001…043` | [`ai-draft/api1-login/`](ai-draft/api1-login/) (step1–5 có prompt và output nguyên văn), `api1-ai-draft.json` |
| Audit (P03) | VALID 34, **INVALID 2**, **INCOMPLETE 7**; gate 41, quan sát 2 | [`audit/api1-login-audit.md`](audit/api1-login-audit.md) |
| Extend | **8 case** `API1-EXT-001…008` (gate 5, quan sát 3) | [`testcases/api1-login-extend-why-missed.md`](testcases/api1-login-extend-why-missed.md) |
| Bộ cuối | **51 case** (ai 34, ai-fixed 9, extended 8), gate 46 | [`testcases/api1-login.cases.json`](testcases/api1-login.cases.json) / `.md` |
| Thực thi (run 1 = run 2) | pass **15**, fail **32**, observed **4**, blocked 0 | [`results/execution-summary.md`](results/execution-summary.md) §2 |
| Bug | BC-01, BC-02 (trùng issue số 44), BC-03, BC-04, BC-05 | §7 |

**Ví dụ audit:**
- **INVALID — API1-AI-001.** Case bắt buộc `name` là string, trong khi `UserPublic` không bắt buộc `name`. Case cũng chấm `role == "user"` cho tài khoản tự đăng ký, điều không có nguồn oracle. Đã bỏ hai assertion này.
- **INVALID — API1-AI-024.** Case so `m1.error == m2.error`, tức ép dùng trường `error`; A2 cho phép `message`. Đã sửa thành `msgOf()` và so cả status.
- **INCOMPLETE — API1-AI-010.** Case xếp 4 giá trị BVA vào một chuỗi phụ thuộc việc reset bộ đếm, nên khi lockout lỗi thì case BVA fail vì lý do trạng thái. Đã tách ra.
- **Assertion chung E-01** cũng INVALID: bước 5 chấm theo `error`, trái A2.

**Vì sao AI bỏ sót** (case extend):
- Prompt bước 5 bắt **loại** ý tưởng chưa có oracle (xem §11).
- AI tránh các mốc thời gian dễ gây flaky (chỉ giữ +27/+33 s).
- AI chỉ dựa trên những gì được phép đọc, nên không biết rủi ro thật.

Các case extend gồm hết khóa/không reset (EXT-001, 003, 004), request validation có tính vào bộ đếm không (EXT-002), token admin mang role admin (EXT-005), media type (EXT-006), biên độ dài (EXT-007) và hạn token (EXT-008).

## 4. API 2 — `PUT /api/orders/:id/cancel` (Pool B)

| Giai đoạn | Kết quả | Tệp |
|---|---|---|
| Sinh (P04, 2026-12-08 12:12–12:22) | 5 bước, **43 case** (11 quan sát). Prompt bước 5 đã sửa (xem §11) | [`ai-draft/api2-cancel/`](ai-draft/api2-cancel/) |
| Audit | VALID 37, **INVALID 1**, **INCOMPLETE 5** | [`audit/api2-cancel-audit.md`](audit/api2-cancel-audit.md) |
| Extend | **6 case** `API2-EXT-001…006` | [`testcases/api2-cancel-extend-why-missed.md`](testcases/api2-cancel-extend-why-missed.md) |
| Bộ cuối | **49 case** (ai 37, ai-fixed 6, extended 6), gate 39, **1 dropped** (API2-AI-026) | [`testcases/api2-cancel.cases.json`](testcases/api2-cancel.cases.json) |
| Thực thi | 48 case active: pass **30**, fail **10**, observed **8**, blocked 0 | `results/execution-summary.md` §2 |
| Bug | BC-04, BC-06, BC-07, BC-08, BC-09, BC-11 | §7 |

**Ví dụ audit:**
- **INVALID — API2-AI-026.** Expected là bảng điều kiện dựa trên dữ liệu không kiểm soát (đơn id 1 thuộc ai, đang ở trạng thái nào), mỗi nhánh trùng với một case đã có, và case có thể hủy đơn của người khác. Case này bị **dropped**.
- **INCOMPLETE — API2-AI-007/008.** Thiếu read-back sau khi user hủy, nên lỗi của API 2 có thể bị gán nhầm sang API 3. Đã thêm RB(`canceled`).

**Vì sao AI bỏ sót:**
- AI gộp 3 trạng thái không hủy được thành một ý, nên thiếu BOLA ở mọi trạng thái (EXT-001).
- Không kiểm tác dụng phụ lên đơn khác của **cùng** user (EXT-002).
- Không kiểm đơn đã hủy rồi admin chuyển tiếp (EXT-003).
- Không xét admin hủy đơn của chính mình (EXT-004).
- Race chỉ xét cùng tác nhân (EXT-005, case quan sát; từ đây phát hiện BC-11).
- Bước 5 bỏ biến thể scheme `Token` (EXT-006, phát hiện BC-07).

## 5. API 3 — `PUT /api/admin/orders/:id/status` (Pool C)

| Giai đoạn | Kết quả | Tệp |
|---|---|---|
| Sinh (P04, 2026-12-08 12:15–12:26, song song với API 2) | 5 bước, **70 case** | [`ai-draft/api3-admin-status/`](ai-draft/api3-admin-status/) |
| Audit | VALID 66, INVALID 0, **INCOMPLETE 4** | [`audit/api3-admin-status-audit.md`](audit/api3-admin-status-audit.md) |
| Extend | **5 case** `API3-EXT-001…005` | [`testcases/api3-admin-status-extend-why-missed.md`](testcases/api3-admin-status-extend-why-missed.md) |
| Bộ cuối | **75 case** (ai 66, ai-fixed 4, extended 5), gate 71 | [`testcases/api3-admin-status.cases.json`](testcases/api3-admin-status.cases.json) |
| Thực thi | pass **57**, fail **17**, observed **1**, blocked 0 | `results/execution-summary.md` §2 |
| Bug | BC-04, BC-05, BC-06, BC-09, BC-10, BC-11 | §7 |

**Ví dụ audit:**
- **INCOMPLETE — API3-AI-015.** Nguồn oracle dẫn FR-20 (quy tắc user hủy trên mobile), không áp dụng cho admin. Đã sửa nguồn.
- **INCOMPLETE — API3-AI-030.** Thiếu RB(`pending`) trước bước đầu, nên không áp dụng được quy tắc BLOCKED. Đã thêm bước 0.

Audit API 3 có 0 INVALID trên 70 case: tỉ lệ VALID cao bất thường, xem §11 bài học 3. **[CHỜ SV]** kiểm lại một mẫu case VALID của API 3.

**Vì sao AI bỏ sót:**
- AI dựng fixture `canceled` luôn theo đường ngắn nhất P→X và coi trạng thái "không nhớ lịch sử" (EXT-001).
- Chỉ thử token user ở cạnh `pending` và cạnh vốn sai (EXT-002, 003; liên quan BC-10).
- Trường `id` thừa luôn đi kèm id không tồn tại (EXT-004).
- Không xét đồng thời (EXT-005, quan sát).

## 6. Thực thi (Newman) — tổng hợp

Nguồn: `results/execution-summary.md`, `results/execution-results.json`, `testcases/23120229_HW06_testcases.xlsx`.

| Chỉ số | Giá trị |
|---|---|
| Số API | 3 |
| Case AI sinh (bản đầu) | 156 (43 + 43 + 70) |
| Case thêm (extend) | 19 (8 + 6 + 5) |
| Case bộ cuối / active | 175 / **174** (1 dropped) |
| Case gate / quan sát (active) | 156 / 18 |
| Run chính thức | 2 lần (`reports/newman/p05-run{1,2}-20261208-1605.*`), mỗi lần sau reset SUT; ~289 s; **kết quả giống hệt nhau** |
| Kết quả mỗi run | pass **102**, fail **59**, observed **13**, blocked **0**. 59 fail = 54 case gate + 5 case quan sát có kiểm cứng tối thiểu (không 5xx / không stack / không cùng 200) bị vi phạm: API1-EXT-006, API2-EXT-005, API3-AI-063, 064, 069 |
| Request mỗi run | 1045 (gồm request phụ `pm.sendRequest`); 100% có `X-Student-Id`; host `localhost:3000` |
| Data-driven | 7 nhóm, 55 iteration (`reports/newman/p05-dd-*`); chỉ nhóm `api1-types` fail (21 assertion, BC-03) |
| Phân loại 59 Fail | **0 lỗi test**; tất cả là bug SUT, gom thành 11 bug (`results/execution-summary.md` §5–§6, §9) |

**Report HTML (htmlextra):**
- [`reports/newman/p05-run1-20261208-1605.html`](reports/newman/p05-run1-20261208-1605.html) và `p05-run2-…html`;
- report JUnit `.xml`, CLI log `.cli.txt`, JSON `.json.gz`. JSON thô 122 MB nên được nén; chat A đã chấp nhận.

## 7. Bug và GitHub Issues (đề §6.5)

Chi tiết: [`bugs/bug-report.md`](bugs/bug-report.md). Danh sách ứng viên ban đầu: `bugs/bug-candidates.md`.

| ID | Bug | Mức (đề xuất) | Issue |
|---|---|---|---|
| BC-01 | Login trả mật khẩu plaintext và `reset_token` | Critical | [số 47](https://github.com/datkrb/SUT_Issue/issues/47) |
| BC-02 | Khóa tài khoản sau 2 lần sai, khóa ~180 s (SRS: ≥3 lần, 30 s) | Major | **trùng [issue số 44](https://github.com/datkrb/SUT_Issue/issues/44)** (HW05), không tạo mới |
| BC-03 | Thiếu trường hoặc sai kiểu trả 401 thay vì 400, và bị tính là lần sai | Minor | [số 48](https://github.com/datkrb/SUT_Issue/issues/48) |
| BC-04 | JSON hỏng trả HTML kèm stack trace, đường dẫn tuyệt đối | Major | [số 49](https://github.com/datkrb/SUT_Issue/issues/49) |
| BC-05 | Không có body JSON trả 500 TypeError | Major | [số 50](https://github.com/datkrb/SUT_Issue/issues/50) |
| BC-06 | Token không hợp lệ trả 403 thay vì 401 | Minor | [số 51](https://github.com/datkrb/SUT_Issue/issues/51) |
| BC-07 | Chấp nhận scheme `Token` | Minor | [số 52](https://github.com/datkrb/SUT_Issue/issues/52) |
| BC-08 | User hủy được đơn `shipping` | Major | [số 53](https://github.com/datkrb/SUT_Issue/issues/53) |
| BC-09 | Admin chuyển `canceled` → `delivered` | Major | [số 54](https://github.com/datkrb/SUT_Issue/issues/54) |
| BC-10 | Token user gọi được API admin | Critical | [số 55](https://github.com/datkrb/SUT_Issue/issues/55) |
| BC-11 | Hủy và đổi trạng thái đồng thời đều 200 (lost update) | Major | [số 56](https://github.com/datkrb/SUT_Issue/issues/56) |

- **Kiểm trùng:** đối chiếu 46 issue công khai của `datkrb/SUT_Issue` ngày 2026-12-09.
- **Bug AI bỏ sót:**
  - BC-07 và BC-11 chỉ lộ ra nhờ case extend.
  - BC-10 có ở bản AI, nhưng extend mở rộng thêm sang đơn của user khác và cạnh `shipping→delivered`.
- **Chuẩn bị issue:**
  - Body issue `bugs/issues/BC-xx.md` có marker idempotent, `X-Student-Id: 23120229`, HW06 và case ID.
  - Ảnh bằng chứng `evidence/issues/BC-xx.png` render từ request/response repro thật, token đã che.
  - Dry-run `_tools/HW06/publish_issues.py` đạt (10 issue mới, 0 lỗi).
- **Đã đăng (2026-12-09 09:41 +07:00):** chat A đăng 10 issue số 47–56 trên `datkrb/SUT_Issue` (SV cho phép 2026-12-08). P09 verify lại: cả 10 issue mở, marker và tiêu đề khớp, ảnh raw khớp byte bản local (`bugs/issues/publication-receipts.json`).
- **Ảnh trang GitHub Issues** (đề §14): `evidence/issues/issue-47.png` … `issue-56.png`, chụp headless không đăng nhập; ảnh bằng chứng nhúng trong issue hiển thị đủ. Mỗi ảnh được nhúng trong mục bug tương ứng của [`bugs/bug-report.md`](bugs/bug-report.md).

## 8. Tính năng Postman đã dùng

Danh sách đầy đủ 24 dòng, kèm bằng chứng: [`postman/features.md`](postman/features.md).

- **Collection và cấu trúc:** collection v2.1, folder/sub-folder.
- **Biến:** environment, collection/local/iteration variables.
- **Script cấp collection:**
  - pre-request gắn `X-Student-Id`;
  - test chung;
  - thư viện helper dùng chung qua `eval`.
- **Script cấp request:**
  - pre-request/test script;
  - `pm.sendRequest` (fixture, read-back, request song song);
  - JSON Schema và Chai assertion, `pm.test.skip` (BLOCKED);
  - `setNextRequest`/`skipRequest`;
  - `setTimeout` cho case khóa tài khoản.
- **Data-driven:** `newman -d`, 7 data file.
- **Newman và report:** reporter cli/json/junit/htmlextra.
- **CI:** Newman trên GitHub Actions, JUnit + artifact, collection tập con cho regression.
- **Không dùng:** Postman cloud (workspace, monitor, mock), theo quyết định của SV ngày 2026-12-08. SUT chạy localhost nên monitor không gọi tới được; GitHub Actions đảm nhận vai trò chạy định kỳ.

## 9. CI/CD

Chi tiết: [`ci/ci-report.md`](ci/ci-report.md).

**Pipeline** `.github/workflows/newman-ci.yml` (kích hoạt bằng push và workflow_dispatch):
1. Dựng SUT `ttbhanh/eshop-sut@85af3ba` ngay trong runner.
2. Chạy collection CI gồm 102 case gate pass ở cả 2 run (`ci/ci-cases.txt`).
3. Upload report cli/htmlextra/junit/json làm artifact (`if: always()`).
4. Job đỏ khi có assertion fail.

Không dùng secret.

| Commit | Kỳ vọng | Run | Kết quả |
|---|---|---|---|
| `544dfff` (C1) | all-pass | [run 1](https://github.com/datkrb/23120229-HW06-API/actions/runs/48034695998) | **success** |
| `7ed9547` (C2, thêm API2-AI-003) | 1 case fail | [run 2](https://github.com/datkrb/23120229-HW06-API/actions/runs/48210775160) | **failure**: 681 request, 1780 assertion, 2 assertion fail đều thuộc `API2-AI-003` (BC-08) |
| `bcc09a6` (C3) | khôi phục | [run 3](https://github.com/datkrb/23120229-HW06-API/actions/runs/48212277583) | **success** |

**Ảnh:**
- `evidence/ci/run-1-C1-544dfff.png`, `run-2-C2-7ed9547.png`, `run-3-C3-bcc09a6.png`;
- trang repo: `evidence/repo/repo-public.png`.

**Vì sao CI không chạy đủ 174 case:** 59 Fail là bug thật. Nếu chạy cả bộ, CI sẽ luôn đỏ và không còn phân biệt được hồi quy mới.

## 10. AI test generator (Agent Skill, đề §7)

- **Pseudocode:** [`generator/pseudocode.md`](generator/pseudocode.md) mô tả đúng pipeline đã chạy thật: input → 5 prompt cô lập → audit → extend → case JSON → generator collection → Newman/CI → triage. Có kiểu dữ liệu, điểm con người duyệt, quy tắc oracle/quan sát/blocked, bài học và bảng script thật.
- **Sơ đồ:** `generator/diagram.png` — **[SV VẼ]** theo [`generator/diagram-brief.md`](generator/diagram-brief.md). Đề §11 yêu cầu sơ đồ tự vẽ; AI không vẽ.

  ![Sơ đồ AI test generator — SV vẽ](generator/diagram.png)

- **Agent Skill:** [`skills/api-test-generation-postman/`](skills/api-test-generation-postman/SKILL.md) gồm `SKILL.md` và các tệp references: mẫu 5 prompt (bước 5 đã sửa), checklist audit, quy ước case JSON 15 trường. Tên skill đặt theo năng lực.
- **Video demo:** tùy chọn, **[CHỜ SV]** quyết định có quay hay không.

## 11. Hạn chế và bài học

1. **Prompt bước 5 của API 1 sai.**
   - Prompt yêu cầu loại case chưa có oracle khỏi bảng, nên ý tưởng bị loại hoặc bị gán expected suy diễn. Hệ quả: API 1 có INVALID 2, INCOMPLETE 7, và case 023 phải chuyển thành quan sát.
   - Sửa ở API 2 và API 3: cho phép case `[Quan sát]`, và yêu cầu fixture riêng cùng quy tắc BLOCKED ngay từ bước 1.
2. **Assertion chung cũng phải audit.** Bước 4 đã nêu mâu thuẫn U-01, nhưng bước 5 vẫn chấm theo `error` (E-01).
3. **Audit do AI đề xuất có xu hướng dễ dãi** khi bản AI "trông đầy đủ": API 3 có 0 INVALID trên 70 case. Cần SV kiểm mẫu (checklist cuối).
4. **Cô lập phải có bằng chứng.**
   - Bằng chứng là kết quả quét transcript, không dựa vào lời subagent tự khai.
   - Còn một rò rỉ nhỏ: comment đầu `openapi.yaml` (`ai-draft/api1-login/README.md`).
5. **Công cụ có giới hạn ẩn** (Newman 6.2.3):
   - `pm.sendRequest` không trả promise;
   - JSON reporter ghi đè execution khi có request phụ;
   - JSON report ~122 MB;
   - PowerShell 5.1 ghi log UTF-16.

   Đã xử lý mà không đổi expected (`results/execution-summary.md` §9).
6. **Hạn chế còn lại:**
   - Không có validator OpenAPI đầy đủ (chỉ parse YAML + `$ref`).
   - "Đồng thời" được thực hiện bằng `Promise.all` của `pm.sendRequest`, không đảm bảo trùng thời điểm tuyệt đối.
   - Artifact/log Actions cần đăng nhập mới tải được (`ci/ci-report.md` §5).
   - Report Newman gốc chứa JWT do SUT localhost cấp; giữ nguyên theo quyết định ngày 2026-12-09.
   - Nhãn audit và phân loại bug là **đề xuất của AI**, SV chưa duyệt xong.

## 12. Danh mục tệp nộp (đề §14)

| Yêu cầu | Tệp |
|---|---|
| Báo cáo chính MD + PDF | `report.md`, `pdf/report.pdf` |
| Link repo public | https://github.com/datkrb/23120229-HW06-API (`README.md`) |
| Collection + Newman HTML + danh sách tính năng | `postman/HW06-23120229.postman_collection.json`, `postman/local.postman_environment.json`, `reports/newman/p05-run1-20261208-1605.html`, `postman/features.md` |
| CI/CD report | `ci/ci-report.md`, `.github/workflows/newman-ci.yml`, `evidence/ci/` |
| Excel test case + summary | `testcases/23120229_HW06_testcases.xlsx` (sheet Summary, 3 sheet API, Audit) |
| Sơ đồ + pseudocode generator | `generator/diagram.png` **[SV VẼ]**, `generator/pseudocode.md` |
| OpenAPI (AI sinh, đã audit) | `openapi/openapi.ai-draft.yaml`, `openapi/openapi-audit.md`, `openapi/openapi.yaml` |
| Bug report + ảnh issue | `bugs/bug-report.md`, `bugs/issues/publication-receipts.json`, `evidence/issues/BC-xx.png` (ảnh bằng chứng), `evidence/issues/issue-47…56.png` (ảnh trang issue) |
| AI critique + AI audit MD + PDF | `ai-critique.md`, `ai-audit.md`, `pdf/` |
| Git log | `git-log.txt` |
| README (tự đánh giá + test summary) | `README.md` |
| Khác | `ai-draft/`, `audit/`, `testcases/`, `results/`, `evidence/`, `skills/`, `ai-log/` |
