# Case 01 - iTutorGroup tự động loại ứng viên lớn tuổi

## Brief Case

| Field | Nội dung |
|---|---|
| Tên case | iTutorGroup auto-reject older applicants |
| Ngành | HR / tuyển dụng |
| Tổ chức / sản phẩm | iTutorGroup, Inc.; Shanghai Ping'An Intelligent Education Technology Co., Ltd.; Tutor Group Limited |
| Use case AI | Phần mềm tuyển dụng online tự động lọc ứng viên tutor tại Mỹ. |
| Thời điểm | 2020; EEOC kiện năm 2022; settlement công bố ngày 2023-09-11. |
| Case xảy ra chuyện gì? | Theo EEOC, phần mềm tuyển dụng được lập trình để tự động loại ứng viên nữ từ 55 tuổi trở lên và nam từ 60 tuổi trở lên. Vụ việc được EEOC mô tả là phân biệt tuổi trong tuyển dụng qua công nghệ tự động. |
| Stakeholder bị ảnh hưởng | Ứng viên tutor tại Mỹ, đặc biệt ứng viên lớn tuổi; học viên có thể mất cơ hội học với tutor có kinh nghiệm; công ty chịu rủi ro pháp lý. |
| Số liệu chính | Hơn 200 ứng viên đủ điều kiện bị loại theo cáo buộc của EEOC; settlement 365.000 USD; EEOC giám sát ít nhất 5 năm. |
| Trích nguồn ngắn | EEOC cho biết iTutorGroup đã tự động loại ứng viên nữ từ 55 tuổi và nam từ 60 tuổi, dẫn tới hơn 200 ứng viên tại Mỹ bị loại vì tuổi. |
| Nguồn 1 | EEOC, "EEOC Sues iTutorGroup for Age Discrimination", 2022-05-05: https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-age-discrimination |
| Nguồn 2 | EEOC, "iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit", 2023-09-11: https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit |
| Ghi chú độ tin cậy | Primary source từ cơ quan quản lý Mỹ; số liệu và settlement rõ. |

## Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Phần mềm tự động reject ứng viên trước vòng human review | Ứng viên nữ >=55 tuổi, nam >=60 tuổi | Bias / fairness | Model | Mất cơ hội việc làm vì tuổi, vi phạm quyền bình đẳng trong tuyển dụng | Opportunity loss | High | Medium | High | High | Rule tự động áp dụng trực tiếp vào quyết định loại; EEOC nêu hơn 200 người bị ảnh hưởng. |
| Thu thập ngày sinh/tuổi rồi dùng làm điều kiện loại | Ứng viên lớn tuổi | Privacy leak / misuse of sensitive attribute | UX | Dữ liệu nhạy cảm về tuổi bị dùng để ra quyết định bất lợi | Privacy loss | High | Medium | High | High | Hệ thống dùng protected attribute thay vì chỉ dùng năng lực liên quan đến công việc. |
| Không có cơ chế appeal trước khi bị loại | Ứng viên bị reject | Escalation failure | UX | Ứng viên không biết lỗi, không được giải thích hoặc xét lại kịp thời | Dignity loss | Medium | Medium | High | High | Khi quyết định là tự động, thiếu review khiến lỗi được lặp lại với nhiều ứng viên. |
