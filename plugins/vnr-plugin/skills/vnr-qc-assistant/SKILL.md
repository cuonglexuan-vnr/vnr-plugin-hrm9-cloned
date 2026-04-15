---
name: "vnr-qc-assistant"
description: >-
  Agent đa năng cho QA/QC: xử lý feedback chỉnh sửa testcases (Mode Feedback)
  hoặc review cross-check testcases với spec/plan/tasks và đề xuất cải thiện (Mode Reviewer).
argument-hint: "<feature-name> [--mode=feedback|reviewer] [feedback text hoặc review instructions]"
compatibility: "Requires specs/<feature>/testcases.md"
user-invocable: true
---

## User Input

```text
$ARGUMENTS
```

Parse `$ARGUMENTS`:
- `<feature>` (bắt buộc) — tên feature, dùng để locate `specs/<feature>/testcases.md`
- `--mode=feedback` hoặc `--mode=reviewer` (tùy chọn) — chọn mode rõ ràng
- Phần text còn lại → **feedback content** (mode Feedback) hoặc **review instructions** (mode Reviewer)

Nếu `--mode` không được chỉ định → agent tự xác định dựa trên nội dung input.

---

## Agent System Prompt

<agent_to_use>Sử dụng vnr-qc-assistant agent — đọc `vnr-plugin/agents/vnr-qc-assistant.md` để hiểu vai trò đa năng (Feedback / Reviewer), quy trình xử lý từng mode và format testcase chuẩn trước khi thực hiện.</agent_to_use>

---

## Quy trình thực hiện

### Bước 1 — Locate và validate testcases file

```bash
ls specs/<feature>/testcases.md
```

Nếu file **không tồn tại** → **DỪNG**:

```
⛔ Chưa có testcases.md cho feature "<feature>".
→ Chạy `/vnr-testcase-writer` hoặc pipeline Step 2b để tạo testcases trước.
```

Nếu file **tồn tại** → đọc toàn bộ nội dung `specs/<feature>/testcases.md`.

### Bước 2 — Xác định Mode

**Ưu tiên 1**: `--mode=feedback` hoặc `--mode=reviewer` → dùng mode đó.

**Ưu tiên 2**: Phân tích nội dung input:
- Từ khóa chỉnh sửa ("sửa", "xóa", "thêm", "bổ sung", "thay đổi step"...) → **Mode Feedback**
- Từ khóa đánh giá ("review", "kiểm tra", "đánh giá", "check", "đủ chưa"...) → **Mode Reviewer**

**Ưu tiên 3**: Hỏi user:

```
Bạn muốn:
  [1] 📝 Feedback — Chỉnh sửa testcases theo phản hồi của bạn
  [2] 🔍 Reviewer — Review và đề xuất cải thiện testcases
Chọn (1 hoặc 2):
```

Hiển thị mode đã chọn:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 QC ASSISTANT  [Feature: <feature>]
 Mode: <Feedback / Reviewer>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Bước 3A — Mode Feedback

> Chỉ thực hiện nếu mode = Feedback

1. **Phân tích feedback**: Xác định testcase(s) bị ảnh hưởng và loại thao tác (sửa/xóa/thêm).

2. **Nếu feedback không rõ ràng**: Hỏi lại QC trước khi sửa.
   ```
   ⚠️ Feedback chưa rõ ràng. Bạn có thể cung cấp thêm chi tiết?
   Ví dụ: "Sửa step 2 của QTC-003 thành: Nhấn nút Lưu và chờ toast hiển thị"
   ```

3. **Thực hiện chỉnh sửa** trên file `testcases.md`:
   - Tuân thủ đúng format QTC chuẩn
   - Cập nhật bảng "Tóm tắt phân bổ" và "Execution Summary"
   - Re-number QTC-ID nếu xóa testcase

4. **Hiển thị bảng tóm tắt thay đổi**:
   ```
   ## Tóm tắt thay đổi

   | # | Thao tác | QTC-ID  | Mô tả thay đổi |
   |---|----------|---------|-----------------|
   | 1 | Sửa      | QTC-003 | Cập nhật step 2: thêm kiểm tra toast |
   | 2 | Xóa      | QTC-005 | Xóa theo yêu cầu QC |

   ✅ Đã cập nhật file specs/<feature>/testcases.md
   ```

5. **Dừng và chờ** QC phản hồi tiếp hoặc xác nhận hoàn tất.

### Bước 3B — Mode Reviewer

> Chỉ thực hiện nếu mode = Reviewer

1. **Đọc thêm tài liệu đặc tả**:
   - `specs/<feature>/spec.md` (bắt buộc)
   - `specs/<feature>/plan.md` (bắt buộc)
   - `specs/<feature>/tasks.md` (bắt buộc)
   - `specs/<feature>/contracts/api-commitments.md` (nếu có)
   - `specs/<feature>/ui-detail.md` (nếu có)

2. **Đối chiếu chéo (Cross-check)** — chạy 10 checks:
   - CHECK-01: Positive testcase cho mỗi Acceptance Criteria
   - CHECK-02: Negative testcase cho mỗi field/rule
   - CHECK-03: Boundary testcase (min, max, empty, null)
   - CHECK-04: Authorization testcase cho mỗi role pair
   - CHECK-05: Integration/E2E testcase cho luồng chính
   - CHECK-06: Security testcase (injection, XSS)
   - CHECK-07: Priority phân bổ hợp lý (P0 cho critical)
   - CHECK-08: Test data cụ thể, không dùng placeholder
   - CHECK-09: Expected result đo được, không mơ hồ
   - CHECK-10: Format testcase đúng chuẩn QTC

3. **Hiển thị kết quả review**:
   ```
   ## Kết quả Review

   | # | Check | Status | Ghi chú |
   |---|-------|--------|---------|
   | 1 | Positive testcases cho AC | ✅ Pass | Đủ 8/8 AC |
   | 2 | Negative testcases | ⚠️ Warn | Thiếu 2 cases cho field Email |
   | ... | ... | ... | ... |

   Điểm tổng: X/10 checks passed
   ```

4. **Hiển thị đề xuất cải thiện** (nếu có):
   ```
   ## Đề xuất cải thiện

   | # | Loại | Mô tả đề xuất | Lý do | Priority |
   |---|------|----------------|-------|----------|
   | 1 | Thêm mới | Thêm QTC cho XSS field Name | AC-3 yêu cầu validate | P1 |
   | 2 | Sửa | QTC-005 cần expected result rõ hơn | "Thành công" không đo được | P2 |
   ```

5. **Hỏi QC xác nhận**:
   ```
   Bạn có muốn áp dụng các đề xuất này vào file testcases.md không?
     [1] Có — áp dụng tất cả
     [2] Chọn lọc — nhập số: 1,3,5
     [3] Không — giữ nguyên file
   ```

6. **Áp dụng** theo lựa chọn của QC và hiển thị tóm tắt.

---

## Output

```
specs/<feature>/testcases.md    ← Cập nhật (nếu có thay đổi)
```
