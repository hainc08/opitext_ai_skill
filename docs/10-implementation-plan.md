# 10 — Implementation Plan V2

- Trạng thái: **CHỜ DUYỆT** — chưa viết code ứng dụng.
- Ngày: 2026-12-17 · Branch: `feature/ai-skill-studio-v2`
- Thay thế: `docs/implementation-plan.md` (Prompt A, v1)

## 1. Phân tích dự án hiện tại
| Thành phần | Hiện trạng | Quyết định |
|---|---|---|
| Source code | **Chưa có** (chưa có `src/`, test, build) | Không có chức năng đang chạy cần giữ |
| `00-PRODUCT-SPEC.md` v0.1 | Spec gốc | Giữ làm lịch sử; canonical mới là `docs/00-product-spec-v2.md` |
| `01-EXECUTION-PROMPTS.md` | Prompt A–H | Giữ; Prompt B áp dụng theo Phase V2 thay cho M1–M5 |
| `README.md` | Hướng dẫn starter kit | Cập nhật cho V2 |
| CLAUDE/AGENTS/GEMINI.md (Prompt A) | Trỏ tới spec v0.1 | Cập nhật trỏ tới V2 |
| `docs/architecture.md`, `backlog.md`, `implementation-plan.md`, `status.md`, `test-matrix.md` (Prompt A) | Plan v1 chưa duyệt | Thay bằng `02`, `11`, `10`, `12`, `09`; xóa trên branch V2 (còn trong lịch sử git) |
| `docs/capability-probe.md` | Bằng chứng khảo sát Optitex | Giữ, cập nhật |
| `docs/decisions/0001-stack.md` | ADR stack | Cập nhật; thêm 0002 (Local MCP), 0003 (AI provider) |
| Git | Chưa có repo | `git init`, commit baseline trên `main`, làm V2 trên `feature/ai-skill-studio-v2` |

## 2. So sánh Spec v0.1 với V2 và Gap analysis
| Chủ đề | v0.1 | V2 | Gap / tác động | Xử lý |
|---|---|---|---|---|
| Đơn vị trung tâm | Lesson → Skill (lesson trước) | Skill trước, nhiều Recording Session | Đổi data model | Entity `RecordingSession` thuộc `SkillVersion` |
| Điều hướng | 9 màn hình UI-01..09, 2 chế độ | 8 menu | Đổi UI | `03-ui-ux-specification.md` |
| MCP | P1, "MCP server local bọc command hẹp" | P0: Connection Manager + Local MCP Server, 9 tool | Thêm module + tiến trình | Phase 2 PoC, ADR-0002 |
| Tích hợp Optitex | UI automation là chính, SDK nếu có | Thứ tự SDK → Script Builder → UIA → CV → chuột/phím | Khớp với phát hiện Script Builder | Batch là đường chính sau CP |
| AI | Thủ công (copy/paste), không key | Provider Manager (Claude/Gemini/OpenAI) + thủ công | Thêm API, key, consent, chi phí | ADR-0003, `07` |
| Key trên máy | Cấm trong MVP | Cho phép (Credential Manager), không bắt buộc để ghi | Xung đột nhẹ | Key chỉ cần ở máy chạy AI Learning (Q4) |
| Learning | AI trả `analysis.json` 1 lượt | Pipeline 12 bước + vòng hỏi đáp + đa phiên | Thêm Learning Engine | Phase 5 |
| Media | Voice/video P1 | "nếu được bật" trong danh sách ghi | Rủi ro privacy, dung lượng | Thiết kế sẵn, mặc định TẮT, triển khai sau (Q8) |
| Lifecycle | lesson + skill tách | 9 trạng thái + FAILED, REVIEW_REQUIRED | Gộp | Trạng thái ở SkillVersion, phiên có state riêng |
| Package | manifest, SKILL.md, schema, workflow, tests, provenance, review | + business-rules.json, references/, examples/, tests/test-results.json | Đổi format | `08` format 2.0 |
| DB | SQLite metadata chung | 20 entity + ERD + backup | Mở rộng | `04` |
| Repo | `src/studio/...` | `src/{core,ui,mcp,adapters,recorder,learning,providers,...}`, `skill-library/` | Đổi layout | `src/ai_skill_studio/...` (tránh trùng tên package) |
| Phân phối | PyInstaller, portable/installer | EXE/installer, cập nhật về sau | Tương đương | Phase 8 |
| AutoCAD | Không | Interface tương lai | Nhỏ | chỉ interface |
| Phases | M0–M6 | Phase 0–8 | Đổi lịch | mục 4 |

