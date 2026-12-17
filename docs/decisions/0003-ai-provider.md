# ADR-0003 — AI Provider Manager

- Trạng thái: **PROPOSED**
- Ngày: 2026-12-17

## Bối cảnh
V2 cần AI Learning trong ứng dụng với Claude, Gemini, OpenAI; vẫn phải ghi offline không cần key; không hard-code model/key; thông báo trước khi gửi dữ liệu thiết kế lên cloud. Tài khoản Claude Code / Gemini Pro / ChatGPT Plus không mặc định cho phép app bên ngoài gọi API.

## Quyết định đề xuất
- Interface `AIProvider` (`list_models`, `test_connection`, `generate_structured`), triển khai `anthropic`, `google`, `openai` bằng SDK chính thức, và `manual` (xuất/nhập file).
- Model là cấu hình (danh sách lấy từ API hoặc nhập tay), không hằng trong code.
- Key qua `keyring` → Windows Credential Manager; không vào DB, log, backup, package, crash report.
- ConsentGate trước mỗi lần gửi (hoặc theo policy quản trị đã duyệt), lưu entity `Consent` với tóm tắt dữ liệu đã gửi.
- Structured output theo `analysis.schema.json`; luôn validate phía Studio.
- CI không gọi API; dùng response ghi sẵn.

## Hệ quả
- Cần quyết định tài khoản API và chính sách dữ liệu (Q4, Q7) trước Phase 5.
- Chi phí theo token, hiển thị ước lượng trước khi gửi.
