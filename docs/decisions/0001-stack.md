# ADR-0001 — Chọn stack MVP

- Trạng thái: **PROPOSED** (chờ người dùng duyệt)
- Ngày: 2026-12-17 (cập nhật cho V2 cùng ngày)

## Bối cảnh
Spec §7 đề xuất Python 3.12 + PySide6 + pydantic/JSON Schema + SQLite + pytest + pywin32/pywinauto + PyInstaller. Ứng dụng phải chạy offline trên Windows 10/11 x64, người dùng không biết code, cần hook Win32, chụp vùng cửa sổ, UIA, và (có thể) gọi Optitex batch.

## Phương án đã cân nhắc
| Tiêu chí | A. Python 3.12 + PySide6 | B. C# .NET 8 + WPF/WinUI | C. Electron/Tauri + native helper |
|---|---|---|---|
| Truy cập Win32/UIA | tốt qua pywin32/ctypes/comtypes, pywinauto | rất tốt, native | cần helper native riêng |
| Tốc độ phát triển với AI agent | cao, test cross-platform domain dễ | trung bình–cao | trung bình |
| Đọc DXF để verify | `ezdxf` trưởng thành | thư viện ít hơn | qua helper |
| Đóng gói | PyInstaller (dễ bị AV báo nhầm, cần ký) | MSIX/installer chuẩn | nặng |
| Test domain trên Linux CI | có | có (.NET), UI thì không | có |
| Phù hợp spec | khớp | lệch spec | lệch spec |

## Quyết định đề xuất
Chọn **A** như spec, với các bổ sung:
- Quản lý môi trường: `uv` + `pyproject.toml` + lockfile; pin sau khi kiểm thử trên Windows thật.
- Chất lượng: `ruff` (lint + format), `pyright` (strict cho `domain/`), `pytest`, `pytest-qt`, `hypothesis` (path/zip/parameter binding).
- Native: `pywin32`, `comtypes`, `pywinauto` (chỉ trong `capture/`, `adapters/windows_ui`).
- Ảnh: `Pillow`; `mss` chỉ nếu CP-06 chứng minh crop/isolation đúng.
- Verify hình học: `ezdxf` (sau CP-04).
- Schema: pydantic v2 + `jsonschema` để validate file nhập từ ngoài.
- V2: MCP Python SDK chính thức (server + client, stdio) — ADR-0002; `keyring` cho Windows Credential Manager; SDK chính thức của Anthropic, Google GenAI, OpenAI cho Provider Manager — ADR-0003. Pin version sau khi kiểm trên Windows.
- Đóng gói: PyInstaller onedir; installer Inno Setup per-user nếu được phép.
- License: PySide6 LGPLv3 (liên kết động, phân phối nội bộ OK — cần pháp chế xác nhận), pywin32 PSF, ezdxf MIT. Kiểm lại toàn bộ khi chốt lock.

## Hệ quả
- Domain và packages test được trên Linux/macOS CI; capture/adapter native chỉ test trên Windows thật.
- Rủi ro AV false-positive với PyInstaller → cần ký mã hoặc whitelist nội bộ (câu hỏi Q6).
- Nếu sau spike M1, hook/chụp ảnh trong Python không đạt độ trễ ≤1 s hoặc ổn định, cân nhắc helper native nhỏ (C#) cho capture — ghi ADR mới.
