# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (dùng thống nhất cho baseline và round0–round2).
- **Số ảnh test và số box theo từng lớp:** 30 ảnh; 110 box gồm 91 `car`, 9 `truck`, 10 `pedestrian`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** dùng danh sách khởi tạo seed 42. Công cụ phân bổ ảnh qua các đoạn ghi, rồi lấy ảnh cách nhau ít nhất ba giây trong cùng đoạn để tăng độ đa dạng và giảm ảnh gần trùng.
- **Quy ước tôi tự thêm khi gán nhãn:** N/A (không có quy ước riêng nào được ghi lại).

## 2. Kết quả từng phase

AP50 đo chất lượng phát hiện của từng lớp ở ngưỡng IoU 0,50. mAP50 là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.422 | 0.622 | 0.555 | 0.587 | 0.563 | 0.169 | 0.534 |
| round0 | 20 | 0.702 | 0.706 | 0.809 | 0.754 | 0.855 | 0.492 | 0.758 |
| round1 | 35 | 0.655 | 0.636 | 0.827 | 0.719 | 0.845 | 0.256 | 0.865 |
| round2 | 50 | 0.704 | 0.653 | 0.855 | 0.740 | 0.859 | 0.307 | 0.945 |

## 3. Từng vòng active learning

Đã duyệt đủ số ảnh được chọn ở cả hai vòng. Thống kê box là so sánh nhãn cuối với pre-label của model.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 69 / 5 / 1 / 7 / 3 | `d19_025.jpg` (0.9607), `d19_088.jpg` (0.9587): điểm bất định cao nhất trong số ảnh được chọn vòng này; lần lượt có 8 và 15 box confidence > 0.05 theo `scores.csv`, nên nhiều dự đoán có độ tin cậy thấp. |
| round2 | 15 / 15 | 64 / 0 / 0 / 2 / 12 | `d19_237.jpg` (0.9255), `d19_129.jpg` (0.9048): hai ảnh có điểm bất định cao nhất trong số ảnh được chọn vòng này; lần lượt có 11 và 13 box confidence > 0.05, thể hiện còn nhiều dự đoán thiếu chắc chắn. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** sau round0, mAP50 tăng từ 0.422 lên 0.702 (+0.280). AP50 car tăng 0.563 → 0.855, truck 0.169 → 0.492, pedestrian 0.534 → 0.758. Round1 giảm mAP50 còn 0.655, chủ yếu do truck giảm xuống 0.256; round2 phục hồi lên 0.704, cao hơn baseline 0.282. Cả ba lớp ở round2 có AP50 cao hơn baseline.
- **Lớp cải thiện/kém nhất:** pedestrian cải thiện nhiều nhất đến round2 (0.534 → 0.945), nhưng test chỉ có 10 box nên kết quả nhạy với vài dự đoán. Truck vẫn kém nhất (0.307 ở round2); chỉ có 9 box test và nhãn train mỗi vòng ít (round1 có 8, round2 có 2), nên dữ liệu ít và mất cân bằng có thể khiến lớp này dao động. Đây là giả thuyết, không phải kết luận nhân quả.
- **Lỗi theo ID ảnh:** round2 còn bỏ sót truck trong `d19_024.jpg` (ảnh có nhiều xe gần nhau; giả thuyết: vật thể nhỏ/che khuất hoặc các xe sát nhau làm khó tách box). Ở `d19_024.jpg` cũng có nhiều dự đoán car trong khi chỉ một số box khớp nhãn test; các box dư có thể là nhận nhầm hoặc box trùng, có thể do xe nhỏ/khó phân biệt. Cần xem `results/round2/preview.jpg` cùng `results/round2/test_predictions.csv` để xác nhận từng box; CSV chỉ hiện dự đoán confidence ≥ 0.25.
- **Ảnh active learning so với vòng 0:** vòng 0 được chọn phân bổ qua các đoạn ghi bằng seed 42; vòng 1 và 2 được model chọn từ pool còn lại theo độ bất định, đồng thời lọc ảnh quá gần thời gian hoặc gần trùng hình. Như vậy vòng 0 ưu tiên độ phủ ban đầu, còn các vòng sau tập trung vào trường hợp model chưa chắc chắn. Ví dụ, `d19_025.jpg` được chọn cho round1 với uncertainty 0.9607, còn `d19_237.jpg` được chọn cho round2 với 0.9255.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25; AP50 còn tính dự đoán dưới ngưỡng này.

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào?** Các khung hình trong cùng đoạn có thể tương quan, nên 30 ảnh không tương đương 30 tình huống độc lập. Kết quả phản ánh bộ test cố định nhỏ này, không đảm bảo tổng quát hóa sang tuyến đường, thời tiết, góc nhìn hoặc phân bố xe khác. Truck chỉ có 9 box và pedestrian 10 box nên AP50 từng lớp dễ dao động.
- **Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ?** Dừng sau round2, vòng cuối đã train và có kết quả. Nếu có thêm hai giờ, tôi sẽ hoàn tất round3 nếu model còn chọn ảnh, ưu tiên rà lại các lỗi truck và box dư trong preview, rồi train/đo trên đúng test đã khóa. Tôi sẽ báo cáo cả trường hợp điểm tăng hoặc giảm và không dùng điểm test để chọn cấu hình.
