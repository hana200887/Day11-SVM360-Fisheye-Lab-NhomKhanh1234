# Zone table (slice của bạn)

Lệnh `python3 lab11.py model` tự ghi bảng số (cùng cách đếm với `r1_craft/compare.md` và `model_compare.md`); chạy lại lệnh sẽ cập nhật bảng và giữ nguyên phần nhận xét. Bạn chỉ viết mục Nhận xét.

| Zone | n_ref | L missing | L spurious | M missing (`LR_noM` + `R_only`) | M thừa (`LM_noR` + `M_only`) | Lỗi L chính (`what`) |
|---|---:|---:|---:|---:|---:|---|
| center | 9 | 4 | 3 | 2 | 3 | MISSING (3) |
| mid | 7 | 5 | 2 | 3 | 4 | MISSING (5) |
| edge | 4 | 2 | 0 | 4 | 3 | MISSING (2) |

## Nhận xét

- L thiếu nhiều nhất ở `mid` (5 missing, 2 spurious); model thiếu nhiều nhất ở `edge` (4 missing, 3 thừa). Lỗi L chính ở `mid` là MISSING (5), còn ở `edge` là MISSING (2). C0 có cùng kiểu yếu ở edge/center nhưng thuộc ảnh và vòng calibration riêng.
- Ở `adasind_167700.jpg`, box L rộng/lệch quanh xe đạp chở hàng và Pedestrian áo xanh làm matcher bỏ lỡ các cặp mà R/M cùng thấy; vật nhỏ và chồng lấn tạo ca chưa phân xử. Ở `adasind_199770.jpg`, reference đặt polygon `ego_body` lên ThreeWheeler sát mép phải (R07), nên các số vùng phải đọc kèm finding E0. Đây chỉ là ba frame từ một camera và teaching reference chưa adjudicate; không suy rộng ra bốn camera hay tỷ lệ lỗi vận hành.
