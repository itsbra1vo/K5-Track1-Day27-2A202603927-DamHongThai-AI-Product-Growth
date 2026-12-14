# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · `L1 · Kích hoạt tuần đầu`
- NẾU: `L1 · Tỷ lệ kích hoạt tuần đầu` ở mức VÀNG từ 50% đến dưới 60% hoặc ĐỎ dưới 50%
- TRONG: hai đợt đăng ký liên tiếp, mỗi đợt có ít nhất 100 tài khoản mới
- VÀ: ít nhất 60 tài khoản mỗi đợt đã đủ 7 ngày kể từ đăng ký
- THÌ: VÀNG — chốt 1 cuộc họp 45 phút với Growth/PM trong tuần, sửa 1 điểm tắc trên luồng tạo biên bản đầu tiên và chạy A/B với 50% lưu lượng mới trong 7 ngày; ĐỎ — đóng băng 100% ngân sách mở rộng kênh 7 ngày và gọi tối đa 20 tài khoản mới để phỏng vấn trong 48 giờ
- KHÔNG THÌ: không tăng ngân sách quảng cáo, không đổ traffic vào luồng kích hoạt chưa sửa, và không tuyên bố kích hoạt tốt dựa trên một đợt duy nhất

## Luật 2 · `L2 · Giữ chân D7` ⏹
- NẾU: `L2 · Giữ chân D7` ở mức VÀNG từ 25% đến dưới 35% hoặc ĐỎ dưới 25%
- TRONG: hai cohort liên tiếp, đo tuần thứ 7 của mỗi cohort
- VÀ: mỗi cohort có ít nhất 100 tài khoản đã kích hoạt
- THÌ: VÀNG — giới hạn thử nghiệm giữ chân trong 20% người dùng đã kích hoạt và gửi 1 thông báo nhắc tối đa 2 lần/tuần; ĐỎ — dừng chiến dịch giữ chân hiện tại và hoãn toàn bộ chiến dịch mua traffic mới 7 ngày, chuyển 100% ngân sách giữ chân sang gọi/gửi hướng dẫn cho cohort đang rơi
- KHÔNG THÌ: không mua thêm traffic để bù tỷ lệ giữ chân thấp, không mở rộng thông báo spam, và không gộp cohort chưa kích hoạt vào cohort đang giữ chân

## Luật 3 · `L3 · Chi phí AI trung bình mỗi người trả tiền` ⏹
- NẾU: `L3` ở mức VÀNG từ 28.001đ đến 29.000đ/tháng hoặc ĐỎ trên 29.000đ/tháng
- TRONG: 1 tháng đóng sổ
- VÀ: tính trên ít nhất 50 tài khoản trả tiền hoạt động trong tháng
- THÌ: VÀNG — chuyển 100% tác vụ không bắt buộc sang mô hình rẻ hơn, tắt nhận diện cảnh báo không cần và giới hạn 5 phút xử lý AI cho nhóm không nặng; ĐỎ — dừng rollout tính năng mới có chi phí model cao trước giờ đóng ca và giới hạn quota 3 lượt xử lý AI/người/ngày trong 7 ngày hoặc cho tới khi chi phí lại ≤29.000đ/người/tháng
- KHÔNG THÌ: không giảm giá để che lỗ, không chuyển chi phí sang người dùng tự động ngoài đồng ý, và không khai báo đèn xanh khi chi phí AI vượt 29.000đ

## Luật 4 · `O3 · Tỷ lệ người trả tiền dùng nhóm nặng`
- NẾU: `O3` ở mức VÀNG khi 10–19% người trả tiền có chi phí AI từ 85.000đ/tháng trở lên hoặc ĐỎ khi ít nhất 20% đạt ngưỡng này
- TRONG: 1 tháng đóng sổ
- VÀ: mẫu có ít nhất 50 tài khoản trả tiền hoạt động
- THÌ: VÀNG — tách gói hai mức 50 phút xử lý/tháng và 200 phút xử lý/tháng, liên hệ 100% tài khoản nặng trong 5 ngày làm việc; ĐỎ — giới hạn quota nhóm nặng 200 lượt xử lý AI/tháng trong 7 ngày và chuyển tài khoản vượt quota sang hàng đợi xử lý ưu tiên thấp
- KHÔNG THÌ: không tăng quota vô hạn, không bồi hoàn tín dụng đại trà mà không gắn gói, và không ký hợp đồng dùng số lượng lớn trước khi có thiết kế cấp quota

## Luật 5 · `G2 · Hệ số LTV/CAC` ⏹
- NẾU: `G2` ở mức VÀNG từ 2 đến dưới 3 hoặc ĐỎ dưới 2
- TRONG: một cohort người trả tiền đủ dữ liệu 3 tháng và ít nhất 100 người
- VÀ: số LTV/CAC không thay đổi sau khi trừ chi phí AI và CAC quảng cáo như công thức đã commit
- THÌ: VÀNG — cắt 30% ngân sách kênh thuần người mới có LTV/CAC thấp nhất trong 7 ngày và chuyển 30% ngân sách sang kênh giữ chân/referral có cohort ≥3; ĐỎ — dừng toàn bộ mở rộng kênh mua traffic 14 ngày và đặt 7 cuộc gọi học khách với cohort rời/nhóm nặng để xác định FIX trước cổng 30 ngày
- KHÔNG THÌ: không tăng CAC, không giảm giá cố định để ép chuyển đổi, không bù doanh thu ghi nhận từ tài khoản hoàn tiền và không khai báo tăng trưởng khi không có LTV/CAC ở mức xanh

## Guardrail

- Khi đẩy `L1 · Kích hoạt` hoặc `L2 · Giữ chân D7` tăng, `L3 · Chi phí AI trung bình/người trả tiền` không được vượt 29.000đ/tháng và tỷ lệ hoàn tiền không được tăng trên 5% so với mức tháng trước; nếu một guardrail bị vi phạm, thay đổi kích hoạt/giữ chân đó không tính là thắng và dừng thử nghiệm trong 48 giờ.
