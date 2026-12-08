# AI test generator — pseudocode của pipeline đã dùng thật ở HW06 (đề §7)

> Viết bởi chat thực hiện B (Claude Code, Opus 5.5) ở P06, 2026-12-08. Đây là mô tả **pipeline đã chạy thật** từ P00 đến P06,
> không phải thiết kế mới. Mỗi bước trỏ tới script/tệp có thật trong repo hoặc trong `_tools/HW06/` (thư mục công cụ ngoài repo nộp).
> Sơ đồ do SV tự vẽ theo `generator/diagram-brief.md`. Skill tái sử dụng: `skills/api-test-generation-postman/SKILL.md`.

## 0. Tổng quan (dạng danh sách — sơ đồ do SV vẽ, không vẽ ở đây)

1. **Input**: SRS, spec, OpenAPI đã audit, giả định A# đã được SV duyệt.
2. **AI, subagent cô lập** (P02, P04): 5 prompt nối tiếp — partition → state → security → schema → gộp case.
3. **Bảng Markdown bước 5** → `ai_draft_table_to_json.py` → `<api>-ai-draft.json` (không sửa ô).
4. **Audit** (AI đề xuất, người duyệt; P03, P04): từng case V / I / INC + assertion chung.
5. **Sửa + extend** → `testcases/<api>.cases.json` (15 trường; source `ai` / `ai-fixed` / `extended`).
6. **Generator collection** (P05): `build_collection.js` + `case_specs.js` + `postman_helpers.js` → collection Postman.
7. **Newman** (P05): 2 run chính thức, mỗi run reset SUT → report cli/htmlextra/json/junit.
8. **Triage** (`triage_p05.js`) → execution summary + bug candidate (người duyệt).
9. **CI** (P06): `ci/ci-cases.txt` (case gate pass ổn định) → collection CI → GitHub Actions.

## 1. Kiểu dữ liệu

```text
type OracleSource  = "FR-xx" | "SEC-0x" | "Spec §x" | "OpenAPI <schema>" | "A<n>"      # A<n> = giả định SV đã chấp nhận
type Inputs = {
  srs:        File   # eshop-sut/README.md (FR-01…FR-20, SEC-01…SEC-07)
  spec:       File   # eshop-sut/api_specification.md
  openapi:    File   # HW06/openapi/openapi.yaml — bản AI soạn, đã audit (openapi/openapi-audit.md: V/I/INC 36 phần tử)
  assumptions:File   # ai-draft/<api>/inputs/assumptions-accepted.md — trích §B A1–A15, BỎ cột "Thực tế probe"
  slideNotes: File   # docs/slide-notes.md — kỹ thuật kiểm thử của môn
}
type StepOutput = { step: 1..5, prompt: Text(verbatim), output: Markdown(verbatim), filesRead: Path[], startedAt, endedAt }
type DraftRow   = { id, technique, fr_sec, precondition, request, steps, expected_status, expected_body, oracle_source, priority }  # 10 cột bước 5
type AuditVerdict = "VALID" | "INVALID" | "INCOMPLETE"
type Case = DraftRow & {
  source: "ai" | "ai-fixed" | "extended",
  gate: bool,                 # false = case quan sát: chỉ ghi nhận, không chấm pass/fail
  audit_verdict: AuditVerdict | "",   # extended để trống
  change_note: Text,
  status: "active" | "dropped"
}                              # = 15 trường (testcases/*.cases.json)
type CaseFile  = { api, api_no, student_id, generated_by, base, audit, variables, common_assertions, summary, cases: Case[] }
type CaseSpec  = { id, steps: [{ lab, method, path, body?, auth?, exp?, expWhy?, obs? }], fixture?: FixtureKind }   # _tools/HW06/case_specs.js
type RunResult = { caseId, run1: "pass"|"fail"|"observed"|"blocked", run2: same, steps: [req → code (ms)], fails: Text[], causes: {Cxx: Text[]} }
type BugCandidate = { id: "BC-xx", api, violates: OracleSource[], severity, repro, expected, actual, evidence, cases: CaseId[] }
```

## 2. Pseudocode

