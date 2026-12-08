# 4 · Case study 2 — Tesla Autopilot đâm vào bộ giảm chấn tại Mountain View

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Tesla, hệ thống hỗ trợ lái Autopilot trên Model X, gồm Traffic-Aware Cruise Control và Autosteer [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Sáng 23/03/2018, trên US-101 gần nhánh rẽ SR-85 ở Mountain View, California, Hoa Kỳ. Tài xế đang bật Autopilot [1]. |
| 3. AI được dùng để làm gì | Traffic-Aware Cruise Control giữ tốc độ và khoảng cách tới xe trước. Autosteer hỗ trợ điều khiển hướng để giữ làn. Khi bật cả hai tính năng, xe tự động hóa một phần và tài xế vẫn phải giám sát, sẵn sàng tiếp quản [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Autosteer đánh lái vào vùng tách làn và xe đâm vào bộ giảm chấn đã hỏng từ trước. NTSB nêu các giới hạn của Autopilot, việc tài xế không phản ứng và cơ chế giám sát tài xế kém hiệu quả. Bộ giảm chấn hỏng góp phần làm thương tích nghiêm trọng hơn [1]. |
| 5. Số liệu có nguồn | Khoảng **5,9 giây** trước va chạm, Autosteer đánh lái về vùng tách làn. Khoảng **3,9 giây** trước va chạm, xe đã đi vào vùng này, bộ kiểm soát hành trình không còn phát hiện xe trước và xe bắt đầu tăng tốc. Sự cố làm **1 người tử vong, 1 người bị thương nhẹ** [1, tóm tắt và mục 1.2]. |
| 6. Nguồn | [1] *Collision Between a Sport Utility Vehicle Operating With Partial Driving Automation and a Crash Attenuator, Mountain View, California, March 23, 2018*. National Transportation Safety Board (NTSB), HAR-20/01, thông qua 25/02/2020. [Báo cáo điều tra](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR2001.pdf) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** — Dữ liệu xe ghi nhận Autosteer đánh lái về phía vùng tách làn và tài xế không phanh hoặc đánh lái để tránh va chạm [1].<br>**Nhận định của tôi** — Kiểm tra khả năng tiếp quản cần đánh giá sự chú ý của tài xế tới mặt đường. Chỉ số lực lên vô lăng có thể bỏ sót sự mất tập trung.<br>**Chưa có bằng chứng** — NTSB chưa xác định được tài xế có cầm điện thoại trong những giây cuối hay không. Dữ liệu trích dẫn cũng chưa đủ để quy thao tác đánh lái cho một mô hình học máy cụ thể. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảng **5,9 giây** trước va chạm, Autosteer đánh lái vào vùng tách làn dẫn đến bộ giảm chấn [1, mục 1.2]. |
| 2. Stakeholder bị ảnh hưởng | Tài xế Tesla và tài xế của hai xe Mazda, Audi tham gia va chạm. Hai tài xế xe còn lại không sử dụng Autopilot. |
| 3. Failure mode | **Overreliance (tin quá mức)**. NTSB xác định việc tài xế quá tin vào Autopilot và mất tập trung đã góp phần khiến tài xế không phản ứng. Dữ liệu xe không ghi nhận thao tác phanh hoặc đánh lái tránh va chạm [1, mục 1.2 và 3.2]. |
| 4. Layer bắt đầu lỗi | **Giả thuyết: Model** ở khâu nhận biết làn hoặc điều khiển hướng. Dữ liệu cho thấy Autosteer đưa xe vào vùng tách làn, nhưng chưa đủ để xác định chính xác thành phần gây lỗi. **Safety system** là lớp góp phần, vì NTSB xác định cơ chế giám sát sự chú ý của tài xế không hiệu quả [1, mục 1.2 và 3.2]. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** tài xế Tesla tử vong và tài xế Mazda bị thương nhẹ. **Nguy cơ:** tài xế Audi cũng có thể bị thương trong va chạm liên hoàn. Báo cáo ghi nhận người này không bị thương [1, tóm tắt]. |
| 6. Harm lens | Tổn hại thể chất (injury), gồm tử vong và thương tích đã được xác nhận. |
| 7. Severity | **Nghiêm trọng.** Hậu quả nghiêm trọng nhất trong vụ việc là tử vong [1, tóm tắt]. |
| 8. Scale | **2 người bị tổn hại thể chất**, gồm **1 người tử vong** và **1 người bị thương nhẹ** trong vụ được điều tra [1, tóm tắt]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity dựa trên hậu quả tử vong. Scale đếm số người chịu tổn hại thể chất trong vụ này [1]. Probability cần số lượt dùng Autopilot qua vùng tách làn tương tự và số lượt gặp lỗi. Frequency cần số lần xảy ra lỗi cùng loại trong một khoảng thời gian và phạm vi theo dõi xác định. |
