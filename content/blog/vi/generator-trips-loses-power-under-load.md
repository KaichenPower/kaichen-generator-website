---
title: "Tại sao máy phát điện diesel cắt điện hoặc mất công suất dưới tải: Công suất, cung cấp nhiên liệu và khởi động động cơ"
date: "2026-12-02"
excerpt: "Máy phát chạy tốt ở không tải nhưng cắt aptomat, sụt áp hoặc dừng ngay khi đưa tải thường chỉ về một trong bốn vấn đề: công suất không đủ, hạn chế nhiên liệu hoặc không khí, dòng khởi động động cơ, hoặc lỗi hệ thống kích từ. Hướng dẫn này tách chúng ra theo từng bước."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Một tổ máy phát điện diesel kín giảm tiếng ồn màu cam đứng trong nhà lắp ráp](/images/blog/blog-cummins-450kw-silent.jpg)

Một máy phát khởi động không vấn đề nhưng không giữ được tải là một trong những phản hồi phổ biến nhất mà đội ngũ dịch vụ của chúng tôi nhận được sau nghiệm thu. Tổ máy chạy tốt một mình, bộ điều khiển hiển thị tốc độ và điện áp đúng, nhưng ngay khi bơm, máy nén, thang máy hoặc dây chuyền sản xuất bật lên thì aptomat ngắt, điện áp sụt hoặc động cơ chậm lại rồi dừng.

Vấn đề này khác với tổ máy hoàn toàn không khởi động được, và cũng khác với tổ máy chạy nhưng không chuyển công suất lên tủ điện. Sự phân biệt này quan trọng vì đường sửa chữa không trùng nhau: lỗi khởi động chỉ về bình ắc quy, hệ cấp nhiên liệu hoặc mạch khởi động; lỗi chuyển tải chỉ về công tắc chuyển tự động (ATS) và dây điều khiển; còn lỗi phía tải chỉ về công suất, cung cấp nhiên liệu, dòng khởi động động cơ hoặc hệ thống kích từ của alternator.

Hướng dẫn này theo cách kỹ sư của chúng tôi tách nguyên nhân tại hiện trường: trước hết xác định lỗi có xuất hiện chỉ khi đưa tải hay không, sau đó tách công suất khỏi hạn chế nhiên liệu/không khí và kích từ điện, cuối cùng liệt kê các số liệu cần ghi lại trước khi kỹ thuật viên mở động cơ hoặc alternator. Các thao tác trên hệ nhiên liệu, mạch kích từ và aptomat ngõ ra chính phải do kỹ thuật viên có chứng chỉ thực hiện theo quy trình khóa và cách ly.

## 1. Đọc triệu chứng trước khi quy trách nhiệm cho động cơ

Phân biệt hữu ích đầu tiên là điều gì thực sự xảy ra khi tải đến:

1. **Điện áp và tần số bình thường ở không tải, rồi cùng sụt dưới tải:** tốc độ động cơ và điện áp biến đổi đồng thời, thường chỉ về hạn chế nhiên liệu/không khí, phản ứng của bộ điều tốc hoặc tổ máy vượt ra ngoài dải công suất ổn định.
2. **Tần số ổn định nhưng điện áp sụt hoặc sập:** tốc độ động cơ giữ nguyên, chỉ công suất điện yếu đi, chỉ về alternator, bộ điều chỉnh điện áp (AVR), chổi than hoặc cuộn dây.
3. **Aptomat ngắt ngay khi động cơ lớn khởi động:** tổ máy có thể được chọn đúng công suất cho tải liên tục nhưng không chịu nổi dòng khởi động của động cơ đó, hoặc cài đặt bảo vệ aptomat quá chặt.
4. **Động cơ chậm lại, phát khói hoặc dừng dưới tải:** quá trình đốt cháy và cấp nhiên liệu không theo kịp công suất yêu cầu.

Ghi nhận bạn thấy trường hợp nào đã thu hẹp phạm vi tìm kiếm xuống một hoặc hai hệ thống, thay vì tháo lọc, kim phun và alternator lần lượt.

## 2. So sánh tải thực tế nối vào với công suất định mức

Nhiều lỗi phía tải không phải là hỏng hóc máy: tải thực sự vượt quá mức mà tổ máy đã chọn có thể gánh.

Khi xem xét công suất, đếm hai giá trị chứ không phải một:

- **Tải làm việc liên tục:** tổng kW liên tục do chiếu sáng, máy sưởi, máy tính và động cơ đang chạy tiêu thụ, so với định mức prime hoặc standby của tổ máy.
- **kVA khởi động của động cơ:** động cơ hút gấp nhiều lần dòng làm việc trong phần giây đầu khi rôto tăng tốc. Một tổ máy chỉ chọn theo kW liên tục có thể không đủ với dòng khởi động này.

Một vài điểm chọn công suất quan trọng tại hiện trường:

- **Loại định mức:** tổ máy standby được chọn cho sự cố mất điện ngắn, còn tổ máy prime phải gánh tải biến động qua nhiều giờ vận hành dài. Trộn hai loại định mức tạo kỳ vọng mà định mức không đáp ứng được. Sự khác biệt được giải thích trong hướng dẫn về [công suất standby và prime ở mức 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).
- **Khởi động đồng thời:** nhiều động cơ lớn bật cùng lúc sẽ cộng dồn dòng khởi động, ngay cả khi tải liên tục trông khiêm tốn.
- **Đa dạng tải:** không phải thiết bị nào cũng chạy ở định mức mọi lúc, nhưng động cơ lớn nhất cộng với tải liên tục vẫn phải nằm gọn trong định mức tổ máy với biên dư thoải mái.
- **Mức tải kéo dài:** chạy lâu gần 100% công suất làm tăng mòn và nhiệt độ, trong khi tổ máy giữ dưới khoảng 30% tải trong thời gian dài có thể tích tụ cặn than, kéo dầu và làm ẩm ống xả. Dải vận hành ổn định của hầu hết tổ máy công nghiệp nằm ở phần trên trung bình của định mức.

Nếu danh mục tải nối vào chưa được đối chiếu lại sau khi thêm thiết bị tại hiện trường, danh mục này nên được dựng lại từ động cơ, máy biến áp và máy sưởi thực tế trước khi kết luận tổ máy lỗi.

## 3. Nhiên liệu và không khí giới hạn công suất dưới tải

Ngay cả tổ máy chọn đúng công suất cũng mất công suất khi nhiên liệu hoặc không khí không theo kịp nhu cầu. Các hạn chế này ít thấy ở không tải nhưng rõ dần khi tải tăng.

Nguyên nhân thường gặp kiểm tra tại hiện trường:

- **Lọc nhiên liệu bẩn:** lọc quá hạn giới hạn lưu lượng nhiên liệu; động cơ thở dễ khi không tải nhưng bị thiếu nhiên liệu khi cần công suất.
- **Không khí trong đường nhiên liệu:** không khí lọt vào sau khi thay lọc hoặc qua khớp nối lỏng tạo bọt cắt cung cấp dưới tải.
- **Nước trong nhiên liệu:** nước trong dầu diesel làm xáo trộn phun và đốt cháy, gây chạy không đều, mất công suất và khói không ổn định. Nên kiểm tra và xả bộ tách nước theo kỳ hạn quy định.
- **Đường nạp khí bị hạn chế:** lọc giận bẩn chặn oxy, động cơ chạy hỗn hợp giàu và không ra được công suất đầy đủ, thường kèm khói đen dưới tải.
- **Kim phun mòn hoặc phun kém:** kim phun phun không đều để lại một phần nhiên liệu chưa cháy, giới hạn công suất.
- **Lỗi tăng áp:** ở động cơ lớn, turbo mòn hoặc kẹt giảm áp nạp, giới hạn công suất khả dụng.
- **Chất lượng nhiên liệu:** nhiên liệu kém hoặc nhiễm bẩn cháy không đều và kéo công suất xuống, nhất là ở tải liên tục.

| Điểm kiểm tra | Cần xem gì | Dấu hiệu điển hình của nguyên nhân |
|---|---|---|
| Lọc và đường nhiên liệu | Tuổi lọc, độ kín khớp nối, không khí trong hệ | Chạy không đều hoặc mất công suất khi tải tăng chỉ về hạn chế nhiên liệu |
| Bộ tách nước | Kỳ hạn xả, mức nước, trạng thái lưu trữ | Nước tích tụ lặp lại chỉ về nhiên liệu hoặc độ kín bình |
| Lọc gió và đường nạp | Trạng thái lọc, ống dẫn và ống mềm | Khói đen kèm công suất yếu dưới tải chỉ về hạn chế không khí |
| Kim phun và turbo | Độ phun, cặn than, áp nạp | Mất công suất kéo dài sau khi thay lọc chỉ về mòn kim phun hoặc turbo |
| Nguồn nhiên liệu | Nhà cung cấp, tuổi trữ, nhiễm bẩn | Chạy kém ở mọi chế độ quay về chất lượng nhiên liệu |

