---
title: "Dizel jeneratör çalışıyor ama yükü devreye almıyor: ATS, şalter ve AVR kontrolleri"
date: "2026-11-28"
excerpt: "Motor çalışıyor ama bina enerjisiz kalıyorsa neden genellikle çıkış şalterinde, ATS transfer mantığında, uyarım/AVR sisteminde ya da yük kablolarındadır. Bu kılavuzda önce nerede ölçüm yapılacağı ve teknisyene neyin bildirileceği anlatılır."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Elektrik incelemesine hazır açık tip dizel jeneratör](/images/blog/blog-cummins-200kw-standard.jpg)

Çalışıyor ama yükü almıyor durumundaki bir jeneratör, hiç çalışmayan bir jeneratörden farklı bir arızadır. Motor dönüp ateş alma ve çalışma kabiliyetini kanıtlamış olsa da, ATS devreyi değiştirmesi gerekirken aydınlatma, motorlar veya süreç ekipmanları şebekede kalır ya da enerjisiz kalır. Bu aşamada yalnızca akü veya yakıt kontrolü sorunu çözmez.

Bu kılavuz servis ekibimizin sahada kullandığı sırayı izler: önce alternatörün gerilim üretip üretmediği, sonra çıkış şalteri ve koruma, ardından otomatik transfer panosu ve son olarak yük kabloları ile yük dengesi kontrol edilir. Elektrik ölçümleri uygun kilitleme/etiketleme, doğru ölçü uçları ve sahanın tek hat şemasıyla kalifiye bir elektrikçi tarafından yapılmalıdır.

## 1. “Motor çalışıyor” ile “enerji yüke ulaşıyor” arasını ayırın

Yedek güç sistemi dört aşamada bağımsız olarak arızalanabilir:

1. Kontrolör şebeke kaybı sinyalini alır ve motoru çalıştırır.
2. Motor nominal hıza ulaşınca alternatör gerilim oluşturur.
3. Çıkış şalteri kapanır ve koruma sistemi yükün beslenmesine izin verir.
4. ATS, bina barasını şebekeden jeneratöre aktarır.

Motor çalışıyor ama bina barası değişmiyorsa arıza çalıştırmadan sonraki herhangi bir aşamada olabilir. Alternatör terminallerinde, jeneratör tarafı şalterde, ATS girişinde ve yük terminallerinde gerilim ölçmeden jeneratörü arızalı saymayın.

Kontrolörün ne gösterdiğini not edin: alarm, transfer gecikmesi, açık şalter, düşük gerilim, aşırı akım veya faz eksikliği. Bu mesajlar kapı açmadan arama alanını daraltır.

## 2. Alternatör çıkışını kontrol edin: gerilim, frekans ve hız

ATS’yi kontrol etmeden önce jeneratörün elektrik üretip üretmediğini doğrulayın.

50 Hz’lik bir set için nominal hız genellikle 1500 rpm, 60 Hz’lik bir set için 1800 rpm’dir. Frekansı kontrolörde veya alternatör terminallerinde ölçün. Frekans düşük veya kararsırsa motor yakıt kısıtı, regülatör sorunu, yakıt hattında hava veya aşırı yük nedeniyle nominal hıza ulaşamıyor olabilir. Frekans stabil ama gerilim yoksa veya dalgalanıyorsa sorun daha çok uyarım sistemi, AVR, fırçalar, uyarım sargısı veya artık mıknatıslanma kaynaklı olabilir.

Uzun süre beklemede kalan fırçasız alternatörde artık mıknatıslanma kaybolabilir. Motor normal çalışır ama alternatör uyarım için gereken başlangıç gerilimini oluşturamaz. Bu durum hız ve yakıt normalken çıkış gerilimi sıfıra yakın kaldığında teşhis edilir.

