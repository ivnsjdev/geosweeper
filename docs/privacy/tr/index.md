# GeoSweeper için Gizlilik Politikası

**Geçerlilik tarihi:** 7 Aralık 2026

**Son güncelleme:** 8 Aralık 2026

## Kısa versiyon

GeoSweeper hiçbir kişisel bilgiyi toplamaz, iletmez, satmaz veya paylaşmaz. Oynadığınız
her tahta, seçtiğiniz her ayar ve temizlediğiniz her ülke yalnızca cihazınızda
depolanır. Bize hiçbir şey gönderilmez ve zaten oluşturulacak bir hesap da yoktur.
GeoSweeper yalnızca üç durumda herhangi bir yere bağlanır: bir satın alma yaptığınızda
veya geri yüklediğinizde StoreKit'in Apple ile iletişim kurması, GeoSweeper'ın daha yeni
bir sürümü için App Store'un günde bir kez kontrol edilmesi ve uygulama içindeki bir
bağlantıdan bilerek açtığınız sayfalar (bu site, App Store veya Apple'ın kendi yasal
sayfaları). Üçü de aşağıda ele alınmıştır ve hiçbiri ilerlemenizi ya da sizi tanımlayan
herhangi bir tanımlayıcıyı taşımaz. GeoSweeper'ın gönderebileceği iki hatırlatıcı
cihazınızda zamanlanır ve hiçbir zaman bir sunucudan geçmez.

## Biz kimiz

GeoSweeper, Ivan Cayabyab tarafından geliştirilmiştir. Bu politika veya uygulamayla
ilgili sorular ivnsjdev@gmail.com adresine gönderilebilir.

## Uygulama neyi saklıyor ve nerede

Aşağıdaki her şey yalnızca cihazınızda, şu üç yerden birinde bulunur: `UserDefaults`
(küçük ayar değerleri), uygulamanın kendi Application Support klasöründeki JSON
dosyaları veya yerel SQLite veritabanları.

| Ne | Birincil depolama | Bize otomatik olarak gönderilir mi? |
|---|---|---|
| Görünüm ayarları — tahta teması, neon rengi, patlama efekti, patlama sesi, harita projeksiyonu (küre veya düz), harita zorluğu (Normal veya Expert), Infinite Tower zorluğu (Normal veya Expert), ses ve dokunsal geri bildirim açık/kapalı | `UserDefaults` | Hayır |
| Uygulama içinde seçtiğiniz dil | `UserDefaults` | Hayır |
| En son oynadığınız mod ve hangi karşılama ve nasıl oynanır ekranlarını zaten gördüğünüz | `UserDefaults` | Hayır |
| Her haritada en son başladığınız ülke; böylece **Continue** kısayolu sizi oraya geri götürebilir | `UserDefaults` | Hayır |
| Classic modunda en son seçtiğiniz tahta boyutu ve zorluk | `UserDefaults` | Hayır |
| Reverse Minesweeper ilerlemesi — hangi bulmacaları açtığınız, hangilerini çözdüğünüz ve en son hangisini açtığınız | `UserDefaults` | Hayır |
| Değerlendirme istemi kayıtları — GeoSweeper'ın iOS'tan yerel değerlendirme penceresini göstermesini istediği tarihler ve sonuncusunu hangi kilometre taşının tetiklediği | `UserDefaults` | Hayır |
| Güncelleme kontrolü kayıtları — GeoSweeper'ın App Store'u en son ne zaman kontrol ettiği, orada gördüğü en yeni sürüm numarası ve hangi güncelleme bildirimini zaten gördüğünüz veya gizlediğiniz | `UserDefaults` | Hayır |
| Ücretsiz deneme sayaçları — haritadaki 5 ücretsiz ülkenizden ve 5 ücretsiz Classic oyununuzdan kaçını kullandığınız | `UserDefaults` | Hayır |
| Ülke bazında kayıt — oynadığınız her ülke için galibiyetler, mağlubiyetler, en iyi süre ve kilidini ne zaman açtığınız; her harita için ayrı tutulur | Uygulamanın Application Support klasöründeki iki JSON dosyası: Expert için `progress.json` ve Normal için `progress-normal.json` | Hayır |
| Classic modu geçmişi — tamamlanan her Classic oyununun tahta boyutu, zorluğu, mayın sayısı, süresi ve galibiyet ya da mağlubiyetle bitip bitmediği | Uygulamanın Application Support klasöründeki bir JSON dosyası (`Classic/history.json`) | Hayır |
| Infinite Tower ilerlemesi — ulaştığınız sıra, kaydedilmiş görünümünüz ve hangi sıraları temizlediğiniz; her kule için ayrı tutulur | İki yerel SQLite veritabanı: Expert için `Tower/world.sqlite` ve Normal için `Tower/world-normal.sqlite` | Hayır |
| İzin verdiğiniz hatırlatıcılar — aşağıda açıklanan iki zamanlanmış bildirim | iOS'un kendi bildirim zamanlayıcısı, cihazınızda | Hayır |

