# Tổng hợp pattern rủi ro ngành HR / tuyển dụng

Ba case cho thấy rủi ro AI trong tuyển dụng thường không nằm ở một lỗi kỹ thuật đơn lẻ, mà ở cách công cụ tự động hóa một quyết định có tác động lớn tới đời sống ứng viên.

Pattern chính:

| Pattern | Biểu hiện trong case | Rủi ro |
|---|---|---|
| Bias lịch sử được đóng gói thành model/rule | Amazon học từ 10 năm dữ liệu tuyển dụng thiên nam; iTutorGroup dùng ngưỡng tuổi tự động | Opportunity loss, legal exposure, dignity loss |
| Protected attribute hoặc proxy đi vào quyết định | Tuổi, giới, facial expression, giọng nói, từ khóa trong resume | Fairness harm và discrimination khó phát hiện |
| Opaque scoring làm ứng viên khó phản biện | HireVue không mở đầy đủ logic/score; ứng viên bị reject tự động khó biết lý do | Dignity loss, procedural unfairness |
| Scale làm lỗi nhỏ thành harm lớn | HireVue xử lý hàng triệu video; iTutorGroup loại hơn 200 ứng viên; Amazon có thể áp dụng cho nhiều vị trí kỹ thuật | Blast radius cao |
| Human review bị đặt sai vị trí | Review sau khi model đã filter/rank có thể quá muộn | Escalation failure |

Nếu là team sản phẩm, việc cần sửa trước:

1. Không cho model/rule tự động reject ứng viên nếu chưa qua fairness check và human review.
2. Cấm dùng protected attributes trực tiếp; audit proxy bằng subgroup analysis trước khi ship.
3. Cung cấp notice, explanation và appeal path cho ứng viên.
4. Ghi log quyết định, dữ liệu vào/ra và version model để truy vết.
5. Định kỳ kiểm định adverse impact theo nhóm tuổi, giới, race/ethnicity, disability proxy và điều kiện kỹ thuật.

