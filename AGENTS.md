# AGENTS.md — AI Skill Studio (Optitex)

Dành cho mọi coding agent, đặc biệt **Codex**: Independent Code Review, Security Review, Unit/Integration/Regression Testing, Bug Fixing. Claude Code đọc thêm `CLAUDE.md`; Gemini đọc `GEMINI.md`.

## Nguồn sự thật
- Spec canonical: `docs/00-product-spec-v2.md` (FR-01…FR-28).
- Kiến trúc: `docs/02-system-architecture.md`, ADR trong `docs/decisions/`.
- MCP tool: `docs/05-mcp-tool-specification.md`. Skill format: `docs/08-skill-format-spec.md`.
- Test: `docs/09-testing-strategy.md` (ma trận FR → test, threat tests TM-*).
- Backlog/trạng thái: `docs/11-project-backlog.md`, `docs/12-project-status.md`.
- Bằng chứng Optitex: `docs/capability-probe.md`.
- Quy trình: `01-EXECUTION-PROMPTS.md` — Codex dùng **Prompt C**.

## Quy trình Codex
1. Review lượt đầu KHÔNG sửa file; đọc diff branch phase so với `feature/ai-skill-studio-v2`.
2. Ưu tiên: capture ngoài allowlist, ghi phím tự do, HWND reuse, capture nền, dialog bảo mật, popup lạ, thực thi code từ AI/zip, MCP tool live chưa VERIFIED hoặc thiếu confirmation token, path traversal/symlink/zip bomb, lộ API key (log/DB/backup/package), gửi cloud không Consent, ghi đè file gốc, lifecycle sai, auto approve, PASS giả.
3. Tách rõ test đã chạy thật / mock / native-Optitex CHƯA chạy. Không bịa output.
4. Kết quả: finding P0/P1/P2 kèm `file:line`, tác động, tái hiện, đề xuất; bảng FR → test → kết quả; APPROVE hoặc REQUEST CHANGES cho phase đó.
5. Sửa chỉ sau khi người dùng duyệt: branch `fix/<topic>`, thay đổi tối thiểu + regression test. Không sửa spec, không đụng `main`.

## Quy tắc chung
- Không bịa Optitex API/SDK/MCP capability.
- Không `eval`/`exec`/`subprocess` với chuỗi từ người dùng, AI hay package. Batch Optitex chỉ sinh từ template có kiểu.
- Không commit dữ liệu thiết kế thật, ảnh khách hàng, API key, đường dẫn máy cụ thể.
- CI không gọi AI API; dùng response ghi sẵn.
- Một branch một agent; commit tiếng Anh, nhỏ, có test.

## Lệnh (điền ở Phase 1)
Setup `TBD` · Unit/Integration `TBD` · Lint/type `TBD` · Windows native `TBD`
