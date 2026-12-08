# P04 — Checklist cho sinh viên (23120229): API 2 `PUT /api/orders/:id/cancel`, API 3 `PUT /api/admin/orders/:id/status`

**Đây là việc của SV.** AI (chat B) chỉ soạn nháp: nhãn audit, bản sửa, case mở rộng, "vì sao AI bỏ sót". SV tự đánh dấu `[x]` và ghi quyết định; AI không tick thay.

Tệp cần đọc:
- API 2: `audit/api2-cancel-audit.md`, `testcases/api2-cancel.cases.md`, `testcases/api2-cancel-extend-why-missed.md`, bản AI đầu `ai-draft/api2-cancel/step5-test-cases.md`
- API 3: `audit/api3-admin-status-audit.md` (§2 bảng 25 cặp), `testcases/api3-admin-status.cases.md`, `testcases/api3-admin-status-extend-why-missed.md`, bản AI đầu `ai-draft/api3-admin-status/step5-test-cases.md`
- OpenAPI: `openapi/openapi-audit.md` §F

## (a) API 2 — duyệt nhãn audit

Tổng: 49 case (ai 37, ai-fixed 6, extended 6; gate 39, quan sát/bỏ 10). Dưới đây là case không VALID hoặc không gate:

| ID | Nhãn nháp AI | Gate | Thay đổi | SV: đồng ý / khác (ghi nhãn + lý do) |
|---|---|---|---|---|
| API2-AI-007 | INCOMPLETE | gate | Thêm RB(`canceled`) ngay sau B1; RB sai → FAIL ở bước API 2, không chạy B3 | |
| API2-AI-008 | INCOMPLETE | gate | Thêm RB(`canceled`) ngay sau B1 | |
| API2-AI-011 | INCOMPLETE | gate | Chuyển thành gate: 404 (chấp nhận 403); RBA giữ `shipping` | |
| API2-AI-019 | INCOMPLETE | gate | Chuyển thành gate: 401, RB giữ `pending` | |
| API2-AI-020 | VALID | quan sát | Giữ nguyên | |
| API2-AI-026 | INVALID | bỏ | Bỏ (`dropped`); biên dưới giữ ở 022, các nhánh đã có case riêng | |
| API2-AI-027 | INCOMPLETE | gate | Chuyển thành gate: 400 hoặc 404 | |
| API2-AI-028 | VALID | quan sát | Giữ nguyên | |
| API2-AI-029 | VALID | quan sát | Giữ nguyên | |
| API2-AI-036 | VALID | quan sát | Giữ nguyên | |
| API2-AI-037 | VALID | quan sát | Giữ nguyên | |
| API2-AI-040 | VALID | quan sát | Giữ nguyên | |
| API2-AI-041 | VALID | quan sát | Giữ nguyên | |
| API2-AI-043 | VALID | quan sát | Giữ nguyên | |

- [ ] Fixture: đồng ý sửa body checkout đủ `total_amount` + `shipping_address` (spec §4.3) (`audit/api2-cancel-audit.md` §2).
- [ ] Đồng ý bỏ 026 (đơn id `1`, expected nhiều nhánh) — hoặc giữ: ______
- [ ] Đồng ý nâng 011, 019, 027 từ quan sát lên gate (A4; SEC-02/A3; A1/A5): ______
- [ ] Đã xem các case VALID còn lại; ghi case không đồng ý: ______

## (b) API 2 — duyệt case mở rộng

| ID | Kỹ thuật | Gate | SV: giữ / sửa / bỏ |
|---|---|---|---|
| API2-EXT-001 | Security+State | gate | |
| API2-EXT-002 | State+Security | gate | |
| API2-EXT-003 | State | gate | |
| API2-EXT-004 | EP | gate | |
| API2-EXT-005 | State+Security | quan sát | |
| API2-EXT-006 | Security | gate | |

## (c) API 3 — duyệt nhãn audit

Tổng: 75 case (ai 66, ai-fixed 4, extended 5; gate 71, quan sát/bỏ 4).

| ID | Nhãn nháp AI | Gate | Thay đổi | SV: đồng ý / khác (ghi nhãn + lý do) |
|---|---|---|---|---|
| API3-AI-015 | INCOMPLETE | gate | Sửa nguồn oracle: bỏ FR-20 | |
| API3-AI-030 | INCOMPLETE | gate | Thêm bước 0: RB(`pending`), sai → BLOCKED | |
| API3-AI-061 | INCOMPLETE | gate | Gate thêm: RB `total_amount` == giá trị trước; giữ quan sát cho chủ đơn | |
| API3-AI-063 | VALID | quan sát | Giữ nguyên | |
| API3-AI-064 | VALID | quan sát | Giữ nguyên | |
| API3-AI-065 | INCOMPLETE | gate | Chuyển gate: 403, không 200/404 | |
| API3-AI-069 | VALID | quan sát | Giữ nguyên | |

- [ ] **25 cặp nguồn → đích:** kiểm bảng `audit/api3-admin-status-audit.md` §2 (001–025, mỗi cặp một case).
- [ ] Câu hỏi mở bước 2 (AI): ba cặp trùng 006/010/014 chỉ nhận 400 (A11) hay nhận thêm 409? Mặc định giữ 400: ______
- [ ] Chốt AS: C-02 áp cho 200, giữ C-06; chuỗi PATH bước sau Fail → Not run (audit §3): ______
- [ ] Đã xem các case VALID; ghi case không đồng ý: ______

## (d) API 3 — duyệt case mở rộng

| ID | Kỹ thuật | Gate | SV: giữ / sửa / bỏ |
|---|---|---|---|
| API3-EXT-001 | State | gate | |
| API3-EXT-002 | Security+State | gate | |
| API3-EXT-003 | Security | gate | |
| API3-EXT-004 | Security+EP | gate | |
| API3-EXT-005 | State+Security | quan sát | |

## (e) Chung

- [ ] Đồng ý sửa `openapi.yaml` F1 (API 2 khai 403/409) và F2 (API 3 khai 409) (`openapi/openapi-audit.md` §F).
- [ ] Expected của case mở rộng theo SRS/spec/A#, không theo hành vi SUT. API2-EXT-003 và API3-EXT-001 được **chọn** nhờ rủi ro trong `evidence/setup/api-contract.md` (6.10) — SV kiểm lại expected vẫn theo FR-10.
- [ ] Viết lại "vì sao AI bỏ sót" của API 2, API 3 theo lời mình (báo cáo §6.3, AI critique).
- [ ] Lưu ý critique: prompt bước 5 ở P04 cho phép case `[Quan sát]` (khác API 1). Kết quả: AI không còn loại ý tưởng, nhưng lại để quan sát cả case đã có oracle trong A# (API 2: 011, 019, 027; API 3: 065, phần `total_amount` của 061).
- [ ] (Tùy) Tự thêm ít nhất một case của chính mình cho mỗi API.

## (f) Mục còn mở từ trước

- [ ] Checklist P03 `review/p03-student-checklist.md` chưa tick.
- [ ] P01: ảnh Postman Console có `X-Student-Id`; quyết định Postman cloud; xác nhận không trùng API trong nhóm.
