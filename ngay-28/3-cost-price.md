# Trạm 3 · Chi phí và giá (ô 2, phần số)

Các số dưới đây là mô hình cho một trung tâm mỗi tháng, dùng giả định tình huống A, không phải kết quả vận hành. Công thức và nguồn nằm trong [bảng tính](3-cost-price.xlsx).

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ/job | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ/job | price, B23 |
| Giá trần (cách bạn chọn) | 6.000 đ/job (12.600.000 đ/tháng) | price, B30, B29 |
| Giá bán đề xuất | 6.000 đ/job | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 53,1% | price, B34 |
| Eval hiện tại | 70,0% (giả định đề A, chưa có eval thật) | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ/job | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm giữ trách nhiệm xử lý 900 cuộc chuyển người theo đề, còn startup chịu chi phí QA nội bộ 450.000 đ/tháng; chi phí chuyển người minh họa 5.400.000 đ/tháng không thuộc chi phí startup trong biến thể này.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9–12,6 triệu đ/tháng, theo giá trị là 32,4–81 triệu đ/tháng, chênh 23,4–68,4 triệu giữa các đầu tương ứng. Chọn mức cao nhân công 12,6 triệu vì lương dễ kiểm hơn 180 lịch × 30% × 6 triệu; doanh thu khóa học không phải giá trị tăng thêm đã chứng minh. Giá bán 6.000 đ đúng sát trần nên không có dư địa nếu khách không giảm được chi phí trực thực tế.

## Ngưỡng sống còn

- Một câu: Ở 6.000 đ/job, containment tối thiểu 53,1% để đạt 60% biên gộp, so với mức 70,0% giả định trong đề cao hơn 16,9 điểm phần trăm; phải đo pilot trước khi coi là eval.

Phép giải với biến thể A: 3.823.392 / (3.000 × 6.000 × 40%) = 53,1%. Ngưỡng giữ nguyên số cuộc thử, giá và các chi phí, không tính thay đổi hành vi. Chi phí chưa bao gồm chi phí phát triển sản phẩm, bán hàng, quản lý chung và các khoản phát sinh ngoài giả định đề; cần bổ sung trước khi quyết định thương mại.
