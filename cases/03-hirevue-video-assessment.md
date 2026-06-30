# Case 03 - HireVue video interview/facial analysis

## Brief Case

| Field | Nội dung |
|---|---|
| Tên case | HireVue facial analysis in video interviews |
| Ngành | HR / tuyển dụng |
| Tổ chức / sản phẩm | HireVue video-based and game-based pre-employment assessments |
| Use case AI | Phân tích video phỏng vấn, ngôn ngữ, giọng nói, hành vi và trước đây cả biểu cảm khuôn mặt để đánh giá ứng viên. |
| Thời điểm | EPIC nộp complaint FTC ngày 2019-11-06; HireVue dừng facial analysis ngày 2021-01-12. |
| Case xảy ra chuyện gì? | EPIC cáo buộc HireVue dùng thuật toán opaque và facial recognition/facial analysis trong đánh giá tuyển dụng, có claim quá mức về khả năng đo cognitive ability, psychological traits, emotional intelligence và social aptitudes. Sau phản ứng công chúng và complaint, HireVue dừng dùng facial analysis nhưng vẫn tiếp tục phân tích speech/intonation/behavior. |
| Stakeholder bị ảnh hưởng | Ứng viên bị chấm qua video; nhóm có accent, disability, điều kiện internet kém; nhà tuyển dụng dùng output; vendor chịu scrutiny. |
| Số liệu chính | EPIC nêu HireVue thu "tens of thousands of data points" từ mỗi video interview; 10%-30% điểm từng dựa trên facial expressions; WIRED cho biết khoảng 700 công ty dùng công nghệ HireVue và hơn 6 triệu video được screen trong năm trước bài viết. |
| Trích nguồn ngắn | EPIC nói 10%-30% score dựa trên facial expressions; WIRED ghi HireVue có khoảng 700 công ty khách hàng và đã screen hơn 6 triệu video trong năm trước. |
| Nguồn 1 | EPIC, "In re HireVue", 2019-11-06: https://epic.org/documents/in-re-hirevue/ |
| Nguồn 2 | WIRED, "Job Screening Service Halts Facial Analysis of Applicants", 2021-01-12: https://www.wired.com/story/job-screening-service-halts-facial-analysis-applicants/ |
| Nguồn 3 | EPIC, "HireVue, Facing FTC Complaint From EPIC, Halts Use of Facial Recognition", 2021-01-12: https://epic.org/hirevue-facing-ftc-complaint-from-epic-halts-use-of-facial-recognition/ |
| Ghi chú độ tin cậy | EPIC là advocacy/complaint source nên cần đọc như cáo buộc; WIRED là secondary source có phỏng vấn và số liệu từ HireVue. |

## Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Ứng viên trả lời video và bị phân tích facial expression | Ứng viên có disability, neurodiversity, khác biệt văn hóa, accent hoặc camera kém | Bias / fairness | Model | Ứng viên bị đánh giá thấp vì tín hiệu không liên quan đến năng lực công việc | Opportunity loss | High | High | Medium | High | Facial/speech cues dễ là proxy cho nhóm xã hội, điều kiện kỹ thuật hoặc disability. |
| Thu thập nhiều data point sinh trắc/hành vi | Tất cả ứng viên qua video assessment | Privacy leak | UX | Mất quyền kiểm soát dữ liệu nhạy cảm, ứng viên không hiểu dữ liệu nào được dùng để chấm | Privacy loss | High | High | High | High | EPIC mô tả hệ thống thu hàng chục nghìn data point từ mỗi video; ứng viên khó từ chối khi cần việc. |
| Thuật toán proprietary không mở score/logic/training data cho ứng viên | Ứng viên bị loại | Escalation failure | UX | Không có giải thích đủ rõ để phản biện, appeal hoặc sửa lỗi | Dignity loss | Medium | High | High | High | Opacity làm giảm procedural fairness dù quyết định ảnh hưởng trực tiếp tới cơ hội việc làm. |
| Employer tin vào claim đo trait tâm lý qua video | Nhà tuyển dụng và ứng viên | Over-reliance | Safety | Quyết định tuyển dụng dựa trên inference khó kiểm chứng | Opportunity loss | High | Medium | Medium | Medium | Expert được WIRED trích dẫn nghi ngờ khả năng suy ra job performance từ video/audio/text tự động. |
