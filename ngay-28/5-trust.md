# Trạm 5 · Vì sao họ tin (ô 4)

Các câu sau là đề xuất cần triển khai và xác minh trong hợp đồng, không phải cam kết về hệ thống đã tồn tại.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

AI có thể trả lời sai. Đề xuất chỉ dùng bảng học phí và lịch đã được trung tâm duyệt; nếu thiếu căn cứ hoặc phụ huynh yêu cầu, chuyển cuộc hội thoại cho nhân viên. Mỗi tuần kiểm tra mẫu và ghi lỗi; khi có thông tin học phí sai nghiêm trọng thì dừng tự động, thông báo trung tâm và sửa nội dung. Con số 70% của đề chỉ là giả định, chưa phải báo cáo eval.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Chưa có hợp đồng nhà cung cấp hay cấu hình được xác minh nên chưa thể cam kết tin nhắn và thông tin phụ huynh không dùng để huấn luyện. Trước pilot phải chọn nhà cung cấp, kiểm tra điều khoản và cấu hình không huấn luyện nếu có, thống nhất phạm vi lưu, quyền truy cập, thời hạn xóa và văn bản xử lý dữ liệu; chỉ dùng dữ liệu giả khi chưa được phép.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Chưa có hạ tầng và quy trình thoát dịch vụ đã kiểm thử. Đề xuất ghi vị trí lưu và bên lưu trong hợp đồng, cho trung tâm xuất tin nhắn và lịch hẹn dưới dạng CSV/JSON trong thời hạn được thỏa thuận, kiểm thử phục hồi và sau đó xóa dữ liệu theo thời hạn đã ký. Không hứa có bản xuất hay thời hạn cụ thể trước khi kiểm chứng.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Người phụ trách chất lượng lập bộ mẫu và đo containment trước 22/12/2026. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Người sáng lập lập bảng trách nhiệm và quyền dừng trước 23/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Người phụ trách vận hành viết quy trình dừng, báo lỗi, khôi phục trước 24/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Bảng tính Trạm 3 có 4 lớp chi phí, giá và ngưỡng theo giả định đề A; chưa chứng minh runway. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Người phụ trách vận hành lập dashboard containment, mở lại và khiếu nại trước 25/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | Người phụ trách khách hàng dựng báo cáo mẫu từ dữ liệu pilot trước 29/12/2026. |

## Báo cáo tháng gửi người giữ tiền

Các số sau chỉ là ví dụ theo tình huống A, không phải kết quả của khách thực tế.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Hội thoại tự xử lý | 2.100 cuộc | Khối lượng công việc có thể giảm cho nhân viên, cần đối chiếu mẫu. |
| Cuộc chuyển tư vấn viên | 900 cuộc | Quy mô công việc trung tâm vẫn phải bố trí người xử lý. |
| Lịch học thử qua trợ lý | 180 lịch | Theo dõi lượng lịch để đối chiếu với lịch thành công, không khẳng định tăng thêm nhờ AI. |
| Phí dự kiến | 12.600.000 đ | Đối chiếu hóa đơn với khối lượng được tính và chi phí ca trực. |
