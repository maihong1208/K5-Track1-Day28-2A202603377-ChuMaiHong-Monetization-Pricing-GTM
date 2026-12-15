# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| CFO stress test · chi phí/job và containment | AI ban đầu tính cache read 8 lần và cho 0,0262 USD/job; sau khi đối chiếu hướng dẫn Excel, công thức đúng là ghi một lần + đọc 7 lượt còn lại = 0,0258 USD/job. Tổng 3.823.392đ/tháng, 1.820,66đ/job hoàn tất; ngưỡng containment 53,1%. | Một phần | Chấp nhận mẫu số 2.100 job hoàn tất; bác phép tính cache ban đầu và sửa theo công thức. Workbook xác nhận API 2.012.400đ + retry 160.992đ + hạ tầng 1.200.000đ + QA 450.000đ. |
| Chọn value metric · phản biện attribution | AI đề xuất chỉ tính hội thoại được AI tự giải quyết, không tính ca handoff; không dùng lượt đăng ký khóa làm đơn vị tính tiền. | Chấp nhận | Phù hợp định nghĩa job và tránh nhận công cho đăng ký chưa chứng minh do chatbot tạo ra; cần log pilot để xác thực trạng thái hoàn tất. |
| Kênh và giả định eval | AI gợi ý coi Partner-led qua EduManager và containment 70% là kênh/kết quả đã đạt vì có trong bảng Đề A. | Từ chối | EduManager là tên giả, chưa có thoả thuận; 70% là giả định tình huống chứ không có eval trong repo. Ghi rõ đây là giả thuyết và đặt mốc xác minh 2 tuần/pilot. |
