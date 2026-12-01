# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước. Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42), thiếu sương mù (sương 12), mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và không có giao thông nền (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang đường đôi vạch liền vô lý, tắt đèn và hơi hở bánh trước.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (gồm cả gương chiếu hậu bên phải), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; sửa lỗi hở bánh trước, đặt xe buýt tại ngã tư cho tự nhiên, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và tăng mật độ xe/người nền lên 15–25 đối tượng.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang trước đầu xe. Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42), thiếu sương mù (sương 12), mặt đường sáng như chiều muộn, thiếu xe con, thiếu người khuất sau xe và không có giao thông nền (tối đa 40 xe, 20 người); đặc biệt lỗi va chạm nghiêm trọng khi đuôi xe buýt leo lên vỉa hè và đâm xuyên qua thân/tán cây bên đường, xe tắt đèn.
- Nhận xét nhãn: bus #1 (vis=0.94, giảm nhẹ do bị tán cây che một phần đuôi xe) và person #3 (vis=1.00) đều có box và mask ôm rất sát vật thể (mask xe buýt tách chính xác phần lá cây đè lên, box bao trọn gương chiếu hậu phải), không sót hay thừa nhãn; giữ lại cả hai đối tượng.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) khi spawn để xe buýt không đè lên vỉa hè và xuyên qua cây, đặt xe tại ngã tư thay vì chắn ngang đường thẳng sát vách hầm; hạ góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70, bật đèn xe buýt và bổ sung giao thông nền (15–25 xe/người) cùng người khuất sau xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư Town03 có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang trước thân xe (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42), thiếu sương mù (sương 12), mặt đường bị bù sáng quá mức như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và không có giao thông nền (tối đa 40 xe, 20 người); xe buýt đỗ ngang vạch vàng liền trước giao lộ và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Hạ góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe buýt thay vì đi lộ hẳn bên hông, đồng thời bổ sung xe con phía trước và 15–25 xe/người nền quanh ngã tư.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang phía trước và đã xuất hiện thêm 1 xe con phía trước bên phải (car #16 có bật đèn pha). Tuy nhiên, ảnh vẫn chưa đạt kịch bản S-01 do không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng rõ, thiếu người khuất sau xe và mật độ giao thông còn thấp (chỉ 2 xe, 1 người so với tối đa 40 xe, 20 người); lỗi va chạm nghiêm trọng khi đuôi xe buýt leo lên vỉa hè và đâm xuyên qua thân/tán cây bên trái, đồng thời xe buýt tắt đèn.
- Nhận xét nhãn: Cả 3 nhãn bus #1 (vis=0.93, vùng mask tách chính xác phần thân và tán cây che khuất), person #3 (vis=1.00) và car #16 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu phải của xe buýt), không bị sót hay thừa nhãn; cả 3 đối tượng đều rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm và giới hạn lòng đường khi spawn để xe buýt không leo vỉa hè đâm vào cây; hạ góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung thêm phương tiện nền.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước. Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42), thiếu sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, thiếu người khuất sau xe và mật độ giao thông rất thấp (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch liền, tắt đèn, bánh trước bên phải leo lên vỉa hè và đầu xe chạm sát chậu cây.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (gồm cả gương chiếu hậu phải), rõ nét nên giữ lại; ngược lại, nhãn car (box xanh dương dẹt nằm ngay dưới gầm xe buýt) có visibility cực thấp (chỉ lộ một vệt mép gầm/bánh xe) nên cần lọc bỏ để tránh gây nhiễu; ngoài ra còn sót nhãn một xe buýt/tải màu đỏ ở xa phía bên phải.
- Cần cải thiện kịch bản: Giới hạn vùng spawn trong lòng đường và bật kiểm tra va chạm để xe buýt không leo vỉa hè chạm chậu cây; đặt ngưỡng lọc tự động loại bỏ nhãn có visibility < 0.15; hạ góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70, bật đèn xe buýt và bổ sung giao thông nền hợp lý.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng rõ như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang đoạn đường cong/nhập làn vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại ngã tư thay vì chắn ngang đoạn nhập làn, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang phía trước và 2 xe con (car #12 bên trái, car #7 khuất sau xe buýt). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, mật độ giao thông còn thấp (tối đa 40 xe, 20 người); lỗi vị trí nghiêm trọng khi car #12 đỗ hẳn lên vỉa hè bên trái, bánh sau xe buýt chạm mép lề đường và xe buýt tắt đèn.
- Nhận xét nhãn: bus #1 (vis=0.99), person #3 (vis=1.00) và car #12 (vis=0.94) có box và mask ôm sát vật thể (gồm cả gương phải xe buýt), rõ nét nên giữ lại; riêng car #7 (box xanh dương dẹt dưới gầm xe buýt, vis≈0.05) bị che gần như hoàn toàn, chỉ lộ một vệt gầm/bánh xe nên cần lọc bỏ để tránh nhiễu; không có vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Ràng buộc vị trí spawn đúng lòng đường để car #12 không nằm trên vỉa hè; đặt ngưỡng lọc tự động loại bỏ nhãn có visibility < 0.15; hạ góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70, bật đèn xe buýt và đặt người đi bộ ở vị trí bị che khuất một nửa ở đầu/đuôi xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong đường hầm/gầm cầu Town03 nên hoàn toàn mất hiệu ứng bầu trời (mặt trời −8°), hạt mưa rơi (mưa 42) và sương mù (sương 12) của kịch bản S-01 (mặt đường chỉ có vệt bóng phản chiếu). Xe buýt Fuso Rosa bật đèn nhưng đỗ chắn ngang bịt kín toàn bộ lòng đường hầm một cách phi thực tế; người đi bộ đi lộ hoàn toàn phía trước đuôi xe, thiếu người khuất sau xe và mật độ giao thông rất thấp (tối đa 40 xe, 20 người).
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (gồm cả gương phải xe buýt), rõ nét nên giữ lại; riêng nhãn car ở góc dưới bên trái (vis=0.03, chỉ lộ một vệt gầm/bánh xe dưới đuôi xe buýt) bị che khuất gần như hoàn toàn nên cần lọc bỏ để tránh nhiễu; không có vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm/gầm cầu khỏi vùng spawn để thể hiện đúng thời tiết đêm mưa và tránh lỗi xe buýt chặn ngang kín hầm; đặt ngưỡng lọc tự động bỏ nhãn có visibility < 0.15; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và tăng mật độ xe/người nền lên 15–25 đối tượng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); đầu và bánh trước bên phải xe buýt leo lên vỉa hè sát vách tòa nhà và xe tắt đèn.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giới hạn vùng spawn trong lòng đường để bánh trước xe buýt không leo lên vỉa hè sát tòa nhà; giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung xe con cùng 15–25 xe/người nền.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đúng Town03 tại đoạn đường cong khu dân cư, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang trước thân xe (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng rõ và lộ vân phản chiếu ô vuông thiếu tự nhiên, thiếu xe con phía trước, thiếu người khuất sau xe và không có giao thông nền (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang đường cong vô lý, tắt đèn và bánh trước chạm mép cỏ/lề đường bên phải.
- Nhận xét nhãn: bus #1 (vis=0.98) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; giới hạn xe buýt spawn đúng làn đường thẳng/ngã tư thay vì chắn ngang đường cong sát mép cỏ, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung xe con cùng 15–25 xe/người nền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang trước thân xe (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng rõ và lộ vân phản chiếu ô vuông thiếu tự nhiên, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền vô lý, tắt đèn và bánh trước chạm mép vỉa hè bên phải.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; giới hạn xe buýt spawn gọn trong lòng đường tại giao lộ thay vì đỗ ngang vạch liền chạm lề phải, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~8–10 m (khung hình cận hơn các ảnh trước) và 1 người đi bộ băng ngang phía trước gần bánh sau (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần thân dưới) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại ngã tư thay vì chắn ngang vạch vàng liền, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m (đã bật đèn pha chiếu sáng vách tường bên phải) và 1 người đi bộ băng ngang phía trước (lộ hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường vẫn bị bù sáng rõ, thiếu người khuất sau xe và mật độ giao thông thấp (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang bịt kín lòng đường sát vách tường chắn bên phải và mép vỉa hè trái rất phi thực tế.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu phải của xe buýt), rõ nét nên giữ lại; ngược lại, hai nhãn car màu xanh dương (một góc đèn/cản nhỏ sau đuôi xe buýt và một vệt dẹt ngay dưới gầm sau) bị che khuất gần như hoàn toàn (visibility rất thấp) nên cần lọc bỏ để tránh gây nhiễu; không có vật thể nào bị sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt tại khu vực ngã tư thay vì chắn ngang đoạn đường thẳng sát tường chắn; áp dụng ngưỡng lọc tự động loại bỏ các nhãn bị che khuất nặng (visibility < 0.20); giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70, dời người đi bộ sang vị trí bị che một nửa ở đầu/đuôi xe và bổ sung 15–25 xe/người nền.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang phía trước và 1 xe con bên phải (car #14 có bật đèn pha). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, thiếu người khuất sau xe và mật độ giao thông còn thấp (chỉ 2 xe, 1 người so với tối đa 40 xe, 20 người); phần đuôi xe buýt bên trái leo hẳn lên vỉa hè và xe buýt tắt toàn bộ đèn.
- Nhận xét nhãn: Cả 3 nhãn bus #1 (vis=0.99), person #3 (vis=1.00) và car #14 (vis=0.97) đều có box và mask ôm rất sát vật thể (gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả 3 đối tượng đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giới hạn vùng spawn trong lòng đường để đuôi xe buýt không leo lên vỉa hè bên trái; giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung thêm 15–25 xe/người nền.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước khu vực bánh trước (lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); phần đuôi xe buýt bên trái leo hẳn lên dải phân cách/vỉa hè, đầu xe đỗ sát vách tường chắn bên phải và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần bánh trước) và person #3 (vis=1.00) đều có box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giới hạn vùng spawn trong lòng đường tại khu vực ngã tư để đuôi xe buýt không leo lên vỉa hè/dải phân cách sát tường chắn; giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung xe con cùng 15–25 xe/người nền.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang trước đầu xe (person #3) và 1 người đứng trên vỉa hè bên phải (person #7). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị bù sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ xe nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang bịt kín hai làn đường sát mép vỉa hè vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: Cả 3 nhãn bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần bánh trước), person #3 (vis=1.00) và person #7 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (gồm cả gương chiếu hậu phải của xe buýt), không sót hay thừa nhãn; cả 3 đối tượng đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại khu vực ngã tư thay vì chắn ngang bịt kín lòng đường dân cư, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung xe con cùng 15–25 xe/người nền.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước gần bánh sau (lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền sát mép vỉa hè/tường gạch bên phải vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần thân dưới gần bánh sau) và person #3 (vis=1.00) đều có box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại khu vực ngã tư thay vì chắn ngang vạch vàng liền sát vỉa hè bên phải, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước gần bánh sau (lộ diện hoàn toàn, khung hình nối tiếp sát frame trước với xe buýt đứng yên). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền sát vỉa hè/tường gạch bên phải vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần thân dưới gần bánh sau) và person #3 (vis=1.00) có box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại khu vực ngã tư và tăng giãn cách bước lấy mẫu để tránh lặp khung hình tĩnh, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung xe con cùng 15–25 xe/người nền.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh ngã tư Town03 có xe buýt Fuso Rosa chắn ngang cách ~10–12 m (đỗ gọn trong lòng đường, không leo vỉa hè) và 1 người đi bộ băng ngang trước thân xe (lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt tắt toàn bộ đèn và đỗ ngang làn đường trước vạch dừng giao lộ.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe thay vì đi lộ hẳn bên hông, đa dạng hóa nhân vật và bổ sung xe con phía trước cùng 15–25 xe/người nền quanh ngã tư.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đúng Town03 (khu vực dưới cầu vượt), có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước gần bánh trước (lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang đường đôi vạch vàng liền vô lý, đầu xe áp sát trụ cầu vượt bên phải và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại ngã tư thoáng đãng và kiểm tra khoảng cách an toàn để đầu xe không đỗ sát trụ cầu vượt, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh ngã tư Town03 có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang phía trước gần đuôi xe (person #3), 1 xe con bật đèn pha ló ra sau đuôi xe bên trái (car #4) và 1 xe bị che khuất hoàn toàn sau bánh sau xe buýt (car #2). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), camera tự bù sáng làm mặt đường sáng như chiều muộn, thiếu người khuất sau xe và mật độ giao thông nền còn thấp (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền trước giao lộ vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do người đi bộ che một phần thân dưới), person #3 (vis=1.00) và car #4 (vis=0.58, bị đuôi xe buýt che một nửa) đều có box và mask ôm sát phần hiển thị (gồm cả gương chiếu hậu phải của xe buýt), rõ nét nên giữ lại; riêng nhãn car #2 (vis=0.00, nằm khuất hoàn toàn sau bánh sau xe buýt) không lộ diện tích ảnh nào nên cần lọc bỏ để tránh gây nhiễu; không có vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt ngưỡng lọc tự động loại bỏ nhãn có visibility < 0.15 (như car #2); điều chỉnh vị trí xe buýt tại ngã tư cho hợp lý, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung thêm 15–25 xe/người nền.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh nằm trong đường hầm/gầm cầu Town03 nên mất hoàn toàn hiệu ứng bầu trời (mặt trời −8°), hạt mưa rơi (mưa 42) và sương mù (sương 12) của kịch bản S-01. Xe buýt Fuso Rosa có bật đèn pha chiếu sáng tường gạch bên phải nhưng đỗ chắn ngang bịt kín lòng đường hầm và phần đuôi bên trái bị trụ bê tông lớn che khuất/va chạm; 1 người đi bộ băng ngang phía trước gần bánh trước (lộ diện hoàn toàn), thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người).
- Nhận xét nhãn: bus #1 (vis=0.86, mask tách chính xác phần thân xe khỏi trụ bê tông che khuất bên trái và bao gồm cả gương chiếu hậu phải) cùng person #3 (vis=1.00) đều có box và mask ôm rất sát biên vật thể, không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm/gầm cầu khỏi vùng spawn và bật kiểm tra va chạm để tránh lỗi xe buýt va chạm trụ bê tông hoặc chắn kín hầm, đồng thời thể hiện được thời tiết đêm mưa (mặt trời −12°, tắt auto-exposure, tăng mưa lên 70); dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đúng Town03 (khu vực dưới cầu vượt thép), có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang trước thân xe (lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ khung cảnh quá sáng như chiều muộn do camera tự bù sáng, không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền bịt kín lòng đường sát mép vỉa hè hai bên và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần thân dưới) và person #3 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại khu vực ngã tư thoáng đãng thay vì chắn ngang đường đôi dưới gầm cầu vượt sát vỉa hè, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh nằm trong đường hầm/gầm cầu Town03 nên hoàn toàn mất hiệu ứng bầu trời (mặt trời −8°), hạt mưa rơi (mưa 42) và sương mù (sương 12) của kịch bản S-01. Lỗi vị trí nghiêm trọng khi xe buýt Fuso Rosa đỗ chắn ngang bịt kín lòng đường hầm và bị một trụ bê tông lớn đâm xuyên/che khuất toàn bộ phần thân giữa (khu vực bánh sau), đồng thời xe tắt đèn; 1 người đi bộ đứng lộ diện hoàn toàn ngay trước chân trụ bê tông (person #3), thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người).
- Nhận xét nhãn: bus #1 (vis=0.66, mask tách chính xác hai phần thân xe bị trụ bê tông che cắt ở giữa và ôm trọn gương chiếu hậu bên phải) cùng person #3 (vis=1.00) đều có box và mask bám sát biên vật thể, không sót hay thừa nhãn; về mặt kỹ thuật gán nhãn cả hai đều chính xác và rõ nét, tuy nhiên khung hình này cần loại bỏ/sinh lại do lỗi vật lý xe va chạm trụ hầm.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm/gầm cầu khỏi vùng spawn và bật kiểm tra va chạm vật cản để tránh lỗi xe buýt bị trụ bê tông đâm xuyên hoặc chắn kín hầm, đồng thời thể hiện đúng thời tiết đêm mưa (mặt trời −12°, tắt auto-exposure, tăng lượng mưa lên 70, bật đèn xe buýt); dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh ngã tư Town03 (có vạch kẻ đường đi bộ phía trước), xe buýt Fuso Rosa chắn ngang cách ~10–12 m nằm gọn trong lòng đường, 1 người đi bộ băng ngang phía trước gần đầu xe (person #3), 1 xe con bật đèn pha ló ra sau đầu xe bên phải (car #4) và 1 xe bị che khuất hoàn toàn sau bánh sau xe buýt (car #2). Ánh sáng tối khá sát bối cảnh đêm nhưng vẫn thiếu hạt mưa rơi (mưa 42) và sương mù (sương 12), xe buýt tắt toàn bộ đèn, thiếu người khuất sau xe và mật độ giao thông nền còn thấp (tối đa 40 xe, 20 người).
- Nhận xét nhãn: bus #1 (vis=0.99), person #3 (vis=1.00) và car #4 (vis=0.46, bị đầu xe buýt che một nửa) đều có box và mask ôm rất sát phần hiển thị (bao gồm cả gương chiếu hậu bên phải của xe buýt), rõ nét nên giữ lại; riêng nhãn car #2 (vis=0.00, nằm khuất hoàn toàn sau bánh sau xe buýt) không lộ diện tích ảnh nào nên cần lọc bỏ để tránh gây nhiễu; không có vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc tự động loại bỏ nhãn có visibility < 0.15 (như car #2); duy trì vị trí spawn hợp lý tại ngã tư như khung hình này nhưng bật thêm đèn xe buýt, giảm góc mặt trời xuống −12°, tắt auto-exposure và tăng lượng mưa lên 70; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung 15–25 xe/người nền.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đúng Town03 (khu vực dưới cầu vượt thép), có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang trước thân xe (person #3, lộ diện hoàn toàn) và 1 xe con ở rất xa phía bên trái dưới gầm cầu (car #4). Sai kịch bản S-01 ở chỗ mặt đường bị camera tự bù sáng như chiều muộn (lộ vân phản chiếu ô vuông thiếu tự nhiên), không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), thiếu người khuất sau xe và mật độ giao thông nền rất thấp (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền vô lý, bánh trước bên phải chạm mép vỉa hè và tắt toàn bộ đèn.
- Nhận xét nhãn: bus #1 (vis=0.99), person #3 (vis=1.00) và car #4 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; bus #1 và person #3 lớn, rõ nét nên giữ lại toàn bộ, riêng car #4 nằm ở khoảng cách rất xa nên kích thước box khá nhỏ (có thể giữ lại hoặc lọc nếu áp ngưỡng diện tích tối thiểu).
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; giới hạn vùng spawn gọn trong lòng đường tại khu vực ngã tư để xe buýt không chắn ngang vạch liền chạm lề phải, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh tại đoạn đường dốc dẫn xuống hầm giữa hai vách tường chắn hẹp của Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước gần bánh sau (person #3, lộ diện hoàn toàn). Ánh sáng ban đêm tối tự nhiên hơn các frame trước nhưng vẫn thiếu hạt mưa rơi (mưa 42) và sương mù (sương 12); lỗi vị trí nghiêm trọng khi xe buýt đỗ chắn ngang bịt kín lòng đường dốc hẹp, phần đuôi xe bên trái bị vách tường che khuất/cắt mất một đoạn (vis=0.80) và xe tắt toàn bộ đèn, đồng thời thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người).
- Nhận xét nhãn: bus #1 (vis=0.80, mask tách chính xác phần thân xe khỏi vách tường che khuất bên trái và ôm trọn gương chiếu hậu phải) cùng person #3 (vis=1.00) đều có box và mask bám rất sát biên vật thể, không sót hay thừa nhãn; về kỹ thuật gán nhãn cả hai đều chính xác và rõ nét, tuy nhiên khung hình này nên loại bỏ/sinh lại do lỗi vị trí spawn xe buýt chắn ngang dốc hầm hẹp.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm và đoạn dốc tường chắn hẹp khỏi vùng spawn để tránh lỗi xe buýt bịt kín lối đi và bị tường che cắt đuôi; duy trì độ tối ban đêm (góc mặt trời −12°, tắt auto-exposure), tăng lượng mưa lên 70 để thấy rõ hạt mưa và bật đèn xe buýt; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m, 1 người đi bộ băng ngang phía trước gần đầu xe (person #3, lộ diện hoàn toàn) và 1 người đứng trên vỉa hè bên phải (person #20). Sai kịch bản S-01 ở chỗ khung cảnh bị camera tự bù sáng như chiều muộn, không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), thiếu xe con phía trước, thiếu người khuất sau xe và mật độ xe nền bằng 0 (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang vạch vàng liền vô lý và tắt toàn bộ đèn.
- Nhận xét nhãn: Cả 3 nhãn bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần bánh trước), person #3 (vis=1.00) và person #20 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), không sót hay thừa nhãn; cả 3 đối tượng đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; đặt xe buýt tại khu vực ngã tư thay vì chắn ngang đường đôi vạch vàng liền, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cảnh ngã tư Town03 có xe buýt Fuso Rosa chắn ngang cách ~10–12 m và 1 người đi bộ băng ngang phía trước gần giữa thân xe (person #3, lộ diện hoàn toàn). Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị camera tự bù sáng như chiều muộn, thiếu xe con phía trước, thiếu người khuất sau xe và mật độ giao thông nền bằng 0 (tối đa 40 xe, 20 người); xe buýt tắt toàn bộ đèn và đầu xe bên phải đỗ chạm sát/xuyên qua cột đèn tín hiệu trên vỉa hè.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do bị người đi bộ che một phần thân dưới và cột đèn giao thông che cắt một dải dọc ở đầu xe) cùng person #3 (vis=1.00) đều có box và mask ôm rất sát biên vật thể (tách chính xác phần cột đèn màu trắng khỏi thân xe và giữ trọn gương chiếu hậu bên phải), không sót hay thừa nhãn; cả hai đều lớn, rõ nét nên giữ lại toàn bộ.
- Cần cải thiện kịch bản: Giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70 và bật đèn xe buýt; giới hạn vùng spawn gọn trong lòng đường tại ngã tư và bật kiểm tra khoảng cách vật cản để đầu xe buýt không chạm cột đèn tín hiệu bên phải; dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe, đa dạng hóa nhân vật và bổ sung xe con cùng 15–25 xe/người nền.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đúng Town03, có xe buýt Fuso Rosa chắn ngang cách ~10–12 m (đã bật đèn pha chiếu sáng vách tường bên phải), 1 người đi bộ băng ngang phía trước gần bánh trước (person #3, lộ diện hoàn toàn) và 1 xe con khuất sau gầm đuôi xe buýt. Sai kịch bản S-01 ở chỗ không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), mặt đường bị camera tự bù sáng như chiều muộn, thiếu người khuất sau xe và mật độ giao thông nền rất thấp (tối đa 40 xe, 20 người); xe buýt đỗ chắn ngang bịt kín lòng đường sát vách tường chắn bên phải và mép vỉa hè trái rất phi thực tế.
- Nhận xét nhãn: bus #1 (vis=0.98, giảm nhẹ do người đi bộ che một phần thân dưới) và person #3 (vis=1.00) có box và mask ôm rất sát biên vật thể (bao gồm cả gương chiếu hậu bên phải của xe buýt), rõ nét nên giữ lại; ngược lại, nhãn car màu xanh dương dẹt nằm ngay dưới gầm đuôi xe buýt bên trái (vis≈0.05, chỉ lộ một vệt mép gầm/bánh xe) bị che khuất gần như hoàn toàn nên cần lọc bỏ để tránh gây nhiễu; không có vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt tại khu vực ngã tư thay vì chắn ngang đoạn đường thẳng sát tường chắn; áp dụng ngưỡng lọc tự động loại bỏ các nhãn bị che khuất nặng (visibility < 0.15); giảm góc mặt trời xuống −12°, tắt auto-exposure, tăng lượng mưa lên 70, dời người đi bộ sang vị trí bị che khuất một nửa ở đầu/đuôi xe và bổ sung 15–25 xe/người nền.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
    - Ánh sáng và thời tiết sai lệch kịch bản đêm mưa (S-01): Camera tự bù sáng (auto-exposure) làm mặt đường sáng rõ như chiều muộn (lộ vân phản chiếu ô vuông thiếu tự nhiên), không thấy hạt mưa rơi (mưa 42) hay sương mù (sương 12), đồng thời xe buýt tắt toàn bộ đèn ở đa số khung hình.
    - Lỗi vị trí spawn và va chạm vật lý: Xe buýt thường đỗ chắn ngang vạch vàng liền hoặc đoạn đường cong/hẹp một cách phi thực tế, nhiều frame bị leo vỉa hè, đâm xuyên trụ bê tông trong hầm, chạm cột đèn tín hiệu hoặc áp sát vách tường chắn; một số xe con cũng spawn nhầm lên vỉa hè.
    - Nhiễu nhãn từ vật thể bị che khuất nặng: Các xe con nằm khuất sau thân hoặc dưới gầm xe buýt (visibility từ 0.00 đến 0.05, chỉ lộ một vệt gầm/bánh xe nhỏ hoặc bị che kín hoàn toàn) vẫn được giữ lại nhãn, gây nhiễu dữ liệu huấn luyện.
- Tình huống còn thiếu: 
    - Người đi bộ bị che khuất một phần (40–60%) ở đầu hoặc đuôi xe buýt và người đi bộ khuất sau xe (hiện tại hầu hết nhân vật đều đi lộ diện hoàn toàn với vis=1.00 ngay bên hông xe và lặp lại cùng một ngoại hình).
    - Xe con xuất hiện phía trước xe buýt trong phần lớn khung hình và mật độ giao thông nền đạt chuẩn kịch bản (hiện tại đa số khung hình có mật độ nền bằng 0 hoặc chỉ 1–2 đối tượng, thấp hơn nhiều so với mức tối đa 40 xe, 20 người).
    - Hiệu ứng hạt mưa rơi rõ nét, sương mù nhẹ và quầng sáng đèn xe phản chiếu trên mặt đường ướt ban đêm.
- Đề xuất kịch bản cho lần chạy sau: 
    - Cấu hình môi trường & ánh sáng: Hạ góc mặt trời xuống −12°, tắt auto-exposure của camera, tăng lượng mưa từ 42 lên 70 (kết hợp sương mù nhẹ) và bắt buộc bật đèn pha/đèn hậu cho xe buýt cùng toàn bộ xe trong cảnh.
    - Ràng buộc vùng spawn & chống va chạm: Chỉ spawn xe buýt tại các ngã tư thoáng đãng (loại bỏ đường hầm, gầm cầu hẹp và đoạn đường cong), giới hạn tọa độ trong lòng đường, bật kiểm tra va chạm/khoảng cách an toàn với vỉa hè, cột đèn, tường chắn và tăng giãn cách bước lấy mẫu để tránh lặp khung hình tĩnh.
    - Bổ sung đối tượng & hậu xử lý nhãn: Đặt người đi bộ ở vị trí bị che khuất một nửa sau đầu/đuôi xe buýt, đa dạng hóa ngoại hình nhân vật, thêm xe con phía trước cùng 15–25 xe/người đi bộ nền; đồng thời áp ngưỡng lọc tự động loại bỏ các nhãn có visibility < 0.15.
