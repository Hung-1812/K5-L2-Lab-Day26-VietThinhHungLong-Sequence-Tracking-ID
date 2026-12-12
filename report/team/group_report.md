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

1. **`gid` 19 (Pedestrian, frame 17–24):** tâm hộp ở x tới 52,4 m, vượt giới hạn gán 40 m của `GUIDELINE.md`; cao độ z 1,6–2,0 m. Cần quyết định giữ hay bỏ và ghi vào `QUYET_DINH.md`.
2. **`gid` 8 (Truck, frame 0–24):** hộp dài khoảng 11,5 m, tâm hộp đi tới x = 50 m ở các frame cuối nên phần đầu xe vượt 40 m. Cần chốt cách áp dụng giới hạn 40 m cho vật dài.
3. **`gid` 15 và `gid` 2 (Pedestrian):** đáy hộp `gid` 15 cao hơn mặt đất cục bộ 0,4–0,74 m ở frame 6–9 và 16–18; hộp `gid` 2 ở frame 5 không chứa điểm LiDAR nào; hộp `gid` 13 chỉ chứa 2 và 9 điểm ở frame 4 và 7 (dưới ngưỡng 10 điểm).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Nêu rõ giới hạn 40 m tính theo tâm hộp hay theo mép gần nhất, đặc biệt với xe dài như Truck.
- Nêu quy ước về cao độ đáy hộp khi mặt đường dốc, để tránh hộp lơ lửng hoặc ăn xuống đất.
- Chốt kích thước chuẩn cho Pedestrian (các hộp hiện dao động rộng–dài 0,55–0,85 m) trước khi chia khúc.
