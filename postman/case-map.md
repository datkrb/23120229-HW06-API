# Bảng đối chiếu case → request → mã mong đợi (sinh tự động)

Sinh bởi `_tools/HW06/build_collection.js` (P05, AI). Cột **Mã** parse từ `expected_status` của `testcases/*.cases.json` (cột steps khi ES = "Như cột Bước"); 403L = 403|423|429 (A15). Cột **Nguồn** = nhãn bước dùng để tra; `exp:` = ngoại lệ ghi lý do. Case gate = không → mã chỉ ghi nhận ([OBS]). Bước `F` (fixture + pre-check) không chấm.

| Case | API | Bước | Request | Mã | Nguồn | Gate |
|---|---|---|---|---|---|---|
| API1-AI-001 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-AI-002 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-AI-003 | 1 | — | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-004 | 1 | 0 | `POST /api/login` | 401 | ES nhãn 0 | có |
| API1-AI-004 | 1 | 1 | `POST /api/login` | 401|400 | ES nhãn 1 | có |
| API1-AI-004 | 1 | 2 | `POST /api/login` | 401|400 | ES nhãn 2 | có |
| API1-AI-004 | 1 | 3 | `POST /api/login` | 401|400 | ES nhãn 3 | có |
| API1-AI-004 | 1 | 4 | `POST /api/login` | 401|400 | ES nhãn 4 | có |
| API1-AI-004 | 1 | 5 | `POST /api/login` | 401|400 | ES nhãn 5 | có |
| API1-AI-005 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-006 | 1 | — | `POST /api/login` | 400|401 | ES nhãn * | có |
| API1-AI-007 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-008 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-008 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-008 | 1 | #3 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-008 | 1 | #4 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-008 | 1 | #5 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-009 | 1 | — | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-010 | 1 | #1 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-010 | 1 | #2 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-010 | 1 | #3 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-010 | 1 | #4 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-011 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-012 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-013 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-013 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-013 | 1 | #3 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-014 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-015 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-016 | 1 | — | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-017 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-017 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-017 | 1 | #3 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-017 | 1 | #4 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-018 | 1 | — | `POST /api/login?email={{u_u18}}&password=Password123!` | 400 | ES nhãn * | có |
| API1-AI-019 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-019 | 1 | 2 | `POST /api/login` | 200 | ES nhãn 2 | có |
| API1-AI-019 | 1 | 3 | `POST /api/login` | 401 | ES nhãn 3 | có |
| API1-AI-019 | 1 | 4 | `POST /api/login` | 401 | ES nhãn 4 | có |
| API1-AI-019 | 1 | 5 | `POST /api/login` | 200 | ES nhãn 5 | có |
| API1-AI-019 | 1 | 6 | `POST /api/login` | 401 | ES nhãn 6 | có |
| API1-AI-020 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-020 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-AI-020 | 1 | 3 | `POST /api/login` | 401|403|423|429 | ES nhãn 3 | có |
| API1-AI-020 | 1 | 4 | `POST /api/login` | 403|423|429 | ES nhãn 4 | có |
| API1-AI-020 | 1 | 5 | `POST /api/login` | 403|423|429 | ES nhãn 5 | có |
| API1-AI-020 | 1 | 6 | `POST /api/login` | 403|423|429 | ES nhãn 6 | có |
| API1-AI-021 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-021 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-AI-021 | 1 | 3 | `POST /api/login` | 401|403|423|429 | ES nhãn 3 | có |
| API1-AI-021 | 1 | 4 | `POST /api/login` | 200 | ES nhãn 4 | có |
| API1-AI-021 | 1 | 5 | `POST /api/login` | 401 | ES nhãn 5 | có |
| API1-AI-021 | 1 | 6 | `POST /api/login` | 401 | ES nhãn 6 | có |
| API1-AI-021 | 1 | 7 | `POST /api/login` | 200 | ES nhãn 7 | có |
| API1-AI-022 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-022 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-AI-022 | 1 | 3 | `POST /api/login` | 400 | ES nhãn 3 | có |
| API1-AI-022 | 1 | 4 | `POST /api/login` | 200 | ES nhãn 4 | có |
| API1-AI-023 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | không |
| API1-AI-023 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | không |
| API1-AI-023 | 1 | 3 | `POST /api/login` | 400 | ES nhãn 3 | không |
| API1-AI-023 | 1 | 4 | `POST /api/login` | 401|403|423|429 | ES nhãn 4 | không |
| API1-AI-023 | 1 | 5 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API1-AI-024 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-024 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-AI-024 | 1 | 3 | `POST /api/login` | 401 | ES nhãn 3 | có |
| API1-AI-024 | 1 | 4 | `POST /api/login` | 200 | ES nhãn 4 | có |
| API1-AI-025 | 1 | 1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-025 | 1 | 2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-025 | 1 | 3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-025 | 1 | 4 | `POST /api/login` | 200 | ES nhãn 4 | có |
| API1-AI-025 | 1 | 5 | `POST /api/login` | 403|423|429 | ES nhãn 5 | có |
| API1-AI-026 | 1 | #1 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-026 | 1 | #2 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-026 | 1 | #3 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-026 | 1 | #4 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-027 | 1 | #1 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-027 | 1 | #2 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-028 | 1 | — | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-029 | 1 | #1 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-029 | 1 | #2 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-029 | 1 | #3 | `POST /api/login` | 401 | ES nhãn * | có |
| API1-AI-030 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-AI-030 | 1 | 2 | `POST /api/login` | 200 | ES nhãn 2 | có |
| API1-AI-031 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-031 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-032 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-032 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-033 | 1 | #1 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-033 | 1 | #2 | `POST /api/login` | 400 | ES nhãn * | có |
| API1-AI-034 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-AI-035 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-AI-036 | 1 | 1 | `POST /api/login` | 200 | ES nhãn 1 | có |
| API1-AI-036 | 1 | 2 | `GET /api/users/me` | 200|201|202|204 | ES nhãn 2 | có |
| API1-AI-037 | 1 | 1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-037 | 1 | 2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-037 | 1 | 3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-037 | 1 | 4 | `POST /api/login` | 403|423|429 | ES nhãn 4 | có |
| API1-AI-037 | 1 | 5 | `POST /api/login` | 403|423|429 | ES nhãn 5 | có |
| API1-AI-038 | 1 | 1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-038 | 1 | 2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-038 | 1 | 3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-038 | 1 | 4 | `POST /api/login` | 403|423|429 | ES nhãn 4 | có |
| API1-AI-038 | 1 | 5 | `POST /api/login` | 403|423|429 | ES nhãn 5 | có |
| API1-AI-039 | 1 | 1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-039 | 1 | 2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-039 | 1 | 3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-AI-039 | 1 | 4 | `POST /api/login` | 400|401|403|423|429 | exp: ES "4–5) 400, 401 hoặc 403L; không 200" — dấu phẩy là liệt kê lựa chọn, không phải theo bước | có |
| API1-AI-039 | 1 | 5 | `POST /api/login` | 400|401|403|423|429 | exp: như bước 4 | có |
| API1-AI-040 | 1 | 1 | `POST /api/login` | 200 | ES nhãn 1 | có |
| API1-AI-040 | 1 | 2 | `POST /api/login` | 200 | ES nhãn 2 | có |
| API1-AI-041 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-AI-042 | 1 | #1 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-042 | 1 | #2 | `POST /api/login` | 401|400 | ES nhãn * | có |
| API1-AI-043 | 1 | — | `POST /api/login` | 200 | ES nhãn * | không |
| API1-EXT-001 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | không |
| API1-EXT-001 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | không |
| API1-EXT-001 | 1 | 3 | `POST /api/login` | 401|403|423|429 | ES nhãn 3 | không |
| API1-EXT-001 | 1 | 4 | `POST /api/login` | 401 | ES nhãn 4 | không |
| API1-EXT-001 | 1 | 5 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API1-EXT-002 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-EXT-002 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-EXT-002 | 1 | 3 | `POST /api/login` | 400 | ES nhãn 3 | có |
| API1-EXT-002 | 1 | 4 | `POST /api/login` | 400 | ES nhãn 4 | có |
| API1-EXT-002 | 1 | 5 | `POST /api/login` | 400 | ES nhãn 5 | có |
| API1-EXT-002 | 1 | 6 | `POST /api/login` | 200 | ES nhãn 6 | có |
| API1-EXT-003 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-EXT-003 | 1 | 2 | `POST /api/login` | 401 | ES nhãn 2 | có |
| API1-EXT-003 | 1 | 3 | `POST /api/login` | 401|403|423|429 | ES nhãn 3 | có |
| API1-EXT-003 | 1 | 4 | `POST /api/login` | 403|423|429 | ES nhãn 4 | có |
| API1-EXT-003 | 1 | 5 | `POST /api/login` | 200 | ES nhãn 5 | có |
| API1-EXT-004 | 1 | La1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | La2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | La3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lb1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lb2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lb3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lc1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lc2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Lc3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Ld1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Ld2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | Ld3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | có |
| API1-EXT-004 | 1 | a | `POST /api/login` | 403|423|429 | ES nhãn a | có |
| API1-EXT-004 | 1 | b | `POST /api/login` | 200 | ES nhãn b | có |
| API1-EXT-004 | 1 | c | `POST /api/login` | 200 | ES nhãn c | có |
| API1-EXT-004 | 1 | d | `POST /api/login` | 200 | ES nhãn d | có |
| API1-EXT-005 | 1 | — | `POST /api/login` | 200 | ES nhãn * | có |
| API1-EXT-006 | 1 | 1 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API1-EXT-006 | 1 | 2 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API1-EXT-006 | 1 | 3 | `POST /api/login` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API1-EXT-007 | 1 | 1 | `POST /api/login` | 401 | ES nhãn 1 | có |
| API1-EXT-007 | 1 | 2 | `POST /api/login` | 401|400 | ES nhãn 2 | có |
| API1-EXT-008 | 1 | — | `POST /api/login` | 200 | ES nhãn * | không |
| API2-AI-001 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn * | có |
| API2-AI-002 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn * | có |
| API2-AI-003 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 400|409 | ES nhãn B1 | có |
| API2-AI-003 | 2 | B3 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn B3 | có |
| API2-AI-004 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 400|409 | ES nhãn * | có |
| API2-AI-005 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 400|409 | ES nhãn * | có |
| API2-AI-006 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B1 | có |
| API2-AI-006 | 2 | B3 | `PUT /api/orders/{{cO}}/cancel` | 400|409 | ES nhãn B3 | có |
| API2-AI-007 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B1 | có |
| API2-AI-007 | 2 | B3 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn B3 | có |
| API2-AI-008 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B1 | có |
| API2-AI-008 | 2 | B3 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn B3 | có |
| API2-AI-009 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 404|403 | ES nhãn B1 | có |
| API2-AI-009 | 2 | B3 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B3 | có |
| API2-AI-010 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 404|403 | ES nhãn * | có |
| API2-AI-011 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 404|403 | ES nhãn * | có |
| API2-AI-012 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn B1 | có |
| API2-AI-012 | 2 | B3 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B3 | có |
| API2-AI-013 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-014 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-015 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-016 | 2 | #1 | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-016 | 2 | #2 | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-017 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-018 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-019 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API2-AI-020 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-021 | 2 | — | `PUT /api/orders/abc/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-022 | 2 | — | `PUT /api/orders/0/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-023 | 2 | — | `PUT /api/orders/-1/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-024 | 2 | — | `PUT /api/orders/1.5/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-025 | 2 | — | `PUT /api/orders/{{cMax1}}/cancel` | 404 | ES nhãn * | có |
| API2-AI-027 | 2 | — | `PUT /api/orders/99999999999999999999/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-028 | 2 | — | `PUT /api/orders/0{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-029 | 2 | — | `PUT /api/orders//cancel` | 200 | ES nhãn * | không |
| API2-AI-030 | 2 | — | `PUT /api/orders/1%20OR%201%3D1/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-031 | 2 | — | `PUT /api/orders/{{cO}}%3B--/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-032 | 2 | — | `PUT /api/orders/0%20OR%20user_id%3D{{userBId}}/cancel` | 400|404 | ES nhãn * | có |
| API2-AI-033 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200|400 | ES nhãn * | có |
| API2-AI-034 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200|400 | ES nhãn * | có |
| API2-AI-035 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 404|403 | ES nhãn * | có |
| API2-AI-036 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-037 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-038 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn * | có |
| API2-AI-039 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 400 | ES nhãn * | có |
| API2-AI-040 | 2 | — | `GET /api/orders/{{cO}}` | 200|400|409 | ES nhãn * | không |
| API2-AI-041 | 2 | #1 | `POST /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-041 | 2 | #2 | `DELETE /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-041 | 2 | #3 | `GET /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-AI-042 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B1 | có |
| API2-AI-042 | 2 | B2 | `GET /api/orders/my-orders` | 200 | ES nhãn B2 | có |
| API2-AI-042 | 2 | B3 | `GET /api/admin/orders` | 200 | ES nhãn B3 | có |
| API2-AI-043 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API2-EXT-001 | 2 | a | `PUT /api/orders/{{cD2}}/cancel` | 404|403 | ES nhãn a | có |
| API2-EXT-001 | 2 | b | `PUT /api/orders/{{cX2}}/cancel` | 404|403 | ES nhãn b | có |
| API2-EXT-002 | 2 | 1 | `PUT /api/orders/{{cA}}/cancel` | 200 | ES nhãn 1 | có |
| API2-EXT-002 | 2 | 4 | `GET /api/orders/my-orders` | 200 | ES nhãn 4 | có |
| API2-EXT-003 | 2 | B1 | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn B1 | có |
| API2-EXT-003 | 2 | B3 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn B3 | có |
| API2-EXT-004 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 200 | ES nhãn * | có |
| API2-EXT-005 | 2 | — | `GET /api/admin/orders` | 200|400|409 | ES nhãn * | không |
| API2-EXT-006 | 2 | — | `PUT /api/orders/{{cO}}/cancel` | 401 | ES nhãn * | có |
| API3-AI-001 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-002 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-003 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-004 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-005 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-006 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-007 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-008 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-009 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-010 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-011 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-012 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-013 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-014 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-015 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-016 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-017 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-018 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-019 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-020 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-021 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-022 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-023 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-024 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-025 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn * | có |
| API3-AI-026 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 1 | có |
| API3-AI-026 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 2 | có |
| API3-AI-026 | 3 | 3 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 3 | có |
| API3-AI-027 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 1 | có |
| API3-AI-027 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 2 | có |
| API3-AI-028 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 1 | có |
| API3-AI-028 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 2 | có |
| API3-AI-028 | 3 | 3 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn 3 | có |
| API3-AI-028 | 3 | 4 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 4 | có |
| API3-AI-029 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn 1 | có |
| API3-AI-029 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 2 | có |
| API3-AI-030 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 1 | có |
| API3-AI-030 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 400|409 | ES nhãn 2 | có |
| API3-AI-030 | 3 | 3 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn 3 | có |
| API3-AI-031 | 3 | — | `PUT /api/admin/orders/{{cNx}}/status` | 404 | ES nhãn * | có |
| API3-AI-032 | 3 | — | `PUT /api/admin/orders/0/status` | 400|404 | ES nhãn * | có |
| API3-AI-033 | 3 | — | `PUT /api/admin/orders/-1/status` | 400|404 | ES nhãn * | có |
| API3-AI-034 | 3 | — | `PUT /api/admin/orders/1.5/status` | 400|404 | ES nhãn * | có |
| API3-AI-035 | 3 | — | `PUT /api/admin/orders/abc/status` | 400|404 | ES nhãn * | có |
| API3-AI-036 | 3 | — | `PUT /api/admin/orders/99999999999999999999/status` | 404|400 | ES nhãn * | có |
| API3-AI-037 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-038 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn 1 | có |
| API3-AI-038 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn 2 | có |
| API3-AI-039 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-040 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-041 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-042 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-043 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-044 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-045 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-046 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-047 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-048 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-049 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-050 | 3 | 1 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn 1 | có |
| API3-AI-050 | 3 | 2 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn 2 | có |
| API3-AI-051 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-052 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-053 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-054 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-055 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-056 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 403 | ES nhãn * | có |
| API3-AI-057 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 403 | ES nhãn * | có |
| API3-AI-058 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 403 | ES nhãn * | có |
| API3-AI-059 | 3 | #1 | `PUT /api/admin/orders/1%20OR%201%3D1/status` | 400|404 | ES nhãn * | có |
| API3-AI-059 | 3 | #2 | `PUT /api/admin/orders/1'--/status` | 400|404 | ES nhãn * | có |
| API3-AI-059 | 3 | #3 | `PUT /api/admin/orders/1%3B%20DROP%20TABLE%20orders/status` | 400|404 | ES nhãn * | có |
| API3-AI-060 | 3 | #1 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-060 | 3 | #2 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-060 | 3 | #3 | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | có |
| API3-AI-061 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-062 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-AI-063 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API3-AI-064 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | — | không chấm mã (bước dựng trạng thái/quan sát) | không |
| API3-AI-065 | 3 | — | `PUT /api/admin/orders/{{cNx}}/status` | 403 | ES nhãn * | có |
| API3-AI-066 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn * | có |
| API3-AI-067 | 3 | — | `GET /api/admin/orders` | 200 | ES nhãn * | có |
| API3-AI-068 | 3 | — | `GET /api/orders/{{cO}}` | 200 | ES nhãn * | có |
| API3-AI-069 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 400 | ES nhãn * | không |
| API3-AI-070 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 401 | ES nhãn * | có |
| API3-EXT-001 | 3 | a | `PUT /api/admin/orders/{{cA}}/status` | 400|409 | ES nhãn a | có |
| API3-EXT-001 | 3 | b | `PUT /api/admin/orders/{{cB}}/status` | 400|409 | ES nhãn b | có |
| API3-EXT-002 | 3 | B2 | `PUT /api/admin/orders/{{cO}}/status` | 403 | ES nhãn B2 | có |
| API3-EXT-002 | 3 | B4 | `PUT /api/admin/orders/{{cO}}/status` | 200 | ES nhãn B4 | có |
| API3-EXT-003 | 3 | — | `PUT /api/admin/orders/{{cO}}/status` | 403 | ES nhãn * | có |
| API3-EXT-004 | 3 | — | `PUT /api/admin/orders/{{cA}}/status` | 200|400 | ES nhãn * | có |
| API3-EXT-005 | 3 | — | `GET /api/admin/orders` | 200|400|409 | ES nhãn * | không |

## Data-driven

| Nhóm | Số dòng | Ghi chú |
|---|---|---|
| api1-email-format | 5 | API1-AI-004 bước 1–5: email sai định dạng; so msgOf với mốc email chưa đăng ký |
| api1-types | 12 | API1-AI-008 (kiểu email), 013 (kiểu password), 017 (kiểu body) |
| api1-wrong-password | 7 | API1-AI-010 (biên mật khẩu), 029 (SQLi password) — mỗi dòng một tài khoản mới |
| api1-sqli-email | 4 | API1-AI-026 SQLi ở email |
| api2-bad-id | 5 | API2-AI-021…024, 027: :id sai định dạng/biên (A5) |
| api3-bad-id | 8 | API3-AI-032…036 (:id biên/định dạng, A5), 059 (SQLi path) + SNAP |
| api3-status-domain | 14 | API3-AI-037…047, 060: status ngoài miền/sai hoa thường/sai kiểu — mỗi dòng một đơn pending mới, RB pending |
