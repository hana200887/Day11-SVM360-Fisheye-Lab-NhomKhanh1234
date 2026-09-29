# Quan sát vạch ô đỗ

- Tôi vẽ 21 polyline theo các vạch sơn chia từng ô nhìn thấy; ví dụ có vạch chéo ở tiền cảnh trái chạy lên phía giữa ảnh và các vạch chéo ở tiền cảnh giữa/phải phân ranh những ô riêng. Mỗi nét dừng ở đầu mút nhìn thấy, không nối qua chỗ khuất.
- Tôi không gán nhãn dải sáng/biên gần hàng cây và hàng rào ở hậu cảnh: dải đó không thể hiện rõ ranh giới của một ô đỗ riêng, nên không suy diễn thành `parking_line`.
- Hai polygon `free_space` bao phần pavement trống nhìn thấy: một dải lối chạy rộng ở giữa ảnh và một mảng xa bên phải. Dải chính dừng trước hàng ô tiền cảnh; mảng xa không đi qua xe đỗ. Đây là vùng trống trong ảnh tĩnh, không phải kết luận về đường đi an toàn.
- Chưa có vạch `parking_line` cụ thể cần hỏi thêm sau khi soát ảnh tĩnh. ZIP Job #11 đã được tải từ CVAT; lệnh `lab11.py parking --file` xác nhận đúng ảnh core, 21 polyline và hai polygon.
