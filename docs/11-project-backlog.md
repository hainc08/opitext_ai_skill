# 11 — Project Backlog V2

Mỗi task ≈ 1 PR nhỏ, có test. Ký hiệu: `W` cần Windows thật, `O` cần Optitex có license, `E` cần chuyên gia, `K` cần API key. Ước lượng = ngày công tham khảo.

## Phase 0 — Spec V2
| ID | Task | AC | Est |
|---|---|---|---|
| P0-01 | git init, commit baseline `main`, branch `feature/ai-skill-studio-v2` | lịch sử có commit baseline | 0.1 |
| P0-02 | docs 00–12, ADR 0001–0003 | rà chéo FR↔test↔task | 1 |
| P0-03 | cập nhật CLAUDE/AGENTS/GEMINI/README | trỏ tới V2 | 0.25 |
| P0-04 | người dùng duyệt + trả lời Q1–Q4 | status APPROVED | — |

## Phase 1 — Windows App Foundation
| ID | Task | AC | Est |
|---|---|---|---|
| P1-01 | `pyproject.toml`, uv lock, ruff, pyright, pytest; CI Linux + `windows-latest` | CI xanh với test mẫu | 0.5 |
| P1-02 | `core`: config, DI, event bus, error types, logging có redaction | canary test FR-14 | 1 |
| P1-03 | `storage`: SQLite + migration v1 (Application, Skill, SkillVersion, AuditLog), file store, atomic write | migration test, crash-safe write test | 1.5 |
| P1-04 | `security`: keyring wrapper, path policy (sandbox), redaction | unit + W test keyring | 1 |
| P1-05 | `ui`: shell 8 menu tiếng Việt, theme, DPI | pytest-qt smoke; W DPI 100/125/150 | 1.5 |
| P1-06 | Settings cơ bản (thư mục dữ liệu, allowlist, phím dừng khẩn) | lưu/đọc lại | 0.5 |
| P1-07 | `demo-target/` app: form, list, nút, canvas kéo thả, dialog, xuất file | pytest-qt | 1 |
| P1-08 | PyInstaller onedir build thử (W) | chạy trên máy không Python | 0.5 |
| P1-09 | ADR + docs cập nhật, status | — | 0.25 |

## Phase 2 — Optitex MCP PoC (W O)
| ID | Task | AC | Est |
|---|---|---|---|
| P2-01 | CP-01 batch rỗng + license | bằng chứng trong capability-probe | 0.5 |
| P2-02 | CP-02 `@OPEN`→`@EXPORT` DXF/AAMA trên bản sao, hash nguồn | hash không đổi | 0.5 |
| P2-03 | CP-04 parser DXF (ezdxf) so số đo Optitex | bảng sai lệch | 1 |
| P2-04 | CP-05 UIA tree PDS; CP-06 chụp canvas; CP-09 hook với PDS | dump + ảnh mẫu + kết luận | 1 |
| P2-05 | CP-03 `@CHANGESEAM` 3 giá trị, đơn vị, chuyên gia xác nhận (E) | bảng giá trị↔đo | 1 |
| P2-06 | MCP server skeleton stdio + `get_capabilities` + audit log | MCP Inspector liệt kê tool | 1 |
| P2-07 | `get_application_info`, `connect/disconnect`, `get_window_state` (win32) | W test với PDS + Notepad | 1.5 |
| P2-08 | `get_screenshot`, `get_ui_elements` (nếu CP-05/06 đạt) | W test | 1 |
| P2-09 | batch backend: template có kiểu từ `.sbc`, sandbox, timeout, parse lỗi | unit (mock) + O test | 2 |
| P2-10 | `get_pattern_info`, `export_pattern` (nếu CP-02/04 đạt) | O test, hash nguồn | 1 |
| P2-11 | ActionRegistry + confirmation token + `execute_action` (1 action thử nghiệm) | token sai bị từ chối; O test | 1.5 |
| P2-12 | Demo MCP server + MCP client + màn hình Kết nối MCP | FR-16/17 | 2 |

## Phase 3 — Skill Management
| ID | Task | AC | Est |
|---|---|---|---|
| P3-01 | Lifecycle engine (bảng chuyển trạng thái + audit) | FR-27 mọi cặp | 1 |
| P3-02 | Skill/SkillVersion service, semver, version mới khi sửa PUBLISHED | FR-10 phần versioning | 1 |
| P3-03 | InputParameter model + editor bảng | validate kiểu/đơn vị | 1 |
| P3-04 | SCR-03 Tạo Skill + Dashboard danh sách | FR-18 | 1.5 |

