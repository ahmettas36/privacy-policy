# T-DOWNLOADER GİZLİLİK POLİTİKASI

**Son Güncelleme Tarihi:** 12 Ağustos 2026

Bu Gizlilik Politikası, **Muhammed Ceylan** ("Geliştirici", "biz", "bize" veya "bizim") tarafından sunulan **T-Downloader** ("Uygulama") mobil uygulamasının kişisel veriler ve kullanıcı bilgileri bakımından nasıl çalıştığını açıklamak amacıyla hazırlanmıştır.

T-Downloader, kullanıcıların desteklenen video, fotoğraf ve ses içeriklerinin bağlantılarını kullanarak bu içerikleri kendi Android cihazlarına kaydetmelerine yardımcı olan bağımsız bir uygulamadır.

Bu politika; Uygulamanın hangi verilere erişebildiğini, hangi verilerin geliştirici tarafından toplanmadığını, üçüncü taraf hizmetlerin hangi verileri işleyebileceğini, verilerin hangi amaçlarla kullanılabileceğini, saklama ve silme uygulamalarını ve kullanıcıların sahip olabileceği hakları açıklar.

---

# 1. VERİ SORUMLUSU VE İLETİŞİM

Uygulamanın veri işleme faaliyetleri bakımından veri sorumlusu:

**Geliştirici / Şirket:** Muhammed Ceylan  
**E-posta:** noovalaunch@gmail.com  
**Uygulama:** T-Downloader  

Kişisel verileriniz veya bu Gizlilik Politikası hakkında sorularınız, talepleriniz veya şikayetleriniz olması halinde yukarıdaki iletişim adresinden bizimle iletişime geçebilirsiniz.

---

# 2. UYGULAMANIN ÇALIŞMA MİMARİSİ

T-Downloader, geliştirici tarafından işletilen merkezi bir backend, kullanıcı veritabanı veya video depolama sunucusu kullanmayan istemci taraflı bir mimariye sahiptir.

Uygulamanın temel çalışma şekli şöyledir:

1. Kullanıcı bir video bağlantısını Uygulamaya girer veya cihazındaki panodan yapıştırır.
2. Bağlantı cihaz üzerinde doğrulanır.
3. Desteklenen içerik için gerekli video kimliği veya bağlantı bilgisi cihaz üzerinde işlenir.
4. Uygulama, içeriği çözümlemek için desteklenen üçüncü taraf veya platform endpointlerine istek gönderebilir.
5. Elde edilen medya bağlantısı üzerinden içerik cihaz tarafından indirilebilir.
6. İndirilen içerik Android MediaStore aracılığıyla kullanıcının cihazına kaydedilir.

Geliştirici tarafından işletilen bir video depolama sunucusu bulunmamaktadır.

Bununla birlikte, indirme işleminin gerçekleştirilebilmesi için bazı kullanıcı tarafından sağlanan video bağlantıları veya video kimlikleri üçüncü taraf hizmetlere aktarılabilir. Bu nedenle "hiçbir veri üçüncü taraf sunuculara gönderilmez" şeklinde genel bir ifade kullanılmamaktadır.

---

# 3. UYGULAMA TARAFINDAN TOPLANMAYAN VERİLER

T-Downloader, kendi backend veya kullanıcı hesabı sistemi bulunmadığından aşağıdaki bilgileri kullanıcı hesabı oluşturmak veya kullanıcı profili oluşturmak amacıyla toplamaz:

* Ad
* Soyad
* E-posta adresi
* Telefon numarası
* Ev veya iş adresi
* Kullanıcı hesabı bilgileri
* Sosyal medya hesabı kullanıcı adı ve şifresi
* TikTok hesabı giriş bilgileri
* TikTok şifresi
* TikTok authentication tokenları
* GPS konumu
* Rehber
* Kamera görüntüsü
* Mikrofon kayıtları
* SMS
* Takvim verileri
* Biyometrik veriler

Uygulamada kullanıcı hesabı veya sosyal giriş sistemi bulunmamaktadır.

---

# 4. VİDEO BAĞLANTILARI VE İÇERİK BİLGİLERİ