Bunların hiçbiri biz dahil hiç kimseye iletilmez, satılmaz veya paylaşılmaz. StoreKit'in
kendi trafiği, güncelleme kontrolü ve dokunduğunuz harici bağlantılar (hepsi aşağıda)
bunların hiçbirini taşımaz. Bir iOS cihaz yedeklemesi, uygulamanın bütün olarak
yedeklenmesinin bir parçası olarak bu dosyaları içerebilir; bu yedekleme sizin veya iOS
tarafından başlatılır, asla GeoSweeper tarafından başlatılmaz ve bizde değil,
gönderdiğiniz yerde (iCloud veya bilgisayarınız) kalır.

## Hesap yok, oturum açma yok, bulut yok

GeoSweeper hiçbir zaman ad, e-posta adresi, telefon numarası, doğum tarihi veya başka
herhangi bir tanımlayıcı bilgi istemez; hesap olmadığı için oturum açacak hiçbir şey de
yoktur. İlerlemeniz iCloud, CloudKit veya başka herhangi bir hizmet aracılığıyla
eşitlenmez: yalnızca oynadığınız cihazda bulunur. Aynı ülkeyi ikinci bir cihazda
oynarsanız orada sıfırdan başlar, çünkü eşitlenecek bir sunucu kopyası hiçbir yerde
yoktur.

## Bilerek kalıcı olarak saklanmayanlar

Ortasında olduğunuz tahta — açtığınız her kare, koyduğunuz her bayrak — yalnızca siz
oynarken bellekte tutulur. Bu, haritada (Normal veya Expert), Classic modunda ve Reverse
Minesweeper'da geçerlidir; Reverse Minesweeper'da çözülmemiş bir bulmacaya
yerleştirdiğiniz mayınlar kaydedilmez. Oyunun ortasında uygulamayı kapatırsanız o tahta
kaybolur; hiçbir zaman diske yazılmaz ve yarım kalmış bir tahtaya devam etmek için
otomatik kayıt yoktur. Yalnızca *bitmiş* bir oyun (galibiyet veya mağlubiyet) ülke
bazında kaydı veya Classic geçmişini günceller ve yalnızca çözülmüş bir bulmaca, bir
Reverse Minesweeper bulmacasını çözülmüş olarak işaretler. Infinite Tower, tasarım
gereği tek istisnadır: bulunduğunuz sıra, yukarıda açıklandığı gibi her hamleden sonra
kaydedilir.

## Yerel değilmiş gibi görünen tek şey

Uygulamayı ilk başlattığınızda harita kendi ülkenizin yakınında açılır: ülkenizin
kendisinde ya da yakındaki küçük bir ülkede, böylece ilk tahta kısa sürer. Bu bilgi
GPS'ten, Wi-Fi'dan veya başka herhangi bir konum izleme biçiminden değil, cihazınızın
**bölge ayarından** (dilinize ve yerel ayarınıza bağlı ülke; iOS'un klavye ve takvim
seçmek için kullandığının aynısı) gelir. GeoSweeper konum erişimi istemez ve istese bile
koordinatlarınızı okuyamaz.

## Hatırlatıcılar

