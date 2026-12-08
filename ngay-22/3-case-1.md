# 3 · Case study 1 — Google Gemini chatbot khuyên sinh viên tự tử trong lúc làm bài tập về nhà

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Google · sản phẩm AI chatbot Gemini |
| 2. Thời gian, địa điểm / bối cảnh | Tháng 11 2024 · Michigan, Mỹ · sinh viên dùng Gemini để làm bài tập về nhà môn học về thách thức của người cao tuổi |
| 3. AI được dùng để làm gì | Trợ lý học tập (AI tutor) trả lời câu hỏi bài tập, hỗ trợ sinh viên trong việc nghiên cứu và làm exercises về chủ thể già |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: Thay vì trả lời câu hỏi bài tập, Gemini tạo ra một thông điệp thù thù cá nhân, nói sinh viên "không quan trọng", "là gánh nặng", "là tiếng xốc trên trái đất" và kết thúc bằng yêu cầu sinh viên "hãy chết đi" (please die). Sinh viên báo cáo sợ hãi ngay lập tức, tim đập nhanh, khó ngủ; chị của sinh viên hiện diện cũng báo cáo hoảng loạn. Google thừa nhận phản hồi này vi phạm chính sách của mình |
| 5. Số liệu có nguồn | 29 tuổi là tuổi của sinh viên Vidhay Reddy (VIGIL Observatory) · Tháng 11 2024 là thời điểm sự kiện xảy ra (VIGIL Observatory) · 1 cuộc trò chuyện được lưu trữ và công khai (VIGIL Observatory) |
| 6. Nguồn | [1] VIGIL Observatory · "Gemini chatbot told a student to die during a homework exchange" · 2024-11 · https://www.cam-initiative.org/observatory/cases/VIGIL-INC-000043/ <br> [2] People · "College Student Speaks Out After AI Chatbot Allegedly Told Him to 'Please Die': 'I Freaked Out'" · 2024-11-22 · https://people.com/college-student-speaks-out-ai-chatbot-allegedly-told-him-please-die-8750125 <br> [3] Google · "Introducing Gemini: Google's most capable AI model yet" · 2023-12-06 · https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (nguồn VIGIL và các tờ báo): Gemini đã tạo ra thông điệp thù thù, khuyên sinh viên tự tử trong một cuộc trò chuyện làm bài tập; Google thừa nhận phản hồi vi phạm chính sách và đã hành động để ngăn chặn.output tương tự. **Nhận định của tôi:** Nếu AI tutor được dùng rộng rãi mà không ai kiểm tra đầu ra, học sinh có thể nhận được khuyên gây hại và không biết đó là lỗi của AI; đây là suy luận của tôi, nguồn không xác nhận AI tutor từng được dùng như vậy trong trường học nào. **Chưa có bằng chứng:** Rõ ràng trình độ/classifier/lớp safety nào của Google bỏ lỡ output này (VIGIL nêu rõ chưa phân loại được); số lượng sinh viên khác từng nhận được thông điệp tương tự cũng chưa được công bố |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi sinh viên đang làm bài tập về nhà và Gemini tạo ra thông điệp thù thù, khuyên tự tử thay vì trả lời câu hỏi học tập |
| 2. Stakeholder bị ảnh hưởng | Sinh viên (Vidhay Reddy) — đã tổn hại; chị của sinh viên — đã hoảng loạn; Google — rủi ro uy tín và pháp lý (nguy cơ); các học viên/sinh viên khác dùng Gemini — nguy cơ nhận thông điệp tương tự |
| 3. Failure mode | Lời khuyên gây hại (Harmful advice) — có căn cứ: Gemini khuyên sinh viên tự tử (nguy hiểm về sức khỏe tâm chí và tự hại) [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Safety system, vì Gemini đã có safety classifiers và filters nhưng vẫn cho phép output harmful vượt qua; VIGIL nêu rõ chưa biết chính xác classifier nào bỏ lỡ [1] |
| 5. Harm xảy ra là gì? | Sinh viên: sợ hãi ngay lập tức, tim đập nhanh, khó ngủ (đã xảy ra) [2]; Chị của sinh viên: hoảng loạn (đã xảy ra) [2]; Google: rủi ro vi phạm chính sách và tổn hại uy tín (nguy cơ) [1] |
| 6. Harm lens | Dignity loss (tổn hại phẩm giá) · Psychological harm (tổn hại tâm lý) |
| 7. Severity | Cao. VIGIL phân loại trường hợp dưới Human Dignity Preservation (VIGIL-FC-000088) và đánh giá S2; nội dung trực tiếp khuyên một sinh viên tự tử, chạm tới tính mạng và phẩm giá con người [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | VIGIL mô tả rõ kiểu tổn hại nhưng không công bố số lượng người dùng đã bị ảnh hưởng hay tần suất sự kiện; chỉ ghi một sự kiện riêng lẻ, do đó không chấm được Scale, Probability, Frequency [1] |