Kullanıcı tarafından Uygulamaya girilen veya yapıştırılan video bağlantıları, indirme işlemini gerçekleştirmek amacıyla cihaz üzerinde işlenebilir.

Uygulama, geliştirici tarafından işletilen bir veritabanına video bağlantılarını kalıcı olarak kaydetmez.

Ancak Uygulamanın kullandığı üçüncü taraf hizmetlerden biri olan TikWM'ye, bazı indirme işlemlerinde kullanıcının sağladığı video URL'si gönderilebilir.

Bu işlem, ilgili içeriğin medya bağlantısının çözümlemesi ve indirme işleminin gerçekleştirilebilmesi amacıyla yapılır.

Bu nedenle kullanıcılar, Uygulamaya üçüncü taraf hizmetlere gönderilmesini istemedikleri hassas veya özel bilgileri içeren bağlantıları girmemelidir.

---

# 5. TİKTOK VE DİĞER PLATFORM İSTEKLERİ

Uygulama, video bilgilerini veya medya bağlantılarını elde etmek amacıyla bazı platform endpointlerine ağ isteği gönderebilir.

Bunlar arasında teknik yapıya bağlı olarak:

* TikTok/ByteDance tarafından işletilen endpointler,
* TikWM gibi bağımsız üçüncü taraf servisler

bulunabilir.

Uygulama tarafından kullanılan bazı TikTok endpointleri resmi TikTok Developer API yetkilendirmesi üzerinden çalışmayabilir.

Uygulama, kullanıcıdan TikTok hesabına giriş yapmasını istemez ve TikTok kullanıcı adı, şifre, cookie, session veya authentication token toplamaz.

---

# 6. ÜÇÜNCÜ TARAF HİZMETLER

Uygulama, bazı işlevlerin sağlanması amacıyla üçüncü taraf hizmetlerden yararlanabilir.

Üçüncü taraf hizmetlerin kendi sistemleri üzerinden gerçekleştirdiği veri işlemleri, ilgili üçüncü tarafın kendi gizlilik politikalarına ve kullanım şartlarına tabidir.

## 6.1. Google AdMob

T-Downloader reklam göstermek amacıyla Google Mobile Ads SDK / AdMob kullanmaktadır.

Uygulamada:

* Banner reklamlar,
* Geçiş (Interstitial) reklamlar,
* Ödüllü (Rewarded) reklamlar

kullanılabilir.

AdMob'un teknik yapısı kapsamında aşağıdaki bilgiler işlenebilir:

* Android Advertising ID (GAID)
* IP adresi
* Cihaz modeli
* İşletim sistemi ve sürümü
* Cihazın teknik özellikleri
* Reklam gösterimi ve etkileşim bilgileri
* Reklam performansına ilişkin teknik bilgiler

IP adresi, diğer teknik bilgilerle birlikte ağ iletişimi ve yaklaşık konum belirleme gibi amaçlarla işlenebilir.

Google'ın veri işleme uygulamaları hakkında güncel bilgi için Google'ın resmi gizlilik politikası incelenmelidir:

https://policies.google.com/privacy

---

# 7. TİKWM

Uygulamanın alternatif medya çözümleme yöntemlerinden biri TikWM adlı bağımsız üçüncü taraf hizmettir.

Bazı durumlarda Uygulama, kullanıcının girdiği TikTok video URL'sini TikWM hizmetine gönderebilir.

Bu veri aktarımının amacı video bağlantısının işlenmesi ve medya akış bağlantısının elde edilmesidir.

TikWM'nin kendi sunucuları üzerinde IP adresi, istek bilgileri veya kullanıcı tarafından gönderilen URL gibi teknik verileri kendi sistem ve politikalarına göre işleyebilmesi mümkündür.

T-Downloader, TikWM'nin veri saklama veya veri işleme uygulamalarını kontrol etmemektedir.

TikWM'nin güncel gizlilik politikası ve kullanım şartları varsa ilgili resmi sayfalarından incelenmelidir.

---

# 8. TİKTOK / BYTEDANCE

