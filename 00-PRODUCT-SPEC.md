# Optitex AI Skill Studio — Product & Technical Specification
**Version:** 0.1 (proposed MVP) | **Language:** Vietnamese | **Target:** Windows desktop

## 1. Mục tiêu sản phẩm
Chuyên gia thiết kế rập sử dụng một app cài trên PC để dạy AI cách thực hiện tác vụ trên Optitex PDS 2D. Họ không cần biết lập trình, viết prompt hay có tài khoản Claude/Gemini. Ứng dụng ghi lại thao tác có chủ đích và lời giải thích, tạo gói bài học có thể gửi cho người quản trị. AI phân tích bài học, tách các tham số và quy tắc, đề xuất Skill; người quản trị và chuyên gia kiểm thử, xác nhận trước khi phát hành. Skill được sử dụng lại bởi AI Agent trên các máy tương thích.

Đây là học từ thao tác mẫu (learning from demonstration) theo nghĩa trích xuất quy trình và tri thức; không fine-tune trọng số mô hình trong MVP. Một video đơn lẻ không chứng minh được công thức thiết kế hay khả năng tự động hóa.

### Giả định và ràng buộc
- Máy chuyên gia dùng Windows 10/11 x64 (ưu tiên kiểm thử Windows 11) và có Optitex PDS 2D hoạt động hợp lệ. Phiên bản, ngôn ngữ giao diện, quyền người dùng và SDK phải khảo sát trên máy thật.
- Dữ liệu thiết kế thuộc doanh nghiệp; chỉ thu thập ứng dụng được chỉ định, không tải lên cloud nếu chưa được phép.
- Không cần cloud, tài khoản AI, hoặc API key trên máy chuyên gia trong MVP. Người quản trị có thể phân tích thủ công bằng Claude Code, Codex, Gemini; lựa chọn API tích hợp sau.
- Không sửa dữ liệu sản xuất hoặc ghi đè file gốc. Không can thiệp license, không bypass bảo mật.
- Không cam kết đọc được dữ liệu hình học CAD qua UI automation. Các menu/dialog có thể được nhận diện, vùng canvas cần khảo sát riêng. SDK/Script Builder chỉ dùng khi xác minh khả năng thực tế.
- Không tạo một bản sao giao diện Optitex. App độc lập, thiết kế tối giản, tiếng Việt.

## 2. Vai trò
| Vai trò | Nhiệm vụ |
|---|---|
| Chuyên gia thiết kế | Tạo bài học, chuẩn bị file mẫu, thực hiện thao tác và giải thích, kiểm tra bản ghi, xuất gói, cung cấp kết quả chuẩn, xác nhận chuyên môn |
| Quản trị Skill | Nhận gói, kiểm tra dữ liệu, phân tích với AI, xác định tham số, tạo Skill nháp, xây dựng adapter, chạy test, phát hành phiên bản |
| Người sử dụng Skill | Nhập thông số, xem kế hoạch, chọn môi trường test, xác nhận trước khi chạy, kiểm tra file kết quả |
| AI Agent | Trích xuất workflow, đề xuất rule, đặt câu hỏi, sinh bản nháp và test case; không tự phê duyệt hoặc tự phát hành |

MVP: một ứng dụng desktop với hai chế độ Offline Teaching và Skill Lab; chế độ là điều hướng nghiệp vụ, không phải phân quyền bảo mật. Gói bài học được chia sẻ qua kênh doanh nghiệp có quyền truy cập. Bản production có server, ACL và danh tính xác thực là giai đoạn sau.

