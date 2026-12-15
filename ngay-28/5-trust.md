# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể. Bản pilot chỉ trả lời từ bảng học phí/lịch do trung tâm duyệt; câu ngoài nguồn, mâu thuẫn hoặc yêu cầu gặp người phải chuyển tư vấn viên. Lưu câu trả lời, nguồn và trạng thái handoff; dừng luồng khi phát hiện lỗi nghiêm trọng. Chưa có kết quả eval thực tế trong repo này nên không cam kết độ chính xác; trước khi thu phí phải chạy bộ câu hỏi chuẩn và công bố tỷ lệ theo từng nhóm câu hỏi.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu là tin nhắn phụ huynh, thông tin hỏi học và lịch học thử. Chưa chốt nhà cung cấp mô hình hay ký điều khoản xử lý dữ liệu, nên hiện chưa thể cam kết dữ liệu không được dùng để huấn luyện. Trước pilot cần chọn gói/API có điều khoản phù hợp, tắt việc dùng dữ liệu để cải thiện mô hình nếu nhà cung cấp hỗ trợ, ký DPA với trung tâm và chỉ gửi phần dữ liệu tối thiểu; nếu không xác minh được điều khoản thì không đưa dữ liệu cá nhân vào.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Chưa có dịch vụ triển khai hay SLA khôi phục trong repo này. Điều khoản pilot đề xuất: trung tâm giữ bản gốc nội dung FAQ và lịch; xuất được log hội thoại của mình ở CSV/JSON; khi kết thúc pilot cung cấp bản xuất và xóa bản sao của nhà cung cấp trong 30 ngày, xác nhận xóa bằng văn bản. Chỉ hứa điều này sau khi quy trình export/xóa được thử và hợp đồng nhà cung cấp cho phép.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Chu Mai Hong; chạy eval trên FAQ/lịch đã duyệt và tách lỗi theo nhóm câu hỏi trước 20/12/2026; 70% hiện chỉ là giả định Đề A. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Chu Mai Hong; viết ma trận lỗi, người chịu trách nhiệm và quyền tắt luồng trước 22/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Chu Mai Hong; thử handoff/kill switch và lưu bằng chứng dừng trước 23/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Mô hình tình huống trong 3-cost-price.xlsx: đủ API, retry, hạ tầng, QA, chia cho 2.100 job hoàn tất; chưa phải số đo từ khách thật. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Chu Mai Hong; dựng dashboard cho containment, handoff, lỗi nghiêm trọng, CAC và biên sau chia trước 27/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản nháp bên dưới báo hội thoại tự xử lý, ca cần nhân viên và chênh chi phí với ca tối; thay giả định bằng số pilot trước khi gửi khách. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Hội thoại tư vấn tự xử lý | 2.100 theo Đề A (giả định) | Thể hiện bao nhiêu cuộc tư vấn ngoài giờ không cần nhân viên tiếp tục. |
| Ca chuyển cho tư vấn viên | 900 theo Đề A (giả định) | Giúp xếp lịch người trực và kiểm tra xem AI có đẩy quá nhiều việc khó sang đội ngũ không. |
| Chi phí ca tối so với giá dịch vụ | 18.000.000đ hiện tại so với 12.600.000đ đề xuất; chênh 5.400.000đ/tháng trước khi xác nhận lịch nhân sự | Người giữ tiền thấy mức tiết kiệm tối đa có thể có; không gọi đây là tiền tiết kiệm thực hiện được nếu nhân sự chưa được giảm/điều chuyển. |
