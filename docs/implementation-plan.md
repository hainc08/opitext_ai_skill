# Implementation Plan — Optitex AI Skill Studio (Prompt A)

- Phiên bản: 0.1 — **CHỜ DUYỆT**
- Ngày: 2026-12-17
- Nguồn: `00-PRODUCT-SPEC.md` v0.1, `01-EXECUTION-PROMPTS.md`
- Tài liệu chi tiết: `architecture.md`, `decisions/0001-stack.md`, `backlog.md`, `test-matrix.md`, `capability-probe.md`, `status.md`

> Chưa có dòng code ứng dụng nào được viết. Mọi đề xuất dưới đây là chưa duyệt.

---

## 1. Tóm tắt điều hành

1. **Khả thi** để xây trong MVP: recorder có giới hạn target, timeline, lesson package, Skill Lab, Runner với demo app. Đây là phần mềm thuần, rủi ro chủ yếu nằm ở capture native Windows.
2. **Chưa chứng minh**: tự động hóa Optitex. Điểm tích cực là máy dev đã có **Optitex 25** cùng **bộ schema batch chính thức** (Script Builder: 61 lệnh PDS, gồm `@CHANGESEAM`, `@EXPORT`, `@SAVE`). Như vậy có thể chạy Skill qua lệnh batch trên bản sao thay vì click UI, và kiểm hình học bằng cách export DXF rồi đọc kích thước. Tất cả vẫn là `OBSERVED-SCHEMA`, chưa chạy thử, chưa rõ license.
3. **Giới hạn cốt lõi**: chuyên gia dạy bằng thao tác UI, còn Runner tốt nhất nên chạy bằng lệnh batch. Việc nối hai bên (thao tác → lệnh) là việc của Skill Lab, có AI gợi ý và admin + chuyên gia xác nhận. Không có gì tự động "học" được công thức thiết kế.
4. **Đề xuất chính**: giữ stack của spec (Python + PySide6), thêm một spike Optitex chỉ đọc (M0.5) chạy song song M1, và giao bản recorder-only cho chuyên gia ngay sau M2.

## 2. Phân tích Spec

### 2.1 Bài toán thực sự
Không phải "AI học Optitex", mà là: (a) thu thập **tri thức quy trình có cấu trúc** (bước, tham số, quy tắc, kết quả chuẩn) từ chuyên gia một cách an toàn, (b) biến nó thành **workflow có tham số, khai báo, được kiểm thử**, (c) chạy lại workflow đó có kiểm soát. AI (Claude/Gemini) chỉ hỗ trợ bước (b), ở máy admin, qua cầu nối thủ công.

### 2.2 Ba sản phẩm con
| Thành phần | Người dùng | Mức rủi ro | Ghi chú |
|---|---|---|---|
| Teaching (UI-01..05) | chuyên gia | trung bình (privacy, capture native) | phải chạy offline, đơn giản |
| Skill Lab (UI-06..07) | admin | thấp (thuần dữ liệu) | trọng tâm: validate, provenance, state machine |
| Runner (UI-08) | người dùng Skill | cao (thao tác thật lên file/ứng dụng) | fail closed, sandbox, xác nhận |

### 2.3 Điểm mạnh của spec
- Ranh giới an toàn rõ: không keylog, không thực thi AI, sandbox, hash, không PASS giả.
- Data contract đủ chi tiết để viết JSON Schema ngay.
- Gate A tách khỏi Optitex, cho phép tiến độ không phụ thuộc quyền truy cập.

