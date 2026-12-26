---
title: "Dizel jeneratör: gerilim dalgalanıyor veya yük altında düşüyor — uygulanabilir bir teşhis sırası"
date: "2026-12-26"
excerpt: "Bir dizel jeneratördeki dengesiz gerilim neredeyse her zaman AVR regülatörüne yüklenir, oysa AVR yedi olası nedenden yalnızca biridir. Bu yazı sabit bir ölçüm sırası ortaya koyuyor: doğru iki ölçüm noktası, «frekans testi», motor kolu, ikaz kolu, yük kolu ve dalga şekli — ve bir makinenin gerçekten arızalı olup olmadığını belirleyen toleranslar."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Montaj atölyesinde şasi üzerinde motoru, alternatörü ve kumanda panosuyla açık tip dizel jeneratör grubu](/images/blog/generator-voltage-fluctuation.jpg)

Şikâyet her hafta aynı kelimelerle geliyor ama iki farklı arızayı anlatıyor. Bazen bir hareket: atölyedeki lambalar gün içinde yükselip alçalıyor, voltmetre ibresi bir türlü oturmuyor ve bir gerilim kaydedici 400 V nominalli bir grupta 388 ile 412 V arasında yavaş bir salınım gösteriyor. Bazen bir çöküş: gerilim tam 400 V'ta duruyor, bir kompresör ya da kaynak makinesi devreye girince bir iki saniye düşüp yeniden yükseliyor. İlk şikâyet bir regülasyon sorunu. İkincisi çoğunlukla bir yük ya da ikaz rezervi sorunu. Karıştırılmalarının nedeni ikisinin de «gerilim dengesiz» diye bildirilmesi ve ikisine de sık sık AVR değiştirilerek cevap verilmesi.

Müşterilerin beklediğinden daha az AVR değiştiriyoruz. Yangzhou fabrikamızda monte edilen grupların satış sonrası raporlarında dengesiz gerilim çoğunlukla gevşek bir ölçüm klemensi, aşınmış bir kömür fırça, hava alan bir yakıt hattı, aşırı yüklenmiş bir faz ya da mesafeye göre baştan beri ince kalmış bir kabloda sonlanıyor. Gerçek neden aralıklı bir klemens olduğunda AVR değişimi belirtiyi birkaç gün gizliyor; bu yüzden aynı şikâyet bir sonraki yağmur sezonundan sonra geri geliyor.

Aşağıdakiler sahada kullandığımız sıradır; en çok nedeni en az işle eleyen dizi budur. Üç fazlı 400/230 V, 50 Hz bir grubu varsayar, ancak mantık 380 V, 415 V ve 60 Hz makineler için de geçerlidir.

## Sağlıklı bir grup gerçekte nasıl davranır

Bir şeye arıza demeden önce, sağlıklı bir grubun ürettiği sayılarda anlaşmak gerekir. Çalışan bir elektronik hız regülatörü ve çalışan bir AVR ile:

- **Kararlı rejim, sabit yük:** hat gerilimi nominalin yaklaşık ±%1–2'si içinde ve çoğu besleme sözleşmesinin kabul ettiği ±%5'in rahatça içinde.
- **Frekans:** nominalin ±%0,5'i içinde, yani 50 Hz bir grupta 49,75–50,25 Hz. Mekanik regülatör kademeli bir yük değişiminde biraz daha fazlasına izin verebilir ama birkaç saniyede oturmalıdır.
- **Bir motorun doğrudan yoldan kalkışında geçici çöküş:** nominal gerilimin yaklaşık %10–25'i kadar bir düşüş, bir iki saniyede geri kazanılır. Bu aralıktaki bir düşüş normal fiziktir, kusur değildir.
- **Fazlar arası denge:** benzer faz akımlarında faz gerilimleri birbirinin yaklaşık %1–2'si içinde.

Saha bu eşikleri söyleyemiyorsa, grubun arızalı olup olmadığı tartışması hiç bitmez. Bilinen bir yük altında bu dört okumayı içeren bir devreye alma kaydı, sonraki herhangi bir görüşten daha değerlidir.