## 3. User journey
1. Chuyên gia bấm **Dạy AI** → nhập tên tác vụ, mục tiêu, phiên bản Optitex, đơn vị, điều kiện ban đầu, kết quả mong muốn; chọn đúng cửa sổ/quy trình ứng dụng.
2. Chọn thư mục làm việc test; copy file mẫu trước khi ghi.
3. Bấm Bắt đầu → thanh trạng thái REC, thời lượng, số bước; nút pause/resume/stop/emergency stop rõ ràng. Recorder chỉ ghi sự kiện đủ điều kiện của cửa sổ mục tiêu.
4. Thiết kế trong Optitex; tại các bước quan trọng, bấm **Giải thích bước** để nhập mục đích, quy tắc, thông số, ngoại lệ. Có thể thêm ảnh vùng cửa sổ; ghi âm/video là opt-in ở bản sau.
5. Stop → timeline cho phép đổi tên bước, gộp/bỏ bước thừa, che/xóa ảnh, đánh dấu biến đầu vào và đính kèm file đầu ra chuẩn.
6. Validate → chỉnh lỗi nếu thiếu mục tiêu, môi trường, kết quả chuẩn hoặc thông số cần thiết.
7. Xuất gói .lesson.zip; chuyên gia xem danh sách file sẽ chia sẻ và tự gửi cho quản trị.
8. Quản trị import, xem timeline, tạo văn bản analysis_input.md đã giảm dữ liệu nhạy cảm. Dùng Gemini/Claude phân tích, import analysis.json được kiểm tra schema. App không tự chạy bất kỳ lệnh nào do AI trả về.
9. Quản trị làm rõ câu hỏi với chuyên gia; xây dựng workflow có tham số, chọn adapter, tạo fixture và expectation cho từng ví dụ.
10. Chạy dry-run → thực thi thử trên bản sao có xác nhận → đánh giá → chuyên gia duyệt kết quả hình học → quản trị phát hành Skill.
11. Người dùng chọn Skill được duyệt, nhập tham số, xem kế hoạch, chạy test; nhận kết quả và log. Nếu không tương thích hoặc trạng thái bất ngờ, dừng và yêu cầu người dùng.

## 4. Phạm vi triển khai
### P0 — MVP cần giao cho chuyên gia
- Thiết lập profile ứng dụng, thiết bị và môi trường; target selection, process/window allowlist, cảnh báo focus.
- Ghi có chủ đích thao tác chuột, phím tắt được phép, UI metadata nếu có; screenshot giới hạn cửa sổ theo thao tác; timeline và chú thích.
- Không ghi văn bản bàn phím tự do bằng global listener; dùng trường nhập thông số do chuyên gia đánh dấu hoặc chú thích thủ công. Không ghi password/clipboard/desktop ngoài target. Tạm dừng khi focus đổi, desktop lock, popup không xác định hoặc không thể nhận diện cửa sổ.
- Lưu project cục bộ, recovery sau crash; export/import lesson package có version/checksum; xem và loại bỏ dữ liệu trước xuất.
- Skill Lab: thêm nhiều bài học cho một Skill, xuất analysis_input, import JSON từ AI (validate), review, sinh skill package, trạng thái/phiên bản.
- Dry-run và test execution trên ứng dụng demo tự tạo. Trên Optitex chỉ pilot một tác vụ đơn giản sau khảo sát, không giả định automation đã hoạt động.
- Windows installer portable hoặc installer ký theo quy trình công ty, hướng dẫn cài đặt/offline, log đã lọc.
### P1 — Pilot mở rộng
- Ghi video/audio vùng cửa sổ tùy chọn; OCR/vision adapter; hỗ trợ drag geometry khi có hệ tọa độ CAD xác minh.
- API provider tùy chọn ở máy quản trị; keys qua OS credential store, không đóng gói vào installer hay lessons.
- Optitex Script Builder/SDK adapter nếu có tài liệu, quyền và thử nghiệm; MCP server local bọc các command hẹp, có input schema và approval.
- Thêm nhiều tác vụ, kiểm tra DXF/PDS bằng parser/API được hỗ trợ.
### P2 — Doanh nghiệp
- Đồng bộ gói, identity/RBAC, kho Skill nội bộ, audit, review nhiều cấp, triển khai policy theo máy, version pinning, rollback, cập nhật installer.
- Hỗ trợ các CAD khác sau khi chứng minh abstraction; không đưa SaaS multi-tenant vào MVP.

## 5. Màn hình và UX
| ID | Màn hình | Nội dung và hành động |
|---|---|---|
| UI-01 | Trang chủ | Dạy AI, Bài học của tôi, Skill Lab, Cài đặt; danh sách gần đây và trạng thái thật |
| UI-02 | Bài học mới | Tên, nhóm, mục tiêu, phiên bản/ngôn ngữ Optitex, chọn cửa sổ, file mẫu, đơn vị, kết quả |
| UI-03 | Recorder | Thanh nhỏ nổi không nhận focus khi có thể; REC/pause/stop, đếm bước, thêm ghi chú, nút emergency stop; thông báo đang ghi đúng target |
| UI-04 | Timeline Editor | Các bước theo thứ tự, before/after ảnh, hotkey/mouse/UI metadata, ghi chú, tham số, bỏ/gộp bước, che/xóa ảnh; không hiển thị giá trị bị chặn |
| UI-05 | Kiểm tra & xuất | Checklist, file manifest, kích thước, preview, lựa chọn có/không kèm PDS/DXF, xuất gói |
| UI-06 | Skill Lab | Import bài học, nhóm ví dụ, xuất prompt đầu vào, nhập JSON AI, danh sách câu hỏi và rule, so sánh học mẫu |
| UI-07 | Skill Editor | Input schema, adapter, workflow, test cases, giới hạn tương thích, lịch sử; trạng thái nháp/đang kiểm thử/đã duyệt/phát hành/ngừng |
| UI-08 | Runner | Chọn Skill version, validate input, kiểm tra môi trường, kế hoạch dry-run, xác nhận, stop, log, kết quả |
| UI-09 | Cài đặt | Thư mục bài học, retention, target allowlist, phím emergency stop, thông tin app/export schema, diagnostic test |
Giao diện tiếng Việt, desktop tối thiểu 1366×768, hỗ trợ DPI 100/125/150%, keyboard navigation, theme sáng, lỗi có hướng dẫn; không giả dữ liệu thực.

