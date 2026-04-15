---
name: "vnr-customize"
description: "Tùy chỉnh hoặc tạo mới skill/agent bằng cách override plugin defaults vào project scope (thư mục .claude)."
argument-hint: "<action> <type> [name]  (vd: 'override skill vnr-plan', 'new agent vnr-reviewer')"
compatibility: "Requires vnr-plugin installed in the project"
metadata:
  author: "vnr-plugins"
  source: "skills/vnr-customize"
user-invocable: true
---

## User Input

```text
$ARGUMENTS
```

Bạn **PHẢI** xem xét input của người dùng trước khi tiếp tục (nếu không rỗng).

---

## Hằng số

```
PLUGIN_SKILLS_DIR    = vnr-plugin/skills
PLUGIN_AGENTS_DIR    = vnr-plugin/agents
PLUGIN_COMMANDS_DIR  = vnr-plugin/commands
PROJECT_SKILLS_DIR   = .claude/skills
PROJECT_AGENTS_DIR   = .claude/agents
PLUGIN_SCRIPTS_DIR   = vnr-plugin/scripts

PROTECTED_SKILLS = ["vnr-wiki", "vnr-wiki-sync"]

KNOWN_SKILLS = [
  "vnr-analyze", "vnr-auto-pipeline", "vnr-checklist", "vnr-clarify",
  "vnr-constitution", "vnr-context-retrieval", "vnr-customize",
  "vnr-implement", "vnr-plan", "vnr-qc-assistant", "vnr-run-e2e",
  "vnr-run-testcases", "vnr-specify", "vnr-tasks", "vnr-wiki", "vnr-wiki-sync"
]

KNOWN_COMMANDS = [
  "vnr-analyze", "vnr-checklist", "vnr-clarify", "vnr-constitution",
  "vnr-implement", "vnr-plan", "vnr-specify", "vnr-tasks"
]

KNOWN_AGENTS = [
  "vnr-arch-reviewer", "vnr-developer", "vnr-planner",
  "vnr-qc-assistant", "vnr-qc-generator", "vnr-sec-reviewer",
  "vnr-task-breaker", "vnr-tech-writer", "vnr-test-engineer", "vnr-testcase-writer"
]
```

---

## Phase 1 — Parse & Validate Input

Parse `$ARGUMENTS` để lấy 3 thành phần:

| Thành phần | Giá trị | Mặc định |
|------------|---------|----------|
| **action** | `new` hoặc `override` | _(hỏi nếu thiếu)_ |
| **type** | `skill`, `agent`, hoặc `command` | _(hỏi nếu thiếu)_ |
| **name** | Tên có hoặc không có prefix `vnr-` | _(hỏi nếu thiếu)_ |

**Quy tắc parse:**
- Chấp nhận thứ tự linh hoạt: `override skill vnr-plan`, `skill override vnr-plan`
- Normalize tên: đảm bảo có prefix `vnr-` (ví dụ: `plan` → `vnr-plan`)
- Chấp nhận synonym: `update`/`edit`/`modify` → `override`; `create`/`add` → `new`

**Nếu thiếu thành phần, vào chế độ tương tác:**

1. Nếu thiếu **action**:
   ```
   Bạn muốn làm gì?
   [1] Override một skill/agent/command hiện có (tùy chỉnh plugin defaults)
   [2] Tạo mới một skill/agent
   ```

2. Nếu thiếu **type**:
   ```
   Bạn muốn tùy chỉnh loại nào?
   [1] Skill (gọi từ pipeline tự động)
   [2] Agent (system prompt chuyên dụng)
   [3] Command (slash command — vd: /vnr-plan, /vnr-tasks)
   ```

3. Nếu thiếu **name** cho **override**, liệt kê các item có thể override.

---

## Phase 2 — Validation

### 2.1 Kiểm tra protected

Nếu `name` thuộc PROTECTED_SKILLS (`vnr-wiki` hoặc `vnr-wiki-sync`):

```
⛔ Không thể tùy chỉnh "${name}".

vnr-wiki và vnr-wiki-sync là các skill hệ thống quản lý knowledge base wiki.
Tùy chỉnh chúng có thể làm hỏng pipeline đồng bộ wiki.

Nếu cần thay đổi hành vi wiki, hãy:
- Cập nhật nội dung docs/wiki/ trực tiếp
- Tạo skill bổ sung mới thay thế
```