## Adım 1 — Bir noktada değil, iki noktada ölçün

En çok heba edilen öğleden sonra, hiçbir zaman sorun olmamış bir jeneratörü test etmekle geçer. Gerilimi jeneratör klemenslerinde, sonra yükte ölçün — aynı anda ve aynı yük altında.

Klemens gerilimi sabitken yük tarafındaki gerilim düşüyorsa jeneratör doğru regülasyon yapıyor ve arıza iletimde: uzunluğa göre kablo kesiti, yetersiz kablo pabucu, bimetalik ara parçasız bakır bara üzerine alüminyum iletken, ya da yüksek akımda yüzde iki üçlük düşüşün görünür bir titremeye dönüştüğü uzun bir hat. Besleme hattındaki gerilim düşümü tam yükte yaklaşık %3'ün, uzun hatlarda bile %5'in altında kalmalıdır. Düşümü tahmin etmeyin, ölçün; boşta değil gerçek yük altında ölçün.

İki okuma birlikte hareket ediyorsa jeneratör ya da ikazı devrede ve sonraki adımlar geçerlidir.

## Adım 2 — Frekans arızayı ikiye böler

Gerilimi ve frekansı aynı anda gösteren bir ölçü aleti bir sonraki soruyu hızla kapatır; bu soru, bir mekanikçinin mi yoksa bir elektrikçinin mi çağrılacağını belirler.

| Ölçü aletinin gösterdiği | Arızanın neredeyse her zaman bulunduğu yer |
|---|---|
| Gerilim ve frekans birlikte hareket ediyor | Motor devri: yakıt beslemesi, regülatör, aktüatör |
| Frekans sabit, gerilim hareketli | İkaz: AVR, fırçalar, ikaz makinesi, ölçüm kabloları |
| Gerilim yalnızca yükün devreye girdiği anda düşüyor | Kalkış akımı, kablo, alternatör rezervi |
| Bir faz düşük, diğer ikisi sabit | Yük dağılımı, sargı ya da faz bağlantısı |
| Boşta gerilim yüksek, yük altında doğru | Ölçüm ya da statizm ayarı, bazen ölmekte olan bir AVR |

Gerilim ve frekans motor devrine bağlıdır; ikisi birden salınırsa alternatör bir hız sorununu sadakatle bildiriyor demektir. Frekans taş gibi dururken voltmetre kayıyorsa motor devrini tutuyor ve alternatöre ne yapacağı söylenmiyor.

## Adım 3 — Motor kolu: avara, hava ve yakıt

Hafif yükte avara yapan ve yük altında oturan bir grup genellikle yakıt sistemine hava çekiyordur. Emme tarafını gözden geçirin: yakıt hatları, ön filtre gövdeleri, el besleme pompası keçeleri ve bir kez fazla tekrar kullanılmış filtre başlığı contası. Kısmen tıkanmış bir filtre düşük debide aynı, yüksek debide daha kötü davranır; iki rejimi de kontrol edin.

Yakıtın ötesinde regülatöre bakın. Kirli hız sensörü, gevşek aktüatör irtibatı ya da çok yüksek kazanç ayarı olan bir elektronik regülatör hafif yükte avara yapar ve yük arttıkça yumuşar. Mekanik regülatörlerde irtibat boşluğunu ve regülatör gövdesindeki yağ seviyesini kontrol edin. Paralel çalışan gruplarda diğer makinelerle hiç eşleştirilmemiş bir statizm, gruplar arasında yavaş bir gerilim ve frekans alışverişi olarak görünür; yük paylaşımına bakılana kadar tam olarak bir AVR sorunu gibi.

## Adım 4 — İkaz kolu, olasılık sırasına göre

Frekans sabit ve gerilim sabit değilse neden ikaz zincirindedir: ölçüm kabloları, AVR, fırça düzeni, ikaz makinesi, döner doğrultucu ve son olarak sargılar.

