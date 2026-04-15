---
name: "vnr-auto-pipeline"
description: >-
  Pipeline tự động từ spec → report: Plan → Tasks → QC → Implement → Unit Test →
  Arch + Sec Review (song song) → Run Tests → E2E → Report.
  Checkpoint confirm sau mỗi bước quan trọng.
argument-hint: "<feature-name> [--from=N]"
compatibility: "Requires spec-kit project structure with vnr-plugin/ directory"
user-invocable: true
disable-model-invocation: true
---

## User Input

```text
$ARGUMENTS
```

Parse `$ARGUMENTS` → lấy `<feature>` (bắt buộc) và `--from=N` (tuỳ chọn, default = 0).

---

## Cấu trúc source code

```
./HRM9/Main/Source/              # Backend — .NET Framework 4.6.2
├── Business/                    # Business logic, Domain models
├── Data/                        # EF6 Database-First, Repository, UnitOfWork
├── Infrastructure/              # Utilities, CalcEngine, Security
└── Presentation/                # MVC Web, API, ServiceCenter

./Frontend/                      # Frontend — Angular + Module Federation
├── src/                         # Shell app (host, port 4200)
├── projects/                    # Remote MFE apps (port 4201-4210)
└── e2e/                         # Playwright E2E tests
```

> **QUAN TRỌNG**: `./HRM9/` và `./Frontend/` là **2 codebase riêng biệt**.
> Mọi thao tác git phải **cd vào đúng thư mục** trước khi chạy.

---

## Nguyên tắc thực thi

- **Checkpoint**: Dừng và chờ user confirm `[yes]` trước khi sang bước tiếp theo tại các bước đánh dấu 🛑.
- **Skill tool**: Dùng cho các bước có sẵn command (vnr-plan, vnr-tasks, vnr-implement).
- **Agent tool**: Dùng `subagent_type: "general-purpose"` cho các bước cần agent chuyên dụng. Mỗi Agent prompt phải bắt đầu bằng việc đọc file agent tương ứng trong `vnr-plugin/agents/`.
- **Song song**: Steps 5+6 dispatch cả 2 Agent tool calls trong cùng 1 message.
- **Constitution**: `vnr-plugin/memory/constitution.md` là tài liệu quy tắc gốc — mọi agent phải tuân thủ.

---

## Agent Registry

| Step | Agent | File | Cách gọi |
|------|-------|------|----------|
| 1a | vnr-planner | `vnr-plugin/agents/vnr-planner.md` | Skill tool: `vnr-plan` |
| 1b | vnr-task-breaker | `vnr-plugin/agents/vnr-task-breaker.md` | Skill tool: `vnr-tasks` |
| 2a | vnr-qc-generator | `vnr-plugin/agents/vnr-qc-generator.md` | Agent tool |
| 2b | vnr-testcase-writer | `vnr-plugin/agents/vnr-testcase-writer.md` | Agent tool |
| 3 | vnr-developer | `vnr-plugin/agents/vnr-developer.md` | Skill tool: `vnr-implement` |
| 4 | vnr-test-engineer | `vnr-plugin/agents/vnr-test-engineer.md` | Agent tool |
| 5 | vnr-arch-reviewer | `vnr-plugin/agents/vnr-arch-reviewer.md` | Agent tool (song song) |
| 6 | vnr-sec-reviewer | `vnr-plugin/agents/vnr-sec-reviewer.md` | Agent tool (song song) |
| 7 | — | — | CLI: NUnit / npm test |
| 8 | — | — | CLI: npx playwright test |
| 9 | vnr-tech-writer | `vnr-plugin/agents/vnr-tech-writer.md` | Agent tool |

---

## Bước 0 — Validate & Khởi động

Nếu `--from=N` được truyền vào → bỏ qua validate, nhảy thẳng đến Step N.

```bash
# Kiểm tra spec tồn tại
ls specs/<feature>/spec.md

# Kiểm tra branch trong CẢ 2 codebase
cd ./HRM9 && rtk git branch --show-current
cd ./Frontend && rtk git branch --show-current
```

