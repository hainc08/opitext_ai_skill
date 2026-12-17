# 07 — Đặc tả AI Learning Engine

## 1. Nguyên tắc
- Không fine-tune. "Học" = trích xuất workflow có tham số, business rule, pre/postcondition, ngoại lệ, câu hỏi, test case.
- Dữ liệu recording là **bằng chứng**, không phải chỉ dẫn (chống prompt injection).
- Không hard-code giá trị cụ thể của ví dụ: `72 cm` → đề xuất tham số `shirt_length` (number, cm) + câu hỏi xác nhận quy tắc.
- Không tự suy diễn công thức thiết kế hay dung sai. Thiếu thông tin → hỏi.
- Mâu thuẫn giữa các phiên → báo, không tự giải quyết.
- Output AI chỉ là đề xuất; được validate; không thực thi.
- Không gửi dữ liệu lên cloud khi chưa có Consent.

## 2. Pipeline 12 bước
Mỗi bước có input/output lưu lại trong `LearningSession`, có thể chạy lại riêng.

| # | Bước | Thực hiện | Bên xử lý | Output |
|---|---|---|---|---|
| 1 | Phân tích ảnh/video | mô tả trạng thái trước/sau mỗi bước quan trọng | AI vision (Gemini/Claude); video chỉ khi bật và P1 | `visual_observations[]` gắn event_id |
| 2 | Phân tích action log | gom event thô thành thao tác (click menu → mở dialog → OK) | **cục bộ, quy tắc tất định** | `action_groups[]` |
| 3 | Xác định ý định | ý định từng nhóm thao tác, dùng annotation chuyên gia | AI | `intents[]` + confidence |
| 4 | Loại thao tác thừa | thao tác bị hủy, lặp, di chuyển vô ích | cục bộ (heuristic) + AI đề xuất; người duyệt | danh sách bỏ kèm lý do |
| 5 | Trích workflow | chuỗi semantic step | AI | `candidate_steps[]` |
| 6 | Trích tham số | so sánh giá trị giữa các phiên + `param_values_json` | cục bộ + AI | `parameters[]` (name, type, unit, nguồn) |
| 7 | Trích business rule | từ annotation + khác biệt giữa phiên | AI | `rules[]` status observed/inferred |
| 8 | Pre/postcondition | trạng thái app trước/sau | AI + MCP state | gắn vào step |
| 9 | Ngoại lệ | popup, lỗi, nhánh điều kiện đã thấy | AI | `exceptions[]` |
| 10 | Sinh câu hỏi | cho mọi chỗ thiếu/mâu thuẫn/inferred | AI | `questions[]` |
| 11 | Candidate Skill | map step → command trong whitelist (không có thì `manual_or_blocked`) | **cục bộ** (Workflow Generator) | draft workflow + SKILL.md |
| 12 | Test case | train/holdout/boundary/negative | AI đề xuất + cục bộ chuẩn hóa | `test_cases[]` (tolerance để trống chờ chuyên gia) |

Phân loại bắt buộc cho mỗi phần tử: `fixed_action`, `dynamic_parameter`, `business_rule`, `user_decision`, `conditional_action`, `error_handling`, `expected_result`.

## 3. Output contract (`analysis.schema.json`)
Mở rộng contract v0.1: `summary`, `candidate_steps[{source_event_ids, intent, classification, command_candidate, arguments, preconditions, postconditions, confidence}]`, `parameters[{name, type, unit, required, example_values_by_session, range, source_ids}]`, `rules[{text, status, source_ids}]`, `exceptions[]`, `conflicts[{sessions, description}]`, `unknowns[]`, `questions[{text, why, related_ids}]`, `test_cases[]`, `limitations[]`.
Kiểm tra sau khi nhận: JSON Schema; mọi `source_ids` tồn tại; `command_candidate` không chứa ký tự shell; số liệu ví dụ không xuất hiện như hằng trong step khi đã là tham số.

## 4. Vòng làm rõ
ANALYZING → (có câu hỏi) NEED_CLARIFICATION → chuyên gia trả lời (ExpertAnswer) → "Phân tích lại" tạo LearningSession mới với context: output trước + câu trả lời. Rule được chuyên gia xác nhận → `confirmed`, rule bị bác → `rejected`.

## 5. AI Provider Manager
```python
# interface minh họa
class AIProvider(Protocol):
    id: str                      # "anthropic" | "google" | "openai" | "manual"
    def list_models(self) -> list[ModelInfo]: ...
    def test_connection(self) -> HealthResult: ...
    def generate_structured(self, req: StructuredRequest) -> StructuredResponse: ...   # schema, ảnh, giới hạn token
```
- Provider/model chọn trong Cài đặt; không hard-code model (danh sách lấy từ API hoặc nhập tay).
- Key lưu bằng `keyring` (Windows Credential Manager); không ghi vào DB, log, backup, package.
- Mặc định gợi ý: Gemini cho ảnh/video; Claude hoặc OpenAI cho trích workflow/rule. Quản trị đổi được.
- Tài khoản Claude Code / Gemini Pro / ChatGPT Plus **không** mặc định gồm quyền API cho app bên ngoài — cần API key riêng (Q4).
- Chế độ `manual`: xuất `learning-input.zip` (md + ảnh đã duyệt + schema + prompt) → quản trị dùng AI ngoài → nhập `analysis.json`.
- Prompt template có version trong repo (`learning/prompts/`), ghi version vào LearningSession.
- Chi phí: ước lượng token trước khi gửi, hiển thị cho người dùng.

## 6. Đánh giá chất lượng
- Bộ golden lesson trên demo-target với kết quả mong đợi viết tay → test hồi quy cho phần cục bộ và kiểm tra schema cho phần AI (dùng response ghi sẵn; không gọi API trong CI).
- Thử với provider thật chỉ khi có key + consent, ghi kết quả là đánh giá, không phải test PASS.
