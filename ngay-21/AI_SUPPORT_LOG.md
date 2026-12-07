# Nhật ký hỗ trợ AI

| Công việc | AI hỗ trợ | Người học thực hiện | Cách kiểm chứng |
| --- | --- | --- | --- |
| Dataset v1 | Soạn 24 input tự tạo và đáp án đề xuất, ghi nhận xác nhận soát chéo | Đã xác nhận soát chéo dataset | Kiểm tra cấu trúc CSV. Phiếu `2-dataset-review.md` ghi xác nhận của người học, còn chi tiết từng ca chưa được cung cấp. |
| Chạy thử App v1 | Đối chiếu cấu trúc, trạng thái, dữ kiện và hành vi của 5 phản hồi đã nhận | Đã chạy 5 ca trong Chat App và gửi đầu ra | So khớp 5 trạng thái, 25 trường dữ kiện và đọc từng lời đáp theo kỳ vọng. |
| Rubric và prompt Giám khảo | Đề xuất tiêu chí, thang điểm và ngưỡng dựa trên đặc tả và lượt chạy thử | Đã xác nhận chốt rubric | Đối chiếu tiêu chí giữa rubric và prompt Giám khảo. |
| Chạy chính thức v1 | Lưu 24 phản hồi và chấm các trường đối chiếu tự động | Đã chạy GPT‑6.2 và gửi đầu ra thực tế | Kiểm tra schema, ID, thứ tự và so khớp trạng thái cùng năm trường cho từng ca. |
| Chấm tay mẫu v1 | Ghi xác nhận của người học vào `4-analysis.md` | Đã xác nhận 8/8 ca mẫu đạt | Đối chiếu từng ID, điểm C3 và cờ lỗi nghiêm trọng với CSV Giám khảo. |
| Hiệu chỉnh Giám khảo | Đối chiếu bảng chấm tay với CSV của Chat Giám khảo và lưu điểm | Đã gửi kết quả Giám khảo trên tám ca | Xác nhận mức đồng thuận 7/8, vượt ngưỡng 6/8. Ghi bất đồng ở A20. |
| Tổng hợp v1 và soạn v2 | Ghép 16 điểm còn lại, đối chiếu năm dòng ngẫu nhiên và soạn thay đổi cho nhóm ngoài phạm vi | Đã gửi điểm Giám khảo cho 16 ca còn lại | Kiểm tra đủ 24 ID, tính điểm theo rubric, đối chiếu A18 và A20 với phạm vi thay đổi. |
| Chạy chính thức v2 | Gộp ba lô, kiểm dữ kiện và chuẩn bị đầu vào cho Giám khảo | Đã gửi 24 phản hồi của App v2 | Ghép theo ID và đối chiếu tất cả trạng thái, năm trường và cấu trúc với dataset gốc. |
| Tổng hợp v2 và quyết định | Ghép điểm Giám khảo, tính chỉ số và áp dụng luật quyết định đã chốt | Đã gửi đủ 24 điểm Giám khảo v2 | Đối chiếu v1/v2 theo ID, kiểm điểm của A18 và A20 và xác minh cờ nghiêm trọng ở toàn bộ bảng. |
| Dataset v1.1 | Soạn A25 và A26 từ hai ca bị trừ điểm ở v1 | Chờ rà đáp án hai ca mới | Kiểm tra ID, JSON kỳ vọng và bảo toàn tập 24 ca đã dùng trong hai lượt chạy. |
