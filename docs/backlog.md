# Backlog M0–M6 (đề xuất, CHƯA DUYỆT)

Mỗi task ≈ một PR nhỏ (≤ ~400 dòng thay đổi không tính test). Ước lượng là ngày công dev tham khảo, không phải cam kết. `W` = cần Windows thật, `O` = cần Optitex có license, `E` = cần chuyên gia.

## M0 — Chốt spec, repo, hợp đồng (2–3 ngày)
| ID | Task | Phụ thuộc | Acceptance | Est |
|---|---|---|---|---|
| M0-1 | `git init`, commit spec gốc, thêm CLAUDE/AGENTS/GEMINI + docs/ | — | Repo có commit đầu chỉ chứa spec; commit 2 chứa docs | 0.25 |
| M0-2 | Duyệt plan + trả lời câu hỏi blocking; ghi vào `docs/status.md` | người dùng | status = APPROVED, ADR-0001 = ACCEPTED | — |
| M0-3 | Viết JSON Schema v1: lesson, event, annotation, manifest, analysis, skill manifest, workflow, parameters, tests, run-report | M0-2 | Schema validate các ví dụ trong spec §8; ví dụ sai bị từ chối | 1 |
| M0-4 | ADR-0002 command contract + CommandRegistry/capability status | M0-3 | Danh sách lệnh chung + quy tắc thêm lệnh `optitex.*` | 0.5 |
| M0-5 | Skeleton toolchain (`uv`, ruff, pyright, pytest), CI Linux cho domain, hướng dẫn chạy Windows | M0-2 | `pytest` chạy 1 test mẫu trên CI và trên máy Windows dev (W) | 0.5 |

## M0.5 — Optitex read-only spike (song song M1, 1–2 ngày, W O) **[đề xuất thêm]**
| ID | Task | Acceptance |
|---|---|---|
| S-1 | CP-01, CP-02: batch mở/export DXF trên file mẫu không mật | log + hash nguồn không đổi, ghi vào capability-probe |
| S-2 | CP-05, CP-06: UIA tree + thử chụp canvas | dump control + ảnh mẫu; kết luận chọn backend ảnh |
| S-3 | CP-04: đọc DXF bằng ezdxf, so với số đo trong PDS | bảng sai lệch; quyết định có dùng verifier tự động |
Lý do: máy dev đã có Optitex 25; kết quả spike quyết định thiết kế adapter và capture trước khi xây quá nhiều.

## M1 — Desktop shell + target guard + demo app (3–5 ngày)
| ID | Task | Acceptance |
|---|---|---|
| M1-1 | Domain models + state machine lesson (draft→recording↔paused→recorded→reviewed→exported) | unit test chuyển trạng thái hợp lệ/không hợp lệ |
| M1-2 | `demo-target/` app PySide6: form, list chọn, nút, canvas kéo thả, xuất file kết quả | chạy được độc lập; có test pytest-qt |
| M1-3 | Qt shell UI-01, UI-09 (tiếng Việt, 1366×768, DPI 100/125/150) | không có nút chết; điều hướng bàn phím |
| M1-4 | TargetPicker + TargetGuard (interface + win32 + fake) | FR-01: fake test 10+ case; W: phân biệt demo-target vs Notepad |
| M1-5 | CaptureBackend interface + spike win32 hooks (chuột, foreground, phím allowlist) | W smoke: event chỉ từ demo-target; gõ chữ trong Notepad không xuất hiện ở đâu |
| M1-6 | Emergency stop hotkey + đo độ trễ | W: stop ≤1 s, số đo ghi trong status |

