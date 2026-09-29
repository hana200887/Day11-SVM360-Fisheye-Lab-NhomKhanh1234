# Đối chiếu chất lượng cục bộ — rectangle

Teaching reference, không phải gold set đã phê duyệt; không có điểm đạt tự động.
Nguồn: export r1_craft đã khóa SHA256 `812edd43ff8b59105070f156fcfa1e9a66eb499305136c6d9b508623b5f5aa03`; slice `B3-dense`.
Ghép hình học greedy một-một theo IoU ≥ 0.50, rồi so class; H ≥ 40 px.
Box trái nằm chủ yếu trong ignore_region reference không tính. Polygon, polyline, track không được chấm.
Đây là phép tính offline của lab, không phải báo cáo hay kết quả tương đương CVAT Premium.

Frame được tính: adasind_145860.jpg, adasind_167700.jpg, adasind_199770.jpg. Frame thiếu trong export: không.
TP=8; FP=6; FN=12; số lần đối chiếu=25; mean IoU của TP=0.715.

| Chỉ số | Micro | Macro | Nhãn thấp nhất |
|---|---:|---:|---:|
| accuracy | 0.320 | 0.856 | 0.720 |
| precision | 0.571 | 0.633 | 0.333 |
| recall | 0.400 | 0.433 | 0.167 |
| jaccard | 0.308 | 0.342 | 0.125 |
| dice | 0.471 | 0.476 | 0.222 |

| Nhãn | TP | FP | FN | Accuracy | Precision | Recall | Jaccard | Dice |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Bike | 1 | 2 | 5 | 0.720 | 0.333 | 0.167 | 0.125 | 0.222 |
| Car | 1 | 2 | 1 | 0.880 | 0.333 | 0.500 | 0.250 | 0.400 |
| Pedestrian | 2 | 2 | 2 | 0.840 | 0.500 | 0.500 | 0.333 | 0.500 |
| ThreeWheeler | 3 | 0 | 1 | 0.960 | 1.000 | 0.750 | 0.750 | 0.857 |
| Truck | 1 | 0 | 3 | 0.880 | 1.000 | 0.250 | 0.250 | 0.400 |

| Frame | TP | FP | FN | Accuracy | Precision | Recall |
|---|---:|---:|---:|---:|---:|---:|
| adasind_145860.jpg | 2 | 0 | 0 | 1.000 | 1.000 | 1.000 |
| adasind_167700.jpg | 3 | 3 | 6 | 0.250 | 0.500 | 0.333 |
| adasind_199770.jpg | 3 | 3 | 6 | 0.273 | 0.500 | 0.333 |

Confusion matrix: hàng = teaching reference; cột = export đã khóa.
`<missing>` là thiếu box; `<extra>` là box thừa. Xem `local_quality_confusion.csv`.

| Reference \ Export | Bike | Car | Pedestrian | ThreeWheeler | Truck | <missing> |
|---|---:|---:|---:|---:|---:|---:|
| Bike | 1 | 0 | 1 | 0 | 0 | 4 |
| Car | 0 | 1 | 0 | 0 | 0 | 1 |
| Pedestrian | 0 | 0 | 2 | 0 | 0 | 2 |
| ThreeWheeler | 0 | 0 | 0 | 3 | 0 | 1 |
| Truck | 0 | 0 | 0 | 0 | 1 | 3 |
| <extra> | 2 | 2 | 1 | 0 | 0 | 0 |

Chi tiết xung đột trong `local_quality_conflicts.csv`; dữ liệu máy đọc trong `local_quality.json`.
Mismatching label đóng góp một FP cho class vẽ và một FN cho class reference; attribute khác được báo riêng.
Micro accuracy đếm mỗi cặp ghép sai class là một lần đối chiếu; Jaccard đếm cả FP và FN.
Macro/worst bỏ nhãn không xuất hiện ở cả hai phía; chỉ số không có mẫu là N/A.
