# Báo cáo kiểm thử — Bài 09: Yêu cầu đổi giữa chừng

## 1. Kiểm bản hiện tại theo 3 tiêu chí của spec cũ (trước khi sửa)

| Tiêu chí spec cũ | Kết quả thực tế trên bản gốc | Đánh giá |
|---|---|---|
| 1. Đặt `09:00–11:00` thành công; `09:00–11:01` bị từ chối | `09:00–11:00` → HTTP `201`; `09:00–11:01` → HTTP `400` (`"Mỗi lịch dài tối đa 2 giờ"`) | Đạt |
| 2. Đặt `09:00–09:15` thành công; `09:00–09:14` bị từ chối | `09:00–09:15` → HTTP `201`; `09:00–09:14` → HTTP `400` (`"Mỗi lịch cần dài ít nhất 15 phút"`) | Đạt |
| 3. Đổi giờ một lịch thành `08:00–12:00` bị từ chối, lịch cũ giữ nguyên | `PATCH /api/bookings/1/reschedule` (`08:00–12:00`) → HTTP `200`, lịch cũ `id=1` bị ghi `cancelled_at` và tạo lịch mới 4 giờ | **Không đạt** |

- **Nguyên nhân:** `PATCH /api/bookings/:id/reschedule` trong `server/index.js` không gọi `checkDuration`.

## 2. Thứ tự đã thực hiện

1. Kiểm bản hiện tại theo spec cũ (phát hiện lỗi ở Tiêu chí 3).
2. Cập nhật spec trong `docs/specs/duration-limit.md` theo `docs/change-request.md` và chốt thêm các trường hợp biên (lịch dài đã có giữ nguyên, đổi giờ áp dụng đúng giới hạn phòng mới, tối thiểu 15 phút cho mọi phòng, phòng không tồn tại trả HTTP `400`).
3. Lập lại plan trong `docs/plans/duration-limit.md`, bổ sung việc sửa lỗi bỏ sót kiểm tra thời lượng khi đổi giờ.
4. Sửa code tại `server/duration.js` và `server/index.js`.
5. Kiểm thử theo spec mới qua API, trình duyệt (`http://localhost:5190`) và `npm run build`.

## 3. Kết quả tự thử theo spec mới

| Phòng | Thao tác | Thời lượng | Phải thấy | Thấy |
|---|---|---|---|---|
| Phòng Mai | đặt mới | 4 giờ (`09:00–13:00`) | thành công | Hiện `"Đã đặt phòng"`, lịch `Đào tạo nội bộ · Phòng Mai · Thứ Tư, 16/12 · 09:00–13:00` xuất hiện trong **Lịch của tôi** và lưu trong DB (`cancelled_at: null`). |
| Phòng Sen | đổi giờ | 2 giờ 1 phút (`09:00–11:01`) | từ chối, lịch cũ còn | API trả HTTP `400`, hiện `"Phòng Sen chỉ được đặt tối đa 2 giờ"`; sau khi đóng và tải lại trang, lịch cũ `Họp nhóm tuần · Phòng Sen · Thứ Hai, 14/12 · 09:00–10:00` vẫn còn nguyên (`cancelled_at: null`). |
