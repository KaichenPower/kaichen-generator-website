---
title: "Máy phát điện diesel ngốn nhiều nhiên liệu hơn trước: tính ngược từ số lít mỗi giờ"
date: "2026-12-28"
excerpt: "Hóa đơn nhiên liệu tăng 15 hay 20 phần trăm hiếm khi có nghĩa là động cơ đã mòn. Bài viết bắt đầu từ số lít mỗi giờ mà tổ máy phải tiêu thụ ở tải thực tế, rồi lần lượt xem xét tải, chạy không tải, sức cản đường nạp, rò rỉ tăng áp, lượng dầu hồi của vòi phun, nhiệt độ làm mát, tỷ trọng nhiên liệu và rò rỉ — kèm những phép đo phân biệt thay đổi bình thường với hư hỏng thật."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Tổ máy phát điện diesel dạng vỏ cách âm có bảng điều khiển ở mặt trước, đặt trên sàn xưởng đã sơn](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

Lời phàn nàn gần như giống nhau ở mọi công trường: bồn được đổ dầu nhiều lần hơn năm ngoái, sổ nhiên liệu cho thấy mức tăng 15, 20, có khi 30 phần trăm, còn mọi thứ khác tổ máy vẫn khởi động và mang tải như cũ. Từ đó câu chuyện thường đi theo một trong hai hướng: hoặc tuyên bố động cơ "đã mệt" và báo giá đại tu, hoặc ai đó "vặn bơm cao áp lên" "cho chạy tốt hơn" — chính là điều chỉnh duy nhất chắc chắn làm mức tiêu thụ tệ hơn.

Chúng tôi gặp cả hai thái cực trên các tổ máy lắp ráp tại nhà máy Yangzhou của chúng tôi, và phần lớn phàn nàn về tiêu thụ cao lại kết thúc ở những nguyên nhân rẻ hơn nhiều: tải thực sự tăng, đồng hồ giờ máy âm thầm cộng dồn giờ chạy không tải, lọc gió bị bít, ống tăng áp bị nứt, một vòi phun xả dầu hồi gấp ba lần bình thường, hoặc thermostat kẹt mở từ lần thay nước làm mát trước. Mức tiêu thụ nhiên liệu là một trong số ít triệu chứng của máy phát có thể kết luận bằng phép tính trước khi ai đó cầm cờ lê.

## Bắt đầu từ con số tổ máy phải đạt

Mọi động cơ diesel có suất tiêu hao nhiên liệu riêng, thường tính bằng gam trên kilowatt-giờ ở tải định mức. Với động cơ máy phát công nghiệp cỡ 50–1000 kW, dải thực tế khoảng 200–215 g/kWh ở tải đầy, tăng lên 230–260 g/kWh ở một phần tư tải, vì các tổn thất cố định — quạt làm mát, bơm dầu, bơm nước, kích từ — không giảm theo tải.

Đổi sang lít với tỷ trọng khoảng 0,84 kg/L, mức thường gặp của diesel pha đông ở phần lớn thị trường:

| Tải (% công suất định mức) | Suất tiêu hao (g/kWh) | Lít mỗi giờ, tổ 200 kW | Lít mỗi giờ, tổ 500 kW |
|---|---|---|---|
| 100% | ~205 | ~49 | ~122 |
| 75% | ~210 | ~38 | ~94 |
| 50% | ~220 | ~26 | ~66 |
| 25% | ~245 | ~15 | ~37 |
| Không tải | — | ~6–9 | ~12–18 |

Hai dòng trong bảng giải thích phần lớn các mức tăng "đột ngột". Thứ nhất, tổ máy từng chạy ở 80 phần trăm tải nay chạy ở 40 phần trăm tiêu thụ nhiều hơn rõ rệt trên mỗi kilowatt-giờ, dù số lít mỗi giờ giảm; nhiều công trường so sánh lít mỗi giờ giữa các năm mà tải đã đổi rồi kết luận động cơ "bắt đầu uống dầu". Thứ hai, chạy không tải không miễn phí: tổ 500 kW để chạy không một giờ vẫn đốt 12–18 lít, và tổ dự phòng được chạy thử không tải hằng tuần cộng thêm hàng trăm lít mỗi năm mà không làm việc có ích nào.

Nếu đồng hồ cho thấy tháng trước sản xuất 42.000 kWh và bồn nhận 9.800 lít, đó là 233 g/kWh ở tải trung bình thấp hơn định mức nhiều — hoàn toàn bình thường với tổ mang tải nhẹ. Nếu cùng tổ đó hiện 260 g/kWh ở tải trung bình 70 phần trăm, có gì đó sai và phần còn lại của bài viết áp dụng cho bạn.

## Đo nhiên liệu, đừng đo đồng hồ báo xăng

Đồng hồ báo mức trên hầu hết bồn dưới khung là phao nổi trong bồn cạn, không phải dụng cụ đo. Hai cách cho số liệu đáng tin:

- **Đổ giữa hai vạch.** Đổ đến cùng một vạch, chạy một khoảng xác định — ít nhất 30–50 giờ máy, hoặc trọn một tuần ở chế độ công suất liên tục — rồi đổ lại đến đúng vạch đó tại cùng một trụ bơm, đọc lít trên trụ bơm chứ không đọc trên bồn. Ghi đồng hồ giờ máy và đồng hồ kWh ở cả hai đầu.
- **Bồn ngày nhỏ hoặc bình đã hiệu chuẩn.** Ở nơi bồn chính dùng chung với thiết bị khác, một bồn ngày 200 lít có thước đo đáng tin hơn mọi đồng hồ tổng.

Hiệu chỉnh lít theo nhiệt độ nếu chênh lệch đáng kể. Diesel giãn nở khoảng 0,07–0,08 phần trăm mỗi độ C, nên chênh 20 °C giữa lần giao ban đêm và lần đổ giữa trưa là khoảng 1,5 phần trăm thể tích: đủ che một hư hỏng thật 5 phần trăm, không đủ giải thích 25 phần trăm.

## Sau đó kiểm tra điều gì đã đổi quanh động cơ

Trước khi chạm vào hệ nhiên liệu, hãy xác nhận bốn sự thật bên ngoài. Mỗi điều đều có thể dịch chuyển sổ nhiên liệu 10–20 phần trăm với động cơ hoàn toàn khỏe.

### Bản thân tải

So sánh số đọc kWh với nhiên liệu đã dùng, và tải hiện tại của công trường với năm ngoái. Thêm điều hòa, thêm dây chuyền sản xuất, thêm buồng lạnh thứ hai, máy nén lớn hơn hay nồi hơi điện chuyển từ gas đều nâng tải trung bình — và ở tải từng phần suất tiêu hao tăng theo. Kẹp ampe trên từng pha vào cùng giờ trong ngày, ghi một tuần, giá trị hơn mọi ý kiến về việc công trường "có vẻ" bận hơn.

Cũng phải tách kW khỏi kVA. Tổ 500 kVA ở hệ số công suất 0,8 cho ra 400 kW. Nếu hệ số công suất của công trường giảm — nhiều tải điện tử hơn, động cơ chạy không, máy biến áp quá lớn — dòng điện tăng cho cùng công việc có ích, tổn thất cáp và máy phát tăng theo bình phương dòng, và động cơ phải làm việc nặng hơn cho cùng số kW. Bộ bù công suất phản kháng thường hoàn vốn chỉ bằng tiền nhiên liệu tiết kiệm ở công trường dưới 0,85.

### Giờ chạy và thời gian không tải

Đối chiếu đồng hồ giờ máy với đồng hồ kWh. Nếu giờ tăng 30 phần trăm trong khi kWh chỉ tăng 5 phần trăm, tổ máy đã dành thời gian thêm đó ở tải nhẹ hoặc không tải, và tiêu thụ trên mỗi kWh buộc phải tăng. Các lần chạy thử hằng tuần, thời gian làm mát sau khi cắt tải và thói quen khởi động "cho chắc" trước một giờ khi tải đến đều thuộc nhóm này.

### Nhiệt độ môi trường và mùa

Khí nạp lạnh đậm hơn và cháy tốt hơn một chút, nhưng nhiên liệu lạnh nhớt hơn, dầu lạnh tốn công bơm hơn, và diesel pha đông mang ít calo mỗi lít hơn diesel mùa hè. Biến động theo mùa 5 phần trăm là bình thường. Mức tăng 20 phần trăm bắt đầu tuần lạnh đầu tiên và không hề giảm lại thì không phải theo mùa.

### Tổ máy thực sự đang làm gì

Chế độ vận hành quan trọng. Tổ dự phòng chạy 200 giờ mỗi năm ở 60 phần trăm tải và tổ công suất liên tục chạy 6.000 giờ ở 75 phần trăm có hồ sơ tiêu thụ hoàn toàn khác, và một tổ âm thầm chuyển từ dự phòng sang công suất liên tục vì lưới điện kém ổn định sẽ cho mức tăng năm lớn mà không có hư hỏng nào.

## Năm nguyên nhân phía động cơ đáng kiểm tra

Khi phép tính chỉ về động cơ chứ không phải công trường, thứ tự dưới đây loại trước những nguyên nhân rẻ và phổ biến nhất.

### 1. Sức cản đường nạp

Lọc gió bẩn làm tăng độ chân không đường nạp, làm hỗn hợp đậm hơn, nâng nhiệt độ khí xả và tốn nhiên liệu. Phần lớn động cơ cho phép chân không khoảng 6 kPa, và đèn báo bít lọc có đúng cho việc này. Hãy thay lõi giấy thay vì thổi rửa nhiều lần: sau hai ba lần vệ sinh, vật liệu cho bụi lọt qua và số đọc đèn báo trở nên sai lệch. Với tổ tăng áp, kiểm tra đường ống giữa lọc và máy nén xem có ống bị bẹp hay giẻ lau bỏ quên khi bảo dưỡng — cả hai gặp nhiều hơn người ta tưởng.

### 2. Rò rỉ tăng áp và áp ngược khí xả

Ống khí nạp bị nứt, kẹp lỏng, két làm mát trung gian rò hoặc gioăng ống góp nứt làm tăng áp thoát ra, động cơ chạy đậm khi mang tải: khói đen, khí xả nóng hơn, tốn nhiều nhiên liệu cho cùng kW. Áp ngược khí xả vượt giới hạn nhà sản xuất — thường khoảng 6,7 kPa — gây hiệu ứng tương tự từ phía ngược lại, và thường do bộ giảm thanh chọn cho tổ nhỏ hơn, đoạn ngang dài hoặc nắp che mưa bị đóng.

### 3. Tình trạng vòi phun và lượng dầu hồi

Đầu kim mòn phun kém, nhiên liệu không được tán nhỏ tốt sẽ cháy muộn. Hai phép đo kết luận được:

- **Thử dầu hồi.** Nối ống trong suốt vào cửa hồi của vòi phun, cho chạy thời gian cố định ở chế độ không tải và ở tải định mức. Vòi phun mòn xả dầu hồi gấp nhiều lần vòi tốt, và phần dư đó là nhiên liệu đã trả tiền mà không hề cháy.
- **Cân bằng xy-lanh.** Đo nhiệt độ cửa xả hoặc dùng chức năng cắt xy-lanh của bộ điều khiển: xy-lanh yếu cho nhiệt độ khí xả thấp hơn và mức đặt bơm cao hơn.

Triệu chứng đi kèm là dầu bôi trơn bị nhiên liệu pha loãng: nếu mức dầu tăng giữa hai lần thay và dầu có mùi diesel, vòi phun hoặc bơm tiếp vận đang lọt nhiên liệu vào carte. Đây vừa là lỗi tiêu thụ vừa là lỗi mài mòn, phải xử lý trước kỳ thay dầu tiếp theo.

### 4. Góc phun và thiết đặt bộ điều tốc

Góc phun muộn làm khí xả nóng, khói sẫm và tốn nhiên liệu; góc sớm làm áp suất xy-lanh và tiếng ồn tăng. Không nên chỉnh cả hai theo cảm tính. Nếu bơm đã mở để thay phớt hoặc khớp truyền động bị đụng tới, góc phun phải được kiểm tra theo quy trình nhà sản xuất. Tương tự, bộ điều tốc chỉnh để giữ tần số bằng giá đậm hỗn hợp, hay độ sụt tốc chỉnh "để nhận tải nhanh hơn", sẽ tốn nhiên liệu liên tục.

### 5. Nhiệt độ làm mát

Động cơ chạy dưới dải nước làm mát bình thường — thường 75–90 °C — tốn nhiều nhiên liệu hơn, mài mòn nhanh hơn và đóng cặn. Thermostat kẹt mở, thermostat bị tháo "cho xứ nóng", két tản nhiệt quá lớn hay cảm biến nhiệt hỏng đều giữ động cơ lạnh. Đo nhiệt độ nước thật bằng nhiệt kế hồng ngoại ở ống trên và so với đồng hồ; sai lệch 15 °C khá phổ biến và cho biết nên tin nguồn nào.

## Chất lượng, tỷ trọng nhiên liệu và rò rỉ không nhìn thấy

Nhiên liệu bán theo thể tích nhưng làm việc theo khối lượng. Diesel pha đông, diesel nhiều phụ gia hoặc lô hàng có nhiều nước hơn mức thiết bị tách nước xử lý được đều làm đổi số lít cần cho cùng kWh. Nước còn ăn mòn bên trong vòi phun và giảm năng lượng cấp ra; công trường vừa đổi nhà cung cấp và thấy tiêu thụ tăng nên lấy một mẫu và kiểm tra tỷ trọng, độ ẩm và lưu huỳnh trước mọi việc tháo máy.

Rò rỉ đáng một đoạn riêng. Rỉ ở một đầu nối, van xả lọc chảy, ống hồi nứt hay mối hàn bồn rỗ đều làm mất số lít không bao giờ đến xy-lanh, và tệ nhất là nguy cơ cháy gần ống xả nóng. Hãy đi dọc đường nhiên liệu với đèn pin sau một lần chạy có tải, tìm vết ẩm và mùi diesel, kiểm tra khay hứng. Rò rỉ biểu hiện bằng tiêu thụ tăng mà không để lại vũng thường nằm ở đường hồi, nơi nhiên liệu quay về bồn và mức nhìn vẫn đúng.

## Bảng chẩn đoán ngắn

| Quan sát | Cần đo | Nguyên nhân khả dĩ nhất |
|---|---|---|
| Lít mỗi giờ và kWh cùng tăng theo tỷ lệ | Đồng hồ kWh, khảo sát tải | Tải thực sự tăng — không phải hư hỏng |
| Lít mỗi giờ tăng, kWh đứng yên, nhiều giờ máy | Giờ máy so với kWh | Chạy không tải hoặc tải nhẹ |
| Khói đen khi mang tải, khí xả nóng | Áp tăng áp, sức cản đường nạp | Rò tăng áp, lọc bẩn, áp ngược khí xả |
| Chạy không tải rung, một xy-lanh lạnh, mức dầu tăng | Thử dầu hồi, nhiệt độ cửa xả | Vòi phun mòn hoặc phớt bơm tiếp vận |
| Tiêu thụ cao sau khi sửa bơm hoặc khớp | Góc phun theo quy trình nhà sản xuất | Góc phun chưa phục hồi |
| Nước làm mát không lên tới 80 °C | Nhiệt kế hồng ngoại ở ống trên | Thermostat mở kẹt hoặc cảm biến hỏng |
| Tiêu thụ cao sau khi đổi nhà cung cấp | Mẫu: tỷ trọng, nước, lưu huỳnh | Chất lượng nhiên liệu hoặc pha đông |
| Mùi diesel, đầu nối ẩm, không có vũng | Đường hồi và mối hàn bồn | Rò trên đường hồi |

## Xử lý an toàn trước, rồi mới đuổi theo phần trăm

Hai phát hiện dừng chẩn đoán ngay. Rò nhiên liệu trên hoặc gần chi tiết khí xả nóng, và bồn ẩm ở mối hàn, là nguy cơ cháy và phải xử lý trước mọi việc về hiệu suất. Động cơ có mức dầu tăng và bị diesel pha loãng không được chạy chu kỳ dài cho đến khi thử vòi phun, vì dầu pha loãng làm mòn bạc nhanh hơn nhiều so với tiền nhiên liệu.

Mọi thứ khác đi theo thứ tự trên, và phần lớn công trường thấy rằng hai mục — tải đã tăng và lọc gió chưa từng thay theo kế hoạch — giải thích toàn bộ mức tăng. Một trang sổ ghi lít đổ, giờ máy, kWh và tải trung bình biến lời phàn nàn năm sau thành một lần kiểm tra năm phút. Phần phòng ngừa của việc này nằm trong [danh sách bảo dưỡng hằng tháng](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), còn các sự cố phía nhiên liệu thường bắt đầu từ nước hoặc khí trong đường ống được nói trong [nước trong nhiên liệu diesel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