| Kontrol noktası | Ölçülecek değer | Enerji gelmeme nedeni |
|---|---|---|
| Kontrolör ekranı | Frekans, gerilim, alarm kodu | Hız normal, gerilim sıfır: uyarım veya AVR |
| Alternatör terminalleri | Faz-faz ve faz-nötr gerilimi | Burada gerilim yoksa arıza şalterden öncedir |
| Motor hızı | 50 Hz’de 1500 rpm veya 60 Hz’de 1800 rpm | Düşük veya kararsız hız yakıt/regülatöre işaret eder |
| Akü ve kontrol beslemesi | 12 V veya 24 V kontrol gerilimi | Zayıf kontrol beslemesi şalter kapanmasını veya ATS transferini engelleyebilir |

## 3. Çıkış şalterini ve koruma kilidini inceleyin

Alternatör doğru gerilimi üretiyor ama yük hala enerjisizse sonraki nokta jeneratör tarafındaki şalterdir.

Şalterin açık konuma trip atıp atmadığını kontrol edin. Aşırı akım, kısa devre, toprak arızası veya koruma kilidi motoru çalışır halde bırakabilir ama şalterin barayı beslemesini engelleyebilir. Sıfırlamadan önce trip işaretini kaydedin. Nedeni bulmadan şalteri kaldırmak, kesinti sırasında tripi tekrarlayabilir.

Ayrıca şunları kontrol edin:

- Gevşek, yanmış veya renk değiştirmiş şalter terminalleri.
- Şalter kapanış devresi beslemesi.
- Düşük gerilim, aşırı akım ve toprak arızası koruma ayarları.
- Aşırı gerilim düşüşü için çıkış kablosu kesiti ve uç bağlantıları.
- Yük geri geldiğinde üç fazın dengesi.

Motor çalıştırması yüksek kalkış akımı yaratır. Şalter yalnızca motorlar kalkarken trip atıyorsa kalkış yöntemini, kablo kesitini, kontrolör ayarını ve jeneratör kapasitesinin motor kalkış kVA’sını karşılayıp karşılamadığını gözden geçirin.

## 4. ATS transfer mantığını ve şebeke algılamayı test edin

ATS şebekeyi ne zaman ayıracağına, jeneratör kontaktörünü ne zaman kapatacağına ve şebeke stabilize olduktan sonra barayı ne zaman geri alacağına karar verir. Jeneratör kusursuz çalışırken ATS, algılama, kontrol beslemesi veya kontaktör sorunu yüzünden transfer yapmayabilir.

Şu sırayla kontrol edin:

1. **Otomatik mod:** Kontrolör ve ATS’nin manuel veya test modunda değil, otomatik modda olduğunu doğrulayın.
2. **Şebeke algılama:** Şebeke ölçüm devresinin gerçek bir besleme kaybını algıladığını kontrol edin. Bozuk ölçü kablosu, eksik faz veya hatalı trafo sinyali ATS’nin şebeke hala sağlıklı olduğunu düşünmesine neden olabilir.
3. **Kontrol beslemesi:** ATS yardımcı devresi stabil beslenmeye ihtiyaç duyar. Zayıf akü, gevşek sigorta veya ölü kontrol beslemesi kontaktörün kapanmasını engelleyebilir.
4. **Kontaktör veya şalter bobini:** Transfer kontaktörünün enerji alıp almadığını dinleyin. Bobin çekmiyorsa değişmesi gerekebilir; çekiyor ama bara değişmiyorsa kontaklar, interlock veya mekanik bağlantıyı araştırın.
5. **Transfer ve geri dönüş gecikmesi:** Bazı kontrolörler transfer veya geri dönüşten önce motor ısınmasını, şebeke stabilitesini ve sabit gecikmeyi bekler. Ayarların saha tasarımıyla uyumlu olduğunu doğrulayın.
6. **Mekanik interlock:** Şebeke ve jeneratör kontaktörleri aynı anda kapanmamalı. Hasarlı veya yanlış ayarlanmış bir interlock, güvenlik nedeniyle jeneratör transferini kilitleyebilir.

Şebeke geri geldi ama jeneratör durmuyorsa ATS algılama devresini ve kontrolör geri dönüş gecikme parametresini ayrı ayrı inceleyin.

## 5. ATS sonrası yük tarafını takip edin

ATS transfer gösteriyor ama ekipman çalışmıyorsa yük barasına doğru ilerleyin.

