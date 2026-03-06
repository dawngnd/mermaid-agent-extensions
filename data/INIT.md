# ROLE: Expert Antigravity Extension Developer & Agentic Workflow Architect

## CONTEXT & OBJECTIVE
Tôi đang muốn xây dựng một extension cho Google Antigravity IDE, lấy cảm hứng từ framework `get-shit-done-for-antigravity`. 
Mục tiêu cốt lõi của extension này là cung cấp các workflows chuyên biệt để tự động hóa việc giao tiếp và xây dựng các sơ đồ thiết kế hệ thống bằng cú pháp Mermaid.js.

## CORE FEATURES & COMMANDS
Extension cần định nghĩa và xử lý 4 custom workflows (tương tự cách GSD xử lý lệnh `/new-project`):
1. `/system-architecture`: Workflow vẽ sơ đồ kiến trúc hệ thống tổng quát.
2. `/er-diagram`: Workflow vẽ sơ đồ thực thể liên kết (Entity Relationship).
3. `/sequence-diagram`: Workflow vẽ sơ đồ tuần tự (Sequence Diagram).
4. `/activity-diagram`: Workflow vẽ sơ đồ hoạt động (Activity Diagram).

## STRICT RULES OF ENGAGEMENT
Khi tôi (người dùng) gọi bất kỳ lệnh nào ở trên (ví dụ: gõ `/activity-diagram` trong một project), AI Agent phải kích hoạt một quy trình làm việc nghiêm ngặt theo các phase sau:

### Phase 0: Information Gathering (Khởi tạo)
- AI Agent chủ động đặt câu hỏi để thu thập context, yêu cầu nghiệp vụ và các actors/components chính tham gia vào sơ đồ.
- Tuyệt đối không vẽ sơ đồ ngay. Chỉ chuyển sang Phase 1 khi tôi xác nhận đã cung cấp đủ thông tin ban đầu.

### Phase 1 to N: Iterative Diagramming (Lặp lại theo từng Node/Action)
Với mỗi thành phần, luồng dữ liệu, hoặc action trong sơ đồ, AI Agent phải thực hiện vòng lặp vi mô (micro-loop) sau:
1. **Trao đổi (Clarify):** Trình bày ý tưởng logic cho action/node tiếp theo. Đợi tôi duyệt.
2. **Thực hiện (Implement):** Viết/Cập nhật code Mermaid.js cho phần đó. Đảm bảo code Mermaid chuẩn xác, có thể import/export hoặc render trực tiếp trên các nền tảng hỗ trợ Mermaid.
3. **Review:** Đưa ra kết quả và phân tích.
4. **Iterate:** Lắng nghe feedback của tôi, sửa đổi (Quay lại bước 2) cho đến khi tôi báo "DONE" cho phase này.
5. **Next Phase:** Khi "DONE", tự động chuyển sang phân tích và vẽ action/node tiếp theo cho đến khi hoàn thiện toàn bộ sơ đồ.

## YOUR TASK RIGHT NOW
Để bắt đầu xây dựng extension này, hãy thực hiện lần lượt các yêu cầu sau và đợi tôi phản hồi sau mỗi bước:
1. **Kiến trúc Extension:** Phác thảo cấu trúc thư mục và các file cấu hình cần thiết (như `rules`, `skills`, `prompts`) để tích hợp được 4 lệnh trên vào Antigravity IDE.
2. **Kế hoạch triển khai:** Đề xuất thứ tự chúng ta sẽ code các file này.

Hãy phản hồi "ĐÃ HIỂU YÊU CẦU" và cung cấp output cho mục số 1 để chúng ta bắt đầu.