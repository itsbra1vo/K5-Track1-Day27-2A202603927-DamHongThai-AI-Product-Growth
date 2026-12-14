# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự cài app và tự thanh toán gói tháng 99.000đ bằng tài khoản của chính mình.
- Ai dùng: Chính cá nhân đã trả tiền hoặc người dùng miễn phí mở app để ghi và xem biên bản họp.
- Chạm người dùng cuối: Không có bên trung gian. Keeply chạm trực tiếp người dùng qua app; người dùng nhận biên bản, thông báo và kênh hỗ trợ trực tiếp từ Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì cá nhân tự trả phí 99.000đ/tháng, chính cá nhân đó là người dùng hằng tuần, và không có doanh nghiệp hay nền tảng trung gian nên Keeply chạm trực tiếp họ qua app.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Số người đăng ký mới | Đo được hôm nay | Số nằm trong bảng đăng ký tài khoản của app hoặc bể dữ liệu phân tích sự kiện |
| Tỷ lệ kích hoạt tuần đầu | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện tài khoản mới hoàn tất ít nhất một cuộc họp, rồi truy vấn trong 7 ngày đầu |
| D7 retention | Chưa đo được, làm được trong 2 tuần | Cần định nghĩa người dùng quay lại và xuất kết quả từ bảng sự kiện theo cohort theo ngày |
| D30 retention | Chưa đo được, làm được trong 2 tuần | Cần giữ lịch sử 30 ngày của cohort và truy vấn người dùng có ít nhất một phiên xử lý họp |
| Tỷ lệ chuyển đổi miễn phí sang trả phí | Đo được hôm nay | Số nằm ở cổng thanh toán và dữ liệu tài khoản trước/sau khi nâng gói |
| CAC | Đo được hôm nay | Khối 1: CAC quảng cáo 420.000đ cho mỗi người trả tiền |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần doanh thu ròng của cohort, trừ chi phí AI, cộng chia cho CAC đã có trong Khối 1 |
| CAC payback period | Chưa đo được, làm được trong 2 tuần | Cần ước tính lãi gộp theo tháng trên mỗi người trả tiền và nguồn lãi gộp tương ứng |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/người trả tiền/tháng |
| Chi phí AI của nhóm dùng nặng | Đo được hôm nay | Khối 1: 85.000đ/tháng cho mỗi người trong 10% người trả tiền dùng nặng nhất |
