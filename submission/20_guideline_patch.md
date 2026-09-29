# Guideline patch

- **Rule mới đề xuất:** Chưa đề xuất thay đổi luật từ slice này.
- **Áp dụng cho:** R02, R03, R04 và R07 đã đủ để phân xử box, rider/class và phạm vi ego. Bất đồng ghi nhận hiện tại nằm ở box của annotator hoặc chất lượng teaching reference, không phải một tình huống mà luật bỏ ngỏ.
- **Vì sao luật hiện tại (`docs/02-rules-vi.md`) không đủ:** Không có bằng chứng cho thấy rule thiếu. Cụ thể R07 rõ ràng, nhưng reference `adasind_199770.jpg` vẫn gán ThreeWheeler sát mép phải vào `ego_body`; đề nghị sửa reference, không sửa tiêu chuẩn `ego_body` để hợp thức hóa nhãn đó.
- **`rules_version` mới:** Giữ v1.0.0; không bump version khi chưa có thay đổi luật.
- **Hiệu lực từ:** Không áp dụng. Nếu QA sau này xác nhận khoảng trống cho xe đạp chở hàng hoặc vật quá nhỏ/mờ, viết patch mới kèm nhiều frame trước khi áp dụng.
