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
- Phụ trách kiểm chéo kết quả của thành viên số 3.
- Thực hiện Tracking và đồng bộ `gid` tại các frame được phân công.
- Lưu trữ bản gốc, kiểm tra cấu trúc dữ liệu và quản lý kết quả cá nhân trên GitHub.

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
| 5 | 15 |
| 6 | 14 |
| 7 | 13 |
| 8 | 14 |
| 9 | 12 |
| **Tổng** | **78** |

**Tổng kết Phase 1:**

| Chỉ số | Kết quả |
|---|---:|
| Số frame cá nhân | 6 |
| Số frame hiệu chỉnh | 2 |
| Số Cuboid cá nhân | 78 |
| Số Cuboid hiệu chỉnh | 27 |
| Tổng số Cuboid | 105 |
| Số Track | 0 |

Các trường hợp cần chú ý trong quá trình gán nhãn:

- Vật thể xuất hiện trong LiDAR nhưng nằm ngoài phạm vi ảnh camera.
- Phân biệt xe buýt, xe tải và xe Van.
- Người đi bộ đứng gần nhau hoặc bị che khuất.
- Vật thể bị cắt tại mép ảnh.
- Xác định hướng và kích thước phù hợp của Cuboid.
- Loại bỏ nhãn thừa và bổ sung các đối tượng bị bỏ sót.

Đã lưu bản gốc cá nhân và push kết quả Phase 1 lần đầu tại commit `56b1830`. Các file cá nhân sau đó được khôi phục lên repository nhóm tại commit `19a75d3`.

### 3.3. Kiểm chéo và sửa lỗi

- Thành viên phụ trách kiểm chéo: Lê Duy Bảo (Member 3).
- Phạm vi được phân công kiểm tra: frame 9–15.
- Frame gối cần đối chiếu: frame 9.

Nội dung kiểm tra bao gồm:

- Số lượng vật thể và lớp đối tượng.
- Vị trí, kích thước, hướng và cao độ của Cuboid.
- Tính nhất quán của thuộc tính giữa các frame.
- Sự đồng nhất của `gid` tại frame gối.

Trong quá trình tự kiểm tra dữ liệu cá nhân, phát hiện các vấn đề sau:

| Vấn đề | Phương án xử lý | Trạng thái |
|---|---|---|
| Xe buýt bị phân loại thành Truck | Loại bỏ nhãn không thuộc guideline | Đã xử lý |
| Một Track Car thiếu gid tại frame 8–9 | Bổ sung gid 17 | Đã xử lý |
| Bản gốc Phase 2 chứa nhầm dữ liệu Phase 1 | Khôi phục từ backup Phase 2 | Đã xử lý |
| Xung đột Git khi đồng bộ repo | Sao lưu dữ liệu, đồng bộ và push lại | Đã xử lý |
| Một Shape Pedestrian thiếu gid tại frame 5 | Kiểm tra tính hợp lệ của vật thể và xử lý | Cần xác nhận |
| Gid 17 bị ghi sai lớp trong sổ ID | Đối chiếu và thống nhất với người giữ sổ ID | Cần xác nhận |

Việc kiểm chéo chính thức giữa các thành viên và kết quả sửa lỗi tại frame gối cần được xác nhận trong `KIEM_CHEO.md`.

### 3.4. Phase 2 — Tracking và gid

Thực hiện Tracking trên khúc cá nhân từ frame 4 đến frame 9, sử dụng kết quả Cuboid của Phase 1 làm đầu vào.

Quá trình thực hiện:

1. Sử dụng công cụ hỗ trợ ghép nháp các Cuboid của cùng một vật thể thành Track.
2. Khôi phục task Tracking trên CVAT.
3. Nhận và nhập gid theo danh sách ID của Member 1.
4. Kiểm tra tính nhất quán của gid giữa các frame.
5. Bổ sung ID cho vật thể mới xuất hiện.
6. Chuẩn bị thông tin bàn giao ID tại frame 9 cho Member 3.
7. Backup task, xuất JSON và push kết quả lên repository nhóm.

**Kết quả Tracking ban đầu:**

| Chỉ số | Kết quả |
|---|---:|
| Số frame Tracking | 6 |
| Số Cuboid đầu vào | 78 |
| Số Track | 15 |
| Số Track Car | 3 |
| Số Track Van | 1 |
| Số Track Pedestrian | 10 |
| Số Track Cyclist | 1 |

**Kết quả kiểm tra dữ liệu:**