**Ölçüm kabloları** en çok arıza bulduğumuz yerdir. AVR, alternatör çıkışını çoğu kez klemens kutusu içinde uzanan iki kablo üzerinden ölçer ve kötü sıkılmış bir kablo ucu ya da iki yıldır ısınan bir vida, müşterinin «AVR gitti» dediği belirtiyi tam olarak üretir: saatlerce sabit, sonra bir sıçrama, sonra yine sabit. Ölçüm kablolarını iki uçta da kontrol edin, grubun bağlandığı gerilime uygun klemenslerde olduklarından emin olun ve ölçüm devresinin kendi üzerindeki gerilim düşümünü kontrol edin.

**AVR** sıradadır. Kararlılık ve statizm trimerleri gerçekten bozulur ve kaymış bir trimer yük değişiminden sonra gerilimin oturmasını geciktirir. Bilinen sağlam bir üniteyle değiştirmek meşru bir testtir, ama ancak ölçüm kabloları ve fırça düzeni kontrol edildikten sonra; yoksa yeni ünite aynı arızayı devralır.

**Fırça düzeni**, fırçalı alternatörlerde regülasyon arızası gibi davranan bir sarf malzemesidir. Özgün uzunluğunun yarısına kadar aşınmış fırçalar, gerginliğini yitirmiş bir yay, film tabakası düzensiz bir kollektör bileziği ya da tüm yüzeyine oturmayan bir fırça, bir yükte doğru, başka bir yükte yanlış gerilim verir. Bileziklere grup dururken, fırça yüzlerine de kırık ya da tek bir noktada ayna parlaklığı arayarak bakın.

**İkaz makinesi ve döner doğrultucu** sonra gelir. Döner doğrultucuda ölmekte olan bir diyot tipik olarak yük arttıkça düşen ve giderek dengesizleşen bir gerilim olarak görünür; regülatör değiştirerek değil diyotları test ederek bulunur.

**Sargılar** en sonda, çünkü en az olası ve mahkûm etmesi en pahalı olanlardır. Grup dururken yapılan yalıtım direnci testi, devreye alma kaydıyla karşılaştırıldığında makineye nem girip girmediğini söyler. Uzun bir duruştan sonra nem almış sargı kötü regülasyon yapar ve artık mıknatısiyetini tamamen yitirebilir.

## Adım 5 — Uzun duruştan sonra hiç gerilim yok

Bu, aynı adı taşıyan farklı bir arızadır. Aylarca duran fırçasız bir alternatör artık mıknatısiyetini yitirebilir ve motor çalıştığında AVR ne yaparsa yapsın hiçbir şey üretmez. Grubun nominal devirde olduğunu, çıkış şalterinin kapalı olduğunu ve AVR'nin beslenmesi olduğunu doğrulayın; sonra alternatör üreticisinin prosedürüne göre alanı mıknatıslayın. Mıknatıslama alanı geri getirir, ama her sezon tekrarlanması gerekiyorsa asıl iş bir kurutma prosedürü ve makinenin yalıtım kontrolüdür, bir mıknatıslama daha değil.

## Adım 6 — Yalnızca yük geldiğinde düşen gerilim

Boşta gerilimi kusursuz tutan, yük altında çöken ve yük kalkınca geri yükselen bir grup rezervden söz ediyordur, regülasyondan değil.

Yükle başlayın. Doğrudan yoldan kalkan bir motor, saniyenin bir bölüğü boyunca nominal akımının beş ila yedi katını çeker ve yalnızca çalışma yüküne göre seçilmiş bir grup bu kalkış akımını derin bir çöküş olarak gösterir. Yumuşak kalkış, yıldız-üçgen kalkış ve frekans invertörleri kalkış akımını, dolayısıyla çöküşü azaltır ve genellikle daha büyük bir alternatörden ucuzdur.

