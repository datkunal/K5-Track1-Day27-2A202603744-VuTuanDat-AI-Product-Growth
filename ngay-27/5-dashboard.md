# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Người trả tiền mới còn dùng tuần 2 · hiện chưa có số (Khối 2 không tách người trả tiền) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L2 | Người trả tiền mới còn dùng tuần 2 | Chưa tính được: Khối 2 chỉ có giữ chân tuần của mọi người đăng ký (W2: 46% · 43% · 33%) | ≥ 61% / 53–61% / < 53% | NGÀNH: RevenueCat 2026 · 14/12/2026 | O3 · 2–3 tuần | XÁM |
| BÁO SỚM | L1 | Kích hoạt 7 ngày | Chưa có mốc; Khối 2 chỉ có 4.080 ÷ 12.000 = 34% ghi xong biên bản ngày đầu (khác định nghĩa) | chưa có mốc | TỰ ĐO tới 28/12/2026 | O2 · 1–5 tuần | XÁM |
| BÁO SỚM | L3 | Tỷ lệ người trả tiền dùng nặng (chi phí AI) | Chưa tính được: Khối 2 không có chi phí AI theo người | ≤ 10% / 10–11,5% / > 11,5% | TỰ TÍNH | O1 · 1–2 tuần | XÁM |
| VẬN HÀNH | O1 | Chi phí AI mỗi người trả tiền | Chưa tính được: Khối 2 không có chi phí AI tháng đầu | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 · 4–6 tuần | XÁM |
| VẬN HÀNH | O2 | Chuyển đổi miễn phí → trả tiền D35 | 610 ÷ 12.000 ≈ 5,1% (cửa sổ ≤ 30 ngày, nên là cận dưới của D35) | ≥ 2,4% / 1,4–2,4% / < 1,4% | NGÀNH: RevenueCat 2026 · 14/12/2026 | G2 · 4–8 tuần | XANH |
| VẬN HÀNH | O3 | Gia hạn lần 1 (gói tháng) | Chưa có: tháng đầu chưa có lần gia hạn nào chốt | ≥ 61% / 53–61% / < 53% | NGÀNH: RevenueCat 2026 · 14/12/2026 | G1 · 4–8 tuần | XÁM |
| KẾT QUẢ | G1 | Rời bỏ tháng sau lần gia hạn đầu | Chưa có: chưa ai qua lần gia hạn đầu | ≤ 3,6% / 3,6–5,6% / > 5,6% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | Chưa tính được: Khối 2 không có chi tiêu quảng cáo và chi phí AI tháng đầu | ≤ 6,0 / 6,0–7,0 / > 7,0 tháng | TỰ TÍNH | — | XÁM |

**Đọc thêm từ Khối 2, ngoài 8 đèn:** (1) Guardrail chi phí gói miễn phí **vượt**: 9.000 × 2.500đ = 22,5 triệu đồng/tháng ÷ 610 người trả tiền mới ≈ 36.885đ, gấp 6 lần trần 6.000đ. Nếu tính cả phần này, chi phí AI mỗi người trả tiền ≈ 64.885đ và hoàn vốn ≈ 420.000 ÷ 34.115 ≈ 12,3 tháng. (2) Đường giữ chân của Đợt 3 (sau chiến dịch quảng cáo lớn) không đi ngang: W4 20% so với 37% và 34% của Đợt 1, 2, và tới W6 vẫn đang rơi (13%).

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 < 53% TRONG 2 cohort tuần liên tiếp VÀ tổng ≥ 200 người trả tiền lần đầu THÌ dừng tăng quảng cáo, gọi 15 người trả tiền không dùng tuần 2, sửa bước kết nối lịch KHÔNG THÌ không tăng quảng cáo để bù, không giảm giá kỳ 2.
2. ⏹ NẾU L3 > 11,5% TRONG 2 tuần liên tiếp VÀ ≥ 500 người trả tiền THÌ dừng xử lý không giới hạn (trần 49.500đ/30 ngày), tách gói dùng nặng ≥ 155.000đ KHÔNG THÌ không tăng giá gói 99.000đ cho tất cả, không hạ mô hình của người dùng nhẹ.
3. ⏹ NẾU O2 < 1,4% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 2.000 tài khoản mới THÌ cắt nhóm quảng cáo có D35 < 1,4%, thử màn hình trả tiền sau biên bản thứ 3 KHÔNG THÌ không đổ thêm quảng cáo, không giảm giá tháng đầu.
4. NẾU O3 < 53% TRONG 2 cohort tuần liên tiếp VÀ tổng ≥ 200 người trả tiền lần đầu THÌ gọi 20 người không gia hạn, gửi email giá trị 3 ngày trước gia hạn, hỏi lý do huỷ KHÔNG THÌ không giảm giá kỳ 2 đại trà, không ép sang gói năm bằng giảm giá sâu.
5. ⏹ NẾU O1 > 29.000đ TRONG 2 tuần liên tiếp THÌ đóng băng tính năng AI mới, chuyển tóm tắt cuộc họp < 15 phút sang mô hình rẻ hơn KHÔNG THÌ không cắt gói miễn phí dưới 3 cuộc họp, không hạ mô hình nhận giọng nói cho mọi người.

