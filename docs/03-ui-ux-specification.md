# 03 — Đặc tả UI/UX V2

Nguyên tắc: tiếng Việt, chuyên nghiệp, ít chữ kỹ thuật, theme sáng, 1366×768 tối thiểu, DPI 100/125/150%, điều hướng bàn phím, không nút "chết" (chức năng chưa có thì ẩn hoặc ghi "Sắp có"), lỗi luôn kèm hướng dẫn. Không mô phỏng giao diện Optitex.

## 1. Khung ứng dụng
```
┌───────────────────────────────────────────────────────────────────────────────┐
│ AI Skill Studio                         ● Optitex 25: Đã kết nối   [?] [⚙]    │
├──────────────┬────────────────────────────────────────────────────────────────┤
│ ▣ Tổng quan  │                                                                │
│ ⇄ Kết nối MCP│                   (nội dung màn hình)                          │
│ ＋ Tạo Skill  │                                                                │
│ ● Ghi thao tác│                                                               │
│ ✦ AI học      │                                                               │
│ ✓ Review Skill│                                                               │
│ ▤ Thư viện    │                                                               │
│ ⚙ Cài đặt     │                                                               │
└──────────────┴────────────────────────────────────────────────────────────────┘
```
Tên menu (VI / EN trong code): Tổng quan/Dashboard, Kết nối MCP/MCP Connections, Tạo Skill/Create Skill, Ghi thao tác/Skill Recorder, AI học/AI Learning, Review Skill/Skill Review, Thư viện Skill/Skill Library, Cài đặt/Settings.

## 2. Màn hình
| ID | Màn hình | Thành phần chính | Hành động |
|---|---|---|---|
| SCR-01 | Tổng quan | thẻ trạng thái kết nối; Skill theo trạng thái; câu hỏi AI chờ trả lời; test gần nhất | mở nhanh tới từng mục |
| SCR-02 | Kết nối MCP | danh sách ứng dụng phát hiện (tên, phiên bản, PID, cửa sổ); trạng thái server; bảng tool (tên, mô tả, trạng thái VERIFIED/EXPERIMENTAL/DISABLED, bằng chứng); log | Kết nối, Ngắt, Kiểm tra khả năng, Khởi động lại server, Xuất log |
| SCR-03 | Tạo Skill | form: ID, tên, nhóm, mô tả, ứng dụng, phiên bản, tham số (bảng: tên, kiểu, đơn vị, bắt buộc, mô tả), output mong đợi, tác giả, version | Lưu DRAFT, Lưu và ghi phiên đầu |
| SCR-04 | Ghi thao tác — chuẩn bị | chọn Skill, cửa sổ target, file đầu vào (copy vào sandbox), giá trị tham số ví dụ, file output chuẩn, bật/tắt voice/video (nếu được phép) | Bắt đầu ghi |
| SCR-04b | Thanh ghi nổi | ● REC 00:03:12 · 14 bước · "Đang ghi: PDS – style01.pds" | Ghi chú, Đánh dấu quan trọng, Tạm dừng/Tiếp tục, Dừng, DỪNG KHẨN |
| SCR-05 | Timeline phiên | danh sách bước (ảnh trước/sau, loại thao tác, UI element, ghi chú, tham số gắn), xem lại tuần tự | Sửa, Xóa, Gộp, Che ảnh, Gắn tham số, Ghi thêm ví dụ |
| SCR-06 | AI học | chọn phiên; chọn provider/model hoặc "Phân tích thủ công"; xem trước dữ liệu gửi; tiến trình 12 bước; câu hỏi của AI + ô trả lời | Học, Xác nhận gửi, Trả lời, Phân tích lại, Xuất/Nhập thủ công |
| SCR-07 | Review Skill | 3 cột: bước recording gốc ↔ bước AI học ↔ chi tiết (ảnh, rule, tham số, pre/post); tab Rules, Tham số, Workflow, Câu hỏi, Test | Sửa, Yêu cầu phân tích lại, Dry-run, Test, Approve, Publish, Export |
| SCR-07b | Test runner | chọn test case, sửa tham số, kế hoạch thực thi, xác nhận; kết quả từng bước, verifier, log | Chạy, Dừng, Đánh giá Pass/Fail (chuyên gia) |
| SCR-08 | Thư viện Skill | bảng Skill + version + trạng thái + ứng dụng tương thích; lọc, tìm | Mở, Nhân bản version, Import, Export, Ngừng dùng |
| SCR-09 | Cài đặt | thư mục dữ liệu, retention, allowlist ứng dụng, phím dừng khẩn, AI provider (key, model), chính sách gửi cloud, media, backup/khôi phục, chẩn đoán, thông tin phiên bản | Lưu, Kiểm tra kết nối AI, Sao lưu, Khôi phục |

## 3. Trạng thái và thông báo
- Màu trạng thái Skill cố định: DRAFT xám, RECORDING đỏ, ANALYZING tím, NEED_CLARIFICATION cam, REVIEWING xanh dương, TESTING vàng, APPROVED xanh lá nhạt, PUBLISHED xanh lá, FAILED đỏ đậm, REVIEW_REQUIRED cam đậm.
- Hộp xác nhận gửi cloud liệt kê: provider, model, số ảnh, dung lượng, có/không file thiết kế, mục đích. Nút mặc định là "Hủy".
- Xác nhận điều khiển Optitex: hiển thị kế hoạch, file bản sao, cảnh báo "không thao tác chuột/bàn phím trong khi chạy", nút DỪNG KHẨN luôn hiện.

## 4. Kiểm thử UX
- Mỗi màn hình: pytest-qt smoke (mở, điều hướng bàn phím, không exception).
- Kiểm thử với 1–2 chuyên gia thật trên SCR-03/04/05 trước khi giao pilot (đo: hoàn thành ghi 1 phiên không cần hỗ trợ).
