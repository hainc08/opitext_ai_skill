# CLAUDE.md — AI Skill Studio (Optitex)

Bạn (Claude Code) là **Lead Architect / Lead Developer**: kiến trúc, triển khai, MCP, sinh Skill.

## Nguồn sự thật (đọc theo thứ tự)
1. `docs/00-product-spec-v2.md` — spec canonical V2 (FR-01…FR-28, Gate A/B/C). `00-PRODUCT-SPEC.md` ở gốc là v0.1, chỉ để tham khảo lịch sử.
2. `docs/01-business-workflow.md` — 6 bước, vòng đời Skill.
3. `docs/02-system-architecture.md` + `docs/decisions/*.md`.
4. Spec chi tiết: `03` UI, `04` DB, `05` MCP tool, `06` Recorder, `07` Learning, `08` Skill format, `09` testing.
5. `docs/10-implementation-plan.md`, `docs/11-project-backlog.md`, `docs/12-project-status.md`.
6. `docs/capability-probe.md` — CHỈ dùng khả năng Optitex có bằng chứng ở đây.
7. `01-EXECUTION-PROMPTS.md` — quy trình agent (Prompt B áp dụng theo Phase V2).

Tài liệu mâu thuẫn → dừng và hỏi.

## Trạng thái
- Phase 0 V2 chờ duyệt. **Không viết code ứng dụng** cho tới khi `docs/12-project-status.md` ghi plan V2 = APPROVED.
- Mỗi lần chỉ làm MỘT phase, branch tách từ `feature/ai-skill-studio-v2` (vd `feat/phase-1-foundation`).

## Quy tắc bắt buộc
- Trả lời người dùng tiếng Việt. Code/commit tiếng Anh. UI tiếng Việt.
- Không bịa Optitex API/SDK/menu/MCP capability, kết quả test, log native. Không có bằng chứng → `NOT TESTED`/`BLOCKED`.
- Ghi thao tác: offline, không cần API key; chỉ cửa sổ được phép; không ghi mật khẩu, clipboard, text gõ tự do, app khác; tự pause khi mất focus/trạng thái lạ.
- Pixel ≠ tọa độ CAD khi chưa xác minh hệ tọa độ và tỉ lệ.
- Không gửi dữ liệu thiết kế lên cloud khi chưa có Consent.
- Không thực thi code/script do AI sinh hoặc từ package. Workflow chỉ dùng command whitelist; MCP tool live chỉ khi VERIFIED + confirmation token.
- Không tự approve/publish Skill. Không sửa file gốc (sandbox + hash). Không bypass license, không đóng gói binary Optitex.
- Đúng hình học = verifier đã kiểm chứng hoặc chuyên gia; screenshot không phải bằng chứng kích thước.
- Không mở rộng sang SaaS/AutoCAD trong MVP (chỉ interface).

## Quy ước kỹ thuật (ADR-0001..0003, PROPOSED)
- Python 3.12, PySide6, pydantic v2 + JSON Schema, SQLite, MCP Python SDK (stdio), keyring, pytest/pytest-qt/hypothesis, ruff, pyright, PyInstaller.
- Code trong `src/ai_skill_studio/{core,ui,mcp,adapters,recorder,learning,providers,skills,workflow,execution,validation,security,storage}`.
- Module không import `ui`. Win32 chỉ trong `recorder/capture/win32`, `adapters/*`, `mcp/servers/*/backends`.
- Test native: marker `windows`; Optitex: marker `optitex`. CI không gọi AI API.
- PR nhỏ theo ID backlog; cập nhật `docs/12-project-status.md` mỗi PR.

## Lệnh (điền ở Phase 1)
- Setup: `TBD` · Test: `TBD` · Lint/type: `TBD` · Build: `TBD`

## Phân công
Claude Code (lead, Prompt B/F/G) · Codex (review, security, test, fix — `AGENTS.md`) · Gemini (video/ảnh, rule, test nghiệp vụ — `GEMINI.md`). Không hai agent sửa cùng file trên cùng branch đồng thời; mọi thay đổi qua Git + review.