### 2.4 Khoảng trống / mâu thuẫn cần làm rõ
| # | Vấn đề | Đề xuất |
|---|---|---|
| G1 | Spec ưu tiên "native command/SDK" nhưng giả định UI automation là chính; thực tế máy có Script Builder batch | Adapter Optitex chính = batch trên bản sao (sau CP-01..04); UI adapter là phụ |
| G2 | Event chỉ có click/drag/shortcut — thao tác UI không tự ra tham số batch (tên mảnh, điểm đầu/cuối) | Annotation phải có trường "đối tượng tác động" (tên mảnh, đoạn) do chuyên gia chọn/ghi; UI-04 thêm bước "đánh dấu biến" |
| G3 | Phím: cần hook mức thấp để bắt shortcut, nhưng hook này về kỹ thuật nhận mọi phím | Lọc allowlist ngay trong callback, test canary bắt buộc (TM-PRIV-01/05); ghi rõ trong tài liệu cho chuyên gia |
| G4 | Canvas CAD có thể dùng OpenGL/DirectX → PrintWindow có thể ra ảnh đen | Spike CP-06 trước M2-3 |
| G5 | Spec đặt `docs/spec.md`, repo hiện có `00-PRODUCT-SPEC.md` ở gốc | Giữ nguyên tên gốc làm canonical (các prompt đều trỏ tới tên này) |
| G6 | "Đơn vị" của `/SEAM` và dung sai chưa biết | Chuyên gia cung cấp; CP-03 đo thực tế |
| G7 | Đã có MCP local `optitex` / `pattern_pilot` ngoài repo | Cần quyết định dùng lại, tham khảo, hay tách biệt (Q2) |
| G8 | Approval offline chỉ là alias, không phải danh tính | Chấp nhận cho pilot, ghi rõ trong UI; P2 mới có RBAC |

## 3. Đánh giá khả thi

| Hạng mục | Khả thi | Độ tin | Rủi ro chính | Giảm thiểu |
|---|---|---|---|---|
| Target guard + scoped capture | Có | Trung bình | HWND reuse, owned popup, UAC (app chạy admin thì hook không nhận) | PID + creation time; chạy cùng mức quyền với PDS; spike M1-5 |
| Không ghi text tự do | Có | Cao | lỗi lọc | allowlist trong callback + test canary |
| Chụp vùng target | Có điều kiện | Thấp–TB | canvas GPU, che khuất | CP-06; nếu không đạt, chỉ chụp khi foreground + không che |
| Timeline, package, Skill Lab | Có | Cao | — | thuần Python, test tốt |
| AI bridge thủ công | Có | Cao | dữ liệu rò ra cloud | redact + preview + chính sách (Q5) |
| Runner trên demo | Có | Cao | — | Gate A |
| Runner Optitex qua batch | Có điều kiện | TB | license batch, popup, đơn vị, lệnh cần tên mảnh/điểm | CP-01..03 |
| Runner Optitex qua UI | Có điều kiện | Thấp | ribbon/dialog không lộ UIA, canvas không có selector | CP-05; chỉ dùng cho dialog đơn giản |
| Verify hình học tự động | Có điều kiện | TB | DXF-AAMA layer/đường may | CP-04; fallback chuyên gia duyệt |
| Gate B ≥9/10 cho 1 tác vụ đơn giản (vd. đặt đường may) | Có điều kiện | TB nếu batch chạy được | phụ thuộc CP | — |
| "Học" công thức phức tạp (nhảy size, dựng rập) | Không trong MVP | — | cần nhiều ví dụ + rule tường minh | để P1+ |

**Kết luận:** Làm Gate A và giao recorder sớm là chắc chắn được. Gate B phụ thuộc kết quả spike Optitex; khả năng đạt cao hơn kỳ vọng ban đầu nhờ có Script Builder, nhưng chưa thể hứa trước.

## 4. Kiến trúc đề xuất (tóm tắt)
Xem đầy đủ trong `architecture.md`.
- Một app PySide6, tầng: UI → Application services → Domain (thuần) → Ports → Adapters (win32/fake, sqlite/files, zip_v1, demo/windows_ui/optitex_batch, verify/dxf/manual).
- Capture trên thread riêng, guard **trước khi lưu**, queue có giới hạn, writer bất đồng bộ, journal để recovery.
- Runner: validate → dry-run (0 native call) → xác nhận → sandbox copy + hash → PolicyGate từng bước → adapter → verifier → report. E-stop toàn cục.
- Optitex: `optitex_batch` adapter sinh script từ template có kiểu theo schema `.sbc`, chỉ bật lệnh đã `VERIFIED-EXEC`.
- Threat model 10 mục (T1–T10) gắn với test cụ thể trong `test-matrix.md`.