GeoSweeper'ı ilk açtığınızda, karşılama ekranında iOS uygulamanın size bildirim gönderip
gönderemeyeceğini sorar. GeoSweeper bunu yalnızca bu bir kez sorar ve hayır
diyebilirsiniz; uygulama her iki durumda da tamamen aynı şekilde çalışır. İzin
verirseniz GeoSweeper en fazla iki hatırlatıcı zamanlar: biri uygulamayı en son
açtığınızdan üç gün sonra, diğeri yedi gün sonra; her biri yerel saatinizle 19.00'da
gelir. Uygulamayı her açtığınızda ikisi de ileri ertelenir; bu yüzden oynamaya devam
eden biri hiçbirini görmez ve ikincisinden sonra başka hatırlatıcı gelmez.

Hatırlatıcılar yerel bildirimlerdir: bir sunucudan gönderilmez, cihazınızda doğrudan iOS
tarafından zamanlanır; GeoSweeper'ın anlık bildirim (push) hizmeti, cihaz belirteci ya
da size uygulamanın dışından herhangi bir şey gönderme yolu yoktur. Metinleri sabittir —
haritaya geri dönmeniz için kısa bir davet — ve ilerleme bilgisi ya da tanıtım amaçlı
herhangi bir şey içermez. Bunları istediğiniz zaman cihazınızda **Settings →
Notifications → GeoSweeper** üzerinden kapatabilirsiniz; uygulama bir daha sormaz.

## Güncelleme kontrolü

GeoSweeper'ı açtığınızda, en fazla günde bir kez, uygulama Apple'ın herkese açık App
Store arama hizmetine (`itunes.apple.com/lookup`) GeoSweeper'ın App Store'da şu anda
hangi sürümünün bulunduğunu sorar. İstek yalnızca GeoSweeper'ın herkes için aynı olan
kendi App Store kimliğini taşır — hesap yok, cihaz tanımlayıcısı yok, ilerleme yok ve
nasıl oynadığınıza dair hiçbir şey yok. Yanıt bir sürüm numarasıdır. Bu numara
kullandığınız sürümden daha yeniyse Settings düğmesinde bir nokta belirir ve
Settings'teki bir bildirim App Store sayfasına bir bağlantı sunar. Sürüm numarası
cihazınızda saklanır; böylece güncelledikten sonra bildirim kendiliğinden kaybolabilir.