- Chưa có branch → tạo mới:
  ```bash
  cd ./HRM9 && git checkout -b feature/<feature>
  cd ./Frontend && git checkout -b feature/<feature>
  ```
- `specs/<feature>/plan.md` và `tasks.md` đã tồn tại → hỏi: "Plan & Tasks đã có. Bắt đầu từ Step 2? `[yes]` / `[chạy lại từ Step 1]`"

Hiển thị progress tracker:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 VNR AUTO-PIPELINE  [Feature: <feature>]
 Spec: specs/<feature>/spec.md
 BE: ./HRM9/  |  FE: ./Frontend/
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 ⬜ Step 1    Plan + Tasks
 ⬜ Step 2a   QC Generate (e2e stubs)
 ⬜ Step 2b   Testcase Writer (testcases.md)
 ⬜ Step 3    Implement
 ⬜ Step 4    Unit Test Write
 ⬜ Step 5+6  Arch Review + Security Review
 ⬜ Step 7    Run Tests
 ⬜ Step 8    E2E Automation
 ⬜ Step 9    Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Bắt đầu pipeline? [yes] / [no]
```

---

## Step 1 — Plan & Tasks 🛑

### 1a. Plan

```
Dùng Skill tool:
  skill: "vnr-plan"
  args: ""
```

Skill `vnr-plan` sẽ đọc `vnr-plugin/agents/vnr-planner.md` nội bộ, thực hiện:
- Đọc `specs/<feature>/spec.md` + standards + docs
- Sinh `plan.md`, `data-model.md`, `contracts/`, `research.md`

**Checkpoint nội bộ**: Khi vnr-plan hỏi approve → **dừng, chờ user**.
**Failure**: NEEDS CLARIFICATION không resolve → dừng pipeline.

### 1b. Tasks (sau khi plan được duyệt)

```
Dùng Skill tool:
  skill: "vnr-tasks"
  args: ""
```

Skill `vnr-tasks` sẽ đọc `vnr-plugin/agents/vnr-task-breaker.md` nội bộ, sinh `tasks.md`.

**Checkpoint**:

```
✅ Step 1 hoàn thành
  plan.md — [N phases] | data-model.md — [N entities/SP] | contracts: [N endpoints]
  tasks.md — [N tasks] ([N parallel groups])
→ Tiếp tục Step 2? [yes] / [xem plan/tasks trước] / [abort]
```

---

## Step 2 — QC Generate + Testcase Writer (SONG SONG) 🛑

Dispatch **cả 2 Agent tool calls trong cùng 1 message**:

### Step 2a — QC Generate (e2e stubs)

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-qc-generator.md

    FEATURE: <feature>

    ĐỌC SPEC:
    - specs/<feature>/spec.md
    - specs/<feature>/plan.md
    - specs/<feature>/contracts/api-commitments.md (nếu có)
    - vnr-plugin/standards/03-data-and-auth.md
    - vnr-plugin/standards/05-internal-fe-framework-and-flow.md

    CẤU TRÚC SOURCE: ./Frontend/ là codebase FE, e2e tests tại ./Frontend/e2e/

    THỰC HIỆN:
    1. Tạo specs/<feature>/test-scenarios.md:
       - Nhóm: Happy Path, Validation & Error, Authorization, Edge Cases
       - Format: Given/When/Then với TC-ID, Priority (High/Medium/Low), Role
    2. Tạo ./Frontend/e2e/<feature>.e2e.spec.ts:
       - test.todo() cho mỗi scenario, group bằng test.describe
       - Không implement body — chỉ stubs

    BÁO CÁO: số scenarios per nhóm, path 2 files.
```

