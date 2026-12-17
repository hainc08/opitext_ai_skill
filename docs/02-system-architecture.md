# 02 — Kiến trúc hệ thống V2 (đề xuất, CHƯA DUYỆT)

Thay thế `docs/architecture.md` (Prompt A). Stack: ADR-0001; Local MCP: ADR-0002; AI provider: ADR-0003.

## 1. Tiến trình

```
┌──────────────── AISkillStudio.exe (PySide6) ────────────────┐        stdio (JSON-RPC MCP)       ┌──── optitex-mcp.exe (Local MCP Server) ────┐
│ UI (8 menu)                                                 │ ◀───────────────────────────────▶ │ Tool registry + capability gating           │
│ Core Engine · Session Manager · Security Manager            │                                    │ Backends: win32 (process/window),           │
│ Recording Engine (thread riêng, hook Win32)                 │                                    │   batch (PDS.exe /s), uia, dxf reader        │
│ Learning Engine ── AI Provider Manager ──▶ HTTPS (khi bật)  │                                    │ Sandbox path guard, audit log               │
│ Execution Engine ── MCP Client ─────────────────────────────┼──▶                                 └──────────────┬──────────────────────────────┘
│ Storage (SQLite + files)                                    │                                                   │ chỉ trên bản sao
└─────────────────────────────────────────────────────────────┘                                          Optitex PDS / Marker (license của khách)
          demo-target.exe (app demo) ◀── demo MCP server / demo adapter (dùng cho Gate A)
```

- Local MCP Server là **tiến trình riêng**, giao tiếp **stdio** (không mở cổng mạng). Studio là MCP client. Server cũng dùng được từ Claude Code (cấu hình `.mcp.json`) cho dev — nhưng chỉ tool VERIFIED.
- Recording Engine **không phụ thuộc** MCP: nếu MCP lỗi, ghi vẫn chạy; MCP chỉ bổ sung trạng thái ứng dụng (vd tên file đang mở, phiên bản).
- Execution Engine **chỉ** điều khiển ứng dụng qua MCP tool (hoặc demo adapter) — không có đường gọi native trực tiếp khác.

## 2. Module (ánh xạ yêu cầu → package Python)

| Module | Package | Trách nhiệm | Phụ thuộc |
|---|---|---|---|
| Core Engine | `core/` | DI container, event bus, config, state machine chung, lỗi chuẩn | — |
| MCP Connection Manager | `mcp/client/` | spawn/stop server, handshake, list tools, health, log | core, security |
| Local Optitex MCP Server | `mcp/servers/optitex/` | tool theo `05-mcp-tool-specification.md` | adapters/optitex |
| Application Adapter Manager | `adapters/` | interface `ApplicationAdapter`, registry, capability flags; `optitex/`, `demo/`, `autocad/` (chỉ interface) | core |
| Skill Manager | `skills/` | CRUD Skill/SkillVersion, lifecycle, versioning | storage |
| Recording Engine | `recorder/` | capture backend, target guard, evidence, timeline | core, storage, (mcp tùy chọn) |
| Session Manager | `core/session/` | RecordingSession, LearningSession, TestExecution; recovery | storage |
| AI Provider Manager | `providers/` | interface `AIProvider`; claude, gemini, openai, manual (xuất/nhập) | security |
| Learning Engine | `learning/` | pipeline 12 bước, prompt template có version, validate output | providers, validation |
| Workflow Generator | `workflow/` | dựng workflow.json từ candidate + whitelist | validation |
| Business Rule Engine | `workflow/rules/` | lưu, đánh giá rule khai báo (điều kiện, ràng buộc tham số) — không eval code | — |
| Skill Validator | `validation/` | JSON Schema, kiểm command whitelist, tham chiếu nguồn, tính đầy đủ trước APPROVED | — |
| Skill Execution Engine | `execution/` | dry-run, policy gate, sandbox, gọi MCP, verifier, report, e-stop | mcp/client, validation |
| Skill Packager | `skills/packaging/` | export/import package V2, checksum, chống zip slip | validation |
| Skill Library | `skills/library/` | danh mục, tìm kiếm, version history | storage |
| Logging & Audit | `core/logging/` | log append-only, redaction, AuditLog | — |
| Security Manager | `security/` | keyring (Credential Manager), consent gate gửi cloud, path policy, redaction | — |
| Storage | `storage/` | SQLite (migration), file store, backup/restore | — |
| UI | `ui/` | 8 màn hình + recorder bar | services |

Quy tắc tầng: `ui → services (trong từng module) → domain models → ports`. Module không import `ui`. Native Win32 chỉ nằm trong `recorder/capture/win32`, `adapters/*/win32`, `mcp/servers/optitex/backends`.

## 3. Cấu trúc repo

```
ai-skill-studio/ (thư mục hiện tại: Optitex-AI-Skill-Studio)
  CLAUDE.md AGENTS.md GEMINI.md README.md
  00-PRODUCT-SPEC.md            # v0.1, lịch sử
  01-EXECUTION-PROMPTS.md
  docs/ 00…12-*.md, capability-probe.md, decisions/
  src/ai_skill_studio/
    core/ ui/ mcp/{client,servers/optitex,servers/demo}/
    adapters/{optitex,demo,autocad}/  recorder/  learning/  providers/
    skills/  workflow/  execution/  validation/  security/  storage/
  demo-target/                  # app demo cho Gate A
  schemas/                      # JSON Schema dùng chung
  skill-library/                # Skill đã publish (mẫu demo; không chứa dữ liệu thật)
  tests/{unit,integration,windows,optitex,e2e,fixtures}/
  packaging/  scripts/
```
Ghi chú: dùng `src/ai_skill_studio/...` thay cho `src/core` trần để tránh trùng tên package Python; cấu trúc con giữ đúng yêu cầu.