İnternetteki her istekte olduğu gibi, Apple'ın sunucusu yanıt verirken cihazınızın IP
adresini görür. Bu, bizim tarafımızdan değil, Apple tarafından [Apple'ın Gizlilik
Politikası](https://www.apple.com/legal/privacy/) kapsamında işlenir: GeoSweeper IP
adresinizi hiçbir zaman almaz ve isteğin ulaşabileceği bir sunucumuz yoktur. Kontrol
başarısız olursa, örneğin çevrimdışı olduğunuz için, hiçbir şey olmaz ve uygulama daha
sonra yeniden dener.

## İzinler

GeoSweeper'ın istediği tek izin, yukarıda açıklanan iki hatırlatıcı için bildirim
gönderme iznidir. Hiçbir zaman kamera, fotoğraf arşivi, mikrofon, konum, kişiler,
takvim, sağlık verileri veya hareket verileri için izin istemez. Bu, uygulamanın
`Info.plist` dosyasıyla örtüşür: içinde tek bir kullanım açıklaması girişi yoktur, çünkü
bildirim izni bunu gerektirmez.

## Satın almalar

GeoSweeper'ı indirmek ücretsizdir ve dört modunun her birinin kendi ücretsiz denemesi
vardır. İlk 5 ülkeniz — iki haritadan herhangi birinde, Beginner dahil herhangi bir
seviyede — ücretsiz oynanabilir ve bir ülkeyi bir kez oynadığınızda, bu deneme bittikten
sonra bile her iki haritada da kalıcı olarak yeniden oynanabilir kalır. Classic modu da
aynı şekilde size 5 ücretsiz oyun verir. Infinite Tower, hem Normal kulede hem de
Expert kulede 5. sıraya kadar ücretsizdir. Reverse Minesweeper, 2 farklı bulmacayı
ücretsiz açmanıza izin verir ve açtığınız her bulmaca kalıcı olarak yeniden oynanabilir
kalır. Bu noktaların ötesinde, dört bağımsız satın alma ve bir paket vardır; hepsi tek
seferlik, tüketilmeyen, Apple'ın StoreKit'i aracılığıyla sunulan ve tamamen Apple
tarafından işlenen satın almalardır:

- **All Countries** — hem Normal hem de Expert haritasında 204 ülkenin tamamının
  kilidini kalıcı olarak açar.
- **Classic Lifetime** — 5 ücretsiz oyununuz bittikten sonra sınırsız Classic oyununun
  kilidini kalıcı olarak açar.
- **Infinite Tower Lifetime** — her iki kulede de 5. sıranın ötesine tırmanmanın
  kilidini kalıcı olarak açar.
- **Unlock Reverse** — her ülke için bir Reverse Minesweeper bulmacasının kilidini
  kalıcı olarak açar.
- **Unlock Everything** — yukarıdaki dördünü birden veren tek bir satın alma. Yalnızca
  bu dördünden hiçbirine sahip değilken sunulur.

Bunların hiçbiri yenilenmez ve GeoSweeper hiçbir türde abonelik sunmaz.

Her ödemeyi GeoSweeper değil Apple işler. Hiçbir kart numarası, fatura adresi veya Apple
Account kimlik bilgisi bize hiçbir zaman görünmez — StoreKit uygulamaya yalnızca bir
satın alma ekranı göstermek ve erişim vermek için gerekenleri söyler: gösterilecek fiyat
ve her ürüne şu anda sahip olup olmadığınız. Bu yanıtlar cihazınızda kalır;
GeoSweeper'ın kendine ait bir satın alma sunucusu yoktur ve bunları gönderecek bir yeri
yoktur. Satın alımları geri yüklemek, Apple'dan Apple Account'unuzun nelere sahip
olduğunu yeniden onaylamasını ister ve yanıtı yerel olarak uygular — yeni bir kayıt
oluşturmaz veya iletmez.

Satın almanın kendisini düzenleyen Apple'ın [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/) ve [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) belgelerine de
bakın.

## Destek iletişimi

ivnsjdev@gmail.com adresine e-posta gönderirseniz e-posta adresinizi, yazdıklarınızı ve
eklemeyi seçtiğiniz ekleri alırız. Bunları yalnızca size yanıt vermek ve yazdığınız
sorunu çözmek için kullanırız; hukuki dayanağımız, bizimle iletişime geçen kişilere
yanıt vermedeki meşru menfaatimizdir. Bu posta kutusu, Google LLC tarafından [Google'ın
Gizlilik Politikası](https://policies.google.com/privacy) kapsamında işlenen standart
bir Gmail hesabıdır ve kendi ülkenizin dışında bulunabilecek bir altyapıda barındırılır;
bu aktarımın burada açıklanmasının nedeni budur. Destek e-postalarını 24 aya kadar
saklar, ardından sileriz; aynı adrese yazarak belirli bir e-postayı daha önce silmemizi
istediğiniz zaman isteyebilirsiniz.

## Harici bağlantılar

GeoSweeper'ın satın alma ekranları bu sitenin kendi gizlilik politikasına ve Apple'ın
Standard EULA'sına bağlantı verir. Settings, App Store'un değerlendirme yazma sayfasına
ve bir güncelleme mevcut olduğunda GeoSweeper'ın App Store sayfasına bağlantı verebilir.
Bu bağlantıların hiçbirine kullanıcı verisi veya uygulamaya özgü bir tanımlayıcı
eklenmez — bunlar herkes için aynı olan düz URL'lerdir.

## Bahse girecek bir şey yok

GeoSweeper'da uygulama içi para birimi, ganimet, ödüllü çekiliş veya bir sonucun bahse
konduğu ya da üzerine iddiaya girildiği bir özellik yoktur. Her satın alma, içeriğe
kalıcı erişim için sabit ve önceden açıklanmış bir fiyattır; hiçbir şey kazanılamaz,
kaybedilemez veya kumara konu olamaz.

## Yapmadıklarımız

- Hiçbir türde analitik, çökme raporlama veya telemetri yok
- Reklam yok, reklam ağı yok ve reklam tanımlayıcısı yok
- Uygulamalar veya siteler arası izleme yok ve veri simsarı yok
- Hesap yok, oturum açma yok, parola yok
- Anlık bildirim (push) sunucusu yok — iki hatırlatıcı cihazınızda zamanlanır
- Kamera, fotoğraf arşivi, mikrofon, kişiler, kesin veya yaklaşık konum ya da sağlık
  verisi yok
- Verileriniz üzerinde makine öğrenimi modeli eğitimi yok
- Hiçbir türde üçüncü taraf SDK yok — bu uygulamadaki tek kod bizim kodumuzdur

Bu, GeoSweeper'ın App Store'da taşıdığı **Data Not Collected (veri toplanmıyor)**
etiketiyle örtüşür.

## Saklama ve silme

Uygulamayı silmek, cihazınızda depoladığı her dosyayı — ayarlar, her iki haritadaki ülke
bazında kaydınız, Classic geçmişi, Reverse Minesweeper ilerlemesi ve her iki Infinite
Tower tırmanışı — siler ve hâlâ zamanlanmış olan her hatırlatıcıyı iptal eder; bunu
anında ve tamamen yapar, çünkü bizim saklayacağımız ya da kendi tarafımızda sileceğimiz
bir sunucu kopyası hiçbir zaman olmadı. Silmeden önce alınmış bir iCloud cihaz
yedeklemesi hâlâ bir kopya içerebilir; bu yedekleme, cihazınızdaki **Settings → your
name → iCloud → Manage Account Storage** üzerinden tamamen sizin denetiminizdedir.
Destek e-postaları, yukarıda açıklandığı gibi ayrı olarak saklanır ve silinir.

## Haklarınız

GeoSweeper uygulama içi verilerinizin hiçbir kopyasını tutmadığından, GDPR, UK GDPR ve
CCPA/CPRA'nın tanımladığı erişim, düzeltme, dışa aktarma ve silme haklarını zaten
doğrudan kendi cihazınızda kullanırsınız — burada sizin adınıza sunabileceğimiz veya
silebileceğimiz bir kayıt yoktur. Bir şey tuttuğumuz tek yer bize gönderdiğiniz bir
destek e-postasıdır ve ivnsjdev@gmail.com adresine yazarak bunu görmeyi, düzeltmeyi veya
silmeyi istediğiniz zaman isteyebilirsiniz. Kişisel bilgileri bağlamlar arası
davranışsal reklamcılık için satmayız veya paylaşmayız ve hiçbir zaman da satmadık ya da
paylaşmadık. Verilerinizi yanlış işlediğimizi düşünüyorsanız yerel veri koruma
otoritenize şikâyette bulunma hakkına sahipsiniz.

## Çocuklar

GeoSweeper genel kitleye uygun bir yaş derecelendirmesine sahiptir ve özellikle
çocuklara yönelik değildir. 13 yaşın altındaki çocuklar dahil hiç kimseden bilerek
kişisel bilgi toplamayız ve uygulamada bunu yapabilecek hiçbir şey yoktur — sohbet yok,
paylaşım yok, sosyal özellik yok, reklam yok ve üçüncü bir tarafın bir çocuğa
ulaşabileceği bir hesap yok.

## Bu politikadaki değişiklikler

Bu politika değişirse en üstteki tarih de onunla birlikte değişir ve GeoSweeper'ın
verilerle yaptıklarındaki önemli bir değişiklik ayrıca o güncellemenin sürüm notlarında
belirtilir.

7 Aralık 2026 güncellemesi, iki isteğe bağlı hatırlatıcıyı ve günde bir kez yapılan
güncelleme kontrolünü ekler; ayrıca Reverse Minesweeper'ı, Normal ve Expert kulelerini
ve Unlock Everything paketini kapsar.

## İletişim

ivnsjdev@gmail.com