Uygulama bazı video bilgilerini veya medya bağlantılarını elde etmek amacıyla TikTok/ByteDance tarafından işletilen web veya mobil endpointlerine istek gönderebilir.

Bu tür isteklerde video kimliği, bağlantı veya teknik ağ bilgileri işlenebilir.

TikTok/ByteDance tarafından gerçekleştirilen veri işlemleri T-Downloader'ın kontrolü dışındadır ve ilgili şirketin kendi politikalarına tabidir.

TikTok'un gizlilik politikası:

https://www.tiktok.com/legal/privacy-policy

T-Downloader, TikTok, ByteDance Ltd. veya bunların bağlı kuruluşları tarafından geliştirilmiş, işletilen, desteklenen, sponsorluğu yapılan veya onaylanan resmi bir uygulama değildir.

---

# 9. REKLAM KİMLİĞİ VE REKLAM VERİLERİ

Ücretsiz sürümde reklam gösterilebilir.

Google AdMob tarafından kullanılan Android Advertising ID, reklamların sunulması, ölçülmesi, dolandırıcılık ve kötüye kullanımın önlenmesi ve uygun olduğu durumlarda reklamların kişiselleştirilmesi gibi amaçlarla kullanılabilir.

Reklam verilerinin işlenmesi Google'ın ilgili politikalarına ve kullanıcının cihazındaki reklam/gizlilik ayarlarına bağlıdır.

Kullanıcılar cihazlarının Android gizlilik ve reklam ayarlarından reklam kimliğiyle ilgili seçenekleri yönetebilir.

---

# 10. KİŞİSELLEŞTİRİLMİŞ REKLAMLAR VE RIZA

Reklamların kişiselleştirilmesine ilişkin seçenekler, kullanıcının bulunduğu ülke veya bölge, uygulanabilir veri koruma mevzuatı ve Google'ın reklam sistemleri tarafından belirlenen gerekliliklere tabi olabilir.

Gerekli olduğu durumlarda reklam gösterimi ve kişiselleştirme için uygun bir rıza mekanizması kullanılmalıdır.

Kullanıcıların reklam gizliliği tercihleri, Uygulama içerisinde sunulan seçenekler ve Android cihaz ayarları üzerinden yönetilebilir.

---

# 11. YEREL OLARAK SAKLANAN BİLGİLER

Uygulama bazı tercihleri yalnızca kullanıcının kendi cihazında saklayabilir.

Bunlar arasında:

* Premium üyelik durumu,
* Geçici Premium süresinin bitiş zamanı,
* Ödüllü reklam izleme sayacı,
* Reklam gösterim sıklığını hesaplamak için kullanılan indirme sayacı

bulunabilir.

Bu bilgiler Android cihazın yerel uygulama depolama alanında tutulur.

Bu bilgiler geliştiricinin sunucusuna gönderilmez.

---

# 12. İNDİRİLEN DOSYALAR

Uygulama tarafından indirilen içerikler kullanıcının Android cihazına kaydedilir.

Dosyalar teknik olarak aşağıdaki klasörlerde saklanabilir:

* Videolar: Movies/TikTok Downloads
* Fotoğraflar: Pictures/TikTok Downloads
* Ses dosyaları: Music/TikTok Downloads

İndirilen dosyalar Android MediaStore kullanılarak cihazın medya alanına kaydedilir.

Bu dosyalar geliştiricinin sunucusunda saklanmaz.

Uygulama kaldırıldığında, MediaStore aracılığıyla kullanıcının ortak medya alanına kaydedilmiş dosyaların cihazda kalması mümkündür.

Kullanıcı bu dosyaları Android galeri uygulaması veya T-Downloader içerisindeki silme işlevi aracılığıyla silebilir.

---

# 13. CİHAZDAKİ DİĞER MEDYA DOSYALARI

T-Downloader, kullanıcının cihazındaki mevcut fotoğraf ve videoları toplu şekilde sunuculara göndermek veya analiz etmek amacıyla erişmez.

İndirilenler galerisi, Uygulama tarafından oluşturulan ilgili medya klasörlerindeki içerikleri göstermek amacıyla çalışır.

