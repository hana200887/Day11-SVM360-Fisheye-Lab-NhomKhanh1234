# Exit ticket

Đọc `docs/10-svm360-reading-vi.md` trước khi trả lời câu 1–2. Các câu về zone, `why`, rework, parking và sampling
đã nằm trong file tương ứng nên không hỏi lại ở đây.

1. Một vật ở vùng seam giữa hai camera thật xuất hiện với hai box khác nhau: đó là lỗi `DUPLICATE` hay cần một quy
   tắc riêng? Vì sao? **Cần quy tắc riêng:** hai camera có thể thấy cùng vật đồng thời ở vùng chồng, nên hai box chưa tự động là lỗi trùng trong task một-camera. Cần timestamp, calibration và policy output/seam để quyết định giữ hay ghép.
2. Một vật đi qua nhiều frame trên cùng camera: khi nào giữ cùng track ID, khi nào thêm keyframe hoặc trạng thái
   Outside? Nêu bằng chứng sẽ cần trước khi nối track qua hai camera. **Giữ cùng ID** khi cùng vật còn quan sát được trên cùng camera; thêm keyframe khi hình học đổi đáng kể, dùng Outside khi vật rời trường nhìn. Nối ID xuyên camera chỉ sau khi có timestamp đồng bộ, calibration, ảnh xác nhận cùng vật và policy identity đã adjudicate.
3. Nhìn lại cả buổi: một chỗ bạn tin nhãn mình đúng nhưng reference hoặc người soát nghĩ khác (dẫn frame/`object_ref`),
   bạn đã xử lý thế nào, và nếu làm lại slice này bạn sẽ đổi gì trong cách làm? Ở `adasind_199770.jpg`, mình ban đầu giữ nhãn ThreeWheeler nhìn thấy ở mép phải dù reference bỏ qua nó vì polygon `ego_body`. Sau khi so ảnh gốc và overlay, mình đánh dấu E0/R07 để escalation, không coi ignore của reference là đáp án chắc chắn. Làm lại, mình sẽ kiểm ego/lens polygon trước khi đọc các chỉ số so khớp và dùng zoom để siết box từng xe/người.
