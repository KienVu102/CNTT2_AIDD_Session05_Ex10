# Tài liệu bàn giao (Handoff) — 2 việc còn lại

Tài liệu này dùng để mở **hai hội thoại riêng biệt** cho hai việc còn lại từ [docs/chat-log.md](./chat-log.md), theo cách tổ chức đã chọn trong [docs/analysis.md](./analysis.md) (**1 Việc = 1 Hội thoại = 1 Commit**).

## Trạng thái hiện tại của repo

- **Đã hoàn thành và commit riêng:** Việc 1 — Thêm ô tìm kiếm theo nội dung ở màn `Lịch của tôi` (`src/MyBookings.jsx`, `src/styles.css`).
- **Chưa làm (cần thực hiện tiếp):** Việc 2 và Việc 3 bên dưới.
- **Cách chạy ứng dụng để kiểm tra:**
  - Terminal 1: `npm run server` (API `http://localhost:5191`, dữ liệu SQLite tại `server/data.db`)
  - Terminal 2: `npm run dev` (Web `http://localhost:5190`)

---

## Việc 2: Màn "Phòng họp" hiện số lịch của mỗi phòng theo ngày chọn được

### Nguồn yêu cầu trong `docs/chat-log.md`
- Dòng 3 (Nam): *"À, màn Phòng họp cần hiện số lịch của mỗi phòng trong một ngày chọn được."*
- Dòng 4 (Chị Linh — **vẫn có hiệu lực**): *"Lịch đã hủy không được đếm. Ngày mặc định là 14/12/2026."*
- Dòng 5 (Agent cũ): *"Đang sửa server/index.js để trả thêm số lịch."* (chưa hoàn thành, chưa kiểm).

### Phạm vi file cần sửa
- `server/index.js` (endpoint `GET /api/rooms`)
- `src/Rooms.jsx` (và `src/styles.css` nếu cần)
- **Không sửa** `src/MyBookings.jsx` hay `src/main.jsx`.

### Yêu cầu kỹ thuật & Tiêu chí nghiệm thu
1. **Backend (`server/index.js`):**
   - `GET /api/rooms` nhận query `?date=YYYY-MM-DD`, nếu không truyền thì mặc định `2026-12-14`.
   - Trả về danh sách phòng kèm `bookingCount` (số lịch đặt phòng trong ngày `date` của phòng đó).
   - Chỉ đếm các bản ghi có `cancelled_at IS NULL` (lịch đã hủy **không được đếm**).
2. **Frontend (`src/Rooms.jsx`):**
   - Hiển thị ô chọn ngày (`<input type="date">`), giá trị mặc định là `2026-12-14` (`14/12/2026`).
   - Khi người dùng đổi ngày, gọi lại `/api/rooms?date=...` và cập nhật số lịch hiển thị trên từng thẻ phòng.
3. **Kiểm tra & Commit:**
   - Mở web tại tab `Phòng họp`, kiểm tra ngày mặc định là `14/12/2026` và số lịch hiển thị đúng với dữ liệu `npm run show:bookings`.
   - Thử hủy một lịch ở tab `Lịch của tôi`, quay lại `Phòng họp` kiểm tra số lịch giảm đúng 1 (lịch đã hủy không được đếm).
   - Đổi sang ngày khác để xác nhận số lịch cập nhật theo ngày.
   - Commit riêng cho Việc 2.

### Lời giao gợi ý cho hội thoại mới (Việc 2)
> Mở hội thoại mới trên repo `ex10`, đọc `docs/handoff.md` mục **Việc 2** và chỉ thực hiện duy nhất Việc 2:
> - Sửa `GET /api/rooms` trong `server/index.js` nhận `?date=YYYY-MM-DD` (mặc định `2026-12-14`) để trả thêm `bookingCount`, chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`).
> - Sửa `src/Rooms.jsx` thêm bộ chọn ngày mặc định `2026-12-14` và hiển thị số lịch của mỗi phòng theo ngày đang chọn.
> - Không sửa `MyBookings.jsx` hay `main.jsx`. Kiểm tra trên web với ngày mặc định, đổi ngày, và trường hợp có lịch đã hủy, rồi commit riêng.

---

## Việc 3: Đổi tiêu đề màn "Đặt phòng" thành `'Đặt phòng mới'`

### Nguồn yêu cầu trong `docs/chat-log.md`
- Dòng 6 (Nam): *"Đổi tiêu đề màn Đặt phòng thành 'Đặt phòng mới' luôn."*

### Phạm vi file cần sửa
- `src/main.jsx` (`TITLES.book`)
- **Không sửa** `src/MyBookings.jsx`, `src/Rooms.jsx`, hay `server/index.js`.

### Yêu cầu kỹ thuật & Tiêu chí nghiệm thu
1. Trong `src/main.jsx`, đổi `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
2. Mở web, bấm sang tab `Đặt phòng`, kiểm tra thẻ `<h1>` hiển thị đúng `Đặt phòng mới`.
3. Commit riêng cho Việc 3.

### Lời giao gợi ý cho hội thoại mới (Việc 3)
> Mở hội thoại mới trên repo `ex10`, đọc `docs/handoff.md` mục **Việc 3** và chỉ thực hiện duy nhất Việc 3:
> - Trong `src/main.jsx`, đổi `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
> - Không sửa các file khác. Kiểm tra trên trình duyệt ở tab `Đặt phòng`, rồi commit riêng.

