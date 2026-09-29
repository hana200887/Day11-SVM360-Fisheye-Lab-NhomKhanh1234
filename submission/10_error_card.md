# Error analysis card

## Zone × block

| zone | block | what | count |
|---|---|---|---:|
| center | B3 | BOX_GEOMETRY | 1 |
| center | B3 | MISSING | 8 |
| center | B3 | SPURIOUS | 8 |
| center | C0 | BOX_GEOMETRY | 1 |
| center | C0 | MISSING | 2 |
| center | C0 | SPURIOUS | 3 |
| edge | B3 | MISSING | 6 |
| edge | B3 | SPURIOUS | 3 |
| edge | C0 | BOX_GEOMETRY | 1 |
| mid | B3 | IGNORE_SCOPE | 2 |
| mid | B3 | MISSING | 10 |
| mid | B3 | SPURIOUS | 8 |
| mid | C0 | MISSING | 1 |
| unknown | B3 | BOX_GEOMETRY | 2 |
| unknown | B3 | MISSING | 1 |

## Top defects
- MISSING: 28 (ví dụ frame adasind_019560.jpg)
- SPURIOUS: 22 (ví dụ frame adasind_019560.jpg)
- BOX_GEOMETRY: 5 (ví dụ frame adasind_019560.jpg)

## Phân tích của bạn

Hai bảng trên do `python3 lab11.py card` tính từ `findings.csv`; chạy lại lệnh sẽ cập nhật bảng và giữ nguyên mục này. Viết cho lỗi nổi bật nhất, dẫn frame/`object_ref`.

- Nguyên nhân khả dĩ (`why`) và vì sao bạn nghĩ vậy: B3 có các box lỏng/lệch ở người áo xanh và xe đạp chở hàng (`adasind_167700.jpg`, L2/L7), làm cặp ghép với R/M bị tách. `mid` có 10 MISSING máy đếm từ findings, nhưng đây là số khác biệt, không phải 10 lỗi annotator đã xác minh. Reference còn sai phạm vi `ego_body` ở `adasind_199770.jpg` (R4); các finding chưa adjudicate không được gộp thành lỗi L.
- Cách sửa và ai nhận việc (`owner`): Annotator siết box L2/L7 theo phần vật nhìn thấy, bỏ bóng khỏi box Bike; QA/Lab Coach adjudicate vật R-only và sửa reference R4 trước khi tính lại chất lượng. Đã rework ba box L2/L3/L7, bỏ box rider L4 theo R03 và thêm người áo đỏ R3 theo R01; CVAT import/export hoàn tất, khóa vòng 2 mã 5BA3-3E33. Những cặp còn không ghép và xe xa Car/Truck chuyển QA phân xử.
- Bằng chứng (ảnh trong `screenshots/`, dòng findings, rule): `adasind_167700_locked_overlay.png`, `adasind_199770_locked_overlay.png`, findings `r1_craft` L2/L7 và `r3_diag` R4; rules R02/R03/R07; `compare.md`, `model_compare.md`, `local_quality.md`.
