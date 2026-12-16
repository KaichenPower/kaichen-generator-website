---
title: "Yedek Jeneratörler için ATS Otomatik Transfer Anahtarı: Şebeke Kesilince Ünite Neden Jeneratöre Geçmez ve Sahada Yapılacak Kontroller"
date: "2026-12-16"
excerpt: "ATS panosu, yükünüzü şebekeden yedek jeneratöre devreden bağlantı halkasıdır. Bu kılavuzda otomatik transfer zincirinin nasıl çalıştığı, şebeke algılama arızası ile yürütücü arızasının nasıl ayrıştırılacağı, kontrolör ayarları ve gecikmelerin neler olduğu ve besleme geri geldikten sonra ünite neden şebekeye dönmeyebileceği anlatılır."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Atölyede kurulu, açık şaseli dizel jeneratör; motor, radyatör, alternatör ve kontrol paneli görünüyor](/images/blog/generator-ats-transfer-switch.jpg)

Bir yedek jeneratör bir binayı, fabrikayı veya kliniği korurken, müşteri kesinti sırasında genelde yalnızca iki şey fark eder: ışık söner, sonra ışık geri gelir. Bu devralmanın arkasında ATS panosu — yükü korumalıyı şebekeden jeneratöre ve şebeke geri geldiğinde yeniden geri devreden otomatik transfer anahtarı — bulunur. Satış sonrası hizmette sık sorulan bir konu, can sıkıcı bir arızayı tarif eder: jeneratör çalışıp devir yapar ama tesis elektriksiz kalır, ya da elektrik ürettiği halde ünite jeneratöre geçmez.

Bu kılavuz, ihracat satış sonrası Soru kayıtlarımızdaki ve Yangzhou fabrikamızdaki devreye alma pratiğindeki ATS tarafı kontrollerini aktarır. Motor çalıştırma arızaları ve alternatör çıkış arızalarından ayrı olarak transfer panosu ve kontrol zincirine odaklanır. Motorun çalışmaması sorunları [jeneratörün neden çalışmadığı arıza kılavuzu](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/)nda, çalışıyor ama yüke gerilim göndermeyen ünite ise [çalışıyor ama güç devri yapmıyor kılavuzu](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/)nda ele alınır.

## 1. ATS'nin otomatik besleme zincirindeki yeri

Otomatik yedek tesisatta transfer sabit bir sırayla gerçekleşir:

- **Şebeke algılama:** ATS kontrolörü gelen şebeke gerilimini ve faz durumunu izler.
- **Şebeke arızası tespiti:** Gerilim ayarlı gecikme boyunca kabul edilebilir aralığın dışına çıkınca kontrolör jeneratöre çalıştırma komutu gönderir.
- **Jeneratör Stabilizasyonu:** Kontrolör, motor devri ve jeneratör gerilimi izin verilen aralıkta oturana kadar bekler.
- **Transfer:** ATS kontaktörleri veya şalteri şebeke hattını açar ve jeneratör hattını yüke kapatır.
- **Geri dönüş:** Şebeke, geri dönüş gecikmesi boyunca sabit kaldığında kontrolör yükü şebekeye geri alır ve üniteyi durdurmadan önce soğumaya bırakır.

Pano böyle iki görevi üstlenir: şebekenin sağlıklı olup olmadığını algılamak ve iki beslemenin aynı anda birbirine bağlanmasını engelleyen elektriksel ve mekanik kilitleme altında fiziksel değiştirmeyi gerçekleştirmek.

## 2. Öncelikli ayrım: sinyal arızası mı yürütücü arızası mı?

Ayarlara dokunmadan önce yararlı ilk adım, arızanın ATS'nin hangi tarafında olduğuna karar vermektir.

- **Şebekenin gerçekten kesik olduğunu doğrulayın:** Yalnızca tesisat ışıklarına değil, bir ölçü cihazı veya ayrı gösterge ile ATS terminal girişindeki beslemeyi kontrol edin. Kısmi kesinti, eksik faz ya da çok düşük gerilim, temiz şebeke sinyali bekleyen kontrolörü yanıltabilir.
- **Şebeke algılama devresini kontrol edin:** Algılama kablolarını kopmuş iletken, gevşek terminal, yanmış sigorta ya da kontrolörün gerçek şebeke durumunu okumasını engelleyen açık faz açısından tarayın.
- **Kontrolörün ne yaptığını gözleyin:** Üniteye hiç çalıştırma komutu gidip gitmediğini not edin. Motor çalışıyor ama kontaktörler hareket etmiyorsa algılama ve çalıştırma zinciri sağlam olabilir, arıza değiştirme yürütücüsüne daha yakındır. Üniteye hiç çalıştırma komutu gitmiyorsa öncelikle şebeke algılama devresini veya kontrolör girişini şüphelenin.

Sorunu bu şekilde ayırmak, sadece tek halka arızalıyken motor, alternatör ve panoyu taramayı önler.

## 3. Kontrolör ayarları ve kontrol edilecek gecikmeler

Görünür birçok ATS arızası, bozuk donanım değil parametre veya mod meselesidir.

- **Otomatik mod açık:** Pano otomatik (uzaktan) modda olmalıdır. Elle modda bırakılmış bir kontrolör veya lokal seçici, ünite mekanik olarak hazır olsa da şebeke arızasına tepki vermez.
- **Çalıştırma gecikmesi:** Şebeke kesinti gecikmesinin tesisata göre ayarlandığını doğrulayın; çok kısa gecikme anlık bir çöküşte devreye girerken, fazla uzun gecikme gerçek kesintiden sonra çalıştırma komutunu geciktirir.
- **Jeneratör hazırlık gecikmesi:** Gerilim ve frekans oturmadan kontrolörün transfer komutu vermesini beklediğini doğrulayın. Ünite daha devir alıyorken değiştirmeye kalkarsa transfer iptal olabilir veya yük düşebilir.
- **Gerilim ve frekans limitleri:** Kabul edilebilir şebeke ve jeneratör eşiklerinin korunacak yüklerle uyumlu olduğunu doğrulayın; uyumsuz limitler geçerli bir transferi reddedebilir ya da zayıf bir beslemeyi kabul edebilir.