Rủi ro mới do V2: (1) gửi dữ liệu thiết kế lên cloud, (2) chi phí/ổn định API, (3) MCP server có thể điều khiển ứng dụng → cần gating chặt, (4) scope lớn hơn → thời gian dài hơn.

## 3. Kiến trúc cập nhật (tóm tắt)
Xem `02-system-architecture.md`. Hai tiến trình: Studio (PySide6) + Local Optitex MCP Server (stdio). 16 module theo yêu cầu, Adapter Pattern (optitex/demo/autocad-interface), Execution Engine chỉ điều khiển ứng dụng qua MCP tool đã xác minh, Recorder độc lập. Threat model T1–T13.

## 4. Các Phase

### Phase 0 — Phân tích dự án và Spec V2 *(đang làm, tài liệu)*
- **Objective**: chốt spec, kiến trúc, kế hoạch V2.
- **Scope**: chỉ tài liệu + git.
- **Architecture**: —
- **Tasks**: P0-1 git init/baseline/branch · P0-2 docs 00–12 · P0-3 cập nhật CLAUDE/AGENTS/GEMINI/README · P0-4 ADR 0001–0003 · P0-5 câu hỏi.
- **Dependencies**: không.
- **Deliverables**: bộ docs trên branch `feature/ai-skill-studio-v2`.
- **Acceptance**: người dùng duyệt plan; câu hỏi blocking Phase 1 có trả lời.
- **Test cases**: rà chéo FR ↔ test matrix ↔ backlog (không FR nào thiếu test/task).
- **Risks**: scope V2 lớn; quyết định provider/cloud chưa rõ.
- **DoD**: status = APPROVED; ADR-0001..0003 ACCEPTED.

### Phase 1 — Windows App Foundation (≈1–1.5 tuần)
- **Objective**: khung ứng dụng chạy được trên Windows, có nền test, log, DB, bảo mật.
- **Scope**: toolchain, `core`, `storage` (SQLite + migration + file store), `security` (keyring, redaction, path policy), `ui` shell 8 menu (màn hình trống có trạng thái thật), Settings cơ bản, `demo-target.exe`, PyInstaller build thử.
- **Architecture**: tầng ui → services → domain → ports; DI trong core.
- **Tasks**: xem `11-project-backlog.md` P1-01…P1-09.
- **Dependencies**: Q1, Q3.
- **Deliverables**: app mở được, điều hướng 8 menu, DB tạo được, log đã lọc, demo-target, CI.
- **Acceptance**: FR-14 (canary), DPI 100/125/150 không vỡ layout, build onedir chạy trên máy không có Python.
- **Test cases**: unit core/storage/security; UI smoke 8 menu; migration; canary log.
- **Risks**: PyInstaller + PySide6 kích thước lớn, AV false-positive.
- **DoD**: CI xanh, smoke trên Windows thật ghi trong status, Codex review APPROVE.

### Phase 2 — Optitex MCP Proof of Concept (≈1–1.5 tuần, cần máy có Optitex)
- **Objective**: chứng minh (hoặc bác bỏ) từng khả năng tích hợp, xây MCP Connection Manager + Local MCP Server với tool đã xác minh.
- **Scope**: CP-01…CP-09; server stdio với `get_capabilities`, `get_application_info`, `connect/disconnect_application`, `get_window_state`; `get_screenshot`, `get_ui_elements`, `get_pattern_info`, `export_pattern` **chỉ khi** CP tương ứng đạt; `execute_action` tối đa 1 action thử nghiệm trên bản sao. Demo MCP server. Màn hình Kết nối MCP.
- **Architecture**: `mcp/client`, `mcp/servers/{optitex,demo}`, `adapters/optitex/backends/{win32,batch,uia,dxf}`; ActionRegistry; confirmation token.
- **Tasks**: P2-01…P2-12.
- **Dependencies**: Phase 1; Q2, Q5, Q6; file mẫu không mật.
- **Deliverables**: `capability-probe.md` có bằng chứng; server + client; báo cáo khả thi.
- **Acceptance**: FR-16, FR-17; mỗi tool có trạng thái đúng với bằng chứng; 0 thay đổi file gốc (hash).
- **Test cases**: MCP contract test (demo + optitex mock backend); test `optitex` trên máy thật cho từng CP.
- **Risks**: license không cho batch; popup chặn batch; canvas không chụp được; UIA nghèo. Phương án thay thế: UIA cho dialog; nếu cả batch và UIA đều không được → Skill chỉ ở dạng "hướng dẫn từng bước + chuyên gia tự làm", Runner không điều khiển Optitex.
- **DoD**: báo cáo GO/NO-GO cho từng tool được người dùng xem.

