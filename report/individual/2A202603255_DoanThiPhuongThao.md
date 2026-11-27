# Báo cáo Day 14 — Doãn Thị Phương Thảo — 2A202603255

- Mã học viên dùng với `--student`: `2A202603255`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tôi dự đoán tăng ngưỡng độ tin cậy `score_thr` sẽ giảm công sửa nhiều nhất.
- Khi đối chiếu nhãn dự đoán với nhãn đã sửa trên tập A, cấu hình gốc có 65 hộp cần xóa, trong đó có 23 hộp ở frame `s01f18`. Tôi dự đoán tăng ngưỡng sẽ lọc bớt hộp thừa có điểm tin cậy thấp. Khi chạy sweep, tôi sẽ kiểm tra xem số hộp cần thêm có tăng do bộ lọc loại nhầm vật thật hay không.

<!-- Điền mục 1 rồi commit và push trước khi chạy scripts/pp_sweep.py. -->

## 2. Tập A: sửa tay và tune

Tập A gồm `s01f18`, `s02f21` và `s05f36`. Đối chiếu 95 hộp dự đoán với 30 hộp tham chiếu trong phạm vi 50 m, cấu hình gốc có lần lượt 23, 20 và 22 hộp cần xóa.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 65 | 0 | 0 | 19,5 |
| `best_config.json` | 16 | 4 | 0 | 8,8 |

- `score_thr` tăng từ `0.1` lên `0.5`. `min_points` giữ ở `0`.
- Cả ba lượt leave-one-out đều chọn `score_thr=0.5` và `min_points=0`.

| Frame để riêng | Chi phí khi chấm | Chi phí thấp nhất có thể |
|---|---:|---:|
| `s01f18` | 2,1 | 2,1 |
| `s02f21` | 2,5 | 2,5 |
| `s05f36` | 4,2 | 4,2 |

Cấu hình đạt chi phí thấp nhất trên cả ba frame để riêng, nên tôi dùng cấu hình này để tạo nhãn dự đoán cho tập B.

## 3. Trước/sau (bước 8)

![So sánh trước và sau trên frame s01f18](../../d14_2A202603255/compare/s01f18.jpg)

Trên 3 frame tập A, chi phí giảm từ **19,5 xuống 8,8 điểm**, tương đương **55%**. Kết quả phù hợp với dự đoán ở mục 1. Khi tăng `score_thr`, số hộp cần xóa giảm từ 65 xuống 16. Số hộp cần thêm tăng từ 0 lên 4, còn số hộp cần sửa giữ nguyên ở 0. Mức giảm từ việc xóa ít hộp thừa hơn bù được chi phí thêm 4 hộp bị sót.

## 4. Tập B

Trên 12 frame, cấu hình đã chọn tạo 153 hộp dự đoán. Tập nhãn tham chiếu có 111 hộp, trong đó 110 hộp ghép được với dự đoán.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 43 | 1 | 1 | 14,4 |

Hộp thừa chiếm phần lớn công sửa, với 43 lượt xóa tương ứng 12,9 điểm. Frame `s05f03` có chi phí cao nhất (2,4 điểm), gồm 8 hộp cần xóa.

## 5. Giới hạn

- Tập A chỉ có 3 frame, nên hiệu quả của cấu hình đã chọn có thể thay đổi trên tập B.
- PointPillars được huấn luyện trên KITTI với ba lớp Car, Cyclist và Pedestrian. Việc phân loại Truck và Bus trong lab dựa thêm vào kích thước hộp và cần rà lại trên CVAT.
- Chi phí sửa là điểm có trọng số cho thao tác xóa, thêm và sửa hộp. Bài lab chưa đo thời gian thao tác thực tế.
