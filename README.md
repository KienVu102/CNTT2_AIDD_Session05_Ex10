# S05 Bài 10 — Gỡ một hội thoại làm ba việc

Dự án thực hành trên `starter-booking-app` nhằm tách một hội thoại dài bị đan xen nhiều yêu cầu ([docs/chat-log.md](./docs/chat-log.md)) thành các việc độc lập, kiểm tra và commit riêng từng việc.

## Cấu trúc tài liệu & nộp bài

- [docs/chat-log.md](./docs/chat-log.md): Hội thoại gốc của Nam và chị Linh.
- [docs/analysis.md](./docs/analysis.md):
  1. Tách 3 việc từ hội thoại và tổng hợp các yêu cầu đã chốt (kể cả quy tắc của chị Linh).
  2. Đề xuất 2 cách tổ chức hội thoại và bảng so sánh theo 4 tiêu chí (dễ kiểm, dễ bỏ một việc, số lần phải giải thích lại, nguy cơ lẫn việc).
  3. Lựa chọn cách làm và lời giao chuẩn cho từng việc.
- [docs/handoff.md](./docs/handoff.md): Tài liệu bàn giao chi tiết cho **2 việc còn lại** (Việc 2 và Việc 3) để thực hiện ở các hội thoại và commit riêng.
- [ai-log.md](./ai-log.md): Nhật ký giao việc theo mẫu.
- `evidence/`: Ảnh chụp màn hình kiểm chứng Việc 1 trên ứng dụng.

## Việc đã hoàn thành & commit

- **Việc 1:** Thêm ô tìm kiếm theo nội dung ở màn **Lịch của tôi** (`src/MyBookings.jsx`, `src/styles.css`):
  - Lọc ngay khi gõ, không phân biệt chữ hoa chữ thường.
  - Khi không khớp lịch nào, hiển thị đúng thông báo: `Không tìm thấy lịch phù hợp`.

## Cách chạy dự án

```bash
npm install
npm run server
npm run dev
```

Mở hai terminal cho `npm run server` (API tại `http://localhost:5191`) và `npm run dev` (Web tại `http://localhost:5190`).
