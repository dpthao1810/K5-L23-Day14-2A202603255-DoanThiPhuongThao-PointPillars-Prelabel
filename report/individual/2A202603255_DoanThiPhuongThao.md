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
| `best_config.json` | — | — | — | — |

- Tham số đã đổi trong `best_config.json`: **[Điền sau sweep]**
- Kết quả leave-one-out: **[Dán các dòng tương ứng từ kết quả sweep]**
- Độ ổn định trên từng frame và lý do chọn cấu hình: **[Điền sau khi xem leave-one-out]**

## 3. Trước/sau (bước 8)

<!-- Sau khi chạy pp_compare.py, chèn ảnh thật theo mẫu:
![So sánh trước và sau](../../d14_2A202603255/compare/TEN_FRAME.jpg)
-->

- Mức thay đổi chi phí sửa trên tập A: **[Điền kết quả từ pp_compare.py]**
- Đối chiếu với dự đoán ở mục 1 dựa trên số hộp xóa, thêm và sửa: **[Điền nhận xét của bạn sau khi xem kết quả]**

## 4. Tập B

Tập B gồm 12 frame theo `frames_B.txt`. Điền bảng sau khi xuất nhãn đã sửa từ CVAT thành `ref_B.json` và chạy lệnh đo công sửa theo hướng dẫn.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| — | — | — | — |

- Loại hộp tốn công sửa nhất ở tập B: **[Điền theo quan sát khi sửa trên CVAT]**

## 5. Giới hạn

- Tập A chỉ có 3 frame, nên hiệu quả của cấu hình đã chọn có thể thay đổi trên tập B.
- PointPillars được huấn luyện trên KITTI với ba lớp Car, Cyclist và Pedestrian. Việc phân loại Truck và Bus trong lab dựa thêm vào kích thước hộp và cần rà lại trên CVAT.
- Chi phí sửa là điểm có trọng số cho thao tác xóa, thêm và sửa hộp. Bài lab chưa đo thời gian thao tác thực tế.
