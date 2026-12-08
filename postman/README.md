# Postman — HW06 (SV 23120229)

| Tệp | Nội dung |
|---|---|
| `HW06-23120229.postman_collection.json` | Collection v2.1 **do AI sinh** bằng `D:/KI7/testing/_tools/HW06/build_collection.js` (P01 khung, P05 case) từ `openapi/openapi.yaml` + `testcases/*.cases.json`. Folder: `00 Setup`, `API1 Login` (51 case), `API2 Cancel` (48 case active; 026 dropped), `API3 Admin status` (75 case), `DD Data-driven` (7 nhóm), `99 Report`. |
| `local.postman_environment.json` | `baseUrl=http://localhost:3000`, `studentId=23120229`, tài khoản seed công khai của SUT (README SUT §1), `testPassword` cho user tự đăng ký (giá trị test local). |
| `data/*.json`, `data/api2-bad-id.csv` | Dữ liệu data-driven, **sinh từ cùng spec + mã mong đợi trong case JSON** (thay `*.template.csv` P01). |
| `case-map.md` | Bảng đối chiếu case → request → mã mong đợi đã parse (nguồn nhãn bước). |
| `features.md` | Danh sách tính năng Postman/Newman đã dùng + bằng chứng (đề §14). |

## Sinh collection (một nguồn sự thật)

- **Mã mong đợi**: `build_collection.js` parse `expected_status` của từng case (theo nhãn bước `B1`, `1)`, `a)`, `1–5)`, danh sách theo thứ tự; "Như cột Bước" → đọc mũi tên `→` ở cột steps). `403L` = 403|423|429 (A15). Ngoại lệ ghi `exp` + lý do (chỉ API1-AI-039 bước 4–5). Không parse được mã cho bước có chấm → generator dừng lỗi.
- **Cách gửi request** (method/path/header/body/thứ tự bước): `_tools/HW06/case_specs.js` — vì cột request/steps là văn bản tự do. Generator kiểm mọi case `active` đều có spec và ngược lại.
- **Helper**: `_tools/HW06/postman_helpers.js` nhúng vào biến `helpers`.
- Sửa trong Postman app sẽ bị ghi đè khi sinh lại → sửa generator.

## Quy ước kết quả

- Tên request/test bắt đầu bằng ID case; `L` = `<ID> <bước>`.
- Case `gate: false`: test `[OBS] …` chỉ ghi giá trị (luôn pass); riêng "kiểm cứng" (không 5xx, không stack trace, điều kiện ghi trong case) có thể Fail.
- **BLOCKED**: bước `F` (API2/3) tạo đơn riêng cho case bằng `pm.sendRequest` (cart → checkout đủ `total_amount` + `shipping_address` → API 3 theo cạnh hợp lệ FR-10) rồi pre-check bằng `GET /api/admin/orders`; lỗi/sai trạng thái → `[BLOCKED]` (test skipped), các bước sau bỏ qua. API 1: đăng ký tài khoản lỗi → BLOCKED.
- **Not run**: chuỗi có `stop` (API3 PATH 026–030, API2 006–008, EXT-003) — bước sau một bước Fail bị bỏ qua, ghi `[NOT-RUN]` ở `99 Report`.
- Read-back: API 2 RB = `GET /api/orders/{id}` bằng token chủ đơn (+ RBA admin list khi case ghi); API 3 RB = R1 admin list + R2 chủ đơn.

## X-Student-Id

- Pre-request cấp collection gắn header cho mọi request chính; request phụ `pm.sendRequest` gắn trong `H.send()`.
- Mỗi request thực gửi in một dòng `[X-Student-Id-SENT] <sid> | MAIN|SIDE …`. `_tools/HW06/newman_report_check.js <report.json> 23120229 <cli.txt>` đối chiếu số dòng với `run.stats.requests.total` (JSON reporter không ghi header của request phụ và lặp execution khi có `pm.sendRequest` → script dedupe).

## Chạy

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File D:\KI7\testing\_tools\HW06\run_p05_official.ps1
```

Script: reset SUT → `newman run` cả collection (`-r cli,htmlextra,json,junit`) → kiểm header; lặp 2 lần; rồi 7 nhóm data-driven (`-d postman/data/<nhóm>.json --folder "DD <nhóm>"`). Report vào `reports/newman/p05-*-<stamp>.*`. Một run chính ≈ 5 phút (case khóa tài khoản chờ tới +90 s).
