# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

**Số dùng (Khối 1, bài A · Keeply):** giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · 10% người trả tiền nặng nhất tốn 85.000đ/tháng mỗi người · chi phí AI mỗi người dùng miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

**Benchmark NGÀNH:** RevenueCat, *State of Subscription Apps 2026* (revenuecat.com/state-of-subscription-apps), kiểm tra ngày 14/12/2026. Số dùng: chuyển đổi tải về → trả tiền D35 trung vị app AI 2,4%, app freemium 2,1%, khu vực Ấn Độ/Đông Nam Á 1,4%; tỷ lệ gia hạn lần 1 gói tháng trung vị 53–61% tuỳ nhóm ngành (thấp nhất 42%); app AI rời bỏ nhanh hơn app thường khoảng 30%. Đây là trung vị của thị trường, nên chỉ dùng làm mức sàn, không làm đích.

**Nguyên tắc chung:** đèn báo sớm và vận hành (L, O) đỏ **ngay ở biên mục tiêu của công ty**, để còn 4–8 tuần phản ứng trước khi kết quả xấu đi. Đèn kết quả (G) chỉ đỏ khi đã trượt rõ khỏi mục tiêu, vì nó đo theo tháng và tới chậm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có benchmark công khai cho "biên bản thật đầu tiên được mở trong 7 ngày", và không suy ra được từ Khối 1 vì chưa biết tỷ lệ trả tiền của người đã kích hoạt; bịa một con số thì đèn này vô nghĩa. |
| L2 | Người trả tiền mới còn dùng tuần 2 | ≥ 61% | 53–61% | < 53% | NGÀNH: RevenueCat State of Subscription Apps 2026, gia hạn lần 1 gói tháng · kiểm tra 14/12/2026 | Người không dùng ở tuần 2 gần như không gia hạn ở ngày 30, nên L2 là trần của O3; L2 dưới 53% (đáy dải trung vị gia hạn lần 1) báo trước 2–3 tuần rằng O3 chắc chắn đỏ. |
| L3 | Tỷ lệ người trả tiền dùng nặng (chi phí AI) | ≤ 10% | 10–11,5% | > 11,5% | TỰ TÍNH: xem phép tính L3 | Vượt 11,5% người dùng nặng là chi phí AI trung bình vượt 29.000đ, mức làm vỡ mục tiêu hoàn vốn 6 tháng; đèn này đổi màu trước O1 vì nhóm nặng tăng trước khi trung bình kịp tăng. |
| O1 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ/tháng | 28.001–29.000đ/tháng | > 29.000đ/tháng | TỰ TÍNH: xem phép tính O1 | 29.000đ là trần để hoàn vốn CAC ≤ 6 tháng và hiện chỉ còn 1.000đ đệm, nên bất kỳ mức tăng nào trên mức Khối 1 đều đáng vàng. |
| O2 | Chuyển đổi miễn phí → trả tiền D35 | ≥ 2,4% | 1,4–2,4% | < 1,4% | NGÀNH: RevenueCat State of Subscription Apps 2026, D35 download-to-paid · kiểm tra 14/12/2026 | Dưới 1,4% là dưới cả trung vị của khu vực Ấn Độ/Đông Nam Á nơi Keeply bán; từ 2,4% trở lên mới bằng trung vị app AI toàn cầu, mức cần để CAC 420.000đ không bị đẩy lên. |
| O3 | Gia hạn lần 1 (gói tháng) | ≥ 61% | 53–61% | < 53% | NGÀNH: RevenueCat State of Subscription Apps 2026, gia hạn lần 1 gói tháng · kiểm tra 14/12/2026 | Keeply là app AI, mà app AI rời bỏ nhanh hơn app thường khoảng 30%, nên chỉ cầm mức trung vị là chưa đủ: xanh phải ở đầu trên dải 53–61%, dưới đáy dải là đỏ. |
| G1 | Rời bỏ tháng sau lần gia hạn đầu | ≤ 3,6%/tháng | 3,6–5,6%/tháng | > 5,6%/tháng | TỰ TÍNH: xem phép tính G1 | Với gia hạn lần 1 ở mức 61%, rời bỏ đều từ kỳ 3 phải ≤ 3,6% thì LTV/CAC mới đạt 3; trên 5,6% thì LTV/CAC rơi dưới 2. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6,0 tháng | 6,0–7,0 tháng | > 7,0 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; đỏ ở 7 tháng (trượt hơn 1 tháng, khoảng 17%) vì G2 đo theo tháng nên lệch nhỏ có thể là nhiễu, còn L3 và O1 đã đỏ ngay ở biên 6 tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài A. Các phép tính đã bấm lại bằng máy (script Python).

