# WiseApp

**Knight Online ve Rise Online World oyuncuları için Windows masaüstü yardımcısı.**
Etkinlik ve boss sayaçları, karakter takibi, farm ve pazar araçları, Twitch yayıncıları ve daha fazlası tek uygulamada. Türkçe, ücretsiz ve verilerin yalnızca kendi bilgisayarında.

### [⬇ En son sürümü indir](https://github.com/ardacck100-rgb/koc-releases/releases/latest)

Açılan sayfada **Assets** altındaki `WiseApp_..._x64-setup.exe` dosyasını indirip çalıştır.

![Ana Sayfa](docs/ana-sayfa.png)

## Neler yapabilir?

Üst çubuktan **Knight Online** ya da **Rise Online World** seçilir; her oyunun sayfaları ve verileri ayrıdır.

**Knight Online**
- **Savaş Takvimi ve Boss Sayacı:** Chaos, BDW, Juraid, Bifrost, Lunar War ve diğerleri Türkiye saatiyle; başlamadan önce bildirim ve sesli uyarı.
- **Farm ve Yatırım Rehberi:** Seviyene ve sınıfına göre farm noktaları, baskın riski, saatlik kazancın güncel GB kuruyla TL karşılığı; her önerinin kaynağı yanında.
- **Farm Planlayıcı, Upgrade Simülatörü, Hesaplayıcılar:** Kendi ölçtüğün sayılarla noktaları karşılaştır, yükseltme maliyetini ve kendi tuttuğun oranları gör.
- **Npoint hesabı:** Power Up Store'daki bir eşya kaç liraya geliyor, aynısını pazardan Noah ile almak daha mı ucuz; aldığın paketi bir kez yazman yeter.
- **GB Fiyatları ve İlan Pazarı:** KnightPin'in canlı GB fiyatları, fiyat alarmları, ilanları tek yerde karşılaştırma.
- **Veritabanı:** Moblar ve droplar, dünya haritası, görevler, NPC'ler, eşyalar.
- **Eski Sunucular:** Yalnızca Zero, Dryads, Destan, Minark ve Oreads'te olan içerikler (Krowaz, Juraid, Bifrost, Draki Kulesi ve diğerleri). Atlas, Oracle, Luna ya da Carnac'taysan sende neyin olmadığını gösterir; NTTGame bir şeyi açınca kendin işaretlersin, takvim de ona göre değişir.
- **Pet ve Madencilik:** Pet nasıl alınır, beslenir ve hangi seviyede hangi skilli açar; kazmalar, maden NPC'leri ve madenle yapılan EXP görevleri; balık tutma.

**Rise Online World**
- **Rise Rehberi:** Zindanlar (seviye ve hak bilgileri), meslekler ve Grandmaster hesabı, resmi rehberlere bağlantılar.
- **Sıralamalar:** Resmi sıralamalarda karakterini ve klanını takip et; sıra değişince haber al.
- **Zindan günlüğü:** Koşularını yaz, kendi drop oranlarını gör. Zindan hakları 12:00 sıfırlamasıyla hatırlatılır.
- **Moblar ve Eşyalar:** 214 mob ve 961 eşya; Narun Tower katları, harita yaratıkları, üretim tarifleri ve malzemeleri, Holy ve Red Dragon silahları. Her eşyada onu düşüren moblar ve nereden çıktığı yazar.
- **Etkinlikler:** Crystal Fortress War, Blood Valley, iki haftada bir olan Castle Defence War ve Titan's Arena dahil.
- **Party, Farm Planlayıcı ve Hesaplayıcılar:** Rise sınıflarına göre partide eksik kalan işler, seviyene uygun haritalar ve oradaki yaratıklar, seviye ve Battle Point hesabı.

**İkisinde de**
- **Karakterler, Hedefler, Macera Günlüğü:** Seviye, para ve puan geçmişi; hedefe kalan tahmini süre.
- **Oyun algılama:** Oyun açılınca oturum kendiliğinden başlar.
- **Overlay ve hızlı kayıt:** Oyunun üstünde sayaçlar (Ctrl+Shift+O), oyundayken drop ve satış kaydı (Ctrl+Shift+D).
- **Yayıncılar:** Twitch'te o oyunu oynayan yayıncılar; yayını uygulamanın içinde izle, takip ettiğin biri yayına başlayınca haber al.
- **Klan:** Üyeler, savaşlar ve bir gecenin droplarını paylara göre bölen Pay dağıtımı.
- **Pazar Takibi:** Alış satış fiyatlarını kaydet, alarm kur. Toplu ekle ile bir fiyat listesini yapıştırıp hepsini birden kaydedebilirsin.
- **Oyun Kuralları:** İki oyunun resmi kuralları ve ceza basamakları kısa özet olarak, aranabilir, resmi sayfalara bağlantıyla.
- **Telefon görünümü:** Sayaçlar ve süreler evdeki ağda telefonunda.
- **Otomatik güncelleme:** Yeni sürüm çıkınca uygulama kendini günceller.

