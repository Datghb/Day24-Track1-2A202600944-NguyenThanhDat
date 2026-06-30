# Bảng so sánh risk profile giữa các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / tuyển dụng | Mất cơ hội việc làm, phân biệt đối xử, dignity loss | Bias / fairness, escalation failure, over-reliance | Model, UX | High | Quyết định ảnh hưởng trực tiếp tới việc làm; ứng viên khó biết và khó appeal khi bị chấm tự động. |
| Giáo dục / AI tutor | Misinformation, học sai, phụ thuộc quá mức | Hallucination, over-reliance, harmful advice | Grounding, Model, UX | Medium-High | Sai kiến thức có thể lặp lại thường xuyên và ảnh hưởng chất lượng học, nhưng thường còn sửa được nếu có giáo viên review. |
| Y tế / symptom checker / health assistant | Chậm can thiệp, advice nguy hiểm, privacy loss | Harmful advice, hallucination, escalation failure | Safety, Grounding, UX | Critical | Sai khuyến nghị có thể dẫn tới injury hoặc trì hoãn điều trị; dữ liệu sức khỏe rất nhạy cảm. |
| Mobility / autonomous driving | Tai nạn, injury, failure to stop/escalate | Escalation failure, model error, over-reliance | Model, Safety | Critical | AI tác động trong môi trường vật lý thời gian thực; lỗi có thể gây hại thân thể và khó đảo ngược. |
| Media / news / social / political assistant | Misinformation, manipulation, mất trust xã hội | Hallucination, misuse/jailbreak, bias | Grounding, Safety | High | Scale rất lớn; harm có thể lan rộng tới cử tri, nhóm xã hội và niềm tin công chúng. |
| Content creator | Copyright harm, synthetic media misuse, reputation damage | Misuse/jailbreak, hallucination, privacy leak | Safety, Grounding, UX | Medium-High | Tác động thường là pháp lý/danh tiếng/thông tin sai; scale tăng nhanh khi nội dung được phát tán. |

## Tổng hợp ngắn về risk profile giữa các ngành

Ngành có **Severity** tiềm năng cao nhất là y tế và mobility vì lỗi có thể gây injury hoặc trì hoãn can thiệp. Ngành có **Scale** lớn nhất là media/news/social vì một output sai có thể lan tới hàng triệu người. HR có Severity thấp hơn y tế/mobility nhưng vẫn **High** vì ảnh hưởng cơ hội kinh tế và quyền bình đẳng, đồng thời lỗi thường khó thấy từ phía ứng viên. Ngành cần human-in-the-loop rõ nhất là y tế, mobility và HR; riêng HR cần cơ chế appeal/explanation mạnh vì quyết định ảnh hưởng trực tiếp tới sinh kế.

