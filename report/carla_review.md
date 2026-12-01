# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, trời xám, mặt đường ướt có phản chiếu đèn nhưng không thấy vệt mưa rơi. Bus Rosa đậu vuông góc chắn ngang cả hai làn, người đi bộ (đồ kaki) đi giữa bus và camera, ngay chỗ cửa trước. Không có xe nào khác lộ ra. Hợp S-01 về bố cục (bus ngang đường, người băng qua phía trước), nhưng thiếu mưa thấy được.
- Nhận xét nhãn: Box bus [224,73,579,242] sát thân, có tính cả gương chiếu hậu bên phải (đúng vì là phần nhìn thấy); box person sát, vis 1.0. 14 đối tượng khác (car, 3 person) bị che hoàn toàn, bbox null, đúng là không vẽ. Không thấy vật nào bị thiếu nhãn. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bus rộng 579 px (~60% khung); với FOV 90° một xe dài ~7 m ở 10–12 m chỉ chiếm khoảng 280–340 px, nên bus đang đặt gần hơn yêu cầu, cần kiểm tra lại khoảng cách spawn. Tăng mưa lên ~70–80 và bật hạt mưa/giọt nước trên ống kính để mưa thấy rõ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường bật, mặt đường ướt bóng. Lỗi vật lý rõ: một cây thông mọc xuyên qua thân bus (gốc cây ngay bánh sau), đầu bus gần chạm tường đá bên phải. Người đi bộ tóc bạc đứng sát bánh trước, gần như dính vào thân xe. Hợp S-01 về bố cục nhưng cảnh trông không thật.
- Nhận xét nhãn: Box bus sát, vis 0.94 do tán cây che phần nóc trái; mask bus không ăn vào cành cây, tốt. Box person [620,207,48,145] sát, vis 1.0. 38 đối tượng ẩn hoàn toàn (trong đó 10 person). Không thiếu nhãn. Nhãn đúng nhưng nên loại ảnh khỏi tập train vì va chạm cây–bus.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm khi spawn bus (bounding box bus không được giao với cây, cột, tường); nếu giao thì dời bus hoặc bỏ frame. Đặt người cách thân bus ít nhất 0,5–1 m thay vì dính sát bánh xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn giao thông và hai cột đèn đường, mặt đường ướt nhẹ, sương mỏng. Bus nằm ngang ngay giữa nút giao, người đi bộ băng qua trước nửa sau của bus. Không có xe khác nhìn thấy dù kịch bản yêu cầu tới 40 xe. Đúng S-01 về bus và người, sai về mật độ giao thông.
- Nhận xét nhãn: Box bus và person sát vật; person [394,210,40,120] vis 1.0. 5 đối tượng ẩn hoàn toàn, đúng. Không có vật nhìn thấy mà thiếu nhãn. Giữ cả hai.
- Cần cải thiện kịch bản: Ở nút giao nên sinh thêm xe chờ đèn đỏ hai bên và xe đối diện để có xe con nhìn thấy (hiện không có). Có thể spawn xe trong bán kính 30–50 m quanh camera thay vì rải đều trên bản đồ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn (độ sáng TB 72), đèn đường chiếu từ trên. Bus đậu lệch, đuôi lấn lên vỉa hè sát gốc cây; thân cây che mép trái bus. Người đi bộ là phụ nữ mặc váy tối, đang đứng trên vỉa hè cạnh đuôi bus chứ không băng qua đường. Có một xe con đỏ đậu bên phải ở xa. Lệch S-01: người không băng qua phía trước bus.
- Nhận xét nhãn: Box bus vis 0.93 (cây che), mask tách đúng thân cây ra ngoài. Box person [264,200,44,123] sát. Car #16 [774,227,129,39] sát xe đỏ, vis 1.0, giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc vị trí người: điểm bắt đầu trên vỉa hè nhưng waypoint phải nằm trên làn đường, trước mũi bus 2–4 m, để frame chụp lúc người đang ở giữa đường. Bus không được spawn trên vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất gần camera (box rộng 713 px, chiếm gần hết khung bên trái), bánh trước leo lên lề có chậu hoa, thân bus hơi nghiêng. Người đi bộ băng qua ngay trước cửa bus. Bên phải là quảng trường lát gạch đỏ, một ki-ốt đỏ (đồ vật tĩnh, không phải xe). Đường ướt nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box bus và person sát, vis cao. Car #4 [444,295,77,5] chỉ là dải 5 px nhìn thấy qua gầm bus, vis 0.012: nên lọc. Ki-ốt đỏ không phải xe nên không gán là đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bus quá gần và đè lên lề: tăng khoảng cách lên đúng 10–12 m và bắt buộc 4 bánh nằm trên lane driving. Thêm ngưỡng lọc tự động: bỏ box có cạnh ngắn < 10–20 px hoặc visibility < 0.1.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường đô thị rộng, tối (độ sáng TB 73), có tường bê tông và nhà trắng hai bên. Bus nằm gọn trên làn, người đi bộ băng qua ngay trước bánh trước. Mặt đường ướt nhẹ, không có xe khác. Đây là một trong số ít frame bus đặt hợp lý; đúng S-01 trừ phần mưa và mật độ.
- Nhận xét nhãn: Box bus [180,69,628,255] gồm cả gương, sát; person [560,208,44,138] sát, vis 1.0. 10 đối tượng khác ẩn hoàn toàn. Không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Giữ ảnh này làm mẫu bố cục chuẩn. Lần sau thêm 1–2 xe chạy ở làn bên cạnh và tăng mưa để có vệt mưa và giọt nước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tối, có cây, cột đèn giao thông bên trái, nhà gạch đỏ bên phải. Bus chắn ngang, người đi bộ băng qua trước cửa giữa bus. Bên trái có xe Tesla xanh đen đậu ở làn ngược chiều, đèn bật. Mặt đường ướt, có vệt đỏ phản chiếu. Đây là frame hiếm có xe con thấy rõ.
- Nhận xét nhãn: Car #12 [0,233,207,71] vis 0.94, sát xe, bị cắt ở mép trái ảnh (truncated) nhưng nhãn đúng. Car #7 [428,283,82,18] vis 0.18 là phần xe lộ qua gầm bus: nhỏ và khó nhận, nên lọc hoặc đánh dấu ignore. Bus và person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Nhiều frame như thế này nhưng có xe con chạy (không chỉ đậu) và có xe ở làn của ego. Bổ sung thuộc tính truncated cho vật bị cắt ở mép ảnh.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh hầm/gầm cầu có trần và đèn huỳnh quang, tường gạch men trắng. Đuôi bus gần như chạm vào trụ bê tông bên trái. Mặt đường có vũng nước phản chiếu rất rõ. Người đi bộ (nữ, buộc tóc) đi cạnh đuôi bus. Trong hầm thì mưa không rơi, nên không đúng ý 'đêm mưa ngoài trời' của S-01.
- Nhận xét nhãn: Box bus [190,68,606,260] sát, vis 0.99. Person [272,208,49,138] sát. Car #2 [240,286,38,9] vis 0.03 là mảnh xe sau bus thấy qua gầm: lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại các vị trí spawn trong hầm/gầm cầu khỏi S-01 (hoặc tách thành kịch bản 'đường hầm' riêng). Kiểm tra khoảng cách tối thiểu giữa bus và trụ ≥ 0,5 m.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có nhà cao tầng trắng bên phải, đèn đường, trời xám. Bus nằm chéo nhẹ, bánh trước lấn lên vỉa hè và mũi xe sát tường nhà. Người đi bộ đi trước cửa trước bus. Đường ướt, không thấy mưa rơi, không có xe nào khác.
- Nhận xét nhãn: Box bus [107,52,614,275] vis 0.99, sát; person [506,209,43,133] sát. Không có vật thấy mà thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Đặt bus giữa lòng đường, cách mép vỉa hè ≥ 1 m. Tăng số xe và người thấy được (hiện chỉ bus + 1 người), nếu không model sẽ học 'luôn có đúng 1 người cạnh bus'.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư, đường cong, có bãi cỏ và nhà mái ngói, tối (TB 70). Bus đậu nửa trên đường, nửa đầu trên bãi cỏ. Người đi bộ đi trước bánh sau bus. Đường hơi ướt, không mưa rơi, không có xe khác.
- Nhận xét nhãn: Box bus [122,67,604,255] vis 0.98 sát; person [318,210,45,129] sát. Không thiếu nhãn. Nhãn tốt nhưng vị trí bus phi thực tế (đậu trên cỏ).
- Cần cải thiện kịch bản: Ràng buộc bus phải nằm trên lane driving của OpenDRIVE. Đổi người chính: dùng nhiều blueprint walker khác nhau (nam/nữ, trẻ em, có ô, áo mưa) vì frame này lại là người mặc đồ nâu như hầu hết lô.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có đèn đường, tường gạch và cây lá vàng bên phải. Bus ngang đường, đầu hơi lấn lên dải cỏ. Người đi bộ đi trước cửa bus, hướng sang phải. Mặt đường phản chiếu ánh đèn, không thấy mưa rơi. Không xe khác; chỉ có 3 đối tượng trong frame nên mật độ quá thấp so với 40 xe/20 người.
- Nhận xét nhãn: Box bus [157,78,544,239] sát; person [479,212,38,115] sát, vis 1.0. 1 xe ẩn hoàn toàn (xe con dẫn đầu nằm sau bus). Không thiếu nhãn.
- Cần cải thiện kịch bản: Spawn xe và người quanh camera chứ không rải toàn bản đồ, hoặc tăng density trong bán kính 50 m. Muốn có 'xe con phía trước' thì đặt xe đó giữa ego và bus, không phải sau bus.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus rất gần (box rộng 680 px, gần chạm mép trái), phố có chung cư nhiều tầng bên phải. Người đi bộ đi sát bánh sau bus, gần như chạm. Mặt đường xám đều, ướt nhẹ, sương mỏng, không mưa rơi. Không có xe khác thấy được.
- Nhận xét nhãn: Box bus [46,32,680,302] sát, vis 0.98; person [242,204,52,146] sát. 34 đối tượng ẩn hoàn toàn (13 person), không có ai lộ một phần. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi bus về 10–12 m như yêu cầu. Với 13 người đang ẩn sau bus, nên có frame cho vài người lộ ra một phần ở đầu/đuôi bus (visibility 0.2–0.6) để đúng ý 'người khuất sau xe buýt'.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tối, đèn đường bật, phía trái là khu nhà mái đỏ, phải là tường đá có đèn hắt tạo vùng chói. Mũi bus gần như chạm tường đá. Người đi bộ băng qua trước nửa phải bus. Đường ướt, có vệt phản chiếu.
- Nhận xét nhãn: Bus và person sát. Car #17 [222,235,23,29] vis 0.27 ở sau đuôi bus, chỉ khoảng 23×29 px: giữ làm mẫu khó với cờ occluded hoặc lọc nếu dùng ngưỡng 20×20 px chặt. Car #2 [256,284,80,6] vis 0.03 (mảnh dưới gầm): lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Vị trí tường đá này lặp lại ở nhiều frame (02, 13, 15, 30): thêm điều kiện không spawn quá 2 frame tại cùng một vị trí bản đồ. Kiểm tra va chạm bus–tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tối (TB 74), cột đèn bên trái, tường và nhà bên phải. Bus nằm ngang trên làn, người đi bộ băng qua trước giữa bus. Bên phải có xe thể thao đỏ đậu, đèn pha sáng. Mặt đường ướt nhẹ.
- Nhận xét nhãn: Box bus [130,66,615,263] sát; person [354,208,48,140] sát. Car #14 [779,227,181,59] vis 0.97 sát, bị cắt ở mép phải (truncated). Không thiếu nhãn. Giữ cả ba.
- Cần cải thiện kịch bản: Frame tốt. Nên thêm xe chạy về phía camera (có đèn pha chói) để tăng độ khó ban đêm. Tăng mưa để thấy hạt mưa trong vùng đèn pha.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại là tường đá ốp bên phải và cây thông bên trái. Bus đậu sát tường, người đi bộ đứng ngay trước mũi bus, sát bánh trước. Mặt đường có vũng nước phản chiếu, vẫn không thấy mưa rơi. Không có xe khác thấy được.
- Nhận xét nhãn: Box bus [175,86,564,230] vis 0.98; person [650,211,38,122] sát. 41 đối tượng ẩn hoàn toàn (11 person), không ai lộ một phần. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đổi vị trí và hướng bus (bus luôn quay đầu sang phải trong cả 30 ảnh); thêm frame bus quay trái, bus chéo 30–60°. Hạn chế lặp bối cảnh tường đá.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư, có nhà đá bên trái, hàng rào cây, ghế băng và thùng rác bên phải. Người chính đi sát bánh trước bus. Có thêm một phụ nữ áo ba lỗ xanh lá đứng trên vỉa hè bên phải. Đường ướt có phản chiếu đèn. Người phụ đứng ngoài vỉa hè, không phải 'người khuất sau xe buýt' như S-01.
- Nhận xét nhãn: Box bus [142,61,629,271] sát. Person #3 [604,207,48,145] sát. Person #7 [759,187,53,187] vis 1.0, sát, đúng là người mới thấy. Không thiếu nhãn. Giữ cả ba.
- Cần cải thiện kịch bản: Trang phục mùa hè trong đêm mưa là không hợp: dùng walker có áo mưa, ô. Nên đặt người phụ thật sự đi ra từ sau đầu/đuôi bus.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus nằm hơi chéo (đầu xa hơn đuôi), nền xa có kết cấu thép đỏ (giống cần cẩu) và tường gạch. Người đi bộ băng qua ngay trước bánh sau, bên trái bus. Mặt đường ướt nhẹ, sương mỏng, không mưa rơi. Chỉ có 3 đối tượng: bus, người và một xe ẩn.
- Nhận xét nhãn: Box bus [139,39,656,298] gồm gương, sát, vis 0.98; person [278,206,53,148] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Góc chéo nhẹ như frame này là tốt, nên chủ động random yaw bus trong ±30° quanh hướng ngang đường. Tăng mật độ quanh điểm quay.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất gần (box rộng 726 px, chiếm ~3/4 khung), lấn sang cả làn ngược chiều. Có mũi tên rẽ trên mặt đường, hàng rào gỗ và cây bên phải. Người đi bộ băng qua trước cửa giữa. Đường ướt, có vệt phản chiếu đèn, không mưa rơi.
- Nhận xét nhãn: Box bus [102,46,726,292] sát, vis 0.99; person [530,205,52,163] sát. 26 đối tượng ẩn hoàn toàn (12 person). Không thiếu nhãn.
- Cần cải thiện kịch bản: Khoảng cách bus quá gần so với yêu cầu 10–12 m. Thêm frame bus xa (15–25 m) để model học bus kích thước nhỏ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có vạch dừng, đèn tín hiệu đỏ hai bên, nhà gạch phía sau. Bus đỗ ngang giữa nút giao, người đi bộ đứng thẳng, nhìn nghiêng, ngay trước bánh sau. Đường có vài vũng nước nhỏ.
- Nhận xét nhãn: Box bus [215,80,582,237] sát. Person [501,210,27,126] hẹp vì người đứng nghiêng, box vẫn sát. Không có vật thấy mà thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Đèn đỏ nhưng không có xe nào dừng chờ: spawn xe dừng trước vạch, thêm người đứng chờ ở góc ngã tư để tăng mật độ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới đường trên cao (dầm thép vàng phía trên), nhà tầng bên phải. Mũi bus sát trụ bê tông bên phải. Người đi bộ băng qua trước bánh trước bus. Mặt đường loang lổ ướt, ánh sáng vàng ấm khá sáng, không giống đêm mưa.
- Nhận xét nhãn: Box bus [150,63,594,258] sát, vis 0.99; person [583,209,41,128] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bỏ vị trí dưới cầu cạn khỏi S-01 vì có mái che (mưa không rơi). Kiểm tra va chạm bus–trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, nền xa có cầu cạn và cột đèn. Bên trái có xe Tesla đen bật đèn pha, khuất một phần sau đuôi bus. Người đi bộ băng qua trước bánh sau. Mặt đường ướt, có vệt sáng phản chiếu. Có xe con thấy được nên gần với S-01 hơn các frame khác.
- Nhận xét nhãn: Car #4 [49,234,129,77] vis 0.58, sát phần nhìn thấy, nên bật occluded. Car #2 [307,294,6,2] chỉ 9 pixel (vis 0.001): lọc. Bus và person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cần nhiều frame có xe bị bus che một phần như frame này. Bổ sung ngưỡng lọc diện tích để loại các box vài pixel như car #2.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm/gầm cầu, đèn huỳnh quang trên trần, tường gạch men trắng. Trụ bê tông lớn ở tiền cảnh trái che đuôi bus (bus vis 0.86). Người đi bộ đi trước bánh trước. Mặt đường khô, không có dấu hiệu mưa. Không hợp 'đêm mưa ngoài trời'.
- Nhận xét nhãn: Box bus [230,74,552,249] chỉ bao phần nhìn thấy (bắt đầu từ mép trụ), đúng quy ước. Person [574,208,44,137] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Hoặc loại vị trí trong hầm khỏi S-01, hoặc tách sang kịch bản 'hầm/thiếu sáng' riêng. Đây là ca che khuất bằng vật tĩnh tốt, nhưng cần ở ngoài trời có mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô (TB 114) dưới kết cấu cầu cạn màu vàng, có bụi cây và ghế băng bên trái, mặt tiền kính xanh bên phải. Bus gần, người đi bộ băng qua trước cửa. Mặt đường ướt bóng, phản chiếu mạnh. Ánh sáng giống chiều tối có đèn hơn là đêm mưa.
- Nhận xét nhãn: Box bus [159,51,683,282] sát, vis 0.98; person [485,206,49,153] sát. Chỉ có 3 đối tượng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giảm đèn cục bộ hoặc chọn vị trí ngoài trời để giữ đúng điều kiện chập tối. Thêm xe và người ở hậu cảnh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ/hầm ngầm tối (TB 51). Lỗi nặng: một trụ bê tông xuyên thẳng qua giữa thân bus, chia bus làm hai khúc. Người đi bộ là bóng tối đứng trước trụ, rất khó thấy. Mặt đường khô. Không đúng S-01 (trong hầm, bus va chạm vật thể).
- Nhận xét nhãn: Box bus [109,59,628,274] vis 0.66 bao cả hai khúc nên chứa nhiều pixel trụ, không phải bus. Person [304,207,53,150] vis 1.0, sát nhưng độ tương phản rất thấp. Nhãn đúng với mô phỏng nhưng ảnh phi vật lý: nên loại cả frame.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm khi spawn (bbox 3D bus không giao với static mesh). Nếu muốn ca người khó thấy trong tối, sinh lại ở vị trí hợp lệ ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối nhất trong các ảnh ngoài trời (TB 40), có vạch qua đường (zebra), bùng binh cỏ bên phải, nhà mái đỏ phía sau, sương mù thấy rõ. Người đi bộ đứng giữa bus và vạch qua đường. Có xe con đỏ bật đèn pha khuất sau mũi bus. Đây là frame giống 'đêm mưa' nhất lô.
- Nhận xét nhãn: Car #6 [664,235,57,36] vis 0.46, nên bật occluded, giữ. Car #2 [294,283,3,3] chỉ 7 pixel: lọc. Bus và person sát; person tối nhưng vẫn phân biệt được. Không thiếu nhãn.
- Cần cải thiện kịch bản: Nên giữ, và thêm frame người đang đi trên vạch qua đường. Nhiều vị trí có vạch qua đường hơn là chặn bus giữa đường không có vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray/cầu cạn (dầm vàng), nhà tầng bên phải, ánh sáng ấm khá sáng. Bus ngang đường, người đi bộ băng qua trước cửa bus. Mặt đường ướt có nhiều vệt sáng. Ở xa dưới gầm cầu có một xe rất nhỏ.
- Nhận xét nhãn: Box bus [211,52,654,279] sát; person [482,209,48,146] sát. Car #4 [113,230,9,4] vis 1.0 nhưng chỉ 9×4 px, dưới ngưỡng 20×20: lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe ở khoảng 20–40 m để có box xe cỡ vừa thay vì chỉ có xe quá xa. Vị trí dưới cầu cạn lặp lại (20, 23, 26).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối (TB 31). Một khối tường/nhà tối ở sát camera bên trái che đuôi bus. Người đi bộ đứng sát đuôi bus, gần như hòa vào nền tối. Mặt đường ướt, có vệt sáng từ đèn tường bên phải. Ca khó về ánh sáng, hợp tinh thần S-01.
- Nhận xét nhãn: Box bus [342,78,492,243] vis 0.80, bao đúng phần nhìn thấy. Person [383,209,29,131] vis 1.0, box sát nhưng độ tương phản rất thấp. Không thiếu nhãn. Giữ làm ca khó ánh sáng.
- Cần cải thiện kịch bản: Giữ frame này. Thêm vài frame như vậy nhưng có người lộ một nửa sau đuôi bus (visibility 0.3–0.6), đúng ý 'người khuất sau bus'.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố có chung cư bên phải, đèn đường. Người chính đứng ngay trước mũi bus. Có thêm một người đàn ông áo ca-rô đứng trên vỉa hè xa bên phải. Đường ướt nhẹ, không mưa rơi.
- Nhận xét nhãn: Box bus [97,61,670,274] sát, vis 0.98. Person #3 [665,206,53,152] sát. Person #29 [904,207,40,92] vis 1.0, sát, đúng. 35 đối tượng ẩn hoàn toàn. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người phụ đứng yên ở xa, không tương tác với cảnh: cho họ đi ra từ sau bus hoặc băng qua đường để tăng tính nguy hiểm.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn tín hiệu vàng, cây lớn bên trái, nhà thấp và thùng rác bên phải. Cột đèn tín hiệu đứng ngay trước mũi bus. Người đi bộ băng qua trước bánh sau. Đường ướt nhẹ, có sương.
- Nhận xét nhãn: Box bus [227,75,598,245] sát, vis 0.98 (cột đèn che một phần mũi); person [404,209,40,131] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe đang qua giao lộ phía sau và người chờ ở góc. Tăng mưa để vệt mưa thấy dưới đèn đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ tư gặp tường đá ốp có đèn hắt chói bên phải, cột đèn bên trái. Mũi bus sát tường. Người đi bộ băng qua trước bánh trước. Mặt đường ướt nhẹ, không mưa rơi.
- Nhận xét nhãn: Box bus [275,89,539,226] sát; person [599,211,38,117] sát. Car #2 [295,278,81,11] vis 0.09 là mảnh xe lộ dưới gầm: lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn số frame mỗi vị trí; lấy mẫu nhiều vị trí khác nhau trên bản đồ (khác map: Town01/05/10HD) để tránh model học thuộc nền.

