# Trạm 3 · Chi phí và giá

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ/hội thoại tự giải quyết | cost B40 |
| Giá sàn (3 ×) | 5.462 đ/hội thoại | price B23 |
| Giá trần (cách bạn chọn) | 6.000 đ/hội thoại | price B30 |
| Giá bán đề xuất | 5.800 đ/hội thoại | price B6 |
| Biên lãi gộp | 68,61% | price B21 |
| Ngưỡng sống còn | 54,934% | price B34 |
| Eval hiện tại | 70% theo tình huống của đề A | price B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost B20 |
| Cache tiết kiệm | 48,4% | cost B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost B38 |
| Chi phí mỗi job thử | 1.274 đ | cost B39 |

API tốn 2.012.400 đ cho cả 3.000 cuộc thử, retry 160.992 đ, hạ tầng 1.200.000 đ và QA 450.000 đ. Chi phí mỗi cuộc hoàn thành chia cho 2.100 cuộc. Dùng toàn bộ số cuộc thử làm mẫu số sẽ đánh giá thấp chi phí đơn vị 30%.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm nhận 900 ca bàn giao vì tư vấn viên của họ có quyền duyệt ngoại lệ, còn startup trả tiền đọc lại 5% số cuộc để kiểm tra chất lượng.

Nếu startup nhận luôn phần bàn giao thì riêng 900 ca × 6 phút × 60.000 đ/giờ sẽ thêm 5,4 triệu đồng/tháng. Hợp đồng pilot cần ghi rõ trách nhiệm này.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9–12,6 triệu đồng/tháng, còn theo giá trị là 32,4–81 triệu. Hai mức cao chênh 68,4 triệu. Giám đốc có thể kiểm tra bảng lương, trong khi giá trị 324 triệu suy từ học thử chưa chứng minh được phần doanh thu tăng thêm do AI.

Giá thử 5.800 đ nằm giữa sàn và trần. Hóa đơn mẫu là 12,18 triệu đồng cho toàn bộ tháng. Hai nhân sự vẫn nhận ca chuyển, nên 18 triệu đồng chỉ là mốc so ngân sách. Pilot cần đo giờ trực thực sự giảm được.

## Ngưỡng sống còn

- Một câu: Với biến thể A, giữ 3.000 cuộc thử/tháng và giá 5.800 đ, tỷ lệ tự giải quyết phải đạt khoảng 54,934% để giữ biên 60%, thấp hơn eval giả định 70% khoảng 15,07 điểm phần trăm.

Tại ngưỡng, 40% doanh thu vừa đủ bù 3.823.392 đ chi phí. Nếu pilot xuống dưới ngưỡng, rà các ca chuyển nhiều nhất và đo lại trước khi nhận thêm trung tâm.