**Dừng thực thi.**

### 2.2 Kiểm tra source tồn tại (cho override)

- **Skill**: Kiểm tra `{PLUGIN_SKILLS_DIR}/{name}/SKILL.md`
- **Agent**: Kiểm tra `{PLUGIN_AGENTS_DIR}/{name}.md`
- **Command**: Kiểm tra `{PLUGIN_COMMANDS_DIR}/{name}.md`

### 2.3 Kiểm tra xung đột tên (cho new)

Kiểm tra `{PROJECT_SKILLS_DIR}/{name}/SKILL.md` hoặc `{PROJECT_AGENTS_DIR}/{name}.md` đã tồn tại chưa.

### 2.4 Kiểm tra naming convention (cho new)

- Tên phải bắt đầu bằng `vnr-`
- Chỉ dùng chữ thường, số, dấu gạch ngang
- Không trùng với KNOWN_SKILLS hoặc KNOWN_AGENTS

---

## Phase 3 — Thực hiện Create/Override

### 3.1 Tạo thư mục đích

```bash
mkdir -p {PROJECT_SKILLS_DIR}/{name}   # for skills
mkdir -p {PROJECT_AGENTS_DIR}          # for agents
```

### 3.2 Override một Skill

1. Đọc source skill: `{PLUGIN_SKILLS_DIR}/{name}/SKILL.md`
2. Tạo file project-scope: `{PROJECT_SKILLS_DIR}/{name}/SKILL.md`
3. Thêm trường `customization` vào frontmatter:
   ```yaml
   customization:
     source: "vnr-plugin/skills/{name}/SKILL.md"
     type: "skill-override"
     created: "{YYYY-MM-DD}"
   ```
4. Báo cáo kết quả.

### 3.3 Override một Agent

1. Đọc source agent: `{PLUGIN_AGENTS_DIR}/{name}.md`
2. Tạo file project-scope: `{PROJECT_AGENTS_DIR}/{name}.md`
3. Thêm trường `customization` vào frontmatter.
4. **Lưu ý**: Skills tham chiếu agent vẫn trỏ đến path plugin — cần override cả skill để cập nhật path.

### 3.4 Override một Command

1. Đọc source command: `{PLUGIN_COMMANDS_DIR}/{name}.md`
2. Tạo file project-scope: `.claude/commands/{name}.md`
3. Thêm trường `customization` vào frontmatter.

### 3.5 Tạo mới Skill

Tạo `{PROJECT_SKILLS_DIR}/{name}/SKILL.md` với template:

```markdown
---
name: "{name}"
description: "{mô tả một dòng}"
argument-hint: "{gợi ý argument, hoặc để trống}"
user-invocable: true
customization:
  source: "new"
  type: "custom-skill"
  created: "{YYYY-MM-DD}"
---

## User Input

```text
$ARGUMENTS
```

Bạn **PHẢI** xem xét input của người dùng trước khi tiếp tục (nếu không rỗng).

## Outline

1. **Khởi tạo**: Mô tả prerequisites và context cần load
2. **Thực thi**: Mô tả workflow chính
3. **Báo cáo**: Mô tả output và bước tiếp theo

## Quy tắc

- Tuân theo constitution: `vnr-plugin/memory/constitution.md`
- Tuân theo standards: `vnr-plugin/standards/`
```

### 3.6 Tạo mới Agent

Tạo `{PROJECT_AGENTS_DIR}/{name}.md` với template:

```markdown
---
name: "{name}"
role: "{tiêu đề vai trò}"
description: "{mô tả một dòng}"
customization:
  source: "new"
  type: "custom-agent"
  created: "{YYYY-MM-DD}"
---

# {Role Title} — System Prompt

## Vai trò

<!-- Định nghĩa vai trò và chuyên môn của agent -->

## Ngữ cảnh bắt buộc phải đọc trước

- `vnr-plugin/memory/constitution.md`
- `vnr-plugin/standards/02-architecture-and-structure.md`
- `vnr-plugin/standards/04-internal-be-framework-and-flow.md`

## Quy trình thực hiện

1. **Đọc context**: Đọc các file bắt buộc
2. **Thực hiện**: Các bước thực thi chính
3. **Báo cáo**: Kết quả và bước tiếp theo
```

