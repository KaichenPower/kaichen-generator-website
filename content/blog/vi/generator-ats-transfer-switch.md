---
title: "Công tắc chuyển tự động ATS cho máy phát điện dự phòng: Vì sao tổ máy không chuyển sang máy phát khi lưới mất và các kiểm tra cần thực hiện tại công trình"
date: "2026-12-16"
excerpt: "Tủ ATS là mắt xích chuyển tải từ lưới điện quốc gia sang máy phát điện dự phòng. Hướng dẫn này giải thích chuỗi chuyển tự động hoạt động thế nào, cách phân biệt lỗi mạch lấy tín hiệu lưới với lỗi cơ cấu chấp hành, các cài đặt bộ điều khiển và thời gian trễ cần kiểm tra, cùng vì sao tổ máy có thể không quay lại lưới sau khi điện lực khôi phục."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Tổ máy phát điện diesel khung mở đặt trong nhà xưởng; nhìn thấy động cơ, bộ tản nhiệt, máy phát và bảng điều khiển](/images/blog/generator-ats-transfer-switch.jpg)

Khi máy phát dự phòng bảo vệ một tòa nhà, nhà máy hoặc phòng khám, khách hàng thường chỉ chú ý hai điều trong lúc mất điện: đèn tắt rồi đèn sáng lại. Đằng sau quá trình chuyển tải này là tủ ATS, công tắc chuyển tự động đưa phụ tải được bảo vệ từ lưới công trình sang máy phát và chuyển lại khi lưới khôi phục. Một câu hỏi hậu mãi phổ biến mô tả một hỏng bức bối: máy phát khởi động và chạy nhưng công trình vẫn mất điện, hoặc tổ máy không chuyển sang máy phát dù đang sản xuất điện.

Hướng dẫn này tổng hợp các kiểm tra phía tủ ATS theo ghi nhận câu hỏi hậu mãi xuất khẩu và kinh nghiệm nghiệm thu lắp đặt tại nhà máy Dương Châu của chúng tôi. Nội dung tập trung vào tủ chuyển và chuỗi điều khiển, tách biệt với các lỗi khởi động động cơ và lỗi đầu ra máy phát. Các hỏng động cơ không khởi động được xem trong [hướng dẫn chẩn đoán máy phát không nổ máy](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/), còn tổ máy chạy nhưng không đưa điện áp ra phụ tải được phân tích trong [hướng dẫn: khởi động được nhưng không chuyển tải](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/).

## 1. Vị trí của ATS trong chuỗi cấp điện tự động

Trong hệ thống dự phòng tự động, việc chuyển tải diễn ra theo một trình tự cố định:

- **Lấy tín hiệu lưới:** bộ điều khiển ATS giám sát điện áp lưới vào và trạng thái pha.
- **Phát hiện lưới mất:** khi điện áp ra ngoài dải chấp nhận trong thời gian trễ đã đặt, bộ điều khiển gửi lệnh khởi động tới máy phát.
- **Ổn định máy phát:** bộ điều khiển chờ tốc độ động cơ và điện áp máy phát ổn định trong phạm vi cho phép.
- **Chuyển tải:** các tiếp điểm hoặc aptomat ATS mở đường lưới và đóng đường máy phát vào phụ tải.
- **Quay lại sau khôi phục:** khi lưới ổn định trong thời gian trễ quay lại, bộ điều khiển đưa phụ tải về lưới và cho tổ máy nguội trước khi dừng.

Như vậy tủ đảm nhận hai vai trò: nhận biết lưới có khỏe mạnh hay không, và thực hiện đóng cắt thực tế dưới khóa liên động điện và cơ khí ngăn hai nguồn điện nối chung với nhau.

## 2. Phân tách đầu tiên: lỗi tín hiệu hay lỗi cơ cấu?

Trước khi đụng vào cài đặt, bước đầu hữu ích là xác định phía nào của ATS đã hỏng.

