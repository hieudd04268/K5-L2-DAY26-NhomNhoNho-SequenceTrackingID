# Báo cáo cá nhân — Ngô Xuân Tùng-2A202603225

## 1. Thông tin thành viên

- Họ tên: Ngô Xuân Tùng
- MSSV: 2A202603225
- Email: tunglaw1308@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC (giữ `KIEM_CHEO.md`, kiêm kiểm hướng/kích thước ở các frame gối và tổng hợp báo cáo nhóm `report/team/group_report.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung trên frame 0 và frame 12 để thống nhất tiêu chuẩn gán nhãn với cả nhóm.
- Gán cuboid 3D (Phase 1, chế độ Shape) cho toàn bộ khúc **frame 15–24** (gồm frame gối 15 chung với Người 3 — Lê Duy Bảo).
- Thực hiện kiểm chéo vòng tròn cho khúc **frame 0–4** của Người 1 (Đinh Đức Hiếu), đồng thời tổng hợp biên bản kiểm chéo [KIEM_CHEO.md](../../KIEM_CHEO.md) và theo dõi trạng thái sửa của các thành viên.
- Gộp cuboid thành Track và gán `gid` thống nhất (Phase 2) cho khúc **frame 15–24**, nối tiếp `gid` từ Người 3 tại frame 15 và cấp mới `gid` cho vật mới xuất hiện trong khúc cuối.
- Tổng hợp số liệu và viết báo cáo nhóm [group_report.md](group_report.md).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 trên task `P1`, đối chiếu số lượng vật, lớp, kích thước và hướng cùng cả nhóm; thống nhất loại trừ xe buýt (không thuộc 5 lớp của bài) và ghi vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành gán cuboid 3D cho 10 frame (`15–24`) với 94 khối trong bản xuất (`Car`, `Van`, `Pedestrian`, `Cyclist`), để trống `gid`, lưu bản gốc cá nhân `nop_bai/p1/goc/4.json` trước khi sửa kiểm chéo.
- **Kiểm chéo & sửa lỗi:**
  - Kiểm chéo toàn bộ 5 frame (`0–4`) của Người 1, phát hiện và ghi nhận 9 hạng mục lỗi vào `KIEM_CHEO.md` (các khối `Pedestrian`/`Cyclist` bị co ngắn theo điểm LiDAR gây lơ lửng không chạm mặt đường, 1 lỗi `occlusion = 2` đặt sai ở frame 0, và 1 lỗi sót `Pedestrian` bên trái ở frame 2); toàn bộ đã được Người 1 sửa xong.
  - Rà soát và cập nhật trạng thái sửa cho các mục `1 → 2` của Người 2 (đối chiếu trực tiếp `goc/2.json` và `2.json`).
  - Tiếp nhận 3 góp ý kiểm chéo `3 → 4` từ Người 3 (frame 18: sửa `occlusion = 1` cho `Car` gần bên trái và hạ đáy `Car` xa bên trái chạm mặt đường; frame 21: thu gọn đuôi xe `Van` ở Side view), đồng thời tự rà soát và sửa thêm lỗi đuôi xe `Van` tương tự ở frame 20; xuất bản mới vào `nop_bai/p1/4.json` và giữ nguyên `goc/4.json`.
  - Hỗ trợ chạy ghép lại `nop_bai/p1/nhom.json` (269 khối), kiểm tra đạt `0 lỗi` bằng `tools/kiem_tra.py --phase 1 --so-nguoi 4` và push mốc commit `Phase 1` (`98474e6`).
- **Phase 2 (tracking & `gid`):**
  - Tạo task `P2` từ `nhom_p1.zip`, gộp 10 Track liên tục cho 67 khối trong khúc `15–24`, bật **Color by → Instance** kiểm tra xuyên suốt không đứt/đổi màu Track.
  - Đối chiếu khớp 9/9 vật tại frame gối 15 với Người 3 (`gid` `2, 3, 5, 6, 8, 12, 13, 16, 17`), đạt 0 lỗi `khác gid`, 0 lỗi `thiếu gid`, 0 lỗi trùng `gid`.
  - Cấp mới **`gid = 18`** (`Car`, xe ô tô đỗ xa nhất bên trái, đầu xe hướng cùng chiều xe ego, xuất hiện từ frame 18–24) và cập nhật vào `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: [`nop_bai/p1/goc/4.json`](../../nop_bai/p1/goc/4.json), [`nop_bai/p2/goc/4.json`](../../nop_bai/p2/goc/4.json)
- Bản sau sửa: [`nop_bai/p1/4.json`](../../nop_bai/p1/4.json), [`nop_bai/p2/4.json`](../../nop_bai/p2/4.json)
- Ghi nhận khác: [`QUYET_DINH.md`](../../QUYET_DINH.md), [`SO_ID.csv`](../../SO_ID.csv) (`gid=18`), [`KIEM_CHEO.md`](../../KIEM_CHEO.md) (mục `4 → 1`, `3 → 4`, `4 → 4`), [`group_report.md`](group_report.md)

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đầy đủ cả 2 phase đúng tiến độ, giữ nguyên bản gốc `goc/`, kiểm chéo kỹ lưỡng giúp phát hiện sớm lỗi hộp lơ lửng và sót vật, nối Track ở frame 15 khớp 100% với thành viên liền trước.
- **Bài học rút ra:**
  1. Ở khoảng cách xa (> 25–35 m), tia LiDAR thường không quét tới chân người đi bộ hoặc bánh xe; luôn phải căn đáy khối theo mặt đường từ Side/Front view và giữ đúng kích thước thật thay vì co nhỏ khối theo đám điểm.
  2. Với các vật kích thước nhỏ như `Pedestrian` (~0,6 × 0,6 m), ngưỡng sai lệch 15% chỉ tương đương ~9 cm nên hai người ở frame gối nên thống nhất trước một bộ thông số `L × W × H` chuẩn ngay từ bước hiệu chỉnh để hạn chế chênh lệch khi ghép.
  3. Chạy `tools/kiem_tra.py` chỉ kiểm tra cấu trúc tệp, không thay thế được việc mở trực tiếp `nhom_p1.zip` / `nhom_p2.zip` trong CVAT để soi lỗi chất lượng bằng mắt thường.
