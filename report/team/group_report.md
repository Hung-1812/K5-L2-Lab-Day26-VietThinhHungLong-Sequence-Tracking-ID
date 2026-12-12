# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: VietThinhHungLong (lớp K5-L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Số điểm bất đồng khi hiệu chỉnh frame 0 và 12 và các quy ước đã chốt chưa được ghi lại trong repo (`QUYET_DINH.md` đang trống). Nhóm cần bổ sung từ ghi chép buổi học trước khi nộp; không có số liệu thay thế.

Kết quả kỹ thuật hiện có:

| Hạng mục | Số liệu đo từ file nộp |
|---|---|
| Phase 1, cuboid mỗi khúc (1→5) | 53 / 63 / 53 / 51 / 56 |
| Phase 1, ghép nhóm (`nop_bai/p1/nhom.json`) | 234 cuboid |
| Phase 2, đối tượng có `gid` mỗi khúc (1→5) | 14 / 15 / 13 / 11 / 10 |
| Phase 2, ghép nhóm (`nop_bai/p2/nhom.json`) | 20 Track, `gid` 1–20 |

Khúc frame của 5 tệp cá nhân đúng bảng nhóm 5 người trong `PHOI_HOP.md` (0–3, 3–7, 7–11, 11–16, 16–24).

## 3. Số liệu bất đồng trước và sau xử lý

Lần ghép bằng `tools/ghep.py` trên các tệp hiện có cho 0 dòng ở cả hai phase. Lần ghép đầu tiên của nhóm (trước kiểm chéo) không có bản lưu trong repo, nên cột "ban đầu" chưa có số đo.

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | chưa có bản ghi | 0 | chưa có bản ghi |
| Phase 2 (`khac_biet_p2.csv`) | chưa có bản ghi | 0 | chưa có bản ghi |

## 4. Ba ca khó nhất

Phần này cần nhóm xác nhận từ thảo luận thực tế. Dưới đây là ba ca nghi vấn do rà soát số đo trên file (chưa phải kết luận của nhóm, cần mở lại CVAT hoặc điểm LiDAR để chốt):

1. **Người đi bộ đi theo nhóm cạnh `gid` 9 (frame 12–24):** ảnh camera thấy 3 người đi cùng nhau, nhưng chỉ có 1 Track (`gid` 9); điểm LiDAR cho thấy 3 cụm cách nhau khoảng 0,75 m. Cần quyết định gán riêng từng người và cấp `gid` mới.
2. **`gid` 4 và `gid` 5 (xe đỗ):** hướng của `gid` 4 ngược 180° so với ảnh camera, và hai hộp đè lên nhau khoảng 0,5 m ở cả 19 frame.
3. **Vật dài, vật xa, lớp Van/Car:** `gid` 8 là xe buýt nhưng guideline không có lớp Bus (đang gán Truck); `gid` 14 có thể là Van (nóc ~2,0 m, hộp cao 1,7 m); `gid` 19 chưa chắc là người hay cột. Cần ghi quyết định vào `QUYET_DINH.md`.

Ba ca trên do rà soát file và ảnh, chưa phải kết luận nhóm đã thống nhất; nhóm cần xác nhận và sửa trên CVAT.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Nêu rõ giới hạn 40 m tính từ xe ghi hình (dữ liệu dùng tọa độ cố định, xe chạy tới ~19 m) và theo tâm hay mép hộp.
- Nêu quy ước về cao độ đáy hộp khi mặt đường dốc, để tránh hộp lơ lửng hoặc ăn xuống đất.
- Chốt kích thước chuẩn cho Pedestrian (các hộp hiện dao động rộng–dài 0,55–0,85 m) trước khi chia khúc.
