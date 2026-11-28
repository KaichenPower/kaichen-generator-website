---
title: "Máy phát điện diesel khởi động nhưng không chuyển tải: kiểm tra ATS, cầu dao và AVR"
date: "2026-11-28"
excerpt: "Khi động cơ chạy nhưng tòa nhà vẫn mất điện, nguyên nhân thường ở cầu dao đầu ra, logic chuyển ATS, hệ thống kích từ/AVR hoặc dây tải. Hướng dẫn này nêu rõ vị trí đo trước và thông số cần gửi cho kỹ thuật viên."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Máy phát diesel kiểu mở được chuẩn bị cho kiểm tra điện](/images/blog/blog-cummins-200kw-standard.jpg)

Máy phát khởi động nhưng không nhận tải là lỗi khác với máy hoàn toàn không nổ. Động cơ đã chứng tỏ nó có thể quay, đánh lửa và chạy được, nhưng ánh sáng, động cơ hoặc thiết bị công trình vẫn ở nguồn lưới, hoặc vẫn mất điện sau khi ATS đáng lẽ đã chuyển bus tòa nhà. Ở giai đoạn này, chỉ kiểm tra ắc quy hoặc nhiên liệu sẽ không giải quyết được sự cố.

Hướng dẫn này theo trình tự đội ngũ dịch vụ của chúng tôi dùng tại công trình: trước tiên xác nhận máy phát có tạo ra điện áp hay không, sau đó kiểm tra cầu dao đầu ra và hệ thống bảo vệ, rồi đến bộ chuyển nguồn tự động, cuối cùng là dây tải và cân bằng tải. Các phép đo điện phải do thợ điện đủ trình độ thực hiện, có khóa cách ly, đầu đo phù hợp và sơ đồ một tuyến của công trình.

## 1. Tách biệt “động cơ chạy” và “điện tới tải”

Hệ thống dự phòng có thể lỗi độc lập ở bốn giai đoạn:

1. Bộ điều khiển nhận tín hiệu mất lưới và khởi động động cơ.
2. Máy phát tạo điện áp sau khi động cơ đạt tốc độ định mức.
3. Cầu dao đầu ra đóng và hệ thống bảo vệ cho phép cấp điện cho tải.
4. ATS chuyển bus tòa nhà từ lưới sang máy phát.

Nếu động cơ chạy nhưng bus tòa nhà không đổi, lỗi có thể ở bất kỳ giai đoạn nào sau khởi động. Không nên coi máy phát là hỏng trước khi đo điện áp tại cực máy phát, cầu dao phía máy phát, đầu vào ATS và cực tải.

Nên ghi lại hiển thị của bộ điều khiển: báo động, trễ chuyển, cầu dao mở, áp thấp, quá dòng hoặc mất pha. Các thông báo này giúp thu hẹp phạm vi trước khi mở tủ điện.

## 2. Kiểm tra đầu ra máy phát: điện áp, tần số và tốc độ

Trước khi xem ATS, hãy xác nhận máy phát có thực sự sản sinh điện hay không.

Với tổ máy 50 Hz, tốc độ định mức thường là 1500 rpm; với tổ máy 60 Hz là 1800 rpm. Đo tần số tại bộ điều khiển hoặc cực máy phát. Nếu tần số thấp hoặc không ổn định, động cơ có thể chưa đạt tốc độ định mức do hạn chế nhiên liệu, vấn đề bộ điều tốc, khí trong hệ thống nhiên liệu hoặc quá tải. Nếu tần số ổn định nhưng điện áp mất hoặc dao động, lỗi nhiều khả năng ở hệ thống kích từ, AVR, chổi than, cuộn dây kích từ hoặc từ dư.

Trên máy phát không chổi than đỗ lâu, từ dư có thể bị mất. Động cơ chạy bình thường nhưng máy phát không tạo được điện áp khởi đầu cần cho kích từ. Lỗi này được chẩn đoán khi tốc độ và nhiên liệu bình thường mà điện áp đầu ra vẫn gần bằng không.

