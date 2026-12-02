---
title: "Dizel Jeneratör Yük Altında Neden Devreye Düşer veya Güç Kaybeder: Kapasite, Yakıt Beslemesi ve Motor Çalıştırma"
date: "2026-12-02"
excerpt: "Boşta iyi çalışan ancak yük gelince devreye düşen, gerilimi çöken veya duran bir jeneratör genelde dört alandan birine işaret eder: yetersiz kapasite, yakıt veya hava kısıtı, motor kalkınma akımı ya da uyarı arızası. Bu kılavuz bunları adım adım ayırır."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Montaj atölyesinde duran turuncu renkli kapalı sessiz dizel jeneratör](/images/blog/blog-cummins-450kw-silent.jpg)

Sorunsuz çalışan ama yükü taşıyamayan bir jeneratör, servis ekibimizin devreye alma sonrası duyduğu en sık geri bildirimlerden biridir. Set kendi başına sorunsuz çalışır, kontrolör doğru hız ve gerilimi gösterir; ancak bir pompa, kompresör, asansör veya üretim hattı devreye girdiğinde devre kesici atar, gerilim düşer ya da motor yavaşlayıp durur.

Bu, hiç çalışmayan bir setten ve çalışıp da elektriği panoya aktaramayan bir setten farklı bir sorundur. Ayrım önemlidir çünkü onarım yolları örtüşmez: çalışmama arızası akü, yakıt beslemesi veya çalıştırma devresine, transfer arızası otomatik transfer anahtarına (ATS) ve kontrol kablolarına, yük tarafındaki arıza ise kapasiteye, yakıt beslemesine, motor kalkınma akımına veya alternatörün uyarı sistemine işaret eder.

Bu kılavuz mühendislerimizin sahada nedenleri ayırma yöntemini izler: önce arızanın sadece yük geldiğinde mi ortaya çıktığı belirlenir, sonra kapasite yakıt/hava kısıtından ve elektrik uyarısından ayrılır, son olarak teknisyen motoru veya alternatörü açmadan önce kaydedilmesi gereken ölçümler listelenir. Yakıt sistemi, uyarı devresi ve ana çıkış şalteri üzerindeki çalışmalar kalifiye bir teknisyen tarafından kilitleme ve ayırma prosedürlerine uygun şekilde yapılmalıdır.

## 1. Motoru suçlamadan önce belirleyiciyi okuyun

Yük geldiğinde gerçekte ne olduğuna dair ilk faydalı ayrım şudur:

1. **Boşta gerilim ve frekans normal, yükle birlikte ikisi birden düşüyor:** motor hızı ve gerilim birlikte hareket eder; bu genelde yakıt/hava kısıtına, hız regülatörü tepkisine veya setin kararlı çıkış aralığının dışına çıkmasına işaret eder.
2. **Frekans stabil ama gerilim çöküyor:** motor hızı korunur, yalnızca elektrik çıkışı zayıflar; bu da alternatöre, gerilim regülatörüne (AVR), fırçalara veya sargıya işaret eder.
3. **Büyük bir motor çalışır başlamaz şalter atar:** set sürekli yük için doğru boyutlandırılmış olabilir ancak o motorun kalkınma akımını kaldıramıyordur ya da şalter koruma ayarı çok sıkı yapılmıştır.
4. **Motor yük altında yavaşlıyor, duman atıyor veya duruyor:** yanma ve yakıt beslemesi istenen güce yetişemiyor.

Hangi durumun görüldüğünü kaydetmek, arızayı filtre, enjektör ve alternatörü tek tek sökmek yerine bir veya iki sisteme indirger.

## 2. Gerçek bağlı yükü nominal kapasite ile karşılaştırın

Yük tarafındaki sorunların çoğu makine arızası değildir: yük gerçekten de seçilen setin taşıyabileceğinin üzerindedir.

Kapasite gözden geçirilirken tek bir sayı değil iki sayı hesaplanır:

- **Sürekli çalışma yükü:** aydınlatma, ısıtıcılar, bilgisayarlar ve çalışan motorların çektiği toplam sürekli kW, setin prime veya standby nominal gücüyle karşılaştırılır.
- **Motorların kalkınma kVA'sı:** motorlar rotor hızlanana kadar geçen ilk saniyede çalışma akımlarının birkaç katını çeker. Yalnızca sürekli kW'a göre boyutlandırılmış bir set bu akım çarpması karşısında yetersiz kalabilir.