- GUARDRAIL: Khi nới gói miễn phí để đẩy L1 hoặc O2, chi phí AI gói miễn phí ÷ người trả tiền mới trong tháng ≤ 6.000đ (tháng đầu: ≈ 36.885đ, đã vượt); khi đổi màn hình trả tiền để đẩy O2, O3 không dưới 53% và hoàn tiền kỳ đầu không quá 4,7%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 (L2), nhưng chưa đủ điều kiện theo Khối 2: Khối 2 không tách người trả tiền nên chưa có số L2, còn O2 là chỉ số duy nhất có số và đang XANH (5,1% > 2,4%), nên chưa luật nào được kích hoạt. Luật 1 là luật đầu tiên dự kiến chạy, khi L2 có số cho 2 cohort tuần (21/12/2026; khoảng 140 người trả tiền mỗi tuần nên 2 tuần là đủ 200), vì giữ chân tuần 2 của Đợt 3 đã rơi còn 33% (Đợt 1: 46%) đúng lúc quảng cáo được đẩy lên. Đây mới là dự đoán, chưa phải luật đã chạy.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Chênh lệch tỷ lệ gia hạn lần 1 giữa người trả tiền có dùng và không dùng ở tuần 2 (kiểm đèn bật trước có thật báo trước gia hạn không) | ≥ 15 điểm % trên ≥ 200 người trả tiền lần đầu (sai số chuẩn của hiệu ≈ 7,2 điểm %, nên 15 là khoảng 2 lần sai số) | File cohort nối cổng thanh toán với bảng sự kiện, xuất ngày 13/01/2027, kèm ghi chép 15 cuộc gọi của Luật 1 | FIX: đổi định nghĩa đèn bật trước thành "≥ 2 cuộc họp được ghi trong 14 ngày đầu" và đo lại ở cổng ngày 60 |
| Ngày 60 | O3 · Gia hạn lần 1 (gói tháng) | ≥ 53% trên ≥ 400 người trả tiền lần đầu | Báo cáo gia hạn của cổng thanh toán, xuất ngày 12/02/2027 | FIX (lần duy nhất cho O3): chạy đủ Luật 1 và Luật 4 thêm 30 ngày; trượt tiếp ở ngày 90 thì xét theo kill criteria |
| Ngày 90 | G2 · Thời gian hoàn vốn CAC | ≤ 6,0 tháng tính trên tháng thứ 3 | Bảng kinh tế đơn vị tháng 3: chi tiêu từ trình quản lý quảng cáo, hoá đơn nhà cung cấp mô hình, doanh thu cổng thanh toán | PIVOT: chuyển bán chính sang gói năm và gói dùng nặng ≥ 155.000đ, cắt quảng cáo xuống mức CAC ≤ 420.000đ |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 gia hạn lần 1 (O3) vẫn dưới 42% (mức thấp nhất trong các nhóm ngành của RevenueCat 2026) trên ≥ 400 người trả tiền lần đầu, dù đã dùng lượt FIX ở cổng ngày 60, thì dừng hẳn quảng cáo trả tiền và ngừng bán gói tháng 99.000đ cho khách mới.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Người trả tiền mới còn dùng tuần 2 | Nối `user_id` giữa cổng thanh toán và bảng sự kiện; tính ngược được cho các đợt trả tiền của tháng đầu | 21/12/2026 |
| L1 · Kích hoạt 7 ngày | Gắn sự kiện "biên bản được mở xem", lọc cuộc ghi dưới 10 phút và biên bản mẫu; đo 2 cohort tuần để lấy mốc | 28/12/2026 |
| L3 · Tỷ lệ người trả tiền dùng nặng (chi phí AI) | Xuất log gọi mô hình theo `user_id` cho tuần 14–20/12 | 21/12/2026 |
| O1 · Chi phí AI mỗi người trả tiền | Cùng log trên, chia cho số người trả tiền đang hoạt động | 21/12/2026 |
| O3 · Gia hạn lần 1 (gói tháng) | Chờ 2 cohort tuần trả tiền đầu tiên qua ngày 30 và hết thời gian ân hạn lỗi thẻ | 04/01/2027 |
| G1 · Rời bỏ tháng sau lần gia hạn đầu | Chờ người trả tiền qua lần gia hạn đầu rồi thêm một tháng | 14/02/2027 |
| G2 · Thời gian hoàn vốn CAC | Chi tiêu quảng cáo tháng đầu từ trình quản lý quảng cáo, cộng O1 | 21/12/2026 |
