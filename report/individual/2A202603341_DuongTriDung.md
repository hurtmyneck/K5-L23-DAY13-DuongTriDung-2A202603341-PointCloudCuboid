# Báo cáo Day 13 — Dương Trí Dũng, 2A202603341

 **Cách dùng mẫu này:** đổi tên file thành `<MSSV>_<HoTen>.md` (họ tên không dấu, viết liền), ví dụ `2A202600123_NguyenVanAn.md`. Đổi tên, đừng chép thành file thứ hai.
 Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
mã số, task `D13-2A202603341`, 10 frame của bạn; hệ điều hành, trình duyệt, phiên bản CVAT (tên tài khoản → About); MSSV bạn ngồi cạnh. Rồi 2–3 câu: tổng bao nhiêu cuboid, frame nào ít nhất và vì sao; `selfcheck` cờ bao nhiêu cuboid trên tổng số; bạn tin phần nào nhất và phần nào còn yếu nhất (hướng, đáy, kích thước, class, vật xa).
hệ điều hành: windows 11, trình duyệt: chrome, cvat 2.82.0.
tổng cộng 55 cuboid, 


cách dùng CVAT, 3 dòng: đổi góc nhìn (nhìn từ trên xuống, xoay, dời): sử dụng chuột trái; vẽ và chỉnh một cuboid (Shape, nháy đúp, Top/Side/Front) double click để vẽ cuboid ban đầu, sử dụng các điểm đỏ ở camera top/front/side để điều chỉnh;
bật mũi tên hướng (Cuboid orientation) và xem cuboid trên ảnh camera (`preview`).

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-<frame>-3d`, `t1-<frame>-top` (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame  | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
| ------ | ---------------------------------------------------------------------- | ----------------------------------------- | -------------------------- | ------------- | ---------------------- | ----------------- |
| s01f20 | +x chỉ sang trái của xe, +y chỉ về phía sau                            | đường phẳng                               | 50                         | car           | car                    |                   |
| s01f37 | +x chỉ sang trái của xe, +y chỉ về phía sau                            | đường phẳng                               | 45                         | car           | car                    |                   |

3 điều **chỉ camera** cho biết và 3 điều **chỉ LiDAR** cho biết, lấy từ chính hai frame trên.
Chỉ camera cho biết:
Màu sắc của vật (xe trắng, xe đỏ, áo người đi bộ).
Loại xe cụ thể (taxi, xe buýt, xe tải nhẹ…) và đầu hay đuôi xe, vì dựa vào đèn, kính, biển số.
Biển báo và đèn tín hiệu (chữ, màu đèn đỏ hoặc xanh).
Chỉ lidar cho biết:
Khoảng cách đến vật, tính bằng mét.
Kích thước theo mét (dài, rộng, cao) của vật.
Độ cao mặt đường

Tám frame lướt:

| Frame                 | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
| --------------------- | ------------------------------------------------ | ---------------- |
| pointcloud/s02f07.pcd |                                                  |                  |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật                              | Frame, idx | Class   | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3?           |
| -------------------------------- | ---------- | ------- | ----------------------- | --------------- | ----------------------------- | ------------------------------------ |
| (a) xe con gần                   | s01f20     | car     | có                      | có              | có                            | 4,4 – 5,3    1,80 – 2,10 1,65 – 2,10 |
| (b) xe buýt hoặc xe tải          | s01f20     | bus     | có                      | có              | có                            | 10,0 – 12,5 2,50 – 2,60 3,00 – 3,50  |
| (c) người đi bộ hoặc xe hai bánh | s01f37     | cyclist | có                      | có              | có                            | 1,8 – 2,3 0,70 – 0,95 1,40 – 1,80    |

vòng hiệu chuẩn: cuboid của bạn lệch so với các bạn ở điểm nào, cả lớp chốt cách hiểu guideline nào? Chủ yếu là bị lệch nhẹ xuống dưới so với mặt đường

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng                           | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết)                                                               | Thấy gì trên point cloud                    | Hệ quả khi gán (theo guideline)            |
| ------------------------------------ | ----------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------ |
| 1. Bóng che                          | s01f37                  | xe ở sau bị xe trước cản                                                               | point cloud của xe bị cản bị khuất một phần | khó xác định đúng kích thước của xe bị gán |
| 2. Thưa ở xa                         | s01f20                  | xe ở xa nên lidar không quét được chi tiết                                             | point cloud bị thưa                         | nếu đủ point ở biên thì vẫn gán được       |
| 3. Phản xạ thấp / ít điểm bất thường | s02f27                  | xe ở gần mà ít điểm thì có thể bị các yếu tố môi trường ảnh hưởng đến lidar            | point cloud bị thưa                         | nếu đủ point ở biên thì vẫn gán được       |
| 4. Điểm lạ                           | s04f00                  | điểm lạ xuất hiện ở xa, có thể không phải là xe, hoặc có thể là xe nhưng bị khuất nặng | một(vài) cụm điểm nhỏ gần nhau              | không gán được do không nhận diện được     |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z      | h     | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
| -------------------------- | ------ | ----- | --------------- | ------ | --------------- | ------- | -------------------------------------- |
| s01f20, 1, car             | -0.947 | 1.367 | -1.630          | 8.23   | 8.28            | 270.5   | chạm đường (gap 0.09 m)                |
| s01f20, 2, car             | -1.039 | 1.496 | -1.787          | 3.75   | 3.89            | 267.9   | chạm đường (gap 0.06 m)                |
| s01f20, 3, bus             | -0.297 | 3.146 | -1.870          | 17.07  | 17.07           | 270     | chạm đường (gap 0.11 m)                |

- Gần nhất: s03f06, idx 3, Car: dist_m = 3,09 m; r = 3,27 m.
- Xa nhất: s01f37, idx 5, Car: dist_m = 43,41 m; r = 43,42 m.
- r lớn hơn dist_m vì tính cả z; chênh lệch ở vật gần (0,18 m) rõ hơn vật xa (0,01 m).

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
| -------------------------- | ---------- | --------------------- |
| s03f06, 3, Car             | 3.09       | 2210                  |
| s03f46, 3, Car             | 14.60      | 784                   |
| s05f18, 3, Car             | 25.11      | 303                   |
| s01f20, 6, Car             | 33.34      | 113                   |

Quy luật: xa gấp khoảng 2,3 lần (14,60 → 33,34 m) thì số điểm còn khoảng 14 %. Cùng xu hướng với đường cong bài giảng nhưng giảm chậm hơn (718 → 72 điểm, còn khoảng 10 %); ở cả bốn khoảng, số điểm của tôi (2210, 784, 303, 113) đều cao hơn mức bài giảng (1968, 718, 214, 72). 


## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) hai câu, nói từ phía model sẽ học trên nhãn này: model sẽ học nhận diện vật thể trên nhãn này
vì sao nhãn 3D đo bằng mét chứ không phải pixel: vì pixel có khoảng cách không bằng nhau, cũng để thuận tiện cho việc sử dụng
vì sao vật thưa điểm cần quy tắc riêng: vì điểm thưa khó xác định biên hơn
 (b) Dùng AI? Sử dụng claude.