```text
function GENERATE_FOR_API(api, inputs):                                  # P02 (API 1), P04 (API 2, API 3 song song)
    # --- 2.1 Cô lập: subagent ngữ cảnh trắng, chỉ được Read đúng 5 tệp trong Inputs -------------------------
    agent ← spawn_subagent(type="general-purpose", model="claude-opus-5-5", context=EMPTY)
    rules ← ISOLATION_RULES(allowRead = inputs, forbid = [server.js, mã SUT, evidence/, _tools/, kết quả probe/Newman,
                                                         HW05, postman/, openapi-audit.md gốc, tệp của API khác])
    steps ← []
    steps[1] ← agent.ask(rules + PROMPT_PARTITION(api))     # EP/BVA từng tham số: lớp V/I, đại diện, biên, oracle, precondition
    steps[2] ← agent.send(PROMPT_STATE(api))                 # FR-10/FR-20 (đơn) hoặc lockout FR-02 (login): bảng trạng thái × sự kiện,
                                                             # 0-switch/1-switch, read-back, fixture mỗi case, quy tắc BLOCKED
    steps[3] ← agent.send(PROMPT_SECURITY(api))              # SEC-01…07 × API, OWASP API Top 10 2023, kịch bản BOLA/JWT/injection/mass-assign
    steps[4] ← agent.send(PROMPT_SCHEMA(api))                # response × schema OpenAPI, bảng assertion contract, điểm chưa rõ (không tự quyết)
    steps[5] ← agent.send(PROMPT_MERGE(api, minCases=35))    # MỘT bảng 10 cột + thống kê + "Không đưa vào bảng"
    for s in steps: s.output ← extract_verbatim(agent.transcript)        # _tools/HW06/subagent_step_extract.py
                    save(ai-draft/<api>/step<k>-*.md, header + prompt + output)   # _tools/HW06/build_ai_draft_step.py (kiểm prompt gửi = prompt nhận)
    assert transcript.tool_use ⊆ { Read(f) | f ∈ inputs }                # bằng chứng cô lập ghi ở ai-draft/<api>/README.md
    draft ← ai_draft_table_to_json(steps[5].output, idPrefix)            # _tools/HW06/ai_draft_table_to_json.py — không sửa ô;
    assert draft.ids liên tục, không trùng, đủ 10 cột                    # nếu lỗi → step5b (chưa cần ở HW06)
    coverage_check(draft, steps[1..4])                                    # ai-draft/<api>/coverage-check.md: chỉ liệt kê khoảng trống
    return draft

function AUDIT_AND_EXTEND(api, draft):                                   # P03 (API 1), P04 (API 2, 3) — _tools/HW06/cases_pipeline.py
    for row in draft:
        v ← AI_PROPOSE_VERDICT(row, oracle = SRS ∪ spec ∪ OpenAPI ∪ A#)  # VALID | INVALID (oracle sai) | INCOMPLETE (thiếu assertion/fixture)
        row.fix ← AI_PROPOSE_FIX(row) if v ≠ VALID
        row.gate ← has_oracle(row) and not depends_on_unaccepted_reading(row)
    audit common assertions separately (vd E-01 body lỗi: A2 cho phép `error` HOẶC `message`)
    ▶ HUMAN REVIEW #2: SV duyệt audit (review/p03-*, p04-* checklist)
    cases ← [ apply(row) for row in draft ]   # source: ai (VALID) | ai-fixed (I/INC đã sửa) | status dropped nếu bỏ
    cases += EXTEND(api)                      # case AI bỏ sót; mỗi case có lý do "why missed" (testcases/<api>-extend-why-missed.md)
    write testcases/<api>.cases.json, .cases.md, audit/<api>-audit.md
    return cases

function BUILD_COLLECTION(caseFiles, specs):                             # P05 — _tools/HW06/build_collection.js
    for case in caseFiles where status == "active":
        codes[step] ← parseExpected(case.expected_status)                # mã mong đợi KHÔNG viết tay: parse nhãn B1:/1)/a), khoảng, danh sách;
                                                                         # "Như cột Bước" → đọc mũi tên → trong cột steps; 403L = 403|423|429 (A15)
        folder ← { F: fixture + pre-check (đơn đạt trạng thái nguồn? không → BLOCKED, skip),
                   B1..Bn: request theo case_specs.js, test = chk(codes, schema, read-back) }
        if not case.gate: assertions → [OBS] (chỉ ghi nhận) + tối thiểu không 5xx/không stack trace
    collection ← 00 Setup + API1/2/3 (mỗi case một sub-folder) + DD (data-driven, newman -d) + 99 Report (BLOCKED/NOT-RUN/thời gian)
    collection.prerequest ← upsert header X-Student-Id = 23120229 cho MỌI request + console.log           # đề §6.4, §11
    collection.test       ← assert header đã gửi; log "[X-Student-Id-SENT] … MAIN …" để đếm 100% request
    write postman/HW06-23120229.postman_collection.json, local env, data/*.json, case-map.md
    if exists(ci/ci-cases.txt): write postman/HW06-23120229.ci.postman_collection.json   # P06: 00 Setup + đúng các ID đó + 99 Report,
                                                                                          # folder case giống hệt bản đầy đủ

function EXECUTE_AND_TRIAGE():                                           # P05 — _tools/HW06/run_p05_official.ps1, triage_p05.js
    for i in 1..2: reset_sut(); newman run full -r cli,htmlextra,json,junit; check header (newman_report_check.js)
    for g in DD groups: newman run --folder "DD g" -d postman/data/g.json
    results ← triage(run1, run2)            # đọc bước chính từ dòng MAIN trong CLI log (JSON reporter ghi đè khi pm.sendRequest)
    for case in results where fail:
        classify as TEST_ERROR (script/fixture/oracle của ta sai) or SUT_BUG(cause Cxx)
        never change expected to match SUT; oracle unclear → "cần SV/chat A quyết"
    ▶ HUMAN REVIEW #3: SV/chat A duyệt phân loại, quyết các mục mở (P06: C11 giữ quan sát, A15 giữ 400, …)
    bugs ← group fails by cause → BC-01…BC-11 + repro (bug_repro_p05.js) + kiểm trùng HW05/issue repo
    ci ← [ c.id for c in results if c.gate and c.run1 == c.run2 == "pass" ]       # 102 case → ci/ci-cases.txt

function CI():                                                           # P06 — .github/workflows/newman-ci.yml
    on push / workflow_dispatch:
        checkout repo bài; checkout ttbhanh/eshop-sut@85af3ba → eshop-sut/
        node 22; (cd eshop-sut/backend; npm ci; node server.js &)  # DROP + seed DB khi khởi động
        wait :3000 ≤ 60 s else fail with backend log
        npm ci; newman run ci collection -e local env -r cli,htmlextra,junit,json  # exit ≠ 0 nếu có assertion fail → job đỏ
        always: upload reports/ci/ (html, xml, json, log backend) as artifact
```

