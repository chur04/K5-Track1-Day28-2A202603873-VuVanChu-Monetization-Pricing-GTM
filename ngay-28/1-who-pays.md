# Trạm 1 · Ai trả tiền (ô 1)

Bài A là tình huống giả định của đề, không phải một trung tâm đã xác nhận mua.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Phần mềm chatbot hỗ trợ trung tâm tiếng Anh trả lời tin nhắn tuyển sinh. | Phần mềm | Giám đốc trung tâm | Chi phí phần mềm nhắn tin và chatbot hiện có |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn tuyển sinh buổi tối cho trung tâm tiếng Anh, tự trả lời câu hỏi thường gặp và chuyển ca khó cho tư vấn viên. | Vận hành tuyển sinh | Giám đốc trung tâm | Chi phí trực tối của hai tư vấn viên và cách phân ca hiện tại |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Ngân sách vận hành tuyển sinh có khoản trực tối cụ thể; giám đốc trung tâm duyệt và có thể so với 18 triệu đồng lương ca tối mỗi tháng. Khoản này là mức tham chiếu, chưa chứng minh có thể cắt đủ hai người.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời học phí, lịch khai giảng, kiểm tra trình độ và hỗ trợ đặt lịch học thử qua tin nhắn. |
| 2. Hôm nay ai làm | Tư vấn viên của trung tâm trực tối và cuối tuần; ca cần chuyên môn vẫn do họ xử lý. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề bài A: 2 tư vấn viên × 9.000.000 đ = 18.000.000 đ/tháng; chưa có số khách thực tế bị mất. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm duyệt ngân sách vận hành tuyển sinh. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí và lịch khai giảng | Sản phẩm nhận | Chỉ theo tài liệu do trung tâm phê duyệt, còn thiếu thì chuyển người. |
| Thu nhu cầu và đặt lịch học thử | Sản phẩm nhận | Xác nhận lịch từ nguồn được phép; chưa khẳng định đã tích hợp. |
| Yêu cầu gặp người, khiếu nại hoặc thông tin không chắc | Vẫn để người | Chuyển toàn bộ ngữ cảnh cho tư vấn viên trung tâm. |
| Tư vấn cá nhân, chốt đăng ký và cập nhật chính sách | Vẫn để người | Không hứa thay giáo viên đánh giá hay cam kết kết quả học. |

## Định nghĩa một job

- Một job là: một hội thoại tư vấn riêng có ít nhất một câu trả lời từ trợ lý, được giải quyết không chuyển người và không có yêu cầu hỗ trợ tiếp trong 24 giờ sau câu trả lời cuối; nếu mở lại trong hạn thì không tính, tối đa một job mỗi hội thoại.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: trung tâm bớt một cuộc tư vấn thông thường cần người trực, dù vẫn phải kiểm tra chất lượng câu trả lời. |
| Đếm tự động được không? Đếm bằng gì? | Đề xuất đếm ID hội thoại duy nhất, thời điểm trả lời cuối, trạng thái chuyển người và sự kiện mở lại trong log. |
| Viết thành câu chặt được không? | Có: một cuộc được xử lý không chuyển người và không yêu cầu thêm trong 24 giờ, tối đa một lần. |

Quy tắc 24 giờ là giả định vận hành cần thống nhất với khách và kiểm thử; 70% trong đề chưa chứng minh quy tắc này trên hệ thống thực.
