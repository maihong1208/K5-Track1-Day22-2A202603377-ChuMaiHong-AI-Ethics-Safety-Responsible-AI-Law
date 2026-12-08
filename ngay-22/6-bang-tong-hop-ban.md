# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: **5**
- Thành viên và ngành: **Chu Mai Hồng — Giáo dục / AI tutor; Võ Thị Phương Nhung — HR / Tuyển dụng; Phạm Việt Hưng — HR / Tuyển dụng**

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Chu Mai Hồng) | Cao | Dignity loss (tổn hại phẩm giá) · Opportunity loss (mất cơ hội) | Safety system / Giao diện (giả thuyết: nguồn không công bố kiến trúc hệ thống) | Giáo viên review trước khi công bố điểm hoặc phản hồi học sinh |
| HR / tuyển dụng (Võ Thị Phương Nhung, Phạm Việt Hưng) | Cao | Dignity loss (tổn hại phẩm giá) · Opportunity loss (mất cơ hội việc làm) | Model và dữ liệu huấn luyện (giả thuyết: nguồn không công bố chi tiết mô hình) | Recruiter review lại danh sách ứng viên trước khi quyết định phỏng vấn |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả 2 ngành đều Cao: Giáo dục ảnh hưởng trực tiếp điểm số, học bổng, khả năng tốt nghiệp; HR ảnh hưởng trực tiếp cơ hội việc làm | Google Gemini khuyên sinh viên tự tử (Chu Mai Hồng — Giáo dục); Amazon lọc CV thiên lệch (Võ Thị Phương Nhung — HR) |
| Harm nào hay lặp lại? | Dignity loss (tổn hại phẩm giá) và Opportunity loss (mất cơ hội) lặp lại ở cả 2 ngành | Google Gemini (Chu Mai Hồng — Giáo dục); Amazon lọc CV thiên lệch (Võ Thị Phương Nhung — HR) |
| Layer nào hay bắt đầu lỗi? | Safety system và Model/dữ liệu huấn luyện hay bắt đầu lỗi nhất, nhưng phần lớn chỉ là giả thuyết vì nguồn không công bố kiến trúc | Google Gemini (Chu Mai Hồng — Giáo dục, lớp Safety system là giả thuyết); Amazon lọc CV (Võ Thị Phương Nhung — HR, lớp Model là giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Cả 2 ngành đều cần human-in-the-loop chặt, đặc biệt là Giáo dục (học sinh không thể phản đối quyết định AI) | Texas A&M ChatGPT sai chấm toàn bộ lớp (Chu Mai Hồng — Giáo dục, không có con người kiểm tra lại); Amazon lọc CV (Võ Thị Phương Nhung — HR, recruiter không biết danh sách đã lệch) |
