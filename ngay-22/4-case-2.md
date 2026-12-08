# 4 · Case study 2 — Workday (Vụ kiện tập thể Mobley v. Workday về sàng lọc AI)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Workday, Inc. · nền tảng quản trị nhân sự và công cụ sàng lọc/chấm điểm ứng viên bằng AI (AI-assisted applicant tracking and screening tools) |
| 2. Thời gian, địa điểm / bối cảnh | Vụ kiện *Mobley v. Workday, Inc.* tại Tòa án Quận Bắc California, Mỹ (khởi kiện năm 2023, tòa giữ lại cáo buộc phân biệt đối xử tháng 07/2024, phê chuẩn sơ bộ vụ kiện tập thể tháng 05/2025 và tiếp tục xét xử năm 2026) |
| 3. AI được dùng để làm gì | Tự động sàng lọc, chấm điểm và xếp hạng hồ sơ ứng viên nộp qua cổng tuyển dụng của các doanh nghiệp sử dụng phần mềm Workday |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguy cơ và cáo buộc đang kiện tụng: Nguyên đơn Derek Mobley (nam giới người Mỹ gốc Phi, trên 40 tuổi, mắc chứng lo âu và trầm cảm) cáo buộc hệ thống AI của Workday tự động từ chối hơn 100 đơn ứng tuyển của ông (thường chỉ sau thời gian ngắn, kể cả nửa đêm) và gây tác động bất lợi (disparate impact) dựa trên chủng tộc, tuổi tác và khuyết tật [1][2]. |
| 5. Số liệu có nguồn | Nguyên đơn Derek Mobley (trên **40 tuổi**) bị từ chối sau khi nộp **hơn 100** đơn ứng tuyển qua các công ty dùng Workday (SHRM [1]); **hơn 15.000** ứng viên từ 40 tuổi trở lên đã đăng ký tham gia (opt-in) vụ kiện tập thể sau khi tòa phê chuẩn sơ bộ (Forbes [2]). |
| 6. Nguồn | [1] "The Workday AI Lawsuit Is a Wake-Up Call for HR" · SHRM · 01/07/2026 · https://www.shrm.org/topics-tools/news/technology/workday-ai-lawsuit-wake-up-call-hr <br> [2] "Workday Seeks To Decertify 15,000-Applicant AI Age Discrimination Case" · Forbes · 11/11/2026 · https://www.forbes.com/sites/sheilacallaham/2026/11/11/workday-seeks-to-decertify-15000-applicant-ai-age-discrimination-case/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Theo SHRM [1] và Forbes [2], Derek Mobley bị từ chối hơn 100 đơn ứng tuyển, tòa án đã cho phép vụ kiện tập thể theo đạo luật ADEA tiến hành với hơn 15.000 người tham gia opt-in, và Workday đang nộp đơn xin hủy tư cách tập thể (decertify) với lập luận rằng mỗi khách hàng doanh nghiệp tự cấu hình tiêu chí tuyển dụng khác nhau. **Nhận định của tôi:** Nếu nhà cung cấp SaaS như Workday tích hợp thuật toán chấm điểm mặc định mà không buộc doanh nghiệp kiểm toán thiên lệch, rủi ro phân biệt đối xử có thể nhân rộng lên hàng chục nghìn ứng viên cùng lúc. **Chưa có bằng chứng:** Tòa án chưa ra phán quyết cuối cùng khẳng định thuật toán của Workday thực sự gây ra sự từ chối của tất cả hơn 15.000 người tham gia kiện, cũng như chưa công bố chi tiết trọng số hoặc dữ liệu huấn luyện nội bộ của mô hình. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc hồ sơ của ứng viên trên 40 tuổi (hoặc thuộc nhóm yếu thế) bị hệ thống sàng lọc của Workday tự động chấm điểm thấp và gửi email từ chối trước khi nhà tuyển dụng người thật xem xét [1]. |
| 2. Stakeholder bị ảnh hưởng | Ứng viên tìm việc trên 40 tuổi, người da màu, người khuyết tật; bộ phận HR của các doanh nghiệp dùng Workday; nhà cung cấp phần mềm Workday. |
| 3. Failure mode | **Thiên lệch (Bias / fairness)** — có căn cứ từ cáo buộc trong đơn kiện và quyết định cho phép kiện tập thể của tòa về tác động bất lợi theo tuổi, chủng tộc và khuyết tật [1][2]. **Không chuyển người (Escalation failure)** — có căn cứ: đơn kiện nêu việc bị từ chối tự động rất nhanh (kể cả ban đêm) mà không có người duyệt [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Model** (dữ liệu huấn luyện lịch sử thiên lệch như nguyên đơn cáo buộc) kết hợp **Safety system / cấu hình của doanh nghiệp** (thiếu ngưỡng kiểm tra tác động bất lợi trước khi tự động từ chối) [1][2]. |
| 5. Harm xảy ra là gì? | **Ứng viên (Mobley và hơn 15.000 người opt-in):** Bị từ chối cơ hội việc làm liên tiếp (**đã xảy ra** việc bị từ chối [1][2]; việc nguyên nhân là do thiên lệch AI hay tiêu chí hợp lệ vẫn là **nguy cơ / cáo buộc đang xét xử**). **Doanh nghiệp dùng Workday & Workday:** Đối mặt rủi ro kiện tụng tập thể quy mô lớn, chi phí pháp lý và trách nhiệm liên đới với tư cách "agent" của nhà tuyển dụng (**đã xảy ra** kiện tụng [2]). |
| 6. Harm lens | Opportunity loss · Dignity loss |
| 7. Severity | Chưa đủ dữ liệu để đánh giá mức độ hậu quả thực tế: nguồn xác nhận có cáo buộc ảnh hưởng cơ hội việc làm và một vụ kiện tập thể, nhưng chưa có phán quyết xác định Workday gây ra thiệt hại cho các thành viên tập thể [1][2]. |
| 8. Scale | Hơn 15.000 ứng viên từ 40 tuổi trở lên đã đăng ký tham gia vụ kiện tập thể sau khi bị từ chối qua nền tảng Workday [2] (lưu ý đây là số người opt-in, chưa phải kết luận cuối cùng về số người bị hại do lỗi AI). |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale là hơn 15.000 người đã opt-in theo Forbes [2], nhưng đây không xác định số người thực sự bị hại bởi AI; Mobley tự cho biết đã bị từ chối hơn 100 đơn và tin rằng một số từ chối tự động [1]. Severity, Probability và Frequency ghi `Chưa đủ dữ liệu để đánh giá`: các nguồn không công bố phán quyết về thiệt hại thực tế, tỷ lệ từ chối do công cụ AI trên toàn hệ thống, hay tần suất lỗi. |