| Farm ve Yatırım Rehberi | Rise Rehberi |
|---|---|
| ![Farm ve Yatırım Rehberi](docs/farm-rehberi.png) | ![Rise Rehberi](docs/rise-rehberi.png) |

![Savaş Takvimi](docs/takvim.png)

## Kurulum

1. [Son sürüm sayfasından](https://github.com/ardacck100-rgb/koc-releases/releases/latest) `WiseApp_..._x64-setup.exe` dosyasını indir.
2. Çalıştır. Windows "Windows bilgisayarınızı korudu" uyarısı gösterirse **Ek bilgi → Yine de çalıştır**'a bas. Uygulama ücretli bir kod imzalama sertifikasıyla imzalanmadığı için bu uyarı çıkıyor.
3. Kurulum bitince WiseApp açılır. Sonraki sürümler kendiliğinden gelir.

**Gereken:** Windows 10 ya da 11, 64 bit.

**Twitch yayıncıları için:** Ücretsiz bir Twitch uygulaması oluşturup Client ID ve Secret almalısın. Nasıl yapılacağı Yayıncılar sayfasında adım adım yazıyor.

## Gizlilik

- Bütün verilerin (karakterler, notlar, kayıtlar) yalnızca bilgisayarında, uygulamanın kendi veritabanında durur. Hesap açman gerekmez; hiçbir şey bir sunucuya gönderilmez.
- Uygulama yalnızca şu yerlere bağlanır: GB fiyatları için KnightPin'in herkese açık API'si, yama notları için NTTGame ve riseonlineworld.com, güncellemeler için bu sayfa. Twitch'e yalnızca sen bilgilerini girersen bağlanır.
- Oyun dosyalarına dokunmaz, oyunun içine bir şey eklemez; oyunu yalnızca açık olup olmadığını görmek için tanır.

## Kaynaklar ve teşekkür

WiseApp'teki bilgiler aşağıdaki sitelerden derlendi. Uygulamada her kayıt kaynağını ve tarihini gösterir; yayıncının açıklamadığı değerler (drop oranları, eşya ve mob statları gibi) boş bırakılır, uydurulmaz.

**Knight Online**
- [NTTGame Türkiye](https://www.nttgame.com/knight/tr): yama notları, mevsimlik etkinlikler, yeni sunucu özellikleri (Eski Sunucular sayfası), Davranış Kuralları (Oyun Kuralları sayfası), premium paketlerinin Npoint fiyatları.
- [korehberi.com](https://korehberi.com): moblar, spawn noktaları, boss süreleri, görevler, pet rehberi. Eşyalar, takılar ve cospre: [wiki.korehberi.com](https://wiki.korehberi.com).
- [knightonlinerehber.net](https://knightonlinerehber.net): EXP tablosu, NPC'ler ve koordinatlar, silah tabloları, sınıf ve skill rehberleri, takı basma, madencilik ve balık tutma, Krowaz ve sunucu farkları.
- [KnightPin](https://knightpin.com): canlı GB fiyatları (herkese açık API) ve İlan Pazarı'ndaki ilanlar (sitenin izniyle).
- Upgrade oranları: gamesfrm.com, worldofknight.org ve knightpin.com; resmi değiller, uygulamada hangisinin kullanılacağını sen seçersin.
- Etkinlik saatleri ve farm önerileri: Türkçe topluluk rehberleri, her öneri uygulamada kaynağıyla.

**Rise Online World**
- [riseonlineworld.com](https://www.riseonlineworld.com): etkinlik takvimi, yaratık listesi, yama notları ve duyurular, sıralamalar, Oyun Kuralları ve Ceza Sistemi.
- [Resmi forum](https://forum.riseonlineworld.com): eşya listeleri, boss ve zindan rehberleri, skill ve build rehberleri, meslek rehberleri.
- [riserehberi.com](https://riserehberi.com/rise-online): görevler, meslekler ve tarifler, haritalar, takı setleri, sınıf rehberleri, Narun Tower ile Rise mob ve eşya listesi. **Site sahibinin izniyle kullanılıyor; teşekkürler!**
- [Sonteklif](https://sonteklif.com): İlan Pazarı'ndaki ilanlar (sitenin izniyle).

**Diğer**
- [Twitch](https://www.twitch.tv): Yayıncılar sayfası, senin oluşturduğun Twitch uygulamasıyla.

Bilgilerini paylaşmamıza izin veren site sahiplerine ve rehberleri yazan oyunculara teşekkürler.

WiseApp bağımsız bir hayran projesidir; NTTGame, Knight Online ya da Rise Online World ile bir bağlantısı yoktur. Oyun adları ve içerikleri sahiplerine aittir.

## Sorun bildirmek

Bir hata bulursan ya da önerin varsa bu sayfadaki **Issues** sekmesinden yazabilirsin.