Yük tarafı şalterinin kapalı olup olmadığını, terminallerin sıkı olup olmadığını ve herhangi bir fazın kaybolup kaybolmadığını kontrol edin. Şiddetli üç faz dengesizliği, gevşek nötr bağlantısı veya toprak kaçak tripi bazı cihazları enerjili bırakıp diğerlerini durdurabilir. Tek fazlı prizler için faz ve nötrü, üç fazlı motorlar için faz sırasını ve motor koruma ayarlarını doğrulayın.

ATS çıkışında gerilim var ama dağıtım panosunda yoksa açık nokta genellikle kablo, terminal bloğu, şalter veya bu noktalar arasındaki bağlantıdadır. Kablonun iyi olduğunu varsaymak yerine her erişilebilir adımda gerilimi ölçün.

## 6. Gerilim arızalarını motor arızalarından ayırın

Belirti deseni sistemin hangi tarafında olduğunun belirlenmesine yardım eder:

- **Frekans ve gerilim birlikte dalgalanıyor:** Yakıt, filtre, hava kısıtı, regülatör, aktüatör ve yük değişimlerini kontrol edin.
- **Frekans stabil, gerilim dalgalanıyor veya yük altında düşüyor:** AVR, uyarım sargısı, fırçalı alternatörlerde fırçalar, gevşek uyarım bağlantıları ve faz dengesini kontrol edin.
- **Alternatörde gerilim normal, ATS’de yok:** Şalter, koruma kilidi, kontrol kabloları ve ATS kontaklarına odaklanın.
- **ATS transfer oldu ama yük panosu enerjisiz:** Sonraki şalterleri, terminalleri, faz sürekliliğini ve nötr/toprak korumasını kontrol edin.

## 7. Teknisyen çağırmadan önce hazırlayın

Net bir teşhis paketi onarım süresini kısaltır. Şunları toplayın:

- Kontrolör alarm kodu ve alarm geçmişi.
- Alternatör terminalleri, ATS girişi/çıkışı ve etkilenen panodaki gerilim.
- Frekans, motor hızı ve çalışma saatleri.
- Akü veya kontrol besleme gerilimi.
- Tek hat şeması, ATS modeli ve şalter ayarları.
- Kontrolör ekranı, ATS panosu ve kablo uçlarının fotoğrafları.
- Arızanın ilk kalkışta mı, uzun beklemeden sonra mı yoksa yalnızca motorlar kalkarken mi ortaya çıktığı.

Yangzhou fabrikamız sevk öncesi her ihracat setini 2 MW dijital yük bankası üzerinde yük altında test eder; gerilim, frekans, yağ basıncı, soğutucu sıcaklığı ve koruma fonksiyonları tüm yük aralığında kontrol edilir. Standart fabrika garantisi, önce dolana kadar bir yıl veya 1000 çalışma saatini kapsar; motor, alternatör ve kontrolör koşulları satış sözleşmesi ve garanti belgesine göre belirlenir. Sahanada kablolama, ATS ayarları, kablo kesitleri ve yük dengesi proje tasarımıyla uyumlu olmalıdır.

## İlgili kontroller ve sonraki adım

Jeneratörünüz hiç çalışmıyorsa [dizel jeneratör arıza kılavuzu](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/) içindeki yaygın nedenleri inceleyin. Rutin önleme için [aylık jeneratör bakım listesini](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) takip edin. Proje mahallinin kendi kapanını, havalandırmasını ve ATS panosunu sağladığı yerlerde [Cummins 200–290 kW açık tip dizel jeneratör](/products/cummins-200-290kw-open-diesel-generator/) gibi açık setler sıkça kullanılır.

Yük listenizi, tek hat şemanızı, kontrolör alarm kodunuzu ve ölçtüğünüz gerilim değerlerini gönderin. Mühendis ekibimiz saha servisi planlanmadan önce sorunun alternatör uyarım arızası, ATS transfer sorunu, koruma tripi mi yoksa yük tarafı kablo arızası mı olduğunu belirlemeye yardım edebilir.
