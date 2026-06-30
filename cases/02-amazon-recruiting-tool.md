# Case 02 - Amazon AI recruiting tool thiên lệch giới

## Brief Case

| Field | Nội dung |
|---|---|
| Tên case | Amazon experimental AI recruiting tool |
| Ngành | HR / tuyển dụng |
| Tổ chức / sản phẩm | Amazon; công cụ nội bộ chấm/ranking resume |
| Use case AI | Review resume và đề xuất ứng viên cho các vị trí kỹ thuật, với mục tiêu tự động hóa tìm kiếm nhân tài. |
| Thời điểm | Xây dựng từ 2014; phát hiện vấn đề khoảng 2015; dừng sử dụng vào đầu 2017; Reuters đưa tin ngày 2018-10-10. |
| Case xảy ra chuyện gì? | Công cụ học từ dữ liệu tuyển dụng quá khứ trong khoảng 10 năm, vốn phản ánh ngành kỹ thuật nam chiếm đa số. Hệ thống học cách hạ điểm resume có tín hiệu liên quan đến nữ, ví dụ từ "women's", và Amazon không đảm bảo đã loại bỏ hết proxy bias nên dừng công cụ. |
| Stakeholder bị ảnh hưởng | Ứng viên nữ và nhóm bị underrepresented trong tech; hiring team; Amazon. |
| Số liệu chính | Dữ liệu huấn luyện dựa trên khoảng 10 năm resume/quyết định tuyển dụng; công cụ được phát triển từ 2014 đến đầu 2017. |
| Trích nguồn ngắn | Privacy International tóm tắt từ Reuters rằng công cụ dùng dữ liệu tuyển dụng 10 năm và học pattern ưu tiên ứng viên nam. |
| Nguồn 1 | Reuters qua Open Casebook, Jeffrey Dastin, "Amazon scraps secret AI recruiting tool that showed bias against women", 2018-10-10: https://opencasebook.org/casebooks/1539-regulating-digital-technology-hls-1l-reading-group-fall-2020/resources/4.2-jeffrey-dastin-amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women-reuters-october-10-2018/ |
| Nguồn 2 | Privacy International, "After three years, Amazon stopped using an AI-based hiring tool that discriminated against women", 2018-10-10: https://privacyinternational.org/examples/3085/after-three-years-amazon-stopped-using-ai-based-hiring-tool-discriminated-against |
| Ghi chú độ tin cậy | Reuters là nguồn báo chí chất lượng cao dựa trên người biết việc; Privacy International là nguồn phụ tóm tắt và dẫn lại Reuters. Không có court/regulator filing vì đây là công cụ nội bộ bị dừng. |

## Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Model học từ dữ liệu tuyển dụng lịch sử | Ứng viên nữ trong nhóm kỹ thuật | Bias / fairness | Model | Resume của ứng viên nữ bị hạ điểm, làm giảm cơ hội được phỏng vấn | Opportunity loss | High | High | High | High | Dữ liệu quá khứ chứa bias ngành tech; model có thể học proxy thay vì năng lực thật. |
| Cố sửa bằng cách neutralize một số từ khóa | Ứng viên có tín hiệu proxy khác | Over-reliance | Model | Bias còn sót qua proxy khác mà team không phát hiện | Opportunity loss | High | High | Medium | Medium | Xóa vài feature trực tiếp không đảm bảo loại bỏ tương quan ẩn. |
| Hiring team dùng ranking như tín hiệu đáng tin | Ứng viên bị xếp thấp | Over-reliance | UX | Recruiter có thể ít xem xét kỹ hồ sơ bị model đánh giá thấp | Dignity loss | Medium | High | Medium | Medium | Điểm/ranking tự động dễ tạo authority bias nếu không có kiểm định fairness và human review. |
