# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **thử nghiệm nhỏ 3 tháng với 20 trung tâm ngoại ngữ, giá 3,9 triệu đồng/tháng gồm 600 bài (vượt thì 5.500 đồng/bài)**, vì NPV 24 tháng ở kịch bản cơ sở đạt 3,51 tỷ đồng nhưng kịch bản xấu hết tiền ở tháng 17.

- Khách thấy đáng tiền: giáo viên chấm tay tốn khoảng 20.000 đồng/bài, dùng ChấmNhanh chỉ trả khoảng 5.700–7.800 đồng/bài.
- Chưa làm lớn ngay vì hơn nửa doanh thu (55%) đến từ 25% khách là trung tâm lớn, mà chưa biết họ có ở lại không.
- Mở rộng khi sau 3 tháng doanh thu thực nhận từ 4,6 triệu/trung tâm/tháng và mất không quá 2 trung tâm.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng/bài | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% (tính trên phần doanh thu còn lại sau khi chia đối tác) | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 3.513 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −3.234 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 17 | Sheet 5, D47 |

Đọc nhanh: kể cả khi xấu, mỗi trung tâm vẫn có lãi gộp 2,2 triệu đồng/tháng. Công ty hết tiền vì ký được quá ít khách để gánh 160 triệu chi phí cố định mỗi tháng. Các số đầu vào lấy từ Đề bài 2.

## Slide 3 · Rủi ro

**Biến nguy hiểm nhất: doanh thu bình quân mỗi trung tâm.** Giảm 20% là NPV mất 2,91 tỷ. Dễ xảy ra vì các trung tâm lớn mang về 55% doanh thu; nếu họ bỏ đi, NPV từ 3,51 tỷ thành −58 triệu.

**Luật xử lý:**

- **NẾU** doanh thu thực nhận dưới 3,95 triệu/trung tâm/tháng
- **TRONG** 2 tháng liên tiếp, trên ít nhất 15 trung tâm
- **THÌ** dừng ký mới và thiết kế lại gói cho trung tâm lớn
- **KHÔNG THÌ** không hạ phí vượt xuống dưới 4.858 đồng/bài, không bán gói không giới hạn

**Theo dõi hằng tuần:** doanh thu thực nhận (dưới 4,6 triệu là đáng lo, dưới 3,95 triệu là nguy), số trung tâm ký mới (dưới 6 mỗi tháng là nguy), số bài chấm của từng trung tâm lớn.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
