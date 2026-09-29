# QA review · B3-dense

Mã khóa: 812E-DD43

| frame | object_ref | rule_id | nhận xét |
|---|---|---|---|
| adasind_145860.jpg | vật vàng ở trái chân trời (x≈240–290, y≈855–912) | R01 | Có vật dạng phương tiện không có box. Chiều cao ước khoảng 57 px, vượt H=40; class còn khó đọc từ ảnh mờ. Cần phân xử có thuộc sáu class không. |
| adasind_167700.jpg | CVAT #13 Pedestrian áo xanh bên trái | R02 | Mép trên box y≈805 đặt trên vùng công trình; đỉnh đầu người thấy thấp hơn nhiều, nên box đang bao nền. |
| adasind_167700.jpg | CVAT #15 Bike xe chở hàng giữa đường | R02 | Mép dưới box y≈1287 ôm cả bóng trên mặt đường; bánh/khung nhìn thấy dừng khoảng y≈1210. Cần tách biên vật khỏi bóng. |

Các nhận xét trên chỉ dựa vào ảnh gốc, overlay của bản khóa và rules v1.0.0; chưa dùng teaching reference hay model. Dòng `r2_qa` trong findings dùng `cell=L_only` theo mẫu lab và để `why` trống.
