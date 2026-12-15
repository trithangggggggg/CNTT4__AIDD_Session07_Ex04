# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt từ hôm nay đến hết ngày thứ 14 kể từ hôm nay; hiện ngày xa nhất còn đặt được khi từ chối.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị đổi số ngày.
- Lịch đã đặt từ trước vẫn được giữ nguyên, kể cả khi ngày đặt đã vượt giới hạn.

## Hành vi
- Hôm nay và ngày thứ 14 kể từ hôm nay đều được đặt.
- Ngày đã qua và ngày sau ngày thứ 14 bị từ chối.
- Máy chủ từ chối ngày không hợp lệ; kiểm tra trên giao diện không thay thế kiểm tra máy chủ.
- Lỗi khi ngày quá xa phải ghi rõ ngày xa nhất còn đặt được.
- Đổi giờ mà không đổi ngày thì không kiểm tra lại giới hạn ngày. Đây là quyết định xử lý phần chưa được chốt trong buổi hỏi đáp: ngày đặt không thay đổi, đồng thời lịch cũ vượt giới hạn vẫn được giữ nguyên.

## Trường hợp biên
- Ngày thứ 14 được tính trong giới hạn; ngày thứ 15 không được tính.
- Ngày hôm nay được tính; ngày trước hôm nay không được tính.
- Lịch cũ vượt giới hạn không bị hủy hoặc thay đổi khi áp dụng quy tắc.
- Gửi yêu cầu trực tiếp đến máy chủ với ngày ngoài giới hạn vẫn bị từ chối và không tạo lịch mới.

## Tiêu chí nghiệm thu
Gọi ngày hiện tại là `D`.

| STT | Cho trước | Khi | Thì |
|---|---|---|---|
| 1 | Form đặt phòng có ngày `D` | Gửi đặt phòng | Lịch được tạo thành công. |
| 2 | Form đặt phòng có ngày `D + 14 ngày` | Gửi đặt phòng | Lịch được tạo thành công. |
| 3 | Form đặt phòng có ngày `D + 15 ngày` | Gửi đặt phòng | Máy chủ từ chối, không tạo lịch mới; giao diện báo ngày cụ thể `D + 14 ngày` là ngày xa nhất còn đặt được. |
| 4 | Form đặt phòng có ngày `D - 1 ngày` | Gửi đặt phòng | Máy chủ từ chối, không tạo lịch mới; giao diện báo ngày đặt đã qua. |
| 5 | Có sẵn một lịch đặt ngày `D + 15 ngày` từ trước | Tải danh sách lịch | Lịch cũ vẫn còn nguyên, không bị hủy. |
| 6 | Có sẵn một lịch đặt ngày `D + 15 ngày` từ trước | Chỉ đổi giờ bắt đầu/kết thúc, không đổi ngày | Đổi giờ thành công; lịch vẫn giữ nguyên ngày và không bị hủy. |
| 7 | Máy chủ nhận được yêu cầu `POST /api/bookings` với ngày `D + 15 ngày`, không qua kiểm tra giao diện | Gửi yêu cầu trực tiếp đến API | Máy chủ từ chối và không tạo lịch mới. |
