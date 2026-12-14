# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply · [Số tháng đầu](../docs/08-khoi-2-so-thang-dau.md) · [Ngưỡng 391e043](3-thresholds.md)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần kế tiếp · XÁM toàn app; W0 → W1 theo đợt: 58% → 55% → 49%.

**Đợt 3 sau quảng cáo chưa có dấu hiệu ổn định:** từ W4 đến W6 giảm 20% → 13%, trong khi hai đợt trước chỉ giảm 2 điểm mỗi đợt. Tách theo kênh trước khi quy nguyên nhân cho quảng cáo.

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần | Chưa có giao ID toàn app; W1 đợt 3 thấp hơn đợt 2 6 điểm % | chưa có mốc | TỰ ĐO | G1 · 2–4 tuần | XÁM |
| BÁO SỚM | L2 | AI top dự phóng | Thiếu phí 7 ngày | ≤85 / >85–95 / >95 nghìn đ | TỰ TÍNH | O2 · 1–3 tuần | XÁM |
| BÁO SỚM | L3 | Kích hoạt 7 ngày | Ngày đầu 4.080/12.000 = 34%, chưa đủ 7 ngày | chưa có mốc | TỰ ĐO | G1 · 3–5 tuần | XÁM |
| VẬN HÀNH | O1 | AI trả phí | Thiếu phí tháng | ≤28 / >28–29 / >29 nghìn đ | TỰ TÍNH | G2 · 1 tháng | XÁM |
| VẬN HÀNH | O2 | AI top 10% | Thiếu phí từng ID | ≤85 / >85–95 / >95 nghìn đ | TỰ TÍNH | G2 · 1 tháng | XÁM |
| VẬN HÀNH | O3 | CAC quảng cáo | 5,1% chuyển đổi không cho biết chi tiêu | ≤420 / >420–426 / >426 nghìn đ | TỰ TÍNH | G2 · 1 tháng | XÁM |
| KẾT QUẢ | G1 | Churn tháng | 610 cuối kỳ, thiếu tập đầu kỳ | ≤5 / >5–5,63 / >5,63% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn | Thiếu O3 và O1 | ≤5,92 / >5,92–6 / >6 tháng | TỰ TÍNH | — | XÁM |

**Thử sức chịu đựng, không tô màu:** nếu 9.000 miễn phí và 610 trả tiền đại diện cả tháng với đơn giá Khối 1, trợ giá mỗi khách trả tiền = 9.000 × 2.500 / 610 ≈ 36.885đ. Tính cả trợ giá, hoàn vốn ≈ 420.000 / (71.000 − 36.885) = 12,31 tháng. Đệm 1.000đ × 610 chỉ đủ trợ giá 244 người miễn phí. Đây không phải G2 trực tiếp; cần đối soát số tháng-người thực tế trước khi tăng chi.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU G2 > 6 tháng TRONG 1 tháng chốt sổ THÌ đóng băng tăng ngân sách; KHÔNG THÌ cấm mua lượt cài bù doanh thu.
2. ⏹ NẾU O2 > 95.000đ TRONG 1 tháng chốt hóa đơn THÌ dừng tặng lượt tạo lại; KHÔNG THÌ cấm cắt quyền đã bán.
3. ⏹ NẾU G1 > 5,63% TRONG 1 tháng VÀ ≥100 khách đầu kỳ THÌ dừng mở rộng và hỏi 5 khách hủy; KHÔNG THÌ cấm giảm giá đại trà.
4. NẾU L2 > 95.000đ TRONG 2 tuần liên tiếp VÀ ≥10 ID top mỗi tuần THÌ thử khử gọi trùng; KHÔNG THÌ cấm hạ chất lượng toàn app.
5. NẾU O1 > 29.000đ TRONG 1 tháng đối soát THÌ tách phí theo phút; KHÔNG THÌ cấm đẩy phí sang gói miễn phí.

- GUARDRAIL: Tăng L1 mà O1 > 29.000đ/người/tháng thì rút thử nghiệm; thiếu số chưa nhân rộng.
- LUẬT CHẠY ĐẦU TIÊN: Chưa luật nào đủ dữ liệu. Ưu tiên kiểm Luật 1 khi có O1 và O3; chỉ chạy nếu G2 > 6 tháng trong 1 kỳ đã chốt. 610 khách cuối tháng không chứng minh đủ mẫu Luật 3.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Số cặp tuần đo được L1 | ≥ 2 | `retention.csv` có tử và mẫu từng cặp | FIX: sửa nối ID và chạy lại log một lần |
| Ngày 60 | O1 tháng thứ hai | ≤ 29.000đ | Hóa đơn AI ghép sổ thuê bao | PIVOT: thử gói theo phút cho khách mới |
| Ngày 90 | G2 tháng thứ ba | ≤ 6 tháng | Bảng đối soát CAC và phí AI | KILL: dừng kênh quảng cáo gói 99.000đ |

- KILL CRITERIA: Ngày 14/03/2027 (90 ngày sau 14/12/2026), nếu G2 tháng thứ ba > 6 tháng thì dừng mua khách qua quảng cáo cho gói 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Giữ chân | Nối ID nhận biên bản qua 3 tuần | 04/01/2027 |
| L2 · AI dự phóng | Log phí theo ID đủ 7 ngày | 21/12/2026 |
| L3 · Kích hoạt | Hai cohort đăng ký đủ 168 giờ | 04/01/2027 |
| O1 · AI trả phí | Hóa đơn và toàn bộ ID trả phí tháng | 14/01/2027 |
| O2 · AI top | Xếp hạng phí từng ID trong O1 | 14/01/2027 |
| O3 · CAC | Chi quảng cáo và người mua mới theo kênh | 14/01/2027 |
| G1 · Churn | Nối sổ thuê bao đầu và cuối kỳ | 14/01/2027 |
| G2 · Hoàn vốn | Đối soát O3 và O1 cùng kỳ | 14/01/2027 |
