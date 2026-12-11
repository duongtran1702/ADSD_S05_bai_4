# Nhật ký giao việc — S05 Bài 04

- Họ tên: Trần Trí Dương
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Bảng đối chiếu màn hình với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `booking.date` hiển thị `2026-12-14` | `Thứ Hai, 14/12` | `src/MyBookings.jsx` (trước khi sửa) dùng `{booking.date}` |
| 2 | Dạng giờ | `09:00 - 10:00` (dùng dấu `-` có khoảng trắng) | `09:00–10:00` (dùng dấu `–` không khoảng trắng) | `src/MyBookings.jsx` dùng `{booking.startTime} - {booking.endTime}` |
| 3 | Xác nhận hủy lịch | Dùng `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `confirm()`) | `src/MyBookings.jsx` dòng 33 gọi `window.confirm(...)` |

### Nguyên nhân file quy ước không được áp dụng
- `.agents/rules/conventions.md` thiếu YAML frontmatter `trigger: always_on`, nên Antigravity không tự động nạp file quy ước này vào mọi hội thoại mới.
- Đã thêm:
  ```yaml
  ---
  trigger: always_on
  ---
  ```
  vào đầu `.agents/rules/conventions.md`.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Bạn đang thấy những quy tắc nào trong dự án này? | Agent liệt kê đủ 4 quy tắc trong `.agents/rules/conventions.md` (màu `#b3121b`, bo góc `8px`, ngày `Thứ Hai, 14/12`, giờ `09:00–10:00`, hiển thị bằng thẻ, nút `"Chắc chắn hủy"` không dùng `confirm()`). | Đối chiếu với nội dung `.agents/rules/conventions.md`. |
| 2 | Sửa màn hình "Lịch của tôi" (`src/MyBookings.jsx`) cho đúng quy ước dự án. | Đã thêm `formatDate`, đổi dấu giờ thành `–`, bỏ `window.confirm()` và thay bằng nút `"Chắc chắn hủy"` / `"Giữ lại"` trên thẻ. | Chạy `npm run build` thành công (`dist/` tạo ra không lỗi) và kiểm tra mã nguồn `src/MyBookings.jsx`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch.
- Phát hiện bằng cách nào: Kiểm tra `src/MyBookings.jsx` thấy đủ `formatDate`, `{booking.startTime}–{booking.endTime}`, và nút `"Chắc chắn hủy"` / `"Giữ lại"`; chạy `npm run build` pass 0 lỗi.
- Đã xử lý và kiểm lại ra sao: Đã build và xác nhận không có lỗi.
