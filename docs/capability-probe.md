# Capability Probe — Optitex & môi trường

Mục đích: ghi lại những gì **đã thấy bằng chứng** trên máy thật, và những gì còn phải khảo sát. Chỉ lệnh có trạng thái `VERIFIED-EXEC` mới được bật trong adapter.

Thang trạng thái:
- `OBSERVED-SCHEMA` — lệnh có trong file schema chính thức của Optitex (.sbc), CHƯA chạy thử.
- `VERIFIED-EXEC` — đã chạy trên bản sao, kết quả được kiểm bằng verifier/chuyên gia, có log.
- `NOT TESTED` / `BLOCKED` / `UNKNOWN`.

## 1. Khảo sát sơ bộ ngày 2026-12-17 (chỉ đọc, không chạy lệnh Optitex)

Nguồn: công cụ MCP local `optitex` đang cài trên máy dev (`admin-pc`), lệnh `check_optitex_environment`, `search_optitex_commands`, `get_command_schema`. Không mở PDS, không chạy batch, không đọc file thiết kế.

| Hạng mục | Kết quả | Trạng thái |
|---|---|---|
| OS máy dev | Windows x64 (win32) | OBSERVED |
| Optitex | Bản 25, `C:\Program Files\Optitex\Optitex 25\App` | OBSERVED |
| Binary | `PDS.exe`, `Mark.exe`, `shell.exe`, `ConversionTool.exe`, `OptiExtract.exe` có mặt; `AutoNesterLM.exe` không có | OBSERVED |
| Converters | `PdsExport.exe`, `Converter1..5.exe` có mặt | OBSERVED |
| Script Builder schema | `PDSCommands.sbc`: 61 lệnh / 349 tham số; `MarkerCommands.sbc`: 43 lệnh / 336 tham số | OBSERVED-SCHEMA |
| Cách chạy batch | MCP báo chế độ `PDS.exe / Mark.exe với /s <script>` | NOT TESTED (chưa chạy trong dự án này) |
| License cho batch/Script Builder | — | UNKNOWN |
| Build, locale UI, đơn vị mặc định | — | UNKNOWN |
| UIA/MSAA exposure của cửa sổ PDS | Không có cửa sổ PDS nào mở lúc khảo sát | NOT TESTED |
| Canvas PDS chụp được bằng PrintWindow/BitBlt | — | NOT TESTED |
| Python / Git / PySide6 trên máy dev | Không chạy được lệnh shell từ phiên lập kế hoạch | NOT TESTED |
| Thư mục dự án | Chỉ có 3 file (spec, prompts, README), chưa phải git repo | OBSERVED |

### Lệnh Optitex liên quan pilot (từ schema, CHƯA chạy)
| Lệnh | Nhãn | Tham số chính | Trạng thái |
|---|---|---|---|
| `@CHANGESEAM#2` | Set Basic Seam | `/PIECE` (Text), `/SEAM` (Float), `/FRPNT`, `/TOPNT` (Text), `/CLEARE` (Yes/No) | OBSERVED-SCHEMA; đơn vị của `/SEAM` UNKNOWN |
| `@CHANGESEAM` | Change Seam Values | 7 tham số | OBSERVED-SCHEMA |
| `@RESEAM` | Reseam | 1 tham số | OBSERVED-SCHEMA |
| `@SAVE` (PDS) | Save style as pds/pdl | 4 tham số | OBSERVED-SCHEMA |
| `@EXPORT` (PDS) | Export | `/FILE`, `/FORMAT` ∈ {DXF, AAMA, ASTM, CADL, IGES, XML, LEATHER, VIRTEK, AI}, `/XSC`, `/YSC`, `/SZ` ALL/VISIBLE… (18 tham số) | OBSERVED-SCHEMA |
| `@OPEN` (PDS) | Open PDS file | 1 tham số | OBSERVED-SCHEMA |

### Ghi chú quan trọng
- Trên máy đã có một MCP local tên `optitex` (thư mục làm việc `C:\Users\Admin\work\pattern_pilot\runtime`) với các công cụ như `run_optitex_batch`, `read_pattern_info` (xuất DXF-AAMA để đọc kích thước mảnh), `compare_patterns`, `resize_pattern`. Đây **không thuộc repo này**; quan hệ với dự án cần người dùng xác nhận (xem câu hỏi Q2 trong `10-implementation-plan.md`). Không được coi các công cụ đó là adapter đã kiểm chứng.
- Có schema batch chính thức ⇒ hướng "native command adapter" khả thi hơn UI automation cho Runner. Nhưng việc chuyên gia thao tác bằng UI không tự sinh ra lệnh batch; ánh xạ thao tác → lệnh là bước admin + AI làm ở Skill Lab, phải được kiểm chứng.

## 2. Spike cần làm (Phase 2 — Optitex MCP PoC)

| ID | Câu hỏi | Cách thu bằng chứng | Bằng chứng cần lưu |
|---|---|---|---|
| CP-01 | License có cho chạy `PDS.exe /s` không, có popup license/hộp thoại chặn không? | Chạy script batch rỗng (mở + đóng) trên file mẫu không mật | log stdout/exit code, ảnh popup (nếu có, có đồng ý) |
| CP-02 | `@OPEN` → `@EXPORT` DXF-AAMA → file ra đúng, nguồn không đổi | Chạy trên bản sao; hash nguồn trước/sau | script, hash, file DXF, kết quả parser |
| CP-03 | `@CHANGESEAM` trên bản sao: đơn vị `/SEAM`, phạm vi mảnh/đoạn | 3 giá trị khác nhau, export DXF, đo bằng parser, chuyên gia xác nhận | bảng giá trị ↔ đo được, chữ ký chuyên gia |
| CP-04 | Parser DXF (ezdxf hoặc tương đương) đọc đúng đường cắt/đường may của AAMA | So kích thước parser với số đo Optitex hiển thị | bảng so sánh, sai lệch |
| CP-05 | UIA/MSAA: menu, dialog, ribbon PDS có lộ tên/automation id không? | Inspect.exe / Accessibility Insights / pywinauto `print_control_identifiers` | ảnh cây control, file dump |
| CP-06 | Chụp vùng cửa sổ PDS (canvas OpenGL/DirectX?) bằng PrintWindow vs BitBlt | Script thử 3 cách, kiểm che khuất | ảnh mẫu (dùng file không mật) |
| CP-07 | Locale/đơn vị/DPI của máy chuyên gia | Hỏi + chụp About/Preferences | bảng profile |
| CP-08 | PDS có log/lịch sử lệnh khi thao tác UI không (giúp map UI → lệnh)? | Tìm trong Preferences/thư mục user; hỏi nhà cung cấp | kết quả, đường dẫn |
| CP-10 | Optitex SDK/API chính thức (ưu tiên 1) có tồn tại và được cấp quyền không? | Hỏi công ty/nhà cung cấp; tìm tài liệu trong thư mục cài đặt | tài liệu, giấy phép |
| CP-09 | Hook chuột/phím mức thấp + SetWinEventHook có hoạt động khi PDS chạy (quyền, UAC)? | Prototype trong spike M1 trên demo + PDS | log sự kiện đã lọc |

Kết quả từng spike được ghi vào mục 3 bên dưới, kèm ngày, máy, người thực hiện.

## 3. Nhật ký kết quả
_(chưa có — chờ duyệt plan)_