### O1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ (≈ 71,7% giá).
- Hoàn vốn CAC hiện tại = 420.000 ÷ 71.000 ≈ 5,92 tháng, sát mục tiêu 6 tháng.
- Muốn hoàn vốn ≤ 6 tháng thì lãi gộp mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ.
- Vậy chi phí AI mỗi người trả tiền ≤ 99.000 − 70.000 = 29.000đ/tháng → **Đỏ > 29.000đ**.
- Xanh ≤ 28.000đ (mức Khối 1 đang đạt mục tiêu); vàng 28.001–29.000đ = vẫn đạt mục tiêu nhưng đã ăn hết 1.000đ đệm.
- Kiểm tra kịch bản ở docs/04: nếu 10% người dùng nặng tăng gấp ba lượng dùng → chi phí trung bình = 0,1 × 85.000 × 3 + 0,9 × 21.667 ≈ 45.000đ, O1 đỏ ngay trong tuần đầu.

### L3

- "Người dùng nặng" = người trả tiền có chi phí AI ≥ 50% giá gói = 49.500đ/30 ngày, tức ≥ 49.500 × 7 ÷ 30 = 11.550đ trong 7 ngày.
- Giả định: nhóm vượt ngưỡng này trùng với nhóm 10% nặng nhất của Khối 1 (trung bình 85.000đ/người); sẽ kiểm lại khi có số thật.
- Chi phí AI trung bình của 90% còn lại = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.667đ.
- Gọi x là tỷ lệ người dùng nặng: chi phí trung bình = 21.667 + x × (85.000 − 21.667) = 21.667 + x × 63.333.
- Muốn chi phí trung bình ≤ 29.000đ (trần ở phép tính O1): x ≤ (29.000 − 21.667) ÷ 63.333 ≈ 0,1158 → **Đỏ > 11,5%**.
- Xanh ≤ 10% (mức Khối 1); vàng 10–11,5%.
- Thêm: một người dùng nặng chỉ còn lãi gộp 99.000 − 85.000 = 14.000đ/tháng → hoàn vốn 420.000 ÷ 14.000 = 30 tháng. Mỗi điểm % người dùng nặng tăng thêm là một nhóm gần như không bao giờ hoàn vốn.

### G1

- Muốn LTV/CAC ≥ 3 thì lãi gộp suốt vòng đời ≥ 3 × 420.000 = 1.260.000đ → số tháng trả tiền trung bình ≥ 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Nếu tính kiểu churn đều mỗi tháng: churn ≤ 1 ÷ 17,75 ≈ 5,6%. Cách này sai với gói tháng vì lần gia hạn đầu rơi mạnh nhất (benchmark 53–61%), nên tách hai bước.
- Số tháng trả tiền kỳ vọng = 1 + r1 ÷ c, với r1 = tỷ lệ gia hạn lần 1 (O3), c = churn đều từ kỳ 3 trở đi (G1).
- Với r1 = 0,61 (mức xanh của O3): 1 + 0,61 ÷ c ≥ 17,75 → c ≤ 0,61 ÷ 16,75 ≈ 3,6% → **Xanh ≤ 3,6%**.
- LTV/CAC = 2 thì số tháng = 2 × 420.000 ÷ 71.000 ≈ 11,83 → c ≤ 0,61 ÷ 10,83 ≈ 5,6% → **Đỏ > 5,6%** (LTV/CAC dưới 2).
- Nếu r1 chỉ 0,53 thì xanh phải ≤ 0,53 ÷ 16,75 ≈ 3,2%: O3 thấp làm ngưỡng G1 còn chặt hơn, vì thế O3 có luật riêng.
- Ghi chú: benchmark RevenueCat cho gói tháng (giữ lại sau 12 tháng chỉ 6–14%) cho thấy mục tiêu LTV/CAC ≥ 3 với gói tháng rất khó; ngưỡng giữ nguyên theo mục tiêu công ty, không nới cho dễ xanh.

### G2

- Hoàn vốn CAC = CAC thực ÷ (giá thực − chi phí AI mỗi người trả tiền).
- Khối 1: 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → **Xanh ≤ 6,0 tháng** (mục tiêu).
- Đỏ > 7,0 tháng: với CAC 420.000đ, hoàn vốn 7 tháng ứng với lãi gộp 420.000 ÷ 7 = 60.000đ, tức chi phí AI 99.000 − 60.000 = 39.000đ (gấp khoảng 1,4 lần mức hiện tại); hoặc với chi phí AI 28.000đ, ứng với CAC 7 × 71.000 = 497.000đ (+18%).
- Vàng 6,0–7,0 tháng: đã trượt mục tiêu nhưng trong biên một tháng; L3 và O1 đã đỏ từ biên 6 tháng nên luật xử lý đã chạy trước khi G2 tới đỏ.