## Tổng kết cả lô

**Số liệu nhanh (từ `labels_carla/objects.json`, 30 ảnh):** 30 bus, 32 person và 14 car có box; 149 person và 308 car có trong danh sách nhưng bị che hoàn toàn (bbox null). Mỗi ảnh chỉ có 2–4 vật nhìn thấy, tối đa 2 xe con. Người đi bộ chính luôn có visibility ≈ 1.0, bus 0.66–0.99.

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không thấy mưa và cảnh không đa dạng.** Không ảnh nào có vệt mưa hay giọt nước trên ống kính, chỉ có mặt đường ướt. 6 ảnh nằm trong hầm hoặc dưới cầu cạn (08, 20, 22, 23, 24, 26), nơi mưa không rơi. Bus luôn cùng một mẫu (Rosa trắng chữ CARLA), luôn nằm ngang và luôn quay đầu sang phải. Người đi bộ chính gần như luôn mặc đồ kaki/nâu, không có trẻ em, không ô hay áo mưa. Bối cảnh tường đá lặp lại ở 02, 13, 15, 30.
  2. **Đặt bus sai vật lý hoặc phi thực tế.** Bus xuyên qua cây (02) hoặc trụ bê tông (24), mũi chạm tường/trụ (13, 15, 20, 30), bánh leo vỉa hè, lề hoặc bãi cỏ (04, 05, 09, 10, 11). Bus thường gần hơn 10–12 m: box rộng 490–726 px (51–76% khung), trong khi một xe dài ~7 m ở 10–12 m với FOV 90° chỉ chiếm khoảng 280–340 px.
  3. **Mật độ thấp và nhãn vụn.** Yêu cầu tối đa 40 xe và 20 người nhưng mỗi frame chỉ thấy 0–2 xe. "Xe con phía trước" (id 2) luôn nằm sau bus nên chỉ lộ thành dải vài pixel dưới gầm. Có 8 box xe nên lọc vì quá nhỏ hoặc gần như bị che hết: 05 car#4, 07 car#7, 08 car#2, 13 car#2, 21 car#2, 25 car#2, 26 car#4, 30 car#2; 13 car#17 (23×29 px, vis 0.27) là ca ranh giới. Box và mask do mô phỏng sinh nên sát vật; không thấy vật nhìn thấy nào bị thiếu nhãn.

