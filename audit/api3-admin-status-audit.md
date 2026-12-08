# Audit bản AI đầu — API 3 `PUT /api/admin/orders/:id/status`

Nhãn trong tệp này là **nháp do AI gắn** (chat B, Claude Code Opus 5.5, P04, log `EXEC-P04-001`). Quyết định cuối thuộc về SV.

| Mục | Nội dung |
|---|---|
| Đầu vào | `ai-draft/api3-admin-status/step5-test-cases.md` và `api3-ai-draft.json` (70 case `API3-AI-001…070`), không sửa |
| Oracle | SRS `eshop-sut/README.md` (FR-10, FR-12, FR-18, FR-08, SEC-02/03/05), spec §6.2, `openapi/openapi.yaml`, A1–A15 (SV chấp nhận 2026-12-03). Lệch implementation (`evidence/setup/api-contract.md` 6.9, 6.10, 6.11) là bug candidate — **không** hạ oracle |
| Tiêu chí | Như API 2: oracle đúng; fixture riêng + BLOCKED; thực thi được; đúng kỹ thuật; không trùng; assertion đủ mạnh; quan sát chỉ khi chưa có oracle; **đủ 25 cặp nguồn → đích** |
| Nhãn | **VALID** / **INVALID** (expected sai so với oracle) / **INCOMPLETE** (thiếu/yếu: bước kiểm, nguồn, gate) |

## 1. Thống kê nhãn (nháp)

| Nhãn | Số case | Tỉ lệ |
|---|---|---|
| VALID | 66 | 94.3% |
| INVALID | 0 | 0.0% |
| INCOMPLETE | 4 | 5.7% |
| **Tổng** | **70** | |

- Bỏ (`dropped`): 0. Quan sát (`gate: false`): 3 — 063, 064, 069. Gate: 67.
- Bản AI có 4 case `[Quan sát]`; audit nâng 065 lên gate (A3), giữ 063, 064, 069.
- Không có INVALID: mọi expected đều theo FR-10/FR-12/A#; không case nào hạ oracle theo hành vi SUT.

## 2. Đủ 25 cặp nguồn → đích (FR-10)

| Nguồn \ Đích | pending | confirmed | shipping | delivered | canceled |
|---|---|---|---|---|---|
| **pending** | 006 · 400 (A11) | **001 · 200** | 007 · 400/409 | 008 · 400/409 | **004 · 200** |
| **confirmed** | 009 · 400/409 | 010 · 400 (A11) | **002 · 200** | 011 · 400/409 | **005 · 200** |
| **shipping** | 012 · 400/409 | 013 · 400/409 | 014 · 400 (A11) | **003 · 200** | 015 · 400/409 (A10) |
| **delivered** | 016 · 400/409 | 017 · 400/409 | 018 · 400/409 | 019 · 400/409 | 020 · 400/409 |
| **canceled** | 021 · 400/409 | 022 · 400/409 | 023 · 400/409 | 024 · 400/409 | 025 · 400/409 |

- Mỗi cặp có case riêng, đơn riêng, RB trước (BLOCKED) và sau. Không cặp nào phải dùng "lý do thay case".
- 3 cặp trùng không kết thúc (006, 010, 014) chỉ nhận 400 theo đúng chữ của A11; 019/025 vừa trùng vừa từ trạng thái kết thúc nên nhận 409 (A9). Câu hỏi mở bước 2 (mở rộng 409 cho 006/010/014) để SV quyết — mặc định giữ.
- Thêm EXT-001: cặp `canceled → delivered/shipping` với đơn có lịch sử khác (C→X).

## 3. Assertion chung, fixture, OpenAPI — audit riêng, sửa toàn cục

| Thành phần | Nhãn | Lý do | Sửa |
|---|---|---|---|
| `AS-OK`/`AS-ERR` "C-02 tùy U-01", "C-06 tùy U-04" | **INCOMPLETE** | Để mở → hai người chạy có thể chấm khác nhau | Chốt: C-02 áp cả 200 (OpenAPI khai `application/json`); giữ C-06 (schema ErrorResponse đã audit P03) — nhất quán API 2 |
| Chuỗi PATH "chấm mọi bước, không BLOCKED" | **INCOMPLETE** | Không nói bước sau làm gì khi bước trước Fail; dựng F-P vẫn có thể lỗi | Bước F-P vẫn BLOCKED; bước sau bước Fail → Not run |
| "Header như #001/#031" | **INCOMPLETE** | Request không tự đứng riêng | Định nghĩa tường minh trong AS (precondition_rule) |
| Fixture F0 (checkout đủ `total_amount`, `shipping_address`), RB R1/R2, SNAP | VALID | Đúng spec §4.3, §6.2, OpenAPI | Giữ |
| Mã 409 | VALID ở case; lệch OpenAPI | U-02: API 3 không khai 409 dù A9 chấp nhận | Sửa `openapi.yaml`: khai 409 cho API 3 (commit `docs(openapi)` riêng) |

