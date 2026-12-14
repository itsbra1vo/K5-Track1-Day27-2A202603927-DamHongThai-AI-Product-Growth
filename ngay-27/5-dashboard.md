# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt tuần đầu · hiện 34% · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu | 34% · 4.080 ÷ 12.000 · số tháng đầu | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | G1 · trễ 3–4 tuần | XÁM |
| BÁO SỚM | L2 | Giữ chân D7 | 58% · Đợt 1; 55% · Đợt 2; 49% · Đợt 3 tại W1 | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | G1 · trễ 2–3 tuần | XÁM |
| BÁO SỚM | L3 | Chi phí AI trung bình mỗi người trả tiền | 28.000đ/tháng/người · Khối 1 | <=28.000đ · 28.001–29.000đ · >29.000đ | TỰ TÍNH | G2 · trễ 1 tháng | XANH |
| VẬN HÀNH | O1 | Số cuộc họp thật mỗi người trả tiền mỗi tuần | Chưa có số trong Khối 2 | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | G1 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ chuyển đổi miễn phí sang trả phí | 5,1% · Khối 2 | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | G2 · trễ 1–2 tháng | XÁM |
| VẬN HÀNH | O3 | Tỷ lệ người trả tiền dùng nhóm nặng | Chưa có số trong Khối 2 | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | G2 · trễ 0–1 tháng | XÁM |
| KẾT QUẢ | G1 | Giữ chân D30 | Chưa tính được chính xác D30 từ số W0–W7 | chưa có mốc · chưa có mốc · chưa có mốc | TỰ ĐO | — | XÁM |
| KẾT QUẢ | G2 | Hệ số LTV/CAC | Chưa đủ cohort 3 tháng trong Khối 2 | >=3 · 2–2.99 · <2 | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. NẾU L1 ở VÀNG 50–<60% hoặc ĐỎ <50% TRONG hai đợt liên tiếp, mỗi đợt ít nhất 100 tài khoản mới, VÀ ít nhất 60 tài khoản/đợt đủ 7 ngày, THÌ VÀNG chốt cuộc họp 45 phút, sửa 1 điểm tắc và A/B 50% lưu lượng trong 7 ngày; ĐỎ đóng băng ngân sách mở rộng 7 ngày và gọi tối đa 20 tài khoản trong 48 giờ, KHÔNG THÌ không tăng ngân sách, không đổ traffic vào luồng chưa sửa và không kết luận kích hoạt chỉ từ một đợt.
2. NẾU L2 ở VÀNG 25–<35% hoặc ĐỎ <25% TRONG hai cohort liên tiếp, mỗi cohort ít nhất 100 tài khoản đã kích hoạt, THÌ VÀNG giới hạn thử nghiệm giữ chân ở 20% và gửi tối đa 2 thông báo/tuần; ĐỎ dừng chiến dịch giữ chân hiện tại và hoãn mua traffic mới 7 ngày, KHÔNG THÌ không mua traffic bù giữ chân, không spam thông báo và không gộp cohort chưa kích hoạt. ⏹
3. NẾU L3 ở VÀNG 28.001–29.000đ/tháng hoặc ĐỎ >29.000đ/tháng TRONG 1 tháng đóng sổ, VÀ ít nhất 50 tài khoản trả phí hoạt động, THÌ VÀNG chuyển tác vụ sang model rẻ hơn và giới hạn 5 phút xử lý cho nhóm không nặng; ĐỎ dừng rollout tính năng tốn model và giới hạn 3 lượt/người/ngày trong 7 ngày, KHÔNG THÌ không giảm giá che lỗ, không chuyển chi phí cho người dùng ngoài đồng ý và không báo xanh trên 29.000đ. ⏹
4. NẾU O3 ở VÀNG 10–19% hoặc ĐỎ >=20% TRONG 1 tháng đóng sổ, VÀ ít nhất 50 tài khoản trả phí hoạt động, THÌ VÀNG tách gói 50/200 phút và liên hệ 100% tài khoản nặng trong 5 ngày; ĐỎ giới hạn nhóm nặng 200 lượt/tháng trong 7 ngày, KHÔNG THÌ không tăng quota vô hạn, không bồi hoàn đại trà và không ký hợp đồng số lượng lớn trước khi có quota.
5. NẾU G2 ở VÀNG 2–<3 hoặc ĐỎ <2 TRONG cohort trả phí đủ dữ liệu 3 tháng và ít nhất 100 người, THÌ VÀNG cắt 30% ngân sách kênh yếu trong 7 ngày và chuyển sang referral/giữ chân; ĐỎ dừng mở rộng traffic 14 ngày và gọi 7 khách rời/nặng để xác định FIX, KHÔNG THÌ không tăng CAC, không giảm giá ép chuyển đổi, không bù doanh thu bằng hoàn tiền và không báo tăng trưởng không có LTV/CAC xanh. ⏹

