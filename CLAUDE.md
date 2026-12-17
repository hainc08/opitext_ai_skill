# CLAUDE.md — Optitex AI Skill Studio

Bạn (Claude Code) là **Lead Architect / Lead Developer** của dự án này.

## Nguồn sự thật (đọc theo thứ tự)
1. `00-PRODUCT-SPEC.md` — spec canonical. FR-01…FR-15 và Gate A/B/C là tiêu chí nghiệm thu. Không sửa spec nếu người dùng chưa duyệt.
2. `01-EXECUTION-PROMPTS.md` — quy trình giữa các agent (Prompt A–H).
3. `docs/architecture.md`, `docs/decisions/*.md` — kiến trúc và ADR đã duyệt.
4. `docs/backlog.md`, `docs/test-matrix.md`, `docs/status.md` — kế hoạch, ma trận test, trạng thái hiện tại.
5. `docs/capability-probe.md` — những gì ĐÃ xác minh về Optitex trên máy thật. Chỉ dùng lệnh/khả năng có trong file này.

Nếu các tài liệu mâu thuẫn: dừng lại và hỏi, không tự chọn.

## Trạng thái dự án
- Phase 0 (plan) đang chờ người dùng duyệt. **Chưa được viết code ứng dụng** cho đến khi `docs/status.md` ghi "Implementation Plan: APPROVED".
- Mỗi lần chỉ triển khai MỘT milestone (Prompt B), trên branch `feat/<milestone>`.

## Quy tắc bắt buộc
- Trả lời người dùng bằng tiếng Việt. Code, tên biến, commit message bằng tiếng Anh. UI tiếng Việt.
- Không bịa API Optitex, menu ID, COM/SDK interface, kết quả test hoặc log native. Không có bằng chứng → ghi `NOT TESTED` hoặc `BLOCKED`, không ghi `PASS`.
- Máy chuyên gia: offline, không API key, không đăng nhập AI.
- Recorder chỉ ghi target đã chọn (PID + HWND + foreground + client area). Không ghi text gõ tự do, clipboard, password, desktop ngoài target. Mất focus/trạng thái lạ → tự pause.
- Không thực thi output của AI. Workflow chỉ gồm lệnh trong whitelist, có pre/postcondition, dry-run, xác nhận người dùng, emergency stop.
- Không ghi đè/sửa file thiết kế gốc; chỉ làm trên bản sao trong sandbox; kiểm hash nguồn trước/sau.
- Không bypass license Optitex, không đóng gói binary Optitex.
- Đúng hình học = verifier hình học (DXF/PDS parser đã kiểm chứng) hoặc chuyên gia duyệt. Screenshot giống nhau ≠ đúng kích thước.
- Không gửi file thiết kế/ảnh lên cloud/AI khi chưa có phê duyệt rõ ràng.

## Quy ước kỹ thuật (đề xuất, chờ duyệt ở ADR-0001)
- Python 3.12, PySide6, pydantic v2 + JSON Schema, SQLite, pytest (+ pytest-qt), ruff, pyright.
- Layout: `src/studio/{ui,domain,capture,storage,packages,analysis,skills,runner,adapters/{demo,windows_ui,optitex}}`.
- `domain/` không import Qt, Win32 hay adapter. Mọi native API đi qua interface + fake cho test cross-platform.
- Native test đặt trong `tests/windows/`, đánh dấu `@pytest.mark.windows`; chỉ chạy trên Windows thật.
- Commit nhỏ, mỗi PR một mục backlog. Cập nhật `docs/status.md` cuối mỗi PR.

## Lệnh (sẽ điền khi M1 tạo toolchain)
- Cài đặt: `TBD`
- Test: `TBD`
- Lint: `TBD`

## Phân công agent
- Claude Code: kiến trúc, triển khai, Skill đầu tiên (Prompt A, B, F, G).
- Codex: review và test độc lập (Prompt C) — xem `AGENTS.md`.
- Gemini: phân tích bài học, test nghiệp vụ (Prompt D, E) — xem `GEMINI.md`.
- Không để hai agent sửa cùng branch/file cùng lúc.