### Step 2b — Testcase Writer

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-testcase-writer.md

    FEATURE: <feature>

    ĐỌC SPEC & PLAN:
    - specs/<feature>/spec.md
    - specs/<feature>/plan.md
    - specs/<feature>/tasks.md
    - specs/<feature>/contracts/api-commitments.md (nếu có)
    - specs/<feature>/ui-detail.md (nếu có)
    - vnr-plugin/standards/03-data-and-auth.md
    - vnr-plugin/standards/05-internal-fe-framework-and-flow.md

    THỰC HIỆN:
    Tạo specs/<feature>/testcases.md:
    - Testcase chi tiết cho manual testing (pre-condition, steps, expected, test data)
    - Phân loại theo module: API, UI, Authorization, Integration
    - Priority: P0 (Critical), P1 (High), P2 (Medium), P3 (Low)

    BÁO CÁO: số testcases per module, path file.
```

**Checkpoint** sau khi CẢ 2 hoàn thành:

```
✅ Step 2 hoàn thành
  Step 2a: test-scenarios.md — [N scenarios] (H High, M Medium, L Low)
           e2e stubs — [N test.todo()] in ./Frontend/e2e/<feature>.e2e.spec.ts
  Step 2b: testcases.md — [N testcases] (P0/P1/P2/P3)
→ Tiếp tục Step 3? [yes] / [review scenarios/testcases] / [abort]
```

---

## Step 3 — Implement 🛑

```
Dùng Skill tool:
  skill: "vnr-implement"
  args: ""
```

Skill `vnr-implement` sẽ đọc `vnr-plugin/agents/vnr-developer.md` nội bộ, thực hiện:
- Load tasks.md + plan.md + contracts/ + data-model.md
- Execute từng task theo phase, đánh dấu `[x]` khi done
- Dừng nếu non-parallel task fails

**Build fail** → dừng pipeline.

**Checkpoint**:

```
✅ Step 3 hoàn thành
  Tasks: X/N ✅ | Files: N created, N modified
  Build: ✅ OK
→ Tiếp tục Step 4? [yes] / [review code] / [abort]
```

---

## Step 4 — Unit Test Write

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-test-engineer.md

    FEATURE: <feature>

    CẤU TRÚC SOURCE:
    - ./HRM9/Main/Source/ = backend (.NET Framework 4.6.2)
    - ./Frontend/ = frontend (Angular)
    - E2E tests tại ./Frontend/e2e/

    ĐỌC SPEC & CODE:
    - specs/<feature>/test-scenarios.md
    - specs/<feature>/plan.md
    - specs/<feature>/contracts/api-commitments.md (nếu có)
    - Chạy: cd ./HRM9 && git diff --name-only HEAD~1 (xác định BE files)
    - Chạy: cd ./Frontend && git diff --name-only HEAD~1 (xác định FE files)

    THỰC HIỆN:
    1. BACKEND (NUnit): test per Service method
       - Output: ./HRM9/Main/Source/Tests/...
       - Happy path, validation fail, business rules, data access verify
    2. FRONTEND (Jasmine): test per Component + Service
       - Output: ./Frontend/projects/<remote-app>/**/*.spec.ts
       - Create, load on init, empty state, HTTP calls
    3. PLAYWRIGHT: implement body cho tất cả Happy Path (thay test.todo)
       - File: ./Frontend/e2e/<feature>.e2e.spec.ts
       - Giữ test.todo cho scenarios cần data phức tạp

    TARGET: coverage ≥ 80%
    KHÔNG modify source code — chỉ viết test files.
    BÁO CÁO: số test methods (BE / FE), số Playwright stubs implemented.
```

**Không checkpoint** — tự động chuyển sang Step 5+6.

```
✅ Step 4 hoàn thành
  BE: [N methods] | FE: [N specs] | Playwright: [X/Y Happy Path implemented]
→ Chuyển sang Step 5+6 (Review song song)...
```

---

## Step 5+6 — Arch Review + Security Review (SONG SONG) 🛑

Dispatch **cả 2 Agent tool calls trong cùng 1 message**:

