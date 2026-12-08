# CI/CD report — Newman trên GitHub Actions (HW06, SV 23120229)

> Khung soạn bởi chat thực hiện B (AI), P06, 2026-12-08. Ô **[CHỜ A PUSH]** được điền sau khi chat A push từng commit và Actions chạy xong.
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

| # | Commit | Nội dung | Kỳ vọng | Kết quả local (mô phỏng) | Hash | Link run | Ảnh |
|---|---|---|---|---|---|---|---|
| C1 | `ci: newman github actions (all-pass sample)` | workflow + `ci/ci-cases.txt` (102 ID) + collection CI | **all-pass** (xanh) | 102 case, 1758 assertion, **0 fail**, 0 blocked, 672 request, 100% header (16:48) | xem checkpoint `EXEC-P06-001` | [CHỜ A PUSH] | [CHỜ A PUSH] |
| C2 | `ci: add one failing case API2-AI-003 (sample red run)` | thêm đúng 1 ID `API2-AI-003` + sinh lại collection CI | **đúng 1 case fail** (đỏ) | 103 case, 1780 assertion, **2 assertion fail, cùng 1 case `API2-AI-003`**, 0 blocked, 681 request, 100% header (16:50) | xem checkpoint | [CHỜ A PUSH] | [CHỜ A PUSH] |
| C3 | `ci: restore green regression set` | bỏ ID đó; `ci/ci-cases.txt` và collection CI trở về giống C1 | **khôi phục** (xanh) | giống C1 (tệp trùng từng byte) | xem checkpoint | [CHỜ A PUSH] | [CHỜ A PUSH] |

Vì sao chọn **API2-AI-003** làm case fail mẫu:

- Case này kiểm việc user hủy đơn đang `shipping`; đây là case gate, oracle là FR-10/FR-20.
- SUT trả 200 và đơn thành `canceled`, trong khi oracle là 400/409 và đơn giữ nguyên `shipping`. Đây là bug thật **BC-08**, fail ở cả 2 run P05.
- Case dựng fixture riêng (đơn mới) nên không ảnh hưởng case khác.
- Hai assertion fail cùng một case:
  - `B1 status ∈ [400,409] (nhận 200)`
  - `B1 RB GET /api/orders/O status = shipping (nhận canceled)`

## 5. Kết quả trên GitHub Actions

[CHỜ A PUSH]: thời gian chạy, số request/assertion, số fail lấy từ log Actions, link artifact, ảnh trang run (SV hoặc B chụp ở bước sau).

## 6. Bằng chứng local

- Report local: `_tools/HW06/work/p06/p06-ci-c1-20261208-1648.*` và `p06-ci-c2-20261208-1650.*`. Các tệp này ở thư mục công cụ, ngoài repo nộp.
- Script: `_tools/HW06/run_p06_ci_local.ps1`, mô phỏng CI theo trình tự reset SUT → Newman → kiểm header.