| Chỉ số | Bản ban đầu | Bản cập nhật gần nhất |
|---|---:|---:|
| Số Track | 15 | 15 |
| Số Cuboid trong khúc cá nhân | 78 | 81 |
| Số Cuboid thiếu gid | 2 | 1 |
| Trùng gid trong cùng frame | 0 | 0 |
| Thay đổi gid trong cùng Track | 0 | 0 |

Hai Cuboid thiếu gid trong bản ban đầu thuộc cùng một Track Car tại frame 8 và frame 9. Vật thể này đã được bổ sung gid 17.

Bản cập nhật gần nhất còn một Shape Pedestrian tại frame 5 chưa có gid, cần kiểm tra và xử lý trước khi chốt chất lượng dữ liệu.

Kết quả kiểm tra bằng công cụ Python không phát hiện trùng gid trong cùng frame hoặc thay đổi gid trong một Track. Tuy nhiên, kết quả này không thay thế việc kiểm tra trực quan ID Switch và sự đồng nhất giữa các thành viên.

**Quản lý kết quả Phase 2:**

- Đã push file cá nhân `nop_bai/p2/2.json`.
- Đã phát hiện và khôi phục đúng bản gốc `nop_bai/p2/goc/2.json`.
- Commit khôi phục bản gốc: `6a69da0`.
- Giữ riêng bản gốc và bản chỉnh sửa để đảm bảo khả năng truy xuất dữ liệu.

## 4. Bằng chứng

| Sản phẩm | Đường dẫn | Trạng thái |
|---|---|---|
| Phase 1 — Bản gốc | [p1/goc/2.json](../../nop_bai/p1/goc/2.json) | Đã push |
| Phase 1 — Bản cá nhân | [p1/2.json](../../nop_bai/p1/2.json) | Đã push |
| Phase 2 — Bản gốc | [p2/goc/2.json](../../nop_bai/p2/goc/2.json) | Đã khôi phục và push |
| Phase 2 — Bản cá nhân | [p2/2.json](../../nop_bai/p2/2.json) | Đã push |
| Sổ quyết định | [QUYET_DINH.md](../../QUYET_DINH.md) | Đã cập nhật |
| Sổ quản lý ID | [SO_ID.csv](../../SO_ID.csv) | Đã có dữ liệu, cần đồng thuận cuối |
| Sổ kiểm chéo | [KIEM_CHEO.md](../../KIEM_CHEO.md) | Chờ xác nhận kết quả |

**Các commit cá nhân tiêu biểu:**

| Commit | Nội dung |
|---|---|
| `56b1830` | Nộp Cuboid Phase 1 |
| `18b5a96` | Cập nhật báo cáo cá nhân Phase 1 |
| `19a75d3` | Khôi phục dữ liệu cá nhân của cả hai Phase |
| `6a69da0` | Khôi phục đúng bản gốc Tracking Phase 2 |

## 5. Tự đánh giá và bài học rút ra

### Kết quả đạt được

- Hoàn thành gán nhãn tại hai frame hiệu chỉnh và sáu frame thuộc khúc cá nhân.
- Tham gia thống nhất guideline và xử lý trường hợp phân loại xe buýt.
- Hoàn thành Phase 1 với 105 Cuboid, trong đó có 78 Cuboid thuộc khúc cá nhân.
- Thực hiện Tracking với 15 Track và nhập gid theo danh sách của nhóm.
- Sử dụng công cụ Python để thống kê Cuboid, Track, kiểm tra gid thiếu và gid trùng.
- Phát hiện và xử lý lỗi lưu nhầm bản gốc Phase 2.
- Hoàn thành lưu trữ và push đầy đủ bốn file JSON cá nhân lên GitHub.
- Thực hiện kiểm tra cấu trúc bài nộp bằng `tools/kiem_tra.py`.

### Hạn chế

- Việc xác định vật thể cần đối chiếu đồng thời point cloud và ảnh camera.
- Nhãn tự động và Track ghép nháp có thể sai lớp, thiếu vật thể hoặc liên kết nhầm đối tượng.
- Những người đi bộ đứng gần nhau gây khó khăn trong quá trình duy trì ID.
- Cần hoàn thiện kiểm tra Shape thiếu gid và xác nhận các ID tại frame gối.
- Việc phối hợp giữa các thành viên chưa đồng đều về tiến độ, ảnh hưởng đến quá trình ghép và kiểm tra dữ liệu nhóm.
- Kết quả kiểm chéo chính thức và kiểm tra toàn chuỗi cần được xác nhận bổ sung.

