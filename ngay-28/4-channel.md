# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 18h–23h và cuối tuần; đúng lúc ngoài giờ làm việc của tư vấn viên. |
| Khách đang làm gì | Phụ huynh hỏi học phí/lịch khai giảng, muốn kiểm tra trình độ hoặc đặt lịch học thử trước khi quyết định. |
| Đang nhìn vào app, kênh nào | Đang chat trên Zalo OA hoặc fanpage của chính trung tâm. |

## Điểm nhúng

- Sản phẩm nằm ở: Một luồng tư vấn tích hợp ngay trên Zalo OA và fanpage, không phải website riêng; phụ huynh đã ở đó khi phát sinh nhu cầu.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.600.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 484,62 USD | channel, B14 |
| Ngân sách CAC | 105.319.296đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,21 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 56,7% | channel, B18 |

- Kết luận vùng chết: 484,62 USD/tháng nằm trong mốc kinh nghiệm 50–1.000 USD/tháng. Một hợp đồng đơn lẻ có thể quá nhỏ cho đội sales thuần túy nhưng không chứng minh rằng bán trực tiếp bất khả thi; cần dùng kênh đối tác có sẵn tệp và kiểm tra CAC thực tế.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Mỗi trung tâm tạo 12.600.000đ/tháng và ngân sách CAC 105.319.296đ/12 tháng, gấp 4,21 lần chi phí bán trực tiếp 25.000.000đ; 1.200 trung tâm trong tệp EduManager có thể đưa sản phẩm tới đúng lúc phụ huynh chat ngoài giờ mà không mở thêm kênh.
- Tên công ty đối tác: EduManager (tên giả theo Đề A; quan hệ đối tác chưa được xác nhận).
- Đối tác được gì ngoài hoa hồng: Có thể tăng giá trị gói quản lý trung tâm và giữ khách nhờ bổ sung tư vấn ngoài giờ; đây là giả thuyết cần kiểm chứng, không phải cam kết đã có.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất 30% doanh thu giới thiệu và khác biệt sản phẩm nếu tích hợp tạo thêm giá trị; hiện chưa có chi phí chuyển đổi hay độc quyền nên rủi ro đối tác rời bỏ vẫn cao.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 3 trung tâm; tối thiểu 300 hội thoại/điểm | Chu Mai Hong (phụ trách thử nghiệm) và quản lý tư vấn từng trung tâm | Cùng cấu hình FAQ đã duyệt; lấy log 900 hội thoại mục tiêu, containment, tỷ lệ handoff, lỗi nghiêm trọng, lịch học thử và phút QA; không dùng dữ liệu thật công khai. |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 10 trung tâm được EduManager giới thiệu; 8/10 hoàn thành pilot | Chu Mai Hong và một đầu mối đối tác EduManager (chưa xác nhận) | Đo lead→pilot, CAC thực trả, thời gian tích hợp, containment ≥70%, giá trị và biên sau chia ≥50%; báo cáo cohort hàng tuần. |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng nếu 8/10 pilot hoàn tất, containment ≥70%, biên sau chia ≥50%, không có lỗi nghiêm trọng chưa xử lý | Chu Mai Hong cùng giám đốc trung tâm và đầu mối đối tác | Chọn một phân khúc trung tâm đã chứng minh retention và CAC payback ≤6 tháng; nếu không đạt, dừng mở rộng và sửa luồng/giá trước. |

**Kiểm chứng đối tác trong 2 tuần đầu:** xin EduManager giới thiệu 3 trung tâm, xác nhận bằng văn bản mức chia 30% và chủ sở hữu tích hợp; nếu không có thư đồng ý hoặc lead đủ điều kiện, không coi Partner-led là kênh đã hoạt động và quay lại chốt kênh trước khi chạy quảng bá.
