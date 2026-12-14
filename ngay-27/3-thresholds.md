# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Chưa có dữ liệu cohort kích hoạt 7 ngày của Keeply, nên phải đo hai chu kỳ mới có ngưỡng lịch sử đáng tin cậy |
| L2 | Giữ chân D7 | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Chưa có dữ liệu retention cohort D7, vì vậy không coi ngưỡng tham chiếu cũ là mức hiện tại của Keeply |
| L3 | Chi phí AI trung bình mỗi người trả tiền | <= 28.000đ/tháng | 28.001–29.000đ/tháng | > 29.000đ/tháng | TỰ TÍNH: xem phép tính L3 | Chi phí AI vượt mức suy ra từ mục tiêu hoàn vốn 6 tháng sẽ kéo thời gian hoàn vốn CAC quá 6 tháng |
| O1 | Số cuộc họp thật mỗi người trả tiền mỗi tuần | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Tần suất sử dụng thật chưa được đo nên cần hai chu kỳ dữ liệu hoạt động trước khi cam kết mức xanh/vàng/đỏ |
| O2 | Tỷ lệ chuyển đổi miễn phí sang trả phí | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Chưa có base conversion theo cohort đủ hai chu kỳ, do đó chưa đặt mức màu mang tính quyết định |
| O3 | Tỷ lệ người trả tiền dùng nhóm nặng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Giới hạn 10% là cấu trúc nhóm nặng trong Khối 1, còn tỉ lệ người đang rơi vào nhóm nặng phải được đo từ chi phí theo tài khoản |
| G1 | Giữ chân D30 | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Keeply chưa có đủ lịch sử 30 ngày theo cohort để xác nhận mức giữ chân bền |
| G2 | Hệ số LTV/CAC | >= 3 | 2–2.99 | < 2 | TỰ TÍNH: xem phép tính G2 | Mức xanh là mục tiêu công ty; mức đỏ dưới 2 tương ứng lãi gộp cộng dồn chưa hoàn vốn CAC trong khoảng 12 tháng |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L3

- Giá gói tháng = 99.000đ.
- Lãi gộp đơn vị tối thiểu để hoàn vốn CAC trong 6 tháng = 420.000đ ÷ 6 tháng = 70.000đ/tháng.
- Phép tính số liệu: 420000 ÷ 6 = 70000đ/tháng.
- Chi phí AI tối đa theo mục tiêu = 99.000đ − 70.000đ = 29.000đ/tháng.
- Phép tính số liệu: 99000 − 70000 = 29000đ/tháng.
- Vì ngưỡng đề đã ghi chi phí AI trung bình hiện tại là 28.000đ/tháng, xanh đặt tại <= 28.000đ và vàng chỉ phần 28.001–29.000đ.
- Đỏ đặt tại > 29.000đ/tháng vì 420.000đ ÷ (99.000đ − chi phí AI) > 6 tháng.

### G2

- Lãi gộp sau chi phí AI mỗi tháng = 99.000đ − 28.000đ = 71.000đ.
- Gọi r là tỷ lệ rời bỏ tháng; LTV ước tính = 71.000đ ÷ r.
- Điều kiện mục tiêu: (71.000đ ÷ r) ÷ 420.000đ >= 3.
- Phép tính số liệu: r = 71000 ÷ (420000 × 3) ≈ 0.05635.
- Suy ra r <= 71.000đ ÷ (420.000đ × 3) ≈ 0,05635, tức khách phải duy trì ít nhất 1 − 0,05635 ≈ 94,365%/tháng.
- Mục tiêu công ty đã chốt rõ LTV/CAC >= 3, nên xanh đặt tại >= 3.
- Đỏ dưới 2 nghĩa LTV < 840.000đ; với lãi gộp 71.000đ/tháng, thời gian thu hồi tối thiểu là 840.000đ ÷ 71.000đ ≈ 11,83 tháng.
- Vùng vàng là 2–2.99: thấp hơn mục tiêu 3 nhưng chưa xuống dưới ngưỡng rủi ro < 2 trong khoảng 12 tháng.
