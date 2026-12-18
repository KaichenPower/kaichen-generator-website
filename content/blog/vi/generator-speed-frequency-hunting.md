---
title: "Tại sao tốc độ hoặc tần số máy phát diesel dao động (chạy rong): kiểm tra cấp nhiên liệu, bộ điều tốc và bộ truyền động"
date: "2026-12-18"
excerpt: "Khi kim tần số lên xuống và động cơ rung hoặc chạy rong, vấn đề thường nằm ở phía điều chỉnh tốc độ động cơ chứ không phải máy phát điện. Hướng dẫn này tách biệt lỗi cấp nhiên liệu với lỗi bộ điều tốc và bộ truyền động, liệt kê các kiểm tra theo thứ tự tại hiện trường và giải thích tốc độ không ổn định ảnh hưởng tải kết nối như thế nào."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Tổ máy phát diesel khung hở Cummins trong sân nhà máy: thấy động cơ, bộ làm mát, máy phát và bảng điều khiển](/images/blog/generator-speed-frequency-hunting.jpg)

Trên một máy phát dự phòng khỏe mạnh, tần số giữ ổn định ở 50 Hz (1500 vòng/phút đối với tổ máy bốn cực), kim điện áp và dòng điện di chuyển êm. Một bức tranh khác xuất hiện khi tần số dao động lên xuống, động cơ nhịp nhàng và tổ máy bắt đầu chạy rong hoặc tuần hoàn: kim đi lui tới, màu khói thay đổi theo nhịp, tiếp điểm hoặc rơ le có thể rung theo sự dao động. Hướng dẫn này theo các câu hỏi sau bán hàng và thực hành băng tải thử tải được ghi nhận tại nhà máy Yangzhou của chúng tôi. Nó tập trung vào phía điều chỉnh tốc độ động cơ và tách lỗi cấp nhiên liệu khỏi lỗi bộ điều tốc và bộ truyền động, thay vì coi toàn bộ tổ máy là một ẩn số duy nhất.

## 1. Tốc độ hoặc tần số không ổn định trông như thế nào

Sự bất ổn định tốc độ hiện trên hiển thị tần số của bộ điều khiển trước, rồi mới thể hiện trên tải kết nối.

- **Dao động tần số:** kim tần số nằm trên và dưới giá trị cài đặt lặp đi lặp lại thay vì giữ 50 Hz. Tốc độ động cơ tương ứng dao động quanh 1500 vòng/phút. Với tổ máy 60 Hz, tốc độ tham chiếu là 1800 vòng/phút.
- **Chạy rong và khói:** động cơ nhịp nhàng, màu khí thải đổi theo mỗi xung, tổ máy không ổn định ở tốc độ không tải hoặc tốc độ tải ổn định.
- **Dấu hiệu phía tải:** đèn chớp, động cơ và tiếp điểm phản ứng với dao động, điện áp và tần số chuyển động cùng nhau khi động cơ thiếu điều chỉnh tốc độ.

