# 05 — Đặc tả MCP Tool (Local Optitex MCP Server)

> Đây là **đề xuất kiến trúc**. Không tool nào được giả định là API có sẵn của Optitex. Mỗi tool chỉ được bật ở chế độ live khi `capability-probe.md` có bằng chứng `VERIFIED-EXEC`.

## 1. Server
- Tên: `ai-skill-studio-optitex`. Python, thư viện MCP SDK chính thức, transport **stdio**. Được Studio khởi chạy như tiến trình con. Không cổng mạng.
- Mỗi tool có: `inputSchema` (JSON Schema), `annotations` (`readOnlyHint`, `destructiveHint`), trạng thái xác minh trong mô tả và trong tool riêng `get_capabilities`.
- Tool thay đổi trạng thái (`execute_action`, `export_pattern`) yêu cầu `confirmation_token` do Studio cấp sau khi người dùng xác nhận; token gắn với plan hash, dùng một lần, hết hạn ngắn.
- Mọi đường dẫn phải nằm trong sandbox root mà Studio cấu hình cho phiên. File gốc chỉ được đọc để copy.
- Audit log JSONL cho mọi lời gọi.

## 2. Tool

| Tool | Mục đích | Backend dự kiến | Read-only | Trạng thái |
|---|---|---|---|---|
| `get_capabilities` (bổ sung) | danh sách tool + trạng thái xác minh + bằng chứng | nội bộ | ✓ | thiết kế |
| `get_application_info` | tìm process PDS/Marker, phiên bản file exe, đường dẫn cài, cửa sổ | Win32 (Toolhelp, version resource, EnumWindows) | ✓ | khả thi, NOT TESTED |
| `connect_application` | gắn phiên với PID+HWND đã chọn, lưu profile | Win32 | ✓ (không đổi app) | NOT TESTED |
| `disconnect_application` | hủy phiên | nội bộ | ✓ | thiết kế |
| `get_window_state` | title, foreground, minimized, client rect, DPI, dialog đang mở (owner), file đang mở (nếu đọc được từ title) | Win32 + UIA | ✓ | NOT TESTED (CP-05) |
| `get_screenshot` | ảnh vùng client của cửa sổ đã kết nối | PrintWindow / BitBlt | ✓ | NOT TESTED (CP-06) |
| `get_ui_elements` | cây UIA giới hạn độ sâu của cửa sổ đã kết nối | UIA | ✓ | NOT TESTED (CP-05) |
| `get_pattern_info` | danh sách mảnh, kích thước, size từ **bản sao** file | batch `@OPEN` + `@EXPORT /FORMAT=DXF|AAMA` → parser DXF | ✓ (với file gốc) | OBSERVED-SCHEMA; CP-02, CP-04 |
| `export_pattern` | xuất bản sao ra định dạng cho phép vào sandbox | batch `@EXPORT` | ✗ (tạo file) | OBSERVED-SCHEMA; CP-02 |
| `execute_action` | chạy **một semantic action** trong whitelist trên bản sao | batch template (vd `@CHANGESEAM`), UIA (sau CP-05) | ✗ | DISABLED cho tới khi từng action được xác minh |

### 2.1 `execute_action` — whitelist action
Input: `{ "action": "<id>", "args": {...}, "target_file": "<sandbox path>", "confirmation_token": "..." }`.
- `action` phải thuộc `ActionRegistry`. Mỗi entry: id, backend, template batch có kiểu (sinh từ schema `.sbc`), schema tham số (kiểu, min/max, enum, đơn vị), pre/postcondition, trạng thái xác minh, bằng chứng.
- Không có action "chạy script tùy ý" hay "click tọa độ" trong registry live.
- Ví dụ action ứng viên (chưa bật): `optitex.pds.set_basic_seam` (`@CHANGESEAM#2`: `/PIECE`, `/SEAM`, `/FRPNT`, `/TOPNT`, `/CLEARE`), `optitex.pds.reseam` (`@RESEAM`), `optitex.pds.save_copy` (`@SAVE` vào sandbox).

### 2.2 Bằng chứng tham khảo từ schema `.sbc` (chưa chạy)
- `@OPEN` (1 tham số), `@SAVE` (4), `@EXPORT` (18; `/FILE`, `/FORMAT` ∈ DXF, AAMA, ASTM, CADL, IGES, XML, LEATHER, VIRTEK, AI; `/XSC`, `/YSC`; `/SZ` ALL|VISIBLE…), `@CHANGESEAM#2` (5).
- Đơn vị của các tham số Float (vd `/SEAM`) **chưa biết** — phải đo ở CP-03.

## 3. Lỗi chuẩn
`APP_NOT_FOUND`, `NOT_CONNECTED`, `WINDOW_CHANGED`, `UNKNOWN_DIALOG`, `CAPABILITY_DISABLED`, `PATH_OUTSIDE_SANDBOX`, `CONFIRMATION_REQUIRED`, `TIMEOUT`, `BATCH_FAILED` (kèm exit code, log đã lọc), `LICENSE_UNAVAILABLE`, `VERIFY_FAILED`.

## 4. Demo MCP server
`ai-skill-studio-demo`: cùng bộ tool, điều khiển `demo-target.exe`, dùng cho Gate A và test tự động. Không bao giờ báo thành công giả.

## 5. Quan hệ với MCP `optitex` đã có trên máy dev
Máy dev có MCP local `optitex` (thư mục `pattern_pilot`) với `run_optitex_batch`, `read_pattern_info`, `optitex_live_window`… Chưa biết nguồn gốc/giấy phép code. Phương án: (a) tái sử dụng làm backend batch, (b) tham khảo, (c) bỏ qua — chờ Q2. Trong mọi trường hợp, server của dự án phải có gating, sandbox và confirmation token như trên.
