# 3 · Case study 1 — Xe thử nghiệm Uber va chạm người đi bộ tại Tempe

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Uber Advanced Technologies Group (Uber ATG), hệ thống lái tự động đang phát triển (ADS) trên xe thử nghiệm Volvo XC90 [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Tối 18/03/2018, trên đường N. Mill Avenue ở Tempe, Arizona, Hoa Kỳ. ADS điều khiển xe trên tuyến thử nghiệm công cộng, với một nhân viên giám sát ở ghế lái [1]. |
| 3. AI được dùng để làm gì | ADS phát hiện, phân loại và theo dõi vật thể, dự đoán đường đi của chúng và lập kế hoạch điều khiển xe. Nhân viên ở ghế lái có nhiệm vụ theo dõi và can thiệp khi cần [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | ADS phát hiện người đi bộ nhưng liên tục đổi nhãn phân loại và dự đoán sai đường đi. Hệ thống chỉ nhận ra sắp va chạm khi đã gần tới điểm va chạm. Cơ chế ứng phó cài đặt khi đó dựa vào người giám sát để tránh hoặc giảm va chạm. NTSB xác định việc người giám sát mất tập trung là nguyên nhân có khả năng nhất và nêu thêm các yếu tố về quản lý an toàn thử nghiệm [1]. |
| 5. Số liệu có nguồn | ADS phát hiện người đi bộ **5,6 giây** trước va chạm, nhưng chỉ xác định nguy cơ va chạm cận kề ở mốc **1,2 giây** trước va chạm. Trong vụ này, **1 người tử vong** và người giám sát không bị thương [1, tóm tắt và mục 1.5.6.1]. |
| 6. Nguồn | [1] *Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018*. National Transportation Safety Board (NTSB), HAR-19/03, thông qua 19/11/2019. [Báo cáo điều tra](https://www.ntsb.gov/investigations/accidentreports/reports/har1903.pdf) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** — Dữ liệu ADS ghi lại thời điểm phát hiện và cho thấy hệ thống không phân loại đúng người đi bộ trong quá trình theo dõi. Báo cáo xác nhận một người tử vong [1].<br>**Nhận định của tôi** — Kiểm thử nên bao phủ người đi bộ băng qua ngoài vạch và đo xem cảnh báo có đến đủ sớm để người giám sát phản ứng hay không.<br>**Chưa có bằng chứng** — Chưa có số liệu để ước tính xác suất xảy ra chuỗi lỗi này cho một lượt gặp người đi bộ tương tự hoặc tần suất trên toàn bộ chương trình thử nghiệm. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi ADS xác định người đi bộ nằm trên đường xe, chỉ còn **1,2 giây** đến va chạm. Lúc đó tình huống đã vượt khả năng phanh theo thiết kế của ADS [1, mục 1.5.6.1]. |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ không sử dụng hệ thống và nhân viên giám sát ở ghế lái. |
| 3. Failure mode | **Escalation failure (báo người giám sát can thiệp quá muộn).** ADS nhận ra va chạm cận kề, trì hoãn phản ứng của hệ thống rồi mới phát cảnh báo âm thanh cho người giám sát. Người giám sát đánh lái ngay sát thời điểm va chạm [1, mục 1.5.6.1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để quy lỗi cho một mô hình cụ thể. **Giả thuyết: Model** ở khâu phân loại và dự đoán đường đi, vì hệ thống đổi nhãn vật thể và mất lịch sử theo dõi cần cho dự đoán. **Safety system** là lớp góp phần làm sự cố nghiêm trọng, vì cơ chế xử lý tình huống khẩn cấp dựa vào cảnh báo và sự can thiệp của người giám sát [1, mục 1.5.6.1]. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** người đi bộ tử vong. **Nguy cơ:** người giám sát có thể bị thương trong va chạm, dù báo cáo xác nhận người này không bị thương trong vụ việc [1, tóm tắt]. |
| 6. Harm lens | Tổn hại thể chất (injury), với hậu quả tử vong đã được xác nhận. |
| 7. Severity | **Nghiêm trọng.** Va chạm gây tử vong cho người đi bộ [1, tóm tắt]. |
| 8. Scale | **1 người tử vong** trong vụ va chạm được điều tra [1, tóm tắt]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Hậu quả tử vong là căn cứ chấm Severity và ghi Scale trong phạm vi sự cố [1]. Probability cần số lần xảy ra chuỗi lỗi và tổng số lượt gặp tình huống tương tự. Frequency cần số sự cố cùng loại trong một khoảng thời gian xác định. Các mốc thời gian trong báo cáo mô tả diễn biến của vụ va chạm. |