- Tình huống còn thiếu:
  - Người bị bus che một phần (visibility 0.2–0.7), đang bước ra từ đầu hoặc đuôi bus: đây là ý chính của S-01 nhưng hiện không có frame nào (người phụ chỉ có hai, đều đứng trên vỉa hè: 16, 28).
  - Trẻ em, người cầm ô hoặc mặc áo mưa, người đi xe hai bánh.
  - Bus quay đầu trái, bus đặt chéo, bus ở xa (15–25 m); xe con giữa ego và bus; xe ngược chiều bật đèn pha.
  - Mưa rơi thấy được, giọt nước trên ống kính, ngược sáng đèn pha.

- Đề xuất kịch bản cho lần chạy sau: sửa các tham số dưới đây, và lọc frame trước khi giao.

| Tham số | Hiện tại | Đề xuất |
|---|---|---|
| `weather.precipitation` | 42 (không thấy) | 70–90, bật `precipitation_deposits` 60–80 và `wetness` 80 |
| Vị trí spawn | Có hầm, gầm cầu, sát tường | Chỉ lane driving ngoài trời; kiểm tra va chạm bbox 3D bus với static mesh; mỗi vị trí ≤ 2 frame |
| Khoảng cách và hướng bus | Gần, luôn ngang, đầu phải | Đúng 10–12 m (thêm 15–25 m), yaw ngẫu nhiên ±30°, 50% quay trái |
| Mẫu xe buýt | Chỉ Rosa | Thêm các bus/xe tải lớn khác nếu có blueprint |
| Người đi bộ | Một người đồ kaki, luôn lộ hoàn toàn | Random nhiều blueprint walker (có trẻ em); 30–50% frame có người lộ một phần ở đầu/đuôi bus |
| Mật độ | 40 xe / 20 người rải toàn map | Spawn 8–15 xe và 5–10 người trong bán kính 50 m quanh ego; xe con dẫn đầu nằm giữa ego và bus |
| Bản đồ | Một map (lặp nền) | Thêm Town01/Town05/Town10HD |
| Lọc nhãn | Không | Bỏ box cạnh ngắn < 20 px hoặc visibility < 0.1; thêm cờ truncated cho vật cắt mép ảnh |

Nên loại hẳn 02 và 24 (va chạm vật lý); các frame trong hầm (08, 22, 24) tách khỏi S-01. Giữ 25 và 27 làm ca khó ánh sáng ban đêm.