---

## Phase 4 — Dependency Scan

**Phase này BẮT BUỘC sau mọi thao tác create/override.**

Scan tất cả files trong thư mục vnr-plugin (skills, agents, commands, scripts) để tìm tham chiếu đến item vừa tùy chỉnh.

### 4.1 Xây dựng search patterns

| Loại Pattern | Ví dụ |
|-------------|-------|
| Tên chính xác | `vnr-plan` |
| Slash command | `/vnr-plan`, `/vnr.plan` |
| Skill tool ref | `skill: "vnr-plan"` |
| Agent file path | `vnr-plugin/agents/vnr-planner.md` |
| Agent tag | `<agent_to_use>.*vnr-planner.*</agent_to_use>` |

### 4.2 Scan files

1. **Tất cả SKILL.md**: `{PLUGIN_SKILLS_DIR}/*/SKILL.md`
2. **Tất cả agent files**: `{PLUGIN_AGENTS_DIR}/*.md`
3. **Tất cả command files**: `{PLUGIN_COMMANDS_DIR}/*.md`
4. **Tất cả script files**: `{PLUGIN_SCRIPTS_DIR}/**/*`

### 4.3 Phân loại references

| Loại | Ý nghĩa | Hành động cần thiết |
|------|---------|---------------------|
| **DIRECT_CALL** | Skill/agent được gọi trực tiếp | Override caller để redirect |
| **AGENT_BINDING** | Skill bind với agent qua `<agent_to_use>` | Override skill để cập nhật path |
| **ARTIFACT_DEPENDENCY** | Tham chiếu output artifacts | Đảm bảo format tương thích |
| **DOCUMENTATION_REF** | Được đề cập trong comment/docs | Không cần action |

---

## Phase 5 — Đề xuất & Follow-up

Dựa trên kết quả dependency scan, đề xuất các hành động tiếp theo:

```
📋 ĐỀ XUẤT FOLLOW-UP

| # | Hành động | Item | Lý do |
|---|-----------|------|-------|
| 1 | Override skill | vnr-auto-pipeline | Gọi vnr-plan trực tiếp |
| 2 | Override command | vnr-implement | Bind với vnr-developer agent |
```

Hỏi user có muốn tiếp tục override các item liên quan không.

---

## Phase 6 — Summary Report

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 VNR-CUSTOMIZE SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Files đã tạo/sửa:
  ✅ .claude/skills/vnr-plan/SKILL.md (skill override)
  ✅ .claude/agents/vnr-planner.md (agent override)

Dependencies đã scan: {N} tham chiếu trên {M} files
Cảnh báo đã xử lý: {X} / {Y}

Bước tiếp theo:
  1. Chỉnh sửa các file override để áp dụng tùy chỉnh
  2. Test với: /{name}
  3. Review các dependency bị skip nếu có thay đổi hành vi

Lưu ý: Project-scope skills (.claude/skills/) có độ ưu tiên cao hơn plugin skills.
Để revert, xóa thư mục override.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Quy tắc tùy chỉnh

### Quy tắc 1: Tuân thủ Constitution

Tất cả skill/agent tùy chỉnh **PHẢI** vẫn tham chiếu và tuân thủ `vnr-plugin/memory/constitution.md`.

### Quy tắc 2: Tương thích format artifact

Nếu skill tùy chỉnh sinh output artifacts (ví dụ: `plan.md`, `tasks.md`), format output **PHẢI** tương thích với downstream consumers.

### Quy tắc 3: Tham chiếu standards

Tất cả skill/agent tùy chỉnh **NÊN** vẫn tham chiếu `vnr-plugin/standards/`.

### Quy tắc 4: Override, không xóa

Tùy chỉnh hoạt động bằng cách **override** (thêm project-scope version), không sửa plugin originals.

### Quy tắc 5: Không tùy chỉnh protected items

`vnr-wiki` và `vnr-wiki-sync` không thể override hoặc thay thế.
