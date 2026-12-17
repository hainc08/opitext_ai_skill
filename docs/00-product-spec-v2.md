# AI Skill Studio — Product Specification V2

- Phiên bản: 2.0-draft — **CHỜ DUYỆT**
- Ngày: 2026-12-17
- Thay thế: `00-PRODUCT-SPEC.md` (v0.1, giữ lại ở gốc repo làm tài liệu lịch sử)
- Tài liệu chi tiết: `01`–`12` trong thư mục `docs/`

> Mọi khả năng của Optitex nêu trong bộ tài liệu này là **đề xuất kiến trúc** cho tới khi có bằng chứng trong `docs/capability-probe.md`. Không có Optitex SDK/API nào được giả định là có sẵn.

## 1. Mục tiêu sản phẩm
Ứng dụng Windows giúp chuyên gia thiết kế rập **dạy AI Agent cách thao tác trên Optitex** bằng thao tác mẫu và lời giải thích, không cần biết lập trình, không cần tự viết prompt hay SKILL.md. Ứng dụng hỗ trợ trọn quy trình: kết nối phần mềm → tạo Skill → ghi thao tác mẫu → AI học nghiệp vụ → review, kiểm thử → đóng gói và phát hành Skill.

"AI học" nghĩa là **trích xuất workflow có tham số, business rule và tạo Agent Skill tái sử dụng**. Không fine-tune mô hình trong MVP.

## 2. Vai trò
| Vai trò | Việc chính |
|---|---|
| Chuyên gia thiết kế | Tạo Skill, ghi thao tác mẫu, giải thích, trả lời câu hỏi của AI, duyệt kết quả hình học |
| Quản trị Skill | Cấu hình MCP + AI provider, chạy AI Learning, chỉnh workflow, kiểm thử, phát hành |
| Người dùng Skill | Chọn Skill đã phát hành, nhập tham số, xem kế hoạch, xác nhận, nhận kết quả |
| AI Agent | Phân tích, đề xuất, đặt câu hỏi. Không tự duyệt, không tự phát hành, không tự chạy code |

Trong MVP, vai trò là điều hướng nghiệp vụ, không phải phân quyền bảo mật. Danh tính duyệt là alias cục bộ.

## 3. Ràng buộc và giả định
- Windows 10/11 x64. Optitex PDS/Marker có license hợp lệ trên máy dùng thật. Phiên bản, locale, đơn vị, quyền batch phải khảo sát trên máy thật.
- Ghi thao tác chạy **offline, không cần API key**. AI Learning chạy khi có provider được cấu hình và được phép, hoặc qua xuất/nhập thủ công.
- Không gửi dữ liệu thiết kế lên cloud khi chưa có xác nhận rõ ràng cho từng lần gửi (hoặc chính sách đã duyệt).
- Không sửa file thiết kế gốc. Không bypass license. Không đóng gói binary/license Optitex.
- Không thực thi code/script do AI sinh ra hoặc nhận từ package. Workflow chỉ dùng command trong whitelist.
- Không coi tọa độ pixel là tọa độ CAD nếu chưa xác minh hệ tọa độ và tỉ lệ.
- Không mở rộng sang SaaS, AutoCAD hay phần mềm khác trong MVP (chỉ có interface mở rộng).

## 4. Luồng nghiệp vụ 6 bước
Chi tiết: `01-business-workflow.md`.
1. Khởi động ứng dụng (8 menu: Dashboard, Kết nối MCP, Tạo Skill, Ghi thao tác, AI học, Review Skill, Thư viện Skill, Cài đặt).
2. Kết nối MCP tới Optitex (MCP Connection Manager + Local Optitex MCP Server).
3. Tạo Skill mới (trạng thái DRAFT), một Skill có nhiều phiên ghi.
4. Ghi thao tác mẫu (Action Recorder Engine, độc lập với Execution Engine).
5. AI Learning Engine (pipeline 12 bước, hỏi lại chuyên gia khi thiếu thông tin).
6. Review, Test và Publish Skill (Skill Review Workspace).

## 5. Phạm vi
### P0 — MVP
- Ứng dụng desktop tiếng Việt, 8 menu, cài bằng EXE/installer, không cần Python.
- MCP Connection Manager + Local Optitex MCP Server với các tool **đã xác minh** (đọc trạng thái trước, thao tác sau).
- Skill Manager: tạo/sửa Skill, nhiều phiên ghi, vòng đời trạng thái, version.
- Action Recorder: chuột, kéo, phím tắt allowlist, UI element (nếu có), ảnh before/after, ghi chú, đánh dấu bước quan trọng, tham số, file đầu vào/đầu ra chuẩn, timeline (xem lại, sửa, xóa bước), emergency stop, recovery.
- AI Provider Manager: Claude, Gemini, OpenAI qua API do quản trị cấu hình; key trong Windows Credential Manager; chế độ xuất/nhập thủ công khi không có API.
- Learning Engine: pipeline 12 bước, Q&A với chuyên gia, học từ nhiều phiên, output được validate.
- Skill Review Workspace: so sánh với recording, sửa rule/tham số/workflow, phân tích lại, dry-run, test trên bản sao, approve, publish, export.
- Skill Packager + Skill Library: format package V2 (`08-skill-format-spec.md`), import/export có kiểm tra.
- Demo adapter (app demo tự tạo) để test toàn bộ luồng không cần Optitex.
- Backup/khôi phục dữ liệu cục bộ.
### Tùy chọn trong MVP (bật bằng cài đặt, mặc định TẮT) — cần xác nhận (Q8)
- Ghi âm ghi chú giọng nói, quay video vùng cửa sổ target.
### P1
- Phân tích video bằng Gemini; vision/OCR adapter; drag geometry khi có hệ tọa độ CAD đã xác minh; thêm tác vụ Optitex; cơ chế cập nhật ứng dụng.
### P2
- Server đồng bộ, RBAC, kho Skill doanh nghiệp, audit nhiều cấp; adapter phần mềm khác.