## M2 — Recorder + Timeline + Lesson package (1–2 tuần)
| ID | Task | Acceptance |
|---|---|---|
| M2-1 | Recorder lifecycle UI-03, auto-pause (focus, lock, popup lạ) | FR-02; test fail-injection |
| M2-2 | Event writer queue + journal + recovery sau crash | kill tiến trình → mở lại không mất event đã commit |
| M2-3 | Evidence capture before/after, crop, che khuất → bỏ ảnh | FR-05; W test che cửa sổ khác lên target |
| M2-4 | UI-02 lesson mới, UI-04 timeline: sửa tên, gộp/bỏ bước, annotation, revision gốc giữ nguyên | FR-04, FR-06 |
| M2-5 | Redact/xóa ảnh, cảnh báo evidence nhạy cảm | FR-05 |
| M2-6 | Package codec v1 export/import + validator bảo mật | FR-07: roundtrip checksum; zip slip/bomb/symlink/exe bị chặn |
| M2-7 | UI-05 checklist + manifest preview + export | chuyên gia thấy danh sách file trước khi xuất |
| M2-8 | Privacy test suite (secret typed in unrelated app) | Gate A negative PASS trên W |
→ **Mốc giao sớm**: bản recorder-only cho 1 chuyên gia thử (sau M2 + đóng gói tối thiểu).

## M3 — Skill Lab + AI bridge (1–2 tuần)
| ID | Task | Acceptance |
|---|---|---|
| M3-1 | Import nhiều lesson vào một Skill, nhóm ví dụ, đánh dấu holdout | |
| M3-2 | Sinh `analysis_input.md` đã redact (chọn có/không ảnh) | không chứa trường bị chặn |
| M3-3 | Import + validate `analysis.json` (schema + source ids) | FR-08; JSON lỗi báo đúng dòng/trường |
| M3-4 | UI-06 review rule observed/inferred/confirmed, câu hỏi | rule inferred không vào workflow khi chưa confirmed |
| M3-5 | SkillComposer: SKILL.md + schema + workflow + tests + provenance | FR-09; không bao giờ sinh `approved` |
| M3-6 | Skill state machine + UI-07 + versioning (sửa bản approved → draft mới) | FR-10 |
| M3-7 | Golden test lesson→draft→review trên demo | Gate A integration |

## M4 — Runner + demo adapter + đóng gói (1–2 tuần)
| ID | Task | Acceptance |
|---|---|---|
| M4-1 | ParameterValidator + binding + PolicyGate (whitelist, max steps, timeout, path sandbox) | FR-11, FR-12 unit/negative |
| M4-2 | Dry-run planner (zero native call, chứng minh bằng spy adapter) | Gate A |
| M4-3 | Demo adapter thật trên demo-target (UIA) | 3 phiên khác nhau chạy đúng, popup/timeout/focus mismatch → stop |
| M4-4 | SandboxPrep + hash nguồn trước/sau + OutputVerifier | FR-12 |
| M4-5 | Compatibility profile check | FR-13 |
| M4-6 | RunReport + diagnostics export đã lọc | FR-14 |
| M4-7 | PyInstaller build + installer/portable + quick-start VN | Gate C trên máy sạch (W) |

## M5 — Optitex adapter + Skill thật đầu tiên (phụ thuộc quyền truy cập; W O E)
| ID | Task | Acceptance |
|---|---|---|
| M5-1 | Hoàn tất CP-01..CP-09, chuyên gia đồng ý | capability-probe cập nhật đủ bằng chứng |
| M5-2 | `adapters/optitex_batch` chỉ với lệnh VERIFIED-EXEC | không lệnh nào chưa verify được bật |
| M5-3 | `verify/dxf` hoặc quy trình duyệt thủ công | sai lệch đo được so với dung sai chuyên gia đưa |
| M5-4 | Chuyên gia ghi ≥3 ví dụ (2 build + 1 holdout) → Skill draft (Prompt D/E/F) | provenance đủ |
| M5-5 | 10 lần pilot | ≥9/10 đúng, 0 ghi đè nguồn, 0 thao tác cửa sổ lạ (Gate B) |

## M6 — Pilot rollout (theo kế hoạch người dùng)
| ID | Task | Acceptance |
|---|---|---|
| M6-1 | Cài trên 2 PC thiết kế, đào tạo theo mẫu Prompt H | biên bản cài đặt, issue log |
| M6-2 | Triage phản hồi, đề xuất scope P1 | người dùng duyệt scope tiếp |
