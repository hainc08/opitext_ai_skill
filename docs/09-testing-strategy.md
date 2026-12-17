# 09 — Chiến lược kiểm thử V2

Thay thế `docs/test-matrix.md`. Kết quả mọi test bắt đầu là `NOT RUN`; chỉ đổi khi có log thật. Native/Optitex không chạy được ⇒ `NOT TESTED` hoặc `BLOCKED`, không bao giờ `PASS`.

## 1. Tầng test
| Tầng | Công cụ | Chạy ở | Ghi chú |
|---|---|---|---|
| Unit | pytest, hypothesis | CI (Linux + Windows), máy dev | domain, schema, lifecycle, zip, rule DSL, policy |
| Integration (fake native) | pytest, fake capture/adapter/provider | CI | luồng record→learn(manual/recorded response)→review→dry-run |
| UI smoke | pytest-qt | CI Windows | mở từng màn hình, phím tắt, không exception |
| Native Windows | pytest marker `windows` + checklist thủ công | máy Windows thật | hook, guard, ảnh, DPI, e-stop, installer |
| MCP contract | MCP client test vs demo server và optitex server (mock backend) | CI | schema tool, lỗi chuẩn, gating, confirmation token |
| Optitex | marker `optitex` | máy có license | CP-xx, Gate B |
| AI eval | response ghi sẵn (CI) + chạy thật thủ công | CI / máy quản trị | không gọi API trong CI |
| E2E | kịch bản trên demo-target | Windows | Gate A |

## 2. Ma trận FR → test
| FR | Test chính | Loại | Phase | KQ |
|---|---|---|---|---|
| FR-01 | guard từ chối PID khác, HWND reuse, owned window lạ; PDS vs Notepad | U, W | 4 | NOT RUN |
| FR-02 | start/pause/resume/stop/e-stop; kill→recovery; e-stop ≤1 s | U, W | 4 | NOT RUN |
| FR-03 | event đủ trường, không có text | U, W | 4 | NOT RUN |
| FR-04 | annotation revision | U | 4 | NOT RUN |
| FR-05 | ảnh chỉ target; bị che → bỏ; dialog bảo mật không chụp | W | 4 | NOT RUN |
| FR-06 | sửa/xóa/sắp xếp bước, autosave | U, I | 4 | NOT RUN |
| FR-07 | roundtrip checksum; zip slip/bomb/symlink/exe | U | 7 | NOT RUN |
| FR-08 | JSON hỏng/sai source id; không đường thực thi | U | 5 | NOT RUN |
| FR-09 | package đủ file; không APPROVED tự động | U | 7 | NOT RUN |
| FR-10 | publish bị chặn khi thiếu test/duyệt; sửa PUBLISHED → version DRAFT mới | U | 6 | NOT RUN |
| FR-11 | dry-run 0 native call (spy); live cần token; timeout; stop | U, I, W | 6 | NOT RUN |
| FR-12 | path ngoài sandbox bị chặn; hash nguồn không đổi | U, I, O | 6 | NOT RUN |
| FR-13 | profile không hỗ trợ → chặn live | U | 6 | NOT RUN |
| FR-14 | log không có key/text (canary grep) | U, I | 1 | NOT RUN |
| FR-15 | ngắt mạng: ghi/sửa/xuất chạy (socket guard) | I, W | 4 | NOT RUN |
| FR-16 | phát hiện PDS, phiên bản, cửa sổ; connect/disconnect; liệt kê tool | I, O | 2 | NOT RUN |
| FR-17 | tool DISABLED không gọi được ở live; token sai/hết hạn bị từ chối | U, I | 2 | NOT RUN |
| FR-18 | tạo Skill đủ trường, DRAFT, nhiều phiên | U, UI | 3 | NOT RUN |
| FR-19 | media tắt mặc định; bật có thông báo; xóa trước xuất | U, W | 4 | NOT RUN |
| FR-20 | key không xuất hiện trong DB/log/backup/package; consent bắt buộc | U, I | 5 | NOT RUN |
| FR-21 | giá trị ví dụ thành tham số, không hằng trong workflow | U (golden) | 5 | NOT RUN |
| FR-22 | trả lời câu hỏi → phân tích lại → LearningSession mới, giữ lịch sử | U, I | 5 | NOT RUN |
| FR-23 | 2 phiên mâu thuẫn → `conflicts[]` | U (golden) | 5 | NOT RUN |
| FR-24 | review hiển thị ánh xạ bước ↔ event nguồn | UI | 6 | NOT RUN |
| FR-25 | thư viện: tìm, lọc, version history, import/export | U, UI | 7 | NOT RUN |
| FR-26 | backup → restore ở thư mục mới, checksum khớp | I | 7 | NOT RUN |
| FR-27 | chuyển trạng thái không hợp lệ bị chặn, có audit | U | 3 | NOT RUN |
| FR-28 | cài/gỡ trên máy sạch user thường, không Python | W | 8 | NOT RUN |

## 3. Test bảo mật (từ threat model)
TM-PRIV-01..05 (canary gõ ở app khác, Alt-Tab, Win+L, HWND reuse, phím thường), TM-EVD-01..03, TM-PKG-01..06, TM-AI-01..04 (lệnh shell trong candidate, field lạ, injection trong ghi chú, source id giả), TM-FS-01..03, TM-RUN-01..04 (popup lạ, timeout, focus đổi, e-stop giữa bước), TM-SEC-01..04 (key trong log/backup/package, gửi cloud không consent).

## 4. Gate
- **Gate A** (demo, không Optitex): ≥ 60 unit test có ý nghĩa; luồng đầy đủ 6 bước trên demo-target với 3 phiên; mọi negative ở mục 3 PASS; native smoke DPI 100/125/150; e-stop đo được.
- **Gate B** (Optitex pilot): 1 tác vụ; ≥3 phiên chuyên gia (2 train + 1 holdout); 10 lần chạy; ≥9/10 đúng theo verifier đã kiểm chứng hoặc chuyên gia; 0 ghi đè nguồn; 0 thao tác cửa sổ lạ; báo tử số/mẫu số và nguyên nhân lỗi thật.
- **Gate C** (phân phối): cài/gỡ user thường; offline recording; không cần API key; upgrade giữ dữ liệu; 2 PC thiết kế.

## 5. Vai trò agent
Claude Code viết test cùng code (TDD). Codex review + viết thêm test hồi quy/negative (Prompt C). Gemini đề xuất test nghiệp vụ (Prompt E). Người có máy Windows + Optitex chạy test `windows`/`optitex` và ghi kết quả vào `12-project-status.md`.
