# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối (`sun -8°`), mây xám, mặt đường có vệt bóng ẩm nhẹ nhưng hạt mưa (`rain=42`) gần như không thấy rõ. Xe buýt Mitsubishi Fuso Rosa chắn ngang đường nhiều làn đúng cự ly ~10–12 m và có 1 người đi bộ (`person #3`) băng qua phía trước, nhưng bánh trước xe buýt bị lơ lửng khỏi mặt đường (lỗi đặt pose cứng trên mặt đường nghiêng) và cả ngã tư trống trơn không thấy xe con hay xe lưu thông nào khác (11 `car` và 3 `person` khác đều có `visibility=0.0`).
- Nhận xét nhãn: Box và mask của `bus #1` (`579×242 px`, `vis=0.986`, bao gồm cả gương chiếu hậu phải) và `person #3` (`42×128 px`, `vis=1.00`) bám sát biên vật thể; không có vật thể nào nhìn thấy bị bỏ sót nhãn, các đối tượng khuất hoàn toàn đã được gán `bbox_xywh: null` hợp lý.
- Cần cải thiện kịch bản: Bật bước hạ vật lý (physics settling 1–2 giây) hoặc căn theo pháp tuyến mặt đường khi spawn xe buýt để bánh trước không lơ lửng; tăng `weather.rain` lên `75–85` kèm `weather.wetness = 85` và đặt xe con phụ ở làn bên cạnh thay vì đặt khuất hẳn sau lưng xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp 2 làn có tường chắn bê tông cao bên phải và hàng cây vỉa hè bên trái, ánh đèn đường phản chiếu xuống mặt đường ẩm khá rõ nhưng tia mưa rất mờ. Sai lệch nặng về tính chân thực: xe buýt đặt vuông góc trên đoạn đường quá hẹp khiến đuôi xe leo lên vỉa hè trái và xuyên thẳng qua thân cây xanh (clipping), đầu xe đâm sát vỉa hè phải; dù có tới 39 actor ẩn (`29 car`, `10 person`), khung hình chỉ thấy đúng `bus #1` và `person #3`.
- Nhận xét nhãn: Mask `bus #1` (`659×271 px`, `vis=0.938`) tách đúng phần tán và gốc cây che phía trước, box `person #3` (`48×145 px`, `vis=1.00`) sát người và không thiếu nhãn, tuy nhiên ảnh bị lỗi hình học cây đâm xuyên thân xe buýt nên không tự nhiên nếu dùng huấn luyện ngữ cảnh.
- Cần cải thiện kịch bản: Ràng buộc điều kiện chọn vị trí spawn (chỉ chọn đường rộng ≥ 3–4 làn hoặc đặt xe buýt đỗ dọc theo làn với góc lệch `0°–20°`) và bật kiểm tra va chạm (`collision check`) với cây cối, vỉa hè trước khi ghi hình.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông và cột đèn đường bật sáng lúc chập tối, nhưng mặt đường trông xám lì khá khô và gần như không thấy mưa rơi dù yêu cầu mưa `42`. Có `bus #1` chắn ngang và `person #3` (vẫn cùng một mẫu nam mặc đồ kaki) đi qua phía trước; đuôi xe buýt lấn lên vỉa hè bên trái, không thấy xe con phía trước hay phương tiện lưu thông nào trên ngã tư rộng (`5 car` ẩn hoàn toàn).
- Nhận xét nhãn: Box và mask của `bus #1` (`569×240 px`, `vis=0.987`) và `person #3` (`40×120 px`, `vis=0.999`) chính xác, ôm sát cả chân người đi bộ lẫn gương xe buýt; không có nhãn nhiễu hay vật thể bị bỏ sót.
- Cần cải thiện kịch bản: Tăng `weather.precipitation_deposits` lên `70–90` và `weather.rain` lên `75` để tạo vũng nước phản chiếu đèn tín hiệu tại ngã tư; spawn ít nhất 3–5 xe lưu thông trong tầm nhìn giao lộ và đổi ngẫu nhiên blueprint người đi bộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường 2 làn gần ngã ba tường bê tông, ánh đèn đường và đèn pha xe tạo vệt sáng trên mặt nhựa ẩm đúng chất chập tối. Tuy nhiên phần đuôi `bus #1` leo hẳn lên bậc vỉa hè trái ngay sát sau gốc cây (`vis=0.926` do tán cây che góc trên trái); điểm tích cực là bên phải xuất hiện thêm 1 xe con màu đỏ sẫm (`car #16`) đang rẽ ở ngã ba đúng tinh thần có xe chạy tự do, còn 34 actor khác bị khuất.
- Nhận xét nhãn: Cả 3 đối tượng nhìn thấy gồm `bus #1` (`533×230 px`, `vis=0.926`), `person #3` (`44×123 px`, `vis=1.00`) và `car #16` (`129×39 px`, `vis=1.00`) đều có box và mask chuẩn xác, giữ lại toàn bộ được cho tập huấn luyện.
- Cần cải thiện kịch bản: Dịch tâm spawn xe buýt sang phải ~1,5 m hoặc xoay xe theo hướng làn đường để bánh sau không leo lên vỉa hè trái; cho `person #3` xuất phát lấp ló từ mũi xe buýt để tạo ca che khuất một phần thay vì đi trọn trước thân xe.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường đôi cạnh quảng trường lát gạch có bồn hoa bên phải, trời chập tối âm u, mặt đường chỉ hơi bóng nhẹ, không rõ hạt mưa. Xe buýt đặt gần camera hơn (~8–9 m, chiếm mảng lớn khung hình) với cản trước đâm sát chậu hoa trên lề phải; `person #3` đi ngang trước xe buýt, còn xe phía sau bị thân xe buýt che gần kín, chỉ lộ vệt gầm rất mảnh ngay sau chân người đi bộ.
- Nhận xét nhãn: `bus #1` (`713×316 px`, `vis=0.987`) và `person #3` (`46×156 px`, `vis=0.999`) có nhãn sát và sạch; riêng `car #4` (`77×5 px`, chỉ `55 px` nhìn thấy dưới gầm xe buýt, `vis=0.012`) quá mảnh và không thể nhận diện bằng mắt thường nên bắt buộc phải **lọc bỏ** (ví dụ đặt ngưỡng `min_visible >= 0.15` hoặc chiều cao tối thiểu `>= 15 px`).
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt ổn định `11–14 m` để không chiếm kín khung hình và tránh đâm vào chậu cây vỉa hè; bổ sung bước lọc hậu xử lý loại bỏ các box lộ qua khe gầm xe có `visibility < 0.15`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu phố nhà dân 2 tầng bên phải và tường chắn bên trái, bầu trời chập tối tối sẫm, mặt đường nhựa tối màu nhưng khô và thiếu phản chiếu nước mưa. `bus #1` nằm chắn ngang hết hai làn đường với đầu xe sát hàng rào nhà dân bên phải (tư thế đỗ phi thực tế), chỉ có duy nhất `person #3` bước sang phải, thiếu hẳn xe con phía trước và giao thông xung quanh (`8 car`, `2 person` ẩn).
- Nhận xét nhãn: Nhãn `bus #1` (`628×255 px`, `vis=0.985`) và `person #3` (`44×138 px`, `vis=1.00`) khớp sát viền đối tượng, không dư thừa nền và không sót vật thể nào trong ảnh.
- Cần cải thiện kịch bản: Đổi góc đặt xe buýt sang đỗ sát lề phải song song hướng đường, tăng độ ướt mặt đường (`weather.wetness = 80–90`) và thêm xe đỗ ven đường hoặc xe đi ngược chiều bật đèn pha để tăng độ chân thực.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bối cảnh tòa nhà gạch đỏ giống ảnh 01, trời chập tối có sọc mưa mờ và ánh đèn hậu đỏ phản chiếu dưới gầm xe buýt. Đáng chú ý bên trái có xe sedan xanh đen (`car #12`) lại spawn/chạy hẳn trên vỉa hè dành cho người đi bộ (phi thực tế), còn xe con phía sau xe buýt (`car #7`) chỉ lộ phần bánh và gầm dưới bụng xe buýt.
- Nhận xét nhãn: `bus #1` (`554×228 px`, `vis=0.986`), `person #3` (`38×119 px`, `vis=1.00`) và `car #12` (`207×71 px`, `vis=0.935`, bị cắt nhẹ ở biên trái ảnh) đều có box/mask sát vật; còn `car #7` (`82×18 px`, `885 px`, `vis=0.183`) chỉ thấy dải bánh xe dưới gầm xe buýt rất khó phân biệt hình dáng ô tô nên **nên lọc bỏ** hoặc đưa vào diện `overlap_review` thay vì giữ làm nhãn chuẩn.
- Cần cải thiện kịch bản: Sửa logic spawn xe tự do chỉ nằm trên waypoint làn đường (`LaneType.Driving`) để ô tô không leo lên vỉa hè như `car #12`, đồng thời nâng ngưỡng lọc chiều cao box tối thiểu `>= 20 px` hoặc kiểm tra che khuất gầm xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Khung cảnh nằm **bên trong hầm đường bộ có mái che kín** và đèn trần sáng, không phù hợp với kịch bản "đêm mưa ngoài trời" nhưng mặt đường trong hầm lại ướt bóng như vừa mưa xuyên qua trần hầm. Xe buýt bị ép xoay ngang kẹt cứng giữa cột trụ bê tông bên trái và tường gạch trắng bên phải (đèn pha chiếu thẳng vào tường cách ~1 m), `person #3` đi sát bánh sau.
- Nhận xét nhãn: `bus #1` (`606×260 px`, `vis=0.986`) và `person #3` (`49×138 px`, `vis=1.00`) gán nhãn chuẩn; riêng `car #2` (`38×9 px`, `185 px`, `vis=0.031`) chỉ là một vệt nhỏ xíu dưới gầm đuôi xe buýt sát gót chân người đi bộ nên cần **lọc bỏ hoàn toàn**.
- Cần cải thiện kịch bản: Loại trừ các đoạn đường hầm (`is_tunnel` / vùng dưới mái che) khỏi danh sách vị trí sinh kịch bản mưa S-01, không xoay ngang xe cỡ lớn trong không gian hẹp giữa các trụ hầm và lọc bỏ mọi box có `visibility < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố cạnh dãy chung cư màu trắng gắn nhiều cục nóng điều hòa bên phải; ánh sáng trên mặt tiền tòa nhà bị chói trắng thiếu tự nhiên trong khi mặt đường xám nhạt rất ít phản xạ mưa. Xe buýt chắn ngang sát mép vỉa hè phải, `person #3` đi ngang trước phần đầu xe, hoàn toàn vắng bóng phương tiện phụ (`2 car`, `4 person` ẩn).
- Nhận xét nhãn: Cả hai nhãn `bus #1` (`614×275 px`, `vis=0.988`) và `person #3` (`43×133 px`, `vis=1.00`) đều bám sát viền thực tế, không có nhãn thừa hay thiếu đối tượng nhìn thấy.
- Cần cải thiện kịch bản: Giảm cường độ đèn pha chiếu gần vào tường hoặc giữ khoảng cách đầu xe tới công trình tối thiểu `5 m`, tăng `weather.rain` lên `70+` và bổ sung thêm người đi bộ trên vỉa hè rộng bên phải.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua đường ven khu dân cư có bãi cỏ và hàng cây bên phải; mặt nhựa tiền cảnh lộ rõ các mảng đa giác tam giác (lỗi nối UV/shader mặt đường của bản đồ Town03 khi trời ẩm) trông khá giả. Xe buýt đặt cắt ngang khúc cua làm đầu xe chĩa thẳng vào dải cỏ ven đường, chỉ có `person #3` đi qua trước bánh sau và không có xe nào khác xuất hiện (`1 car`, `2 person` ẩn).
- Nhận xét nhãn: Box và mask của `bus #1` (`604×255 px`, `vis=0.980`) cùng `person #3` (`45×129 px`, `vis=1.00`) chuẩn xác, ôm khít vật thể, không phát sinh nhãn nhiễu.
- Cần cải thiện kịch bản: Chuyển sang bản đồ chất lượng vật liệu mặt đường cao hơn (như `Town10HD`) để tránh lỗi vân đa giác mặt đường, đồng thời đặt xe buýt bám theo tiếp tuyến làn đường cong thay vì cắt ngang lao đầu vào bãi cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường nhiều làn cạnh tường gạch thấp và cây lá vàng mùa thu, trời chập tối nhưng mặt đường hiện rõ các ô vuông bàn cờ lặp lại do lỗi phản xạ vật liệu ướt (shader tiling artifact), hạt mưa rất nhạt. Bánh trước `bus #1` hơi kênh khỏi mặt nhựa ở làn phải, chỉ có `person #3` đi ngược từ phải sang trái và tổng cộng cả cảnh chỉ có thêm 1 xe ẩn sau xe buýt (sai xa mật độ tối đa 40 xe, 20 người).
- Nhận xét nhãn: Nhãn `bus #1` (`544×239 px`, `vis=0.989`) và `person #3` (`38×115 px`, `vis=1.00`) sạch, sát biên, không bỏ sót vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Khắc phục lỗi ô vuông mặt đường bằng cách dùng map HD hoặc điều chỉnh `precipitation_deposits` kết hợp `roughness`, đồng thời kiểm soát bộ sinh giao thông spawn thực tế ít nhất `10–15` xe/người quanh khu vực camera.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đại lộ rộng nhiều làn cạnh tòa chung cư màu kem có dãy cửa cuốn tầng trệt; dù thông số là đêm mưa chập tối nhưng mặt đường sáng đều, khô ráo gần như không có vũng nước phản chiếu ánh đèn, chỉ lác đác vài vệt mưa cực mảnh. `bus #1` chắn ngang phần làn trái/giữa ở khoảng cách gần (~9 m), `person #3` đi sang trái trước bánh sau, toàn bộ 34 actor khác (`21 car`, `13 person`) đều bị khuất ngoài tầm nhìn hoặc sau công trình.
- Nhận xét nhãn: Box và mask của `bus #1` (`680×302 px`, `vis=0.978`) và `person #3` (`52×146 px`, `vis=1.00`) rất khít và chính xác; không có đối tượng nhỏ hay che khuất nhiễu.
- Cần cải thiện kịch bản: Hạ thấp thêm góc mặt trời (`sun_altitude_deg = -12°`) kết hợp bật đèn đường/đèn pha xe và tăng `weather.wetness = 90` để tạo tương phản đêm mưa rõ rệt; gom vùng spawn phương tiện về gần giao lộ trước mặt camera.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường hẹp có tường chắn bê tông cao bên phải (tương tự ảnh 02); đầu xe buýt dí sát vào bức tường bê tông làm đèn pha tạo một đốm cháy sáng tròn gắt trên tường rất phi lý. Phía sau đuôi trái xe buýt có một ô tô tối màu (`car #17`) ló phần đầu/đèn pha ra ngoài, còn một ô tô khác (`car #2`) nằm khuất ngay sau xe buýt chỉ lộ vệt gầm mỏng.
- Nhận xét nhãn: `bus #1` (`533×216 px`, `vis=0.989`) và `person #3` (`36×113 px`, `vis=1.00`) có box/mask tốt; `car #17` (`23×29 px`, `410 px`, `vis=0.265`) thấy rõ phần đầu xe và đèn pha ló ra sau đuôi xe buýt nên **nên giữ lại** làm mẫu che khuất thực tế, ngược lại `car #2` (`80×6 px`, `144 px`, `vis=0.028`) chỉ là khe gầm mỏng dưới đuôi xe buýt nên cần **lọc bỏ**.
- Cần cải thiện kịch bản: Loại bỏ vị trí spawn xe buýt chắn ngang tại hành lang tường chắn hẹp này để tránh lặp nền cảnh và lỗi đèn pha dí sát tường; áp dụng ngưỡng lọc `min_visible >= 0.15` để giữ `car #17` nhưng loại `car #2`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần trùng hoàn toàn với ảnh 04 (ngã ba cạnh tường bê tông cao, chỉ tiến lên vài mét qua khỏi gốc cây trái). Đuôi `bus #1` vẫn chồm lên vỉa hè bên trái; `person #3` bước từ phải sang trái trước thân xe, còn bên phải ngã ba có chiếc xe con màu đỏ mận (`car #14`) đang di chuyển, ánh đèn chiếu trên đường ẩm tương đối hợp lý nhưng mưa vẫn khó thấy.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`615×263 px`, `vis=0.987`), `person #3` (`48×140 px`, `vis=1.00`) và `car #14` (`181×59 px`, `vis=0.968`, chạm mép phải khung hình `x+w=960`) đều sát vật, đủ tiêu chuẩn giữ lại toàn bộ (lưu ý gắn cờ `truncated` cho `car #14` nếu xuất sang chuẩn CVAT).
- Cần cải thiện kịch bản: Tăng khoảng cách lấy mẫu không gian giữa các frame (ví dụ cách nhau tối thiểu `50 m` hoặc sang khu phố khác) để tránh trùng lặp bối cảnh với ảnh 04, đồng thời hạ xe buýt xuống đúng lòng đường.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại hành lang đường hẹp 2 làn kẹp giữa vỉa hè cao và tường chắn bê tông (giống ảnh 02, 13). Lỗi vật lý rõ rệt ở bánh sau `bus #1`: lốp xe bị lún cắt ngang xuyên chìm vào khối bê tông vỉa hè bên trái, trong khi đầu xe ép sát tường phải; `person #3` đi ngay trước bánh trước, toàn bộ 41 actor phụ (`30 car`, `11 person`) đều bị khuất sạch (`visibility=0.0`).
- Nhận xét nhãn: Mask `bus #1` (`564×230 px`, `vis=0.981`) bị cụt ngang đáy bánh sau đúng theo phần lốp chìm vào vỉa hè, box `person #3` (`38×122 px`, `vis=0.999`) ôm sát người; không thiếu nhãn nhưng lỗi lốp xe xuyên vỉa hè làm giảm chất lượng hình ảnh vật lý ở vùng bánh xe.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm collider của bánh xe với vỉa hè (`curb`) khi khởi tạo vị trí xe buýt và giới hạn số mẫu chụp trên cùng một tuyến đường tường chắn xuống tối đa 1–2 ảnh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường dân cư hẹp có hàng rào cây xanh, ghế đá và thùng rác bên phải; đây là một trong số hiếm ảnh có **2 người đi bộ** nhìn thấy: `person #3` băng qua trước đầu xe buýt và `person #7` đứng trên vỉa hè phải. Tuy nhiên cản trước xe buýt đâm lấn lên vỉa hè ngay sát lưng `person #7`, còn `person #7` mặc áo hai dây mùa hè đứng cứng đờ (idle pose) giữa kịch bản "đêm mưa" trông thiếu tự nhiên; mặt đường cũng khá khô.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`629×271 px`, `vis=0.978`), `person #3` (`48×145 px`, `vis=0.999`) và `person #7` (`53×187 px`, `vis=1.00`) đều có box và mask rất sát, không bị sót hay lẫn nền (thùng rác nghiêng bên phải không bị gán nhầm), nên giữ lại cả 3 nhãn.
- Cần cải thiện kịch bản: Gán chuyển động đi bộ (`WalkerAIController`) và trang phục áo khoác/quần dài phù hợp thời tiết mưa đêm cho toàn bộ walker phụ thay vì để đứng yên mặc đồ mùa hè sát mũi xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường đôi gần tường gạch phải và cầu sắt đỏ phía xa bên trái; trên mặt đường ướt ngay tiền cảnh lộ rất rõ các mảng ô vuông/hình thoi sáng tối đứt gãy (lỗi shader phản xạ mặt đường của CARLA). `bus #1` đỗ chắn chéo nhẹ ở cự ly gần, `person #3` đi sang phải trước bánh sau, hoàn toàn không có phương tiện nào khác ngoài 1 xe ẩn sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`656×298 px`, `vis=0.984`) và `person #3` (`53×148 px`, `vis=1.00`) chuẩn xác, bao trọn gương chiếu hậu và bàn chân người đi bộ, không có nhãn lỗi.
- Cần cải thiện kịch bản: Sửa thiết lập vật liệu mặt đường ướt hoặc đổi sang bản đồ `Town10HD` để khử hiệu ứng caro giả tạo dưới mặt đường, đồng thời tăng số lượng phương tiện lưu thông thực tế trong khung hình.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường nội khu 2 làn có hàng rào gỗ trắng thấp bên phải; chiều dài xe buýt gần bằng cả lòng đường nên đuôi xe tràn lên vỉa hè trái còn đầu xe sát rạt hàng rào trắng bên phải (không thể xoay ngang như vậy ngoài đời thực). Mặt đường chỉ hơi loáng sáng đèn, không rõ mưa rơi; toàn bộ 26 actor khác (`14 car`, `12 person`) đều có `visibility=0.0`.
- Nhận xét nhãn: Nhãn `bus #1` (`726×292 px`, `vis=0.986`) và `person #3` (`52×163 px`, `vis=1.00`) sát vật thể, rõ nét và không thiếu đối tượng nào nhìn thấy.
- Cần cải thiện kịch bản: Với đường dân cư 2 làn hẹp, cần đổi kịch bản thành xe buýt đỗ dọc sát lề phải và người đi bộ (đặc biệt trẻ em) bước từ đầu xe buýt ra làn trái để hợp lý về giao thông và tạo góc khuất tự nhiên.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư phố thương mại lớn có dãy nhà gạch đỏ bật đèn cửa kính ấm áp và dàn đèn tín hiệu đỏ; ánh sáng chập tối khá đẹp nhưng mặt đường ít phản chiếu nước mưa và giao lộ trung tâm lại vắng tanh không một bóng xe cộ dừng đèn đỏ hay người đi bộ trên vỉa hè (`4 car` ẩn). `bus #1` đỗ ngang ngay trên vạch dừng ngã tư, `person #3` đi nghiêng người sang trái.
- Nhận xét nhãn: Box và mask của `bus #1` (`582×237 px`, `vis=0.988`) cùng `person #3` (`27×126 px`, `vis=1.00`, dáng nghiêng hẹp ngang) đều bám khít biên đối tượng, không sót vật thể nào.
- Cần cải thiện kịch bản: Bố trí thêm hàng xe con dừng chờ đèn đỏ ở làn đối diện và làn rẽ ngang kèm người đi bộ sang đường theo vạch để phản ánh đúng mật độ giao lộ đô thị lúc chập tối mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới gầm cầu cạn bằng thép và trụ bê tông tròn lớn; đầu phải và gương chiếu hậu của `bus #1` đâm sát vào trụ cầu bê tông bên phải, còn cửa kính tòa nhà góc trên bên phải bị lóa trắng bất thường (lỗi cubemap/reflection). Dưới gầm cầu cạn có mái che nhưng ánh sáng và độ ẩm mặt đường không khác ngoài trời, không thấy xe cộ nào khác (`9 car`, `5 person` ẩn).
- Nhận xét nhãn: `bus #1` (`594×258 px`, `vis=0.986`, gương phải chồng lên nền trụ cầu nhưng mask vẫn tách đúng pixel gương xe) và `person #3` (`41×128 px`, `vis=1.00`) được gán nhãn chính xác, giữ lại tốt.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn từ đầu/đuôi xe buýt tới các trụ cầu cạn tối thiểu `1,5–2 m`, đồng thời thêm phương tiện bật đèn pha chạy dọc dưới gầm cầu để tận dụng các trụ cầu làm tác nhân gây che khuất tự nhiên.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ nhiều làn phía trước cầu cạn thép, mặt đường ướt phản chiếu rõ ánh đèn pha trắng của chiếc ô tô con màu xanh đen (`car #4`) đang tiến tới ở làn ngoài cùng bên trái và bị đuôi xe buýt che khuất gần nửa thân — đây là một trong số ít ảnh đạt tốt cả ánh sáng đêm ẩm lẫn tương tác che khuất nhiều phương tiện, dù `person #3` vẫn là mẫu nhân vật cũ.
- Nhận xét nhãn: `bus #1` (`687×271 px`, `vis=0.985`), `person #3` (`54×154 px`, `vis=1.00`) và `car #4` (`129×77 px`, `vis=0.580`) có box/mask rất tốt (`car #4` là mẫu `occluded` chất lượng cao cần giữ lại); riêng `car #2` (`6×2 px`, chỉ `9 px` ở mép dưới bánh sau xe buýt, `vis=0.001`) là nhiễu vi mô bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Phát huy cách bố trí xe phụ bật đèn pha lộ một phần sau đuôi/đầu xe buýt như `car #4`, nhưng cần thêm bộ lọc tự động loại bỏ các mảnh pixel xuyên khe hẹp kiểu `car #2` (`area < 400 px²` hoặc `visibility < 0.15`).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lặp lại bối cảnh **bên trong hầm đường bộ có trần bê tông** giống ảnh 08 (sai yêu cầu kịch bản mưa ngoài trời). Cột trụ hầm lớn ở tiền cảnh bên trái che khuất khoảng 14% phần đuôi của `bus #1`, đầu xe buýt lại đâm sát tường gạch men trắng bên phải; `person #3` bước sang phải gần bánh trước, 19 actor khác đều khuất hoàn toàn.
- Nhận xét nhãn: Mask và box của `bus #1` (`552×249 px`, `vis=0.862`) cắt đúng theo mép cột trụ bê tông che phía trước (chỉ bao phần nhìn thấy), `person #3` (`44×137 px`, `vis=1.00`) chuẩn xác, không có nhãn rác.
- Cần cải thiện kịch bản: Gắn bộ lọc loại bỏ các waypoint trong hầm kín khi sinh kịch bản thời tiết mưa/sương, thay bằng cảnh che khuất bởi cột đèn, biển báo hoặc trạm chờ xe buýt ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bối cảnh dưới gầm cầu cạn thép rất giống ảnh 20 và 26; mặt đường có vệt ướt nhẹ phản chiếu vạch kẻ vàng đôi. Lỗi vật lý xuất hiện ở bánh trước của `bus #1`: phần dưới lốp trước bị chìm cắt phẳng vào thềm vỉa hè bên phải (`vis=0.984`); chỉ có `person #3` đi bộ sang phải và hoàn toàn không có xe lưu thông nào khác (`1 car` ẩn).
- Nhận xét nhãn: Box và mask của `bus #1` (`683×282 px`, `vis=0.984`) cùng `person #3` (`49×153 px`, `vis=1.00`) sát phần nhìn thấy, không thiếu hay thừa đối tượng.
- Cần cải thiện kịch bản: Nâng hoặc dịch điểm đặt xe buýt lùi khỏi mép vỉa hè phải để tránh bánh trước xuyên chìm vào lề đường, đồng thời giảm tần suất lấy mẫu lặp lại dưới cùng một đoạn cầu cạn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lần thứ ba lặp lại cảnh **trong hầm kín có mái che** (cùng khu hầm với ảnh 08 và 22) nhưng mặt đường vẫn bóng ướt ánh đèn. Một trụ bê tông lớn ngay tiền cảnh chắn giữa thân xe buýt, chia `bus #1` thành hai nửa rời nhau, còn `person #3` đi ngay trước mặt cột trụ tối màu khiến trang phục nâu kaki chìm gần hết vào nền cột tối (độ tương phản cực thấp).
- Nhận xét nhãn: `person #3` (`53×150 px`, `vis=1.00`) có box chuẩn và là ca khó (low-contrast) rất đáng giữ; tuy nhiên với `bus #1` (`628×274 px`, `vis=0.660`), dù instance mask tách đúng 2 phần đầu và đuôi xe, một bounding box 2D duy nhất lại trùm lên toàn bộ cây cột bê tông to ở giữa (hơn 1/3 diện tích box là cột hầm và người), dễ gây nhiễu khi huấn luyện detector chỉ dùng box.
- Cần cải thiện kịch bản: Loại bỏ bối cảnh trong hầm khỏi kịch bản đêm mưa; với bài toán chỉ dùng 2D bounding box, cần gắn cờ kiểm tra (`split-mask review`) khi một vật thể bị cột tiền cảnh cắt rời thành hai mảnh cách xa nhau.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ người đi bộ trắng rõ nét, trời tối sẫm đúng chất chập tối muộn, đèn pha xe phản chiếu trên mặt nhựa ẩm. `bus #1` chắn ngang sau vạch sang đường, `person #3` đang băng qua trên vạch trắng, và phía sau mũi phải xe buýt có chiếc xe con màu đỏ (`car #6`) bật đèn pha ló đầu ra (~46% diện tích) khá sát với mô tả kịch bản S-01.
- Nhận xét nhãn: `bus #1` (`547×248 px`, `vis=0.987`), `person #3` (`33×117 px`, `vis=1.00`) và `car #6` (`57×36 px`, `vis=0.457`) đều sát vật và nên giữ lại; ngược lại `car #2` (`3×3 px`, vỏn vẹn `7 px` cạnh bánh sau xe buýt, `vis=0.002`) là điểm nhiễu siêu nhỏ bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Giữ bố cục giao lộ có vạch sang đường và xe ló đầu như ảnh này nhưng cho thêm người đi bộ thứ hai bước lấp ló từ sau mũi xe buýt cạnh `car #6`, đồng thời lọc bỏ các box có diện tích `< 400 px²`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại đoạn đường dưới gầm cầu cạn thép (gần giống hệt ảnh 20 và 23, kể cả lỗi lóa trắng cửa kính tòa nhà bên phải và vân ô vuông trên mặt đường ẩm). Đặc biệt bánh sau của `bus #1` bị **nhấc bổng lơ lửng khá cao trên không** phía trên vạch vàng đôi trong khi đầu xe cắm xuống sát vỉa hè phải; ở tít xa cuối đường bên trái có một chấm xe nhỏ.
- Nhận xét nhãn: `bus #1` (`654×279 px`, `vis=0.987`) và `person #3` (`48×146 px`, `vis=1.00`) có box sát vật; riêng `car #4` ở tít xa bên trái tuy không bị vật gì che (`vis=1.00`) nhưng kích thước chỉ `9×4 px` (`27 px`) quá nhỏ không còn đặc trưng hình ảnh ô tô nên cần **lọc bỏ theo ngưỡng diện tích** (min box `20×20 px`), chứng minh chỉ lọc theo `visibility` là chưa đủ.
- Cần cải thiện kịch bản: Cân bằng lại góc roll/pitch theo mặt đường để bánh sau xe buýt không bay lơ lửng, bỏ bớt các ảnh trùng đoạn cầu cạn này và kết hợp đồng thời cả hai ngưỡng lọc `min_area_px2 >= 400` lẫn `min_visible >= 0.15`.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường dẫn dốc hẹp kẹp giữa hai bức tường chắn cao tối sẫm; mặt đường đen bóng phản chiếu ánh đèn rất rõ đúng chất đêm mưa, nhưng vị trí đặt xe buýt hoàn toàn bất khả thi: phần đuôi trái của `bus #1` bị khuất/đâm xuyên vào khối tường chắn bên trái (`vis=0.797`) còn đầu xe thúc sát tường phải. `person #3` đứng sát mép tường tối bên trái nên gần như đen đặc, rất khó nhìn bằng mắt thường.
- Nhận xét nhãn: Box và mask của `bus #1` (`492×243 px`, `vis=0.797`) cắt chuẩn theo rìa bức tường trái (chỉ bao phần lộ ra), `person #3` (`29×131 px`, `vis=1.00`) bám sát bóng người tối — nhãn kỹ thuật đúng nhưng ngữ cảnh xe buýt cắm ngang giữa hai vách tường hẹp là phi lý.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang trên đường dẫn hầm/tường chắn hẹp dưới `8 m` bề rộng; bổ sung đèn đường hoặc đèn cốt xe ego chiếu nhẹ để tránh vùng tối đen mất hoàn toàn chi tiết người đi bộ, hoặc chỉ đặt xe buýt chạy dọc theo làn dốc.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại đoạn đại lộ trước tòa chung cư màu kem giống ảnh 12; mặt đường có bóng ẩm nhẹ hơn ảnh 12 nhưng vẫn hầu như không thấy hạt mưa. Lỗi vật lý rất rõ trên `bus #1`: bánh sau nhấc bổng lơ lửng khỏi mặt đường trong khi bánh trước lún chìm một phần xuống mặt nhựa; khung hình có thêm người thứ hai (`person #29` mặc áo sơ mi kẻ caro) nhưng lại đứng quay mặt úp vào tường tòa nhà bên phải.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`670×274 px`, `vis=0.980`), `person #3` (`53×152 px`, `vis=1.00`) và `person #29` (`40×92 px`, `vis=0.999`) đều có box và mask sát vật thể, kích thước đủ lớn (`> 3600 px²`) nên giữ lại tốt cho huấn luyện.
- Cần cải thiện kịch bản: Chạy mô phỏng vật lý cho hệ thống treo xe buýt chạm đất đều cả 4 bánh trước khi chụp, và thiết lập hướng đi hợp lý dọc vỉa hè cho các walker phụ như `person #29` thay vì đứng quay mặt vào tường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có dải phân cách cứng bên trái và cột đèn giao thông bên phải, bầu trời tối chập tối, mặt đường dưới gầm xe buýt hắt ánh đỏ mờ của đèn hậu xe con bị che khuất hoàn toàn phía sau (`car #2` có `visibility=0.0`, nhìn xuyên qua kính xe buýt cũng thấy chấm đèn đỏ mờ). Đầu xe buýt đỗ sát cột đèn tín hiệu bên phải, chỉ có `person #3` băng qua và vắng xe lưu thông ở các hướng khác.
- Nhận xét nhãn: `bus #1` (`598×245 px`, `vis=0.982`) và `person #3` (`40×131 px`, `vis=1.00`) có box/mask chuẩn xác; việc không sinh box cho chiếc xe phía sau chỉ hắt ánh đèn qua kính tối của xe buýt (`visible_pixels=0` trên instance mask do kính xe buýt mang nhãn `bus`) là nhất quán và hợp lý để tránh gán nhãn mơ hồ.
- Cần cải thiện kịch bản: Dịch chiếc xe con phía sau (`car #2`) lệch sang trái hoặc phải `2–3 m` để thân xe lộ ra một phần (`visibility 0.3–0.7`) thay vì bị thân xe buýt che khuất 100%, đồng thời tăng lượng mưa rơi nhìn thấy được trước ống kính.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ 6 lặp lại đoạn đường 2 làn có tường chắn bê tông cao bên phải (cùng dãy với ảnh 02, 04, 13, 14, 15). Đầu xe buýt tiếp tục dí sát tường phải gây vệt đèn pha cháy sáng tròn trên tường, đuôi xe lấn lên vỉa hè trái; dưới gầm đuôi xe buýt lộ một dải hẹp bánh xe và gầm của `car #2`, còn lại 34 actor khác (`25 car`, `9 person`) hoàn toàn không xuất hiện trong khung hình.
- Nhận xét nhãn: `bus #1` (`539×226 px`, `vis=0.985`) và `person #3` (`38×117 px`, `vis=1.00`) có nhãn sát và sạch (lưu ý dòng chữ `bus #1 vis=0.99` trên ảnh overlay là do làm tròn từ `0.985`); riêng `car #2` (`81×11 px`, `428 px`, `vis=0.094`) chỉ lộ mép bánh dưới gầm xe buýt quá dẹt (`cao 11 px`) nên **nên lọc bỏ** (`min_visible >= 0.15` hoặc `min_height >= 15–20 px`).
- Cần cải thiện kịch bản: Đa dạng hóa địa điểm trên bản đồ thay vì chụp dày đặc trên cùng đoạn đường tường bê tông, bỏ cách đặt xe con nằm chết ngay sau lưng xe buýt và nâng cường độ mưa/ướt mặt đường để thể hiện rõ điều kiện đêm mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt cứng nhắc gây lỗi vật lý, xuyên vật thể và lặp bối cảnh:** Trong cả 30 ảnh, xe buýt luôn bị ép đặt chắn ngang ~90° cách xe gắn camera 8–12 m bất chấp địa hình, dẫn tới hàng loạt lỗi phi thực tế như thân xe xuyên qua cây xanh (`097fbf54`), bánh xe bay lơ lửng trên không do độ dốc mặt đường (`0043cbf5`, `5b7d2bfe`, `d5f2d73a`, `e04b23dc`), bánh xe lún xuyên vỉa hè (`72f550e0`, `b5167bd2`, `e04b23dc`), đầu xe dí sát tường gây đốm đèn cháy sáng hoặc kẹt ngang trong hầm/vách hẹp (`40394169`, `659549ba`, `aa16401a`, `ba18d40f`, `dc597ecd`, `f49a4e3a`). Nền cảnh Town03 cũng lặp lại nhiều lần ở đoạn tường chắn bê tông (6 ảnh), gầm cầu cạn thép (4 ảnh) và trong hầm đường bộ (3 ảnh).
  2. **Đơn điệu đối tượng người đi bộ, mật độ giao thông hiển thị quá thưa và thiếu ca người bị che khuất một phần:** Cả 30/30 ảnh đều dùng đúng một mẫu nhân vật nam mặc đồ kaki (`person #3`) đi bộ hoàn toàn phía trước thân xe buýt với `visibility = 0.999–1.000` (không có ảnh nào bắt được khoảnh khắc người mới lấp ló bước ra từ sau đầu/đuôi xe buýt), và chỉ có 2/30 ảnh (`8a6f0943`, `e04b23dc`) thấy thêm 1 người phụ đứng yên cứng nhắc trên vỉa hè. Dù kịch bản yêu cầu tối đa 40 xe, 20 người và "một xe con phía trước", phần lớn actor spawn khuất sau công trình hoặc nằm trọn sau lưng xe buýt (`visibility = 0.0`), khiến 21/30 ảnh hoàn toàn không thấy chiếc `car` nào có nghĩa.
  3. **Hiệu ứng thời tiết đêm mưa mờ nhạt, lỗi shader và nhãn nhiễu ở ngưỡng `visibility` / kích thước cực nhỏ:** Mức `weather.rain = 42` hầu như không tạo được hạt mưa rõ trên ảnh 960×540, nhiều mặt đường trông khô xám hoặc lộ vân ô vuông/đa giác giả tạo (`506e3c94`, `5b7d2bfe`, `8ebd5b5d`, `d5f2d73a`), thậm chí mặt đường vẫn ướt bóng bên trong hầm có mái che (`40394169`, `aa16401a`, `ba18d40f`). Về nhãn tự động, do lấy bounding box trực tiếp từ instance mask không qua lọc ngưỡng, xuất hiện nhiều box rác chỉ vài chục pixel lộ qua khe gầm xe buýt (`2b359456` `vis=0.012`, `40394169` `vis=0.031`, `659549ba` `vis=0.028`, `a3cc7d29` `vis=0.001`, `cac46a37` `vis=0.002`, `f49a4e3a` `vis=0.094`), xe ở quá xa (`d5f2d73a` `9×4 px`, `vis=1.00`) hoặc box trùm cả cột trụ hầm cắt đôi xe buýt (`ba18d40f` `vis=0.660`).
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là **trẻ em, học sinh**, người che ô/mặc áo mưa, người dắt hoặc lái xe hai bánh) đang **bước lấp ló từ phía sau** mũi/đuôi xe buýt đang đỗ (`visibility` của `person` nằm trong vùng nguy hiểm `0.20–0.70`) thay vì luôn lộ 100% trước thân xe buýt.
  - Kịch bản xe buýt đỗ dọc sát lề phải tại trạm dừng đúng luật giao thông, xe camera hoặc ô tô làn bên cạnh đang vượt lên thì gặp người băng qua.
  - Bối cảnh đường phố Việt Nam đa dạng mà CARLA Town03 không có: ngõ hẹp khu dân cư ban ngày nhiều ô tô đỗ sát tường và người đi lại, đường phố giờ tan tầm đông đúc hỗn hợp xe buýt – ô tô – người lái xe hai bánh, sương mù dày đặc làm mờ phương tiện phía trước hoặc ngược sáng chói đèn pha/nắng chiều trong đêm mưa lớn.
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & vật lý xe buýt:** Chỉ chọn waypoint ngoài trời trên đường ≥ 2–4 làn (loại trừ `tunnel`, đường dẫn dốc hẹp có tường chắn sát hai bên, hạn chế tối đa 1–2 frame mỗi đoạn đường), đặt xe buýt đỗ dọc sát lề phải hoặc chỉ chếch `10°–25°` tại giao lộ, bật kiểm tra va chạm với cây/vỉa hè/cột cầu và cho mô phỏng chạy ổn định vật lý `1–2 giây` trước khi ghi hình để cả 4 bánh tiếp đất tự nhiên.
  - **Đa dạng hóa người đi bộ & pha che khuất:** Random hóa toàn bộ `walker.pedestrian.*` (bổ sung tỉ lệ 30–40% blueprint trẻ em, trang phục tối/sáng đa dạng, tốc độ đi/chạy `1.2–2.8 m/s`), thiết kế quỹ đạo xuất phát từ phía khuất sau đầu xe buýt tiến ra làn xe ego và chụp chuỗi liên tiếp để thu đủ các mức `visibility` của `person` từ `0.25 → 0.60 → 1.00`.
  - **Mật độ giao thông trong vùng nhìn (FOV-aware spawning):** Spawn `15–25` phương tiện (chỉ trên `LaneType.Driving`, bật đèn pha/đèn hậu) và `10–15` người đi bộ chuyển động tự nhiên trong bán kính `15–60 m` phía trước camera thay vì rải ngẫu nhiên toàn bản đồ; đặt xe con phụ lệch sang làn kế bên hoặc chiều đối diện để tạo che khuất bán phần (`visibility 0.3–0.8`).
  - **Tham số thời tiết, camera & bản đồ:** Tăng `weather.rain = 75–90`, `weather.wetness = 85–100`, `weather.precipitation_deposits = 70–90` cho ca đêm mưa; bổ sung biến thể sương mù dày (`weather.fog = 65–85`) và nhiều góc mặt trời (`sun_altitude_deg` từ `-15°`, `-6°` đến `+12°` ngược sáng), ưu tiên bản đồ chi tiết cao `Town10HD` ở độ phân giải `1280×720` hoặc `1920×1080`.
  - **Hậu xử lý nhãn tự động:** Áp dụng bộ lọc loại bỏ mọi instance có `visibility < 0.15` hoặc diện tích box quy chuẩn `< 400 px²` (kích thước tối thiểu `20×20 px` hoặc chiều cao `< 15 px`), tự động gán thuộc tính `occluded=1` khi `0.15 <= visibility < 0.75`, và đánh dấu kiểm tra thủ công các trường hợp mask bị vật cản tiền cảnh tách thành nhiều mảnh rời.
