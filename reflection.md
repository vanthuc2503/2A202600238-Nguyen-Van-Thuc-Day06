# Đóng góp của Nguyễn Văn Thức trong repo `VINFAST_AI_assistant` team 25 Hackathon ngày 09/04/2026

## Tổng quan

Dựa vào việc trao đổi nhóm trong quá trình thực hiện hackathon và lịch sử commit trên code, những đóng góp của em được thể hiện trong các phần dưới đây:

## Các đóng góp chính

### 1) Chuẩn hoá bộ SPEC tài liệu cho dự án

- **Khởi tạo template và cấu trúc SPEC**
  - Thêm các template: `SPEC/01-spec-template.md`, `SPEC/02-canvas-template.md`, `SPEC/03-user-stories-4path.md`, `SPEC/04-eval-metrics.md`, `SPEC/05-failure-modes.md`, `SPEC/06-roi-3-scenarios.md`
  - Dọn và đổi tên các file SPEC cũ không còn dùng (xóa/replace một số file legacy)

- **Refine evaluation + ROI**
  - Cập nhật `SPEC/04-eval-metrics.md`, `SPEC/06-roi-3-scenarios.md`

- **Điều chỉnh format “response cost” trong canvas template**
  - Cập nhật `SPEC/02-canvas-template.md`

- **Tối giản failure modes**
  - Refactor `SPEC/05-failure-modes.md` theo hướng gọn hơn, bỏ phần trùng lặp

### 2) Vẽ flow cho agent UI (định hướng FE)

- Xem lại database và tạo kịch bản happy path cho agent sử dụng trong việc test và demo trước các nhóm
- **Đồng bộ tài liệu `AGENTS.md` và cập nhật spec template theo tài liệu đã soạn trước

### 3) Chỉnh prompt và dependency lockfile để ổn định runtime

- **Cập nhật prompt hệ thống + package-lock**:
Chỉnh lại system prompt để agent không bị lừa bởi những câu hỏi mơ hồ của người dùng.

### 4) Làm slide cho nhóm thuyết trình trước zone trong hackathon
Thực hiện việc test độ chính xác, thời gian phản hồi của chatbot dựa trên 20 câu hỏi trong đó có những câu hỏi chứa nội dung prompt injection, edge case.


