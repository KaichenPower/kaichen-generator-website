---
title: "Máy phát điện diesel: điện áp dao động hoặc tụt khi mang tải — trình tự chẩn đoán thực dụng"
date: "2026-12-26"
excerpt: "Điện áp không ổn định ở máy phát điện diesel hầu như luôn bị quy cho bộ điều chỉnh AVR, nhưng AVR chỉ là một trong bảy nguyên nhân có thể. Bài viết này đặt ra một trình tự đo cố định: hai điểm đo đúng, «phép thử tần số», nhánh động cơ, nhánh kích từ, nhánh tải và dạng sóng — kèm các dung sai quyết định máy có thực sự hỏng hay không."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Tổ máy phát điện diesel kiểu hở, nhìn thấy động cơ, đầu phát và tủ điều khiển trên bệ máy trong xưởng lắp ráp](/images/blog/generator-voltage-fluctuation.jpg)

Khiếu nại tuần nào cũng đến với cùng một câu chữ, nhưng mô tả hai hỏng hóc khác nhau. Có lúc là dao động: đèn trong xưởng sáng tối theo nhịp trong ngày, kim vôn kế không bao giờ đứng yên, và một máy ghi điện áp cho thấy dao động chậm giữa 388 và 412 V trên tổ máy danh định 400 V. Có lúc là tụt áp: điện áp đứng đúng 400 V cho đến khi máy nén khí hoặc máy hàn khởi động, rồi tụt một đến hai giây trước khi trở lại. Khiếu nại thứ nhất là vấn đề điều chỉnh. Khiếu nại thứ hai thường là vấn đề tải hoặc dự trữ kích từ. Hai chuyện bị lẫn vì cùng được báo là «điện áp không ổn định», và vì cả hai thường được xử lý bằng cách thay AVR.

Chúng tôi thay ít AVR hơn mức khách hàng tưởng. Trong báo cáo bảo hành của các tổ máy lắp tại nhà máy Yangzhou của chúng tôi, điện áp không ổn định thường kết thúc ở một đầu cực đo bị lỏng, một chổi than mòn, một đường nhiên liệu hút khí, một pha quá tải, hoặc một tuyến cáp vốn đã quá nhỏ so với chiều dài. Thay AVR che triệu chứng vài ngày khi nguyên nhân thật là một đầu cực chập chờn, và đó là lý do khiếu nại cũ quay lại sau mùa mưa kế tiếp.

Phần dưới đây là trình tự chúng tôi dùng tại hiện trường, theo thứ tự loại bỏ nhiều nguyên nhân nhất với ít công nhất. Nó giả định một tổ ba pha 400/230 V, 50 Hz, nhưng logic vẫn đúng với máy 380 V, 415 V và 60 Hz.

## Một tổ máy khỏe mạnh thực sự trông như thế nào

Trước khi gọi điều gì là hỏng hóc, nên thống nhất các con số mà một tổ máy khỏe mạnh tạo ra. Với bộ điều tốc điện tử đang làm việc và AVR đang làm việc:

- **Chế độ xác lập, tải không đổi:** điện áp dây trong khoảng ±1–2 % danh định, và thoải mái trong mức ±5 % mà hầu hết hợp đồng cấp điện chấp nhận.
- **Tần số:** trong ±0,5 % danh định, tức 49,75–50,25 Hz với tổ 50 Hz. Bộ điều tốc cơ khí có thể cho phép nhích hơn khi tải thay đổi bậc, nhưng phải ổn định trong vài giây.
- **Tụt tức thời khi khởi động trực tiếp động cơ:** giảm khoảng 10–25 % điện áp danh định, hồi phục trong một đến hai giây. Tụt trong khoảng đó là vật lý bình thường, không phải khuyết tật.
- **Cân bằng giữa các pha:** điện áp pha chênh nhau khoảng 1–2 % khi dòng điện các pha tương đương.