### Sơ đồ UI (tiếng Việt, không giống Optitex)
```
UI-01 Trang chủ ─┬─ [Dạy AI] → UI-02 Bài học mới → UI-03 Thanh ghi nổi → UI-04 Timeline → UI-05 Kiểm tra & xuất
                 ├─ [Bài học của tôi] → UI-04
                 ├─ [Skill Lab] → UI-06 (import, analysis_input, nhập JSON, câu hỏi) → UI-07 Skill Editor → UI-08 Runner
                 └─ [Cài đặt] → UI-09 (thư mục, retention, allowlist, phím dừng khẩn, chẩn đoán)
Thanh ghi UI-03: ● REC 00:03:12 · 14 bước · [Giải thích bước] [Tạm dừng] [Dừng] [DỪNG KHẨN]  — "Đang ghi: PDS (pid 1234)"
```

## 5. Stack (ADR-0001, PROPOSED)
Python 3.12 · PySide6 · pydantic v2 + jsonschema · SQLite + file · pytest/pytest-qt/hypothesis · ruff · pyright · pywin32/comtypes/pywinauto · Pillow · ezdxf · uv · PyInstaller (+ Inno Setup per-user nếu được phép).

## 6. Phase, milestone, task, acceptance
Chi tiết từng task + ước lượng trong `backlog.md`; FR → test trong `test-matrix.md`.

| Phase | Milestone | Kết quả bàn giao | Exit gate | Ước lượng |
|---|---|---|---|---|
| 0. Nền tảng | **M0** | git repo, schema JSON v1, command contract, toolchain + CI | Người dùng duyệt plan; schema test xanh | 2–3 ngày |
| 0. Nền tảng | **M0.5** (mới) | Spike Optitex chỉ đọc: batch export, UIA, chụp canvas, DXF parser | `capability-probe.md` có bằng chứng CP-01,02,04,05,06 | 1–2 ngày, song song M1 |
| 1. Teaching | **M1** | Shell Qt, demo-target, target guard, capture spike, e-stop | FR-01 W smoke; stop ≤1 s đo thật | 3–5 ngày |
| 1. Teaching | **M2** | Recorder, timeline, redact, recovery, lesson zip | FR-02..07, FR-15; privacy negative PASS trên W | 1–2 tuần |
| 1. Teaching | ★ Giao sớm | Bản recorder-only cho 1 chuyên gia | quick-start VN, chuyên gia tạo được 1 lesson | +2 ngày |
| 2. Skill | **M3** | Skill Lab, AI bridge, Skill draft, review state | FR-08..10; golden lesson→draft | 1–2 tuần |
| 2. Skill | **M4** | Runner, demo adapter, sandbox, report, installer | FR-11..14; Gate A + Gate C | 1–2 tuần |
| 3. Optitex | **M5** | optitex_batch adapter, verifier, Skill thật đầu tiên | Gate B (≥9/10, 0 ghi đè) | tùy quyền truy cập |
| 4. Pilot | **M6** | 2 PC, đào tạo, triage | Người dùng duyệt scope P1 | tùy |

Tổng ước lượng tới hết M4: khoảng 5–8 tuần công một dev + agent. Không phải cam kết deadline.

## 7. Skill, MCP và công cụ cho quá trình phát triển

### 7.1 Skill cho agent (đã có trong môi trường Claude Code)
| Skill | Dùng khi |
|---|---|
| `superpowers:writing-plans`, `superpowers:executing-plans` | chia task mỗi milestone |
| `superpowers:test-driven-development` | mọi task domain/package/runner |
| `superpowers:systematic-debugging` | lỗi capture/hook native |
| `superpowers:verification-before-completion` | trước khi báo xong (chống PASS giả) |
| `superpowers:requesting-code-review`, `code-review`, `security-review` | cuối mỗi PR, bổ sung cho Codex |
| `engineering:architecture` | viết ADR mới |
| `engineering:testing-strategy` | cập nhật test-matrix |
| `skill-creator` / `superpowers:writing-skills` | M3 (định dạng SKILL.md) và M5 (Skill thật) |