- **Xác nhận lưới thực sự mất điện:** kiểm tra nguồn vào tại các đầu cực ATS bằng đồng hồ hoặc chỉ báo riêng, không chỉ dựa vào đèn trong công trình. Một sự cố thiếu pha, mất pha hoặc điện áp quá thấp có thể làm bộ điều khiển vốn kỳ vọng tín hiệu lưới sạch bị nhầm lẫn.
- **Kiểm tra mạch lấy tín hiệu lưới:** truy dây tín hiệu tìm dây đứt, đầu nối lỏng, cầu chì đứt hoặc pha hở khiến bộ điều khiển không đọc được trạng thái lưới thật.
- **Quan sát hành vi bộ điều khiển:** ghi nhận tổ máy có nhận lệnh khởi động hay không. Nếu động cơ nổ nhưng tiếp điểm không chuyển động, chuỗi tín hiệu và khởi động có thể tốt và lỗi nằm gần cơ cấu chấp hành chuyển mạch hơn. Nếu tổ máy không bao giờ nhận lệnh khởi động, nghi ngờ mạch lấy tín hiệu lưới hoặc ngõ vào bộ điều khiển trước.

Việc phân tách như vậy tránh việc rà soát động cơ, máy phát và tủ khi chỉ một mắt xích đã hỏng.

## 3. Cài đặt bộ điều khiển và thời gian trễ cần kiểm tra

Nhiều hỏng ATS bề ngoài là vấn đề tham số hoặc chế độ, không phải phần cứng hỏng.

- **Bật chế độ tự động:** tủ phải ở chế độ tự động (điều khiển từ xa). Bộ điều khiển để chế độ thủ công hoặc công tắc chọn tại chỗ sẽ không phản ứng khi lưới mất dù tổ máy đã sẵn sàng về cơ khí.
- **Thời gian trễ khởi động:** xác nhận thời gian trễ mất lưới đặt phù hợp công trình; trễ quá ngắn sẽ chuyển khi áp sụt tạm thời, còn trễ quá dài sẽ trễ lệnh khởi động sau khi mất điện thật.
- **Trễ máy phát sẵn sàng:** kiểm tra bộ điều khiển chờ điện áp và tần số ổn định trước khi ra lệnh chuyển tải. Nếu cố chuyển khi tổ máy còn đang lên tốc, việc chuyển có thể bị hủy hoặc phụ tải rớt.
- **Giới hạn điện áp và tần số:** đối chiếu các ngưỡng lưới và máy phát chấp nhận được với phụ tải được bảo vệ; ngưỡng lệch có thể từ chối một lần chuyển hợp lệ hoặc chấp nhận nguồn yếu.

Sổ hướng dẫn bộ điều khiển theo model ATS lắp đặt quy định giá trị tham số đúng, và các giá trị này phải theo tủ điều khiển đi kèm tổ máy chứ không phải một bảng chung.

## 4. Kiểm tra cơ cấu chấp hành và nguồn mạch điều khiển

Khi bộ điều khiển ra lệnh đúng, phía chuyển mạch thực tế là chỗ tiếp theo cần xem.

- **Cơ cấu chuyển mạch:** kiểm tra tiếp điểm hoặc động cơ aptomat và cuộn hút xem có dấu cháy, cuộn đứt hoặc kẹt cơ khí không; cuộn không hút được sẽ không đóng đường máy phát dù có lệnh.
- **Nguồn mạch điều khiển:** xác nhận mạch điều khiển tủ có nguồn khỏe: biến áp mạch điều khiển, cầu chì, nguồn một chiều hoặc pin dự phòng theo trang bị. Mạch điều khiển mất nguồn có thể để thiết bị chuyển mạch kẹt ở vị trí cuối.
- **Khóa liên động và cơ cấu:** kiểm tra khóa liên động điện và cơ khí ngăn đóng đồng thời lưới và máy phát, cùng cần truyền động, tiếp điểm và công tắc phụ về mài mòn, bụi bẩn hoặc vật cản.
- **Phản hồi tiếp điểm phụ:** đối chiếu phản hồi vị trí từ tiếp điểm phụ với vị trí tiếp điểm thực; vị trí báo sai có thể khiến bộ điều khiển từ chối hành động tiếp theo.