## 4. Adapter Pattern

```python
# chỉ là interface minh họa, chưa phải code triển khai
class ApplicationAdapter(Protocol):
    app_id: str
    def detect(self) -> list[AppInstance]: ...
    def capabilities(self) -> CapabilityReport: ...      # mỗi capability: VERIFIED/EXPERIMENTAL/DISABLED + bằng chứng
    def snapshot_state(self, inst) -> AppState: ...
    def execute(self, inst, command: SemanticCommand, ctx: ExecContext) -> StepResult: ...
```
- `optitex`: backends theo thứ tự ưu tiên ở mục 5.
- `demo`: điều khiển `demo-target.exe`, dùng cho Gate A.
- `autocad`: chỉ file interface + README "không triển khai trong MVP".

## 5. Chiến lược tích hợp Optitex (theo thứ tự ưu tiên của yêu cầu)

| # | Phương án | Hiện trạng bằng chứng (2026-12-17) | Dùng cho |
|---|---|---|---|
| 1 | SDK/API chính thức | Không tìm thấy SDK/API công khai trên máy; chưa hỏi nhà cung cấp | Không dùng cho tới khi có tài liệu + quyền |
| 2 | Script Builder (batch) | Có `PDSCommands.sbc` (61 lệnh) + `MarkerCommands.sbc` (43), `PDS.exe /s`; **chưa chạy thử** | Đường chính cho `execute_action`, `export_pattern`, `get_pattern_info` (qua export DXF) |
| 3 | Windows UI Automation | Chưa inspect cây UIA của PDS | `get_ui_elements`, thao tác dialog đơn giản; ghi metadata khi record |
| 4 | Computer Vision | Chưa làm | P1; chỉ để định vị, không để đo kích thước |
| 5 | Chuột/bàn phím | Khả thi kỹ thuật | Chỉ fallback đã test trên profile cố định; mặc định DISABLED |

Không có điều nào ở trên được coi là đã hoạt động cho tới khi `capability-probe.md` ghi `VERIFIED-EXEC`.

## 6. Luồng dữ liệu chính
- **Recording**: hook → TargetGuard (PID+HWND+foreground+client rect+owner) → queue → writer (`events.jsonl`, SQLite) → evidence (crop target) → MCP `get_window_state` (tùy chọn, ghi vào `pre_state/post_state`).
- **Learning**: chọn phiên → `LearningInputBuilder` (redact, chọn ảnh) → ConsentGate → AIProvider (structured output) → Validator → Candidate (workflow, params, rules, questions, tests) → lưu `LearningSession`.
- **Execution**: SkillVersion (hash) + input → validate → dry-run plan → xác nhận → sandbox copy + hash → từng bước: precondition → MCP tool → postcondition → verifier → `TestExecution` report.

## 7. Trust boundaries
| Ranh giới | Kiểm soát |
|---|---|
| OS/app khác → Recorder | guard trước khi lưu, lọc phím trong hook, không clipboard |
| Studio → AI cloud | ConsentGate mỗi lần (hoặc policy đã duyệt), preview dữ liệu, redaction, key trong Credential Manager |
| AI output → Studio | JSON Schema, không thực thi, rule `inferred` cần xác nhận |
| Package nhập → Studio | manifest, checksum, path, quota, không executable |
| Studio → MCP server | chỉ tool VERIFIED ở live; tham số theo schema; tool thay đổi trạng thái cần token xác nhận từ UI |
| MCP server → Optitex/FS | path chỉ trong sandbox; batch từ template có kiểu; không ghi file gốc |

## 8. Threat model
| # | Mối đe dọa | Giảm thiểu | Test |
|---|---|---|---|
| T1 | Ghi ngoài target | guard trước lưu, pause khi focus đổi, phát hiện HWND reuse | TM-PRIV-01..04 |
| T2 | Keylog mật khẩu | allowlist trong callback, không queue phím thường | TM-PRIV-05 |
| T3 | Ảnh/video/voice nhạy cảm | chỉ vùng target, media mặc định tắt, preview + xóa, không chụp dialog bảo mật | TM-EVD-* |
| T4 | Zip slip/bomb/symlink/exe | validator + quota | TM-PKG-* |
| T5 | AI sinh lệnh/script | không đường thực thi; whitelist; batch từ template | TM-AI-* |
| T6 | Ghi đè file gốc | sandbox copy, hash trước/sau, path policy | TM-FS-* |
| T7 | Điều khiển nhầm cửa sổ | assert_target mỗi bước, batch headless ưu tiên | TM-RUN-* |
| T8 | PASS giả | trạng thái NOT TESTED/BLOCKED, verifier/chuyên gia bắt buộc | review |
| T9 | Prompt injection từ ghi chú/ảnh | coi là evidence, tách system prompt, validator | TM-AI-04 |
| T10 | Lộ API key | Credential Manager, redaction log, không vào package/backup | TM-SEC-01..03 |
| T11 | Rò dữ liệu thiết kế lên cloud | ConsentGate, chế độ thủ công, policy chặn gửi file gốc | TM-SEC-04 |
| T12 | MCP server bị gọi bởi tiến trình khác | stdio, không cổng mạng; server con của Studio | review |
| T13 | Bypass license | không động vào license, không đóng gói binary | review |
