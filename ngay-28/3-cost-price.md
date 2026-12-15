# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ/job | cost, B40 |
| Giá sàn (3 ×) | 5.462đ/job | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000đ/tháng = 6.000đ/job | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 6.000đ/hội thoại hoàn tất | price, B6 |
| Biên lãi gộp | 69,7% | price, B21 |
| Ngưỡng sống còn | 53,1% containment | price, B34 |
| Eval hiện tại | 70% (giả định Đề A; chưa xác nhận bằng eval trong repo này) | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ/job thử | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm giữ nhân viên để nhận 900 ca chuyển/tháng nên chi phí 5.400.000đ chuyển người nằm ở phía khách, không phải COGS của startup; 450.000đ QA nội bộ vẫn nằm trong chi phí của startup.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công là 9.000.000–12.600.000đ/tháng (50–70% của 18.000.000đ); theo giá trị lịch học thử là 32.400.000–81.000.000đ/tháng (10–25% của 324.000.000đ), cao hơn khoảng 2,6–9 lần so với trần nhân công. Chọn mức cao theo nhân công vì giám đốc có thể tự đối chiếu hai vị trí tư vấn và lịch trực; giá 12.600.000đ/tháng tương đương 6.000đ cho mỗi job hoàn tất.

## Ngưỡng sống còn

- Một câu: Với giá 6.000đ/job và biến thể A, containment tối thiểu là 53,1% để đạt biên 60%; mức 70% của Đề A cao hơn 16,9 điểm phần trăm, nhưng phải đo lại bằng eval pilot trước khi coi là bằng chứng.

## Giả định và cách tính

- Đề A: 3.000 hội thoại thử/tháng; 70% tự hoàn tất = 2.100 job tính tiền; tỷ giá 26.000đ/USD.
- Có cache: một lần ghi 4.000 token × 1,25 USD/triệu, 7 lần đọc cache × 4.000 × 0,10 USD/triệu, cộng 8 lượt × 1.000 token đầu vào mới × 1 USD/triệu và 8 × 250 token đầu ra × 5 USD/triệu = 0,0258 USD/job. Không cache = 0,0500 USD/job.
- Bốn lớp: API 2.012.400đ; retry 160.992đ (8% API); hạ tầng 1.200.000đ; QA 450.000đ; chuyển người 0đ cho startup theo biến thể A. Tổng 3.823.392đ/tháng. Không tính chi phí chuyển người ở COGS của startup không có nghĩa là phần việc này miễn phí: khách chịu khoản đó.
- Chia cho 2.100 job hoàn tất: 1.820,66đ/job (làm tròn 1.821đ). Nếu chia nhầm cho 3.000 job thử sẽ ra 1.274đ và đánh giá thấp chi phí mỗi job hoàn tất 30%.
- Giá trị 324.000.000đ/tháng là 180 lịch × 30% đăng ký × 6.000.000đ học phí; đây là doanh thu khóa học giả định, không quy kết toàn bộ cho AI.