### Phase 3 — Skill Management (≈1 tuần)
- **Objective**: tạo và quản lý Skill/Version, lifecycle.
- **Scope**: Skill, SkillVersion, InputParameter, AuditLog; màn hình Tạo Skill; danh sách Skill trên Dashboard; state machine đầy đủ; versioning khi sửa bản PUBLISHED.
- **Dependencies**: Phase 1.
- **Deliverables**: SCR-03, lifecycle engine.
- **Acceptance**: FR-18, FR-27.
- **Test cases**: mọi cặp chuyển trạng thái (hợp lệ/không hợp lệ), semver, audit.
- **Risks**: lifecycle quá cứng với thực tế → giữ cấu hình chuyển trạng thái ở một chỗ.
- **DoD**: CI xanh, review APPROVE.

### Phase 4 — Action Recorder (≈2 tuần)
- **Objective**: ghi thao tác an toàn, chính xác, có timeline.
- **Scope**: `06-recording-engine-spec.md` (trừ voice/video nếu Q8 = để sau).
- **Dependencies**: Phase 1, 3; kết quả CP-06, CP-09 từ Phase 2 (có thể làm song song trên demo trước).
- **Deliverables**: SCR-04, thanh ghi, SCR-05; recovery.
- **Acceptance**: FR-01…FR-06, FR-15, FR-19; Gate A phần privacy.
- **Test cases**: TM-PRIV-*, TM-EVD-*, recovery, DPI, e-stop.
- **Risks**: hook bị chặn khi PDS chạy quyền admin; ảnh canvas đen; độ trễ.
- **DoD**: test native chạy thật trên Windows + với PDS, kết quả ghi trong status.
- ★ **Bản giao sớm (khuyến nghị)**: build chỉ có Tạo Skill + Ghi thao tác + Xuất phiên để 1 chuyên gia thử.

### Phase 5 — AI Learning Engine (≈2 tuần)
- **Objective**: từ phiên ghi ra candidate Skill + câu hỏi.
- **Scope**: `07-ai-learning-engine-spec.md`; Provider Manager (anthropic, google, openai, manual); ConsentGate; pipeline 12 bước; Q&A; đa phiên.
- **Dependencies**: Phase 4; Q4, Q7.
- **Deliverables**: SCR-06; `analysis.schema.json`; prompt templates có version.
- **Acceptance**: FR-08, FR-20…FR-23.
- **Test cases**: golden lessons (response ghi sẵn), TM-AI-*, TM-SEC-*; chạy thật với provider khi có key (ghi là đánh giá).
- **Risks**: chất lượng AI không ổn định; chi phí; chính sách cloud.
- **DoD**: chế độ manual hoạt động không cần key; chế độ API hoạt động với ≥1 provider được cấp key.

### Phase 6 — Skill Review and Testing (≈2 tuần)
- **Objective**: review, dry-run, test trên bản sao, approve.
- **Scope**: SCR-07/07b; Workflow Generator + Business Rule Engine + Skill Validator; Execution Engine (dry-run, policy gate, sandbox, MCP call, verifier DXF/manual, report, e-stop); compatibility check.
- **Dependencies**: Phase 2 (tool VERIFIED), Phase 5.
- **Acceptance**: FR-10…FR-13, FR-24; Gate A đầy đủ trên demo; trên Optitex chỉ với action VERIFIED.
- **Test cases**: TM-FS-*, TM-RUN-*, dry-run spy 0 call, token.
- **Risks**: verifier DXF không đủ → chuyên gia duyệt thủ công 100%.
- **DoD**: Gate A PASS (log thật).

### Phase 7 — Skill Packaging and Library (≈1 tuần)
- **Scope**: format 2.0 (`08`), import/export, Skill Library, backup/restore, export sang `.claude/skills/`.
- **Acceptance**: FR-07, FR-09, FR-25, FR-26.
- **Test cases**: TM-PKG-*, roundtrip, restore thư mục mới.
- **DoD**: Codex security review APPROVE.

### Phase 8 — Windows Installer and Pilot Release (≈1–2 tuần + pilot)
- **Scope**: installer (Inno Setup per-user hoặc theo chính sách), quick-start VN, known limitations, Gate B cho 1 tác vụ, Gate C trên 2 PC.
- **Dependencies**: Q9–Q11; chuyên gia + file mẫu.
- **Acceptance**: FR-28; Gate B, Gate C với số liệu thật.
- **Risks**: chứng chỉ ký, AV, máy chuyên gia khác cấu hình.
- **DoD**: báo cáo pilot (tử số/mẫu số, lỗi thật), người dùng duyệt scope P1.