Doğru parametre değerleri, takılı ATS modelinin kontrolör kılavuzunda tanımlıdır ve genel bir tablo değil, üniteyle birlikte verilen kontrol paneline uymalıdır.

## 4. Yürütücü ve kontrol beslemesi kontrolleri

Kontrolör doğru komutu veriyorsa, fiziksel değiştirme tarafı bakılacak sonraki yerdir.

- **Değiştirme yürütücüsü:** Kontaktör veya şalter motorunu ve bobinini yanık izi, açık sargı ya da mekanik takılma açısından inceleyin; içeri çekilemeyen bir bobin, komut verilse de jeneratör hattını kapatmaz.
- **Kontrol devresi beslemesi:** Pano kontrol devresinin sağlıklı bir beslemeye sahip olduğunu doğrulayın; kontrol transformatörü, sigorta, DC besleme ya da donanıma göre yedek batarya. Beslemesini kaybeden bir kontrol devresi, değiştirme cihazını son konumunda bırakabilir.
- **Kilitleme ve mekanizma:** Şebeke ve jeneratörün aynı anda kapanmasını engelleyen elektriksel ve mekanik kilitlemeyi, ayrıca bağlantı kolunu, kontaktörleri ve yardımcı anahtarları aşınma, kirlilik ya da engel açısından kontrol edin.
- **Yardımcı kontaktör geri beslemesi:** Kontrolör yardımcı kontaktörlerinden gelen konum geri beslemesinin gerçek kontaktör konumuyla uyuştuğunu doğrulayın; yanlış bildirilen konum, kontrolörün bir sonraki hareketi reddetmesine yol açabilir.

Ünite ancak yüke geldikten sonra yük düşürür veya açarsa, kapasite ve motor çalıştırma kontrolleri ayrı olarak [yük altında devreye düşme ve güç kaybı kılavuzu](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/)nda ele alınır. Güvenilir çalıştırmayı engelleyen zayıf marş bataryası [jeneratör bataryası neden sürekli boşalır kılavuzu](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/)nda işlenir.

## 5. Besleme geri geldikten sonra ünite şebekeye neden dönmeyebilir

Transfer arızası her iki yönde de çalışır. Şebeke geldikten sonra yükün şebekeye dönmesi ve jeneratörün soğuyup durması gerekir. Bunun olmamasına yaygın nedenler:

- **Şebeke algılama arızası:** Kontrolör, şebeke geriliminin kabul bandına döndüğünü hiçbir zaman algılamaz.
- **Geri dönüş gecikmesi yanlış ayarlı:** Şebeke, geri transfer öncesi ayarlı geri dönüş gecikmesi boyunca sabit kalmalıdır; çok uzun gecikme ünitesi yükte tutarken kısa gecikme iki kaynak arasında geçiş yaptırabilir.
- **Geri dönüş programı:** Kontrolörün geri dönüş mantığı, sağlanmayan bir koşul isteyebilir; sabit gerilim, sabit frekans ya da minimum soğuma süresi gibi.
- **Şebeke hattı değiştirme cihazı:** Şebeke tarafı kontaktörü veya şalteri, uzun yedek beklemeden sonra tekrar kapanmayabilir.

Bu kontroller, ilk transfer sırasını ters sırada tekrar eder.

## 6. Devreye alma ve fabrika tarafı doğrulama

Yangzhou fabrikamız, ihraç edilen her üniteyi sevkiyattan önce 2 MW dijital yük bankası üzerinde yük altında test eder; gerilim, frekans, yağ basıncı, soğutucu sıcaklığı ve koruma fonksiyonlarını tüm yük aralığında kontrol eder. ATS kilitleri, algılama eşikleri ve transfer gecikmeleri, fabrika testi sırasında anlaşılan kontrol şemasına göre ayarlanır. Sahada devreye alma mühendisi, koşullar elverdiğinde yük altında gerçek şebeke–jeneratör–şebeke transferini doğrulamalı ve kontrolörün sırayı ve herhangi alarmı doğru kaydettiğini teyit etmelidir.

Rutin aylık ziyaretlerde, [bakım listemiz](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/)ndaki motor kontrollerinin yanı sıra ATS panosuna da bakılmalıdır: panoyu temiz ve kuru tutun, kontrol beslemesi ve sigortaları kontrol edin, kontaktördeki olağan dışı tıkırtıyı dinleyin ve kontrolörün kesintiler arasında beklenen sağlıklı şebeke durumunu gösterdiğini teyit edin.

## Transfer anahtarı gözlemlerinizi bize iletin

Jeneratörünüz çalışıyor ama yük devri yapmıyorsa, ünite şebeke geldikten sonra şebekeye dönmüyorsa ya da kontrolör ATS veya şebeke arızası alarmı veriyorsa, bize saat sayacı okuması, kontrolör modeli ve gösterdiği mesaj, ATS terminallerinde ölçülen şebeke gerilimi ve değiştirme cihazının komutla hareket edip etmediğini gönderin. Mühendislik ekibimiz sorunun şebeke algılama devresinde, kontrolör ayarlarında, değiştirme yürütücüsünde mi yoksa kilitlemede mi olduğunu anlamaya yardımcı olabilir ve tesisatınız için doğru yapılandırma ile yedek parçaları teyit edebilir.

[Teklif Alın](/contact)
