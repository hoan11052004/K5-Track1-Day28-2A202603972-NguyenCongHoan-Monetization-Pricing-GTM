# Nhật ký hỗ trợ AI

Bài dùng Codex để lập kế hoạch, tra trang giá, soạn nội dung, điền công thức và kiểm tra workbook. Các quyết định dưới đây mô tả cách xử lý gợi ý trong bản triển khai. Người nộp cần tự đối chiếu trước khi nộp.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Đọc README, SUBMISSION, CHECKPOINTS và lên kế hoạch | Codex đề xuất bài A và lấy 2.100 cuộc hoàn thành làm mẫu số. | Chấp nhận | Người dùng yêu cầu triển khai kế hoạch. Excel xác nhận 3.000 × 70% = 2.100 và ô kiểm mẫu số báo Đạt. |
| Implement the plan · xử lý trở ngại Python | Kế hoạch ban đầu dự kiến tự soát thủ công nếu PowerShell thiếu Python. | Từ chối | Khi triển khai đã chạy được Python portable và Excel. Có thể dùng bộ kiểm chính thức trên kết quả đã tính. |
| Implement the plan · định giá và kênh | Codex đề xuất giá thử 5.800 đồng mỗi cuộc tự giải quyết và kênh Sales-led. | Một phần | Workbook xác nhận biên 68,6% và ngân sách CAC gấp 4,01 lần chi phí chốt giả định. Giá khách chịu trả và CAC ngoài pilot vẫn cần đo. |