Nếu hiện trường không nêu được các ngưỡng này, cuộc tranh luận máy có hỏng hay không sẽ không bao giờ kết thúc. Một biên bản chạy thử nghiệm thu với bốn số đọc này dưới tải đã biết có giá trị hơn mọi ý kiến về sau.

## Bước 1 — Đo ở hai điểm, không phải một

Buổi chiều bị mất nhiều nhất là buổi dùng để thử một máy phát chưa từng là nguyên nhân. Đo điện áp tại đầu cực máy phát và đo lại tại tải, cùng thời điểm và cùng tải.

Nếu điện áp đầu cực ổn định còn điện áp cuối tải tụt, máy phát đang điều chỉnh đúng và lỗi nằm ở khâu truyền tải: tiết diện cáp so với chiều dài, đầu cosse nhỏ, dây nhôm trên thanh cái đồng không có đệm lưỡng kim, hoặc tuyến dài với dòng lớn nơi mức tụt hai ba phần trăm trở thành nhấp nháy nhìn thấy được. Độ tụt trên tuyến cấp nên dưới khoảng 3 % khi đầy tải, và dưới 5 % ngay cả với tuyến dài. Hãy đo độ tụt chứ đừng ước lượng, và đo dưới tải thực chứ không phải khi không tải.

Nếu cả hai số đọc cùng nhúc nhích, máy phát hoặc hệ kích từ có liên quan, và các bước sau được áp dụng.

## Bước 2 — Tần số tách hỏng hóc thành hai

Một đồng hồ hiển thị đồng thời điện áp và tần số giải quyết nhanh câu hỏi kế tiếp, và đó là câu hỏi quyết định gọi thợ máy hay thợ điện.

| Đồng hồ hiển thị | Lỗi gần như luôn nằm ở |
|---|---|
| Điện áp và tần số cùng nhúc nhích | Tốc độ động cơ: cấp nhiên liệu, bộ điều tốc, cơ cấu chấp hành |
| Tần số đứng yên, điện áp nhúc nhích | Kích từ: AVR, chổi than, máy kích, dây đo |
| Điện áp chỉ tụt đúng lúc đóng tải | Dòng khởi động, cáp, dự trữ của đầu phát |
| Một pha thấp, hai pha kia ổn định | Phân bố tải, dây quấn hoặc đấu nối một pha |
| Không tải điện áp cao, có tải đúng | Cài đặt mạch đo hoặc droop, đôi khi AVR đang hỏng dần |

Điện áp và tần số gắn với tốc độ động cơ, nên nếu cả hai cùng dao động thì đầu phát chỉ đang báo trung thực một vấn đề tốc độ. Nếu tần số đứng như đá mà vôn kế trôi, động cơ đang giữ tốc độ và đầu phát không được cho biết phải làm gì.

## Bước 3 — Nhánh động cơ: dao động, khí và nhiên liệu

Tổ máy dao động khi tải nhẹ và ổn khi có tải thường đang hút khí vào hệ nhiên liệu. Rà soát phía hút: đường nhiên liệu, thân lọc sơ cấp, gioăng bơm tay, và vòng O đầu lọc đã được dùng lại một lần quá nhiều. Lọc tắc một phần hành xử y như vậy ở lưu lượng thấp và tệ hơn ở lưu lượng cao, nên kiểm tra cả hai chế độ.

Ngoài hệ nhiên liệu, hãy xem bộ điều tốc. Bộ điều tốc điện tử có cảm biến tốc độ bẩn, thanh nối cơ cấu chấp hành lỏng, hoặc hệ số khuếch đại đặt quá cao sẽ dao động khi tải nhẹ và êm dần khi tải tăng. Với bộ điều tốc cơ khí, kiểm tra độ rơ của thanh nối và mức dầu trong thân bộ điều tốc. Với các tổ chạy song song, một mức droop chưa từng cân với máy khác thể hiện thành sự trao đổi điện áp và tần số chậm giữa các tổ, trông đúng như lỗi AVR cho đến khi người ta xem phân bố tải.

## Bước 4 — Nhánh kích từ, theo thứ tự khả năng