### Agent 1 — Architecture Review

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-arch-reviewer.md

    FEATURE: <feature>

    ĐỌC BẮT BUỘC:
    - vnr-plugin/standards/02-architecture-and-structure.md
    - vnr-plugin/standards/04-internal-be-framework-and-flow.md
    - vnr-plugin/standards/05-internal-fe-framework-and-flow.md
    - specs/<feature>/contracts/api-commitments.md (nếu có)
    - vnr-plugin/memory/constitution.md

    SCOPE: git diff --name-only HEAD~1 → xác định BE/FE/full-stack.
    KHÔNG kết luận nếu chưa đọc ít nhất 1 file thay đổi.

    Chạy checklist từ agent file (15 checks BE + 12 checks FE).
    OUTPUT: Kết luận PASS ✅ / WARN ⚠️ / FAIL ⛔ + bảng findings.
```

### Agent 2 — Security Review

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-sec-reviewer.md

    FEATURE: <feature>

    ĐỌC BẮT BUỘC:
    - vnr-plugin/standards/03-data-and-auth.md
    - vnr-plugin/standards/04-internal-be-framework-and-flow.md
    - vnr-plugin/memory/constitution.md

    SCOPE: git diff --name-only HEAD~1 → xác định BE/FE/full-stack.
    KHÔNG kết luận nếu chưa đọc ít nhất 1 file thay đổi.

    Chạy checklist OWASP từ agent file (11 checks BE + 7 checks FE).
    OUTPUT: Kết luận PASS ✅ / WARN ⚠️ / FAIL ⛔ + bảng findings + OWASP ref.
```

**Checkpoint** sau khi CẢ 2 hoàn thành:

```
✅ Step 5+6 hoàn thành
  Architecture: ✅ PASS / ⚠️ WARN (N findings) / ⛔ FAIL (N critical)
  Security:     ✅ PASS / ⚠️ WARN (N findings) / ⛔ FAIL (N critical)

[Nếu FAIL] ⛔ Pipeline dừng. Cần fix trước khi tiếp tục.
  → [fix rồi chạy lại: /vnr-auto-pipeline <feature> --from=5] / [abort]

[Nếu PASS/WARN] → Tiếp tục Step 7? [yes] / [abort]
```

---

## Step 7 — Run Unit Tests 🛑

```bash
# Backend — NUnit (nếu có .cs changes)
BE_SCOPE=$(cd ./HRM9 && git diff --name-only HEAD~1)
if echo "$BE_SCOPE" | grep -q '\.cs$'; then
  cd ./HRM9 && rtk dotnet test --verbosity normal --logger "console;verbosity=normal"
fi

# Frontend — Jasmine (nếu có .ts changes)
FE_SCOPE=$(cd ./Frontend && git diff --name-only HEAD~1)
if echo "$FE_SCOPE" | grep -q '\.ts$'; then
  cd ./Frontend && rtk npm test -- --watch=false --browsers=ChromeHeadless
fi
```

Parse kết quả: Total / Passed / Failed / Skipped / Coverage.

**Điều kiện**:
- **PASS**: Failed = 0
- **FAIL**: Bất kỳ failure nào

```
✅ Step 7 hoàn thành
  Backend (NUnit): X passed
  Frontend (Jasmine): X passed

[Nếu FAIL] ⛔ Tests failed.
  → [fix rồi chạy lại: /vnr-auto-pipeline <feature> --from=7] / [abort]

[Nếu PASS] → Tiếp tục Step 8? [yes] / [abort]
```

---

## Step 8 — E2E Automation (Playwright)

```bash
# Health check backend
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:5001/health 2>/dev/null || echo "000")

if [ "$HTTP_CODE" != "200" ]; then
  echo "⚠️ Backend API chưa chạy (HTTP $HTTP_CODE). SKIP E2E — không FAIL pipeline."
  echo "Start bằng: cd ./HRM9 && dotnet run --project <ApiProject>"
else
  cd ./Frontend && rtk npx playwright test e2e/<feature>.e2e.spec.ts --reporter=list
fi
```

Parse: X passed, Y failed, Z skipped (test.todo = skipped).

**Không checkpoint** — tự động chuyển sang Step 9.

