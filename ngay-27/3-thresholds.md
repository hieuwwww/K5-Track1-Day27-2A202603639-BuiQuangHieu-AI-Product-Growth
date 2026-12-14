# Trạm 3 · Keeply — ngưỡng trước tháng đầu

Nguồn: [Khối 1, bài A](../docs/02-bon-de.md). Đơn vị chi phí là đồng/người/tháng, riêng O3 là đồng/khách mới. So trên số chưa làm tròn. Thiếu mẫu, mẫu số bằng 0 hoặc chưa có mốc thì để XÁM. Không dùng benchmark chưa xác minh.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần kế tiếp | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Cần ba tuần để có hai cặp tuần; churn trả phí không đại diện cho người dùng cả hai gói. |
| L2 | AI nhóm nặng dự phóng | ≤85.000đ | >85.000 đến 95.000đ | >95.000đ | TỰ TÍNH: xem phép tính L2 | Nếu nhịp tuần kéo dài thì nhóm nặng có thể dùng hết phần đệm hoàn vốn trước lúc chốt hóa đơn. |
| L3 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Đợi đủ 168 giờ cho cả người đăng ký cuối tuần thứ hai để tránh hạ giả tỷ lệ. |
| O1 | AI trả phí | ≤28.000đ | >28.000 đến 29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O1 | Mỗi 1.000đ vượt mức gốc tiêu hết phần dư so với lãi cần thu mỗi tháng. |
| O2 | AI top 10% | ≤85.000đ | >85.000 đến 95.000đ | >95.000đ | TỰ TÍNH: xem phép tính O2 | Nhóm này có thể làm trượt hoàn vốn trước cả khi phí của họ vượt giá gói. |
| O3 | CAC quảng cáo | ≤420.000đ | >420.000 đến 426.000đ | >426.000đ | TỰ TÍNH: xem phép tính O3 | Chỉ tăng được 6.000đ so với CAC gốc nếu lãi tháng không đổi. |
| G1 | Churn tháng | ≤5% | >5 đến 5,63% | >5,63% | TỰ TÍNH: xem phép tính G1 | Xanh xấp xỉ giới hạn khi nhóm dùng nặng tăng gấp đôi phí; đỏ vượt trần an toàn ở mức phí gốc. |
| G2 | Hoàn vốn | ≤5,92 tháng | >5,92 đến 6 tháng | >6 tháng | TỰ TÍNH: xem phép tính G2 | Vàng vẫn đạt mục tiêu nhưng chậm hơn phương án gốc làm tròn đến phần trăm tháng. |

## Phép tính TỰ TÍNH

### O1

- Lãi trực tiếp gốc = 99.000 − 28.000 = 71.000đ/tháng.
- Muốn hoàn vốn trong 6 tháng cần 420.000 / 6 = 70.000đ/tháng.
- Trần AI = 99.000 − 70.000 = 29.000đ; đệm = 29.000 − 28.000 = 1.000đ.

### O2

- Giữ nguyên đóng góp chi phí của 90% còn lại = 28.000 − 0,10 × 85.000 = 19.500đ trên mỗi khách toàn tập.
- Trần nhóm nặng = (29.000 − 19.500) / 0,10 = 95.000đ. Mốc xanh là 85.000đ theo Khối 1. Với mẫu nhỏ, tỷ trọng sau làm tròn có thể khác 10%; kiểm lại bằng O1.

### L2

- Quy ước tháng 30 ngày: phí 7 ngày × 30 / 7 = dự phóng tháng. Hai mốc tuần tương đương 85.000 × 7 / 30 ≈ 19.833đ và 95.000 × 7 / 30 ≈ 22.167đ theo O2.
- Đây là tín hiệu kiểm tra log, không phải hóa đơn: tuần cao điểm hoặc đổi thành viên top có thể gây báo giả.

### O3

- CAC tối đa = 6 × 71.000 = 426.000đ; dư địa = 426.000 − 420.000 = 6.000đ so với gốc.

### G1

- Giả sử xác suất rời mỗi tháng c không đổi, không chiết khấu: số tháng trả tiền kỳ vọng = 1/c. LTV tối thiểu = 3 × 420.000 = 1.260.000đ lãi.
- Tuổi thọ cần = 1.260.000 / 71.000 ≈ 17,75 tháng; c tối đa = 71.000 / 1.260.000 ≈ 5,6349%. Làm tròn xuống 5,63% để không bỏ sót vi phạm.
- Kịch bản thử sức chịu đựng, không phải số đo: phí top tăng gấp đôi thì lãi = 71.000 − 0,10 × 85.000 = 62.500đ; c tối đa = 62.500 / 1.260.000 ≈ 4,9603%. Dùng mốc gần 5% để cảnh báo sớm (không bảo đảm tuyệt đối ở sát biên).

### G2

- Gốc = 420.000 / 71.000 ≈ 5,9155 tháng → mốc xanh 5,92; hạn cứng = 6 tháng theo đề. Khi cả CAC lẫn AI thay đổi, tính lại trực tiếp, không suy màu từ từng thành phần.
- Đây là hoàn vốn giản đơn, chưa tính churn hay trợ giá miễn phí. Nếu phân bổ một người miễn phí cho mỗi người trả tiền thì lãi còn 71.000 − 2.500 = 68.500đ và hoàn vốn = 420.000 / 68.500 ≈ 6,13 tháng. Vì vậy không coi xanh là bằng chứng toàn công ty có lãi.
