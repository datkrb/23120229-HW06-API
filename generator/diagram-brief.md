# Brief để SV tự vẽ sơ đồ AI test generator (đề §7, §11)

> Soạn bởi chat thực hiện B (AI), P06, 2026-12-08. Đây **chỉ là danh sách** thành phần, luồng và điểm duyệt.
> Theo đề §11, AI không vẽ sơ đồ: không có ảnh, Mermaid hay ASCII art ở đây. SV tự vẽ (draw.io, Excalidraw, giấy…)
> rồi lưu vào `generator/diagram.png`.

**Ảnh sơ đồ:** `generator/diagram.png` — **[SV VẼ]**

Chi tiết từng bước: `generator/pseudocode.md`.

## 1. Thành phần (gợi ý mỗi mục một khối)

| # | Thành phần | Loại | Tệp / công cụ thật |
|---|---|---|---|
| T1 | SRS + API spec | Đầu vào (tài liệu) | `eshop-sut/README.md`, `eshop-sut/api_specification.md` |
| T2 | OpenAPI đã audit | Đầu vào (tài liệu) | `openapi/openapi.yaml`, `openapi/openapi-audit.md` |
| T3 | Giả định oracle A1–A15 (SV đã chấp nhận) | Đầu vào (tài liệu) | `ai-draft/<api>/inputs/assumptions-accepted.md` |
| T4 | Subagent AI cô lập (ngữ cảnh trắng, chỉ đọc T1–T3 + slide notes) | Tác nhân AI | Claude Code subagent `general-purpose`, Opus 5.5 |
| T5 | 5 prompt nối tiếp: (1) partition EP/BVA → (2) state → (3) security → (4) schema → (5) gộp case | Quy trình AI | `ai-draft/<api>/step1…step5-*.md` |
| T6 | Bản AI đầu (bảng 10 cột → JSON) | Dữ liệu | `ai-draft/<api>/<api>-ai-draft.json`, `ai_draft_table_to_json.py` |
| T7 | Audit V / I / INC + sửa + extend | AI đề xuất, người duyệt | `audit/<api>-audit.md`, `cases_pipeline.py` |
| T8 | Case JSON (15 trường, `gate`, `status`) | Dữ liệu | `testcases/<api>.cases.json` |
| T9 | Generator collection (parse mã mong đợi, fixture F + BLOCKED, header X-Student-Id) | Script | `build_collection.js`, `case_specs.js`, `postman_helpers.js` |
| T10 | Collection đầy đủ + data-driven + collection CI | Dữ liệu | `postman/*.postman_collection.json`, `postman/data/` |
| T11 | Newman (2 run, reset SUT mỗi run) | Thực thi | `run_p05_official.ps1`, `reports/newman/` |
| T12 | SUT EShop (localhost:3000) | Hệ thống được kiểm thử | `eshop-sut/backend` |
| T13 | Triage (pass / fail / observed / blocked; SUT bug vs test error) | Script + người duyệt | `triage_p05.js`, `results/execution-summary.md` |
| T14 | Bug candidate + repro | Dữ liệu | `bugs/bug-candidates.md`, `evidence/p05/` |
| T15 | Tập CI (102 case gate pass cả 2 run) | Dữ liệu | `ci/ci-cases.txt` |
| T16 | GitHub Actions (dựng SUT, chạy Newman, upload artifact) | CI | `.github/workflows/newman-ci.yml` |
| T17 | Con người: SV, chat A điều phối | Người | — |

## 2. Luồng dữ liệu (mũi tên cần vẽ)

1. T1, T2, T3 → T4 (chỉ đọc; vẽ ranh giới "cô lập" quanh T4, ghi các tệp bị cấm: mã SUT, kết quả probe/Newman).
2. T4 chạy T5 theo thứ tự 1→2→3→4→5; output mỗi bước là input bước sau (cùng ngữ cảnh subagent).
3. T5 (bước 5) → T6 (chuyển bảng sang JSON, không sửa ô).
4. T6 → T7 → T8 (nhãn: `ai` / `ai-fixed` / `extended`, `dropped`).
5. T8 → T9 → T10 (nhãn: "mã mong đợi parse từ `expected_status`, không gõ tay").
6. T10 → T11 ⇄ T12 (request kèm `X-Student-Id`; response).
7. T11 → T13 → T14 (nhãn: "không đổi expected theo SUT").
8. T13 → T15 → T9 (generator đọc `ci/ci-cases.txt` để sinh collection CI) → T16 ⇄ T12 (SUT dựng trong runner).
9. Vòng phản hồi (nét đứt): T13 → T5 (bài học: sửa prompt bước 5 sau API 1); T7 → T2 (lỗi OpenAPI phát hiện khi audit → sửa `openapi.yaml`).

## 3. Điểm con người duyệt (đánh dấu nổi bật, vd hình thoi hoặc biểu tượng người)

| Điểm | Đặt giữa | Quyết định |
|---|---|---|
| H1 | T2/T3 → T4 | SV chấp nhận giả định A1–A15 |
| H2 | T7 → T8 | SV duyệt audit, bản sửa, case extend, case quan sát |
| H3 | T13 → T14 | SV/chat A duyệt phân loại Fail và mục cần quyết |
| H4 | T15 → T16 | Chat A chọn tập CI, kiểm an toàn, push |
| H5 | T14 → GitHub Issue | SV chọn bug đăng, kiểm trùng |

## 4. Chú thích nên có trên sơ đồ

- Ba trạng thái kết quả ngoài Pass/Fail: **Observed** (case quan sát, `gate:false`), **Blocked** (fixture/pre-check sai), **Not run** (bước sau bước Fail).
- Header `X-Student-Id: 23120229` trên mọi request (pre-request cấp collection).
- Số liệu: 174 case active (51/48/75) → 102 case trong CI; 59 Fail = 11 bug candidate.

## 5. Kiểm trước khi nộp (SV)

- [ ] Sơ đồ do SV tự vẽ, lưu `generator/diagram.png`.
- [ ] Có đủ T1–T17 (có thể gộp T6–T8, T13–T14), luồng 1–9 và H1–H5.
- [ ] Ranh giới cô lập của subagent và vòng phản hồi bài học được thể hiện.
