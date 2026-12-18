---
title: "Dizel Jeneratörün Hızı veya Frekansı Neden Salınır (Avlanma): Yakıt Beslemesi, Regülatör ve Aktüatör Kontrolleri"
date: "2026-12-18"
excerpt: "Frekans ibresi yukarı aşağı gidip motor dalgalanıyor veya avlanıyorsa sorun genelde alternatörde değil motor hız kontrol tarafındadır. Bu kılavuz yakıt beslemesi arızalarını regülatör ve aktüatör arızalarından ayırır, kontrolleri saha sırasına göre sıralar ve dengesiz hızın bağlı yüke nasıl etki ettiğini açıklar."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Fabrika bahçesinde açık şasi Cummins dizel jeneratör seti: motor, radyatör, alternatör ve kontrol paneli görünüyor](/images/blog/generator-speed-frequency-hunting.jpg)

Sağlıklı bir yedek jeneratörde frekans 50 Hz'de (dört kutuplu set için 1500 rpm) sabit kalır, gerilim ve akım ibreleri sakin hareket eder. Frekans yukarı aşağı salındığında, motor nabız gibi atıp set avlanmaya veya döngüye girdiğinde farklı bir tablo ortaya çıkar: ibre ileri geri gider, egzoz rengi nabızla değişir, kontaktör veya röleler salınım altında titreyebilir. Bu kılavuz, Yangzhou fabrikamızda kayıtlı satış sonrası sorularını ve yük bankası uygulamasını izler. Motorun hız kontrol tarafına odaklanır ve yakıt beslemesi arızalarını regülatör ile aktüatör arızalarından ayırır; tüm seti tek bilinmeyen gibi ele almaz.

## 1. Dengesiz hız veya frekans nasıl görünür

Hız instabilitesi önce kontrolcünün frekans göstergesinde, ardından bağlı yükte belirir.

- **Frekans salınımı:** frekans ibresi 50 Hz'yi tutmak yerine sürekli hedef değerin üstünde ve altında kalır. Buna karşılık motor hızı 1500 rpm civarında salınır. 60 Hz'lik sette referans hız 1800 rpm'dir.
- **Avlanma ve duman:** motor nabız atar, egzoz rengi her darbede değişir ve set sabit rölanti veya yük hızına oturmaz.
- **Yük tarafı belirtileri:** lambalar titrer, motorlar ve kontaktörler salınıma tepki verir, motorun hız kontrolü eksikken gerilim ve frekans birlikte hareket eder.

İki tarafı erken ayırmak yardımcı olur. Yük altında çöken veya sallanan gerilim alternatörü veya AVR'yi işaret eder; bunlar [çalışıyor ama güç aktarmıyor kılavuzunda](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/) ele alınır. Gerilim kabaca varken frekansın salınması, burada ele alınan motor hız kontrol tarafını işaret eder. Motor hiç dönmüyorsa ayrı çalıştırma arıza kontrolü [çalışmıyor kılavuzundadır](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. İlk kontrol: yakıt beslemesi

Düzensiz yakıt beslemesi avlanmanın sık başlangıç noktasıdır; çünkü motor yalnızca yakıt silindirlere düzenli hızda ulaştığında sabit hız tutabilir.

- **Tıkalı yakıt filtresi veya su ayırıcı:** kısıtlı filtre motoru aralıklı olarak yakıtsız bırakır, su biriken ayırıcı ise yakıtın düzensiz gelmesini sağlar. Ayırıcı her gün boşaltılıyorsa veya yakıtta su görünüyorsa belirtiler ve temizleme adımları [dizel yakıtta su kılavuzunda](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/) ele alınır.
- **Kötü yakıt kalitesi:** spesifikasyon dışı yakıt, kirlilik veya derece karışımı düzensiz yanma ve dengesiz hız yaratır.
- **Yakıt hattında hava veya su:** hava kabarcığı veya sıkışmış nem beslemeyi aralıklı kılar, böylece hız her nabızda gevşer ve sıkılır.

Bu sırada kontroller: yakıt filtresini değiştirin, su ayırıcıyı boşaltıp inceleyin, hattaki havayı alın ve gevşek konektör veya contayı izleyin, kullanılan yakıtın motor spesifikasyonuna uygun olduğunu doğrulayın.

## 3. Regülatör ve hız kontrol sistemi kontrolleri

