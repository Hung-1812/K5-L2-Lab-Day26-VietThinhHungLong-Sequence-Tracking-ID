# Báo cáo cá nhân — Phạm Phú Nguyễn Hưng-2A202604062

## 1. Thông tin thành viên

- Họ tên: Phạm Phú Nguyễn Hưng
- MSSV: 2A202604062
- Email: 87779412+hungpixi@users.noreply.github.com
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng và kích thước + Viết báo cáo

## 2. Phần việc phụ trách

Gán cuboid (Phase 1) và gộp Track kèm `gid` (Phase 2) trong khúc frame 16–24; vai trò: Kiểm hướng và kích thước + Viết báo cáo. Chi tiết phân công xem `TEAM.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** chưa có ghi chép trong repo; thành viên tự bổ sung nếu có.
- **Phase 1 (cuboid):** `nop_bai/p1/goc/5.json` có 56 cuboid trong khúc 16–24.
- **Kiểm chéo & sửa lỗi:** chưa có ghi chép trong `KIEM_CHEO.md`; thành viên tự bổ sung nếu có.
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/goc/5.json` có 10 đối tượng có `gid` (Track hoặc khối 1 frame) trong khúc 16–24.

- **Điểm cần mở lại khi xem ảnh/điểm LiDAR (từ số đo trên file, chưa phải kết luận):**
  - `gid` 19 (Pedestrian, frame 17–24): tâm hộp ở x tới 52,4 m, vượt giới hạn 40 m của guideline; cao độ z 1,6–2,0 m.
  - `gid` 18 (Pedestrian, frame 15–20): cao độ z 1,2–2,8 m.
  - `gid` 8 (Truck, dài ≈11,5 m): tâm hộp tới x = 50 m, phần trước vượt 40 m.
  - `gid` 15 (Pedestrian): đáy hộp cao hơn mặt đất cục bộ 0,4–0,74 m ở nhiều frame (6–9, 16–18).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json` (hiện trùng bản gốc, chưa có sửa sau kiểm chéo)
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Phần này do chính Phạm Phú Nguyễn Hưng viết; chưa có nội dung vào thời điểm tạo khung.
