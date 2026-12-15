# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng AI trả lời câu hỏi tuyển sinh và đặt lịch học thử trên Zalo OA, fanpage. | Phần mềm | Giám đốc trung tâm hoặc người phụ trách vận hành | Phần mềm chatbot/CRM và chi phí thuê phần mềm |
| Câu B · nhận một phần việc đang có người làm | Dịch vụ tư vấn AI trực tin nhắn buổi tối, tự xử lý câu hỏi chuẩn và chuyển ca khó cho nhân viên trung tâm. | Nhân sự | Giám đốc trung tâm, cùng người quản lý tư vấn | Chi phí ca tối/cuối tuần của 2 tư vấn viên |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chọn túi nhân sự vì trung tâm đang chi 18.000.000đ/tháng cho hai tư vấn viên ca tối; giám đốc so được trực tiếp với khoản này. Giá đề xuất 12.600.000đ/tháng tạo khoảng đệm 5.400.000đ, nhưng chỉ khi lịch trực thực sự được giảm hoặc tái phân bổ.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tư vấn ngoài giờ về học phí, lịch khai giảng, trình độ và đặt lịch học thử. |
| 2. Hôm nay ai làm | Hai tư vấn viên thay ca tối/cuối tuần; ca khó vẫn cần nhân viên nhận. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Đề bài A: 2 × 9.000.000đ = 18.000.000đ/tháng; 45% của 3.000 hội thoại đến ngoài giờ. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm hoặc chủ trung tâm duyệt ngân sách nhân sự; quản lý tư vấn xác nhận lịch và phạm vi trực. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi lặp lại về học phí, lịch, trình độ | Sản phẩm nhận | Chỉ trả lời từ bảng thông tin đã duyệt; lưu vết nội dung và trạng thái hoàn tất. |
| Đặt lịch học thử theo khung giờ có sẵn | Sản phẩm nhận | Ghi nhận lịch; nhân viên xử lý đổi lịch hoặc ngoại lệ. |
| Ca khó, khiếu nại, câu hỏi ngoài nguồn hoặc phụ huynh yêu cầu gặp người | Vẫn để người | Chuyển tiếp; theo biến thể A, trung tâm chịu phần nhân sự nhận ca. |

## Định nghĩa một job

- Một job là: Một hội thoại tư vấn được AI trả lời bằng nội dung đã duyệt, không chuyển người, và không có câu hỏi tiếp theo cùng chủ đề trong 24 giờ sau câu trả lời cuối; một conversation ID chỉ tính một lần.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: trung tâm nhận một tư vấn ngoài giờ đã được xử lý mà không cần nhân viên tiếp tục cuộc hội thoại. |
| Đếm tự động được không? Đếm bằng gì? | Có thể đếm theo conversation ID, trạng thái handoff và bộ hẹn 24 giờ; cần xác nhận bằng log pilot trước khi tính tiền. |
| Viết thành câu chặt được không? | Có: chỉ tính một lần khi đạt đủ điều kiện hoàn tất ở trên; ca chuyển người và hội thoại chưa khép không bị tính phí. |
