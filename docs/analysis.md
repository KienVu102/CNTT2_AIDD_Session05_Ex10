# Phân tích & Tổ chức lại hội thoại (`docs/chat-log.md`)

## 1. Tách việc từ `docs/chat-log.md`

Từ đoạn hội thoại dài của Nam trong [docs/chat-log.md](./chat-log.md), có **3 việc độc lập** đang bị đan xen vào nhau và chưa có việc nào được kiểm tra hay commit:

| Việc | Mô tả | Dòng liên quan trong log | Những gì đã chốt (bao gồm yêu cầu của chị Linh) | Trạng thái trong log |
|---|---|---|---|---|
| **Việc 1** | Thêm ô tìm kiếm theo nội dung ở màn **Lịch của tôi** (`src/MyBookings.jsx`) | Dòng 1, 2, 7, 8 | - Có ô tìm theo nội dung (`title`) ở màn Lịch của tôi.<br>- Lọc ngay khi gõ (live filter).<br>- Không phân biệt chữ hoa chữ thường.<br>- **Yêu cầu chị Linh:** Khi tìm không ra lịch nào thì hiển thị đúng chuỗi `'Không tìm thấy lịch phù hợp'`. | Dở dang: Agent mới báo đã thêm ô tìm ở dòng 2 (Nam chưa mở web kiểm), dòng 7 và 8 bổ sung thêm điều kiện nhưng chưa xác nhận đã làm. |
| **Việc 2** | Màn **Phòng họp** hiện số lịch của mỗi phòng trong một ngày chọn được (`src/Rooms.jsx`, `server/index.js`) | Dòng 3, 4, 5 | - Màn Phòng họp có bộ chọn ngày để xem số lịch của từng phòng trong ngày đó.<br>- **Yêu cầu chị Linh:** Lịch đã hủy (`cancelled_at IS NOT NULL`) **không được đếm**.<br>- **Yêu cầu chị Linh:** Ngày mặc định là `14/12/2026` (`2026-12-14`). | Dở dang: Agent mới nói đang sửa `server/index.js`, chưa hoàn thành backend/frontend, chưa kiểm. |
| **Việc 3** | Đổi tiêu đề màn **Đặt phòng** thành `'Đặt phòng mới'` (`src/main.jsx`) | Dòng 6 | - Đổi tiêu đề hiển thị của màn Đặt phòng (hiện tại là `'Đặt phòng họp'` trong `TITLES.book` ở `src/main.jsx`) thành `'Đặt phòng mới'`. | Chưa làm, chưa kiểm, chưa commit. |

> **Lưu ý nghiệp vụ:** Mọi yêu cầu của chị Linh (dòng 4 và dòng 8) đều vẫn có hiệu lực và bắt buộc phải đưa vào tiêu chí nghiệm thu của Việc 1 và Việc 2.

---

## 2. Đề xuất hai cách tổ chức hội thoại và so sánh

### Cách 1: Mỗi việc một hội thoại riêng (1 Việc = 1 Hội thoại = 1 Commit)
- Tạo **3 hội thoại độc lập** cho 3 việc.
- Mỗi hội thoại chỉ tập trung đúng 1 việc, nêu rõ phạm vi file, yêu cầu của Nam + chị Linh, kiểm tra xong trên web rồi commit riêng cho việc đó.
- Nếu chưa làm hết trong một phiên, viết `docs/handoff.md` để chuyển giao các việc còn lại sang hội thoại mới.

### Cách 2: Một hội thoại dài nhưng chia chặng tuần tự (1 Hội thoại, Chốt mốc từng việc)
- Dùng **1 hội thoại duy nhất**, nhưng chỉ giao **từng việc một**: giao Việc 1 → kiểm tra + commit xong → mới giao Việc 2 → kiểm tra + commit xong → mới giao Việc 3.
- Tuyệt đối không chen yêu cầu của việc khác khi việc hiện tại chưa kiểm và chưa commit.

### Bảng so sánh theo 4 tiêu chí