Uygulama, kullanıcı tarafından indirilmemiş kişisel medya içeriklerini geliştiriciye göndermeyi amaçlamaz.

---

# 14. PANODAN VERİ OKUMA

Uygulama, kullanıcı "Yapıştır" düğmesine bastığında cihazın panosundaki metni okuyabilir.

Uygulama panoyu sürekli veya otomatik olarak izlemeyi amaçlamaz.

Panodan alınan içerik:

* URL giriş alanına aktarılmak,
* TikTok URL'si olup olmadığını kontrol etmek

amacıyla kullanılabilir.

Pano içeriği geliştirici sunucusuna gönderilmez veya kalıcı olarak saklanmaz.

---

# 15. PAYLAŞIM ÖZELLİĞİ

Kullanıcı, Uygulama tarafından indirilen medya dosyalarını Android'in standart paylaşım mekanizması üzerinden başka uygulamalarla paylaşabilir.

Bu durumda dosya, kullanıcının açıkça başlattığı paylaşım işlemi kapsamında seçilen uygulamaya aktarılabilir.

Örneğin kullanıcı WhatsApp, Instagram veya başka bir uygulama seçtiğinde paylaşım işlemi ilgili üçüncü taraf uygulamanın kendi veri işleme politikalarına tabi olur.

T-Downloader, kullanıcı tarafından başlatılan bu paylaşım işlemlerinin üçüncü taraf uygulamalardaki kullanımından sorumlu değildir.

---

# 16. UYGULAMA İZİNLERİ

Uygulamanın Android manifestinde temel olarak aşağıdaki izinler bulunmaktadır.

## INTERNET

İnternet bağlantısı:

* Video bağlantılarının işlenmesi,
* Medya indirme,
* Üçüncü taraf API istekleri,
* Reklamların yüklenmesi

için kullanılır.

## ACCESS_NETWORK_STATE

Cihazın aktif internet bağlantısının kontrol edilmesi amacıyla kullanılır.

Uygulama; kamera, mikrofon, rehber, GPS konumu veya telefon/SMS gibi gereksiz cihaz izinlerini istemez.

---

# 17. KONUM BİLGİLERİ

T-Downloader, GPS veya Android konum servislerini doğrudan kullanmaz.

Uygulamanın konum izni bulunmamaktadır.

Bununla birlikte Google AdMob gibi üçüncü taraf reklam hizmetleri IP adresi gibi ağ bilgilerini kendi hizmetlerinin bir parçası olarak yaklaşık konum belirlemek veya reklam hizmetlerini sağlamak amacıyla kullanabilir.

Bu işlemler ilgili üçüncü tarafın kendi politikalarına tabidir.

---

# 18. ANALİTİK VE KULLANICI TAKİBİ

Uygulamanın geliştiricisi tarafından Google Analytics, Firebase Analytics, Mixpanel, Amplitude, PostHog veya benzeri özel bir kullanıcı davranışı analiz sistemi kullanılmamaktadır.

Uygulama geliştiricisi tarafından:

* Kullanıcı davranışları,
* İndirme geçmişi,
* Kullanıcı profilleri,
* Kullanıcı hesapları

oluşturulmamaktadır.

Reklam sağlayıcısının kendi reklam ölçüm ve analiz faaliyetleri bu kapsamın dışındadır.

---

# 19. HATA VE ÇÖKME RAPORLAMA

Uygulamada Firebase Crashlytics, Sentry veya Bugsnag gibi özel bir otomatik hata raporlama sistemi kullanılmamaktadır.

Bu nedenle uygulama geliştiricisi tarafından merkezi bir crash veritabanı oluşturulmamaktadır.

---

# 20. HESAP VE KİMLİK DOĞRULAMA

T-Downloader kullanıcı hesabı oluşturulmasını gerektirmez.

Aşağıdaki giriş yöntemleri kullanılmamaktadır:

* E-posta ile kayıt,
* Google ile giriş,
* Apple ile giriş,
* Facebook ile giriş,
* TikTok ile giriş.