## 3. Điểm con người duyệt (▶)

| # | Ở đâu | Người | Quyết gì |
|---|---|---|---|
| 1 | Sau audit OpenAPI (P01) | SV | Chấp nhận giả định oracle A1–A15 cho chỗ SRS/spec im lặng (SV chấp nhận cả 15, 2026-12-03) |
| 2 | Sau audit case (P03/P04) | SV | Duyệt V/I/INC, bản sửa, case extend, case nào là quan sát (`gate:false`) |
| 3 | Sau triage (P05) | SV + chat A | Phân loại Fail (SUT bug vs test error), bug candidate, mục "cần quyết" |
| 4 | Trước CI/push (P06) | chat A | Tập CI, prepush scan, push từng commit C1→C2→C3 |
| 5 | Trước đăng issue (P08) | SV | Chọn bug, kiểm trùng repo issue, ảnh |

## 4. Quy tắc oracle / quan sát / blocked

- **Oracle** chỉ từ SRS, spec, OpenAPI đã audit và giả định A# đã được SV chấp nhận. `server.js` và hành vi thật đo được (probe) **không** làm expected — chỉ dùng để biết contract kỹ thuật và để triage.
- **Quan sát** (`gate:false`, `[Quan sát]`): ý tưởng chưa có oracle. Chỉ kèm assertion tối thiểu (không 5xx, không lộ stack trace); kết quả ghi `observed`, không pass/fail. Kết quả quan sát có thể thành bug candidate nếu vi phạm một oracle khác (vd BC-11 lost update, chat A quyết giữ quan sát).
- **BLOCKED**: bước `F` dựng fixture rồi pre-check (đơn đúng trạng thái nguồn); sai → `skipRequest` các bước chính, ghi `[BLOCKED] <id>: <lý do>` vào 99 Report; không tính pass/fail. Bước sau một bước Fail trong chuỗi PATH → `[NOT-RUN]`.
- **Không đổi expected theo SUT.** Fail mà oracle rõ → SUT bug; oracle không rõ → mục cần quyết (không tự sửa).
- **Header** `X-Student-Id: 23120229` có trên 100% request (kể cả request phụ `pm.sendRequest`), đối chiếu số dòng log SENT với `run.stats.requests.total`.

