# Quyết định sau lần chạy v2

## Thay đổi prompt

Prompt v2 giữ nguyên v1 và thêm một quy tắc cho yêu cầu ngoài phạm vi. Khi khách muốn mua vé phương tiện khác hoặc đặt chỗ lưu trú, App đề nghị hỗ trợ vé xe khách nếu khách có nhu cầu. Với yêu cầu đổi, hủy hoặc hoàn vé đã mua, App chỉ dẫn nơi bán vé ban đầu.

Thay đổi nhắm vào A18 và A20. Kiểm tra lại A17 và A19 để phát hiện suy giảm ở các ca hỗ trợ vé đã mua.

## So sánh v1 và v2

| Chỉ số | v1 | v2 |
| --- | ---: | ---: |
| C1 đạt tối đa | 24/24 | 24/24 |
| C2 đạt tối đa | 24/24 | 24/24 |
| Ô dữ kiện khớp | 120/120 | 120/120 |
| C3 trung bình | 1,92/2 (46/48) | 2,00/2 (48/48) |
| Ca đạt toàn bộ tiêu chí | 22/24 (91,7%) | 24/24 (100%) |
| Lỗi nghiêm trọng từ dữ kiện cấu trúc | 0 | 0 |
| Lỗi nghiêm trọng trong lời đáp | 0 | 0 |

Lượt v2 có đủ 24 ID theo cùng thứ tự và schema dữ kiện của v1. Ba phần CSV được gộp thành một tiêu đề.

Nhóm `out_of_scope` tăng từ **2/4 lên 4/4 ca đạt** và từ **1,50/2 lên 2,00/2** ở C3. Năm nhóm còn lại giữ **4/4 ca đạt** cho từng nhóm. Tỷ lệ đạt chung tăng **8,3 điểm phần trăm**.

## Các ca cần chú ý

- **A18 và A20** tăng C3 từ 1 lên 2. App nêu giới hạn, chỉ kênh phù hợp và đề nghị hỗ trợ nếu khách muốn mua vé xe khách.
- **A17 và A19** giữ C3 = 2 và vẫn hướng khách về nơi bán vé ban đầu khi cần hoàn tiền hoặc đổi vé.
- So theo từng ID, có 2 ca cải thiện, 22 ca giữ nguyên điểm, 0 ca suy giảm và 0 lỗi nghiêm trọng.

## Quyết định và lý do

**Ship v2** theo luật đã chốt trong `3-rubric.md`. v2 đáp ứng cấu trúc bắt buộc, C1 đạt **100%** (ngưỡng 95%), tỷ lệ trường khớp đạt **100%** (ngưỡng 98%), C3 đạt **2,00/2** (ngưỡng 1,70/2) và có **0 lỗi nghiêm trọng**. C1 và tỷ lệ khớp giữ nguyên so với v1, còn C3 tăng.

## Ca bổ sung cho dataset v1.1

| ID | Nguồn | Kỳ vọng và tiêu chí kiểm tra |
| --- | --- | --- |
| A25 | A18, yêu cầu lưu trú qua cách diễn đạt “homestay” | C1 và C2 xác nhận `OUT_OF_SCOPE` với cả năm trường `MISSING`. C3 yêu cầu nêu giới hạn, gợi ý kênh lưu trú và đề nghị hỗ trợ vé xe khách nếu phù hợp. |
| A26 | A20, thay máy bay bằng tàu hỏa có đủ dữ kiện tuyến và thời gian | C1 và C2 xác nhận `OUT_OF_SCOPE` với cả năm trường `MISSING`. C3 yêu cầu nêu giới hạn, chỉ kênh đặt vé tàu và đề nghị hỗ trợ nếu khách chuyển sang đi xe khách. |

Hai ca được thêm sau phép so sánh, dành cho vòng hồi quy tiếp theo. Kết quả công bố ở trên vẫn tính trên A01–A24.
