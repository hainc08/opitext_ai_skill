# 04 — Thiết kế dữ liệu V2

Local-first: SQLite (WAL, foreign keys ON, migration đánh số) cho metadata; file store cho ảnh, media, file thiết kế bản sao, package. ID dạng UUIDv7 (sắp xếp theo thời gian). Thời gian ISO-8601 UTC. Mọi bảng có `created_at`, `updated_at`.

## 1. ERD

```mermaid
erDiagram
  Application ||--o{ MCPConnection : has
  Application ||--o{ Skill : targets
  Skill ||--o{ SkillVersion : versions
  SkillVersion ||--o{ RecordingSession : examples
  RecordingSession ||--o{ RecordedAction : contains
  RecordedAction ||--o{ Screenshot : evidence
  RecordedAction ||--o{ Annotation : explains
  RecordingSession ||--o{ Annotation : notes
  SkillVersion ||--o{ InputParameter : declares
  SkillVersion ||--o{ BusinessRule : declares
  SkillVersion ||--o| Workflow : uses
  Workflow ||--o{ WorkflowStep : steps
  SkillVersion ||--o{ LearningSession : analyses
  LearningSession ||--o{ AIQuestion : asks
  AIQuestion ||--o| ExpertAnswer : answered_by
  SkillVersion ||--o{ TestCase : tests
  TestCase ||--o{ TestExecution : runs
  TestExecution ||--o{ ExecutionLog : logs
  SkillVersion ||--o{ Review : reviewed
  SkillVersion ||--o{ SkillPackage : packaged
```

## 2. Bảng

| Entity | Trường chính | Ghi chú |
|---|---|---|
| Application | id, app_key (`optitex-pds`, `optitex-marker`, `demo`), display_name, version, build, locale, units, exe_path_hash, os, dpi, profile_json | profile tương thích (FR-13) |
| MCPConnection | id, application_id, server_name, server_version, transport (`stdio`), status (`disconnected/connecting/connected/readonly/error`), tools_json (tên + trạng thái xác minh), last_check_at, last_error | không lưu secret |
| Skill | id, skill_key (slug, duy nhất), name, category (enum 8 nhóm), description, application_id, author_alias, current_version_id | |
| SkillVersion | id, skill_id, semver, status (enum lifecycle), parent_version_id, content_hash, app_version_range, created_by, frozen (bool) | PUBLISHED ⇒ frozen |
| RecordingSession | id, skill_version_id, seq_no, status (`draft/recording/paused/recorded/reviewed`), role (`train/holdout`), input_file_ref, expected_output_ref, param_values_json, app_profile_json, started_at, ended_at, pause_reasons_json, media_flags | |
| RecordedAction | id, session_id, seq, monotonic_ms, action_type (`click/drag/shortcut/wait/state_change/marker`), button, shortcut, normalized_pos, drag_points_json (giới hạn), client_bounds, dpi, ui_element_json, pre_state_json, post_state_json, important (bool), deleted (bool), revision | không có trường text gõ |
| Screenshot | id, action_id, kind (`before/after/manual`), path, sha256, width, height, redacted (bool), redaction_json | |
| Annotation | id, session_id, action_id?, kind (`note/intent/rule/parameter/exception/expected`), text, parameters_json, revision, supersedes_id, confirmed_by_user | sửa = bản ghi mới |
| InputParameter | id, skill_version_id, name, type, unit, required, default, min, max, enum_json, description, source (`expert/ai_proposed/confirmed`), source_refs_json | |
| BusinessRule | id, skill_version_id, code, text, status (`observed/inferred/confirmed/rejected`), expression_json (DSL khai báo, tùy chọn), source_refs_json, confirmed_by | |
| Workflow | id, skill_version_id, schema_version, json_path, sha256, validated (bool) | |
| WorkflowStep | id, workflow_id, seq, command, args_template_json, preconditions_json, postconditions_json, on_error (`stop/retry/ask`), timeout_s, source_action_ids_json, capability_status | |
| LearningSession | id, skill_version_id, mode (`api/manual`), provider, model, prompt_version, input_manifest_json (cái gì đã gửi), consent_id, status, started_at, ended_at, output_path, tokens_in/out, cost_estimate | |
| AIQuestion | id, learning_session_id, text, context_refs_json, priority, status (`open/answered/dismissed`) | |
| ExpertAnswer | id, question_id, text, answered_by, answered_at | |
| Review | id, skill_version_id, reviewer_alias, role (`expert/admin`), decision (`approve/reject/changes`), comment, version_hash, evidence_refs_json | |
| TestCase | id, skill_version_id, code, kind (`train/holdout/boundary/negative`), input_values_json, source_session_id?, expected_json, verify_method (`dxf/manual/...`), tolerance_json (do chuyên gia nhập) | |
| TestExecution | id, test_case_id, skill_version_hash, dry_run, environment_json, sandbox_path, source_hash_before/after, status (`passed/failed/blocked/not_tested/stopped`), verifier_result_json, expert_verdict, started_at, ended_at | |
| ExecutionLog | id, execution_id, seq, step_id, level, message, data_json | append-only |
| SkillPackage | id, skill_version_id, path, sha256, format_version, exported_at, imported_from | |
| AuditLog (bổ sung) | id, entity, entity_id, action, from_status, to_status, actor_alias, at, detail_json | mọi chuyển trạng thái |
| Consent (bổ sung) | id, scope (`cloud_send/media`), provider, summary_json, granted_by, at | bằng chứng xác nhận gửi |

## 3. File store
```
%LOCALAPPDATA%\AISkillStudio\           (đổi được trong Cài đặt)
  studio.db
  skills\<skill_key>\<semver>\
     sessions\<session_id>\ events.jsonl  state.json  evidence\*.png  media\*  sandbox\input\  expected\
     learning\<learning_id>\ input.md  output.json
     tests\<execution_id>\ sandbox\  report.json  logs.jsonl
  library\<skill_key>-<semver>.skill.zip
  backups\studio-backup-<ts>.zip
  logs\app-<date>.log
```

## 4. Backup / khôi phục (FR-26)
- Sao lưu: khóa ghi ngắn → `VACUUM INTO` bản DB → zip DB + file store (trừ sandbox tạm) + manifest checksum. Không bao gồm API key.
- Khôi phục: validate manifest/checksum/path như import package → khôi phục vào thư mục mới → chuyển đổi khi người dùng xác nhận; giữ bản cũ.
- Migration DB có số version; bản mới đọc được dữ liệu cũ; test upgrade.

## 5. Retention
Mặc định giữ evidence 30 ngày sau khi Skill PUBLISHED hoặc phiên bị loại — xóa chỉ khi người dùng xác nhận (chờ Q12).
