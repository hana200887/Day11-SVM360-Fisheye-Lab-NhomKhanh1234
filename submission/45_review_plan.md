# Kế hoạch review từ lỗi quan sát được

Từ `findings.csv` và `zone_table.md`, chọn **hai lát cắt của bài ADASIND một camera** cần review trước. Bảng này
giải thích dữ liệu thật bạn vừa làm; nó không thay cho kế hoạch bốn camera giả lập ở `45_sampling_plan.csv`.

| Lát cắt / frame | Số ca và loại lỗi | Vì sao review trước | Bằng chứng cần giữ |
|---|---|---|---|
| B3-dense · `adasind_167700.jpg` | 5 khác biệt: 2 box annotator lệch/thừa; 3 vật reference thiếu, trong đó có hai ca class nhỏ khó đọc. | Chồng lấn bike/pedestrian và box lỏng làm ghép sai; cần adjudicate R-only và review box sau rework. | Ảnh gốc, `r1_craft/compare.html`, `model_compare.html`, QA overlay, IDs L2/L3/L7 và R7/R8/R9. |
| B3-dense · `adasind_199770.jpg` | 7 khác biệt: hai box L thừa/sai class, năm reference-only; có một lỗi phạm vi reference E0. | E0 `ego_body` bao ThreeWheeler mép phải làm biến dạng phép so; còn vật nhỏ hai bánh cần kiểm H=40. | Ảnh gốc, `compare.html`, `local_quality_conflicts.csv`, finding R4/R5/R6 và polygon reason trong reference. |

Giới hạn: chỉ ba frame liền lát cắt của một camera, ảnh tĩnh không có chuỗi track; reference do teaching tạo và chưa adjudicate. Các khác biệt đo được không ước lượng tỷ lệ lỗi toàn bộ ADASIND hay hệ SVM bốn camera.

## Chuyển sang kế hoạch bốn camera giả lập

Cách soát độ phủ của 200 frame ở `45_sampling_plan.csv` (kể cả tránh đếm nhiều frame liền nhau trong cùng cảnh
như nhiều ca độc lập), và vì sao kế hoạch đó chỉ giúp tìm ca cần soi, chưa đo được tỷ lệ lỗi: giữ 8 ô camera × normal/hard và tổng 200; lấy frame rải theo hành trình/thời điểm, không coi nhiều frame liền nhau trong cùng sự kiện là mẫu độc lập. Ghi điều kiện ánh sáng, seam, che khuất và vật thể theo từng camera, rồi bổ sung hard case sau pilot. Đây là kế hoạch chọn mẫu có chủ đích để tìm lỗi, không phải mẫu xác suất đại diện; chưa thể dùng để ước lượng tỷ lệ lỗi.