Sonra besleme hattını kontrol edin; çalışma akımında sınırda olan bir kablo bir kalkış sırasında sınırlarının çok dışına çıkabilir. Sonra makineye bakın: gövdesi motorun kW'ına sıkıca uydurulmuş bir alternatör kararlı yük altında gerilimi tutar ve motor kalkışlarında zorlanır, çünkü kısa devre dayanımı ve geçici altı reaktansı çalışma rejimine göre boyutlandırılmıştır. Motorun kesinlikle gerektirdiğinden daha büyük alternatör gövdesiyle yapılan bir grup, aynı motorla daha yumuşak kalkış verir; bazı alıcıların alternatör gövdesini motor gücünden ayrı olarak belirtmesinin nedeni budur.

Son olarak yükü nominalle karşılaştırın. Ana nominalin üzerinde yüklenen 400 V'luk bir grup çöker, çünkü satıldığından fazlasını üretmesi isteniyordur. Akımı üç fazda pens ampermetreyle ölçün, kW'ları toplayın ve siparişteki sayıyla değil etiket plakasıyla karşılaştırın.

## Adım 7 — Dalga şekli, harmonikler ve nötr

Modern yükler gerilimi bozar, grup arızalı olmasa da. Frekans invertörleri, UPS doğrultucuları, LED sürücüleri ve kaynak invertörleri akımı kısa darbelerle çeker ve oluşan tepe düzleşmesi sıradan bir ölçü aletinde hiçbir zaman tepesine ulaşmayan bir gerilim olarak görünür. Gerçek etkin değer ölçen bir aletle çalışın ve dalga görünür biçimde bozuksa okumayı makinenin değil yükün belirtisi sayın.

Üç fazlı dört telli bir sistemde tek fazlı elektronik yükler nötr akımını yüzeysel bir kontrolün beklediğinin üzerine çıkarabilir. Sıcak bir nötr, rengi değişmiş bir klemens ya da yalnızca büro cihazları çalışırken fazlar arasında farklılaşan bir gerilim, üretimi değil dağıtımı işaret eder. Alternatöre dokunmadan önce tek fazlı yükü fazlar arasında yeniden dengeleyin.

## Tartışmayı bitiren bir kayıt föyü

Bu kolların her biri aynı anda alınmış verilerle daha kolay kapanır. Müşterilerden doldurmasını istediğimiz föyün sekiz satırı var: tarih ve çalışma saatleri; kW cinsinden yük ve faz başına akım; klemenslerde faz başına gerilim; yük ucundaki gerilim; frekans; okumanın boşta, kısmi yükte mi yoksa tam yükte mi alındığı; ortam sıcaklığı; ve varsa son onarımlar. Biri bir değişiklikten önce, biri sonra olmak üzere iki okuma seti, iki haftalık bir tartışmayı tek ziyarete çevirir.

## Onarım, ayar ya da farklı bir spesifikasyon

Teşhis üç cevaptan biriyle biter. Bir arızadır ve bir klemens, bir fırça, bir filtre ya da bir diyot değişir. Bir ayardır ve AVR kararlılığı, regülatör kazancı ya da statizm bir yük bankı karşısında düzeltilir. Ya da işe uymayan bir spesifikasyondur ve dürüst cevap, sahanın daha büyük bir alternatör gövdesine, daha kısa bir besleme hattına ya da daha yumuşak bir kalkışa ihtiyacı olduğudur; bir regülatör daha değil.

Bir müşteriye dördüncü bir AVR satmaktansa üçüncü cevabı vermeyi yeğleriz. Yangzhou fabrikamızda monte edilen gruplar, bilinen bir yük altında alınmış gerilim, frekans ve yük kaydıyla devreye alınır ve sonraki her şikâyet bu kayda göre ölçülür. Grubunuzda bir gerilim sorunu varsa, ortaya çıktığı yükü, iki okumayı — klemensler ve yük ucu — ve aynı andaki frekansı bize gönderin; çoğu kez biri sahaya gitmeden önce hangi kolda çalışılması gerektiğini söyleyebiliriz. [Get a Quote](/contact)
