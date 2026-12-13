# Báo cáo cá nhân — Đinh Đức Hiếu-2A202603327

## 1. Thông tin thành viên

- Họ tên: Đinh Đức Hiếu
- MSSV: 2A202603327
- Email: dinhduchieu60@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Chia việc: chia khúc frame, vai trò và vòng kiểm chéo 1 → 2 → 3 → 4 → 1, ghi vào `TEAM.md`.
- Nhắc tiến độ và deadline cho cả nhóm theo từng mốc (hiệu chỉnh, Phase 1, kiểm chéo, Phase 2).
- Ghép file của nhóm bằng `tools/ghep.py` cho cả hai phase, chép bản ghép vào `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.
- Commit, pull/merge và push các phần của mình và bản ghép lên repo nhóm.
- Gán Cuboid frame 0–4 (Phase 1), gộp Track và cấp `gid` cho khúc này (Phase 2).
- Kiểm chéo bài của Thảo (khúc 4–9).

## 3. Đóng góp cụ thể

### 3.1. Hiệu chỉnh (frame 0 và 12)

| Frame | Số Cuboid |
|---|---:|
| 0 | 15 |
| 12 | 24 |
| **Tổng** | **39** |

Khi so kết quả, cả nhóm vướng một chỗ: chiếc xe to là bus hay Truck. Mình cùng các bạn đối chiếu `GUIDELINE.md` và chốt đó là **bus**, không thuộc 5 lớp của bài, nên **bỏ nhãn Truck và không gán**. Quyết định ghi ở `QUYET_DINH.md`.

### 3.2. Phase 1 — Cuboid

| Frame | Số Cuboid |
|---|---:|
| 0 | 15 |
| 1 | 19 |
| 2 | 15 |
| 3 | 15 |
| 4 | 14 |
| **Tổng** | **78** |

Gồm 54 Pedestrian, 12 Car, 6 Van, 6 Cyclist. Khó nhất là nhóm người đi bộ đứng sát nhau bên phải và mấy người ở xa (~35 m) chỉ có ít điểm LiDAR.

Lần ghép đầu `khac_biet_p1.csv` ra 32 dòng khác biệt ở các frame gối (4, 9, 15), nhóm sửa rồi ghép lại. Bản ghép Phase 1 có 269 Cuboid.

### 3.3. Kiểm chéo và sửa lỗi

**Tùng kiểm bài mình (4 → 1):** 9 dòng trong `KIEM_CHEO.md`, đều đã sửa.

| Lỗi | Cách sửa |
|---|---|
| Pedestrian, Cyclist bị co theo điểm LiDAR, đáy lơ lửng (frame 0–4) | Vẽ lại đúng kích thước người thật, kéo đáy chạm mặt đất |
| 1 Pedestrian đặt sai `occlusion = 2` (frame 0) | Sửa thành `0` vì thấy rõ toàn thân |
| Sót 1 Pedestrian bên trái (frame 2) | Bổ sung |

Bản gốc giữ nguyên ở `nop_bai/p1/goc/1.json`, bản sau sửa ở `nop_bai/p1/1.json`.

**Mình kiểm bài Thảo (1 → 2):** 3 dòng, Thảo đã sửa.

| Frame | Lỗi |
|---|---|
| 4 | 2 Pedestrian xa bên phải lơ lửng |
| 5–6 | 1 Pedestrian bên trái hơi lơ lửng |
| 5–9 | Sót Pedestrian đứng một mình bên phải (frame 9 chỉ còn 3 điểm LiDAR nên không gán) |

### 3.4. Phase 2 — Tracking và gid

Tạo task Phase 2 từ bản ghép, gộp Cuboid frame 0–4 thành Track (`M`) và cấp `gid` 1–16 trong `SO_ID.csv`.

| Lớp | Số Track |
|---|---:|
| Car | 2 |
| Van | 1 |
| Pedestrian | 11 |
| Cyclist | 1 |
| **Tổng** | **15** |

Có một chỗ lệch: cô gái đi cạnh người gid 8 trong CVAT vẫn mang gid 11, trong khi sổ đã thống nhất là gid 16. Mình xóa track cũ, gán lại và đặt `gid = 16`, sửa sổ thành frame 0–4 cho khớp. Sau đó ghép 4 file bằng `ghep.py --track`, bản ghép có 17 Track, không còn lỗi `khác gid`, `thiếu gid`.

## 4. Bằng chứng

| Sản phẩm | Đường dẫn |
|---|---|
| Phase 1 — Bản gốc | [p1/goc/1.json](../../nop_bai/p1/goc/1.json) |
| Phase 1 — Bản sau sửa | [p1/1.json](../../nop_bai/p1/1.json) |
| Phase 1 — Bản ghép | [p1/nhom.json](../../nop_bai/p1/nhom.json) |
| Phase 2 — Bản gốc | [p2/goc/1.json](../../nop_bai/p2/goc/1.json) |
| Phase 2 — Bản cá nhân | [p2/1.json](../../nop_bai/p2/1.json) |
| Phase 2 — Bản ghép | [p2/nhom.json](../../nop_bai/p2/nhom.json) |
| Sổ quyết định / ID / kiểm chéo | [QUYET_DINH.md](../../QUYET_DINH.md), [SO_ID.csv](../../SO_ID.csv), [KIEM_CHEO.md](../../KIEM_CHEO.md) |

**Commit tiêu biểu:**

| Commit | Nội dung |
|---|---|
| `9271abf` | Chia việc và thêm các form nộp |
| `a2c6cc5` | Quyết định sau gán frame 0 và 12 |
| `ec38f1d` | P1: khúc 0–4 của người 1 |
| `16f52b6` | Cập nhật bản ghép nhóm Phase 1 |
| `bf3e83e` | Phase 2: nộp file cá nhân và sửa `SO_ID.csv` |
| `c947922` | Bản ghép nhóm Phase 2 |

## 5. Tự đánh giá và bài học rút ra

### Kết quả đạt được

- Gán 78 Cuboid frame 0–4 và 24 Cuboid frame 12, 15 Track cho khúc của mình.
- Ghép xong bản nhóm cho cả hai phase.
- Sửa hết 9 lỗi Tùng chỉ ra.

### Hạn chế

- Ban đầu vẽ khối co theo điểm LiDAR nên nhiều người đi bộ bị lơ lửng, phải sửa lại cả 5 frame.
- Mấy lần pull bị conflict và kẹt merge, làm chậm việc ghép.

### Bài học rút ra

- Khi ai push lên phải bảo nhóm là đã push lên để mọi người pull về không conflict và nếu thay đổi thì mọi người nên mỗi người 1 nhánh đẩy lên trước rồi nhóm sẽ phải tạo pull request để đẩy lên main tránh conflict
