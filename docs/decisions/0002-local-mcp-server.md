# ADR-0002 — Local MCP Server làm cầu nối tới Optitex

- Trạng thái: **PROPOSED**
- Ngày: 2026-12-17

## Bối cảnh
V2 yêu cầu MCP Connection Manager và Local MCP Server nếu chưa có server chính thức. Không tìm thấy MCP server chính thức của Optitex. Máy dev có một MCP local `optitex` ngoài repo (chưa rõ nguồn gốc).

## Quyết định đề xuất
- Server riêng của dự án `ai-skill-studio-optitex`, Python + MCP SDK chính thức, transport **stdio**, chạy là tiến trình con của Studio. Không mở cổng mạng.
- Studio là MCP client duy nhất ở chế độ live; Claude Code có thể dùng server cho dev qua `.mcp.json`.
- Mọi tool có trạng thái xác minh; tool thay đổi trạng thái cần `confirmation_token` gắn plan hash, một lần, hết hạn ngắn.
- Execution Engine chỉ điều khiển ứng dụng qua MCP tool (demo server cho Gate A).
- Backend theo ưu tiên: SDK (nếu có) → batch Script Builder → UIA → CV → chuột/phím.

## Phương án khác
- Gọi adapter trực tiếp trong tiến trình Studio (không MCP): đơn giản hơn, nhưng V2 yêu cầu MCP và agent ngoài không dùng lại được.
- HTTP/SSE transport: dễ bị tiến trình khác gọi; không cần cho MVP.

## Hệ quả
- Thêm một tiến trình cần đóng gói và giám sát (restart, timeout).
- Tách biệt rõ quyền điều khiển ứng dụng khỏi UI; test contract độc lập.
- Quyết định về code `pattern_pilot` chờ Q2.
