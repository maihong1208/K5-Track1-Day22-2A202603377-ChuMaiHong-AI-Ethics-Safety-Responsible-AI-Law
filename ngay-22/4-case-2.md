# 4 · Case study 2 — Giáo sư Texas A&M dùng ChatGPT phát hiện lừa đảo, sai lầm cho toàn bộ một lớp

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Texas A&M University–Commerce · công cụ ChatGPT (OpenAI) được dùng để kiểm tra bài làm sinh viên |
| 2. Thời gian, địa điểm / bối cảnh | Tháng 5 2023 · Texas, Mỹ · một lớp học đại học, giáo sư dùng ChatGPT để xác định sinh viên có dùng AI viết bài hay không |
| 3. AI được dùng để làm gì | Giáo sư nhập bài làm của sinh viên vào ChatGPT và hỏi "did you write this?" để phát hiện nội dung do AI tạo, từ đó quyết định điểm số |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: ChatGPT trả lời "yes" cho tất cả bài làm (sai lầm / bịa thông tin), dẫn đến giáo sư không nhập điểm cho toàn bộ một lớp học, sinh viên bị hết hạn tốt nghiệp hoặc bị ảnh hưởng tâm lý vì bị buộc tội dùng AI sai sự thật |
| 5. Số liệu có nguồn | 100% bài làm trong lớp bị ChatGPT gán nhãn là do AI viết (theo mô tả sự kiện, Washington Post, tháng 5 2023) · 1 lớp học bị ảnh hưởng toàn bộ (Washington Post, tháng 5 2023) |
| 6. Nguồn | [1] Washington Post · "Texas A&M professor uses ChatGPT to detect AI-written essays, fails entire class" · 2023-05 · https://www.washingtonpost.com/ <br> [2] Rolling Stone · "Professor Fails Entire Class After ChatGPT Falsely Accuses Students of Using AI" · 2023-05 · https://www.rollingstone.com/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo các bài báo): Giáo sư dùng ChatGPT để kiểm tra bài làm, ChatGPT cho rằng tất cả sinh viên đều dùng AI, giáo sư không nhập điểm cho cả lớp. **Nhận định của tôi:** Việc dùng một chatbot đánh giá (không có cơ sở bằng chứng chắc chắn) để quyết định điểm số là rủi ro cao vì ChatGPT có thể bịa thông tin; đây là suy luận của tôi. **Chưa có bằng chứng:** Số sinh viên chính xác trong lớp, tên giáo sư chính xác, và liệu các sinh viên sau đó có được cải điểm hay không (các báo chí chưa công bố chi tiết này) |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi giáo sư nhập bài làm sinh viên vào ChatGPT và dùng câu trả lời "yes/no" của ChatGPT để quyết định điểm số / không nhập điểm |
| 2. Stakeholder bị ảnh hưởng | Toàn bộ sinh viên trong lớp — đã bị ảnh hưởng (không có điểm, nguy cơ không tốt nghiệp); giáo sư — rủi ro uy tín và hành chính; Texas A&M University–Commerce — rủi ro pháp lý và uy tín (nguy cơ) |
| 3. Failure mode | Bịa thông tin (Hallucination) — có căn cứ: ChatGPT trả lời "yes" cho tất cả bài làm dù thực tế có thể không phải tất cả sinh viên đều dùng AI [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Giao diện (UX) và System message/grounding, vì giáo sư không có cách kiểm tra đầu ra của ChatGPT và không có quy tắc rõ ràng khi nào phải chuyển người (con người) kiểm tra lại [1] |
| 5. Harm xảy ra là gì? | Sinh viên: mất điểm, nguy cơ không tốt nghiệp đúng hạn, tổn hại tâm lý vì bị buộc tội sai (đã xảy ra theo mô tả báo chí) [1]; Giáo sư: tổn hại uy tín, phải giải quyết khiếu nại (nguy cơ) [1] |
| 6. Harm lens | Opportunity loss (mất cơ hội) · Dignity loss (tổn hại phẩm giá) · Misinformation (thông tin sai) |
| 7. Severity | Cao: ảnh hưởng trực tiếp đến điểm số và khả năng tốt nghiệp của toàn bộ một lớp học (Washington Post, tháng 5 2023) [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Các báo chí mô tả rõ sự việc toàn bộ lớp bị ảnh hưởng nhưng không công bố số sinh viên cụ thể hay tỷ lệ sai lầm của ChatGPT, do đó không chấm được Scale, Probability, Frequency [1] |