Bước an toàn đầu tiên là giảm tải và ghi nhận tốc độ, điện áp có phục hồi hay không. Thay lọc và xả bộ tách nước là việc thường nhật không cần mở động cơ; kiểm tra kim phun, khảo sát turbo và chỉnh bộ điều tốc nên thực hiện tại xưởng hoặc do kỹ thuật viên dịch vụ tại chỗ.

## 4. Kiểm tra công suất điện ra và hệ kích từ

Khi động cơ giữ tốc độ nhưng điện áp sụt hoặc alternator ra công suất ít, lỗi nằm ở phía điện chứ không phải phía nhiên liệu.

Các điểm kỹ thuật viên sẽ kiểm tra:

- **Bộ điều chỉnh điện áp (AVR):** bộ điều chỉnh tự động điều khiển kích từ; AVR lỗi hoặc hiệu chuẩn kém cho phép điện áp dao động hoặc sụt dưới tải.
- **Mạch và cuộn dây kích từ:** đầu nối lỏng hoặc cuộn kích từ yếu giảm từ trường mà alternator cần để dựng điện áp.
- **Chổi than và vòng trượt:** ở alternator có chổi, chổi mòn hoặc vòng bẩn ngắt dòng kích từ. Alternator không chổi đứng lâu cũng có thể mất từ dư và cần kích từ lại trước khi điện áp trở lại.
- **Aptomat ngõ ra và đầu nối:** aptomat mở hoặc đóng nửa vời, đầu ra lỏng hoặc một pha nối lỏng có thể cắt hoặc làm yếu cung cấp dù alternator khỏe mạnh.
- **Cân bằng pha:** tải ba pha mất cân bằng mạnh dồn áp một pha và có thể làm bảo vệ ngắt hoặc sụt áp pha đó.
- **Tiết diện và chiều dài cáp:** cáp ngõ ra quá mỏng hoặc quá dài tạo sụt áp riêng giữa đầu alternator và tải, nên tổ máy trông yếu ở đầu xa dù đầu cực đo đúng.

Phía điện này trùng với các kiểm tra trong hướng dẫn về [tổ máy khởi động được nhưng không chuyển công suất](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), nơi AVR, aptomat và đường kích từ được xem xét trong ngữ cảnh ATS.

## 5. Dòng khởi động động cơ và các lựa chọn khởi động mềm

Một động cơ lớn thường là yếu tố kích khiến tổ máy khác lành mạnh bị ngắt. Khi động cơ khởi động trực tiếp lên lưới, nó hút dòng khởi động cao cho đến khi rôto đạt tốc độ, và dòng này có thể đòi hỏi kVA trong khoảnh khắc đầu lớn hơn cả tải làm việc.

Cách giảm cú sốc khởi động:

- **Bộ khởi động mềm:** nâng điện áp động cơ dần để giới hạn bước nhảy dòng ban đầu.
- **Khởi động sao-triangle:** đấu cuộn động cơ kiểu sao lúc khởi động rồi chuyển sang tam giác khi chạy, giảm dòng khởi động.
- **Trình tự khởi động:** khởi động động cơ lớn trước hoặc so le các lần khởi động, thay vì bật tất cả cùng lúc.
- **Tải động cơ lúc khởi động:** giảm tải bơm và máy nén trước khi khởi động để giảm mô-men động cơ phải vượt trong lúc tăng tốc.

Nếu tổ máy chỉ ngắt khi một động cơ cụ thể khởi động, so sánh kVA khởi động của động cơ đó với khả năng khởi động ngắn hạn của tổ máy trước khi kết luận alternator hoặc động cơ lỗi.

## 6. Cài đặt bảo vệ và hệ thống dây tại hiện trường

Đôi khi máy khỏe mạnh nhưng bảo vệ hoặc dây được cài cho điều kiện sai:

