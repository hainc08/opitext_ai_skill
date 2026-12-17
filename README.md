# AI Skill Studio (Optitex)

Ứng dụng Windows giúp chuyên gia thiết kế rập dạy AI Agent thao tác trên Optitex bằng thao tác mẫu: kết nối phần mềm qua MCP → tạo Skill → ghi thao tác → AI học → review, kiểm thử → đóng gói Skill.

> **Trạng thái:** Phase 0 (tài liệu V2) — chờ duyệt. Chưa có code, installer hay tích hợp Optitex đã kiểm thử.

## Tài liệu
| File | Nội dung |
|---|---|
| `docs/00-product-spec-v2.md` | Spec V2 (canonical) |
| `docs/01-business-workflow.md` | Luồng 6 bước, vòng đời Skill |
| `docs/02-system-architecture.md` | Kiến trúc, module, threat model |
| `docs/03-ui-ux-specification.md` | Giao diện 8 menu |
| `docs/04-database-design.md` | Entity, ERD, lưu trữ, backup |
| `docs/05-mcp-tool-specification.md` | Local Optitex MCP Server |
| `docs/06-recording-engine-spec.md` | Action Recorder |
| `docs/07-ai-learning-engine-spec.md` | Learning pipeline, AI provider |
| `docs/08-skill-format-spec.md` | Skill package 2.0 |
| `docs/09-testing-strategy.md` | Test, FR → test, Gate A/B/C |
| `docs/10-implementation-plan.md` | Phase 0–8, câu hỏi cần xác nhận |
| `docs/11-project-backlog.md` | Task theo phase |
| `docs/12-project-status.md` | Trạng thái hiện tại |
| `docs/capability-probe.md` | Bằng chứng khả năng Optitex |
| `docs/decisions/` | ADR |
| `00-PRODUCT-SPEC.md` | Spec v0.1 (lịch sử) |
| `01-EXECUTION-PROMPTS.md` | Prompt cho Claude Code / Codex / Gemini |

## Quy trình phát triển
1. Duyệt `docs/10-implementation-plan.md`, trả lời câu hỏi.
2. Claude Code triển khai từng Phase (Prompt B) trên branch riêng từ `feature/ai-skill-studio-v2`.
3. Codex review (Prompt C). Gemini phân tích bài học và test nghiệp vụ (Prompt D/E).
4. Test native Windows và Optitex do người có máy thật thực hiện.

## Cài đặt và chạy
Sẽ bổ sung ở Phase 1. Người dùng cuối sẽ nhận installer, không cần cài Python, không cần API key để ghi thao tác.

## Lưu ý
Không đóng gói binary hay license Optitex. Xác minh phiên bản, license và khả năng Script Builder/SDK trên máy thật trước khi tự động hóa.
