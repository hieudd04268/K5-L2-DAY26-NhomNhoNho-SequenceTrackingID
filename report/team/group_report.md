# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: NhomNhoNho (Lớp L2B)
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm 4 người chia đều chuỗi 25 frame (0–24) theo quy tắc gối 1 frame: Người 1 (`0–4`), Người 2 (`4–9`), Người 3 (`9–15`), Người 4 (`15–24`).
- Trong bước hiệu chỉnh (phút 20–40), cả 4 thành viên gán độc lập **frame 0 và frame 12** trên task `P1`, sau đó đặt kết quả cạnh nhau để đối chiếu số lượng vật, lớp, kích thước và hướng.
- Kết quả hiệu chỉnh có độ đồng thuận cao, chỉ phát sinh **1 điểm bất đồng** về chiếc xe buýt lớn (phân vân giữa `Truck` hay `bus`): nhóm đối chiếu [GUIDELINE.md](../../GUIDELINE.md) và chốt **là `bus` → không gán** (vì `Truck` chỉ gồm xe tải/đầu kéo, `Van` chỉ gồm xe thùng kín/minibus cỡ nhỏ), được Người 2 ghi vào [QUYET_DINH.md](../../QUYET_DINH.md).
- Sau Phase 1, nhóm tiến hành kiểm chéo vòng tròn (`1 → 2 → 3 → 4 → 1`), ghi nhận và xử lý các lỗi lơ lửng, sót vật, sai `occlusion` và thừa kích thước trong [KIEM_CHEO.md](../../KIEM_CHEO.md), ghép thành 269 khối trong `nop_bai/p1/nhom.json` và chốt commit `Phase 1` (`98474e6`).
- Sang Phase 2, các thành viên tạo task `P2` từ `nhom_p1.zip`, gộp Track bằng phím `M` và cấp `gid` tuần tự từ Người 1 đến Người 4 theo [SO_ID.csv](../../SO_ID.csv), kiểm chéo lệch `gid` giữa Người 2–3 tại frame 9 rồi ghép thành 17 Track thống nhất trong `nop_bai/p2/nhom.json`.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng báo cáo từ `tools/ghep.py` so sánh giữa lần ghép từ bản gốc (`goc/`) và sau khi nhóm kiểm chéo, sửa lỗi:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 32 dòng (265 khối ghép) | 32 dòng (269 khối ghép; đã sửa hết lỗi lơ lửng, sót vật, sai `occlusion` trong `KIEM_CHEO.md`) | Lệch kích thước > 15% (25 dòng, chủ yếu ở `Pedestrian`) và lệch hướng > 15° (7 dòng); **0** lỗi sót vật hay sai lớp tại 3 frame gối |
| Phase 2 (`khac_biet_p2.csv`) | 37 dòng (19 Track; gồm 5 lỗi `khác gid`, 1 lỗi `thiếu gid`) | 31 dòng (17 Track; **0** lỗi `khác gid`, **0** lỗi `thiếu gid`, **0** lỗi trùng `gid`) | Toàn bộ lỗi ID (`khác gid`, `thiếu gid`) đã được xử lý về 0; các dòng còn lại là lệch kích thước/hướng kế thừa từ P1 và 2 trường hợp vật ở biên khuất/rời vùng tại frame gối 4 (`gid=14`) và frame 9 (`gid=5`) |

## 4. Ba ca khó nhất

1. **Xe buýt lớn trong chuỗi (frame 0, 12 và các frame tiếp theo):**
   - *Ý kiến khác nhau:* Một số thành viên phân vân có nên gán lớp `Truck` hoặc `Van` cho chiếc xe cỡ lớn chạy phía trước hay bỏ qua.
   - *Cách nhóm chốt & lý do:* Căn cứ [GUIDELINE.md](../../GUIDELINE.md), `Truck` chỉ gồm xe tải/đầu kéo và `Van` chỉ gồm xe thùng kín/minibus cỡ nhỏ; xe buýt không nằm trong 5 lớp quy định nên nhóm chốt **không gán** và ghi rõ vào [QUYET_DINH.md](../../QUYET_DINH.md).
