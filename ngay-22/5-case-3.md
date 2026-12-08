# 5 · Case study 3 (nếu có) — HireVue (Dừng phân tích biểu cảm khuôn mặt trong phỏng vấn video bằng AI)

> Không làm case 3: xóa toàn bộ nội dung file này và chỉ để lại dòng `Không làm case 3.`

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | HireVue · nền tảng phỏng vấn video và đánh giá ứng viên ứng tuyển bằng AI (AI video-interviewing and facial analysis) |
| 2. Thời gian, địa điểm / bối cảnh | Triển khai rộng rãi tại Mỹ và toàn cầu; bị EPIC khiếu nại lên Ủy ban Thương mại Liên bang Mỹ (FTC) và bị giới chuyên gia phản đối; ngày 12/01/2021, HireVue thông báo dừng tính năng phân tích khuôn mặt cho các bài đánh giá mới |
| 3. AI được dùng để làm gì | Phân tích video phỏng vấn của ứng viên (bao gồm biểu cảm khuôn mặt, cử chỉ, ngữ điệu và nội dung câu trả lời) để chấm điểm mức độ phù hợp với công việc |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguy cơ được phân tích và phản ứng điều chỉnh: Các nhà nghiên cứu và tổ chức quyền riêng tư (như EPIC) chỉ trích việc dùng AI suy đoán năng lực nghề nghiệp từ biểu cảm khuôn mặt là thiếu cơ sở khoa học và có nguy cơ phân biệt đối xử với người khuyết tật, người có biểu cảm khác biệt về thần kinh (neurodivergent) hoặc văn hóa; HireVue sau đó phải gỡ bỏ tính năng phân tích khuôn mặt [1]. |
| 5. Số liệu có nguồn | HireVue cho biết khoảng **700 công ty** dùng công nghệ của họ; CEO nói hệ thống đã sàng lọc **hơn 6 triệu video trong năm trước bài báo**. WIRED lưu ý một số video chỉ được chép lời cho người phỏng vấn, không nhất thiết được AI đánh giá tự động [1]. |
| 6. Nguồn | [1] "Job Screening Service Halts Facial Analysis of Applicants" · WIRED · 12/01/2021 · https://www.wired.com/story/job-screening-service-halts-facial-analysis-applicants/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** WIRED [1] đưa tin HireVue dừng phân tích biểu cảm khuôn mặt trong các đánh giá mới vào tháng 01/2021; công ty nói khoảng 700 công ty sử dụng công nghệ của họ và CEO cho biết đã sàng lọc hơn 6 triệu video trong năm trước đó. **Nhận định của tôi:** Dùng tín hiệu khuôn mặt để suy đoán phẩm chất nghề nghiệp có thể gây bất lợi cho người có biểu cảm khác với nhóm dữ liệu mà công cụ được xây dựng để đánh giá. **Chưa có bằng chứng:** Số liệu 6 triệu là tổng số video được sàng lọc, không cho biết bao nhiêu video dùng riêng mô-đun khuôn mặt; nguồn không nêu số ứng viên bị loại oan hoặc tỷ lệ gây hại do tính năng đó. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc AI chấm điểm ứng viên dựa trên biểu cảm khuôn mặt trong video phỏng vấn ghi hình sẵn trước khi nhà tuyển dụng xem hoặc quyết định mời vòng tiếp theo [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên (đặc biệt người khuyết tật, neurodivergent, người thuộc nhóm văn hóa/chủng tộc thiểu số); bộ phận HR tại các công ty khách hàng; HireVue. WIRED nêu khoảng 700 công ty dùng công nghệ HireVue, nhưng không xác nhận tất cả đều bật tính năng phân tích khuôn mặt [1]. |
| 3. Failure mode | **Thiên lệch (Bias / fairness)** và **Tin AI quá mức (Over reliance)** — có căn cứ: chuyên gia cảnh báo phân tích khuôn mặt thiếu cơ sở khoa học và thiên lệch với người khác biệt biểu cảm, trong khi doanh nghiệp dùng điểm số này để sàng lọc ứng viên [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Model** (bài toán dự đoán năng lực làm việc từ biểu cảm khuôn mặt thiếu cơ sở khoa học [1]) và **Giao diện (UX)** (cung cấp điểm số tổng hợp khiến HR dễ tin vào kết quả mà không thấy giới hạn của mô hình). |
| 5. Harm xảy ra là gì? | **Ứng viên:** Có nguy cơ bị chấm điểm thấp và mất cơ hội việc làm vì biểu cảm khuôn mặt khác biệt hoặc tình trạng khuyết tật (**nguy cơ**, nguồn không công bố số người bị ảnh hưởng cụ thể [1]); một số video phỏng vấn được sàng lọc bằng công nghệ HireVue (**đã xảy ra**, nhưng nguồn không xác định số video dùng mô-đun khuôn mặt [1]). **Doanh nghiệp khách hàng & HireVue:** Đối mặt lo ngại công khai và HireVue dừng tính năng phân tích khuôn mặt trong đánh giá mới (**đã xảy ra** [1]). |
| 6. Harm lens | Opportunity loss · Privacy loss · Dignity loss |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Khoảng 700 công ty dùng công nghệ HireVue và hơn 6 triệu video được sàng lọc trong năm trước bài WIRED [1]. Đây là quy mô công nghệ/nền tảng; không đủ dữ liệu xác định số video hoặc người tiếp xúc riêng mô-đun khuôn mặt hay số người bị hại. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale dẫn từ con số khoảng 700 công ty sử dụng công nghệ và hơn 6 triệu video được sàng lọc trong năm trước bài báo [1]. Severity, Probability và Frequency ghi `Chưa đủ dữ liệu để đánh giá` vì nguồn không tách số video dùng tính năng khuôn mặt, tỷ lệ ứng viên bị loại do tính năng đó, hay tần suất/mức độ thiệt hại. |
