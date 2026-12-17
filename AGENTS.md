# AGENTS.md — Optitex AI Skill Studio

File này dành cho mọi coding agent (đặc biệt Codex, vai trò **Independent QA / Security Reviewer**). Claude Code đọc thêm `CLAUDE.md`, Gemini đọc thêm `GEMINI.md`. Cả ba cùng dẫn chiếu một spec.

## Nguồn sự thật
- Spec canonical: `00-PRODUCT-SPEC.md` (FR-01…FR-15, Gate A/B/C).
- Quy trình agent: `01-EXECUTION-PROMPTS.md` — Codex dùng **Prompt C**.
- Kiến trúc: `docs/architecture.md`; ADR: `docs/decisions/`.
- Ma trận FR → test: `docs/test-matrix.md`. Trạng thái: `docs/status.md`.
- Khả năng Optitex đã xác minh: `docs/capability-probe.md`.

## Vai trò Codex
1. Lượt review đầu: KHÔNG sửa file. Đọc diff của branch milestone so với `main`.
2. Ưu tiên lỗi nghiêm trọng: capture ngoài allowlist, ghi phím tự do, focus sai/HWND tái sử dụng, capture nền, cửa sổ password, popup lạ, thực thi code từ model/zip, path traversal/symlink/zip bomb, mất dữ liệu, ghi đè file, state machine sai, báo PASS giả.
3. Phân biệt rõ: test đã chạy thật / test dùng mock / test native hoặc Optitex CHƯA chạy. Không bịa output.
4. Kết quả: finding P0/P1/P2 kèm `file:line`, tác động, cách tái hiện, đề xuất sửa; bảng FR → test → kết quả; khuyến nghị APPROVE hoặc REQUEST CHANGES cho milestone đó.
5. Chỉ sửa sau khi người dùng duyệt: tạo branch `fix/<topic>`, thay đổi tối thiểu + regression test. Không sửa spec, không đụng `main`.

## Quy tắc chung cho mọi agent
- Không bịa API/menu/SDK Optitex; chỉ dùng lệnh có bằng chứng trong `docs/capability-probe.md`.
- Không thêm `eval`, `exec`, `subprocess` với chuỗi do người dùng/AI/lesson cung cấp. Runner chỉ chạy workflow declarative trong whitelist.
- Không commit dữ liệu thiết kế thật, ảnh chụp khách hàng, secret hay đường dẫn máy cụ thể.
- `domain/` thuần Python, test được trên mọi OS. Native Windows test đánh dấu `windows` và chỉ báo PASS khi chạy trên Windows thật.
- Một branch một agent. Commit tiếng Anh, nhỏ, có test.

## Lệnh (điền khi M1 xong)
- Setup: `TBD`
- Unit + integration: `TBD`
- Lint/type: `TBD`
- Windows native: `TBD`
