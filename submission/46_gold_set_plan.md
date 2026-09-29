# Đề xuất gold set theo camera — tình huống giả lập

**Đầu bài:** 50.000 frame từ bốn camera SVM, ngân sách chọn 200 frame để review/gold. Đây là tình huống trên slide,
**không phải** 50.000 frame có trong repo. Phân bổ đúng 200 ở `45_sampling_plan.csv` cho bốn camera, mỗi camera có
normal và hard slice. “Gold set” ở đây là **kế hoạch tạo** reference sau kiểm chứng, không phải teaching reference
ADASIND hoặc nhãn bạn vừa vẽ. Nếu cần, dùng `notebooks/day11-svm360-colab.ipynb` để thử tổng phân bổ; notebook
không làm thay phần lý do.

| camera_id | Hard case cần chọn | Vì sao dễ sai | Annotation space / calibration cần giữ | Cách review trước khi gọi là gold |
|---|---|---|---|---|
| front | Chói ngược sáng, xe lớn che xe nhỏ, người đi bộ ở mép fisheye và vật cắt seam trước-trái/phải. | Box ở rìa bị kéo theo méo; xe che người dễ gây thiếu nhãn hoặc gộp rider sai. | Lưu frame gốc, ROI hợp lệ, polygon ignore, quy tắc truncated/occluded và phiên bản calibration. | Hai người soát độc lập theo cùng rules; phân xử từng bất đồng trên ảnh gốc và ghi người phê duyệt cùng phiên bản. |
| rear | Lùi/đỗ, vật gần đuôi xe, người đi bộ bị xe che và cảnh tối. | Góc nhìn/scale khác front; vật gần có thể lớn nhanh, còn vùng tối dễ bỏ sót. | Giữ hướng nhìn rear, ROI, ignore/private zones, nhãn và phiên bản hiệu chuẩn riêng cho camera. | Kiểm độc lập toàn bộ hard cases, lấy mẫu normal; phân xử bằng ảnh gốc, không lấy agreement làm bằng chứng đúng. |
| left | Xe cắt mép khi rẽ trái, xe máy/người đi bộ chồng lấn và vùng seam trước-trái/sau-trái. | Vật bị cắt bởi mép fisheye hoặc lặp ở hai camera; dễ box quá rộng hoặc ghép nhầm đối tượng. | Giữ frame trước/sau đồng bộ nếu có, ROI và định nghĩa seam; tách annotation space theo từng camera trước khi hợp nhất. | Review theo cặp camera chỉ sau khi từng camera được soát riêng; ghi quy tắc identity/seam và xử lý trường hợp unresolved. |
| right | Người/xe hai bánh gần hông, che khuất bởi thân xe và vùng seam trước-phải/sau-phải. | Vật gần méo mạnh; nguy cơ box lọt vào ego/ignore hoặc xuất hiện ở hai camera nhưng không cùng thời điểm. | Giữ calibration/ROI riêng, vùng ego và ignore; lưu timestamp đồng bộ cùng quy tắc ghép khi có dữ liệu đa camera. | Hai người kiểm hard cases và các seam pair; adjudication theo ảnh gốc và timestamp, mọi nhãn unresolved phải được chặn khỏi gold. |

- Refresh khi đổi camera/ống kính, rig, calibration, ROI, phiên bản rules hoặc phân bố điều kiện vận hành; lấy thêm hard cases mới và chạy lại adjudication.
- Ca seam: cùng một xe xuất hiện ở mép front và left. Chỉ ghép box khi timestamp đã đồng bộ, ảnh gốc xác nhận cùng vật thể và policy identity/seam quy định rõ; nếu thiếu bằng chứng, giữ riêng và ghi unresolved.
- Peer agreement đo mức nhất quán giữa người soát trên những frame đã chọn; quality report một camera chỉ phản ánh slice và domain đó. Cả hai không chứng minh coverage, calibration hay đúng-sai cho ba camera còn lại; gold cần dữ liệu gốc, coverage theo camera và adjudication độc lập.