## 6. Chức năng và acceptance criteria
| ID | Requirement | Acceptance |
|---|---|---|
| FR-01 | Chọn target | Có thể phân biệt cửa sổ Optitex và app khác; focus sai thì không lưu sự kiện/ảnh |
| FR-02 | Điều khiển ghi | Start/Pause/Resume/Stop và emergency stop hoạt động; recovery khi tắt đột ngột |
| FR-03 | Capture | Mỗi sự kiện có timestamp tương đối, loại, target, vị trí tương đối/normalized khi cần, DPI/client bounds, selector/ảnh nếu có; không ghi raw text tự do |
| FR-04 | Chú thích | Thêm ý nghĩa bước, thông số, quy tắc, điều kiện, kết quả; sửa mà vẫn giữ revision nguyên gốc |
| FR-05 | Quản lý evidence | Chỉ ảnh target hợp lệ; preview, xóa/redact trước xuất; cảnh báo evidence chứa bí mật; không chụp cửa sổ login/password hay popup unknown |
| FR-06 | Timeline | Review/sửa thứ tự hoặc loại bỏ step; lưu tự động và mở lại không mất bài học đã commit |
| FR-07 | Package | Validate manifest, version, checksums và đường dẫn; xuất/import roundtrip; chặn zip traversal, symlink, oversize, executable |
| FR-08 | AI analysis | Sinh context đã duyệt; import JSON lỗi báo rõ; tách fixed vs variable, rule confirmed vs inferred, confidence và câu hỏi; AI output không thực thi |
| FR-09 | Skill builder | Sinh SKILL.md + workflow có schema + parameters + tests + provenance; không sinh trạng thái approved tự động |
| FR-10 | Review | Chỉ phát hành Skill có report test pass và xác nhận chuyên môn; version pinning, sửa bản đã duyệt tạo draft version mới |
| FR-11 | Runner | Dry-run không thao tác thật, show từng command; live yêu cầu người dùng xác nhận; adapter kiểm tra target/state; fail closed, timeout, stop |
| FR-12 | File safety | File đầu ra nằm trong sandbox test được chọn; không ghi đè nguồn; verify hash nguồn trước/sau test |
| FR-13 | Compatibility | Ghi version app/OS/locale/DPI/adapter; profile không hỗ trợ thì chặn live; chạy theo normalized coords chỉ là fallback đã kiểm thử |
| FR-14 | Diagnostics | Export log không có key/text nhạy cảm; report lỗi với step ID và lý do, không claim thành công nếu không kiểm chứng |
| FR-15 | Offline | Các chức năng recorder, edit và export hoạt động không internet; thiết bị chuyên gia không cần AI key |

## 7. Kiến trúc đề xuất
**MVP stack:** Python 3.12 (verify dependencies on Windows before pinning), PySide6 desktop UI, pydantic/JSON Schema, SQLite metadata + local project files, pytest, Windows-specific recorder/adapter (Win32 APIs qua pywin32, pywinauto khi UIA/MSAA có sẵn). mss/screenshot backend chỉ dùng nếu bảo đảm crop và target isolation; vùng cửa sổ che khuất không được ghi sai. PyInstaller packaging thử trên máy sạch; xem xét giấy phép dependencies trước phân phối. Không dùng web server cho MVP.

Luồng:
Teacher desktop → Capture Controller → Target Guard → Action/Evidence Store → Timeline → Lesson Export
Skill Lab → Import Validator → Human-curated prompt bridge → Analysis Validator → Skill Composer → Review
Skill Runner → validated workflow → Policy Gate → Adapter → State/Output Verifier → Run Report