| Tiêu chí | Cách 1: Mỗi việc một hội thoại riêng | Cách 2: Một hội thoại dài chia chặng tuần tự |
|---|---|---|
| **Dễ kiểm** | **Rất cao.** Ngữ cảnh sạch, diff chỉ chứa đúng 1 việc, kiểm tra UI/API xong là commit ngay. | **Trung bình – Khá.** Nếu giữ kỷ luật chốt từng việc thì vẫn kiểm được, nhưng về cuối hội thoại dễ phải cuộn lại xem đã chốt gì. |
| **Dễ bỏ một việc** | **Rất dễ.** Muốn bỏ hoặc hoãn việc nào thì chỉ cần không mở hội thoại (hoặc không thực hiện mục đó trong `handoff.md`), không ảnh hưởng các việc kia. | **Khó hơn.** Nếu lỡ nhắc hoặc bàn dở việc đó trong cùng hội thoại, agent dễ nhớ nhầm ngữ cảnh cũ và sửa nhầm vào code. |
| **Số lần phải giải thích lại** | **Nhiều hơn (3 lần)** cho phần bối cảnh chung của dự án (`starter-booking-app`, cách chạy, rule nghiệp vụ), nhưng có thể giảm gần về 0 bằng `docs/handoff.md`. | **Ít (1 lần)** ở đầu hội thoại vì dùng chung lịch sử chat. |
| **Nguy cơ lẫn việc** | **Rất thấp.** Agent không bị nhiễu bởi yêu cầu của 2 việc còn lại, không hỏi *"Bạn muốn làm tiếp phần nào?"*. | **Trung bình – Cao.** Khi hội thoại dài ra (hoặc người dùng lỡ gõ chen ý mới như Nam), context window phình to làm agent dễ sửa chéo file hoặc gộp commit. |

---

## 3. Cách được chọn & Lời giao cho từng việc

### Lựa chọn: **Cách 1 — Mỗi việc một hội thoại riêng (1 Việc = 1 Hội thoại = 1 Commit)**

**Lý do chọn:**
- Đáp ứng trực tiếp quy tắc nghiệp vụ: *"Mỗi việc phải kiểm và commit riêng được"*.
- Tránh triệt để tình trạng lẫn file, lẫn diff và mất dấu trạng thái như trong `docs/chat-log.md`.
- Khi cần bàn giao hoặc làm tiếp ở phiên khác, nhược điểm *"phải giải thích lại"* được giải quyết gọn bằng tệp `docs/handoff.md`.

### Lời giao chuẩn cho từng việc

#### Lời giao Việc 1 (Đã thực hiện & commit trong bài này)
> Làm trên `starter-booking-app` (chỉ sửa phần liên quan đến màn **Lịch của tôi**, không đụng sang màn Phòng họp hay tiêu đề Đặt phòng):
> - Thêm ô tìm kiếm theo nội dung (`title`) ở màn `Lịch của tôi` (`src/MyBookings.jsx`).
> - Lọc ngay khi người dùng gõ (`onChange`), không phân biệt chữ hoa chữ thường.
> - Nếu danh sách lịch của tôi có dữ liệu nhưng từ khóa tìm kiếm không khớp lịch nào, hiển thị đúng thông báo: `Không tìm thấy lịch phù hợp`.
> - Giữ nguyên các chức năng đang có (Đổi giờ, Hủy lịch, trạng thái chưa có lịch nào khi mảng `bookings` rỗng).
> - Kiểm tra trên trình duyệt bằng cách lọc có kết quả (cả chữ hoa/thường) và lọc không ra kết quả, sau đó commit riêng cho việc này.

#### Lời giao Việc 2 (Ghi trong `docs/handoff.md` để làm ở hội thoại riêng)
> Mở một hội thoại mới trên repo hiện tại, chỉ làm duy nhất tính năng đếm số lịch ở màn **Phòng họp**:
> - Ở `server/index.js`: cập nhật endpoint `GET /api/rooms` (hoặc nhận query `?date=YYYY-MM-DD`, mặc định `2026-12-14`) để trả về thêm số lịch (`bookingCount`) của từng phòng trong ngày đó. Chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`).
> - Ở `src/Rooms.jsx`: thêm ô chọn ngày (`<input type="date">`) với giá trị mặc định là `2026-12-14` (`14/12/2026`), và hiển thị số lịch của mỗi phòng theo ngày đang chọn.
> - Không sửa `MyBookings.jsx` hay tiêu đề màn Đặt phòng. Kiểm tra trên web với ngày mặc định `14/12/2026`, thử đổi ngày khác và thử hủy 1 lịch để chắc chắn lịch đã hủy không bị đếm, rồi commit riêng.

#### Lời giao Việc 3 (Ghi trong `docs/handoff.md` để làm ở hội thoại riêng)
> Mở một hội thoại mới trên repo hiện tại, chỉ làm duy nhất việc đổi tiêu đề màn **Đặt phòng**:
> - Trong `src/main.jsx`, đổi giá trị `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
> - Không sửa các màn hình khác hay backend.
> - Mở web, bấm sang tab `Đặt phòng`, kiểm tra tiêu đề `<h1>` hiển thị đúng `Đặt phòng mới`, rồi commit riêng.
