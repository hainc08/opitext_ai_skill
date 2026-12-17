# 08 — Đặc tả Skill Package V2

## 1. Cấu trúc
```
<skill-name>/                      # đóng gói thành <skill-name>-<semver>.skill.zip
  SKILL.md
  manifest.json
  workflow.json
  parameters.schema.json
  business-rules.json
  references/                      # tài liệu tham chiếu đã duyệt (md, ảnh đã redact)
  examples/                        # tóm tắt recording nguồn (không kèm file thiết kế trừ khi được phép)
  tests/
    test-cases.json
    test-results.json
  review.json                      # chỉ có khi đã review
```

## 2. `SKILL.md`
Tương thích định dạng Agent Skills của Claude Code: YAML frontmatter `name` (kebab-case) và `description` (khi nào dùng). Thân gồm:
1. Mục đích và phạm vi; ứng dụng + phiên bản tương thích.
2. MCP tool cần có (tên server, tool, trạng thái tối thiểu `VERIFIED`).
3. Tham số (bảng: tên, kiểu, đơn vị, bắt buộc, ràng buộc).
4. Precondition.
5. Cách gọi: "dùng Runner/`execute_action` với `workflow.json`", không chép lệnh tự do.
6. Postcondition và cách kiểm (verifier hoặc chuyên gia).
7. Ngoại lệ và điều kiện dừng.
8. Giới hạn đã biết, trạng thái test, provenance.
`SKILL.md` không phải file thực thi.

## 3. `manifest.json`
```json
{
  "format_version": "2.0",
  "skill_id": "add-basic-seam", "name": "Thêm đường may cơ bản", "category": "seam",
  "version": "0.1.0", "status": "DRAFT",
  "application": {"key": "optitex-pds", "versions": ["25.x"], "locales": ["unknown"]},
  "mcp_requirements": [{"server": "ai-skill-studio-optitex", "tools": ["execute_action:optitex.pds.set_basic_seam"], "min_status": "VERIFIED"}],
  "source_recordings": [{"session_id": "…", "sha256": "…", "role": "train"}],
  "files": [{"path": "workflow.json", "sha256": "…", "size": 1234}],
  "history": [{"version": "0.1.0", "at": "…", "by": "alias", "change": "initial"}]
}
```
(Giá trị ví dụ, không phải dữ liệu thật.) Checksum phủ mọi file trừ chính manifest.

## 4. `workflow.json`
- `schema_version`, `steps[]`: `id`, `command` (whitelist), `args` (chỉ hằng đã duyệt hoặc tham chiếu `{{param.name}}`), `preconditions[]`, `postconditions[]`, `on_error` (`stop|ask`), `timeout_s`, `source_action_ids[]`, `classification`.
- Command chung: `assert_target, assert_state, focus_allowed_window, find_ui, click_ui, shortcut, set_ui_value_from_parameter, wait_for_state, capture_target_evidence, verify_output, stop_for_review` + `mcp.call:<tool>/<action>` cho action trong ActionRegistry.
- Cấm: biểu thức tùy ý, shell, đường dẫn tuyệt đối ngoài sandbox, tọa độ tuyệt đối (trừ profile đã kiểm thử và đánh dấu `test_only`).
- `max_steps`, `total_timeout_s` bắt buộc.

## 5. `parameters.schema.json`
JSON Schema draft 2020-12; mỗi tham số có `x-unit`, `x-source` (expert/confirmed), `x-source-refs`.

## 6. `business-rules.json`
`rules[]`: `code`, `text`, `status` (chỉ `confirmed` được dùng trong workflow), `expression` (DSL khai báo tối giản: so sánh tham số với hằng/tham số khác, `and/or/not`; không gọi hàm), `source_refs`, `confirmed_by`.

## 7. Tests
- `test-cases.json`: `id`, `kind`, `inputs`, `expected`, `verify_method`, `tolerance` (chuyên gia nhập, không mặc định), `source`.
- `test-results.json`: mỗi lần chạy: `execution_id`, `skill_hash`, `environment`, `status` (`passed/failed/blocked/not_tested`), `verifier_result`, `expert_verdict`, `source_hash_before/after`.

## 8. `review.json`
`reviews[]`: `reviewer_alias`, `role`, `decision`, `at`, `version_hash`, `evidence_refs`. Không có review ⇒ không có file này. Studio không bao giờ tự sinh `approve`.

## 9. Import / export
- Import: kiểm kích thước nén/giải nén, số entry, path (không `..`, không tuyệt đối, không symlink), loại file (chặn exe/dll/bat/ps1/js/py…), manifest + checksum, schema từng file, status hợp lệ. Giải nén vào temp mới. Package nhập vào luôn được coi là chưa tin cậy cho tới khi kiểm xong; Skill PUBLISHED từ máy khác vẫn cần kiểm compatibility trước khi chạy live.
- Export cho agent khác: `.claude/skills/<name>/` (Claude Code) chỉ sau review; Codex/Gemini dùng cùng manifest + MCP server qua adapter riêng, không giả định cơ chế cài đặt giống nhau.
