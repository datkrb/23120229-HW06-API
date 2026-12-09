# HW06 — API Testing (Postman + Newman + GitHub Actions) — SV 23120229

SUT: EShop ([ttbhanh/eshop-sut](https://github.com/ttbhanh/eshop-sut) @ `85af3ba`), backend `http://localhost:3000`.
Repo bài: https://github.com/datkrb/23120229-HW06-API · Báo cáo chính: [`report.md`](report.md) · AI audit: [`ai-audit.md`](ai-audit.md) · AI critique: [`ai-critique.md`](ai-critique.md)

> README do AI (Claude Code, chat thực hiện B) soạn ở P08, 2026-12-09. Điểm trong bảng tự đánh giá là **đề xuất**; sinh viên chốt ở cột "SV chốt".
> Việc còn lại của sinh viên: [`review/final-student-checklist.md`](review/final-student-checklist.md).

## Test summary

| Chỉ số | API 1 `POST /api/login` (Pool A) | API 2 `PUT /api/orders/:id/cancel` (Pool B) | API 3 `PUT /api/admin/orders/:id/status` (Pool C) | Tổng |
|---|---:|---:|---:|---:|
| Case AI sinh (bản đầu, 5 bước) | 43 | 43 | 70 | **156** |
| Audit AI: VALID / INVALID / INCOMPLETE | 34 / 2 / 7 | 37 / 1 / 5 | 66 / 0 / 4 | 137 / 3 / 16 |
| Case thêm (extend) | 8 | 6 | 5 | **19** |
| Case bộ cuối (active) | 51 (51) | 49 (48, 1 dropped) | 75 (75) | 175 (**174**) |
| Case thực thi (mỗi run) | 51 | 48 | 75 | **174** |
| Pass | 15 | 30 | 57 | **102** |
| Fail | 32 | 10 | 17 | **59** |
| Observed (case quan sát) | 4 | 8 | 1 | **13** |
| Blocked | 0 | 0 | 0 | 0 |
| Bug liên quan | BC-01…05 | BC-04, 06–09, 11 | BC-04–06, 09–11 | **11 bug** (10 issue mới số 47–56 + 1 trùng issue số 44) |

- 2 run chính thức (reset SUT mỗi run) **giống hệt nhau**; 1045 request/run, **100% có `X-Student-Id: 23120229`**, host `localhost:3000` (`results/execution-summary.md`, `reports/newman/p05-run{1,2}-20261208-1605.*`).
- 0 Fail do lỗi test; 59 Fail gom thành 11 bug (`bugs/bug-report.md`). Data-driven: 7 nhóm, 55 iteration.
- Excel: [`testcases/23120229_HW06_testcases.xlsx`](testcases/23120229_HW06_testcases.xlsx) (Summary, 3 sheet API, Audit).

## Bảng tự đánh giá (đề §15)

| No. | Tiêu chí | Điểm tối đa | Đề xuất (AI) | Căn cứ | SV chốt |
|---|---|---:|---:|---|---|
| 1 | API 1 — full pipeline (generate + audit + extend + execute + bugs) | 30 | 27 | Đủ 5 khâu: 5 bước AI có prompt/output nguyên văn; audit 43 case (2 INVALID, 7 INCOMPLETE) đã sửa; 8 case extend có lý do; 2 run Newman; 5 bug (1 trùng issue số 44). Trừ: nhãn audit + "vì sao AI bỏ sót" chưa được SV duyệt; lỗi prompt bước 5 | |
| 2 | API 2 — full pipeline | 30 | 28 | Đủ 5 khâu; prompt bước 5 đã sửa; 6 case extend phát hiện 2 bug mới (BC-07, BC-11); 1 case dropped có lý do. Trừ: SV chưa duyệt audit | |
| 3 | API 3 — full pipeline | 30 | 27 | Đủ 5 khâu; đồ thị 5×5 + phân quyền; BC-10 Critical. Trừ: audit 0 INVALID/70 (nghi dễ dãi, cần SV kiểm mẫu); SV chưa duyệt | |
| 4 | Agent Skills (AI-driven test generator) | 10 | 7 | Pseudocode khớp pipeline thật, skill `skills/api-test-generation-postman/` dùng lại được. Trừ: **sơ đồ chưa vẽ** (bắt buộc, SV tự vẽ), không có video (tùy chọn) | |
| | **Tổng** | **100** | **89** | Tên ZIP dùng điểm SV chốt: `23120229_HW06_AI_API_<điểm 3 chữ số>.zip` | |

## Cấu trúc repo

| Thư mục / tệp | Nội dung |
|---|---|
| `report.md`, `ai-audit.md`, `ai-critique.md`, `pdf/` | Báo cáo chính, AI audit, AI critique (MD + PDF) |
| `openapi/` | OpenAPI AI nháp → audit (36 phần tử, giả định A1–A15) → `openapi.yaml` |
| `ai-draft/<api>/` | Bản AI đầu: 5 bước (prompt + output nguyên văn), JSON, coverage check |
| `audit/` | Audit V/I/INC từng case |
| `testcases/` | Case JSON + MD bộ cuối, "vì sao AI bỏ sót", Excel |
| `postman/` | Collection đầy đủ (174 case) + collection CI (102 case), environment, data-driven, `case-map.md`, `features.md` |
| `reports/newman/` | Report Newman 2 run chính thức + 7 run DD (HTML htmlextra, JUnit XML, CLI log, JSON `.json.gz`) |
| `results/` | Execution summary + JSON kết quả từng case |
| `bugs/` | Bug report, bug candidates, body issue `issues/BC-xx.md` |
| `ci/`, `.github/workflows/newman-ci.yml` | CI report, danh sách case CI, workflow |
| `generator/` | Pseudocode, brief sơ đồ, `diagram.png` (SV vẽ) |
| `skills/api-test-generation-postman/` | Agent Skill tái sử dụng |
| `evidence/` | Probe/contract, repro bug, ảnh CI/repo/issue |
| `ai-log/execution/chat-b/` | AI log nguyên văn (prompt + checkpoint + `prompt_log.jsonl/.md`) |
| `review/` | Checklist cho sinh viên (`final-student-checklist.md`) |
| `git-log.txt` | Git commit log (text) |

## Cách chạy

Local (Windows/Linux, Node 22):

```
# 1) SUT: clone ttbhanh/eshop-sut, cd backend, npm ci, node server.js   (DB seed lại khi khởi động)
# 2) Repo bài:
npm ci
npx newman run postman/HW06-23120229.postman_collection.json -e postman/local.postman_environment.json -r cli,htmlextra,junit,json
# Bộ CI (102 case, ~75 s):
npx newman run postman/HW06-23120229.ci.postman_collection.json -e postman/local.postman_environment.json -r cli,htmlextra
# Data-driven (ví dụ):
npx newman run postman/HW06-23120229.postman_collection.json -e postman/local.postman_environment.json -d postman/data/api3-status-domain.json --folder "DD api3-status-domain"
```

Bộ đầy đủ chạy ~5 phút (case khóa tài khoản chờ thật) và **có 59 Fail do bug SUT** — đó là kết quả mong đợi. Nên khởi động lại SUT trước mỗi lần chạy. Collection được sinh bằng generator (`_tools/HW06/build_collection.js`, ngoài repo) — không sửa tay.

CI: mỗi `push` (hoặc **Actions → newman-ci → Run workflow**) dựng SUT trong runner và chạy bộ CI; report là artifact `newman-report-<n>`.

## Link

- CI: [run 1 — all-pass `544dfff`](https://github.com/datkrb/23120229-HW06-API/actions/runs/48034695998) · [run 2 — 1 case fail `7ed9547`](https://github.com/datkrb/23120229-HW06-API/actions/runs/48210775160) · [run 3 — khôi phục `bcc09a6`](https://github.com/datkrb/23120229-HW06-API/actions/runs/48212277583) (`ci/ci-report.md`)
- Issue (`datkrb/SUT_Issue`): BC-01 [số 47](https://github.com/datkrb/SUT_Issue/issues/47), BC-03 [số 48](https://github.com/datkrb/SUT_Issue/issues/48), BC-04 [số 49](https://github.com/datkrb/SUT_Issue/issues/49), BC-05 [số 50](https://github.com/datkrb/SUT_Issue/issues/50), BC-06 [số 51](https://github.com/datkrb/SUT_Issue/issues/51), BC-07 [số 52](https://github.com/datkrb/SUT_Issue/issues/52), BC-08 [số 53](https://github.com/datkrb/SUT_Issue/issues/53), BC-09 [số 54](https://github.com/datkrb/SUT_Issue/issues/54), BC-10 [số 55](https://github.com/datkrb/SUT_Issue/issues/55), BC-11 [số 56](https://github.com/datkrb/SUT_Issue/issues/56); BC-02 trùng [số 44](https://github.com/datkrb/SUT_Issue/issues/44) (HW05). Ảnh trang issue: `evidence/issues/issue-47.png` … `issue-56.png`.
- Report Newman HTML: [`reports/newman/p05-run1-20261208-1605.html`](reports/newman/p05-run1-20261208-1605.html)

**Lưu ý:** report Newman gốc chứa JWT do SUT chạy localhost cấp (DB seed lại mỗi lần chạy, khóa ký nằm trong mã SUT công khai) — giữ nguyên report gốc theo quyết định 2026-12-09; bằng chứng tự soạn (repro, ảnh issue) đều che token.

## Việc của sinh viên

Xem [`review/final-student-checklist.md`](review/final-student-checklist.md): ảnh Postman Console, vẽ sơ đồ generator, duyệt audit/extend/bug, viết lại critique, chốt điểm, ký AI audit, nộp Moodle.
