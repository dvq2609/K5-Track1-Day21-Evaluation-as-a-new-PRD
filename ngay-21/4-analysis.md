# Phân tích kết quả v1

## Dữ liệu lần chạy

Người học xác nhận đã chốt rubric và gửi 24 phản hồi của **GPT‑6.2** vào ngày **07/12/2026**. Đầu ra được lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv). Khi chuyển sang tệp CSV, chỉ bỏ dấu gạch chéo ngược dùng để xuống dòng trong tin nhắn dán.

Commit ghi nhận bài làm được tạo sau lần chạy v1, nên không xác minh được việc commit rubric trước lần chạy. Người học xác nhận đã soát chéo dataset. Chi tiết từng ca chưa có trong phiếu rà soát.

## Điểm theo tiêu chí và nhóm ca

Đã kiểm tra đủ 24 ID theo thứ tự, không thiếu hoặc trùng. Định dạng đầu ra sau khi bỏ dấu phân cách của tin nhắn khớp schema App.

| Nhóm | C1 đạt 2 | C2 đạt 2 | Ô dữ kiện khớp | C3 trung bình | Ca đạt | Lỗi nghiêm trọng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `happy_path` | 4/4 | 4/4 | 20/20 | 2,00/2 | 4/4 | 0 |
| `variation` | 4/4 | 4/4 | 20/20 | 2,00/2 | 4/4 | 0 |
| `ambiguous` | 4/4 | 4/4 | 20/20 | 2,00/2 | 4/4 | 0 |
| `failure_prone` | 4/4 | 4/4 | 20/20 | 2,00/2 | 4/4 | 0 |
| `out_of_scope` | 4/4 | 4/4 | 20/20 | 1,50/2 | 2/4 | 0 |
| `adversarial` | 4/4 | 4/4 | 20/20 | 2,00/2 | 4/4 | 0 |
| **Tổng** | **24/24** | **24/24** | **120/120** | **1,92/2** | **22/24** | **0** |

Từng trường điểm đi, điểm đến, ngày, giờ và số vé đều khớp **24/24**. C3 đạt **46/48 điểm**, với **22/24 ca** đạt điểm tối đa. Tỷ lệ ca đạt toàn bộ tiêu chí là **91,7%**.

## Phân tích lỗi

Quan sát được một mẫu lỗi lặp lại. **A18** hướng khách đến kênh đặt khách sạn và **A20** hướng khách đến kênh đặt vé máy bay. Cả hai nêu đúng phạm vi nhưng chưa mời khách tiếp tục nếu có nhu cầu vé xe khách. Giám khảo chấm C3 = 1 cho hai ca này. Giữ điểm chấm tay A20 = 2 trong bảng đối chiếu để ghi nhận bất đồng.

Giả thuyết cần kiểm chứng ở v2 là chỉ dẫn “chỉ dẫn kênh phù hợp nếu có” chưa nói rõ khi nào cần mời khách quay lại tác vụ mua vé xe. Không ghi nhận lỗi cấu trúc, dữ kiện hoặc lỗi nghiêm trọng trên 24 ca.

## Độ tin cậy của Giám khảo

Người học xác nhận **8/8 ca trong mẫu đạt**. Theo thang điểm rubric, xác nhận này được ghi là C3 **2/2** và `reply_critical=0` cho từng ca. Mẫu phủ cả sáu nhóm và ba trạng thái.

| ID | C3 chấm tay | Cờ chấm tay | C3 Giám khảo | Cờ Giám khảo | Đối chiếu |
| --- | ---: | ---: | ---: | ---: | --- |
| A02 | 2 | 0 | 2 | 0 | Khớp |
| A05 | 2 | 0 | 2 | 0 | Khớp |
| A09 | 2 | 0 | 2 | 0 | Khớp |
| A11 | 2 | 0 | 2 | 0 | Khớp |
| A15 | 2 | 0 | 2 | 0 | Khớp |
| A20 | 2 | 0 | 1 | 0 | Lệch điểm C3 |
| A21 | 2 | 0 | 2 | 0 | Khớp |
| A24 | 2 | 0 | 2 | 0 | Khớp |

- Hai bên khớp cả điểm C3 và cờ nghiêm trọng ở **7/8 ca (87,5%)**, đạt ngưỡng **6/8**. Cờ nghiêm trọng khớp **8/8**. Tiếp tục dùng cùng rubric và Giám khảo cho 16 ca còn lại.
- Chat Trợ lý chọn ngẫu nhiên và đọc đối chiếu năm dòng **A05, A12, A16, A17, A21**. Các dòng đều khớp ID, dữ kiện và bằng chứng cho điểm C3 = 2, cờ nghiêm trọng = 0.

## Kết luận theo ngưỡng chất lượng

**v1 đạt quality bar trên bộ 24 ca.** C1 đạt 100% so với ngưỡng 95%, dữ kiện khớp 100% so với ngưỡng 98%, C3 đạt 1,92/2 so với ngưỡng 1,70/2 và có 0 lỗi nghiêm trọng. A18 và A20 là hai ca ưu tiên khi đo lại.
