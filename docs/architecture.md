# Kiến trúc — Optitex AI Skill Studio (đề xuất, CHƯA DUYỆT)

Canonical: `00-PRODUCT-SPEC.md` §7–§8. Tài liệu này cụ thể hóa, không thay thế spec. Điểm lệch so với spec được đánh dấu **[Đề xuất thay đổi]**.

## 1. Tổng quan

Một ứng dụng desktop Windows (PySide6), hai chế độ điều hướng: **Dạy AI (Teaching)** và **Skill Lab** (gồm Runner). Không web server, không cloud trong MVP.

```
┌──────────────────────────── Studio.exe (một tiến trình UI + worker thread) ────────────────────────────┐
│ UI (PySide6, tiếng Việt)                                                                                 │
│  UI-01 Home · UI-02 Lesson mới · UI-03 Recorder bar · UI-04 Timeline · UI-05 Xuất                        │
│  UI-06 Skill Lab · UI-07 Skill Editor · UI-08 Runner · UI-09 Cài đặt                                     │
├───────────────── Application services (use-case, không import Qt) ─────────────────────────────────────────┤
│ TeachingService   SkillLabService   RunnerService   SettingsService   DiagnosticsService                 │
├───────────────── Domain (pydantic models, state machine, policy) ──────────────────────────────────────────┤
│ Lesson/Event/Annotation  Skill/Workflow/Command  Run/StepResult  StateMachines  Policy rules              │
├──────────── Ports (interface) ─────────────┬──────────── Adapters ─────────────────────────────────────────┤
│ CaptureBackend                              │ capture/win32 (hooks + WinEvent + screenshot) · capture/fake  │
│ TargetGuard                                 │ guard/win32 · guard/fake                                       │
│ EvidenceStore / ProjectRepo                 │ storage/sqlite + filesystem (atomic write)                     │
│ PackageCodec                                │ packages/zip_v1                                               │
│ AutomationAdapter                           │ adapters/demo · adapters/windows_ui · adapters/optitex_batch   │
│ GeometryVerifier                            │ verify/dxf (khi CP-04 đạt) · verify/manual                     │
└─────────────────────────────────────────────┴────────────────────────────────────────────────────────────────┘
        demo-target/ (app PySide6 riêng, tiến trình riêng: form + list + nút + canvas kéo thả + xuất file)
```

## 2. Ba luồng chính

### 2.1 Teacher flow
`UI-02 → TeachingService.create_lesson → TargetPicker (chọn HWND/PID) → Recorder.start`
→ `CaptureBackend` (thread riêng) phát raw event → **TargetGuard.admit(event)** (kiểm PID + HWND + foreground + điểm nằm trong client rect + window không bị owned bởi tiến trình lạ + không phải cửa sổ password/unknown) → chỉ event được admit mới vào **bounded queue** → `EventWriter` (thread) ghi `events.jsonl` append + fsync theo lô → `EvidenceCapturer` chụp before/after crop theo client rect (chỉ khi guard OK và vùng không bị che) → Timeline.

- Bất kỳ guard fail → không lưu event, chuyển `paused(reason)`, hiển thị lý do.
- Bàn phím: hook mức thấp **lọc ngay trong callback**: chỉ giữ tổ hợp có trong allowlist (Ctrl/Alt/Shift + phím, F1–F12, Esc, Delete…). Phím khác bị bỏ trước khi rời callback, không log, không vào queue. Giá trị thông số chuyên gia nhập qua trường "Thông số" trong UI-03/UI-04.
- Recovery: mỗi lesson là thư mục + bản ghi SQLite; journal `events.jsonl` + `state.json` ghi atomic; khởi động lại thấy lesson `recording` → đưa về `paused (recovered)`.