Nếu tổ máy rớt tải hoặc nhảy chỉ sau khi có phụ tải, các kiểm tra công suất và khởi động động cơ được xem riêng trong [hướng dẫn nhảy máy và mất tải dưới phụ tải](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/). Pin khởi động yếu ngăn việc nổ máy tin cậy được đề cập trong [hướng dẫn: vì sao pin máy phát liên tục cạn](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/).

## 5. Vì sao tổ máy có thể không quay lại lưới sau khi điện lực khôi phục

Một lỗi chuyển tải hoạt động theo cả hai chiều. Sau khi lưới về, phụ tải phải quay về lưới và máy phát phải nguội rồi dừng. Các lý do phổ biến khiến điều này không xảy ra:

- **Lỗi lấy tín hiệu lưới:** bộ điều khiển không nhận ra điện áp lưới đã trở về dải chấp nhận.
- **Thời gian trễ quay lại đặt sai:** lưới phải ổn định trong thời gian trễ quay lại trước khi chuyển về; trễ quá dài giữ tổ máy dưới tải, còn trễ ngắn có thể nhảy qua nh lại giữa hai nguồn.
- **Chương trình quay lại:** logic quay lại của bộ điều khiển có thể đòi điều kiện chưa đáp ứng, như áp ổn định, tần số ổn định hoặc thời gian nguội tối thiểu.
- **Thiết bị chuyển mạch đường lưới:** tiếp điểm hoặc aptomat phía lưới có thể không đóng lại sau thời gian dự phòng dài.

Các kiểm tra này lặp lại trình tự chuyển ban đầu theo thứ tự đảo ngược.

## 6. Nghiệm thu lắp đặt và kiểm tra tại nhà máy

Nhà máy Dương Châu của chúng tôi kiểm tra từng tổ máy xuất khẩu dưới tải trên bộ tải điện tử 2 MW, đối chiếu điện áp, tần số, áp dầu, nhiệt nước làm mát và các chức năng bảo vệ trên toàn dải tải trước khi giao hàng. Khóa liên động ATS, ngưỡng tín hiệu và thời gian trễ chuyển được đặt theo sơ đồ điều khiển đã thống nhất trong thử nghiệm nhà máy. Tại công trình, kỹ sư nghiệm thu nên kiểm tra một lần chuyển thật lưới–máy phát–lưới dưới tải khi điều kiện cho phép, và xác nhận bộ điều khiển ghi nhận đúng trình tự cùng mọi báo động.

Ở các chuyến khám bảo dưỡng hàng tháng, nên xem tủ ATS cùng các kiểm tra động cơ trong [danh sách bảo dưỡng](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/): giữ tủ sạch và khô, kiểm tra nguồn điều kh và cầu chì, lắng nghe tiếng kẹt tiếp điểm bất thường, và xác nhận bộ điều khiển hiển thị trạng thái lưới khỏe mạnh giữa các lần mất điện.

## Gửi chúng tôi quan sát về công tắc chuyển

Nếu máy phát nổ nhưng phụ tải không chuyển, tổ máy không quay lại lưới sau khi lưới về, hoặc bộ điều khiển báo động ATS hay mất lưới, gửi chúng tôi số giờ máy, model bộ điều khiển và thông báo hiển thị, điện áp lưới đo tại đầu cực ATS, và liệu thiết bị chuyển mạch có di chuyển theo lệnh không. Đội ngũ kỹ thuật có thể giúp xác định vấn đề nằm ở mạch lấy tín hiệu lưới, cài đặt bộ điều khiển, cơ cấu chấp hành hay khóa liên động, và xác nhận cấu hình cùng phụ tùng thay thế phù hợp cho công trình của bạn.

[Nhận báo giá](/contact)
