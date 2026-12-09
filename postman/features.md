# Tính năng Postman/Newman đã dùng — HW06 (SV 23120229)

Soạn bởi chat thực hiện B (AI) ở P05, 2026-12-08; P06 thêm dòng 22–24 (CI). Đề §6 (dùng càng nhiều càng tốt) và §14 (nộp danh sách). Cột "Bằng chứng" trỏ tới tệp trong repo; tính năng cloud (workspace, monitor, mock) **không dùng** theo quyết định SV 2026-12-08 (dòng 19–21). P08 điền kết quả CI.

| # | Tính năng | Dùng ở đâu | Bằng chứng |
|---|---|---|---|
| 1 | Collection v2.1 (import được vào Postman app) | `postman/HW06-23120229.postman_collection.json`: `00 Setup`, `API1 Login` (51 sub-folder case), `API2 Cancel` (48), `API3 Admin status` (75), `DD Data-driven` (7), `99 Report` | tệp collection; SV import: `review/p05-student-checklist.md` mục 1 |
| 2 | Folder / sub-folder + description | Mỗi case một sub-folder tên bắt đầu bằng ID; description ghi kỹ thuật, FR/SEC, oracle, gate, mã đã parse | description trong collection; `postman/case-map.md` |
| 3 | Environment | `local.postman_environment.json`: `baseUrl`, `studentId`, tài khoản seed công khai, `testPassword` | tệp environment; `-e` trong `reports/newman/p05-*.cli.txt` |
| 4 | Collection variables | `schemas`, `oracle`, `helpers`, token (`tokenAdmin`, `tokenU1`, `tokenB`), ngữ cảnh case `cx`, `blocked`, `notrun`, `caseTimes` | biến `variable` trong collection |
| 5 | Local/iteration variables | `pm.variables.set('ddRaw'/'ddPath')`, `pm.iterationData.get(...)` trong folder DD | request `DD …` |
| 6 | Pre-request script cấp collection | Gắn `X-Student-Id: 23120229` cho **mọi** request (`headers.upsert`) + `console.log` | event collection; ảnh Postman Console (SV chụp, `evidence/screenshots/postman-console-x-student-id.png`) |
| 7 | Test script cấp collection | `[common] X-Student-Id header sent` + log `[X-Student-Id-SENT] … MAIN …` | `reports/newman/p05-run*.json`, `.check.json` |
| 8 | Pre-request / test script cấp request | Dựng fixture, chờ khóa, assertion status/schema/body/read-back | collection |
| 9 | `pm.sendRequest` (request phụ trong script) | Fixture đơn (cart → checkout → API 3), đăng ký tài khoản, read-back R1/R2, SNAP, request song song (`Promise.all`) — luôn kèm `X-Student-Id`, log `[X-Student-Id-SENT] … SIDE …` | `_tools/HW06/postman_helpers.js` `send()`; `.check.json` (`sent_log_side`) |
| 10 | Thư viện dùng chung trong biến (eval) | `const H = eval(pm.collectionVariables.get('helpers'))` | `_tools/HW06/postman_helpers.js` |
| 11 | JSON Schema assertion (`pm.response.to.have.jsonSchema`) | Schema từ `openapi/openapi.yaml` (LoginResponse, Order, AdminOrderList, ErrorResponse…) | test `schema …` trong report |
| 12 | Chai assertion (`pm.expect`), `pm.test.skip` | Pass/Fail; `[BLOCKED]`/`[NOT-RUN]` thành test skipped | `99 Report`; report JSON (`skipped_assertions`) |
| 13 | Điều khiển luồng: `pm.execution.setNextRequest`, `pm.execution.skipRequest` | Vòng lặp Setup S07–S09; bỏ qua bước khi BLOCKED/Not run, bỏ qua folder DD khi không có data | `00 Setup`; `H.go()` |
| 14 | `setTimeout` trong script (chờ có kiểm soát) | Case khóa tài khoản: chờ tới t0+1…+90 s, ghi thời gian thật `[WAIT]` | `reports/newman/p05-run*.cli.txt` |
| 15 | Data-driven (Collection Runner / `newman -d`) + data file | 7 nhóm: `postman/data/*.json` (+ `api2-bad-id.csv`), 55 iteration | `reports/newman/p05-dd-*` |
| 16 | Newman CLI + reporter `cli`, `json`, `junit`, `htmlextra` | Run chính thức ×2 + 7 run DD | `reports/newman/p05-*.{cli.txt,json,xml,html}` |
| 17 | Console log (Postman Console / Newman CLI) | `[X-Student-Id]`, `[CASE-BEGIN/END]`, `[WAIT]`, `[BLOCKED]` | `.cli.txt` |
| 18 | Authorization qua header (no-auth + header tự đặt) | Biến thể token: thiếu, rỗng, sai scheme, sai chữ ký, giả payload, `alg: none` | request API2/API3 |
| 19 | Workspace (cloud) | — | **Không dùng** — SV quyết định 2026-12-08: không dùng Postman cloud; collection/env quản lý bằng Git (repo public) |
| 20 | Monitor (cloud) | — | **Không dùng** — SV quyết định 2026-12-08; SUT chạy localhost nên monitor cloud không gọi tới được; vai trò chạy định kỳ do GitHub Actions đảm nhận (dòng 22) |
| 21 | Mock server (cloud) | — | **Không dùng** — SV quyết định 2026-12-08; test chạy với SUT thật |
| 22 | CI: Newman trên GitHub Actions | `.github/workflows/newman-ci.yml` (push + workflow_dispatch): dựng SUT `ttbhanh/eshop-sut@85af3ba` trong runner, chạy collection CI 102 case (`postman/HW06-23120229.ci.postman_collection.json`, sinh từ `ci/ci-cases.txt`), job đỏ khi có assertion fail | `ci/ci-report.md`; run #1 success / #2 failure (1 case) / #3 success — `evidence/ci/*.png` |
| 23 | Reporter `junit` (JUnit XML cho CI) + upload artifact | CI xuất `reports/ci/newman-ci.xml` cùng html/json/log backend, upload `newman-report-<run>` với `if: always()` | workflow; artifact `newman-report-1/2/3` trên Actions; local `reports/newman/p05-*.xml` |
| 24 | Tập con collection cho regression (sinh tự động) | Generator lấy nguyên folder case theo danh sách ID → collection CI cùng assertion với bản đầy đủ | `_tools/HW06/build_collection.js`; `ci/ci-cases.txt` |