2. **Nhóm người đi bộ và `Cyclist` ở xa (> 25–36 m) bị thiếu điểm LiDAR ở phần chân (frame 0–6, 9):**
   - *Ý kiến khác nhau:* Khi gán ban đầu, một số thành viên chỉ bọc sát đám điểm LiDAR hiện có khiến cuboid bị co ngắn và lơ lửng trên không; riêng người đi bộ đứng một mình vỉa hè bên phải (`gid=5`) ở frame 9 vẫn thấy trên camera nhưng LiDAR không quét được điểm.
   - *Cách nhóm chốt & lý do:* Qua kiểm chéo (`4 → 1` và `1 → 2`), nhóm thống nhất kéo đáy tất cả các khối chạm mặt đường theo Side/Front view và giữ chiều cao thật (~1,75 m) bất kể thiếu điểm chân; với `gid=5` ở frame 9 do không đủ ngưỡng ≥ 10 điểm LiDAR nên không gán cuboid mới ở P1 và chỉ giữ liên kết Track theo `gid=5` ở P2.
3. **Lệch `gid` tại frame gối 9 giữa Người 2 và Người 3 (`Pedestrian` tại `x=15.0, y=-5.1` và `Car` tại `x=31.8, y=6.2`) cùng xe `Car` bị che khuất nặng rồi hiện lại (`gid=17`, frame 16–24):**
   - *Ý kiến khác nhau:* Ở bản gốc Phase 2, Người 2 và Người 3 gán lệch `gid` cho 2 vật tại frame 9 (`7` vs `14` và `17` vs `18`); còn ở khúc cuối, chiếc `Car` (`gid=17`, `x≈31.4, y≈7.1`) bị che khuất nặng ở frame 16, mất dấu ở frame 17–20 rồi mới hiện lại rõ hơn ở frame 21–24.
   - *Cách nhóm chốt & lý do:* Hai thành viên đối chiếu lại [SO_ID.csv](../../SO_ID.csv) và thống nhất dùng chung `gid=7` và `gid=17` tại frame 9 (giảm số lỗi `khác gid` về 0); với `gid=17` ở khúc cuối, Người 4 giữ nguyên kích thước thật của `Car` (không co nhỏ theo đám điểm ít) và gộp chung cùng một Track `gid=17` từ frame 15 đến 24 khi xe hiện lại.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`:

- **Đinh Đức Hiếu (STT 1, frame 0–4):** Trưởng nhóm, dựng repo và `TEAM.md`, gán P1/P2 khúc `0–4`, kiểm chéo Người 2, sửa đầy đủ 9 mục kiểm chéo từ Người 4, chạy ghép và quản lý mốc nộp.
- **Doãn Thị Phương Thảo (STT 2, frame 4–9):** Giữ `QUYET_DINH.md`, gán P1/P2 khúc `4–9`, bổ sung các vật sót sau kiểm chéo, kiểm chéo khúc Người 3 ở P2 và phát hiện sớm 2 lỗi lệch `gid` tại frame 9.
- **Lê Duy Bảo (STT 3, frame 9–15):** Giữ `SO_ID.csv`, gán P1/P2 khúc `9–15`, kiểm chéo khúc Người 4 (phát hiện 3 lỗi `occlusion`, cao độ đáy và đuôi xe `Van`), phối hợp sửa khớp 100% `gid` với Người 2 và Người 4.
- **Ngô Xuân Tùng (STT 4, frame 15–24):** Giữ `KIEM_CHEO.md` (QC), gán P1/P2 khúc `15–24`, kiểm chéo khúc Người 1 (phát hiện lỗi lơ lửng, sót vật frame 2, sai `occlusion`), cấp `gid=18`, rà lệch chỗ nối và tổng hợp báo cáo nhóm.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Chốt kích thước mặc định `L × W × H` cho từng lớp nhỏ (`Pedestrian`, `Cyclist`) ngay lúc hiệu chỉnh:** Vì `Pedestrian` rộng ~0,6 m nên chỉ cần lệch 9 cm đã vượt ngưỡng 15%; quy ước khung chuẩn từ đầu giúp giảm phần lớn cảnh báo ở `khac_biet_p1.csv`.
2. **Quy ước thống nhất cao độ mặt đường (`z_bottom`) theo từng khu vực frame:** Hướng dẫn thu nhỏ Side/Front view để lấy mặt phẳng đường làm chuẩn trước khi vẽ các vật ở xa (> 25 m), tránh lỗi hộp lơ lửng hàng loạt.
3. **Chốt và khóa cứng `SO_ID.csv` theo dạng chuyển giao tuần tự (1 → 2 → 3 → 4) kèm bảng tọa độ `(x, y)` tại frame gối:** Giúp thành viên sau nhìn tọa độ gán đúng `gid` ngay từ lần đầu, tránh hoàn toàn lỗi `khác gid` phải sửa lại ở bước ghép `--track`.
