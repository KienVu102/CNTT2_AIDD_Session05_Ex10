# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tách `ex10/docs/chat-log.md` thành các việc độc lập, tổng hợp những gì đã chốt (kể cả quy tắc của chị Linh), đề xuất ít nhất 2 cách tổ chức hội thoại và so sánh theo 4 tiêu chí (dễ kiểm, dễ bỏ một việc, số lần phải giải thích lại, nguy cơ lẫn việc), chọn một cách và viết lời giao cho từng việc. | Đã tách rõ 3 việc, lập bảng so sánh 2 cách tổ chức hội thoại, chọn **Cách 1 (1 Việc = 1 Hội thoại = 1 Commit)** và viết lời giao chuẩn cho từng việc trong `docs/analysis.md`. | Đọc đối chiếu từng dòng của `docs/chat-log.md` với `docs/analysis.md`, kiểm tra đủ 2 yêu cầu của chị Linh (dòng 4 và dòng 8) và đủ 4 tiêu chí so sánh. |
| 2 | Làm trên `starter-booking-app` (chỉ sửa phần liên quan đến màn **Lịch của tôi**, không đụng sang màn Phòng họp hay tiêu đề Đặt phòng): thêm ô tìm kiếm theo nội dung (`title`) ở `src/MyBookings.jsx`, lọc ngay khi gõ (`onChange`), không phân biệt chữ hoa chữ thường; nếu có lịch nhưng không khớp từ khóa nào thì hiện đúng `Không tìm thấy lịch phù hợp`; kiểm tra trên web và commit riêng. | Đã sửa `src/MyBookings.jsx` và `src/styles.css`, chạy `npm run build` thành công và commit riêng (`1dff1a3`). | Mở web tại `http://localhost:5190/` (tab `Lịch của tôi`), gõ `"demo"` để kiểm tra lọc không phân biệt hoa/thường (`Demo cho khách`), gõ `"khongtontai123"` để kiểm tra thông báo `Không tìm thấy lịch phù hợp`, lưu ảnh vào `evidence/`. |
| 3 | Viết `docs/handoff.md` cho hai việc còn lại (Việc 2: màn Phòng họp hiện số lịch theo ngày chọn được mặc định `14/12/2026`, không đếm lịch đã hủy; Việc 3: đổi tiêu đề màn Đặt phòng thành `'Đặt phòng mới'`). | Đã tạo `docs/handoff.md` đầy đủ phạm vi file, quy tắc nghiệp vụ của chị Linh, tiêu chí nghiệm thu và lời giao gợi ý cho từng hội thoại mới. | Đọc lại `docs/handoff.md` để xác nhận đủ 2 việc còn lại, đúng tên file và đúng các điều kiện đã chốt. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ agent làm lệch trong quá trình tách việc và thực hiện Việc 1. Khi kiểm tra lần đầu, Chrome chưa bật remote debugging nên agent chưa tự mở trình duyệt chụp ảnh được; sau khi bật `chrome://inspect/#remote-debugging`, agent đã vào kiểm tra đầy đủ.
- Phát hiện bằng cách nào: Đọc `git diff` của commit Việc 1 (chỉ chạm `src/MyBookings.jsx` và `src/styles.css`, không chạm `Rooms.jsx`, `server/index.js` hay `main.jsx`), chạy `npm run build`, và kiểm tra trực tiếp trên trình duyệt với 2 trường hợp (từ khóa `"demo"` và `"khongtontai123"`).
- Đã xử lý và kiểm lại ra sao: Đã chụp 2 ảnh minh chứng lưu tại `evidence/01-search-filtered.png` và `evidence/02-search-empty.png`.

