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
| P1 | 1 → 2 | 4 | 2 Pedestrian (vỉa hè bên phải ở xa ~36.1m, 36.3m) | Khối bị co ngắn theo điểm LiDAR, đáy lơ lửng không chạm mặt đường | Đã sửa |
| P1 | 1 → 2 | 5-6 | 1 Pedestrian bên trái 2 người đang đi người bên phải gần mình nhất đang hơi lơ lửng | Hơi lơ lửng | Đã sửa |
| P1 | 1 → 2 | 5-6 và 9 | 1 Pedestrian (vỉa hè bên phải đứng 1 mình) | Không được box lên | Đã sửa (đã thêm frame 5–8; frame 9 LiDAR không quét được nên không gán) |
| P1 | 3 → 4 | 18 | Car gần bên trái (x≈38.6–39.3, y≈6.4) | Xe bị che một phần nhỏ bởi van nên gán occlusion=1 | Đã sửa |
| P1 | 3 → 4 | 18 | Car xa bên trái (x≈38.6–39.3, y≈6.4) | Khối hơi nhô lên so với mặt đất | Đã sửa |
| P1 | 3 → 4 | 21 | Xe van | Phần view side thừa hơi rộng ở đuôi xe | Đã sửa |
| P1 | 4 → 4 (tự rà thêm) | 20 | Xe van | Phần view side thừa hơi rộng ở đuôi xe (tương tự frame 21) | Đã sửa |
| P2 | 2 → 3 | 9 | Pedestrian (x≈15.0, y≈-5.1) | Khác gid: M2 dùng 7, M3 dùng 14 |  Đã sửa |
| P2 | 2 → 3 | 9 | Car (x≈31.8, y≈6.2) | Khác gid: M2 dùng 17, M3 dùng 18 | Đã sửa |
| P2 | 2 → 3 | 9 | Cyclist (gid 15) | Chiều dài lệch khoảng 30%: 1.80m và 2.34m | Đã sửa (còn 2.04m đúng với kích thước của vật) |


