# Escalation ticket

## Ticket 1

- **Frame:** `adasind_199770.jpg`, polygon `ignore_region` reference gán reason=`ego_body` ở mép phải, bao gồm ThreeWheeler.
- **Ảnh chụp:** `submission/screenshots/adasind_199770_locked_overlay.png` (overlay dựng từ ảnh gốc và XML khóa; đối chiếu polygon vàng với vật ở mép phải).
- **Expected impact:** Vùng ignore sai có thể loại box ThreeWheeler khỏi so khớp và làm sai số missing/zone; R4 hiện là R_only/edge.
- **Owner:** `qa` (đề nghị Lab Coach adjudicate teaching reference).
- **Recommendation:** Soát polygon `ego_body` của reference với ảnh gốc; sửa thành polygon chỉ che phần xe gắn camera nếu xác nhận đây là vật ngoài xe. Giữ finding E0 và không chấm lại như lỗi annotator cho tới khi reference được duyệt.

Trạng thái: đã ghi thành finding `action=escalate` và decision D002 `status=escalated` trong gói local; chưa gửi ticket ra ngoài.


## Ticket 2

- **Frames/object_ref:** `adasind_167700.jpg` R3+M3, R4+M4, R5+M6; `adasind_199770.jpg` L6/R7.
- **Ảnh:** `submission/screenshots/adasind_167700_locked_overlay.png`, `submission/screenshots/adasind_199770_locked_overlay.png`, cùng ảnh gốc và `rework/annotations-v2.xml`.
- **Vấn đề:** Sau khi siết ba box P1, ba cặp ở frame 167700 vẫn không ghép tại ngưỡng hiện tại. Xe xa ở frame 199770 có hình dáng quá nhỏ để quyết định Car/Truck chỉ từ một ảnh.
- **Owner:** `qa`; đề nghị so crop ảnh gốc, phân xử cặp vật và class theo R02/R04.
- **Expected impact:** Quyết định pairing/class có thể đổi số missing/spurious và thống kê zone; giữ số đã tính cho tới khi phân xử.

Trạng thái: đã ghi `E5_unresolved`, `action=escalate` trong findings và D006 trong decision log; ticket mới ở local, chưa gửi ra ngoài.