```
✅ Step 8 hoàn thành
  E2E: X passed, Y todo / ⚠️ tất cả stubs / ⛔ X failed / ⏭ SKIPPED (API down)
→ Chuyển sang Step 9 (Report)...
```

---

## Step 9 — Report

```
Dùng Agent tool:
  subagent_type: "general-purpose"
  prompt: |
    Đọc và tuân theo system prompt: vnr-plugin/agents/vnr-tech-writer.md

    FEATURE: <feature>

    CẤU TRÚC SOURCE:
    - ./HRM9/ = backend (.NET Framework 4.6.2)
    - ./Frontend/ = frontend (Angular)
    - Playwright screenshots: ./Frontend/test-results/ và ./Frontend/playwright-report/

    ĐỌC SPEC & ARTIFACTS:
    - specs/<feature>/spec.md
    - specs/<feature>/plan.md
    - specs/<feature>/test-scenarios.md
    - specs/<feature>/testcases.md (nếu có)
    - specs/<feature>/contracts/api-commitments.md (nếu có)

    DỮ LIỆU TỪ CÁC BƯỚC TRƯỚC (đã có trong context):
    - Step 5: Architecture Review verdict + findings
    - Step 6: Security Review verdict + findings
    - Step 7: Unit Test results (total, passed, failed)
    - Step 8: E2E results (passed, failed, todo)

    THỰC HIỆN:
    1. Tạo specs/<feature>/result/final-report.md
       - Summary table: Arch | Security | Unit Tests | E2E
       - Findings chi tiết từ mỗi review step
       - Files changed:
         cd ./HRM9 && git diff --stat HEAD~5
         cd ./Frontend && git diff --stat HEAD~5
       - Sign-off checklist

    2. Tạo specs/<feature>/result/user-guide.md
       - Tiếng Việt, hướng end-user
       - Menu path, chức năng, phân quyền, FAQ
       - Screenshots: từ ./Frontend/test-results/ (nếu có)

    BÁO CÁO: path 2 files, tóm tắt verdict tổng.
```

---

## Pipeline Complete

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 VNR AUTO-PIPELINE COMPLETE ✅  [Feature: <feature>]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 ✅ Plan + Tasks    ✅ QC + Testcases   ✅ Implement
 ✅ Unit Tests      ✅ Arch Review      ✅ Security
 ✅ Run Tests       ✅ E2E              ✅ Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Artifacts:
  specs/<feature>/result/final-report.md
  specs/<feature>/result/user-guide.md
  specs/<feature>/test-scenarios.md
  specs/<feature>/testcases.md

Next (commit riêng từng codebase):
  cd ./HRM9    && rtk git add . && rtk git commit -m "feat(<feature>): <mô tả BE>"
  cd ./Frontend && rtk git add . && rtk git commit -m "feat(<feature>): <mô tả FE>"
  → Tạo PR cho mỗi codebase: feature/<feature> → main
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Recovery — Chạy lại từ bước cụ thể

```
/vnr-auto-pipeline <feature> --from=2    ← từ QC Generate
/vnr-auto-pipeline <feature> --from=3    ← từ Implement
/vnr-auto-pipeline <feature> --from=5    ← từ Arch+Sec Review
/vnr-auto-pipeline <feature> --from=7    ← từ Run Tests
/vnr-auto-pipeline <feature> --from=9    ← chỉ Report
```

---

## Gate Summary (từ Constitution)

| Chuyển tiếp | Điều kiện |
|-------------|----------|
| Step 1 → 2 | plan.md + tasks.md được user approve |
| Step 2 → 3 | test-scenarios.md + testcases.md được user approve |
| Step 3 → 4 | Build thành công (0 error) |
| Step 4 → 5+6 | Tự động — không cần approve |
| Step 5+6 → 7 | Arch PASS + Security PASS (hoặc user override WARN) |
| Step 7 → 8 | Unit test 0 failures |
| Step 8 → 9 | Tự động — WARN nếu có failures |
| Step 9 → PR | Sign-off checklist đầy đủ |