Việc sớm phân hai phía sẽ giúp ích. Điện áp sụt hoặc sập dưới tải chỉ về máy phát hoặc AVR, được xem trong [hướng dẫn: chạy nhưng không truyền công suất](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Tần số dao động khi điện áp còn khoảng đáng kể chỉ về phía điều chỉnh tốc độ động cơ được đề cập ở đây. Nếu động cơ không quay chút nào, phần kiểm tra lỗi khởi động riêng nằm trong [hướng dẫn: không khởi động được](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Kiểm tra đầu tiên: cấp nhiên liệu

Cấp nhiên liệu không đều là điểm khởi đầu thường gặp của chạy rong, vì động cơ chỉ giữ được tốc độ đều khi nhiên liệu đến xi lanh với nhịp độ ổn định.

- **Bộ lọc nhiên liệu hoặc bộ tách nước bị tắc:** bộ lọc bị hạn chế làm động cơ thiếu nhiên liệu gián đoạn, còn bộ tách chứa nước làm nhiên liệu đến không đều. Nếu phải xả nước mỗi ngày hoặc thấy nước trong nhiên liệu, triệu chứng và bước làm sạch được trình bày trong [hướng dẫn: nước trong nhiên liệu diesel](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Chất lượng nhiên liệu kém:** nhiên liệu không đúng quy cách, nhiễm bẩn hoặc trộn nhiều cấp gây cháy không đều và tốc độ không ổn định.
- **Không khí hoặc nước trong đường nhiên liệu:** bọt khí hoặc ẩm giữ lại làm cấp nhiên liệu gián đoạn, khiến tốc độ thả ra và kéo lại theo từng nhịp.

Kiểm tra theo thứ tự: thay bộ lọc nhiên liệu, xả và kiểm tra bộ tách nước, xả khí khỏi đường ống, lần theo đầu nối hoặc phớt hở, và xác nhận nhiên liệu dùng phù hợp quy cách động cơ.

## 3. Kiểm tra bộ điều tốc và hệ thống điều chỉnh tốc độ

Sau khi loại trừ phía nhiên liệu, hệ thống điều chỉnh tốc độ là nơi tiếp theo cần xem xét.

- **Tay nối cơ cấu điều tốc:** với điều khiển cơ khí, cần ga lỏng, tay nối mòn hoặc độ dư quá lớn khiến bộ điều tốc không theo kịp tải động cơ.
- **Cài đặt bộ điều tốc điện tử:** bộ điều tốc điện tử cài sai, lệch hiệu chuẩn hoặc mất kiểm soát có thể tạo tín hiệu tốc độ lên xuống.
- **Bộ truyền động và tay nối liên kết:** bộ truyền động ga có thể kẹt, tay nối có thể bị uốn hoặc mòn, khiến thanh cấp nhiên liệu không di chuyển trơn tru trên toàn hành trình.

Kiểm tra cần ga và tay nối về độ chặt và độ dư, đối chiếu tham số bộ điều tốc điện tử với sơ đồ điều khiển đi kèm tổ máy, và xác nhận bộ truyền động di chuyển trơn tru không kẹt hoặc không có bước nhảy trong hành trình.

## 4. Ảnh hưởng của tải lên tốc độ

Tải cũng ảnh hưởng đến cách bộ điều tốc phải làm việc.

- **Dao động tải nhanh:** khởi động động cơ lớn và các cú va tải lặp lại kéo tốc độ xuống rồi cho phục hồi, buộc bộ điều tốc liên tục chỉnh sửa. Nếu tổ máy cắt mạch hoặc mất công suất chỉ sau khi tải nối, kiểm tra khả năng và khởi động động cơ được xem trong [hướng dẫn: cắt mạch và mất công suất](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Chạy dài ở tải thấp:** cặn carbon và tích tụ ướt do tải nhẹ kéo dài có thể làm cháy không ổn định, biểu hiện chạy thô và tốc độ không đều. Nguyên nhân và thực hành băng tải thử tải được trình bày trong [hướng dẫn: dưới tải và tích tụ ướt](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Thứ tự kiểm tra đề xuất tại hiện trường

Từ các lỗi thường gặp và dễ tiếp cận đến hệ thống điều khiển động cơ:

1. **Ghi lại quan sát:** ghi phạm vi dao động tần số và tốc độ, lỗi xuất hiện dưới tải hay không tải, và mã báo động của bộ điều khiển hiển thị trên màn hình.
2. **Cấp nhiên liệu:** đổi lọc, xả bộ tách, xả khí đường ống và kiểm tra chất lượng nhiên liệu.
3. **Tay nối cơ khí:** siết và kiểm tra cần ga, tay nối bộ điều tốc về mòn và độ dư.
4. **Bộ điều tốc và bộ truyền động:** kiểm tra tham số bộ điều tốc điện tử và xem bộ truyền động về kẹt, tay nối uốn hoặc hành trình không đều.
5. **Tải và chế độ:** xem lại hồ sơ tải và liệu tổ máy có chạy quá nhẹ trong thời gian dài.

## 6. Kiểm tra phía nhà máy

Nhà máy Yangzhou của chúng tôi thử mỗi tổ máy xuất khẩu dưới tải trên băng tải thử tải số hóa 2 MW, kiểm tra điện áp, tần số, áp dầu, nhiệt độ nước làm mát và các chức năng bảo vệ trên toàn dải tải trước khi giao hàng. Tham số bộ điều tốc được đặt theo sơ đồ điều khiển đã thống nhất trong thử nghiệm nhà máy. Tại hiện trường, kỹ sư đưa vào vận hành nên xác nhận tần số ổn định và sự phục hồi sau bước tải khi điều kiện cho phép, thay vì đánh giá tổ máy chỉ bằng tốc độ không tải. Các kiểm tra động cơ định kỳ cho mỗi chuyến thăm hàng tháng được liệt kê trong [danh sách bảo trì](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Gửi quan sát về tốc độ và tần số cho chúng tôi

Nếu tần số máy phát của bạn dao động lên xuống, động cơ nhịp nhàng hoặc chạy rong, hoặc bộ điều khiển báo động tốc độ hay tần số, hãy gửi số đọc đồng hồ giờ, kiểu bộ điều khiển và thông báo hiển thị, phạm vi dao động tần số và tốc độ, tình trạng lọc nhiên liệu và bộ tách nước, cũng như lỗi chỉ xuất hiện dưới tải hay không. Đội ngũ kỹ thuật của chúng tôi giúp đánh giá vấn đề nằm ở cấp nhiên liệu, bộ điều tốc hay bộ truyền động, và xác nhận cài đặt phù hợp cùng phụ tùng thay thế cho lắp đặt của bạn.

[Nhận Báo Giá](/contact)