| Điểm kiểm tra | Nội dung đo | Nguyên nhân thường gặp khi mất điện |
|---|---|---|
| Màn hình bộ điều khiển | Tần số, điện áp, mã báo động | Tốc độ bình thường nhưng áp 0: kích từ hoặc AVR |
| Cực máy phát | Điện áp pha-pha và pha-trung tính | Không có áp tại đây nghĩa là lỗi trước cầu dao |
| Tốc độ động cơ | 1500 rpm ở 50 Hz hoặc 1800 rpm ở 60 Hz | Tốc độ thấp hoặc không ổn định cho thấy nhiên liệu/bộ điều tốc |
| Ắc quy và nguồn điều khiển | Điện áp 12 V hoặc 24 V | Nguồn điều khiển yếu có thể ngăn đóng cầu dao hoặc chuyển ATS |

## 3. Kiểm tra cầu dao đầu ra và khóa bảo vệ

Nếu máy phát tạo đúng điện áp nhưng tải vẫn mất điện, điểm tiếp theo là cầu dao phía máy phát.

Kiểm tra cầu dao có nhảy về vị trí mở không. Quá dòng, ngắn mạch, chạm đất hoặc khóa bảo vệ có thể để động cơ chạy nhưng chặn cầu dao cấp điện cho bus. Ghi lại trạng thái nhảy trước khi đặt lại. Đặt lại mà không tìm nguyên nhân có thể khiến cầu dao nhảy lại trong lúc mất điện.

Cũng kiểm tra:

- Cực cầu dao lỏng, cháy hoặc đổi màu.
- Nguồn mạch đóng cầu dao.
- Cài đặt bảo vệ áp thấp, quá dòng và chạm đất.
- Tiết diện và đầu nối cáp đầu ra khi sụt áp quá mức.
- Cân bằng ba pha sau khi tải được khôi phục.

Khởi động động cơ tạo dòng khởi động lớn. Nếu cầu dao chỉ nhảy khi động cơ khởi động, xem lại phương thức khởi động, tiết diện cáp, cài đặt bộ điều khiển và công suất máy phát có đủ kVA khởi động của động cơ hay không.

## 4. Kiểm tra logic chuyển ATS và nhận diện lưới

ATS quyết định khi nào ngắt lưới, đóng tiếp xúc máy phát và trả bus sau khi lưới ổn định. Máy phát có thể chạy hoàn hảo nhưng ATS không chuyển do lỗi nhận diện, nguồn điều khiển hoặc tiếp xúc.

Kiểm tra theo thứ tự:

1. **Chế độ tự động:** Xác nhận bộ điều khiển và ATS đang ở chế độ tự động, không phải thủ công hoặc thử nghiệm.
2. **Nhận diện lưới:** Kiểm tra mạch đo lưới có nhận diện mất điện thực sự không. Dây đo đứt, mất pha hoặc tín hiệu biến áp sai có thể khiến ATS tưởng lưới vẫn khỏe.
3. **Nguồn điều khiển:** Mạch phụ ATS cần nguồn ổn định. Ắc quy yếu, cầu chì lỏng hoặc nguồn điều khiển chết có thể ngăn tiếp xúc đóng.
4. **Cuộn dây tiếp xúc hoặc cầu dao:** Lắng nghe tiếp xúc chuyển có hút điện không. Nếu cuộn không hút, có thể cần thay; nếu hút nhưng bus không đổi, hãy tìm tiếp điểm, liên khóa hoặc liên kết cơ khí.
5. **Trễ chuyển và trả về:** Một số bộ điều khiển chờ động cơ nóng, lưới ổn định và độ trễ cố định trước khi chuyển hoặc trả về. Xác nhận cài đặt khớp thiết kế công trình.
6. **Liên khóa cơ khí:** Tiếp xúc lưới và máy phát không được đóng cùng lúc. Liên khóa hỏng hoặc chỉnh sai có thể khóa chuyển máy phát vì lý do an toàn.

Nếu lưới trở lại nhưng máy phát không dừng, hãy kiểm tra riêng mạch nhận diện ATS và tham số trễ trả về của bộ điều khiển.

## 5. Truyền tải phía tải sau ATS

Khi ATS hiển thị đã chuyển nhưng thiết bị vẫn không chạy, hãy đi xuống bus tải.

