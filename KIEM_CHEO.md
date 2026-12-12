# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 4 → 1 | 0 | 2 Pedestrian (vỉa hè bên phải ở xa ~36.1m, 36.3m) | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 4 → 1 | 0 | Pedestrian (x=11.8, y=-5.0, ~12.9m, ngoài cùng bên trái nhóm người đi bộ vỉa hè phải) | Đặt sai `occlusion = 2`, vật thấy rõ toàn thân cần sửa thành `0` | Đã sửa |
| P1 | 4 → 1 | 0 | 2 Pedestrian (vỉa hè bên trái ~22.4m, cạnh Car x=23.7, y=6.1) | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 4 → 1 | 0 | Cyclist (bên trái ~29.8m, phía sau Car x=23.7, y=6.1) | Khối bị lơ lửng do co ngắn theo điểm LiDAR (cần thu nhỏ Side view để xác định mặt đường và kéo đáy chạm đất) | Đã sửa |
| P1 | 4 → 1 | 1 | 5 khối tương tự frame 0: 2 Pedestrian xa bên phải (~35.8m x=35.6, y=-3.8 & ~36.1m), 2 Pedestrian bên trái (~22.5m), 1 Cyclist bên trái (~28.8m) | Cùng lỗi co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 4 → 1 | 2 | 4 khối: 2 Pedestrian xa bên phải (~35.5m, ~35.9m), 1 Pedestrian bên trái (~23.0m), 1 Cyclist bên trái (~27.8m) | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 4 → 1 | 2 | 1 Pedestrian (vỉa hè bên trái ~23.0m, cạnh Pedestrian còn lại) | Sót vật — thiếu 1 Pedestrian so với cặp 2 người ở frame 0–1 | Đã sửa |
| P1 | 4 → 1 | 3 | 5 khối tương tự frame 0–1 (2 Pedestrian xa bên phải, 2 Pedestrian bên trái, 1 Cyclist bên trái) | Cùng lỗi co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 4 → 1 | 4 | 4 khối: 1 Pedestrian xa bên phải (~34.8m, người ở giữa ~35.2m đã chạm đất), 2 Pedestrian bên trái, 1 Cyclist bên trái | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 1 → 2 | 4 | 2 Pedestrian (vỉa hè bên phải ở xa ~36.1m, 36.3m) | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Chưa sửa |
| P1 | 1 → 2 | 5-6 | 1 Pedestrian bên trái 2 người đang đi người bên phải gần mình nhất đang hơi lơ lửng | Hơi lơ lửng | Chưa sửa |
| P1 | 1 → 2 | 5-6 và 9 | 1 Pedestrian (vỉa hè bên phải đứng 1 mình) | Không được box lên | Chưa sửa |
| P1 | 3 → 4 | 15, 16, 17, 18 | 2 Pedestrian vỉa hè bên trái (~24.4–25.0m, y≈8.4–9.2, đứng cạnh nhau) | Đáy khối ăn xuống đất khoảng 0,19–0,26 m (f15 ≈ −0,26 và −0,24; f16 ≈ −0,19; f17 ≈ −0,21 và −0,22). Kéo đáy lên chạm mặt vỉa hè | Chưa sửa |
| P1 | 3 → 4 | 16, 17, 18 | Pedestrian ở giữa nhóm 3 người đi bộ bên phải (~30.7 → 29.8m, y≈−4.1 → −3.8) | Đáy ăn xuống đất khoảng 0,19–0,21 m. Hai người còn lại trong nhóm chạm đất bình thường | Chưa sửa |
| P1 | 3 → 4 | 15, 16 | Pedestrian ngoài cùng bên phải (x≈23.4–23.6, y≈−8.8 đến −8.6), đặt ở gốc cây cạnh xe đạp dựng | Nghi dán nhầm vật: ảnh chỉ thấy thân cây và xe đạp dựng không người (guideline loại trừ). Vị trí này còn 150–170 điểm ở f15–f19 nhưng chỉ có khối ở f15–16, nên f17–19 mâu thuẫn. Cần xác nhận rồi xóa khối hoặc bổ sung cho nhất quán | Chưa sửa |
| P1 | 3 → 4 | 16 | Pedestrian (23.6, −8.6) | `truncated = có` sai: vật lệch khoảng 20° so với trục xe, không sát mép ảnh | Chưa sửa |
| P1 | 3 → 4 | 16 | Car (31.4, 7.1), n=37 | `truncated = có` sai: vật không sát mép ảnh | Chưa sửa |
| P1 | 3 → 4 | 17, 18, 19, 20 | Car bên trái (x≈23.2–23.3, y≈6.6–6.7) | `truncated = có` sai: xe nằm giữa ảnh, bị Van che chứ không bị cắt mép. Sửa thành `không` (mức che dùng `occlusion`) | Chưa sửa |
| P1 | 3 → 4 | 19, 20 | 2 Pedestrian bên trái (cặp ở f15–18, vị trí cuối ≈ x25.0, y8.7–9.2) | Nghi sót: ở f19 còn khoảng 54 điểm, ở f20 khoảng 41 điểm (≥10) tại vị trí cũ nhưng không có khối. Kiểm tra lại; nếu vẫn thấy người thì thêm khối | Chưa sửa |
| P1 | 3 → 4 | 15–24 | Xe đỗ gần nhất bên trái (cụm điểm ~3,6–3,8 × 2,4 m tại x≈11, y≈6.5; ảnh là Mercedes đen, A-class ở f15–19, SLK ở f24) | Nghi sót nhiều frame: cụm có 500–1500 điểm ở cả 10 frame, ảnh cũng thấy xe lớn, rõ, gần nhất bên trái mà không có khối. Cần xác nhận trên CVAT | Chưa sửa |
| P1 | 3 → 4 | 17 | Car xa bên trái (~39m, x≈39) | Sát ngưỡng: ở f17 có 11 điểm (≥10) nhưng chưa có khối. Khối bắt đầu từ f18 | Chưa sửa |
| P1 | 3 → 4 | 18–24 | Car xa bên trái (x≈38.6–39.3, y≈6.4) | Khối quá nhỏ và không ổn định: rộng 1,50–1,56 m (Car tham khảo 1,8), dài 3,94 → 3,60 từ f22 (lệch 0,34 m). Khối có vẻ co theo đám điểm; guideline yêu cầu vẽ theo kích thước thật | Chưa sửa |
| P1 | 3 → 4 | 15, 16, 21, 23, 24 | Car (x≈31.0–31.5, y≈6.8–7.1) | Rộng không nhất quán: 1,99 (f15), 1,75 (f16, f21), 1,83 (f23), 1,87 (f24), lệch tới 0,24 m. Các frame ít điểm (n=37–59) bị co. Chốt một kích thước theo frame thấy rõ nhất | Chưa sửa |
| P1 | 3 → 4 | 15–22 | Van (x≈27.4 → 20.2, y≈4) | Kích thước lệch giữa frame: dài 4,90 (f15) / 4,62 (f16–18) / 4,72 (f19–22), cao 2,12 / 1,97 / 2,00 (lệch tới 0,28 m). Chốt một kích thước | Chưa sửa |
| P1 | 3 → 4 | 15, 16 | 3 Pedestrian nhóm bên phải (~31m) | f15 cả 3 khối giống hệt nhau (L0,78 W0,75 H1,84, hướng 2,90 rad), nghi copy. Sang f16 hướng đổi thành −3,12 (lệch khoảng 18°) và chiều cao đổi thành 1,91 / 1,73 / 1,74. Chỉnh lại hướng và kích thước từng người | Chưa sửa |
| P1 | 3 → 4 | 18–24 | Pedestrian ngoài cùng nhóm bên phải (~29–28m, y≈−4.5) | Dài đổi 0,77 (f17) → 0,96 (f18), +0,19 m (sát giới hạn 0,2) và lớn hơn nhiều so với tham khảo 0,6. Chỉnh lại cho khớp chân/vai | Chưa sửa |
| P1 | 3 → 4 | 18–24 | Car xa bên trái (~39m), hướng −0,13 rad | Quay đầu ra xa, trong khi các xe đỗ cùng bên đều quay về phía xe ghi hình (≈ −3,1). Đối chiếu ảnh để xem hướng có đúng không | Chưa sửa |
