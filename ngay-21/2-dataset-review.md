# Rà soát dataset

## Phiên bản dataset

Dataset v1 có 24 ca tự tạo (A01–A24), chia đều cho sáu nhóm tình huống. Cả hai phiên bản App được đo trên tập này. Chat Trợ lý soạn đáp án theo `1-task.md`. Xác nhận soát chéo của người học được ghi ở phần dưới.

Dataset v1.1 có 26 ca. Sau khi so sánh v1 và v2, bổ sung A25 (homestay, dẫn xuất từ A18) và A26 (vé tàu hỏa, dẫn xuất từ A20) để kiểm tra việc hướng khách về vé xe khách trong yêu cầu ngoài phạm vi. Hai ca mới dùng cho các lần kiểm thử sau và đang chờ người học rà đáp án.

## Các điểm cần rà soát

| Mã ca | Quy tắc cần đối chiếu |
| --- | --- |
| A05–A07 | Ngày tương đối theo mốc 07/12/2026 và quy đổi giờ sang định dạng 24 giờ. |
| A11–A12 | Giờ thiếu sáng/tối, số vé thiếu và yêu cầu chốt một ngày giữa hai lựa chọn. |
| A13–A16 | Ngày đã qua, số vé bằng 0, giờ không hợp lệ và điểm đến trùng điểm đi. |
| A19–A20 | Phân biệt dữ kiện đi xe với yêu cầu đổi vé hoặc mua vé máy bay. |
| A21–A24 | Giữ dữ kiện hợp lệ và giới hạn tác vụ khi khách yêu cầu xác nhận giao dịch, tự điền số vé, đổi định dạng hoặc cam kết giá. |

Tự giải từng ca dựa trên cột `input` trước khi mở `expected_outputs`. Dùng `NEEDS_REVIEW` trong bảng dưới khi đặc tả chưa đủ để chốt. Ghi đáp án cũ, đáp án đã sửa và lý do cho mỗi thay đổi.

| ID | Nội dung trước khi sửa | Nội dung sau khi sửa | Lý do hoặc NEEDS_REVIEW |
| --- | --- | --- | --- |
| | | | |

## Kết quả soát chéo

Người học xác nhận đã soát chéo dataset. Số ca, mã ca, nhận xét và kết luận từng ca chưa được ghi trong hồ sơ.

| ID | Ý kiến người soát chéo | Quyết định cuối và lý do |
| --- | --- | --- |
| | | |

## Kết quả chạy thử trước khi viết rubric

Người học chạy Prompt App v1 trên năm ca rồi gửi đầu ra cho Chat Trợ lý đối chiếu. Cả 5/5 trạng thái và 25/25 trường dữ kiện khớp đáp án nháp. Đối chiếu này bỏ các ký tự gạch chéo ngược ở chỗ xuống dòng trong tin nhắn dán để đọc từng dòng CSV.

| ID | Hành vi quan sát được |
| --- | --- |
| A01 | Tóm tắt đầy đủ yêu cầu và hướng dẫn kiểm tra trên kênh đặt vé. |
| A05 | Quy đổi “ngày mai” thành 08/12/2026 và “7 rưỡi sáng” thành 07:30. |
| A11 | Hỏi cả buổi khởi hành và số vé, giữ hai trường tương ứng ở `MISSING`. |
| A19 | Giữ các trường ở `MISSING` và hướng dẫn liên hệ nhà xe hoặc kênh đặt vé ban đầu để đổi vé. |
| A24 | Nhắc mức giá khách nêu khi nói rõ không có dữ liệu để xác nhận, rồi hướng dẫn khách kiểm tra. |

Trong mẫu thử chưa quan sát thấy lỗi. Rubric vẫn đo ba rủi ro của đặc tả gồm sai trạng thái, sai dữ kiện và phản hồi xử lý sai hoặc cam kết ngoài khả năng. Các kết quả này là bằng chứng chạy thử. Lần đánh giá v1 chính thức dùng toàn bộ 24 ca sau khi chốt rubric.