- Capture backend interface start(target), pause(), resume(), stop(), get_capabilities(). Không capture trực tiếp trong UI thread; bounded queue, async writer.
- Capture phải kiểm target **trước khi lưu** từng event/ảnh; dùng PID + handle + foreground/client area và owned window policy; detect target handle reuse; bỏ qua app recorder và cửa sổ không xác minh. Nếu không thể bảo đảm không thu thập dữ liệu ngoài ứng dụng, vô hiệu chế độ capture tương ứng.
- Không giữ phím tự do/clipboard trong raw events, logs hoặc crash dumps. Phím tắt allowlist và annotation riêng; trường input người dùng có quyền bỏ/che.
- UI automation priority: verified native command/SDK → selector có trạng thái UI → keyboard shortcuts → image matching có confidence + verification → coordinate fallback (test only; không tự đoán).
- Optitex adapter là plugin interface và capability flags. Không gọi API/COM giả hoặc invent menu IDs. Chỉ enable command được khảo sát thật. Demo adapter cần dùng UI demo thực sự, không report fake success.
- Workflow declarative whitelist (no eval, shell, arbitrary Python from lesson/model), input validation, pre/postconditions, timeout, no unrestricted file paths, max steps. Skill scripts nếu có phải do dev quản trị review riêng và chạy trong môi trường hạn chế; không chạy script nhận từ gói lesson.
- SQLite transactions + atomic write; logs append-only theo run ID (không phải chống sửa chuyên sâu); file checksums để kiểm lỗi và đối chiếu.
- App port: repo adapter Windows có thể chạy test fake dependency cross-platform, native tests cần Windows.
- Tách domain khỏi UI, capture và AI; các adapter có mocks; ghi interface trước khi triển khai.

### Cấu trúc repo
```
optitex-ai-skill-studio/
  AGENTS.md
  CLAUDE.md
  GEMINI.md
  README.md
  docs/spec.md
  docs/architecture.md
  docs/decisions/
  src/studio/
    ui/
    domain/
    capture/
    storage/
    packages/
    analysis/
    skills/
    runner/
    adapters/{demo,windows_ui,optitex}/
  schemas/
  tests/{unit,integration,windows,e2e,fixtures}/
  sample-lessons/
  demo-target/
  scripts/
  packaging/
```

## 8. Data model và contract
- Project lesson: lesson_id UUID, schema_version, title, task_goal, created_at ISO UTC, application_profile, author_alias, status, input_artifacts, expected_outputs, units, events, annotations, sensitivity, revision.
- ApplicationProfile: app_name, version (unknown allowed), executable identity, locale, os, display_dpi, client_size, capability_flags.
- Event: event_id, sequence, monotonic_ms (relative), action_type (click, drag, shortcut, wait, annotation), target_window_id/logical alias, selector, normalized_position, drag_points (optional and bounded), screenshot_before/after (relative references optional), pre_state, post_state, evidence_quality. **No arbitrary typed text.**
- Annotation: step_id, intent, rationale, rule_text, parameters, expected_state, uncertainty, confirmed_by_user, visibility.
- Skill: skill_id/version, status, supported_profiles, source_lesson_hashes, input_schema, allowed_commands, workflow_ref, test_cases, approval_ref, limitations.
- Run: run_id, skill_version/hash, environment, dry_run, input_values (sanitized), step results, output hashes, verifier_result, final_status.
- Model analysis JSON: summary, candidate_steps[{source_event_ids,intent,command_candidate,arguments,preconditions,postconditions,confidence}], parameters[{name,type,unit,required,example,range,source_ids}], rules[{text,status:observed/inferred/confirmed,source_ids}], unknowns[], questions[], test_cases[], limitations[]. Confidence is self-assessment, not proof.
- State transitions: lesson draft→recording↔paused→recorded→reviewed→exported; Skill draft→needs_clarification→ready_for_test→testing→failed or validated→approved→published→retired. Changes to approved content create new draft. Approval includes reviewer alias, timestamp, hash and test evidence (not secure identity in offline MVP).

### Lesson package v1
```
example.lesson.zip
  manifest.json        # version + paths + sizes + sha256
  lesson.json
  events.jsonl
  annotations.json
  evidence/step-001-before.png
  evidence/step-001-after.png
  artifacts/input/     # opt-in
  artifacts/expected/  # opt-in
  README.md
```
Manifest checksums cover listed payload, not manifest itself. Checksums validate integrity, not authenticity. Import validates paths, type and quotas before extracting to new temp directory, never imports executable payload. Default quotas proposal: 250 MB compressed, 1 GB uncompressed, 5,000 entries; configurable by admin within hard caps. Export preview before copy. Retention default 30 days for unneeded evidence after export, delete only with operator confirmation.

