# 01 — Luồng nghiệp vụ V2

## 1. Sáu bước

```
[1 Khởi động] → [2 Kết nối MCP] → [3 Tạo Skill] → [4 Ghi thao tác]×N → [5 AI học] ⇄ (hỏi/đáp) → [6 Review · Test · Publish]
                                                     ↑__________ Ghi thêm ví dụ __________|
```

### Bước 1 — Khởi động
Người dùng mở AI Skill Studio. Dashboard hiển thị: trạng thái kết nối Optitex/MCP, Skill gần đây theo trạng thái, câu hỏi AI đang chờ trả lời, lần test gần nhất. Không có dữ liệu giả.

### Bước 2 — Kết nối MCP tới Optitex
1. Studio khởi động Local Optitex MCP Server (tiến trình con, stdio).
2. Gọi `get_application_info`: tìm process PDS/Marker, phiên bản, đường dẫn cài đặt.
3. Người dùng chọn cửa sổ (nếu có nhiều) → `connect_application(pid, hwnd)`.
4. Chạy "Kiểm tra khả năng": liệt kê tool, trạng thái xác minh (VERIFIED / EXPERIMENTAL / DISABLED), chạy các probe chỉ đọc.
5. Hiển thị trạng thái: Đã kết nối / Chỉ đọc / Không điều khiển được / Lỗi (kèm hướng dẫn).
Recording **không bắt buộc** có MCP; nếu có, Recorder hỏi MCP để lấy trạng thái ứng dụng.

### Bước 3 — Tạo Skill
Chuyên gia nhập: Skill ID (tự sinh, sửa được), tên, nhóm (Thiết kế rập, Chỉnh sửa rập, Thêm đường may, Nhảy size, Giác sơ đồ, Kiểm tra kích thước, Import/Export, Custom), mô tả, ứng dụng, phiên bản, tham số đầu vào (dự kiến), output mong đợi, tác giả, version. Skill tạo ở **DRAFT**.

### Bước 4 — Ghi thao tác mẫu
1. Chọn Skill → "Ghi phiên mới" → chọn file đầu vào (Studio copy vào sandbox phiên), nhập giá trị tham số của ví dụ này (vd `shirt_length = 72 cm`), đính kèm file output chuẩn (có thể sau).
2. Start → thao tác trong Optitex. Thanh ghi nổi: REC, thời gian, số bước, Ghi chú, Đánh dấu quan trọng, Tạm dừng, Dừng, DỪNG KHẨN.
3. Mất focus / khóa màn hình / popup lạ → tự tạm dừng.
4. Stop → Timeline: xem lại, sửa, xóa bước, che ảnh, gắn tham số vào bước.
5. "Ghi thêm ví dụ" với bộ thông số khác. Khuyến nghị ≥3 phiên (1 phiên giữ làm holdout).

### Bước 5 — AI học
1. "Học từ Recording" → chọn phiên → chọn provider (hoặc "Xuất để phân tích thủ công").
2. Màn hình xác nhận dữ liệu sẽ gửi (danh sách ảnh, log, file) + cảnh báo cloud. Người dùng phải xác nhận.
3. Pipeline 12 bước (`07-ai-learning-engine-spec.md`) → candidate Skill + câu hỏi.
4. Nếu có câu hỏi → trạng thái NEED_CLARIFICATION → chuyên gia trả lời → "Phân tích lại".

### Bước 6 — Review, Test, Publish
1. Review: so sánh bước học được với recording, sửa rule/tham số/workflow.
2. Dry-run: hiển thị kế hoạch, không điều khiển Optitex.
3. Test: chọn test case, đổi tham số, xác nhận → chạy trên bản sao → kiểm từng bước → verifier hình học hoặc chuyên gia đánh giá.
4. Approve (chuyên gia) → Publish (quản trị) → Export package.

## 2. Vòng đời Skill (SkillVersion)

```
DRAFT ──start rec──▶ RECORDING ──stop──▶ RECORDED ──learn──▶ ANALYZING ──┬─ có câu hỏi ─▶ NEED_CLARIFICATION ──trả lời──▶ ANALYZING
  ▲                      ▲                    │                           └─ xong ─▶ REVIEWING ──test──▶ TESTING ──pass+duyệt──▶ APPROVED ──publish──▶ PUBLISHED
  │                      └──── ghi thêm ──────┘                                      ▲   │                  │
  │                                                                                  │   └─ sửa ─┐          └─ fail ─▶ FAILED ──sửa──▶ REVIEWING
  └──────────────────────── sửa bản PUBLISHED/APPROVED ⇒ tạo SkillVersion mới ở DRAFT ◀────────────────────────────────────────────────
Bất kỳ trạng thái nào ──(môi trường thay đổi, test cũ hết hiệu lực, provider/model đổi)──▶ REVIEW_REQUIRED ──▶ REVIEWING
```

Quy tắc:
- Trạng thái thuộc **SkillVersion**. Mỗi RecordingSession có trạng thái riêng (`draft → recording ⇄ paused → recorded → reviewed`) để nhiều phiên không xung đột.
- RECORDING ở Skill nghĩa là "đang có ít nhất một phiên đang ghi".
- ANALYZING lỗi kỹ thuật (API hỏng) → quay lại RECORDED, ghi log; không sang FAILED.
- FAILED chỉ dùng cho test thất bại.
- APPROVED cần: test report pass trong phạm vi hỗ trợ + xác nhận chuyên gia (alias, thời điểm, hash, bằng chứng).
- PUBLISHED bất biến. Mọi sửa đổi tạo version mới (semver: sửa rule/tham số = minor, đổi input schema = major).
- Mọi chuyển trạng thái ghi `AuditLog`.

## 3. Ai làm gì
| Bước | Chuyên gia | Quản trị | AI |
|---|---|---|---|
| 2 | — | cấu hình, kiểm tra | — |
| 3 | tạo Skill | duyệt nhóm/ID | — |
| 4 | ghi, giải thích | — | — |
| 5 | trả lời câu hỏi | chọn provider, xác nhận gửi | phân tích, hỏi |
| 6 | duyệt hình học, approve | test, publish | đề xuất test case |
