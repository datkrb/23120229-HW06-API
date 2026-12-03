# Postman — HW06 (SV 23120229)

| Tệp | Nội dung |
|---|---|
| `HW06-23120229.postman_collection.json` | Collection v2.1. **Khung P01 do AI sinh** bằng `D:/KI7/testing/_tools/HW06/build_collection.js` từ `openapi/openapi.yaml`. Folder `00 Setup` (10 request, có vòng lặp), `API1 Login`, `API2 Cancel`, `API3 Admin status` (trống, test case thêm từ P02). |
| `local.postman_environment.json` | `baseUrl=http://localhost:3000`, `studentId=23120229`, tài khoản seed công khai của SUT (README SUT §1), `testPassword` cho user tự đăng ký (giá trị test local). Không có secret khác. |
| `data/*.template.csv` | Khung cột cho data-driven run (Collection Runner/Newman `-d`) — **chưa có dữ liệu test**. |

## Cơ chế dùng chung

- **Pre-request cấp collection**: `pm.request.headers.upsert({key: 'X-Student-Id', value: studentId})` cho mọi request + `console.log('[X-Student-Id] 23120229 | METHOD URL')` (để SV chụp Postman Console — đề §11).
- **Test cấp collection**: `[common] X-Student-Id header sent = 23120229` trên mọi response.
- **Biến collection**:
  - `schemas`: JSON Schema chuyển từ `components.schemas` của `openapi/openapi.yaml` (ErrorResponse, MessageResponse, RegisterResponse, LoginResponse, UserPublic, Product, CheckoutResponse, Order, AdminOrder, CartItem, ProductList, OrderList, AdminOrderList).
  - `oracle`: mã mong đợi. `SRS_*` lấy từ SRS; khóa `A*` là **phương án đề xuất chờ SV quyết định** (`openapi/openapi-audit.md` §B). Đổi giá trị **ở đây một chỗ** (hoặc trong generator rồi sinh lại) khi SV chọn khác.
  - `helpers`: mã JS dùng qua `const H = eval(pm.collectionVariables.get('helpers'));` — `H.expectSchema(name)`, `H.fixtureId(key)`, `H.requireFixture([keys])`, `H.uniqueEmail(tag)`, `H.getJSON`, `H.next`.
- **Fixture** (`00 Setup`): mỗi run tạo user A/B mới (email `hw06a.<runId>@hw06.test`), login A/B/admin, tạo 10 đơn của A và đưa tới trạng thái bằng API 3 theo cạnh hợp lệ FR-10: `api2_pending|confirmed|shipping|delivered|canceled`, `api3_…` tương tự. S10 đọc lại qua `GET /api/admin/orders`, đặt `ok` từng đơn và `fixtureOk`.
- **Blocked**: test case gọi `H.requireFixture(['api2_shipping'])` trong pre-request; nếu đơn fixture không ở đúng trạng thái (vd API 3 lỗi khi dựng), request bị `pm.execution.skipRequest()` và ghi vào biến `blocked` → báo cáo là **Blocked**, không phải Pass/Fail.

## Chạy

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File D:\KI7\testing\_tools\HW06\reset_sut.ps1 -Log reset-log.txt
npx newman run postman/HW06-23120229.postman_collection.json -e postman/local.postman_environment.json -r cli,htmlextra,json
```

Collection được sinh lại bằng generator — sửa trong Postman app cần đồng bộ lại vào generator (hoặc ghi chú) để không bị ghi đè.
