# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Sản phẩm: **Keeply**, app AI nghe cuộc họp và viết biên bản. Gói miễn phí 3 cuộc họp mỗi tháng, gói trả tiền 99.000đ/tháng.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân tự bấm mua gói tháng 99.000đ trong app (qua kho ứng dụng hoặc thẻ), tự trả bằng tiền của mình; hôm nay không có hợp đồng doanh nghiệp hay đối tác chia doanh thu nào.
- Ai dùng: Chính người đã trả tiền: họ tự cài app, tự bật ghi âm khi họp và tự đọc biên bản. Người trả tiền và người dùng là một người.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm người dùng trực tiếp qua app của mình (thương hiệu Keeply, tài khoản, thông báo đẩy, email), có toàn bộ dữ liệu sử dụng và thanh toán của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân tự cài và tự trả gói 99.000đ/tháng, người mở app mỗi tuần cũng là người đó, và không có bên trung gian nào đứng giữa: chúng tôi chạm họ trực tiếp qua app, thông báo và email mang tên Keeply.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2C. Vai trò: người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Hệ thống hiện có: bảng sự kiện của app (đăng ký, ghi âm, biên bản tạo ra), cổng thanh toán của kho ứng dụng (mua, gia hạn, huỷ, hoàn tiền), log gọi mô hình theo `user_id` (Khối 1 đã có chi phí AI theo từng nhóm người dùng), trình quản lý quảng cáo.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt 7 ngày (tài khoản mới có biên bản thật đầu tiên) | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện mới log "biên bản được tạo", chưa log "biên bản được mở xem" và chưa tách biên bản mẫu / cuộc ghi thử dưới 10 phút. Cần gắn 1 sự kiện và 1 bộ lọc |
| Người trả tiền mới còn dùng ở tuần 2 | Chưa đo được, làm được trong 2 tuần | Cần nối `user_id` giữa cổng thanh toán (ngày trả tiền) và bảng sự kiện (ngày có biên bản). Hai bảng chưa nối |
| Giữ chân theo cohort (D7 / D30) của người dùng miễn phí | Đo được hôm nay | Bảng sự kiện của app, nhóm theo tuần đăng ký |
| Người dùng hoạt động theo nhịp tự nhiên (tuần có ≥ 1 cuộc họp được ghi) | Đo được hôm nay | Bảng sự kiện của app. Nhịp tự nhiên của biên bản họp là **tuần**, không phải ngày: DAU không dùng |
| Chuyển đổi miễn phí → trả tiền trong 35 ngày (D35) | Đo được hôm nay | Cổng thanh toán (lần mua đầu) ÷ bảng sự kiện (lượt đăng ký mới theo tuần) |
| Tỷ lệ gia hạn lần 1 (gói tháng) | Đo được hôm nay | Cổng thanh toán: lần gia hạn đầu tiên của mỗi người trả tiền mới |
| Tỷ lệ rời bỏ tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán: người đang trả tiền đầu tháng không gia hạn trong tháng |
| ARPPU (doanh thu mỗi người trả tiền) | Đo được hôm nay | Khối 1: 99.000đ/tháng; cổng thanh toán cho số thực sau khuyến mãi |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ. Hằng tuần: chi tiêu trình quản lý quảng cáo ÷ người trả tiền mới |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,9 tháng |
| LTV và LTV/CAC | Chưa biết cách đo | Chưa có đủ vòng đời người trả tiền. Công thức "lãi gộp ÷ churn" giả định churn đều mỗi tháng, nhưng gói tháng rơi mạnh nhất ở lần gia hạn đầu rồi mới chậm lại: dùng công thức đó sẽ thổi phồng LTV. Chưa biết cách đo đúng khi dữ liệu còn ngắn |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Log gọi mô hình theo `user_id` × đơn giá nhà cung cấp; Khối 1: 28.000đ/tháng |
| Tỷ lệ người trả tiền dùng nặng | Đo được hôm nay | Cùng log trên; Khối 1: 10% người trả tiền nặng nhất tốn 85.000đ/tháng mỗi người |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng |
| Lãi gộp sau chi phí AI | Đo được hôm nay | Doanh thu cổng thanh toán − hoá đơn nhà cung cấp mô hình |
| Tỷ lệ hoàn tiền kỳ đầu | Đo được hôm nay | Cổng thanh toán (báo cáo hoàn tiền) |
| Lan truyền (người cài mới đến từ biên bản được chia sẻ) | Chưa biết cách đo | Biên bản được gửi cho người dự họp, nhưng trên điện thoại không gắn được nguồn cài đặt một cách tin cậy; không tách được người cài từ biên bản với người cài từ quảng cáo |
| Chất lượng biên bản (biên bản đúng, không phải sửa) | Chưa biết cách đo | Chưa có định nghĩa "biên bản đúng". Người dùng sửa biên bản có thể vì AI sai hoặc vì họ muốn thêm ý; không đọc được một cách duy nhất |