Uygulama kullanıcı profili veya kullanıcı hesabı oluşturmaz.

---

# 21. ÇEREZLER VE OTURUM BİLGİLERİ

Uygulama kullanıcı hesabı oluşturmadığından kullanıcı hesabına ilişkin cookie, JWT, OAuth token, refresh token veya TikTok authentication tokenı toplamaz.

Uygulama, kullanıcının TikTok şifresine veya TikTok hesabının oturum bilgilerine erişmez.

---

# 22. VERİ SAKLAMA SÜRESİ

Geliştirici tarafından işletilen bir kullanıcı veritabanı bulunmamaktadır.

Bu nedenle geliştiricinin sunucusunda kullanıcı profili, indirme geçmişi veya kalıcı video URL'si saklanmaktadır.

Yerel cihazda tutulan uygulama tercihleri, kullanıcı uygulamayı kaldırdığında Android tarafından uygulama verilerinin temizlenmesi kapsamında silinir.

Bununla birlikte ortak medya alanına kaydedilen indirilen videolar, fotoğraflar ve ses dosyaları uygulama kaldırıldığında cihazda kalabilir.

Üçüncü taraf hizmetlerin kendi sistemlerinde tuttuğu verilerin saklama süreleri ise ilgili üçüncü tarafların kendi politikalarına tabidir.

---

# 23. VERİLERİN SİLİNMESİ

Kullanıcı, Uygulama içerisindeki indirilen medya dosyalarını silme işlevini kullanarak cihazına kaydedilen dosyaları silebilir.

Uygulama kaldırıldığında uygulamaya ait yerel tercihler ve sayaçlar Android tarafından temizlenebilir.

Ancak ortak medya alanına kaydedilmiş dosyaların uygulama kaldırıldıktan sonra cihazda kalabileceği unutulmamalıdır.

Geliştirici tarafından işletilen bir kullanıcı hesabı veya merkezi kullanıcı veritabanı bulunmadığından geliştirici sunucusundan silinmesi gereken bir kullanıcı hesabı verisi bulunmamaktadır.

Üçüncü taraf hizmetlere gönderilmiş verilerin silinmesine ilişkin talepler, gerektiğinde doğrudan ilgili üçüncü taraf hizmet sağlayıcının kendi prosedürlerine tabi olabilir.

---

# 24. VERİLERİN PAYLAŞILMASI

T-Downloader kişisel verileri satmayı amaçlamaz.

Bununla birlikte uygulamanın teknik olarak çalışabilmesi için belirli bilgiler üçüncü taraf hizmetlere aktarılabilir.

Bunlar arasında:

**Google AdMob**

* Advertising ID,
* IP adresi,
* cihaz ve reklamla ilgili teknik bilgiler.

**TikWM**

* Bazı durumlarda kullanıcının girdiği video URL'si,
* bağlantı ve teknik ağ bilgileri.

**TikTok / ByteDance endpointleri**

* Video kimliği,
* video bağlantısı veya teknik istek bilgileri,
* ağ bağlantısına ilişkin teknik bilgiler.

yer alabilir.

Bu hizmetlerin kendi veri işleme uygulamaları geliştiricinin kontrolü dışındadır.

---

# 25. YURT DIŞINA VERİ AKTARIMI

Uygulamada kullanılan Google AdMob, TikWM ve bazı platform servislerinin altyapıları Türkiye dışında bulunabilir.

Bu nedenle uygulamanın çalışması sırasında bazı teknik bilgiler veya kullanıcı tarafından sağlanan video bağlantıları Türkiye dışındaki sunuculara aktarılabilir.

Bu tür veri aktarımları, kullanılan üçüncü taraf hizmetlerin teknik altyapısı ve yürürlükteki veri koruma mevzuatı çerçevesinde gerçekleştirilir.

Kullanıcılar, üçüncü taraf hizmetlerin kendi gizlilik politikalarını da incelemelidir.

---

# 26. KVKK KAPSAMINDA HAKLAR

6698 sayılı Kişisel Verilerin Korunması Kanunu kapsamında, uygulanabilir olduğu ölçüde ilgili kişilerin çeşitli hakları bulunmaktadır.