### Bài học rút ra

- Cần thống nhất guideline trước khi gán nhãn trên toàn bộ chuỗi frame.
- Không chỉ dựa vào hình dạng hoặc kích thước cụm điểm LiDAR để xác định lớp vật thể.
- Tracking không đơn thuần là gộp các Cuboid mà cần xác định đúng danh tính vật thể theo thời gian.
- Cần phân biệt ID nội bộ do CVAT tạo với gid dùng chung của nhóm.
- Cần đồng bộ ID tại frame gối để tránh trùng ID và ID Switch giữa các khúc.
- Việc giữ nguyên bản gốc trước kiểm chéo giúp đảm bảo khả năng truy xuất và đánh giá chất lượng dữ liệu.
- Cần kiểm tra dữ liệu trước khi commit và đồng bộ repo thường xuyên để hạn chế xung đột Git.
- Kiểm tra tự động cần kết hợp với kiểm tra trực quan để đảm bảo chất lượng thực tế.

### Đề xuất cải tiến

- Chuẩn hóa cách bàn giao gid tại các frame gối bằng bảng tọa độ, lớp và mô tả vật thể.
- Thống nhất các trường hợp ngoại lệ trong guideline ngay từ giai đoạn hiệu chỉnh.
- Kiểm tra số lượng Cuboid, Track và thuộc tính gid ngay sau mỗi lần xuất dữ liệu.
- Phân chia thời gian rõ ràng cho gán nhãn, Tracking, kiểm chéo và xử lý lỗi.
- Thống nhất quy định sử dụng công cụ hỗ trợ tự động với Coach trước khi áp dụng vào kết quả chính thức.

### Kết luận

Qua bài lab Day 26, cá nhân đã hiểu rõ hơn quy trình xây dựng dữ liệu Cuboid 3D theo chuỗi thời gian, cách liên kết vật thể thành Track và vai trò của gid trong việc duy trì danh tính đối tượng. Bài lab cũng giúp nâng cao kỹ năng kiểm soát chất lượng dữ liệu, phối hợp nhóm và quản lý phiên bản trên GitHub.

Các sản phẩm cá nhân của hai Phase đã được đưa lên repository nhóm. Việc xác nhận chất lượng cuối cùng cần dựa trên kết quả kiểm chéo, đồng thuận gid và kiểm tra dữ liệu ghép của cả nhóm.

## 6. C?p nh?t sau ki?m ch?o

?? ti?p nh?n ph?n h?i ki?m ch?o t? ?inh ??c Hi?u v? c?p nh?t
hai Phase t?i commit `4ffbd4d`.

| Frame | V?n ?? | K?t qu? x? l? |
|---|---|---|
| 4 | Hai Pedestrian xa b?n ph?i b? l? l?ng | ?? ch?nh cao ??, ch? ki?m tr?c quan |
| 5?6 | Pedestrian b?n tr?i b? l? l?ng | ?? ch?nh cao ?? |
| 5?6 | Thi?u Pedestrian ??ng ri?ng | ?? b? sung |
| 7?8 | ??ng b? Pedestrian gid 5 | ?? b? sung v?o Phase 1 |
| 5 | Shape th?a thi?u gid | ?? lo?i b? kh?i Phase 2 |
| 9 | Thi?u Pedestrian ??ng ri?ng | Ch?a b? sung v? v?ng kh?o s?t ch? c? 3 ?i?m LiDAR |

### T?ng h?p k?t qu?

| Ch? s? | Tr??c ki?m ch?o | Sau ch?nh s?a |
|---|---:|---:|
| T?ng Cuboid Phase 1 | 105 | 109 |
| Cuboid c? nh?n Phase 1 | 78 | 82 |
| Cuboid c? nh?n Phase 2 | 81 | 80 |
| S? Track Phase 2 | 15 | 15 |
| Thi?u gid | 1 | 0 |
| Tr?ng gid trong frame | 0 | 0 |

Hai b?n g?c trong th? m?c goc/ ???c gi? nguy?n.

C?n x?c nh?n ch?nh l?ch 2 Cuboid gi?a hai Phase t?i F4 v? F5,
??ng thu?n gid 5, gid 7/14 v? th?ng tin l?p gid 17 v?i nh?m.
K?t qu? ki?m ch?o kh?c c?a Member 3 ch?a ???c x?c nh?n.