## 5. Bài học

1. **Lỗi prompt bước 5 ở API 1 (P02):** prompt ghi "Case không có oracle thì không đưa vào bảng (để ở mục 3)". Hệ quả: các ý tưởng chưa có oracle bị loại khỏi bảng hoặc bị ép thành case có expected suy diễn (audit API 1: INVALID 2, INCOMPLETE 7; case 023 phải chuyển quan sát ở P03). Sửa ở P04 (API 2, 3): cho phép **case quan sát** `[Quan sát]` + "chưa có oracle", hoặc liệt kê ở "Không đưa vào bảng" kèm lý do; thêm yêu cầu fixture riêng từng case và quy tắc BLOCKED ngay từ bước 1–5.
2. **Assertion chung của bước 5 cũng phải audit** (E-01: bước 4 đã ghi mâu thuẫn U-01 nhưng bước 5 vẫn chấm theo `error` → Fail sai nếu SUT trả `message`).
3. **Cô lập phải có bằng chứng**: quét `tool_use` trong transcript, không tin lời tự khai. Bản trích giả định bỏ cột "Thực tế probe" để AI không thấy hành vi thật. Rò rỉ nhỏ còn lại (comment đầu `openapi.yaml`) được ghi nhận.
4. **Mã mong đợi phải parse từ case JSON**, không gõ lại trong collection — một nguồn sự thật; bảng `postman/case-map.md` để người đối chiếu. Override mã chỉ 1 chỗ, có lý do.
5. **Công cụ có giới hạn ẩn**: Newman 6.2.3 `pm.sendRequest` không trả promise; JSON reporter lặp/ghi đè execution khi có request phụ (→ đọc bước chính từ CLI log); PowerShell 5.1 `*>` ghi UTF-16; JSON report ~122 MB → nén `.json.gz`.
6. **CI chỉ chạy tập ổn định**: 59 Fail của bộ đầy đủ là bug thật của SUT, nên CI dùng 102 case gate pass cả 2 run làm regression; bộ đầy đủ vẫn chạy và báo cáo ở `results/`.

## 6. Bảng script thật

| Bước | Script / tệp | Vị trí |
|---|---|---|
| Trích output subagent nguyên văn | `subagent_step_extract.py`, `build_ai_draft_step.py` | `_tools/HW06/` |
| Bảng bước 5 → JSON | `ai_draft_table_to_json.py` | `_tools/HW06/` |
| Audit / fixed / extended | `cases_pipeline.py` + `build_api1_p03.py`, `build_api2_p04.py`, `build_api3_p04.py` | `_tools/HW06/` |
| Case JSON | `testcases/*.cases.json` (+ `.md`, `-extend-why-missed.md`) | repo |
| Collection | `build_collection.js`, `case_specs.js`, `postman_helpers.js` | `_tools/HW06/` |
| Kiểm OpenAPI | `check_openapi.js` | `_tools/HW06/` |
| Chạy + kiểm header | `run_p05_official.ps1`, `newman_report_check.js`, `reset_sut.ps1`, `run_p06_ci_local.ps1` | `_tools/HW06/` |
| Triage + repro | `triage_p05.js`, `bug_repro_p05.js` | `_tools/HW06/` |
| CI | `.github/workflows/newman-ci.yml`, `ci/ci-cases.txt` | repo |

> Giới hạn: `_tools/HW06/` không nằm trong repo nộp (root repo = `HW06/`); pseudocode này mô tả chúng bằng tên và vai trò.