**Tổng ước lượng** Phase 1–7: khoảng 10–13 tuần công (một dev + agent), Phase 8 tùy pilot. Không phải cam kết.

## 5. Skill, Plugin, MCP cho quá trình phát triển
| Loại | Tên | Dùng khi |
|---|---|---|
| Skill | `superpowers:writing-plans`, `executing-plans` | tách task từng phase |
| Skill | `superpowers:test-driven-development` | mọi module domain |
| Skill | `superpowers:systematic-debugging` | hook/capture/batch lỗi |
| Skill | `superpowers:verification-before-completion` | trước khi báo xong (chống PASS giả) |
| Skill | `code-review`, `security-review`, `superpowers:requesting-code-review` | cuối mỗi PR (bổ sung Codex) |
| Skill | `engineering:architecture`, `engineering:testing-strategy` | ADR, test plan |
| Skill | `skill-creator`, `superpowers:writing-skills` | định dạng SKILL.md (Phase 7), Skill thật đầu tiên |
| Skill | `claude-api` | tích hợp Claude API trong Provider Manager (Phase 5) |
| Skill | `frontend-design` | hướng thẩm mỹ cho UI Qt (Phase 1) |
| Plugin | `claude-code-setup` | đề xuất hook/subagent cho repo sau Phase 1 |
| Skill dự án (tạo sau) | `optitex-capability-probe`, `windows-native-smoke`, `mcp-tool-verification`, `learning-golden-update` | quy trình lặp lại trong repo |
| MCP | `optitex` (local, đã có) | tra schema `.sbc`, spike chỉ đọc (chờ Q2) |
| MCP | MCP Inspector (`npx @modelcontextprotocol/inspector`) | test server của dự án |
| MCP | GitHub (`gh`) | nếu dùng GitHub (Q3) |
| Công cụ | uv, Python 3.12, Git, ruff, pyright, pytest(-qt), hypothesis, keyring, ezdxf, Pillow, pywin32, comtypes, pywinauto, MCP Python SDK, SDK Anthropic/Google GenAI/OpenAI, PyInstaller, Inno Setup, Inspect.exe/Accessibility Insights, Spy++, Process Monitor | — |

## 6. Câu hỏi cần xác nhận
**Chặn Phase 1**
- Q1. Đồng ý stack Python 3.12 + PySide6 + MCP Python SDK (ADR-0001/0002)?
- Q2. MCP `optitex` / thư mục `pattern_pilot` trên máy là dự án của anh/chị? Dùng lại code, chỉ tham khảo, hay tách riêng? Có cho đọc thư mục đó không?
- Q3. Repo: chỉ git local (đã tạo) hay thêm GitHub private?
- Q4. AI API: đã có API key nào (Anthropic API, Google AI Studio/Vertex, OpenAI)? AI Learning chạy ở máy quản trị hay cả máy chuyên gia?
**Chặn Phase 2**
- Q5. Cho phép chạy batch Optitex (mở, export DXF, thử `@CHANGESEAM`) trên file mẫu không mật trên máy này? Có file mẫu?
- Q6. Công ty có tài liệu/quyền Optitex SDK/API từ nhà cung cấp không?
**Chặn Phase 4–5**
- Q7. Được gửi gì lên AI cloud: chỉ text log, cả ảnh, hay cả file thiết kế? Provider nào được phép?
- Q8. Voice/video: làm trong MVP (Phase 4) hay để P1?
**Chặn Phase 6–8**
- Q9. Tác vụ pilot đầu tiên (đề xuất: thêm đường may cơ bản hoặc xuất DXF), chuyên gia, đơn vị, dung sai, file chuẩn?
- Q10. Ai duyệt hình học / ai publish?
- Q11. Phân phối: installer hay portable, có chứng chỉ ký mã, quyền admin, Windows 10/11, số máy?
- Q12. Retention evidence mặc định 30 ngày?
- Q13. Tên sản phẩm: "AI Skill Studio" hay "Optitex AI Skill Studio"?

## 7. Đề xuất chưa duyệt
1. Batch Script Builder là đường chính điều khiển Optitex; UIA phụ; CV và chuột/phím chỉ fallback test.
2. Voice/video thiết kế sẵn, mặc định tắt, triển khai sau Phase 4 (hoặc P1).
3. Bản giao sớm chỉ có Tạo Skill + Ghi thao tác sau Phase 4.
4. Thêm entity `AuditLog`, `Consent` và tool `get_capabilities`.
5. Package path `src/ai_skill_studio/...`.
