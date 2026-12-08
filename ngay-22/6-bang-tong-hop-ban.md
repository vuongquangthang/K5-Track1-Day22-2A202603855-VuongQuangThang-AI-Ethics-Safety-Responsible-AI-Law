# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: Vương Quang Thắng — HR / tuyển dụng; Hà Phan Đại Dương - Content creator; Lê Quân Bảo - Y tế / symptom checker / health assistant




## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Vương Quang Thắng) | Cao (ảnh hưởng trực tiếp sinh kế, cơ hội việc làm và quyền bình đẳng) | Opportunity loss · Dignity loss · Privacy loss | Giả thuyết: Model (dữ liệu/bài toán thiên lệch) và Safety system (thiếu chốt chặn kiểm tra phân biệt đối xử trước khi tự động loại) | Rất cao: HR duyệt thủ công trước khi loại ứng viên và kiểm toán công bằng (bias audit) định kỳ |
| Content creator (Hà Phan Đại Dương) | Cao: nội dung giả có thể ảnh hưởng phẩm giá, danh tiếng và sinh kế của người thật. | Tổn hại phẩm giá, thông tin sai; nguy cơ mất riêng tư, cơ hội và thu nhập. | Safety system (giả thuyết): case giọng hát AI và deepfake Taylor Swift. Model (có bằng chứng thực nghiệm): case Stable Diffusion. | Tôi hoặc biên tập viên kiểm tra quyền sử dụng, sự đồng ý và đầu ra trước khi đăng; có quyền dừng xuất bản, tạm ẩn khi có khiếu nại. Chặn deepfake tình dục không có sự đồng ý. |
| Y tế / symptom checker / health assistant (Lê Quân Bảo) | Cao: quyết định chạm tới sức khỏe, tính mạng; người bệnh thường không biết có AI tham gia; y tế thuộc danh mục rủi ro cao QĐ 33/2026 | Injury (tổn hại thể chất, ở cả 3 case đều là nguy cơ, chưa có ca tổn hại được xác nhận) · Opportunity loss (mất hỗ trợ có người thật, case Tessa) | Model: có căn cứ ở case Epic Sepsis Model (AUC 0,63). Grounding: có căn cứ một phần ở case Tessa. Symptom checker: giả thuyết (Model, Safety system) | Cao: bác sĩ, điều dưỡng xem mọi cảnh báo và gợi ý trước khi điều trị, có quyền gạt và ghi lý do; chatbot chuyển ngay chủ đề nguy hiểm cho người có chuyên môn; hội đồng chuyên môn duyệt lại mỗi khi đổi model hoặc tính năng |
## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Y tế / symptom checker / health assistant là ngành cao nhất vì có nguy cơ gây tổn hại thể chất, thậm chí ảnh hưởng đến tính mạng. HR / tuyển dụng và Content creator cũng ở mức Cao: HR ảnh hưởng sinh kế, cơ hội việc làm và quyền bình đẳng; Content creator có thể gây thiệt hại về danh tiếng, tâm lý, thu nhập hoặc quyền riêng tư. | Case Epic Sepsis Model (Lê Quân Bảo — Y tế) · iTutorGroup (Vương Quang Thắng — HR) · Deepfake Taylor Swift (Hà Phan Đại Dương — Content creator) |
| Harm nào hay lặp lại? | Tổn hại phẩm giá và ảnh hưởng cơ hội xuất hiện lặp lại ở nhiều ngành. Ngoài ra, thông tin sai hoặc thiếu grounding xuất hiện trong y tế và content, còn phân biệt đối xử hoặc đánh giá sai xảy ra trong HR. Các case cho thấy tác hại có thể lan sang cả người không trực tiếp sử dụng hệ thống. | iTutorGroup và HireVue (Vương Quang Thắng — HR) · case giọng hát AI/deepfake (Hà Phan Đại Dương — Content creator) · case Tessa và Epic Sepsis Model (Lê Quân Bảo — Y tế) |
| Layer nào hay bắt đầu lỗi? | Lỗi không chỉ bắt đầu ở Model. HR có thể bắt đầu ở quy tắc lọc hoặc thiếu Safety system; Content creator có thể bắt đầu ở Model hoặc thiếu Safety system/guardrail quyền và sự đồng ý; Y tế có căn cứ ở Model (Epic Sepsis) và Grounding (Tessa), đồng thời cần Safety system để chuyển ca nguy hiểm cho người chuyên môn. | iTutorGroup — quy tắc lọc/Safety system (Vương Quang Thắng) · Stable Diffusion — Model (Hà Phan Đại Dương) · Epic Sepsis Model và Tessa (Lê Quân Bảo) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần mức kiểm tra con người chặt nhất: bác sĩ/điều dưỡng phải duyệt cảnh báo và khuyến nghị trước khi can thiệp. HR cần con người duyệt trước quyết định loại ứng viên và guardrail pháp lý định kỳ. Content creator cần con người kiểm tra quyền sử dụng, sự đồng ý, tính xác thực và có quyền dừng hoặc gỡ nội dung trước khi phát tán. | Epic Sepsis Model và Tessa (Lê Quân Bảo — Y tế) · iTutorGroup và Mobley v. Workday (Vương Quang Thắng — HR) · deepfake Taylor Swift và Stable Diffusion (Hà Phan Đại Dương — Content creator) |