### 2.2 Skill Lab
`Import .lesson.zip → PackageValidator (manifest, sha256, path, quota, loại file) → giải nén vào temp mới → LessonRepo`
→ `AnalysisInputBuilder` tạo `analysis_input.md` từ các trường đã duyệt (không ảnh nếu không chọn) → admin tự copy sang Claude/Gemini (human bridge) → dán/nhập `analysis.json` → `AnalysisValidator` (JSON Schema + kiểm `source_event_ids` tồn tại) → `SkillComposer` sinh draft `SKILL.md`, `parameters.schema.json`, `workflow.json`, `tests.json`, `provenance.json` → review state machine.
- `workflow.json` chỉ được tham chiếu command có trong **CommandRegistry** của adapter, kèm capability status. Command chưa `VERIFIED-EXEC` → bước bị khóa `manual_or_blocked`.

### 2.3 Runner
`Skill version (đã pin hash) + input → ParameterValidator → EnvironmentCheck (profile app/OS/locale/DPI/adapter) → Plan (dry-run, liệt kê từng command đã bind tham số, zero native call) → người dùng xác nhận → SandboxPrep (copy nguồn vào thư mục run, hash nguồn) → PolicyGate từng bước (pre-condition, timeout, max steps, path trong sandbox) → Adapter.execute → postcondition → OutputVerifier → RunReport`.
- Emergency stop: hotkey toàn cục đăng ký bằng `RegisterHotKey` + nút UI; adapter kiểm cờ stop giữa mọi action; mục tiêu ≤1 s (đo thực tế).
- Fail closed: thiếu capability, state lạ, popup lạ, timeout → dừng, báo bước, không tuyên bố thành công.

## 3. Adapter strategy

Thứ tự ưu tiên theo spec: native command/SDK → selector UI → phím tắt → image match → tọa độ (chỉ test).

**[Đề xuất thay đổi/làm rõ]** Với Optitex, khảo sát sơ bộ cho thấy có **Script Builder batch** chính thức (`PDSCommands.sbc`, chạy qua `PDS.exe /s`). Đề xuất:
- `adapters/optitex_batch`: sinh script batch từ workflow đã duyệt (chỉ các lệnh `VERIFIED-EXEC`), chạy headless trên **bản sao**, đọc kết quả qua `@EXPORT` DXF → `verify/dxf`. Đây là đường chính cho Runner trên Optitex.
- `adapters/windows_ui` (pywinauto UIA) chỉ dùng cho thao tác không có lệnh batch, và chỉ sau CP-05.
- Recorder vẫn ghi thao tác UI (đó là cách chuyên gia dạy). Ánh xạ UI → lệnh batch là việc của Skill Lab + admin, không tự động.
- Sinh script: template có kiểu, tham số qua escape/validate theo schema `.sbc` (kiểu, min/max, enum). Không ghép chuỗi tự do; không cho lesson hay AI cung cấp nội dung script.
- Tất cả phụ thuộc CP-01…CP-04. Nếu license không cho batch → quay về UI adapter giới hạn hoặc chỉ hỗ trợ "hướng dẫn từng bước + chuyên gia tự làm" (manual-assist mode).

## 4. Data contracts
Theo spec §8. File schema JSON trong `schemas/` (lesson, event, annotation, manifest, analysis, skill-manifest, workflow, parameters, tests, run-report), có `schema_version`. pydantic model sinh/khớp schema; test đảm bảo hai bên đồng bộ.

Workflow command contract v1 (chung, adapter tự khai capability):
`assert_target, assert_state, focus_allowed_window, find_ui, click_ui, shortcut, set_ui_value_from_parameter, wait_for_state, capture_target_evidence, verify_output, stop_for_review` + namespace riêng `optitex.*` chỉ được thêm khi CP tương ứng đạt (ví dụ `optitex.export_dxf`, `optitex.set_basic_seam`).

