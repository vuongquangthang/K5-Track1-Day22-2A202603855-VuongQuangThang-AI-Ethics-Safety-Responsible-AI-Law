# 3 · Case study 1 — iTutorGroup (Phần mềm tuyển dụng tự động loại ứng viên lớn tuổi)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup, Inc. · phần mềm tuyển dụng và tiếp nhận hồ sơ trực tuyến (online recruitment and application software) |
| 2. Thời gian, địa điểm / bối cảnh | Sự việc diễn ra trong quá trình tuyển dụng gia sư tiếng Anh tại Mỹ; vụ kiện do EEOC khởi xướng và đạt thỏa thuận dàn xếp ngày 11/09/2023 |
| 3. AI được dùng để làm gì | Sàng lọc và tự động xét duyệt/từ chối hồ sơ ứng viên ứng tuyển vị trí gia sư trực tuyến |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: Phần mềm tuyển dụng của iTutorGroup được lập trình để tự động loại các ứng viên nữ từ 55 tuổi trở lên và ứng viên nam từ 60 tuổi trở lên; EEOC khởi kiện vì vi phạm Đạo luật Chống phân biệt tuổi tác trong việc làm (ADEA) và iTutorGroup đồng ý trả $365,000 để dàn xếp [1]. |
| 5. Số liệu có nguồn | Phần mềm tự động loại **hơn 200** ứng viên đủ điều kiện tại Mỹ; ngưỡng tuổi tự động loại là **nữ từ 55 tuổi trở lên** và **nam từ 60 tuổi trở lên**; mức dàn xếp bồi thường là **$365,000** (EEOC [1]). |
| 6. Nguồn | [1] "iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit" · U.S. Equal Employment Opportunity Commission (EEOC) · 11/09/2023 · https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Theo thông cáo của EEOC [1], phần mềm của iTutorGroup tự động loại hơn 200 ứng viên tại Mỹ dựa trên ngưỡng tuổi (nữ ≥55, nam ≥60) và công ty đồng ý dàn xếp $365,000. **Nhận định của tôi:** Việc thiết lập ngưỡng tuổi cứng trong luồng lọc tự động khiến ứng viên bị loại ngay từ cửa mà không có bước con người rà soát lại năng lực thực tế, tạo ra phân biệt đối xử mang tính hệ thống. **Chưa có bằng chứng:** Thông cáo của EEOC [1] không công bố chi tiết phần mềm dùng thuật toán rule-based hay mô hình machine learning, cũng như tổng số hồ sơ nộp vào hệ thống trong giai đoạn đó. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc ứng viên điền ngày sinh/tuổi trên biểu mẫu trực tuyến và phần mềm tự động chấm rớt ngay lập tức trước khi nhân sự xem xét hồ sơ [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên lớn tuổi (nữ ≥55, nam ≥60); nhân viên tuyển dụng của iTutorGroup; iTutorGroup (tổ chức sử dụng hệ thống). |
| 3. Failure mode | **Thiên lệch (Bias / fairness)** — có căn cứ: phần mềm áp đặt ngưỡng loại trực tiếp theo tuổi và giới tính (nữ ≥55, nam ≥60) [1]. **Không chuyển người (Escalation failure)** — có căn cứ: ứng viên bị loại tự động mà không chuyển sang con người xem xét năng lực [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Safety system** và **System message / quy tắc lọc**, vì nguồn [1] mô tả phần mềm được lập trình quy tắc tự động từ chối theo ngưỡng tuổi mà không có chốt chặn tuân thủ luật ADEA hay cơ chế chuyển người duyệt. |
| 5. Harm xảy ra là gì? | **Ứng viên lớn tuổi:** Mất cơ hội việc làm và thu nhập hợp pháp, bị phân biệt đối xử theo tuổi và giới tính (**đã xảy ra** với hơn 200 ứng viên theo EEOC [1]). **Nhân viên tuyển dụng:** Bỏ lỡ nguồn ứng viên đủ năng lực do bộ lọc tự động (**nguy cơ**). **iTutorGroup:** Thiệt hại tài chính $365,000 tiền dàn xếp, chi phí pháp lý và tổn hại uy tín (**đã xảy ra** [1]). |
| 6. Harm lens | Opportunity loss · Dignity loss · Financial loss |
| 7. Severity | Cao: Theo EEOC [1], hơn 200 ứng viên đủ điều kiện bị tước cơ hội việc làm trái luật ADEA và công ty phải chi $365,000 dàn xếp. |
| 8. Scale | Hơn 200 ứng viên đủ điều kiện tại Mỹ bị phần mềm tự động từ chối [1]. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity và Scale có căn cứ trực tiếp từ thông cáo của EEOC [1] (hơn 200 ứng viên bị loại, mức dàn xếp $365,000). Probability và Frequency ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn [1] không công bố tổng số lượt ứng tuyển hay tần suất chạy lọc theo ngày/tháng. |
