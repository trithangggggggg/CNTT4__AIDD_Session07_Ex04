# Rà soát spec giới hạn đặt phòng

## Bảng chỗ hở tự rà soát trước khi nhờ agent

Đối chiếu bản gốc `booking-window.md` với các quyết định trong `team-answers.md`.

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | đổi điều đã chốt | Sửa thành từ hôm nay đến hết ngày thứ 14; ngày thứ 14 được tính. |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | tự thêm | Bỏ hẳn màn quản trị vì nhóm đã chốt không làm tính năng này. |
| 3 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | bỏ ngỏ | Chốt bao gồm ngày thứ 14; ngày thứ 15 bị từ chối. |
| 4 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | tự thêm | Quyết định rõ: nếu chỉ đổi giờ và giữ nguyên ngày thì không kiểm lại giới hạn ngày; việc đổi giờ không làm thay đổi điều kiện ngày đặt. Ghi nhận đây là quyết định tự chốt vì câu trả lời chưa có trong buổi hỏi đáp. |
| 5 | "Giới hạn được kiểm ở màn Đặt phòng." | đổi điều đã chốt | Nêu rõ máy chủ phải từ chối ngày không hợp lệ; kiểm tra giao diện không thay thế kiểm tra máy chủ. |
| 6 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | bỏ ngỏ | Giữ nguyên lịch cũ, kể cả khi ngày đó vượt quá giới hạn mới. |
| 7 | "ngày quá xa hoặc ngày đã qua" và "báo lỗi phù hợp" | thiếu | Quy định hôm nay được đặt, ngày đã qua bị từ chối, và lỗi ngày quá xa nêu ngày cụ thể xa nhất còn đặt được. |
| 8 | Tiêu chí 1: "một ngày trong khoảng cho phép thì thành công" | thiếu | Thêm ca biên hôm nay và ngày thứ 14 để xác minh hai đầu hợp lệ. |
| 9 | Tiêu chí 2: "một ngày quá xa thì hệ thống xử lý hợp lý" | thiếu | Thêm ngày thứ 15 và ngày đã qua; xác nhận máy chủ từ chối, không tạo lịch mới, lỗi có ngày giới hạn cụ thể. |
| 10 | Không có tiêu chí cho lịch cũ hoặc yêu cầu trực tiếp đến máy chủ. | thiếu | Thêm ca kiểm lịch cũ vẫn nguyên và API vẫn từ chối ngày ngoài giới hạn. |

## Đối chiếu sau khi nhờ agent

Đã gửi yêu cầu rà soát độc lập ở hội thoại mới. Phản hồi chưa quay lại; vì vậy không ghi nhận phát hiện, điểm bỏ sót hay cảnh báo nhầm nào như thể đó là kết quả của agent.

Trong lúc tự kiểm tra lại tiêu chí, phát hiện thêm một thiếu sót: chỉ ghi "máy chủ từ chối" cho thao tác trên form chưa chứng minh request trực tiếp không thể bỏ qua kiểm tra giao diện. Bổ sung tiêu chí 7 để gọi thẳng `POST /api/bookings` với ngày `D + 15` và xác nhận không tạo lịch.

## Chỗ chưa có câu trả lời và quyết định

- Hỏi đáp không nói rõ có cần kiểm tra lại giới hạn ngày khi chỉ đổi giờ. Tự chốt không kiểm tra lại nếu ngày không đổi, vì quy tắc giới hạn áp dụng cho ngày đặt và thao tác đổi giờ không thay đổi ngày.
