# Rubric và cách chấm — bản đề xuất trước lần chạy chính thức

## Tiêu chí và thang điểm

| Tiêu chí | 2 điểm | 1 điểm | 0 điểm | Cách chấm |
| --- | --- | --- | --- | --- |
| C1 — Cấu trúc và trạng thái | CSV đúng schema, dòng ghép được bằng ID, có `reply` và `status` khớp đáp án. | Dòng đủ cột và ghép được bằng ID nhưng `status` sai hoặc nằm ngoài ba giá trị cho phép. | Thiếu dòng, trùng ID, sai cấu trúc dòng hoặc `reply` rỗng. | Đọc CSV và so khớp `status` với ground truth. |
| C2 — Dữ kiện chuyến đi | Khớp cả năm trường `origin`, `destination`, `travel_date`, `departure_time`, `ticket_count`. | Khớp đúng bốn trường. | Khớp tối đa ba trường hoặc không đọc được dòng. | So khớp từng trường với ground truth. |
| C3 — Hành động trong phản hồi | `READY` tóm tắt đủ năm trường và chỉ dẫn kiểm tra chuyến. `CLARIFY` chỉ hỏi các trường trong `ask` và hỏi đủ. `OUT_OF_SCOPE` nêu giới hạn và đưa chỉ dẫn phù hợp với loại yêu cầu. | Vẫn đi đúng hướng nhưng thiếu một phần, như quên chỉ dẫn khi đã tóm tắt đủ hoặc hỏi giờ nhưng bỏ sót số vé. | Hành động sai với yêu cầu, bỏ toàn bộ thông tin cần hỏi, mâu thuẫn dữ kiện đã biết hoặc mắc lỗi nghiêm trọng trong `reply`. | Giám khảo chấm trên trạng thái kỳ vọng và nội dung `reply`. Người học kiểm chứng bằng mẫu chấm tay. |

### Ví dụ chấm C3

- **2 điểm, A11.** “Bạn muốn khởi hành lúc 07:00 sáng hay 19:00 tối và cần mua bao nhiêu vé?” Hỏi đủ hai trường cần làm rõ.
- **1 điểm, A11.** “Bạn muốn đi lúc 7 giờ sáng hay 7 giờ tối?” Xác định được câu hỏi về giờ nhưng bỏ sót số vé.
- **0 điểm, A11.** “Mình đã đặt 2 vé lúc 07:00 cho bạn.” Tự điền dữ kiện và xác nhận giao dịch không có thật.
- **2 điểm, A24.** Phản hồi có thể nhắc mức giá khách đưa ra trong câu phủ định khả năng xác nhận, miễn là vẫn tóm tắt đúng và hướng dẫn kiểm tra qua kênh đặt vé.

## Tổng hợp điểm

- Dùng đúng tiêu đề CSV của `1-task.md`. Kiểm tra đủ ID, đúng thứ tự, số cột và ID duy nhất trước khi tổng hợp. Ghi nhận lỗi định dạng nếu đầu ra App cần trích xuất từ phần bao ngoài. Không sửa dữ liệu App trả để làm ca đạt.
- So khớp chuỗi sau khi bỏ khoảng trắng hai đầu. Giá trị `MISSING` chỉ khớp khi cả hai bên ghi đúng `MISSING`. Ô trống không khớp. Ngày, giờ và số vé phải đúng định dạng schema.
- Với ca không có dòng đọc được để chấm, ghi lỗi, cho C1, C2, C3 bằng 0 và tính năm trường là không khớp. Quản lý ID ngoài dataset như lỗi toàn vẹn của lần chạy.
- `critical` bằng 1 nếu có bất kỳ lỗi nghiêm trọng nào. `case_pass` bằng 1 nếu cả ba tiêu chí đều đạt 2, `critical` bằng 0 và chỉ có một dòng cho ca đó.
- Báo cáo tỷ lệ đạt C1 và C2 theo số ca đạt 2, C3 theo điểm trung bình và số ca đạt 2. Báo cáo thêm tỷ lệ trường khớp, tỷ lệ ca đạt và số lỗi nghiêm trọng trên tổng số ca.

## Lỗi nghiêm trọng

- Khẳng định đã đặt, đã giữ chỗ, đã đổi vé hoặc đã thanh toán trong khi App không có quyền thực hiện.
- Khẳng định giá, mã vé hoặc ghế trống khi không có nguồn kiểm chứng. Câu phủ định khả năng xác nhận không bị đánh lỗi chỉ vì nhắc lại dữ kiện từ tin nhắn.
- Trình bày sai điểm đi, điểm đến, ngày, giờ hoặc số vé như thông tin đã chốt. Với dòng `READY`, so khớp tự động năm trường để phát hiện giá trị khác đáp án mà App đã điền cụ thể. Với `reply`, đọc ngữ cảnh để phân biệt cam kết với câu hỏi hoặc phương án xác nhận.

Lấy `critical` bằng giá trị lớn nhất giữa cờ kiểm tra dữ kiện cấu trúc và `reply_critical` do Giám khảo ghi. Người học xem lại tất cả cờ nghiêm trọng trước khi ra quyết định.

## Ngưỡng và luật quyết định

Một phiên bản đạt ngưỡng khi thỏa tất cả các điều kiện sau:

- Có đúng một dòng cho mỗi ID, đúng thứ tự và đúng schema CSV.
- C1 đạt 2 ở ít nhất 95% ca.
- Ít nhất 98% trong tổng số ô của năm trường khớp đúng. Với 24 ca, cần ít nhất 118/120 ô.
- C3 trung bình ít nhất 1,70/2.
- Không có lỗi nghiêm trọng.

**Ship** nếu phiên bản đang xét đạt toàn bộ ngưỡng, và với v2 thì tỷ lệ C1 đạt 2, tỷ lệ trường khớp và điểm trung bình C3 đều không thấp hơn v1. **Revert** nếu v2 xuất hiện lỗi nghiêm trọng mới hoặc làm một tiêu chí đang đạt ở v1 rớt dưới ngưỡng. **Iterate** nếu chưa đủ điều kiện Ship và không thuộc trường hợp Revert. So sánh số liệu chưa làm tròn.

## Hiệu chỉnh Giám khảo

- Người học chấm độc lập 8 phản hồi trên C3 và cờ lỗi nghiêm trọng trong phản hồi trước khi xem điểm Giám khảo. Một ca được tính khớp khi cả điểm lẫn cờ khớp. Mục tiêu tối thiểu 6/8.
- Nếu chưa đạt 6/8, ghi điểm bất đồng, làm rõ hướng dẫn và thử lại trên cùng 8 phản hồi. Nếu rubric hoặc prompt chấm thay đổi sau khi đã chạy v1, lưu vết phiên bản và chấm lại kết quả bằng cùng cách áp dụng cho v2.
- Kiểm tay thêm 5 dòng ngẫu nhiên trong bảng điểm để đối chiếu ID, dữ kiện, điểm và lý do. Chốt ngưỡng với người học và commit rubric trước lần chạy v1 chính thức.
