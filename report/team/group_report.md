# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: VietThinhHungLong (lớp K5-L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Các quy ước chốt của nhóm về phân lớp xe buýt (`gid=8` → `Truck`), cụm người đi bộ (`gid=9`), vật vượt ngưỡng 40 m (`gid=8`, `gid=19`) và ngưỡng khớp frame gối đã được ghi nhận trong [QUYET_DINH.md](../../QUYET_DINH.md). Biên bản kiểm chéo vòng tròn (4 → 5 và 5 → 1) được lưu đầy đủ tại [KIEM_CHEO.md](../../KIEM_CHEO.md).

Kết quả kỹ thuật hiện có:

| Hạng mục | Số liệu đo từ file nộp |
|---|---|
| Phase 1, cuboid mỗi khúc (1→5) | 53 / 63 / 53 / 51 / 75 |
| Phase 1, ghép nhóm (`nop_bai/p1/nhom.json`) | 253 cuboid |
| Phase 2, đối tượng có `gid` mỗi khúc (1→5) | 14 / 15 / 13 / 11 / 12 |
| Phase 2, ghép nhóm (`nop_bai/p2/nhom.json`) | 22 Track (`gid` 1–18, 20–23; `gid=19` đã loại do xác minh là cột) |
| Kiểm tra 4 frame gối (`3`, `7`, `11`, `16`) | Khớp 14/14, 11/11, 10/10, 7/7; lệch tâm `0,000 m`, kích thước `0,0%`, hướng `0,0°` |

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