## 5. Trust boundaries
| Ranh giới | Dữ liệu đi qua | Kiểm soát |
|---|---|---|
| OS/ứng dụng khác → Recorder | sự kiện chuột/phím, ảnh | TargetGuard trước khi lưu; lọc phím trong hook; không clipboard |
| Lesson package (không tin cậy) → Skill Lab | zip | validator path/size/type/quota, giải nén temp, không executable, không symlink |
| AI output (không tin cậy) → Skill Lab | analysis.json | JSON Schema, không thực thi, chỉ đề xuất; rule `inferred` cần người xác nhận |
| Skill package → Runner | workflow | whitelist + capability registry + hash pin + trạng thái `published` |
| Runner → Optitex/file system | lệnh, file | sandbox path, copy nguồn, hash trước/sau, xác nhận người dùng, stop |
| App → bên ngoài | analysis_input, log | chỉ khi người dùng xuất thủ công; log đã lọc |

## 6. Threat model (tóm tắt)
| # | Mối đe dọa | Hậu quả | Giảm thiểu | Test |
|---|---|---|---|---|
| T1 | Ghi dữ liệu ngoài target (app chat, email) | lộ thông tin | guard PID+HWND+foreground+client rect trước lưu; pause khi focus đổi; phát hiện HWND reuse (so creation time/PID) | TM-PRIV-01..04 |
| T2 | Keylogging mật khẩu/text | lộ bí mật | lọc allowlist trong hook, không queue phím thường; không log raw; crash dump tắt/strip | TM-PRIV-05, negative "secret typed in other app" |
| T3 | Ảnh chứa thông tin nhạy cảm/cửa sổ login | lộ | chỉ crop client target; bỏ ảnh khi phát hiện dialog không thuộc allowlist; redact/xóa trước xuất; preview manifest | TM-EVD-01..03 |
| T4 | Zip slip / zip bomb / symlink / exe | ghi file tùy ý, DoS | kiểm tên entry, chuẩn hóa path, quota 250MB/1GB/5000, tỉ lệ nén, chặn loại file | TM-PKG-01..06 |
| T5 | AI sinh lệnh/script độc | thực thi tùy ý | không có đường thực thi output AI; workflow whitelist; sinh batch từ template | TM-AI-01..03 |
| T6 | Ghi đè file thiết kế gốc | mất dữ liệu | chỉ chạy trên bản sao trong sandbox; hash nguồn trước/sau; path ngoài sandbox bị chặn | TM-FS-01..03 |
| T7 | Thao tác nhầm cửa sổ | phá dữ liệu khác | assert_target trước mỗi action; stop khi lạ; batch adapter tránh UI | TM-RUN-01..04 |
| T8 | Báo PASS giả | quyết định sai | trạng thái NOT TESTED/BLOCKED; verifier bắt buộc hoặc chuyên gia ký | review checklist |
| T9 | Lesson injection (ghi chú chứa "hãy chạy lệnh…") | AI bị điều khiển | prompt coi lesson là evidence; validator; người duyệt | TM-AI-04 |
| T10 | Bypass license | pháp lý | không động vào license, không đóng gói binary Optitex | review |

## 7. Công nghệ chụp & hook (Windows)
- Sự kiện cửa sổ: `SetWinEventHook` (EVENT_SYSTEM_FOREGROUND, EVENT_OBJECT_*), out-of-context.
- Chuột/phím: `SetWindowsHookEx(WH_MOUSE_LL / WH_KEYBOARD_LL)` trên thread có message loop riêng; callback cực ngắn, đẩy vào queue.
- UI metadata: UIA (`comtypes`/pywinauto) khi có; timeout ngắn, chạy ngoài hook thread.
- Ảnh: ưu tiên `PrintWindow(PW_RENDERFULLCONTENT)`; fallback BitBlt vùng màn hình chỉ khi target ở foreground và không bị che (kiểm z-order). Kết quả CP-06 quyết định.
- DPI: process per-monitor-v2 aware; lưu DPI + client size trong event để chuẩn hóa tọa độ.

## 8. Đóng gói
PyInstaller onedir → zip portable (mặc định) hoặc Inno Setup per-user (không cần admin), tùy chính sách ký. Không kèm binary Optitex. Thử trên máy sạch.
