# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`.
- **Số ảnh test và số box theo từng lớp**: 30 ảnh; `car`: 78, `truck`: 8, `pedestrian`: 8.
- **Nguồn nhãn**: Box được học viên đánh, soát, chỉnh trước khi import. Nhãn nháp vòng 0 do YOLO26n COCO tạo và được tôi đánh, soát, chỉnh trước khi import.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: Bắt đầu từ danh sách seed 42, tôi thay d19_047 bằng d19_015 vì d19_047 gần trùng cảnh với d19_007, còn d19_015 bổ sung cảnh có người đi bộ. Danh sách cuối gồm ảnh từ cả bảy đoạn ghi trong pool, cách nhau ít nhất ba giây trong cùng đoạn.
- **Quy ước tôi tự thêm khi gán nhãn**: Không ghi nhận thêm quy ước riêng; áp dụng `docs/GUIDELINE.md` và ngưỡng chiều cao 16 px.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.748 | 0.816 | 0.851 | 0.833 | 0.921 | 0.430 | 0.893 |
| round0 | 20 | 0.736 | 0.871 | 0.862 | 0.866 | 0.946 | 0.444 | 0.819 |
| round1 | 35 | 0.753 | 0.827 | 0.862 | 0.844 | 0.936 | 0.450 | 0.874 |
| round2 | 50 | 0.807 | 0.872 | 0.872 | 0.872 | 0.946 | 0.561 | 0.914 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 60 / 4 / 2 / 8 / 4 | d19_060, d19_051, d19_093: ảnh có độ bất định cao; các xe có hình dáng gần giống nhau và vật thể nhỏ là những trường hợp cần xem kỹ. |
| round2 | 15 / 15 | 38 / 2 / 0 / 1 / 5 | d19_127, d19_129, d19_107: ảnh có độ bất định cao; cần kiểm tra phân lớp và các xe nhỏ gần ngưỡng chiều cao. |

Một giả thuyết của tôi là model khó phân biệt `car` và `truck` khi hình dáng tương tự nhưng guideline yêu cầu hai lớp khác nhau. Xe gần ngưỡng 16 px cũng dễ bị bỏ sót; có thể model có thiên lệch đối với vật thể nhỏ. Điểm bất định không tự cho biết nguyên nhân, nên cần xem từng ảnh để xác nhận.

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO**: mAP50 tăng từ 0.748 lên 0.807 ở round2. AP50 của `car` tăng từ 0.921 lên 0.946, `truck` từ 0.430 lên 0.561 và `pedestrian` từ 0.893 lên 0.914. Round0 có mAP50 0.736, thấp hơn baseline, trước khi tăng ở các vòng sau.
- `truck` cải thiện nhiều nhất theo AP50, tăng 0.131, nhưng vẫn là lớp kém nhất ở round2 (0.561). Một khả năng là có ít ví dụ `truck`, chỉ tám box trong test, và hình dáng một số xe gần giống `car`; cần thêm dữ liệu để kiểm chứng.
- **Lỗi theo ID ảnh**: Ở d19_024, một box test `truck` gần tọa độ (40, 146)-(82, 172) bị dự đoán là `car` ở vị trí gần tương ứng. Theo cách tính theo lớp, đây vừa là bỏ sót `truck` vừa là nhận nhầm `car`. Tôi giả thuyết hình dáng xe và ranh giới phân loại trong guideline khiến model nhầm; chỉ từ kết quả này chưa thể xác nhận nguyên nhân.
- **Cách chọn ảnh**: Vòng 0 bắt đầu bằng danh sách trải đều các đoạn ghi rồi tôi đổi một ảnh để giảm trùng cảnh và bổ sung người đi bộ. Các vòng sau dùng điểm bất định và bộ lọc của model để chọn ảnh; tôi soát toàn bộ ảnh được chọn, kể cả ảnh không có box gợi ý.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, với tám box `truck` và tám box `pedestrian`. Một vài dự đoán thay đổi có thể làm chỉ số dao động đáng kể; kết quả chưa đủ để khẳng định model sẽ hoạt động tương tự ở các tuyến đường, thời tiết hay camera khác.
- Tôi đã hoàn thành đến round2; round3 là phần tự chọn và chưa được thực hiện. Nếu có thêm hai giờ, tôi sẽ kiểm tra các lỗi trên test và ảnh đã gán, ưu tiên thu thập thêm xe tải, người đi bộ và vật thể nhỏ trong dữ liệu train, rồi đánh giá trên một bộ kiểm tra độc lập lớn và đa dạng hơn. Tôi sẽ không sửa bộ test đã chốt hoặc chọn cấu hình dựa vào điểm test này.
