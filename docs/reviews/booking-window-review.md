# Rà soát spec giới hạn đặt phòng

## Bảng chỗ hở tự rà soát trước khi nhờ agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | đổi điều đã chốt | Giới hạn là 14 ngày kể từ hôm nay và tính cả ngày thứ 14. |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | tự thêm | Bỏ màn quản trị; nhóm đã chốt không làm màn này. |
| 3 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | bỏ ngỏ | Tính cả ngày thứ 14. |
| 4 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | tự thêm | Giữ quyết định không kiểm lại giới hạn khi chỉ đổi giờ: ngày đặt không thay đổi, và lịch cũ vượt giới hạn vẫn được giữ nguyên. Ghi rõ đây là quyết định xử lý phần chưa được trả lời trong buổi hỏi đáp. |
| 5 | "Giới hạn được kiểm ở màn Đặt phòng." | đổi điều đã chốt | Máy chủ phải kiểm tra và từ chối ngày không hợp lệ; kiểm tra trên giao diện không thay thế kiểm tra máy chủ. |
| 6 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | bỏ ngỏ | Giữ nguyên lịch cũ, không tự hủy. |
| 7 | "ngày quá xa hoặc ngày đã qua" | thiếu | Nêu rõ hôm nay được đặt, ngày đã qua bị từ chối, và ngày xa nhất là hôm nay cộng 14 ngày (bao gồm ngày đó). |
| 8 | "báo lỗi phù hợp" | thiếu | Báo ngày xa nhất còn đặt được bằng ngày cụ thể. |
| 9 | Tiêu chí chỉ nói ngày trong hạn thành công và ngày quá xa được xử lý "hợp lý". | thiếu | Bổ sung kiểm thử hôm nay, ngày thứ 14, ngày thứ 15, ngày đã qua, kiểm tra ở API và kiểm tra lịch cũ không bị đổi. |

## Đối chiếu sau khi nhờ agent

Đã yêu cầu agent rà soát độc lập nhưng agent không chạy được (lỗi môi trường: `The requested model is not supported`). Vì không có phản hồi, không gán phát hiện hay thiếu sót nào cho agent.

Tự rà soát lại sau khi sửa spec:

- Bảng ban đầu đã bắt được mâu thuẫn 14 ngày / một tháng, màn quản trị tự thêm, ngày thứ 14 bỏ ngỏ, yêu cầu chỉ kiểm ở màn hình, và cách xử lý lịch cũ bỏ ngỏ.
- Không có điểm nào để xác nhận agent tìm thêm, bỏ sót hoặc báo nhầm.
- Bổ sung tiêu chí ngày quá khứ với thông báo cụ thể "ngày đặt đã qua" để kết quả nhìn thấy được.

## Quyết định tự chốt phần chưa được trả lời

- Chỉ đổi giờ thì không chạy lại kiểm tra giới hạn ngày. Lý do: thao tác không đổi ngày của lịch; quy tắc đã chốt giữ nguyên lịch cũ ngay cả khi ngày của lịch đó vượt quá 14 ngày.