### 7.2 Skill dự án đề xuất tạo trong repo (`.claude/skills/`, sau khi duyệt)
- `optitex-capability-probe` — quy trình chạy và ghi bằng chứng CP-xx, không bật lệnh chưa verify.
- `windows-native-smoke` — checklist test W (DPI, canary, focus, e-stop) và cách ghi kết quả thật.
- `lesson-package-review` — kiểm package trước khi đưa sang AI (redact, manifest).

### 7.3 MCP
| MCP | Vai trò | Ghi chú |
|---|---|---|
| `optitex` (local, đã có trên máy) | tra schema lệnh batch, spike chỉ đọc | công cụ của dev, **không** là dependency của app; chờ Q2 |
| GitHub (`gh`) | repo, PR, review Codex | nếu chọn GitHub (Q4) |
| Computer use / remote device | smoke test UI trên Windows thật | chỉ với file mẫu không mật |
| Không cần | MCP AI provider trên máy chuyên gia | spec cấm |

### 7.4 Công cụ dev
`uv`, Python 3.12 x64, Git for Windows, VS Code/Claude Code, `ruff`, `pyright`, `pytest(-qt)`, `hypothesis`, **Inspect.exe / Accessibility Insights** (UIA), **Spy++** (HWND/owner), Process Monitor (kiểm file ghi), PyInstaller, Inno Setup, `signtool` (nếu có chứng chỉ), máy Windows sạch/VM cho Gate C, GitHub Actions `windows-latest` cho unit test (không thay thế test có Optitex).

## 8. Câu hỏi cần anh/chị xác nhận

**Chặn M0/M1 (cần trả lời trước khi code):**
- **Q1. Stack**: đồng ý Python 3.12 + PySide6 như spec (ADR-0001)?
- **Q2. MCP `optitex` / thư mục `pattern_pilot`** đã có trên máy: đó là dự án của anh/chị? Muốn (a) dùng lại code làm nền cho `optitex_batch` adapter, (b) chỉ tham khảo, hay (c) tách biệt hoàn toàn? Có cho phép đọc thư mục đó không?
- **Q3. Repo**: chỉ git local, hay tạo GitHub private (để Codex review qua PR)?
- **Q4. Spike M0.5**: cho phép chạy lệnh batch Optitex (mở, export DXF) trên **file mẫu không mật** trên máy này không? Có file mẫu nào dùng được?

**Chặn M2/M3:**
- **Q5. Dữ liệu ra ngoài**: `analysis_input.md` và ảnh đã redact có được gửi lên Claude/Gemini (tài khoản nào) không? Hay chỉ text, không ảnh?
- **Q6. Phân phối**: portable zip hay installer? Có chứng chỉ ký mã? Máy chuyên gia có quyền admin? Windows 10 hay 11, DPI bao nhiêu, mấy máy?

**Chặn M5 (có thể trả lời sau):**
- **Q7. Tác vụ pilot**: chọn "đặt đường may cơ bản cho mảnh" (`@CHANGESEAM`) hay "xuất DXF/lưu bản sao"? Chuyên gia nào, đơn vị, dung sai, file đầu ra chuẩn?
- **Q8. Ai duyệt** hình học và phát hành Skill? Gửi package thủ công qua kênh nội bộ có đủ cho pilot?
- **Q9. Retention**: mặc định 30 ngày cho evidence sau export có ổn không?

## 9. Đề xuất chưa duyệt (cần anh/chị gật đầu)
1. Thêm **M0.5** spike Optitex chỉ đọc, chạy song song M1.
2. Adapter Optitex chính là **batch trên bản sao**, UI automation là phụ.
3. Thêm trường "đối tượng tác động" (mảnh/đoạn) và "đánh dấu biến" vào annotation.
4. Giữ `00-PRODUCT-SPEC.md` ở gốc repo làm canonical (không đổi tên thành `docs/spec.md`).
5. Giao **recorder-only** cho 1 chuyên gia ngay sau M2.

## 10. Bước tiếp theo sau khi duyệt
1. `git init`, commit spec gốc, commit docs này (M0-1).
2. Ghi câu trả lời vào `status.md`, ADR-0001 → ACCEPTED.
3. Chạy Prompt B cho M0 (schema + toolchain), song song spike M0.5 nếu Q4 đồng ý.
