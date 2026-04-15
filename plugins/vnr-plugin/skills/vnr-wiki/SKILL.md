---
name: "vnr-wiki"
description: >-
  Hướng dẫn agent đọc và điều hướng docs/wiki/ để lấy context nghiệp vụ
  (entities, concepts, topics, sources) trước khi plan, implement hoặc review.
argument-hint: "<câu hỏi hoặc domain cần tìm hiểu>"
user-invocable: true
---

## User Input

```text
$ARGUMENTS
```

Nếu `$ARGUMENTS` không rỗng → dùng làm query để điều hướng đến section phù hợp.
Nếu rỗng → load toàn bộ index làm orientation.

---

## Mục đích

`docs/wiki/` là **knowledge base nghiệp vụ** của dự án — được tổng hợp và index từ `docs/raw/` bởi `vnr-wiki-sync`.

> **Lưu ý**: Nếu `docs/wiki/` chưa tồn tại trong dự án, hãy đọc trực tiếp từ `docs/raw/` hoặc các tài liệu chuẩn trong `vnr-plugin/standards/`.

---

## Cấu trúc Wiki

```
docs/
├── raw/                    # INPUT — tài liệu gốc (KHÔNG sửa trực tiếp)
│   ├── api-http-contracts.md
│   ├── backend-architecture.md
│   ├── frontend-architecture.md
│   └── solution-layout.md
│
└── wiki/                   # OUTPUT — đã được index & chuẩn hoá (ĐỌC TỪ ĐÂY)
    ├── index.md            # ← LUÔN ĐỌC ĐẦU TIÊN
    ├── log.md              # Lịch sử sync
    ├── entities/           # Domain entities
    ├── concepts/           # Khái niệm nghiệp vụ
    ├── topics/             # Chủ đề tổng hợp
    ├── sources/            # Metadata nguồn gốc
    └── comparisons/        # So sánh, ADR
```

---

## Quy tắc điều hướng

### Bước 1 — Luôn bắt đầu bằng `docs/wiki/index.md`

Nếu `docs/wiki/` không tồn tại → fallback đọc `docs/raw/` trực tiếp.

### Bước 2 — Điều hướng theo loại thông tin cần tìm

| Cần tìm | Đọc ở | Ví dụ |
|---------|-------|-------|
| Cấu trúc dữ liệu, fields, FK | `entities/` | `entities/employee.md` |
| Business rule, workflow | `concepts/` | `concepts/approval-flow.md` |
| Tổng quan feature | `topics/` | `topics/recruitment.md` |
| Nguồn gốc thông tin | `sources/` | `sources/employee.md` |

### Bước 3 — Kiểm chứng với `docs/raw/` khi cần

---

## Chiến lược tìm kiếm theo task

### Khi plan feature mới (vnr-plan)
```
1. Đọc docs/wiki/index.md → tìm entities liên quan
2. Đọc docs/wiki/entities/<entity>.md → field list, validation, FK
3. Đọc docs/wiki/concepts/<workflow>.md → business rules
4. Đọc docs/wiki/topics/<module>.md → context module rộng hơn
```

### Khi implement (vnr-developer)
```
1. Đọc docs/wiki/entities/<entity>.md → entity fields → ánh xạ sang model
2. Đọc docs/wiki/concepts/<workflow>.md → business rules → ánh xạ sang service logic
3. Đọc docs/raw/solution-layout.md → xác định đúng project/module
```

### Khi review (vnr-arch-reviewer, vnr-sec-reviewer)
```
1. Đọc docs/wiki/concepts/<auth-flow>.md → permission model
2. So sánh với code thực tế từ git diff
```

### Khi viết test
```
1. Đọc docs/wiki/concepts/<feature>.md → AC → Happy Path scenarios
2. Đọc docs/wiki/entities/<entity>.md → validation rules → scenarios
```

---

## Fallback — Khi wiki không có hoặc thiếu thông tin

```
1. Đọc docs/raw/<file>.md trực tiếp
2. Đọc vnr-plugin/standards/ cho kiến trúc và convention
3. Ghi chú: "Wiki chưa có entry cho <topic> — đọc từ raw/<file>"
4. (Tuỳ chọn) Sau khi xong → chạy /vnr-wiki-sync để cập nhật wiki
```

---

## Tích hợp với các agent khác

Các command/agent tự động gọi `vnr-wiki` khi cần context:

| Trigger | Gọi wiki |
|---------|----------|
| `/vnr-plan` | Đọc wiki trước khi thiết kế |
| `/vnr-implement` | Đọc wiki để ánh xạ business → code |
| `/vnr-auto-pipeline` | Steps cần business context |

Để inject wiki context vào Agent tool call:
```
Trước khi thực hiện:
1. Đọc docs/wiki/index.md (nếu tồn tại)
2. Tìm và đọc các wiki entries liên quan
3. Nếu wiki chưa có, đọc docs/raw/ và vnr-plugin/standards/
```
