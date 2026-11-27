# Báo cáo Day 14 — Nguyễn Xuân Anh — 2A202603117

- Mã học viên: 117
- seed_tag: 393590736f

## 1. Dự đoán trước sweep (bước 5b)

Tôi dự đoán tăng conf lên 0.45 và giữ tối thiểu 10 điểm LiDAR sẽ giảm công xóa hộp thừa vì tập A ban đầu khá nhiễu.

## 2. Tập A và lựa chọn cấu hình

Ba frame đã sửa trên CVAT có 29 cuboid. Sweep thử 18 tổ hợp trên cùng bộ nhãn.

| score_thr | min_points | Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|---:|---:|
| 0,10 | 0 | 59 | 1 | 15 | 26,2 |
| 0,45 | 10 | 12 | 1 | 15 | 12,1 |
| 0,50 | 0 | 6 | 1 | 15 | 10,3 |

Ở ngưỡng 0,50, cả ba mức 0, 5 và 10 điểm đều đạt chi phí 10,3. Script chọn mức 0 theo thứ tự duyệt. Khi lần lượt giữ riêng từng frame để đánh giá, hai frame còn lại đều chọn (0,50; 0). Chi phí trên frame giữ riêng bằng mức thấp nhất trong lưới ở cả ba lần: s01f15 đạt 1,3; s04f13 đạt 5,5; s05f31 đạt 3,5.

## 3. Trước và sau trên tập A

![So sánh cấu hình gốc và cấu hình đã chọn trên s01f15](../../d14_117/compare/s01f15.jpg)

Trên s01f15, chi phí giảm từ 8,8 xuống 1,3. Trên cả ba frame, chi phí giảm từ 26,2 xuống 10,3 (61%). Dự đoán ở mục 1 khớp về chiều thay đổi: cấu hình dự đoán giảm 47 hộp cần xóa. Tăng confidence lên 0,50 giúp giảm thêm 6 hộp cần xóa, với cùng số hộp cần thêm và sửa.

## 4. Tập B

Tập B có 12 frame và 161 hộp ban đầu. AI đối chiếu cuboid với điểm LiDAR và hình chiếu lên bảy camera, dùng YOLOX để phát hiện vật thể 2D. Quy trình điều chỉnh 103 hộp hiện có và thêm 3 hộp có bằng chứng từ hai nguồn. Nhãn tham chiếu xuất từ task CVAT 42 có 164 hộp. Ba frame được thêm hộp là s02f39, s03f07 và s04f03.

| Xóa | Thêm | Sửa theo ngưỡng của lab | Chi phí |
|---:|---:|---:|---:|
| 0 | 3 | 74 | 40,0 |

Chỉnh hộp hiện có chiếm 37 đơn vị công, thêm hộp chiếm 3. Trong 103 hộp có thay đổi hình học, 74 hộp vượt ngưỡng tính sửa của lab.

## 5. Giới hạn

Chỉ có ba frame để chọn tham số. Nhãn B được AI chỉnh từ chính pre-label nên có thể còn hộp thừa và vật bị bỏ sót, đặc biệt khi camera bị che hoặc LiDAR thưa. Số đo B phản ánh chênh lệch với bản chỉnh có hỗ trợ AI; chưa có lượt kiểm độc lập của người gán nhãn. Chi phí là tổng có trọng số theo rubric.
