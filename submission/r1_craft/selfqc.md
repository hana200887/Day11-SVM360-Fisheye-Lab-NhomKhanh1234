# Tự soát


## Checklist thủ công
- [x] Phạm vi H=40 và vật cần vẽ
- [x] lens_border và ego_body
- [x] Class sáu nhãn
- [x] Rider và Bike
- [x] Geometry trên ảnh fisheye gốc
- [x] truncated và occluded
- [x] Vật thiếu hoặc box trùng
- [x] ignore_region có reason
- [x] Tên task raw_fisheye và export CVAT 1.1

## Ghi nhận khi soát ảnh gốc

- Cả ba frame đã được đối chiếu với XML export. Sáu polygon `lens_border` được sửa đường bao ở góc ảnh; các polygon `ego_body` chỉ nằm nơi xe/camera thấy thân xe hoặc tay lái.
- Ở `adasind_167700.jpg`, đã mở rộng ba box Pedestrian để chứa chân nhìn thấy. Người dắt xe và xe đạp được tách; box người sát mép phải có `truncated=true`.
- Ở `adasind_199770.jpg`, đã mở rộng box ThreeWheeler sát mép phải và giữ `truncated=true`. Không thấy box trùng một vật trong export.
- Ở `adasind_145860.jpg`, vật màu vàng rất xa bên trái, gần chân trời, có thể đạt H=40 nhưng class chưa đọc chắc từ ảnh này. Ghi làm ca cần cold QA, không tự khẳng định nó là Truck hay ThreeWheeler.
- Mỗi polygon `ignore_region` trong export có `reason`; task có `raw_fisheye`, ba frame đúng slice, format CVAT for images 1.1. `selfqc` tự động không báo cảnh báo.
