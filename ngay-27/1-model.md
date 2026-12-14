# Trạm 1 · Keeply

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự mua gói 99.000đ/tháng khi cần vượt hạn mức miễn phí 3 cuộc họp/tháng.
- Ai dùng: Chính cá nhân đó ghi họp và lấy biên bản; người dùng miễn phí cũng tự thao tác.
- Chạm người dùng cuối: Không có trung gian phân phối. Keeply tiếp xúc trực tiếp qua màn hình ghi họp, trả biên bản và nâng cấp trong app.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì người trả tiền cũng là người dùng và Keeply phục vụ họ trực tiếp trong app, không qua hợp đồng cấp ghế hay đối tác chia doanh thu.

## Bộ chỉ số của mô hình: đo được hay chưa

Danh mục B2C suy từ [đề A](../docs/02-bon-de.md) và nhịp họp tuần; chưa có slide LMS để đối chiếu độ đầy đủ. Trạng thái dưới đây xét tại Khối 1; các log là đề xuất thu thập, không phải dữ liệu đã quan sát.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt trong 7 ngày (L3) | Chưa đo được, làm được trong 2 tuần | Nối đăng ký với sự kiện trả biên bản thật đầu tiên. |
| Giữ chân tuần kế tiếp (L1) | Chưa đo được, làm được trong 2 tuần | Ghép ID đã nhận biên bản ở hai tuần liên tiếp. |
| Đường giữ chân D1/D7/D30 | Chưa biết cách đo | Chưa rõ có lưu ID qua cài lại app và đủ lịch sử 30 ngày để dựng cohort hay không. |
| DAU/WAU, WAU/MAU | Chưa đo được, làm được trong 2 tuần | Xuất lịch sử 30 ngày nếu còn log, đếm ID nhận biên bản, không đếm lượt mở. |
| Miễn phí → trả tiền trong 7 ngày | Chưa đo được, làm được trong 2 tuần | Ghép đăng ký với lần thu tiền đầu tiên thành công. |
| Chi phí AI nhóm nặng dự phóng (L2) | Chưa đo được, làm được trong 2 tuần | Gắn chi phí từng yêu cầu với ID thuê bao và ngày. |
| Chi phí AI bình quân trả phí (O1), nhóm nặng (O2), miễn phí | Đo được hôm nay | Khối 1: lần lượt 28.000đ, 85.000đ và 2.500đ/người/tháng. |
| CAC quảng cáo (O3) | Đo được hôm nay | Khối 1: 420.000đ/khách trả phí. |
| Churn và gia hạn (G1) | Chưa đo được, làm được trong 2 tuần | Xuất kỳ đã đóng từ cổng thu tiền nếu có; cần danh sách đầu kỳ và trạng thái cuối kỳ. |
| ARPPU và MRR | Chưa đo được, làm được trong 2 tuần | Đối soát số thuê bao còn hiệu lực và tiền gói tháng sau hoàn; giá niêm yết không phải MRR. |
| Lãi gộp trực tiếp và hoàn vốn giản đơn (G2) | Đo được hôm nay | Khối 1: lấy giá trừ AI trả phí rồi chia CAC cho phần còn lại. |
| LTV/CAC thực tế | Chưa biết cách đo | Chưa có đường sống qua nhiều kỳ; chỉ suy được trần churn theo giả định. |

**Đèn bật trước: L1.** Một lần tạo biên bản có thể chỉ là thử miễn phí. Quay lại ở tuần tiếp theo mới cho thấy Keeply có chỗ trong lịch họp. Tách nhóm miễn phí và trả phí khi chẩn đoán để tránh nhầm thay đổi cơ cấu với thay đổi thói quen.