## Phase 4 — Action Recorder (W)
| ID | Task | AC | Est |
|---|---|---|---|
| P4-01 | CaptureBackend interface + fake + RecordingSession state | unit | 1 |
| P4-02 | Win32 hook thread + KeyFilter | TM-PRIV-05 | 2 |
| P4-03 | TargetGuard (PID/HWND/creation time/owner/client rect) | FR-01, TM-PRIV-01..04 | 2 |
| P4-04 | EventQueue + Writer + Recovery | kill→recover | 1.5 |
| P4-05 | EvidenceCapturer + kiểm che khuất | FR-05, TM-EVD | 2 |
| P4-06 | UiProbe (UIA) + StateProbe (MCP tùy chọn) | không chặn ghi khi MCP lỗi | 1 |
| P4-07 | Thanh ghi nổi + e-stop hotkey | ≤1 s đo thật | 1 |
| P4-08 | SCR-04 chuẩn bị phiên (copy file vào sandbox, tham số ví dụ, file chuẩn) | hash | 1 |
| P4-09 | SCR-05 Timeline: xem lại, sửa, xóa, gộp, che ảnh, ghi chú, đánh dấu | FR-04, FR-06 | 2.5 |
| P4-10 | (tùy Q8) MediaRecorder voice/video | FR-19 | 3 |
| P4-11 | Xuất phiên (bản giao sớm) + build | chuyên gia dùng được | 1 |

## Phase 5 — AI Learning Engine (K)
| ID | Task | AC | Est |
|---|---|---|---|
| P5-01 | `analysis.schema.json` v2 + validator | FR-08 | 1 |
| P5-02 | AIProvider interface + manual provider (xuất/nhập) | chạy không cần key | 1 |
| P5-03 | Provider anthropic / google / openai (structured output, ảnh) | test với response ghi sẵn; thử thật khi có key | 3 |
| P5-04 | Settings AI: key (keyring), model, test kết nối | TM-SEC-01..03 | 1 |
| P5-05 | ConsentGate + preview dữ liệu gửi + ước lượng token | TM-SEC-04 | 1 |
| P5-06 | Bước cục bộ: gom action (2), loại thừa (4), so sánh tham số đa phiên (6) | golden | 2 |
| P5-07 | Orchestrator 12 bước, lưu từng bước, chạy lại từng bước | FR-21 | 2 |
| P5-08 | Q&A: AIQuestion/ExpertAnswer, phân tích lại | FR-22 | 1.5 |
| P5-09 | Conflict detection đa phiên | FR-23 | 1 |
| P5-10 | SCR-06 AI học | UI smoke | 1.5 |

## Phase 6 — Review & Testing
| ID | Task | AC | Est |
|---|---|---|---|
| P6-01 | Workflow Generator (candidate → workflow.json whitelist) | không command ngoài whitelist | 1.5 |
| P6-02 | Business Rule Engine (DSL khai báo) | không eval | 1.5 |
| P6-03 | Skill Validator (đủ điều kiện TESTING/APPROVED) | FR-10 | 1 |
| P6-04 | Execution Engine: dry-run, policy gate, sandbox, token, e-stop, timeout | FR-11/12, TM-RUN | 3 |
| P6-05 | Verifier: DXF (nếu CP-04 đạt) + manual verdict | không dùng ảnh làm bằng chứng kích thước | 1.5 |
| P6-06 | Compatibility check | FR-13 | 0.5 |
| P6-07 | SCR-07 Review (so sánh recording ↔ step), SCR-07b Test runner | FR-24 | 3 |
| P6-08 | Approve/Publish flow + Review entity | không auto approve | 1 |
| P6-09 | E2E Gate A trên demo | log thật | 1 |

## Phase 7 — Packaging & Library
| ID | Task | AC | Est |
|---|---|---|---|
| P7-01 | Packager format 2.0 export | đủ file, checksum | 1.5 |
| P7-02 | Import validator | TM-PKG-* | 1.5 |
| P7-03 | Skill Library SCR-08 | FR-25 | 1.5 |
| P7-04 | Backup/restore | FR-26 | 1.5 |
| P7-05 | Export `.claude/skills/<name>/` + hướng dẫn agent khác | chỉ bản đã review | 0.5 |

## Phase 8 — Installer & Pilot (W O E)
| ID | Task | AC | Est |
|---|---|---|---|
| P8-01 | Installer per-user / portable theo Q11, SHA-256 | cài/gỡ user thường | 1.5 |
| P8-02 | Quick-start VN, known limitations, hướng dẫn chuyên gia (Prompt H) | — | 1 |
| P8-03 | Gate C trên máy sạch + 2 PC | báo cáo | 1 |
| P8-04 | Skill thật đầu tiên: 3 phiên (E), learning, review, 10 lần chạy | Gate B | 3+ |
| P8-05 | Báo cáo pilot + đề xuất P1 | người dùng duyệt | 0.5 |
