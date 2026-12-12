# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 4 (Long) → 5 (Hưng) | 16 | 7 vật tại frame gối (3 Car, 1 Truck, 3 Pedestrian) | Đối chiếu frame gối 16 giữa khúc 4 và khúc 5: số vật, lớp, kích thước và hướng (lệch ≤ 15%, ≤ 15°); 0 dòng lệch trong `khac_biet_p1.csv`. | Đã đối chiếu (khớp) |
| Phase 1 | 4 (Long) → 5 (Hưng) | 16–24 | Truck tại `(42.0, 0.7)` đến `(50.0, 0.8)` (`gid=8`) | Vật đi từ 37,6 m (khúc 4) ra vượt ngưỡng 40 m (42,0–50,0 m) ở khúc 5; còn đủ điểm LiDAR và thấy rõ trên ảnh camera. | Đã chốt giữ |
| Phase 1 | 4 (Long) → 5 (Hưng) | 17–24 | Pedestrian tại `(52.4, -9.1)` (`gid=19`) | Khoảng cách ~53 m (vượt 40 m), frame 17–18 đánh `occlusion=1`, `uncertain=có`, từ frame 19 chuyển `occlusion=0`, `uncertain=không`; cần lưu ý ngưỡng khoảng cách khi tổng hợp. | Đã đối chiếu (chốt giữ) |
| Phase 1 | 4 (Long) → 5 (Hưng) | 18 | Pedestrian tại `(37.3, -13.6)` (`gid=16`) | Bị che khuất nặng (`occlusion=2`, `uncertain=có`), tái xuất hiện 1 frame tại frame 18; kiểm tra độ khít khối và thuộc tính che khuất. | Đã đối chiếu (khớp) |
| Phase 1 | 4 (Long) → 5 (Hưng) | 21–24 | Car tại `(33.0, 6.2)` → `(31.0, 6.6)` (`gid=20`) | Mới xuất hiện từ frame 21; kiểm tra kích thước `3,76 × 1,70 × 1,35 m`, đáy chạm mặt đường và hướng xe trên 3 hình chiếu. | Đã đối chiếu (khớp) |
| Phase 2 | 4 (Long) → 5 (Hưng) | 16 | 7 Track tại frame gối 16 (`gid` 4, 5, 8, 9, 14, 15, 18) | Đối chiếu `gid`, lớp và nối Track giữa `nop_bai/p2/4.json` và `nop_bai/p2/5.json`; khớp 7/7 Track, không tráo ID, 0 dòng lệch trong `khac_biet_p2.csv`. | Đã đối chiếu (khớp) |
| Phase 2 | 4 (Long) → 5 (Hưng) | 16–18 | Pedestrian `gid=16` | Khúc 4 đánh `Outside` tại frame 16; khúc 5 giữ `CUBOID SHAPE` gắn `gid=16` ở frame 18 nên `tools/ghep.py --track` tự gom chung `gid=16` (có khoảng ngắt frame 16–17 khi bị che hẳn). | Đã đối chiếu (chốt giữ) |
| Phase 2 | 4 (Long) → 5 (Hưng) | 16–20 | Pedestrian `gid=18` | Chiều rộng/dài `dx/dy` lệch 0,12 m (trong ngưỡng ≤ 0,2 m cho Pedestrian), chiều cao `dz` giảm từ 1,74 m xuống 1,50 m do góc nhìn xa dần; kích thước phương tiện khác trong khúc giữ cố định 0,00 m. | Đã đối chiếu (chốt giữ) |
| Phase 2 | 4 (Long) → 5 (Hưng) | 17–24 | Pedestrian `gid=19` | Chiều cao `dz` thay đổi từ 1,50 m (frame 17–18 khi `occlusion=1`) lên 1,95 m (frame 21–24 khi hiện rõ); đã gắn đúng cùng một Track và `gid=19`. | Đã đối chiếu (chốt giữ) |
| Phase 2 | 4 (Long) → 5 (Hưng) | 19, 20, 21, 24 | Các Track rời vùng (`gid` 4, 5, 14, 15, 18) | Kiểm tra cờ `Outside` đúng frame đầu tiên vật rời vùng: `gid=4` (frame 19), `gid=15` (frame 20), `gid=5` & `gid=18` (frame 21), `gid=14` (frame 24). | Đã đối chiếu (khớp) |
