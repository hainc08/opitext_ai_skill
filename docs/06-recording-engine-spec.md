# 06 — Đặc tả Recording Engine

## 1. Nguyên tắc
- Chỉ ghi cửa sổ người dùng cho phép (allowlist exe + PID + HWND đã chọn).
- Không ghi mật khẩu, clipboard, văn bản gõ tự do, hoạt động app khác.
- Tự pause khi: mất focus, khóa màn hình, cửa sổ target đóng/HWND đổi, dialog không thuộc owner của target, dialog hệ thống (UAC, Windows Security), không xác minh được target.
- Độc lập với Execution Engine. MCP chỉ là nguồn trạng thái tùy chọn.
- Tọa độ lưu dạng **normalized theo client rect** + DPI; không bao giờ gọi là tọa độ CAD.

## 2. Thành phần
| Thành phần | Mô tả |
|---|---|
| `CaptureBackend` | interface `start(target) / pause() / resume() / stop() / capabilities()`; triển khai `win32` và `fake` |
| Hook thread | message loop riêng; `WH_MOUSE_LL`, `WH_KEYBOARD_LL`, `SetWinEventHook` (foreground, destroy, show). Callback ngắn, không I/O |
| `KeyFilter` | trong callback: chỉ cho qua tổ hợp có modifier (Ctrl/Alt/Win) hoặc phím chức năng trong allowlist; phím khác bị bỏ, không lưu, không đếm theo ký tự |
| `TargetGuard` | kiểm PID, HWND, creation time process, foreground, điểm trong client rect, owner chain, class name dialog; trả `admit/deny(reason)` |
| `EventQueue` | bounded; tràn ⇒ pause với lý do, không mất sự kiện đã nhận im lặng |
| `EventWriter` | ghi `events.jsonl` + SQLite theo lô, fsync; `state.json` atomic |
| `EvidenceCapturer` | before/after cho click/drag/shortcut; crop client rect; kiểm che khuất bằng z-order; fail ⇒ không ảnh + `evidence_quality=missing` |
| `UiProbe` | UIA element tại điểm click (tên, control type, automation id) với timeout ≤150 ms, ngoài hook thread |
| `StateProbe` | gọi MCP `get_window_state` nếu đã kết nối (không chặn ghi) |
| `MediaRecorder` (tùy chọn, mặc định TẮT) | voice: micro, chỉ khi người dùng bấm giữ "Ghi chú giọng nói"; video: vùng client target, tạm dừng cùng guard |
| `EmergencyStop` | `RegisterHotKey` toàn cục (mặc định Ctrl+Alt+Pause, đổi được) + nút; dừng mọi capture ≤1 s |
| `Recovery` | lúc khởi động thấy phiên `recording` ⇒ chuyển `paused(recovered)`, giữ event đã commit |

## 3. Dữ liệu một event (`events.jsonl`)
```json
{"event_id":"…","seq":12,"monotonic_ms":48231,"action_type":"click","button":"left",
 "target":{"alias":"pds-main","pid_hash":"…","hwnd_alias":"w1"},
 "normalized_pos":[0.412,0.233],"client_bounds":[0,0,1600,900],"dpi":120,
 "ui_element":{"name":"Seam","control_type":"Button","automation_id":null},
 "screenshot_before":"evidence/012-before.png","screenshot_after":"evidence/012-after.png",
 "pre_state":{"title_hash":"…","dialog":null},"post_state":{"dialog":"Seam Properties"},
 "important":false,"evidence_quality":"ok"}
```
Không có trường chứa ký tự gõ. Tham số do chuyên gia nhập trong Studio (`param_values_json` của phiên, hoặc annotation kind=`parameter`).

## 4. Chức năng người dùng
Start, Pause, Resume, Stop, Ghi chú (gắn bước gần nhất), Đánh dấu quan trọng, DỪNG KHẨN, Xem lại timeline (phát tuần tự ảnh + hành động, không điều khiển app), Xóa bước (đánh dấu `deleted`, giữ revision), Sửa bước (tạo revision), Ghi thêm ví dụ.

## 5. File đầu vào / đầu ra
- File đầu vào: Studio copy vào `sessions/<id>/sandbox/input/`, ghi sha256; chuyên gia mở **bản sao** trong Optitex (Studio nhắc và kiểm title cửa sổ nếu đọc được).
- File output chuẩn: đính kèm sau khi ghi; lưu `expected/` + sha256.

## 6. Spike bắt buộc trước khi xây (Phase 1/2)
CP-06 (chụp canvas), CP-09 (hook với PDS, quyền), đo e-stop, đo overhead ảnh before/after với thao tác nhanh.

## 7. Test
TM-PRIV-01..05, TM-EVD-01..03, recovery (kill tiến trình), queue overflow, DPI 100/125/150, multi-monitor, Alt-Tab, Win+L, dialog Windows Security.
