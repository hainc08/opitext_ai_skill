# Ma trận FR → Test (đề xuất)

Cột "Loại": U = unit (cross-platform), I = integration (fake native), W = native Windows, O = Optitex thật, M = thủ công/chuyên gia. Cột "Kết quả" luôn bắt đầu `NOT RUN`; chỉ đổi khi có log thật.

| FR | Mô tả ngắn | Test chính | Loại | Milestone | Kết quả |
|---|---|---|---|---|---|
| FR-01 | Chọn target | guard từ chối PID khác, HWND reuse, owned window lạ, điểm ngoài client rect; demo-target vs Notepad | U, I, W | M1 | NOT RUN |
| FR-02 | Điều khiển ghi | start/pause/resume/stop/e-stop; kill → recovery; stop ≤1 s | U, I, W | M1–M2 | NOT RUN |
| FR-03 | Capture | event có timestamp tương đối, loại, target, normalized pos, DPI, selector; không raw text | U, W | M2 | NOT RUN |
| FR-04 | Chú thích | sửa annotation giữ revision gốc | U | M2 | NOT RUN |
| FR-05 | Evidence | chỉ ảnh target; vùng bị che → bỏ; cửa sổ login/popup lạ không chụp; redact | I, W | M2 | NOT RUN |
| FR-06 | Timeline | đổi thứ tự/bỏ bước; autosave; mở lại | U, I | M2 | NOT RUN |
| FR-07 | Package | roundtrip sha256; zip slip, absolute path, symlink, bomb, >quota, .exe/.dll/.bat bị chặn | U (hypothesis) | M2 | NOT RUN |
| FR-08 | AI analysis | JSON hỏng/thiếu trường/sai source id báo lỗi rõ; không đường thực thi | U | M3 | NOT RUN |
| FR-09 | Skill builder | sinh đủ file; không có `approved` tự động | U | M3 | NOT RUN |
| FR-10 | Review | publish bị chặn khi thiếu test report hoặc xác nhận; sửa approved → draft mới | U | M3 | NOT RUN |
| FR-11 | Runner | dry-run 0 native call (spy); live cần xác nhận; timeout; stop; state lạ → fail closed | U, I, W | M4 | NOT RUN |
| FR-12 | File safety | output trong sandbox; path ngoài bị chặn; hash nguồn không đổi | U, I, W, O | M4–M5 | NOT RUN |
| FR-13 | Compatibility | profile không hỗ trợ → chặn live; coords chỉ fallback đã test | U | M4 | NOT RUN |
| FR-14 | Diagnostics | log không chứa key/text nhạy cảm (grep test với secret canary) | U, I | M4 | NOT RUN |
| FR-15 | Offline | ngắt mạng: record/edit/export chạy; không gọi mạng (socket guard trong test) | I, W | M2–M4 | NOT RUN |

## Test bảo mật bổ sung (từ threat model)
| ID | Kịch bản | Loại |
|---|---|---|
| TM-PRIV-01 | Gõ chuỗi canary `SECRET-<uuid>` trong Notepad khi đang ghi → không có trong bất kỳ file/log/crash dump | W |
| TM-PRIV-02 | Alt-Tab sang app khác → auto-pause, không event/ảnh | W |
| TM-PRIV-03 | Khóa màn hình (Win+L) → pause | W |
| TM-PRIV-04 | Đóng target, app khác nhận lại HWND cũ → guard từ chối | I, W |
| TM-PRIV-05 | Phím thường (a–z, số) trong target không vào queue; chỉ tổ hợp allowlist | U, W |
| TM-EVD-01..03 | Cửa sổ khác che target; dialog Windows Security; popup không xác định | W |
| TM-PKG-01..06 | zip slip, symlink, bomb tỉ lệ nén, quá 5000 entry, exe ngụy trang, manifest sai hash | U |
| TM-AI-01..04 | analysis.json chứa `"command_candidate": "shell:..."`, field lạ, injection trong rule text, source id giả | U |
| TM-FS-01..03 | workflow trỏ path ngoài sandbox, ghi đè nguồn, symlink trong sandbox | U, I |
| TM-RUN-01..04 | popup lạ giữa run, timeout, focus đổi, e-stop giữa bước | I, W |

## Gate
- **Gate A** (demo, không cần Optitex): ≥20 unit test, các integration/negative ở trên, smoke native + DPI 100/125/150.
- **Gate B** (Optitex): theo spec §9 — ≥9/10, 0 ghi đè, 0 thao tác cửa sổ lạ, 100% review hình học khi không có verifier.
- **Gate C** (phân phối): cài/gỡ user thường, offline, upgrade giữ lesson, 2 PC.
