---
title: "Dizel jeneratör öncesinden fazla yakıt yakıyor: saatlik litrelerden geriye doğru hesap"
date: "2026-12-28"
excerpt: "Yakıt faturasının yüzde 15–20 artması seyrek olarak motorun yorulduğu anlamına gelir. Bu yazı, grubun gerçek yükünde yakması gereken saatlik litrelerden başlıyor; ardından yük payı, yüksüz çalışma, emme kısıtı, turbo kaçakları, enjektör dönüş debisi, soğutma sıcaklığı, yakıt yoğunluğu ve kaçakları, normal bir değişimi gerçek bir arızadan ayıran ölçümlerle ele alıyor."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Ön yüzünde kontrol paneli bulunan, boyalı atölye zemininde duran ses yalıtımlı dizel jeneratör grubu](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

Şikâyet hemen her sahada aynı biçimde geliyor: depo geçen yıla göre daha sık dolduruluyor, yakıt defterinde yüzde 15, 20, bazen 30'luk bir sıçrama var, geri kalan her şeyde grup eskisi gibi çalışıyor ve yükü taşıyor. Buradan sonra konuşma iki yoldan birine giriyor: ya motor «yorgun» ilan edilip büyük revizyon fiyatlandırılıyor, ya da biri «daha iyi çalışsın diye» pompayı açıyor — tüketimi kesin olarak kötüleştiren tek ayar.

Yangzhou'daki fabrikamızda üretilen gruplarda her iki uçla da karşılaşıyoruz ve yüksek tüketim şikâyetlerinin çoğu çok daha ucuz bir nedende bitiyor: gerçekten büyümüş bir yük, sessizce yüksüz saat biriktirmiş bir çalışma saati sayacı, tıkanmış hava filtresi, yarılmış turbo hortumu, normal dönüşünün üç katını veren bir enjektör ya da son antifriz değişiminden beri açık kalmış bir termostat. Yakıt tüketimi, bir jeneratörün anahtar değmeden önce aritmetikle kapatılabilen ender belirtilerinden biridir.

## Grubun vermesi gereken sayıyla başlayın

Her dizelin, genellikle nominal yükte kilovat-saat başına gram olarak verilen bir özgül yakıt tüketimi vardır. 50–1000 kW sınıfı endüstriyel jeneratör motorlarında gerçekçi bant tam yükte yaklaşık 200–215 g/kWh olup çeyrek yükte 230–260 g/kWh'ye çıkar; çünkü sabit kayıplar — soğutma fanı, yağ ve su pompaları, uyarma — yükle birlikte küçülmez.

Bunu çoğu pazarda kış dizeli için tipik olan yaklaşık 0,84 kg/L yoğunlukla litreye çevirin:

| Yük (nominal kW'ın %'si) | Özgül tüketim (g/kWh) | Saatlik litre, 200 kW grup | Saatlik litre, 500 kW grup |
|---|---|---|---|
| %100 | ~205 | ~49 | ~122 |
| %75 | ~210 | ~38 | ~94 |
| %50 | ~220 | ~26 | ~66 |
| %25 | ~245 | ~15 | ~37 |
| Yüksüz | — | ~6–9 | ~12–18 |

Bu tablodaki iki satır «ani» artışların çoğunu açıklar. Birincisi, eskiden %80 yükte çalışan ve şimdi %40'ta çalışan grup, saatlik litreler düşse bile kilovat-saat başına belirgin biçimde daha fazla yakar; birçok saha, yükün değiştiği yıllar arasında saatlik litreleri karşılaştırıp motorun «içmeye başladığı» sonucuna varır. İkincisi, yüksüz çalışma bedava değildir: 500 kW'lık bir grup bir saat rölantide kalsa bile 12–18 litre yakar ve her hafta yüksüz denen bir yedek grup, faydalı iş yapmadan yılda yüzlerce litre ekler.

Sayaç geçen ay 42.000 kWh üretildiğini, deponun 9.800 litre aldığını gösteriyorsa bu, nominalin çok altında ortalama yükte 233 g/kWh demektir — hafif yüklü bir grup için tamamen normal. Aynı grup ortalama %70 yükte 260 g/kWh gösteriyorsa bir sorun var ve bu yazının geri kalanı sizin için geçerli.

## Yakıtı ölçün, göstergeyi değil

Çoğu kaide tankının seviye göstergesi sığ bir tankta bir şamandıradır, ölçü aleti değildir. İki yöntem güvenilir sayı verir:

- **Çizgi arası doldurma.** Aynı çizgiye kadar doldurun, belirli bir süre çalıştırın — en az 30–50 çalışma saati veya sürekli güçte tam bir hafta — sonra aynı pompadan aynı çizgiye kadar doldurun ve litreleri depodan değil pompadan okuyun. Başta ve sonda çalışma saati ile kWh sayacını kaydedin.
- **Küçük günlük tank veya kalibre edilmiş kap.** Ana tank başka ekipmanla paylaşılıyorsa, çubuklu 200 litrelik bir günlük tank herhangi bir toplayıcıdan daha güvenilirdir.

Fark önemliyse litreleri sıcaklığa göre düzeltin. Dizel santigrat derece başına yaklaşık yüzde 0,07–0,08 genleşir; gece teslimatı ile öğlen dolumu arasındaki 20 °C, hacmin yaklaşık yüzde 1,5'idir: gerçek bir yüzde 5 arızayı gizlemeye yeter, yüzde 25'i açıklamaya yetmez.

## Sonra motorun çevresinde neyin değiştiğini doğrulayın

Yakıt sistemine dokunmadan önce dört dış olguyu doğrulayın. Her biri, tamamen sağlıklı bir motorla yakıt defterini yüzde 10–20 kaydırabilir.

### Yükün kendisi

kWh sayacı okumasını kullanılan yakıtla, sahanın bugünkü yükünü geçen yılkiyle karşılaştırın. Yeni klima, eklenen üretim hattı, ikinci soğuk oda, daha büyük kompresör veya gazdan elektriğe geçen kazan ortalama yükü yükseltir; kısmi yükte özgül tüketim de onunla yükselir. Her fazda günün aynı saatinde bir pens ampermetreyle bir hafta kayıt, sahanın «daha yoğun görünüp görünmediğine» dair herhangi bir görüşten daha değerlidir.

kW'ı kVA'dan da ayırın. 0,8 güç faktöründe 500 kVA'lık grup 400 kW verir. Sahanın güç faktörü düştüyse — daha çok elektronik yük, boşta motorlar, aşırı boyutlu trafolar — aynı faydalı iş için akım artar, kablo ve alternatör kayıpları akımın karesiyle büyür ve motor aynı kW'lar için daha çok zorlanır. Reaktif güç kompanzasyonu, 0,85'in altındaki sahalarda çoğu kez yalnızca yakıt tasarrufuyla kendini öder.

### Çalışma saatleri ve yüksüz süre

Çalışma saati sayacını kWh sayacıyla karşılaştırın. Saatler yüzde 30 artarken kWh yalnızca yüzde 5 arttıysa grup bu ek süreyi hafif yükte ya da yüksüz geçirmiştir ve kWh başına tüketim artmak zorundadır. Haftalık denemeler, yük düştükten sonraki soğuma süreleri ve «güvenlik için» yükten bir saat önce çalıştırma alışkanlığı buraya girer.

### Ortam sıcaklığı ve mevsim

Soğuk emme havası daha yoğundur ve yanma biraz daha iyidir, ama soğuk yakıt daha viskozdur, soğuk yağı pompalamak daha pahalıdır ve kış karışımları litre başına yaz yakıtından daha az kalori taşır. Yüzde 5'lik mevsimsel hareket normaldir. İlk soğuk haftada başlayıp hiç geri dönmeyen yüzde 20'lik artış mevsimsel değildir.

### Grubun gerçekte ne yaptığı

Rejim önemlidir. Yılda 200 saat yüzde 60 yükte çalışan yedek grup ile 6.000 saat yüzde 75 yükte çalışan sürekli güç grubunun yakıt profilleri tamamen farklıdır; şebeke güvenilmezleştiği için sessizce yedekten sürekli güce geçen bir grup, hiç arıza olmadan büyük bir yıllık artış gösterir.

## Motor tarafında denenmeye değer beş neden

Aritmetik sahaya değil motora işaret ettiğinde, aşağıdaki sıra en ucuz ve en sık nedeni önce eler.

### 1. Emme kısıtı

Kirli hava filtresi emme vakumunu artırır, karışımı zenginleştirir, egzoz sıcaklığını yükseltir ve yakıt yer. Çoğu motor yaklaşık 6 kPa kısıta izin verir ve tıkanma göstergesi tam bunun içindir. Kağıt elemanı tekrar tekrar üflemek yerine değiştirin: iki üç temizlikten sonra ortam tozu geçirir ve gösterge okuması yanıltıcı olur. Turbo gruplarda filtre ile kompresör arasındaki boruyu çökmüş hortum veya bakımda unutulmuş bez için kontrol edin; ikisi de beklenenden sık görülür.

### 2. Turbo kaçakları ve egzoz karşı basıncı

Yarılmış basınçlı hava hortumu, gevşek kelepçe, kaçak intercooler veya çatlak manifold contası basıncı kaçırır ve motor yük altında zengin çalışır: siyah duman, yüksek egzoz sıcaklığı, aynı kW için daha çok yakıt. Üretici sınırının — genellikle yaklaşık 6,7 kPa — üzerindeki egzoz karşı basıncı diğer uçtan aynı etkiyi yapar ve çoğu kez daha küçük bir grup için seçilmiş susturucu, uzun yatay hat veya kapalı kalmış yağmur kapağından kaynaklanır.

### 3. Enjektör durumu ve dönüş debisi

Aşınmış meme uçları kötü püskürtür ve kötü atomize yakıt geç yanar. İki ölçüm bunu çözer:

- **Dönüş testi.** Enjektör dönüş portlarına şeffaf hortum bağlayın ve rölantide ve nominal yükte sabit süre çalıştırın. Aşınmış enjektör sağlıklısının birkaç katı hacim döndürür ve bu fazlalık ödenmiş ama yanmamış yakıttır.
- **Silindir dengesi.** Egzoz portu sıcaklıklarını ölçün veya kontrolörün silindir kesme işlevini kullanın: zayıf silindir daha düşük egzoz sıcaklığı ve daha yüksek pompa ayarı gösterir.

Eşlik eden belirti yağın mazotla seyrelmesidir: değişimler arasında yağ seviyesi yükseliyor ve yağ mazot kokuyorsa enjektörler ya da transfer pompası kartere yakıt geçiriyor. Bu hem tüketim hem aşınma arızasıdır ve bir sonraki yağ değişimi aralığından önce giderilmelidir.

### 4. Püskürtme avansı ve regülatör ayarları

Gecikmiş avans egzoz sıcaklığını yükseltir, dumanı koyulaştırır ve yakıt yer; erken avans silindir basıncını ve gürültüyü artırır. İkisi de tahminle ayarlanmamalıdır. Pompa bir keçe değişimi için açıldıysa veya tahrik kaplini ile oynandıysa avans üreticinin yöntemiyle kontrol edilmelidir. Aynı şekilde frekansı zengin karışım pahasına tutacak biçimde ayarlanmış regülatör ya da «yükü daha hızlı alsın» diye değiştirilmiş droop ayarı sürekli yakıt yer.

### 5. Soğutma sıcaklığı

Normal soğutucu bandının — genellikle 75–90 °C — altında çalışan motor daha çok yakar, daha hızlı aşınır ve tortu oluşturur. Açık kalmış termostat, «tropikler için» çıkarılmış termostat, aşırı büyük radyatör veya arızalı sıcaklık vericisi motoru soğuk tutar. Üst hortumda kızılötesi termometreyle gerçek sıcaklığı ölçün ve göstergyle karşılaştırın; 15 °C'lik fark sık görülür ve hangisine güvenileceğini söyler.

## Yakıt kalitesi, yoğunluk ve görünmeyen kaçak

Yakıt hacimle satılır ama kütleyle iş yapar. Kış karışımı, çok katkılı dizel veya separatörün ayıramayacağı kadar su içeren partiler aynı kWh için gereken litreleri değiştirir. Su ayrıca enjektör içini aşındırır ve verilen enerjiyi azaltır; tedarikçisini yeni değiştiren ve tüketimin arttığını gören saha, herhangi bir mekanik işten önce bir numune alıp yoğunluk, su içeriği ve kükürt için test ettirmelidir.

Kaçaklar ayrı bir notu hak eder. Bir rakorda sızıntı, akan filtre tahliyesi, çatlamış dönüş hortumu veya gözenekli tank kaynağı silindire hiç ulaşmayan litreleri harcar ve en kötü durumda sıcak manifold yakınında yangın riskidir. Yüklü bir çalışmadan sonra yakıt hattını el feneriyle gezdirin, ıslak noktaları ve mazot kokusunu arayın, damlama tepsisini kontrol edin. Tüketim artışı olarak görünen ama göl bırakmayan kaçak çoğu kez dönüş hattındadır: yakıt depoya döner ve seviye doğru görünür.

## Kısa teşhis tablosu

| Görülen | Ölçülecek | En olası neden |
|---|---|---|
| Saatlik litre ve kWh orantılı artıyor | kWh sayacı, yük taraması | Yük gerçekten büyüdü — arıza yok |
| Saatlik litre artıyor, kWh sabit, saat çok | Çalışma saati kWh'ye karşı | Yüksüz veya hafif yükte çalışma |
| Yük altında siyah duman, sıcak egzoz | Turbo basıncı, emme kısıtı | Turbo kaçağı, kirli filtre, egzoz karşı basıncı |
| Düzensiz rölanti, bir silindir soğuk, yağ seviyesi yükseliyor | Dönüş testi, egzoz portu sıcaklıkları | Enjektör aşınması veya transfer pompası keçesi |
| Pompa veya kaplin onarımından sonra yüksek tüketim | Üretici yöntemine göre avans | Avans geri getirilmemiş |
| Soğutucu 80 °C'ye hiç ulaşmıyor | Üst hortumda kızılötesi termometre | Termostat açık veya verici arızalı |
| Tedarikçi değişiminden sonra yüksek tüketim | Numune: yoğunluk, su, kükürt | Yakıt kalitesi veya kış karışımı |
| Mazot kokusu, ıslak rakorlar, göl yok | Dönüş hattı ve tank kaynakları | Dönüş yolunda kaçak |

## Yüzdeyi kovalamadan önce güvenliği çözün

İki bulgu teşhisi hemen durdurur. Sıcak bir egzoz parçası üzerinde veya yakınında yakıt kaçağı ile tankta ıslak bir kaynak yangın riskidir ve herhangi bir verimlilik işinden önce giderilmelidir. Yağ seviyesi yükselen ve mazotla seyrelmiş motor, enjektörler test edilene kadar uzun yük döngüleri çalıştırmamalıdır; çünkü seyrelmiş yağ, yakıt maliyetinden çok daha hızlı yatak aşınmasını hızlandırır.

Geri kalan her şey yukarıdaki sırayla yürütülebilir ve çoğu saha iki maddenin — büyümüş bir yük ve plana göre hiç değiştirilmemiş bir hava filtresi — tüm artışı açıkladığını bulur. Dolum litresi, çalışma saati, kWh ve ortalama yükü içeren tek sayfalık bir kayıt, gelecek yılın şikâyetini beş dakikalık bir kontrole dönüştürür. Bu rutinin koruyucu yanı [aylık bakım listemizde](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) anlatılıyor; hat içinde su veya havayla başlayan yakıt tarafı arızaları ise [dizel yakıtta su](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/) yazısında ele alınıyor.