Yakıt tarafı elendikten sonra, incelenecek yer hız kontrol sistemidir.

- **Mekanik regülatör bağlantısı:** mekanik kontrolde gevşek gaz kolu, aşınmış bağlantı veya fazla boşluk, regülatörün motor yükünü yeterince hızlı izleyememesi demektir.
- **Elektronik regülatör ayarları:** yanlış ayarlanmış, kalibrasyondan çıkmış veya kontrolü kaybeden elektronik hız kontrolcüsü, yükselip alçalan hız sinyali üretebilir.
- **Aktüatör ve bağlantı kolu:** gaz aktüatörü yapışabilir, kolu bükülmüş veya aşınmış olabilir, böylece yakıt rafı boyunca düzgün hareket etmez.

Gaz kolu ve bağlantıyı sıkılık ve boşluk açısından inceleyin, elektronik regülatör parametrelerini setle verilen kontrol şemasıyla karşılaştırın ve aktüatörün hareketinde takılma veya basamak olup olmadığını kontrol edin.

## 4. Yükün hız üzerindeki etkisi

Yük de regülatörün nasıl çalışması gerektiğini etkiler.

- **Hızlı yük dalgalanmaları:** büyük motor kalkışları ve tekrar eden yük darbeleri hızı düşürüp geri yükseltir, regülatörü tekrar tekrar düzeltmeye zorlar. Set ancak yük geldikten sonra devre kesiyor veya güç kaybediyorsa kapasite ve motor kalkış kontrolleri [trips ve güç kaybı kılavuzunda](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/) ele alınır.
- **Uzun süre düşük yükte çalışma:** uzun hafif yükten kaynaklanan karbon birikimi ve ıslak birikim yanmayı dengesizleştirebilir; bu da pürüzlü çalışma ve düzensiz hız olarak belirir. Nedenler ve yük bankası uygulaması [düşük yük ve ıslak birikim kılavuzunda](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/) ele alınır.

## 5. Önerilen saha kontrol sırası

En sık ve kolay erişilenden motor kontrolüne doğru:

1. **Gözlemi kaydedin:** frekans ve hız salınım aralığını, arızanın yük altında mı rölantide mi göründüğünü, kontrolcüde görüntülenen alarm kodunu not edin.
2. **Yakıt beslemesi:** filtreyi değiştirin, ayırıcıyı boşaltın, hattı hava alın ve yakıt kalitesini kontrol edin.
3. **Mekanik bağlantı:** gaz kolu ve regülatör bağlantısını aşınma ve boşluk için sıkıp kontrol edin.
4. **Regülatör ve aktüatör:** elektronik regülatör parametrelerini doğrulayın ve aktüatörü takılma, bükülmüş kol veya dengesiz hareket için inceleyin.
5. **Yük ve çalışma rejimi:** yük profiline ve setin uzun süredir çok hafif çalışıp çalışmadığına bakın.

## 6. Fabrika tarafı doğrulama

Yangzhou fabrikamız, ihraç edilen her seti 2 MW dijital yük bankasında yük altında test eder; sevk öncesi gerilim, frekans, yağ basıncı, soğutucu sıcaklığı ve koruma fonksiyonlarını tüm yük aralığında kontrol eder. Regülatör parametreleri fabrika testinde mutabık kalınan kontrol şemasına göre ayarlanır. Sahada devreye alma mühendisi, koşullar el verdiğinde sabit rejim frekansını ve yük adımı sonrası toparlanmayı doğrulamalı; seti yalnızca rölanti hızına göre yargılamamalı. Aylık ziyaretler için rutin motor kontrolleri [bakım listemizde](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) yer alır.

## Hız ve frekans gözlemlerinizi bize gönderin

Jeneratörünüzün frekansı yukarı aşağı salınıyorsa, motor nabız atıyor veya avlanıyorsa ya da kontrolcü hız veya frekans alarmı veriyorsa; sayaç saati, kontrolcü modeli ve görüntülenen mesaj, frekans ve hız salınım aralığı, yakıt filtresi ile ayırıcının durumu ve arızanın yalnızca yük altında mı göründüğünü bize gönderin. Mühendis ekibimiz sorunun yakıt beslemesi, regülatör veya aktüatörde olup olmadığını anlamanıza yardımcı olabilir ve kurulumunuz için doğru ayarları ve yedek parçaları doğrulayabilir.

[Teklif Alın](/contact)
