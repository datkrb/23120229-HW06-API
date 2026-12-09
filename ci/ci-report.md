# CI/CD report — Newman trên GitHub Actions (HW06, SV 23120229)

> Soạn bởi chat thực hiện B (AI): khung ở P06 (2026-12-08), điền kết quả ở P08 (2026-12-09) sau khi chat A push từng commit C1 → C2 → C3. Repo public: https://github.com/datkrb/23120229-HW06-API
> Đề §6 (tr.5), §14 (tr.7): cấu hình + 2 run mẫu (1 all-pass, 1 có 1 case fail), có ảnh và link.

## 1. Mục đích

Mỗi lần push lên repo `datkrb/23120229-HW06-API`, workflow tự động:

1. dựng SUT EShop trong runner, từ `ttbhanh/eshop-sut` ở commit `85af3ba`, đúng commit đã dùng ở P05;
2. chạy bộ regression API bằng Newman;
3. xuất report;
4. báo đỏ khi có assertion fail.

Mục tiêu là phát hiện hồi quy: một case đang pass mà chuyển sang fail.

## 2. Cấu hình

| Mục | Giá trị |
|---|---|
| Workflow | `.github/workflows/newman-ci.yml` (job `newman`, `ubuntu-latest`, timeout 30 phút) |
| Trigger | `push` (mọi branch) và `workflow_dispatch` (chạy tay) |
| SUT | `actions/checkout` repo `ttbhanh/eshop-sut` (public) ở commit `85af3ba875c88283615e22cb108f13e2fccaf0e9` vào `eshop-sut/`. Chạy `npm ci` trong `backend`, rồi chạy nền `node server.js`; backend DROP và seed lại DB khi khởi động. Workflow chờ `GET /api/products` tối đa 60 s; quá hạn thì in log backend và fail |
| Node | 22 (`actions/setup-node@v4`) |
| Công cụ | `npm ci` theo `package-lock.json` của repo: `newman` 6.2.3, `newman-reporter-htmlextra` 1.23.1 |
| Collection | `postman/HW06-23120229.ci.postman_collection.json` + `postman/local.postman_environment.json` (`baseUrl` = `http://localhost:3000`) |
| Reporter | `cli,htmlextra,junit,json` → `reports/ci/newman-ci.{html,xml,json}` + `sut-backend.log` |
| Artifact | `newman-report-<run_number>` (`actions/upload-artifact@v4`, `if: always()`, giữ 30 ngày): có cả khi run đỏ |
| Pass/Fail | Newman trả exit code khác 0 khi có assertion fail, làm step và job đỏ |
| Secret | Không dùng. Tài khoản seed là dữ liệu công khai trong SRS; env chỉ trỏ localhost |
| Header bài tập | Mọi request có `X-Student-Id: 23120229`, do pre-request script cấp collection gắn (giống collection đầy đủ) |

Cách chạy:

- Tự động: push một commit.
- Chạy tay: tab **Actions → newman-ci → Run workflow**.
- Chạy local tương đương: khởi động SUT, rồi chạy lệnh sau:

```
npx newman run postman/HW06-23120229.ci.postman_collection.json -e postman/local.postman_environment.json -r cli,htmlextra,junit,json
```

## 3. Vì sao CI chỉ chạy 102 case

Bộ đầy đủ có 174 case active. Ở hai run chính thức P05, bộ này cho 102 pass, 59 fail, 13 observed và 0 blocked; hai run giống hệt nhau (xem [`results/execution-summary.md`](../results/execution-summary.md)). Cả 59 Fail đều là **bug thật của SUT**, gom thành 11 bug candidate ([`bugs/bug-candidates.md`](../bugs/bug-candidates.md)). Không có Fail nào do lỗi test, và expected không được đổi cho khớp SUT.

Nếu CI chạy bộ đầy đủ, run sẽ luôn đỏ vì các bug đã biết, nên không phân biệt được hồi quy mới. Vì vậy tập CI gồm:

- **102 case `gate: true` pass ở cả 2 run P05** (§7 của execution summary), liệt kê trong `ci/ci-cases.txt`, mỗi ID một dòng.
- Generator `build_collection.js` đọc tệp này và lấy **nguyên** folder case từ collection đầy đủ (assertion không đổi; đã kiểm 102/102 folder giống từng byte JSON).
- Ngoài các case còn có `00 Setup` (fixture) và `99 Report` (liệt kê BLOCKED/NOT-RUN dưới dạng test skipped).
- Theo API: API1 15, API2 30, API3 57.
- Case quan sát (`gate: false`), case DD và case đang fail **không** nằm trong CI.
- Bộ đầy đủ vẫn là nguồn số liệu chính, chạy bằng `_tools/HW06/run_p05_official.ps1`.

Giới hạn:

- Tập CI không chứa các case khóa tài khoản dài (chờ khoảng 3 phút), vì những case đó đang fail do bug.
- Run CI mất khoảng 75 s Newman, cộng thời gian dựng môi trường.

## 4. Ba commit mẫu

Chat A push **từng commit một** và chờ Actions chạy xong mới push commit kế tiếp:

| # | Commit | Nội dung | Kỳ vọng | Kết quả local (mô phỏng) | Hash | Run GitHub Actions | Ảnh |
|---|---|---|---|---|---|---|---|
| C1 | `ci: newman github actions (all-pass sample)` | workflow + `ci/ci-cases.txt` (102 ID) + collection CI | **all-pass** | 102 case, 1758 assertion, 0 fail (16:48) | `544dfff` | run #1 **success** — [48034695998](https://github.com/datkrb/23120229-HW06-API/actions/runs/48034695998) (2026-12-08 16:57 +07, 1m 8s) | [run-1-C1-544dfff.png](../evidence/ci/run-1-C1-544dfff.png) |
| C2 | `ci: add one failing case API2-AI-003 (sample red run)` | thêm đúng 1 ID `API2-AI-003` + sinh lại collection CI | **đúng 1 case fail** | 103 case, 1780 assertion, 2 assertion fail cùng `API2-AI-003` (16:50) | `7ed9547` | run #2 **failure** — [48210775160](https://github.com/datkrb/23120229-HW06-API/actions/runs/48210775160) (2026-12-09 09:09 +07, 1m 9s): 681 request, 1780 assertion, **2 assertion fail đều thuộc `API2-AI-003`**; step "Chạy Newman" fail, artifact vẫn upload | [run-2-C2-7ed9547.png](../evidence/ci/run-2-C2-7ed9547.png) |
| C3 | `ci: restore green regression set` | bỏ ID đó, trở về như C1 | **khôi phục** (xanh) | giống C1 (tệp trùng byte) | `bcc09a6` | run #3 **success** — [48212277583](https://github.com/datkrb/23120229-HW06-API/actions/runs/48212277583) (2026-12-09 09:20 +07, 1m 0s) | [run-3-C3-bcc09a6.png](../evidence/ci/run-3-C3-bcc09a6.png) |

Vì sao chọn **API2-AI-003** làm case fail mẫu:

- Case này kiểm việc user hủy đơn đang `shipping`; đây là case gate, oracle là FR-10/FR-20.
- SUT trả 200 và đơn thành `canceled`, trong khi oracle là 400/409 và đơn giữ nguyên `shipping`. Đây là bug thật **BC-08**, fail ở cả 2 run P05.
- Case dựng fixture riêng (đơn mới) nên không ảnh hưởng case khác.
- Hai assertion fail cùng một case:
  - `B1 status ∈ [400,409] (nhận 200)`
  - `B1 RB GET /api/orders/O status = shipping (nhận canceled)`

## 5. Kết quả trên GitHub Actions

Nguồn: API công khai của GitHub (không token) — `actions/runs/<id>`, `/jobs`, `/artifacts`, `check-runs/<job>/annotations` (bản lưu `_tools/HW06/work/p08/`), ảnh chụp headless không đăng nhập (`evidence/ci/shots.json`), và số liệu Newman của run #2 do chat A đọc từ log job bằng token.

| Run | Commit | Kết luận | Job `newman` | Step fail | Artifact (kích thước) |
|---|---|---|---|---|---|
| #1 | `544dfff` | success | 09:57:33Z → 09:58:38Z | — | `newman-report-1` (1.83 MB) |
| #2 | `7ed9547` | **failure** | 02:09:38Z → 02:10:43Z | 8 "Chạy Newman (collection CI + env local)"; annotation "Process completed with exit code 1." | `newman-report-2` (1.87 MB) |
| #3 | `bcc09a6` | success | 02:20:34Z → 02:21:32Z | — | `newman-report-3` (1.83 MB) |

- Các step "Lưu log backend SUT", "Upload report Newman (artifact)", "Dừng backend SUT" đều **success ở cả run #2** → `if: always()` hoạt động.
- Run #2 khớp mô phỏng local trạng thái C2 (681 request, 1780 assertion, 2 assertion fail cùng case `API2-AI-003`, BC-08).
- Annotation cảnh báo chung cả 3 run: `actions/checkout@v4`, `setup-node@v4`, `upload-artifact@v4` nhắm Node.js 20 (đã bị ép chạy Node 24) — không ảnh hưởng kết quả; có thể nâng phiên bản action sau.
- Trang repo public: [evidence/repo/repo-public.png](../evidence/repo/repo-public.png).

**Giới hạn:** tải artifact (`/actions/artifacts/<id>/zip` → HTTP 401) và log job (`/jobs/<id>/logs` → 403) cần đăng nhập, nên B **không** tải được report HTML/JUnit của run; annotation công khai chỉ có "exit code 1", không nêu tên case. Việc "đúng 1 case fail = `API2-AI-003`" trên Actions dựa vào log job chat A đọc bằng token + mô phỏng local (`_tools/HW06/work/p06/p06-ci-c2-20261208-1650.*`). SV đăng nhập GitHub có thể tải artifact `newman-report-2` để xem `newman-ci.html`.

**Token trong report:** report Newman gốc (P05 và artifact CI) có JWT do SUT chạy localhost cấp (DB seed lại mỗi lần chạy, khóa ký nằm trong mã SUT công khai) — chat A quyết định giữ report gốc (2026-12-09); bằng chứng do B tự soạn (repro, ảnh issue) đều che token.

## 6. Bằng chứng local

- Report local: `_tools/HW06/work/p06/p06-ci-c1-20261208-1648.*` và `p06-ci-c2-20261208-1650.*`. Các tệp này ở thư mục công cụ, ngoài repo nộp.
- Script: `_tools/HW06/run_p06_ci_local.ps1`, mô phỏng CI theo trình tự reset SUT → Newman → kiểm header.