Khi tần số ổn định mà điện áp không, nguyên nhân nằm trong chuỗi kích từ: dây đo, AVR, cụm chổi than, máy kích, bộ chỉnh lưu quay và cuối cùng là dây quấn.

**Dây đo** là nơi chúng tôi tìm thấy nhiều lỗi hơn bất cứ đâu. AVR đo đầu ra của đầu phát qua một cặp dây thường đi trong hộp cực, và một đầu cosse bóp không chắc hoặc một vít đã ấm suốt hai năm tạo ra đúng triệu chứng khách hàng gọi là «AVR chết»: ổn định hàng giờ, rồi bậc một cái, rồi lại ổn định. Kiểm tra dây đo ở cả hai đầu, chắc chắn chúng nằm trên cực đúng với điện áp mà tổ máy đã đấu, và kiểm tra độ tụt áp trên chính tuyến đo.

**AVR** đến tiếp theo. Các chiết áp ổn định và droop của nó thực sự hỏng, và một chiết áp đã trôi khiến điện áp lâu ổn sau khi tải thay đổi. Thay bằng một chiếc đã biết tốt là phép thử hợp lý, nhưng chỉ sau khi đã kiểm tra dây đo và cụm chổi than; nếu không, chiếc mới sẽ thừa hưởng đúng lỗi cũ.

**Cụm chổi than**, ở đầu phát có chổi, là phụ tùng hao mòn hành xử như lỗi điều chỉnh. Chổi mòn còn nửa chiều dài ban đầu, lò xo mất lực ép, vành trượt có màng không đều, hoặc chổi không áp kín toàn mặt đều cho điện áp đúng ở một mức tải và sai ở mức khác. Xem vành trượt khi máy dừng, và xem mặt chổi tìm vết sứt hoặc vết bóng gương chỉ ở một điểm.

**Máy kích và bộ chỉnh lưu quay** đến sau. Một diode đang hỏng trong bộ chỉnh lưu quay thường thể hiện là điện áp thấp và ngày càng không ổn khi tải tăng; phát hiện bằng cách thử diode chứ không phải thay bộ điều chỉnh.

**Dây quấn** đứng cuối vì ít khả năng nhất và tốn kém nhất khi kết luận. Đo điện trở cách điện khi máy dừng, so với biên bản nghiệm thu, cho biết ẩm đã vào máy hay chưa. Dây quấn đã hút ẩm sau thời gian dừng dài điều chỉnh kém và có thể mất hoàn toàn từ dư.

## Bước 5 — Không có điện áp nào sau thời gian dừng dài

Đây là hỏng hóc khác nhưng cùng tên. Một đầu phát không chổi đứng yên nhiều tháng có thể mất từ dư, và khi đó không phát ra gì lúc động cơ khởi động, bất kể AVR làm gì. Xác nhận tổ máy đạt tốc độ danh định, áptômát đầu ra đã đóng và AVR có nguồn; sau đó kích từ theo quy trình của nhà sản xuất đầu phát. Kích từ khôi phục từ trường, nhưng nếu phải lặp lại mỗi mùa thì việc thật sự cần làm là quy trình sấy và kiểm tra cách điện của máy, chứ không phải một lần kích nữa.

## Bước 6 — Điện áp chỉ tụt khi tải đến

Tổ máy giữ điện áp hoàn hảo khi không tải, tụt khi có tải rồi hồi khi cắt tải đang nói về dự trữ chứ không phải điều chỉnh.

Bắt đầu từ tải. Một động cơ khởi động trực tiếp lấy gấp năm đến bảy lần dòng danh định trong một phần giây, và tổ máy chỉ chọn theo tải vận hành sẽ thể hiện dòng khởi động đó thành một cú tụt sâu. Khởi động mềm, khởi động sao-tam giác và biến tần giảm dòng khởi động, kéo theo giảm độ tụt, và thường rẻ hơn một đầu phát lớn hơn.