## 6. Yêu cầu chức năng (FR)
FR-01…FR-15 của v0.1 được giữ nguyên ý nghĩa (đổi tên đối tượng "lesson" thành "recording session"). Bổ sung:

| ID | Yêu cầu | Acceptance |
|---|---|---|
| FR-01 | Chọn target | Phân biệt cửa sổ Optitex với app khác; focus sai thì không lưu sự kiện/ảnh |
| FR-02 | Điều khiển ghi | Start/Pause/Resume/Stop/E-stop; recovery khi tắt đột ngột |
| FR-03 | Capture | Event có timestamp tương đối, loại, target, vị trí normalized, DPI, UI element nếu có; không raw text |
| FR-04 | Chú thích | Ghi chú, đánh dấu bước quan trọng, tham số; sửa vẫn giữ revision gốc |
| FR-05 | Evidence | Chỉ ảnh target; preview, xóa/che trước khi xuất hoặc gửi AI; không chụp login/password/popup lạ |
| FR-06 | Timeline | Xem lại, sửa, xóa, sắp xếp bước; tự lưu |
| FR-07 | Package | Manifest, version, checksum, path; chặn zip slip/symlink/oversize/executable |
| FR-08 | AI analysis | Output AI được validate schema; tách fixed/variable, observed/inferred/confirmed; không thực thi |
| FR-09 | Skill builder | Sinh package V2 đầy đủ; không tự sinh trạng thái APPROVED |
| FR-10 | Review/publish | Chỉ publish khi có test pass trong phạm vi hỗ trợ + chuyên gia duyệt; sửa bản PUBLISHED tạo DRAFT mới |
| FR-11 | Execution | Dry-run không thao tác thật; live cần xác nhận; fail closed; timeout; stop |
| FR-12 | File safety | Chỉ làm trên bản sao trong sandbox; hash nguồn trước/sau |
| FR-13 | Compatibility | Ghi profile app/OS/locale/DPI/adapter; profile không hỗ trợ thì chặn live |
| FR-14 | Diagnostics | Log không chứa key/text nhạy cảm; lỗi có step ID |
| FR-15 | Offline | Ghi, sửa, xuất không cần mạng/API key |
| FR-16 | MCP Connection | Phát hiện Optitex đang chạy, phiên bản, process/cửa sổ; kết nối/ngắt; liệt kê tool MCP kèm trạng thái xác minh; kiểm tra khả năng điều khiển; log lỗi |
| FR-17 | MCP tool gating | Tool chưa `VERIFIED` không thể gọi ở chế độ live; mỗi tool có input schema; tool thay đổi trạng thái cần xác nhận |
| FR-18 | Create Skill | Đủ trường (ID, tên, nhóm, mô tả, ứng dụng, phiên bản, tham số, output mong đợi, tác giả, version, trạng thái); tạo ở DRAFT; nhiều phiên ghi/Skill |
| FR-19 | Media tùy chọn | Voice/video chỉ khi bật, có thông báo rõ, chỉ vùng target, có thể xóa trước xuất |
| FR-20 | AI Provider | Chọn provider/model, key trong Credential Manager, không hard-code; kiểm tra kết nối; xác nhận trước mỗi lần gửi dữ liệu thiết kế |
| FR-21 | Learning pipeline | 12 bước, mỗi bước có output lưu lại, tham chiếu event nguồn; giá trị cụ thể (vd 72 cm) được đề xuất thành tham số, không hard-code |
| FR-22 | Clarification loop | AI tạo câu hỏi; chuyên gia trả lời; phân tích lại tạo LearningSession mới, giữ lịch sử |
| FR-23 | Multi-session learning | Học từ ≥2 phiên; báo mâu thuẫn giữa phiên, không tự giải quyết |
| FR-24 | Review workspace | So sánh bước học được với recording gốc, ảnh từng bước, sửa rule/tham số/workflow |
| FR-25 | Skill Library | Danh sách, tìm, lọc, version history, import/export package |
| FR-26 | Backup/restore | Sao lưu và khôi phục toàn bộ dữ liệu cục bộ, kiểm checksum |
| FR-27 | Lifecycle | Trạng thái Skill theo `01-business-workflow.md`; chuyển trạng thái không hợp lệ bị chặn và ghi audit |
| FR-28 | Distribution | EXE/installer, không cần Python, tiếng Việt, hướng dẫn cài đặt/sử dụng |

## 7. Yêu cầu phi chức năng
- UI tiếng Việt, tối thiểu 1366×768, DPI 100/125/150%, điều hướng bàn phím, không có nút "chết", không dữ liệu giả.
- E-stop ≤1 s (đo thật). Capture không chạy trên UI thread.
- Mọi output AI và mọi package nhập vào đều là dữ liệu không tin cậy.
- Log append-only theo run/session; không chứa API key, text gõ tự do.

## 8. Tiêu chí nghiệm thu tổng
Gate A (demo), Gate B (Optitex pilot ≥9/10 trên tác vụ đã chọn, 0 ghi đè, 0 thao tác cửa sổ lạ), Gate C (phân phối trên máy sạch). Chi tiết: `09-testing-strategy.md`.

## 9. Ngoài phạm vi MVP
Fine-tune mô hình, SaaS, AutoCAD/CAD khác, tự động phê duyệt, chạy script tùy ý, đồng bộ cloud.
