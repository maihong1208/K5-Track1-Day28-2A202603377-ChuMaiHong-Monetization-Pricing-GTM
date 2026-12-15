# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Job là trạng thái hội thoại do hệ thống ghi (conversation ID, handoff, thời điểm trả lời cuối); đề A giả định 70% containment nhưng repo chưa có log/eval độc lập để xác nhận. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Theo đề A, 2.100/3.000 hội thoại tự xử lý và 900 ca chuyển tư vấn viên; đây là giả định tình huống, cần tái đo trong pilot. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trả lời hỗ trợ khách hàng, chuyển ca cần người | Một outcome được giải quyết; tối đa một outcome mỗi conversation | 0,99 USD/outcome; gói helpdesk tính thêm theo seat, Essential niêm yết từ 19 USD/seat/tháng khi trả năm | https://www.intercom.com/pricing | 15/12/2026 |
| Tidio Lyro | Trợ lý AI trả lời câu hỏi dịch vụ và chuyển cho nhân viên | Conversation AI + người dùng chung hạn mức; Starter niêm yết 50 conversations/tháng | 33 USD/tháng, thanh toán năm (xấp xỉ 0,66 USD/conversation ở đủ hạn mức); giá hiển thị trên trang tra cứu | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage — một hội thoại tư vấn được AI tự hoàn tất theo định nghĩa ở Trạm 1; hội thoại có handoff không tính phí.
2. Attribution và autonomy, bằng chứng: Cả hai ở mức trung bình trong tình huống này; log có thể phân biệt AI hoàn tất với handoff, còn 70% containment là số đề bài chứ chưa phải kết quả pilot của sản phẩm.
3. Lý do thị trường: Usage phù hợp vì khách mua theo lượng tư vấn thực nhận và có thể đối chiếu conversation ID; chưa tính tiền theo lượt đăng ký khóa vì chưa có bằng chứng attribution cho doanh thu tuyển sinh.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid.