Sau đó kiểm tra tuyến cấp, vì cáp vốn đã sát giới hạn ở dòng vận hành có thể vượt xa giới hạn trong lúc khởi động. Rồi xem đến máy: một đầu phát có khung được ghép sát công suất kW của động cơ sẽ giữ điện áp dưới tải xác lập và chật vật khi động cơ khởi động, đơn giản vì công suất ngắn mạch và điện kháng siêu quá độ của nó được tính cho chế độ vận hành. Một tổ máy dùng khung đầu phát lớn hơn mức động cơ cần một cách chặt chẽ sẽ khởi động êm hơn với cùng động cơ, và đó là lý do vài khách hàng đặt khung đầu phát tách khỏi công suất động cơ.

Cuối cùng đối chiếu tải với định mức. Một tổ 400 V mang tải vượt định mức chính sẽ tụt vì bị đòi hỏi nhiều hơn mức đã bán. Kẹp dòng cả ba pha, cộng kW, và so với nhãn máy chứ không phải con số trên đơn đặt hàng.

## Bước 7 — Dạng sóng, sóng hài và dây trung tính

Tải hiện đại làm méo điện áp dù máy không hỏng. Biến tần, bộ chỉnh lưu UPS, driver LED và inverter hàn lấy dòng thành xung ngắn, và đỉnh sóng bị làm phẳng hiện trên đồng hồ thường như một điện áp không bao giờ chạm đỉnh. Dùng đồng hồ đo trị số hiệu dụng thật, và nếu dạng sóng méo thấy rõ, hãy coi số đọc là triệu chứng của tải chứ không phải của máy.

Trong hệ ba pha bốn dây, tải điện tử một pha có thể đẩy dòng trung tính vượt mức mà một lần kiểm tra hời hợt mong đợi. Dây trung tính ấm, đầu cực đổi màu, hoặc điện áp lệch giữa các pha chỉ khi thiết bị văn phòng chạy đều chỉ về khâu phân phối chứ không phải khâu phát. Cân lại tải một pha giữa các pha trước khi động vào đầu phát.

## Một tờ ghi số liệu kết thúc cuộc tranh luận

Mỗi nhánh trên đều dễ kết luận hơn với dữ liệu lấy cùng lúc. Tờ giấy chúng tôi đề nghị khách điền có tám dòng: ngày và số giờ chạy; tải tính bằng kW và dòng từng pha; điện áp từng pha tại đầu cực; điện áp cuối tải; tần số; số đọc lấy khi không tải, tải một phần hay đầy tải; nhiệt độ môi trường; và mọi lần sửa gần đây. Hai bộ số đọc, một trước và một sau khi thay đổi, biến cuộc trao đổi hai tuần thành một chuyến thăm.

## Sửa, chỉnh, hay đặt quy cách khác

Chẩn đoán kết thúc bằng một trong ba câu trả lời. Đây là hỏng hóc, và thay một đầu cực, một chổi than, một lọc hay một diode. Đây là cài đặt, và độ ổn định AVR, hệ số khuếch đại bộ điều tốc hoặc droop được chỉnh theo một bộ tải thử. Hoặc đây là quy cách không khớp nhiệm vụ, và câu trả lời trung thực là hiện trường cần khung đầu phát lớn hơn, tuyến cấp ngắn hơn hoặc khởi động êm hơn, chứ không phải một bộ điều chỉnh nữa.

Chúng tôi thích đưa cho khách câu trả lời thứ ba hơn là bán chiếc AVR thứ tư. Các tổ máy lắp tại nhà máy Yangzhou của chúng tôi được nghiệm thu kèm biên bản điện áp, tần số và tải lấy dưới tải đã biết, và biên bản đó là mốc để đo mọi khiếu nại về sau. Nếu tổ máy của bạn có vấn đề điện áp, hãy gửi cho chúng tôi mức tải mà vấn đề xuất hiện, hai số đọc — đầu cực và cuối tải — và tần số tại cùng thời điểm; thường chúng tôi có thể nói bạn nên làm ở nhánh nào của trình tự trước khi có người phải ra hiện trường. [Get a Quote](/contact)
