# Rework delta

| zone | matched before | matched after | missing before | missing after | spurious before | spurious after |
|---|---:|---:|---:|---:|---:|---:|
| center | 5 | 5 | 4 | 4 | 3 | 2 |
| mid | 2 | 3 | 5 | 4 | 2 | 2 |
| edge | 2 | 2 | 2 | 2 | 0 | 0 |

## Findings action=rework
- adasind_167700.jpg L2 SPURIOUS: đã sửa
- adasind_167700.jpg L3 SPURIOUS: đã sửa
- adasind_167700.jpg L7 SPURIOUS: đã sửa
- adasind_199770.jpg L4 SPURIOUS: đã sửa
- adasind_199770.jpg R3+M10 MISSING: đã sửa


## Giải thích thay đổi và provenance

Từ ZIP CVAT Job #13 của bản khóa vòng 1, tôi sửa ba box L2/L3/L7 tại `adasind_167700.jpg` theo phần vật nhìn thấy (R02), xóa box Pedestrian L4 trùng người lái trong Bike tại `adasind_199770.jpg` (R03), và thêm Pedestrian áo đỏ nhìn thấy ở cùng ảnh (R01). Bản import cuối được CVAT báo `Finished` lúc 20:17 ngày 29/09/2026; export Job #13 sau import cũng `Finished`. So theo tập hợp từng shape, 25/25 hình học và attribute của ZIP xuất lại khớp ZIP đã đưa vào (bỏ qua thứ tự và trường `source`). Bản CVAT xuất lại khóa với mã `5BA3-3E33`; lock vòng 1 `812E-DD43` vẫn giữ.

Vòng 2 tăng `mid` matched 2→3, giảm missing 5→4 và giảm `center` spurious 3→2. Các zone còn lại không đổi. Đây là phép so với teaching reference của ba frame, chưa phải gold set đã adjudicate. Năm ca P1 còn mơ hồ về pairing hoặc class Car/Truck đã chuyển `E5_unresolved`, `action=escalate` trong `findings.csv` và Ticket 2; không đổi nhãn theo reference khi ảnh xa chưa đủ rõ.

CVAT gán `source=file` cho toàn bộ box sau import, nên `prefill_kept=16` trong `lock2.txt` phản ánh nguồn import của vòng 2, không có nghĩa 16 box được giữ từ prefill ban đầu. `lock.txt` vòng 1 giữ số provenance ban đầu (`prefill_kept=0`, `prefill_edited=1`, `new=15`).