- **Cài đặt aptomat:** ngắt dòng quá mức hoặc quá tải có thể đặt dưới tải liên tục thực tế, nhất là sau khi đổi tủ hoặc thêm tải mới.
- **Biến dòng và tham số bảo vệ:** tỷ lệ biến dòng lệch hoặc ngưỡng bảo vệ không phù hợp có thể ngắt ở dòng vẫn trong định mức tổ máy.
- **Tiết diện cáp:** cáp quá mỏng so với khoảng cách chịu sụt trở kháng và nóng lên dưới tải, đọc như công suất yếu ở đầu tải.
- **Nối đất và trung tính:** nối đất lỏng hoặc làm sai quy cách có thể kích bảo vệ chạm đất hoặc tạo điện áp pha không ổn định.

Đây là các điểm lắp đặt tại hiện trường, không phải lỗi động cơ, và thường bị bỏ qua khi lỗi phía tải bị quy cho chính máy phát.

## 7. Cần ghi lại trước khi gọi kỹ thuật viên

Bản ghi rõ ràng rút ngắn chuyến sửa và tránh thay thế các phụ tùng vốn không phải nguyên nhân thật. Ghi lại:

- Lỗi xuất hiện ở không tải hay chỉ dưới tải, và thiết bị nào đang bật lên lúc đó.
- Số liệu bộ điều khiển: điện áp, tần số/tốc độ động cơ, phần trăm tải, áp dầu, nhiệt độ nước làm mát và số giờ vận hành.
- Điện áp và tần số cùng sụt, hay tần số giữ còn chỉ điện áp sụt.
- Danh sách động cơ kèm kW và bất kỳ bộ khởi động mềm hay sơ đồ sao-triangle đã biết.
- Nguồn nhiên liệu, lần bảo dưỡng lọc và dầu gần nhất, tần suất xả bộ tách nước.
- Mã hoặc thông báo báo động của bộ điều khiển, kèm chỉ báo ngắt aptomat.
- Ảnh màn hình bộ điều khiển và tủ ngõ ra, chụp ở vị trí an toàn cách xa bề mặt nóng và bộ phận chuyển động.

Để tham khảo, tổ máy quá nhiệt dưới tải có nhóm nguyên nhân riêng trong [hướng dẫn chẩn đoán quá nhiệt](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), còn bảo trì thường nhật giữ hệ nhiên liệu, không khí và dầu khỏe mạnh được liệt kê trong [danh sách kiểm tra hàng tháng](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Mức tiêu thụ nhiên liệu và chi phí vận hành theo công suất được giải thích riêng trong hướng dẫn [máy phát điện diesel tiêu thụ bao nhiêu nhiên liệu](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Khớp tổ máy với tải thực tế

Khi xem xét công suất cho thấy tổ máy hiện có không gánh nổi cả tải liên tục lẫn dòng khởi động động cơ, cách xử lý thường là nâng công suất hoặc thêm tổ máy thứ hai, thay vì tìm lỗi trên một máy đơn giản đã vượt giới hạn. Các tổ máy kín giảm tiếng ồn như [máy phát diesel giảm tiếng ồn Cummins 500 kW](/products/cummins-500kw-silent-diesel-generator/) thường được chọn cho các địa điểm mà cả kiểm soát tiếng ồn lẫn công suất standby ổn định đều quan trọng; đội ngũ kỹ thuật của chúng tôi có thể giúp đối chiếu danh mục tải nối vào, kVA khởi động động cơ và loại định mức trước khi báo giá tổ máy.

Nhà máy Yangzhou của chúng tôi kiểm tra tải mỗi tổ máy xuất khẩu trước khi giao trên bộ tải điện tử 2 MW, kiểm tra điện áp, tần số, áp dầu, nhiệt độ nước làm mát và các chức năng bảo vệ trong toàn dải tải. Bảo hành nhà máy tiêu chuẩn bao một năm hoặc 1000 giờ vận hành, tùy điều nào đến trước; động cơ, alternator và bộ điều khiển được xử lý theo hợp đồng mua và tài liệu bảo hành.

## Gửi danh mục tải và số liệu đo cho chúng tôi

Nếu máy phát của bạn ngắt, sụt hoặc dừng khi tải đến, hãy gửi số liệu bộ điều khiển, danh mục tải động cơ và thiết bị, số giờ vận hành, lịch sử bảo dưỡng nhiên liệu và dầu, cùng mọi mã báo động. Đội ngũ kỹ thuật có thể giúp phân biệt vấn đề chỉ về chọn công suất, hạn chế nhiên liệu hoặc không khí, dòng khởi động động cơ, hay lỗi kích từ và bảo vệ trước khi sắp xếp dịch vụ tại chỗ.
