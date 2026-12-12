# Báo cáo cá nhân — Doãn Thị Phương Thảo-2A202603255

## 1. Thông tin thành viên

- Họ tên: Doãn Thị Phương Thảo
- MSSV: 2A202603255
- Email: dthao18102004@gmail.com
- STT trong nhóm: 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh nhãn tại frame 0 và frame 12.
- Phụ trách quản lý guideline, ghi nhận các trường hợp khó và quyết định thống nhất của nhóm trong `QUYET_DINH.md`.
- Gán nhãn Cuboid 3D cho các vật thể thuộc frame 4–9.
- Kiểm tra lớp, vị trí, kích thước, hướng và thuộc tính của Cuboid.
- Kiểm chéo kết quả của thành viên số 3.
- Thực hiện Tracking và đồng bộ `gid` tại các frame được phân công trong Phase 2.

## 3. Đóng góp cụ thể

### 3.1. Hiệu chỉnh (frame 0 và 12)

Hoàn thành gán nhãn tại hai frame hiệu chỉnh với kết quả:

| Frame | Số Cuboid |
|---|---:|
| 0 | 15 |
| 12 | 12 |
| **Tổng** | **27** |

Tham gia thảo luận và thống nhất cách gán nhãn giữa các thành viên.

Trong quá trình hiệu chỉnh, nhóm phát hiện một trường hợp bất đồng liên quan đến việc phân loại xe buýt. Sau khi đối chiếu guideline, nhóm thống nhất không gán xe buýt vì Bus không thuộc năm lớp quy định của bài lab. Quyết định được ghi nhận trong `QUYET_DINH.md`.

### 3.2. Phase 1 — Cuboid Annotation

Hoàn thành gán nhãn tại sáu frame thuộc khúc cá nhân.

| Frame | Số Cuboid |
|---|---:|
| 4 | 14 |
| 5 | 14 |
| 6 | 13 |
| 7 | 12 |
| 8 | 13 |
| 9 | 12 |
| **Tổng** | **78** |

Tổng số Cuboid bao gồm cả hai frame hiệu chỉnh: **105**.

- Số frame đã thực hiện: 8.
- Số Cuboid thuộc khúc cá nhân: 78.
- Số Cuboid hiệu chỉnh: 27.
- Số Track: 0.

Các trường hợp cần chú ý trong quá trình gán nhãn:

- Vật thể xuất hiện trong LiDAR nhưng nằm ngoài phạm vi ảnh camera.
- Phân biệt xe buýt, xe tải và xe Van.
- Người đi bộ đứng gần nhau hoặc bị che khuất.
- Vật thể bị cắt tại mép ảnh.
- Xác định hướng và kích thước phù hợp của Cuboid.

Đã lưu bản gốc cá nhân trước kiểm chéo và push kết quả lên GitHub tại commit `56b1830`.

### 3.3. Kiểm chéo và sửa lỗi

- Thành viên được phân công kiểm chéo: Lê Duy Bảo (Member 3).
- Phạm vi kiểm tra: frame 9–15.
- Frame gối cần đối chiếu: frame 9.
- Nội dung kiểm tra: số lượng vật thể, lớp, kích thước, hướng, vị trí và thuộc tính Cuboid.
- Trạng thái: Chưa hoàn thành.
- Số lỗi phát hiện: Chưa thống kê.
- Kết quả sau sửa: Chưa cập nhật.

### 3.4. Phase 2 — Tracking và gid

- Phạm vi phụ trách: frame 4–9.
- Nhận bàn giao gid từ Member 1 tại frame 4.
- Gộp các Cuboid của cùng một vật thể thành Track.
- Duy trì gid nhất quán giữa các frame.
- Bàn giao gid cho Member 3 tại frame 9.
- Trạng thái: Chưa thực hiện.
- Số Track: Chưa thống kê.
- Số lỗi ID Switch: Chưa thống kê.

## 4. Bằng chứng

| Sản phẩm | Đường dẫn | Trạng thái |
|---|---|---|
| Phase 1 — Bản gốc | [p1/goc/2.json](../../nop_bai/p1/goc/2.json) | Hoàn thành |
| Phase 1 — Bản cá nhân | [p1/2.json](../../nop_bai/p1/2.json) | Đã push |
| Sổ quyết định | [QUYET_DINH.md](../../QUYET_DINH.md) | Đã cập nhật |
| Sổ kiểm chéo | [KIEM_CHEO.md](../../KIEM_CHEO.md) | Chờ cập nhật |
| Sổ quản lý ID | [SO_ID.csv](../../SO_ID.csv) | Chờ Phase 2 |
| Phase 2 — Bản gốc | `nop_bai/p2/goc/2.json` | Chưa thực hiện |
| Phase 2 — Bản cá nhân | `nop_bai/p2/2.json` | Chưa thực hiện |

## 5. Tự đánh giá và bài học rút ra

### Kết quả đạt được

- Hoàn thành gán nhãn khúc cá nhân và hai frame hiệu chỉnh.
- Tham gia thống nhất guideline và xử lý trường hợp phân loại xe buýt.
- Hoàn thành lưu trữ bản gốc và đưa kết quả Phase 1 lên GitHub.

### Hạn chế

- Việc xác định chính xác vật thể cần đối chiếu đồng thời giữa point cloud và ảnh camera.
- Nhãn nháp vẫn có thể sai lớp, thiếu hoặc thừa vật thể, cần kiểm tra và chỉnh sửa thủ công.
- Chưa hoàn thành kiểm chéo và Tracking.

### Bài học rút ra

- Cần thống nhất guideline trước khi thực hiện gán nhãn trên toàn bộ chuỗi frame.
- Không chỉ dựa vào hình dạng hoặc kích thước cụm điểm LiDAR để xác định lớp vật thể.
- Việc giữ nguyên bản gốc trước kiểm chéo giúp đảm bảo khả năng truy xuất và đánh giá chất lượng dữ liệu.
- Cần phối hợp chặt chẽ giữa các thành viên tại frame gối để đảm bảo tính nhất quán của dữ liệu.

*Báo cáo sẽ được cập nhật sau khi hoàn thành kiểm chéo và Phase 2.*