# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5) chạy trong VS Code, đọc trực tiếp repo.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C) | Claude đề xuất | Chọn A vì có benchmark công khai cho app trả tiền theo tháng (RevenueCat) để làm nguồn NGÀNH thật. B và C phải dựa vào số trong deck, mà deck không có trong repo |
| Câu chốt loại và bảng đo được / chưa đo được (Trạm 1) | Claude viết | Đối chiếu ba câu hỏi ai trả tiền, ai dùng, có trung gian không với mô tả Keeply ở docs/02. 3 dòng "Chưa biết cách đo" (LTV, lan truyền, chất lượng biên bản) ghi đúng lý do thật, không giấu. Chưa đối chiếu được với slide bộ chỉ số trong deck Day 27 vì deck nằm trên LMS |
| Chọn 8 chỉ số và viết thẻ đèn (Trạm 2) | Claude viết, tự soi theo prompt phản biện của đề | **Từ chối** DAU vì nhịp dùng tự nhiên của biên bản họp là tuần, không phải ngày. **Từ chối** NPS và "lan truyền" vì không viết được cột `predicts` và không có người đi lấy số. Kiểm kịch bản "10% người dùng nặng tăng gấp ba": chi phí trung bình 0,1 × 85.000 × 3 + 0,9 × 21.667 ≈ 45.000đ, O1 và L3 đổi màu trước tiên |
| Số ngành RevenueCat State of Subscription Apps 2026 | Claude tra trên trang gốc revenuecat.com ngày 14/12/2026 | Chỉ chép số có trong trang: D35 trung vị app AI 2,4%, freemium 2,1%, Ấn Độ/Đông Nam Á 1,4%; gia hạn lần 1 gói tháng 53–61%; hoàn tiền nhóm Productivity 4,7%. Không lấy số từ bài tóm tắt của bên thứ ba. Dùng trung vị làm sàn, không làm đích |
| Suy ngưỡng TỰ TÍNH O1, L3, G1, G2 từ Khối 1 | Claude tính | Bấm lại toàn bộ bằng script Python: 420.000 ÷ 71.000 ≈ 5,92 tháng; trần chi phí AI 29.000đ; tỷ lệ dùng nặng tối đa ≈ 11,58%; số tháng cần cho LTV/CAC 3 ≈ 17,75. **Tự sửa**: cách tính đầu tiên (churn đều) ra ngưỡng rời bỏ 5,6%. Bỏ cách đó vì nó thổi phồng LTV vì gói tháng rơi mạnh nhất ở lần gia hạn đầu, nên tách thành 1 + r1 ÷ c, ra ≤ 3,6% |
| Ngưỡng O2 theo khu vực | Claude | **Không theo** trung vị freemium toàn cầu 2,1% làm mức đỏ. Keeply bán bằng tiền đồng, nên mức đỏ đặt ở trung vị Ấn Độ/Đông Nam Á 1,4%, còn xanh ở trung vị app AI 2,4% |
| 5 luật và guardrail (Trạm 4) | Claude viết, tự red-team theo prompt của đề | Mỗi vế VÀ có cỡ mẫu tính từ sai số chuẩn √(p(1 − p) ÷ n), đã bấm lại. Vế KHÔNG THÌ chặn phản xạ B2C là đổ thêm quảng cáo và giảm giá. Guardrail 6.000đ tính từ 6 × 71.000 − 420.000. Luật cho L1 bị bỏ vì L1 chưa có mốc, viết luật lúc này là đoán |
| Thứ tự commit | Claude chạy git | Commit ngưỡng `fdbe32e` và luật `27fbe33` đã push **trước khi** mở docs/08 (Khối 2). Dashboard tô màu ở commit sau `7020b04`. `kiem_nop_bai.py` xác nhận thứ tự |
| Tô màu bằng Khối 2 (Trạm 5) | Claude | Tô đúng ngưỡng đã commit, không sửa ngưỡng. Chỉ O2 tính được (610 ÷ 12.000 ≈ 5,1%, XANH); 7 chỉ số XÁM vì Khối 2 không tách người trả tiền và không có chi phí AI. **Giữ nguyên** định nghĩa L2 dù Khối 2 có sẵn đường giữ chân của mọi người dùng: đổi định nghĩa sau khi thấy số là đặt lại đích sau khi bắn. Ghi điều này làm việc cần xem lại sau 2 chu kỳ |
| Guardrail gói miễn phí trên số tháng đầu | Claude tính | 9.000 × 2.500 = 22.500.000đ; ÷ 610 ≈ 36.885đ, gấp 6 lần trần 6.000đ. Đã bấm lại bằng Python |
| Cổng 90 ngày và kill criteria | Claude viết | Cổng 30 là cổng học: kiểm L2 có thật báo trước gia hạn không. Ngưỡng 15 điểm % ≈ 2 lần sai số chuẩn của hiệu (≈ 7,2 điểm %). Script báo cổng 30 nhắc 2 id nên sửa câu chữ, vẫn giữ một chỉ số |
| Chạy `tom_tat.py` và `kiem_nop_bai.py` | Claude chạy | Sửa hết dòng ✗ trước khi push lần cuối |
