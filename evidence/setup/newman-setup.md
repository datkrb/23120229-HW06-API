# HW06 P00 — Cài đặt và kiểm tra Newman

Ngày 2026-12-03, Asia/Saigon. Chat thực hiện B cài theo cho phép của SV (local trong `HW06/`, version cố định trong `package.json`).

| Mục | Giá trị | Lệnh kiểm chứng |
|---|---|---|
| Node / npm | v22.21.0 / 11.7.0 | `node --version`, `npm --version` |
| newman | **6.2.3** (`devDependencies`, exact) | `npx newman --version` → `6.2.3` |
| newman-reporter-htmlextra | **1.23.1** (exact) | `node -e "require('newman-reporter-htmlextra')"` → load được; dùng thật ở smoke run |
| Cài đặt | `npm install --save-exact` → "added 194 packages"; cảnh báo deprecated `uuid@8/9`, `@faker-js/faker@5.5.3` (phụ thuộc gián tiếp, không ảnh hưởng chạy) | `package-lock.json` commit cùng |

## Smoke run (kiểm hạ tầng, không phải test case nộp)

- Collection tạm `_tools/HW06/work/newman-smoke/smoke.postman_collection.json`: pre-request cấp collection `pm.request.headers.upsert({key:'X-Student-Id', value:'23120229'})` + `console.log`; 2 request (`GET /api/products`, `POST /api/login` seed user).
- Lệnh (09:33 +07:00): `npx newman run ../_tools/HW06/work/newman-smoke/smoke.postman_collection.json -r cli,htmlextra --reporter-htmlextra-export ../_tools/HW06/work/newman-smoke/smoke-report.html --verbose`
- Kết quả: 2 request, 2 pre-request script, **4 assertion, 0 failed**; console in `'X-Student-Id =', '23120229'` trước mỗi request; hostname `localhost:3000`; HTML report 65 KB tạo được.
- Output: `_tools/HW06/work/newman-smoke/newman-cli.txt`, `smoke-report.html` (JWT đã che sau khi chạy). Không đưa vào bộ nộp; report chính thức sẽ sinh ở bước Execute.
- Ảnh console pre-request (đề §11) phải do **SV tự chụp** khi chạy collection chính thức trong Postman — chưa có.