- GUARDRAIL: Khi đẩy L1 hoặc L2 tăng, L3 không được vượt 29.000đ/tháng và tỷ lệ hoàn tiền không được tăng quá 5% so với tháng trước; nếu một guardrail vi phạm, dừng thay đổi kích hoạt/giữ chân trong 48 giờ và không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì Khối 2 ghi L1 = 34% (4.080 ÷ 12.000) và Luật 1 đặt mức Đỏ dưới 50%; điều kiện hai đợt liên tiếp và ít nhất 60 tài khoản/đợt đủ 7 ngày vẫn chưa được xác nhận.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt tuần đầu | >=50% của cohort mới sau 7 ngày, mỗi cohort >=100 tài khoản | Báo cáo cohort activation + log sự kiện hội họp tại `ngay-30/activation-cohort.csv` | FIX luồng onboarding bằng 1 thay đổi đã chọn; không thực hiện FIX lần hai cho cùng lỗi |
| Ngày 60 | L2 · Giữ chân D7 | >=35% trong ít nhất hai cohort liên tiếp; mỗi cohort >=100 tài khoản đã kích hoạt | Báo cáo `ngay-60/d7-retention.csv` + truy vấn truy cập theo cohort | PIVOT sang cơ chế giữ chân mới sau 7 ngày thí nghiệm; dừng thông báo hiện hành |
| Ngày 90 | G2 · Hệ số LTV/CAC | >=3 sau chi phí AI và CAC quảng cáo theo công thức đã commit | Báo cáo P&L cohort 3 tháng tại `ngay-90/ltv-cac.pdf` | PIVOT kênh phân phối khi G2 còn 2–<3; KILL mở rộng traffic và ra quyết định tiếp tục/dừng nếu G2 <2 |

- KILL CRITERIA: Dừng mở rộng Keeply nếu tại ngày 14/03/2027 G2 <2 theo cohort trả phí đủ 100 người hoặc L3 >29.000đ/người/tháng trong 2 tháng liên tiếp trên ít nhất 50 tài khoản.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt tuần đầu; L2 · Giữ chân D7 | Gắn sự kiện kích hoạt/phiên quay lại, phân ra cohort đăng ký và giữ lịch sử 7/30 ngày | 11/01/2027 |
| O1 · Số cuộc họp thật mỗi người trả tiền mỗi tuần | Báo cáo sản phẩm đếm cuộc họp có biên bản theo tài khoản hoạt động | 11/01/2027 |
| O2 · Tỷ lệ chuyển đổi miễn phí sang trả phí | Truy vấn thanh toán và tài khoản miễn phí đủ điều kiện trong cùng 30 ngày | 11/01/2027 |
| O3 · Tỷ lệ người trả tiền dùng nhóm nặng | Ghi chi phí AI theo tài khoản và cohort đóng sổ theo tháng | 11/01/2027 |
| G1 · Giữ chân D30 | Giữ cohort kích hoạt đủ 30 ngày và truy vấn phiên xử lý họp ngày 30 | 11/01/2027 |
| G2 · Hệ số LTV/CAC | Cần doanh thu ròng, chi phí AI và CAC của cohort 3 tháng | 14/03/2027 |