Kiểm tra cầu dao phía tải đã đóng chưa, cực có siết chặt chưa và có pha nào bị mất không. Mất cân bằng ba pha nghiêm trọng, nối trung tính lỏng hoặc trip rò đất có thể khiến một số thiết bị có điện còn thiết bị khác dừng. Với ổ cắm một pha, xác nhận pha và trung tính; với động cơ ba pha, xác nhận thứ tự pha và cài đặt bảo vệ động cơ.

Nếu có điện áp đầu ra ATS nhưng không có tại tủ phân phối, điểm đứt thường ở cáp, khối đầu nối, cầu dao hoặc mối nối giữa các điểm đó. Đo điện áp ở từng bước tiếp cận được, đừng giả định cáp tốt.

## 6. Phân biệt lỗi điện áp và lỗi động cơ

Dạng triệu chứng giúp xác định phía hệ thống:

- **Tần số và điện áp dao động cùng nhau:** Kiểm tra nhiên liệu, lọc gió, hạn chế gió, bộ điều tốc, bộ truyền động và biến đổi tải.
- **Tần số ổn định, điện áp dao động hoặc sụt dưới tải:** Kiểm tra AVR, cuộn dây kích từ, chổi than ở máy phát có chổi, mối nối kích từ lỏng và cân bằng pha.
- **Điện áp bình thường ở máy phát, mất ở ATS:** Tập trung vào cầu dao, khóa bảo vệ, dây điều khiển và tiếp điểm ATS.
- **ATS đã chuyển nhưng tủ tải mất điện:** Kiểm tra cầu dao phía sau, đầu nối, tính liên tục pha và bảo vệ trung tính/đất.

## 7. Chuẩn bị trước khi gọi kỹ thuật viên

Bộ chẩn đoán rõ ràng giúp giảm thời gian sửa chữa. Thu thập:

- Mã báo động và lịch sử báo động của bộ điều khiển.
- Điện áp tại cực máy phát, đầu vào/đầu ra ATS và tủ bị ảnh hưởng.
- Tần số, tốc độ động cơ và số giờ chạy.
- Điện áp ắc quy hoặc nguồn điều khiển.
- Sơ đồ một tuyến, model ATS và cài đặt cầu dao.
- Ảnh màn hình bộ điều khiển, tủ ATS và đầu nối cáp.
- Lỗi xuất hiện khi khởi động lần đầu, sau lâu ngày nghỉ, hay chỉ khi động cơ khởi động.

Nhà máy tại Yangzhou của chúng tôi thử mọi tổ máy xuất khẩu trên bộ tải số công suất 2 MW trước khi giao hàng, kiểm tra điện áp, tần số, áp suất dầu, nhiệt độ nước làm mát và các chức năng bảo vệ trong toàn dải tải. Bảo hành tiêu chuẩn nhà máy áp dụng một năm hoặc 1000 giờ vận hành, tùy điều kiện nào đến trước; điều kiện động cơ, máy phát và bộ điều khiển tuân theo hợp đồng mua bán và tài liệu bảo hành. Tại công trình, hệ thống dây, cài đặt ATS, tiết diện cáp và cân bằng tải vẫn phải khớp thiết kế dự án.

## Kiểm tra liên quan và bước tiếp theo

Nếu máy phát hoàn toàn không khởi động, xem các nguyên nhân thường gặp trong [hướng dẫn chẩn đoán máy phát diesel](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Để phòng ngừa định kỳ, hãy theo [danh sách bảo trì hàng tháng cho máy phát](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Các tổ máy kiểu mở như [máy phát diesel Cummins 200–290 kW kiểu mở](/products/cummins-200-290kw-open-diesel-generator/) thường được dùng khi khu vực dự án có vỏ bao, thông gió và tủ ATS riêng.

Gửi danh sách tải, sơ đồ một tuyến, mã báo động bộ điều khiển và các giá trị điện áp đã đo. Đội ngũ kỹ thuật có thể giúp xác định lỗi là kích từ máy phát, chuyển ATS, trip bảo vệ hay lỗi dây phía tải trước khi sắp xếp dịch vụ tại công trình.