Sahada önemli olan bazı boyutlandırma noktaları:

- **Güç rejimi:** bir standby set kısa süreli kesintiler için, prime bir set ise uzun çalışma saatlerinde değişken yükü taşımak üzere tasarlanır. İki rejimi karıştırmak, nominal değerin karşılayamayacağı beklentiler yaratır. İki rejim arasındaki fark [550 kW'da standby ve prime güç kılavuzumuzda](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/) açıklanır.
- **Eşzamanlı kalkış:** aynı anda çalışan birkaç büyük motor, sürekli yükleri mütevazı görünse bile kalkınma akımlarını toplar.
- **Yük çeşitliliği:** her cihaz sürekli nominalde çalışmaz, ancak en büyük motor artı sürekli yük yine setin nominaline rahatça sığmalıdır.
- **Uzun süreli yük seviyesi:** çıkışın %100'üne yakın uzun süre çalışmak aşınmayı ve sıcaklığı artırır; uzun süre yaklaşık %30 yükün altında tutulan bir set ise kurum biriktirebilir, yağ sızdırabilir ve egzoz ıslanabilir. Çoğu endüstriyel setin kararlı çalışma bandı, nominal değerinin orta-üst kısmındadır.

Sahaya ekipman eklendikten sonra bağlı yük listesi hiç gözden geçirilmediyse, seti arızalı saymadan önce bu liste gerçek motorlar, transformatörler ve ısıtıcılar üzerinden yeniden oluşturulmalıdır.

## 3. Yük altında çıkışı sınırlayan yakıt ve hava

Doğru boyutlandırılmış bir set bile yakıt veya hava talebe yetişemediğinde güç kaybeder. Bu kısıtlamalar boşta pek görünmez, yük yükseldikçe belirginleşir.

Sahada kontrol edilen yaygın nedenler:

- **Tıkalı yakıt filtresi:** servis aralığını geçmiş filtre yakıt geçişini kısıtlar; motor yüksüz soluk alır ama güç istenince yakıt sıkışır.
- **Yakıt hattında hava:** filtre değişimi sonrası veya gevşek bağlantıdan giren hava, yük altında beslemeyi kesen baloncuklar oluşturur.
- **Yakıtta su:** mazotta su enjeksiyonu ve yanmayı bozar, düzensiz çalışma, güç kaybı ve kararsız duman üretir. Su separatörü planlı aralıkla kontrol edilmeli ve boşaltılmalıdır.
- **Kısıtlı hava girişi:** tıkalı hava filtresi oksijeni bloklar, motor zengin karışımla çalışıp tam gücü veremez, genelde yük altında siyah duman atar.
- **Aşınmış enjektörler veya kötü atomizasyon:** düzensiz püskürten enjektörler yakıtın bir kısmını yanmadan bırakarak çıkışı sınırlar.
- **Turbo arızası:** büyük motorlarda aşınmış veya sıkışmış turbo şarj basıncını düşürür ve mevcut gücü tavan yapar.
- **Yakıt kalitesi:** düşük kaliteli veya kirlenmiş yakıt düzensiz yanar, özellikle sürekli yük altında çıkışı aşağı çeker.

| Kontrol noktası | İncelenecekler | Nedene ait tipik belirti |
|---|---|---|
| Yakıt filtresi ve hatları | Filtre yaşı, bağlantı sızdırmazlığı, sistemde hava | Yük yükseldikçe düzensiz çalışma veya güç kaybı yakıt kısıtına işaret eder |
| Su separatörü | Boşaltma aralığı, su seviyesi, depolama durumu | Tekrar eden su birikimi yakıt veya depo sızdırmazlığı sorununa işaret eder |
| Hava filtresi ve giriş | Filtre, kanal ve hortum durumu | Siyah duman ve yük altında zayıf güç hava kısıtına işaret eder |
| Enjektörler ve turbo | Atomizasyon, kurum, şarj basıncı | Filtreler yenilendikten sonra süren güç kaybı enjektör veya turbo aşınmasına işaret eder |
| Yakıt kaynağı | Tedarikçi, depolama yaşı, kirlilik | Tüm rejimlerde kötü çalışma yakıt kalitesine geri döner |

İlk güvenli adım yükü azaltıp hız ve gerilimin toparlanıp toparlanmadığını kaydetmektir. Filtre değişimi ve separatör boşaltma, motor açılmasını gerektirmeyen rutin işlerdir; enjektör testi, turbo incelemesi ve regülatör ayarı atölyede veya yerinde servis teknisyeni tarafından yapılmalıdır.

## 4. Elektrik çıkışı ve uyarı kontrolleri

Motor hızını korurken gerilim düşerse veya alternatör az çıkış veriyorsa, arıza yakıt tarafında değil elektrik tarafındadır.

Bir teknisyenin kontrol edeceği noktalar:

- **Gerilim regülatörü (AVR):** otomatik regülatör uyarıyı yönetir; arızalı veya iyi kalibre edilmemiş bir AVR yük altında gerilimin dalgalanmasına veya düşmesine izin verir.
- **Uyarı devresi ve sargısı:** gevşek bağlantılar veya zayıflamış uyarı sargısı, alternatörün gerilim oluşturması için gereken manyetik alanı azaltır.
- **Fırçalar ve bilezikler:** fırçalı alternatörlerde aşınmış fırçalar veya kirli bilezikler alan akımını keser. Uzun süre duran fırçasız alternatörler de artık mıknatısmayı kaybedebilir ve gerilim dönmeden önce yeniden mıknatıslanmaya ihtiyaç duyabilir.
- **Çıkış şalteri ve terminaller:** açık veya yarı kapalı şalter, gevşek çıkış terminali veya gevşek faz bağlantısı, alternatör sağlam olsa bile beslemeyi kesebilir veya zayıflatabilir.
- **Faz dengesi:** çok dengesiz üç fazlı yük bir fazı zorlar ve korumayı attırabilir veya o fazda gerilimi düşürebilir.
- **Kablo kesiti ve uzunluğu:** çok ince veya uzun çıkış kablosu alternatör terminalleri ile yük arasında kendi gerilim düşümünü oluşturur; böylece terminaller doğru değerleri gösterirken set uzak uçta zayıf görünür.

Bu elektrik tarafı, [çalışan ancak elektrik aktarmayan set kılavuzunda](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/) ATS bağlamında incelenen AVR, şalter ve uyarı yolu kontrolleriyle örtüşür.

## 5. Motor kalkınma akımı ve yumuşak kalkış seçenekleri

Tek büyük motor, genelde başka yönden sağlam olan seti attıran tetikleyicidir. Bir motor doğrudan hatta kalkınca rotor hızına ulaşana kadar yüksek kalkınma akımı çeker ve bu akım ilk anlarda çalışma yükünün kendisinden daha fazla kVA isteyebilir.

Bu kalkınma şokunu azaltma yolları:

- **Yumuşak yol verici:** motor gerilimini kademeli yükselterek ilk akım basamağını sınırlar.
- **Yıldız-üçgen kalkış:** motor sargıları kalkışta yıldız, çalışmada üçgen olarak bağlanır, kalkınma akımı düşer.
- **Kalkış sırası:** en büyük motorları önce başlatın veya kalkışları yayarak hepsini aynı anda devreye almayın.
- **Kalkış anında motor yükü:** pompaları ve kompresörleri kalkıştan önce boşaltmak, motorun ivmelenirken aşması gereken momenti azaltır.

Set yalnızca belirli bir motor kalkınırken atıyorsa, alternatör veya motor arızası sonucuna varmadan önce o motorun kalkınma kVA'sını setin kısa süreli kalkınma kapasitesiyle karşılaştırın.

## 6. Koruma ayarları ve saha kablolaması

Bazen makine sağlamdır ama koruma veya kablolama yanlış bir koşula ayarlanmıştır:

- **Şalter ayarı:** aşırı akım veya aşırı yük atması, özellikle panel değişimi veya yeni yük eklenmesi sonrası gerçek sürekli yükün altında sabitlenmiş olabilir.
- **Akım trafoları ve koruma parametreleri:** uyumsuz CT oranları veya uygun olmayan koruma eşikleri, hâlâ setin nominali içinde olan bir akımda atış yapabilir.
- **Kablo kesiti:** mesafe için çok ince kablolar dirençsel düşüm taşır ve yük altında ısınır; bu, yük ucunda zayıf güç olarak okunur.
- **Toprak ve nötr bağlantıları:** gevşek veya yanlış yapılmış topraklamalar toprak arıza korumasını attırabilir veya dengesiz faz gerilimleri yaratabilir.

Bunlar motor kusuru değil sahadaki kurulum noktalarıdır; yük tarafındaki bir arıza jeneratörün kendisine atfedildiğinde genelde gözden kaçırılır.

## 7. Teknisyen çağırmadan önce kaydedilecekler

Net bir kayıt onarım ziyaretini kısaltır ve asıl neden olmayan parçaların değiştirilmesini önler. Şunları not edin:

- Arızanın boşta mı yoksa sadece yük altında mı göründüğü ve o anda hangi cihazın devreye girdiği.
- Kontrolör ölçümleri: gerilim, frekans/motor hızı, yük yüzdesi, yağ basıncı, soğutucu sıcaklığı ve çalışma saatleri.
- Gerilim ve frekansın birlikte mi düştüğü, yoksa frekans korunurken yalnızca gerilimin mi düştüğü.
- kW değerleri ve bilinen yumuşak yol verici veya yıldız-üçgen şeması ile motor listesi.
- Yakıt kaynağı, son filtre ve yağ bakımı, su separatörü boşaltma sıklığı.
- Varsa kontrolör alarm kodu veya mesajı, ayrıca şalter atış göstergesi.
- Sıcak yüzeylerden ve hareketli parçalardan uzak, güvenli bir konumdan alınmış kontrolör ekranı ve çıkış paneli fotoğrafları.

Bağlam olarak, yük altında aşırı ısınan bir setin kendi nedenleri [aşırı ısınma teşhis kılavuzunda](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/) ele alınır; yakıt, hava ve yağ sistemlerini sağlıklı tutan rutin bakım [aylık kontrol listesinde](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) yer alır. Yakıt tüketimi ve güce göre işletme maliyeti, [bir dizel jeneratörün ne kadar yakıt tükettiği kılavuzunda](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/) ayrıca açıklanır.

## 8. Seti gerçek yüke göre uyarlamak

Kapasite gözden geçirmesi mevcut setin ne sürekli yükü ne de motor kalkınma akımını taşıyamadığını gösteriyorsa, makineyi sınırını aşmış halde aramak yerine, olağan çözüm gücü büyütmek veya ikinci bir set eklemektir. Sessiz kapalı setler, örneğin [500 kW Cummins sessiz dizel jeneratör](/products/cummins-500kw-silent-diesel-generator/), gürültü kontrolü ile kararlı standby kapasitesinin ikisinin de önemli olduğu yerlerde sıkça seçilir; mühendislik ekibimiz bir set teklif edilmeden önce bağlı yük listesini, motor kalkınma kVA'sını ve güç rejimini uyumlu hale getirmeye yardımcı olabilir.

Yangzhou fabrikamız, her ihracat setini sevkiyattan önce 2 MW dijital yük bankasında yük altında test eder; tüm yük aralığında gerilim, frekans, yağ basıncı, soğutucu sıcaklığı ve koruma fonksiyonlarını kontrol eder. Standart fabrika garantisi bir yıl veya 1000 çalışma saatinden hangisi önce dolarsa onu kapsar; motor, alternatör ve kontrolör satın alma sözleşmesi ve garanti belgesine göre değerlendirilir.

## Yük listenizi ve ölçümlerinizi bize gönderin

Jeneratörünüz yük gelince atıyor, çöküyor veya duruyorsa kontrolör ölçümlerini, motor ve ekipman yük listesini, çalışma saatlerini, yakıt ve yağ bakım geçmişini ve varsa alarm kodlarını bize gönderin. Mühendislik ekibimiz arızanın kapasite boyutlandırmasına, yakıt/hava kısıtına, motor kalkınma akımına mı yoksa uyarı ve koruma arızasına mı işaret ettiğini, yerinde servis düzenlenmeden önce ayırt etmenize yardımcı olabilir.