Bunlar arasında:

* Kişisel verilerin işlenip işlenmediğini öğrenme,
* İşlenen kişisel veriler hakkında bilgi talep etme,
* İşlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme,
* Verilerin aktarıldığı üçüncü kişileri bilme,
* Eksik veya yanlış verilerin düzeltilmesini isteme,
* Kanuni şartlar çerçevesinde verilerin silinmesini veya yok edilmesini isteme,
* İşlenen verilerin otomatik sistemler aracılığıyla analiz edilmesi sonucunda aleyhe bir sonucun ortaya çıkmasına itiraz etme,
* Kanunun öngördüğü diğer hakları kullanma

hakları bulunabilir.

Bu hakların kullanılmasına ilişkin talepler aşağıdaki iletişim adresine iletilebilir:

**E-posta:** noovalaunch@gmail.com

Talepler yürürlükteki mevzuat kapsamında değerlendirilir ve uygulanabilir olduğu ölçüde cevaplandırılır.

6698 sayılı Kanun kişisel verilerin işlenmesine ilişkin veri sorumlularının yükümlülüklerini düzenlemektedir.

---

# 27. GDPR VE AVRUPA KULLANICILARI

Uygulama Avrupa Ekonomik Alanı veya Birleşik Krallık gibi veri koruma mevzuatlarının uygulandığı bölgelerde kullanılabilir.

Bu bölgelerde kullanıcıların kişisel verilerinin işlenmesi, uygulanabilir veri koruma mevzuatına tabi olabilir.

Özellikle reklam hizmetleri bakımından Google'ın consent mekanizmaları ve ilgili bölgesel gereklilikler dikkate alınmalıdır.

Kullanıcılar kişisel verilerinin işlenmesiyle ilgili taleplerini:

**noovalaunch@gmail.com**

adresine iletebilir.

Üçüncü taraf reklam sağlayıcılarının veri işleme uygulamaları kendi gizlilik politikaları doğrultusundadır.

---

# 28. ÇOCUKLARIN GİZLİLİĞİ

T-Downloader çocuklara yönelik özel olarak tasarlanmış bir uygulama değildir.

Uygulama hedef kitle olarak 13 yaş ve üzerindeki genel kullanıcıları hedeflemektedir.

Geliştirici tarafından çocuklardan bilerek kişisel veri toplanması amaçlanmamaktadır.

Bir ebeveyn veya yasal temsilci, bir çocuğun uygulama aracılığıyla bize kişisel veri sağladığını düşünüyorsa **noovalaunch@gmail.com** adresinden bizimle iletişime geçebilir.

---

# 29. TELİF HAKLARI VE İÇERİK KULLANIMI

T-Downloader, üçüncü taraf platformlarda bulunan içeriklerin sahibi değildir.

Video, fotoğraf, ses, müzik, görüntü, marka ve diğer içeriklere ilişkin telif, fikri mülkiyet, kişilik veya diğer haklar ilgili hak sahiplerine ait olabilir.

Uygulamanın bir içeriği teknik olarak indirebilmesi, kullanıcıya o içeriğin telif hakkını veya kullanım hakkını vermez.

Kullanıcılar yalnızca:

* Kendilerine ait olan,
* İndirme ve kullanma konusunda gerekli izne sahip oldukları,
* İndirilmesine ve kullanılmasına hukuken izin verilen

içerikleri indirmeli ve kullanmalıdır.

İndirilen içeriklerin izinsiz çoğaltılması, dağıtılması, ticari amaçla kullanılması, yeniden yayınlanması veya üçüncü kişilerin haklarını ihlal edecek şekilde kullanılması kullanıcının sorumluluğundadır.

T-Downloader, kullanıcıların telif hakkı ihlal etmesini teşvik etmek amacıyla tasarlanmamıştır.

---

# 30. TİKTOK İLE RESMİ BAĞLANTISIZLIK

T-Downloader:

* TikTok'un resmi uygulaması değildir.
* ByteDance Ltd. tarafından geliştirilmemiştir.
* TikTok veya ByteDance tarafından onaylanmış değildir.
* TikTok veya ByteDance tarafından desteklenmemektedir.
* TikTok veya ByteDance ile resmi bir ortaklığı bulunmamaktadır.

"TikTok" adı ve ilgili marka unsurları ilgili hak sahiplerine aittir.

Uygulamanın TikTok ile resmi bir bağlantısı olduğu izlenimi oluşturulması amaçlanmamaktadır.

---

# 31. KULLANICI TARAFINDAN BAŞLATILAN İŞLEMLER

İndirme işlemleri kullanıcının açık eylemiyle başlatılır.

Uygulama, kullanıcıdan bağımsız olarak arka planda üçüncü taraf içerikleri otomatik olarak indirmeyi amaçlamaz.

Kullanıcı hangi bağlantıyı işleme koyacağını ve hangi medyayı cihazına kaydedeceğini kendisi belirler.

---

# 32. GÜVENLİK

Kullanıcı bilgilerinin yetkisiz erişime, kayba veya kötüye kullanıma karşı korunması için makul teknik önlemler alınmaya çalışılmaktadır.

Uygulama geliştirici tarafından işletilen merkezi bir kullanıcı veritabanı barındırmadığından kullanıcı hesabı veya indirme geçmişi gibi merkezi kullanıcı kayıtları tutulmamaktadır.

Bununla birlikte internet üzerinden yapılan hiçbir veri aktarımının veya elektronik depolama yönteminin mutlak şekilde güvenli olduğu garanti edilemez.

Üçüncü taraf hizmetlerin güvenliği ve veri işleme uygulamaları ilgili sağlayıcıların sorumluluğundadır.

---

# 33. ÜÇÜNCÜ TARAF HİZMETLERİN SORUMLULUĞU

Uygulamanın çalışması için kullanılan üçüncü taraf hizmetlerin:

* Veri işleme,
* Veri saklama,
* Sunucu güvenliği,
* IP loglama,
* Çerez kullanımı,
* Reklam teknolojileri,
* İçerik işleme

uygulamaları ilgili hizmet sağlayıcıların kendi politikalarına tabidir.

Bu hizmetlerin politikalarında meydana gelebilecek değişikliklerden geliştirici doğrudan sorumlu değildir.

---

# 34. DESTEK E-POSTASI

Kullanıcılar uygulama içindeki destek bağlantısı aracılığıyla bizimle iletişime geçebilir.

Destek talebi oluşturulduğunda kullanıcının kendi e-posta uygulaması açılır.

Kullanıcı tarafından gönderilen e-postada aşağıdaki teknik bilgiler otomatik olarak yer alabilir:

* Uygulama sürümü,
* Cihaz modeli,
* Android sürümü.

Bu bilgiler yalnızca destek talebinin değerlendirilmesi ve teknik sorunun anlaşılması amacıyla kullanılabilir.

Kullanıcı, destek e-postası aracılığıyla kendi isteğiyle başka kişisel bilgiler gönderirse, bu bilgiler de destek talebinin değerlendirilmesi amacıyla işlenebilir.

---

# 35. GİZLİLİK POLİTİKASINDA DEĞİŞİKLİKLER

Bu Gizlilik Politikası uygulamanın özellikleri, kullanılan üçüncü taraf hizmetler, yürürlükteki mevzuat veya veri işleme uygulamalarındaki değişikliklere bağlı olarak güncellenebilir.

Önemli değişiklikler yapılması halinde güncellenmiş politika uygulamanın resmi gizlilik politikası sayfasında yayımlanacaktır.

Politikanın üst kısmındaki "Son Güncelleme Tarihi" güncellenecektir.

---

# 36. İLETİŞİM

Bu Gizlilik Politikası, kişisel veriler veya uygulamanın veri işleme faaliyetleri hakkında sorularınız varsa aşağıdaki iletişim adresinden bize ulaşabilirsiniz:

**Geliştirici:** Muhammed Ceylan

**E-posta:** noovalaunch@gmail.com

**Uygulama:** T-Downloader

**Son Güncelleme:** 12 Ağustos 2026
