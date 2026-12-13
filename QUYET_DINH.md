# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0, `gid=8` tại `(28.6, 0.3)` | Xe buýt dài (`11,50 × 2,50 × 3,10 m`) không có nhãn `Bus` trong bộ 5 lớp thì gán lớp nào? | Gán lớp `Truck` thống nhất trên cả 5 khúc (frame 0–24). | 5 (Hưng) |
| 2 | Frame 0–24, `gid=9` tại `(36.0, -5.0)` | Cụm người đi bộ sát nhau ở xa có tách từng khối riêng hay giữ 1 khối? | Giữ 1 Track `gid=9` (`Pedestrian`) xuyên suốt 0–24 để đồng bộ 5 khúc; ghi nhận vào báo cáo nhóm làm đề xuất tách cụm nếu gán lại. | 5 (Hưng) |
| 3 | Frame 16–24, `gid=8` (`42,0–50,0 m`) và `gid=19` (`52,4 m`) | Vật đi ra ngoài hoặc xuất hiện sát/vượt ngưỡng 40 m thì xử lý thế nào? | Giữ `gid=8` theo dõi liên tục trong Track vì đi từ trong vùng 40 m ra và còn đủ điểm LiDAR; xóa `gid=19` sau khi đối chiếu LiDAR xác định là cột đứng yên cao 2,5–2,6 m tại `(52,3; -8,9)`. | 5 (Hưng) |
| 4 | Frame gối `3`, `7`, `11`, `16` | Ngưỡng sai lệch cho phép giữa 2 khúc kề nhau tại frame gối? | Khống chế lệch tâm = `0,00 m`, lệch kích thước ≤ 15% (thực tế 0,0%), lệch hướng ≤ 15° (thực tế 0,0°) và khớp 100% `gid` theo `SO_ID.csv`. | 5 (Hưng) |