AS đã sửa ghi đầy đủ ở `testcases/api3-admin-status.cases.json` (`common_assertions`).

## 4. Bảng audit 70 case

| ID | Nhãn nháp | Lý do (thiếu/sai gì) | Nguồn | Hành động sửa | Gate / quan sát |
|---|---|---|---|---|---|
| API3-AI-001 | VALID | Cặp hợp lệ P→C → 200, RB = đích; fixture riêng + BLOCKED | FR-10, FR-18; spec §6.2; OpenAPI x-state-machine | Giữ nguyên | gate |
| API3-AI-002 | VALID | Cặp hợp lệ C→S → 200, RB = đích; fixture riêng + BLOCKED | FR-10, FR-18; spec §6.2; OpenAPI x-state-machine | Giữ nguyên | gate |
| API3-AI-003 | VALID | Cặp hợp lệ S→D → 200, RB = đích; fixture riêng + BLOCKED | FR-10, FR-18; spec §6.2; OpenAPI x-state-machine | Giữ nguyên | gate |
| API3-AI-004 | VALID | Cặp hợp lệ P→X → 200, RB = đích; fixture riêng + BLOCKED | FR-10, FR-18; spec §6.2; OpenAPI x-state-machine | Giữ nguyên | gate |
| API3-AI-005 | VALID | Cặp hợp lệ C→X → 200, RB = đích; fixture riêng + BLOCKED | FR-10, FR-18; spec §6.2; OpenAPI x-state-machine | Giữ nguyên | gate |
| API3-AI-006 | VALID | Cặp trùng P→P → 400 (chỉ 400 theo A11), RB giữ nguồn | A11; FR-10 | Giữ nguyên | gate |
| API3-AI-007 | VALID | Chuyển không có trong sơ đồ P→S (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-008 | VALID | Chuyển không có trong sơ đồ P→D (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-009 | VALID | Chuyển không có trong sơ đồ C→P (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-010 | VALID | Cặp trùng C→C → 400 (chỉ 400 theo A11), RB giữ nguồn | A11; FR-10 | Giữ nguyên | gate |
| API3-AI-011 | VALID | Chuyển không có trong sơ đồ C→D (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-012 | VALID | Chuyển không có trong sơ đồ S→P (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-013 | VALID | Chuyển không có trong sơ đồ S→C (nhảy cóc/quay lui) → 400 (409), RB giữ nguồn | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-014 | VALID | Cặp trùng S→S → 400 (chỉ 400 theo A11), RB giữ nguồn | A11; FR-10 | Giữ nguyên | gate |
| API3-AI-016 | VALID | Rời trạng thái kết thúc D→P → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-017 | VALID | Rời trạng thái kết thúc D→C → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-018 | VALID | Rời trạng thái kết thúc D→S → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-019 | VALID | Cặp trùng ở trạng thái kết thúc D→D → 400 (409), RB giữ nguồn | FR-10 final state; A11; A9 | Giữ nguyên | gate |
| API3-AI-020 | VALID | Rời trạng thái kết thúc D→X → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-021 | VALID | Rời trạng thái kết thúc X→P → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-022 | VALID | Rời trạng thái kết thúc X→C → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-023 | VALID | Rời trạng thái kết thúc X→S → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-024 | VALID | Rời trạng thái kết thúc X→D → 400 (409), RB giữ nguồn | FR-10 final state; A9 | Giữ nguyên | gate |
| API3-AI-025 | VALID | Cặp trùng ở trạng thái kết thúc X→X → 400 (409), RB giữ nguồn | FR-10 final state; A11; A9 | Giữ nguyên | gate |
| API3-AI-015 | INCOMPLETE | Expected đúng (S→X admin → 400/409 theo A10), nhưng nguồn oracle dẫn FR-20 — FR-20 là quy tắc **user** hủy trên mobile, không áp cho admin; nguồn sai làm SV hiểu nhầm căn cứ | A10; FR-10 sơ đồ; A9 | Sửa nguồn oracle: bỏ FR-20 | gate |
| API3-AI-026 | VALID | PATH-01 đường đầy đủ, RB sau mỗi bước; phủ 1-switch T1-T2, T2-T3 (quy tắc Not run bổ sung ở AS) | FR-10, FR-18; S06.1 tr.17–19 | Giữ nguyên | gate |
| API3-AI-027 | VALID | PATH-02 P→C→X; phủ 1-switch T1-T5 | FR-10 | Giữ nguyên | gate |
| API3-AI-028 | VALID | PATH-05: hủy `shipping` bị từ chối nhưng đơn vẫn giao được | A10; FR-10 | Giữ nguyên | gate |
| API3-AI-029 | VALID | PATH-06: nhảy cóc bị chặn, sau đó cạnh đúng chạy | FR-10; A9 | Giữ nguyên | gate |
| API3-AI-030 | INCOMPLETE | Không có RB(`pending`) trước bước đầu như mọi case khác → nếu fixture lệch thì không phân biệt được lỗi fixture với lỗi API (quy tắc BLOCKED không áp được) | Bước 2 §5.3 (BLOCKED); slide API tr.6, tr.9 | Thêm bước 0: RB(`pending`), sai → BLOCKED | gate |
| API3-AI-031 | VALID | Admin + id không tồn tại → 404, SNAP không đổi | A1; OpenAPI 404 | Giữ nguyên | gate |
| API3-AI-032 | VALID | `0` = LB−1 → 400 (404) | A5; OpenAPI `minimum: 1` | Giữ nguyên | gate |
| API3-AI-033 | VALID | `-1` → 400 (404) | A5 | Giữ nguyên | gate |
| API3-AI-034 | VALID | `1.5` → 400 (404) | A5; OpenAPI `type: integer` | Giữ nguyên | gate |
| API3-AI-035 | VALID | `abc` → 400 (404), C-07 trọng tâm | A5; A1 | Giữ nguyên | gate |
| API3-AI-036 | VALID | Số vượt phạm vi → {400, 404}, không 200/5xx — cả hai mã có căn cứ | A1; A5 | Giữ nguyên | gate |
| API3-AI-037 | VALID | Body/`status` `completed` ngoài enum → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-038 | VALID | Body/`status` sai hoa/thường (A11) → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1; A11 | Giữ nguyên | gate |
| API3-AI-039 | VALID | Body/`status` chuỗi rỗng → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-040 | VALID | Body/`status` chỉ khoảng trắng → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-041 | VALID | Body/`status` khoảng trắng đầu/cuối (enum so khớp chính xác) → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-042 | VALID | Body/`status` thiếu `status` → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-043 | VALID | Body/`status` number → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-044 | VALID | Body/`status` boolean → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-045 | VALID | Body/`status` null → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-046 | VALID | Body/`status` array (không được tự ép kiểu) → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-047 | VALID | Body/`status` object → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-048 | VALID | Body/`status` không có body → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-049 | VALID | Body/`status` JSON hỏng, C-07 trọng tâm → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-050 | VALID | Body/`status` JSON không phải object → 400, RB giữ `pending` | OpenAPI `StatusUpdateRequest`/enum; A1 | Giữ nguyên | gate |
| API3-AI-051 | VALID | Không token → 401, RB giữ | SEC-02; FR-12(1); A3 | Giữ nguyên | gate |
| API3-AI-052 | VALID | `Bearer ` rỗng → 401 | A3 | Giữ nguyên | gate |
| API3-AI-053 | VALID | Token rác → 401 | A3; A13 | Giữ nguyên | gate |
| API3-AI-054 | VALID | Token admin sai chữ ký → 401 | A3; A13 | Giữ nguyên | gate |
| API3-AI-055 | VALID | Token user sửa `role: admin` giữ chữ ký cũ → 401, tuyệt đối không 200 | SEC-03; A3; S11.1 tr.9 | Giữ nguyên | gate |
| API3-AI-056 | VALID | Token role user trên đơn của chính mình → 403, RB giữ (sở hữu không thay quyền admin) | FR-12(2); SEC-03; A3; OWASP API5 | Giữ nguyên | gate |
| API3-AI-057 | VALID | Token user, `shipping → canceled` → 403. Case có hai yếu tố sai (role và cạnh), nhưng A3 không điều kiện theo nội dung yêu cầu nên 403 vẫn xác định | FR-12; SEC-03; A3 | Giữ nguyên | gate |
| API3-AI-058 | VALID | Token user trên đơn của user khác → 403 | FR-12; SEC-03; A3 | Giữ nguyên | gate |
| API3-AI-059 | VALID | SQLi ở `:id` (3 payload) → 400 (404), SNAP giống hệt | SEC-05; A5; A1 | Giữ nguyên | gate |
| API3-AI-060 | VALID | Injection ở `status` (3 payload) → 400, payload không được lưu (C-16) | OpenAPI enum; A1; SEC-05; SEC-04 gián tiếp | Giữ nguyên | gate |
| API3-AI-061 | INCOMPLETE | AI để `total_amount` không đổi là quan sát (U-05), nhưng FR-08 quy định tổng tiền do backend tính và **không chấp nhận `total_amount` do client gửi lên** — admin cũng là client của API. Phần này đủ oracle để gate; chỉ phần chủ đơn (`user_id`) và `id` thừa là quan sát | FR-08; spec §6.2 (body chỉ `status`); A8; OWASP API3 | Gate thêm: RB `total_amount` == giá trị trước; giữ quan sát cho chủ đơn | gate |
| API3-AI-062 | VALID | Thiếu `Bearer` → 401 (định dạng FR-02). Oracle suy ra nhưng nhất quán với API 2 case 013 | FR-02; A3 | Giữ nguyên | gate |
| API3-AI-063 | VALID | Case quan sát đúng quy tắc: OpenAPI không khai 415, không A# nào nói về media type | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API3-AI-064 | VALID | Case quan sát đúng quy tắc (thiếu Content-Type) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API3-AI-065 | INCOMPLETE | AI để quan sát vì "thứ tự ưu tiên A3/A1", nhưng A3 (SV đã chấp nhận) không có điều kiện: token hợp lệ, role sai → 403. Trả 404 nghĩa là route admin tra đơn trước khi kiểm quyền → user thường dò được id đơn nào tồn tại (lộ thông tin, OWASP API5). Đủ oracle để gate | A3; FR-12(2); SEC-03 | Chuyển gate: 403, không 200/404 | gate |
| API3-AI-066 | VALID | `application/json; charset=utf-8` vẫn là media type JSON → 200 | OpenAPI requestBody `application/json` | Giữ nguyên | gate |
| API3-AI-067 | VALID | Contract read-back R1 (`AdminOrder`) — smoke-call cho fixture | OpenAPI `AdminOrder`; A8; slide API tr.8 | Giữ nguyên | gate |
| API3-AI-068 | VALID | Contract read-back R2 (`Order`). Không phải API 3 nhưng là oracle read-back của mọi case → kiểm một lần là hợp lý | OpenAPI `Order`; spec §4.5; A8 | Giữ nguyên | gate |
| API3-AI-069 | VALID | Case quan sát đúng quy tắc (body 1 MB, OWASP API4) | Chưa có oracle | Giữ nguyên, quan sát | quan sát |
| API3-AI-070 | VALID | `alg: none` + role admin → 401 (không phải JWT hợp lệ) | SEC-02; SEC-03; A3 | Giữ nguyên | gate |

## 5. Rủi ro thực thi (cho P05)

- **Oracle giữ theo FR-12/SEC-03/FR-10/A3.** Probe P00 cho thấy token role user đổi được trạng thái (6.9) và admin đưa được đơn `canceled` sang `delivered` (6.10); token rác trả 403 thay vì 401 (6.11). Dự kiến 056, 057, 058, 024, 053 và EXT-001…003 Fail — bug candidate, không hạ oracle.
- **Case token user (056–058, 065, EXT-002/003) có thể làm đổi trạng thái thật** nếu SUT có lỗi 6.9 → mỗi case một đơn riêng; RB sau ghi lại trạng thái thật.
- **R1 `GET /api/admin/orders` là oracle read-back chính**; SUT cho token user đọc được danh sách này (6.9) — không ảnh hưởng vì R1 luôn dùng `{adminToken}`.
- **Fixture F-C/F-S/F-D/F-X dùng chính API 3.** Nếu cạnh hợp lệ hỏng, các case phụ thuộc thành BLOCKED, lỗi chấm ở 001–005.
- **059 (`DROP TABLE`) chạy cuối**, sau đó reset SUT.