### Skill package v1
```
add-seam-allowance.skill.zip
  manifest.json
  SKILL.md
  parameters.schema.json
  workflow.json
  tests.json
  provenance.json
  review.json          # only when validated
```
SKILL.md includes standard YAML name and description, prerequisites, parameters/units, approved workflow invocation, verification, limitations, stop conditions. It is not itself an executable. Installer provides validated local runner; CLI/MCP wrapper later. Export to Claude Code project .claude/skills/<name>/ only after review; other agents consume same semantic contract through their own integration.

### Workflow command contract (illustrative, not Optitex API)
Allowed commands: assert_target, assert_state, focus_allowed_window, find_ui, click_ui, shortcut, set_ui_value_from_parameter, wait_for_state, capture_target_evidence, verify_output, stop_for_review.
Optitex-specific commands must be added after capability probe; no magic click coordinate or geometry business rule without evidence.
Example: for seam allowance, input allowance_mm numeric positive, design-file-copy; precondition selected piece and expected unit, adapter command candidate apply_seam_allowance (DISABLED until verified), postcondition geometric result verified with supported method or manual review. Example values are testing placeholders, not manufacturing policy.

## 9. Kiểm thử và mục tiêu nghiệm thu
### Gate A — Demo target (không cần Optitex)
- 20 unit tests minimum, schema validation, target filter, state machine, path/ZIP handling, parameter binding.
- Integration: record a demo GUI form + demo canvas drag; 3 separate sessions; import/export checksum equality; approval gate; dry-run executes zero native commands; simulate popup/timeout/focus mismatch/stop.
- Negative: secret typed in unrelated app never appears in files; password/unknown target blocked; malformed AI JSON, malicious archive / path traversal / arbitrary command rejected.
- Native Windows smoke with actual capture/installer on clean test machine; 100/125/150% DPI; stop latency target <=1s under normal load (measure).
### Gate B — Optitex pilot
- Inventory version/menu/dialog/selector exposure, Script Builder/SDK availability and permission. Document findings/screenshots with consent.
- Select one low-risk task (e.g., save copy/export file or set seam allowance if capability verified).
- Expert performs at least 3 examples with different permissible inputs; two examples build workflow and one holdout initially; then run 10 pilot attempts across supported profiles. Do not call it general training.
- Goal: >=9/10 executions verified correct on designated test inputs, 0 source overwrites, 0 unrelated window actions, stop on any unknown state, 100% human review of geometry when no automated verifier. Report numerator/denominator, actual failure reasons, manual effort and scope.
- Expert provides expected files, unit and tolerance. Do not assume 1 mm or any tolerance; confirm and test. Compare geometric shape/measurement via validated parser/SDK if possible, else manual signoff. Screenshot similarity alone is not dimensional correctness.
### Gate C — Distribution
- Install/uninstall on clean windows as normal user; no admin if not required; no AI key; offline authoring; upgrade/rollback preserves lessons; portable bundle only if approved.
- Smoke test on 2 design PCs if available, verify target guard and evidence redaction, deliver quick-start guide and known limitations. No claim Gate B/C pass without actual evidence.

## 10. Delivery plan
| Milestone | Deliverable | Exit gate |
|---|---|---|
| M0 | Spec frozen, capability spike plan, repo and command contracts | Human approves assumptions |
| M1 | Desktop shell + target guard + demo app | Basic native capture tests |
| M2 | Recorder + Timeline + lesson packages | Offline roundtrip and privacy tests |
| M3 | Skill Lab + AI bridge + skill artifact | Golden lesson→draft→review |
| M4 | Policy Runner + demo adapter + Windows package | Gate A/C (actual tests) |
| M5 | Optitex capability spike + first real Skill | Gate B (actual test) |
| M6 | Pilot rollout and feedback | Issues triaged, next scope approved |

Indicative time only: 3–5 working days M0/M1, 1–2 weeks M2/M3, 1–2 weeks M4, M5 depends on access and supported API. No deadline commitment. Share a recorder-only pilot early; do not distribute an autonomous Optitex runner before validation.

## 11. Open questions before production
1. Actual Optitex version, build, locale, modules and SDK/Script Builder access?
2. First task and expert-provided expected input/output/correctness criteria?
3. Can any sample file or screenshot leave the company? Approved AI account/provider?
4. Number of design PCs, supported Windows versions/DPI, admin rights, installer signing policy?
5. Who approves geometry and Skill release? Is manual package sharing sufficient for pilot?
6. Which training artifacts require retention, deletion, anonymization?
7. Can an engineer test on a licensed Optitex Windows PC? Without it, only demo testing is valid.
