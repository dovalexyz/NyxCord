<div align="center">

[English (US)](../../README.md) · [Português (Brasil)](../../README.pt-BR.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Türkçe** · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord logosu" width="180">

# NyxCord

**Discord senin tarzında: cam kapsüller, mor neon ve her yerde animasyon — gerçekten hafif.**

[![Sürüm 0.8](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 geliştiriliyor](https://img.shields.io/badge/0.9-geli%C5%9Ftiriliyor-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![PolyForm Noncommercial lisansı](https://img.shields.io/badge/lisans-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Hafif RAM](https://img.shields.io/badge/RAM-onlarca%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Rust ile yazılmış yerel bir Discord istemcisi; hafif, hızlı ve kendi tasarımına sahip:
cam kapsüller, yuvarlatılmış köşeler, özelleştirilebilir neon ve her yerde
animasyon — bilgisayara yük olmadan. Boştayken NyxCord neredeyse hiç
işlemci kullanmaz ve onlarca MB RAM seviyesinde kalır.

> Kaynak kodu yakında bu depoda yayınlanacak. Şimdilik
> bu sayfa NyxCord'un şimdiden sahip olduklarını belgeliyor.

## Önemli uyarı

NyxCord **resmi olmayan** bir istemcidir ve Discord Inc. ile hiçbir bağlantısı yoktur.
Resmi olmayan istemcileri kullanmak Discord Hizmet Şartları'nı ihlal edebilir
ve hesabın kısıtlanmasına veya yasaklanmasına yol açabilir. Kendi
sorumluluğunuzda kullanın.

Proje ücretsiz ve ticari değildir (bkz. [lisans](../../LICENSE)).
Nitro gibi ücretli Discord özellikleri Discord tarafından satılmaya devam eder:
herhangi bir satın alma düğmesi resmi siteye götürür, NyxCord içinde
hiçbir ücret alınmaz.

## NyxCord'da neler var

### Tasarım ve kişiselleştirme

- Blur'lu **cam kapsüllerden** oluşan kendi arayüzü, üstte yatay sunucular ve
  **tarayıcı tarzı sekmeler** (her sekmede simge, başlık ve X,
  yeni sekme açmak için "+" düğmesi).
- **Estilo iOS 28**: arayüzün cam seçeneği, düzenden ayrıdır.
- İstemcinin tamamına uygulanan beyaz, gri, koyu, Onyx ve Violet temaları,
  renkli temalar ve 10 renge kadar küçük toplarla, çapraz, dikey veya yatay
  yönlü gradyanla ve gerçek maksimum renkle (siyah gerçekten `#000`) **özel tema oluşturucu**.
- Ayarlar ve ana ekran için ayrı **arka plan resmi**
  (8K'ya kadar kabul eder, önerilen maksimumun 4K olduğu uyarısıyla).
- Kapsül rengi temadan otomatik veya elle, kenarlarda renk, RGB modu ve
  %0 ile %200 arası güçle **neon**, Card ve Pop-Up için ayrı şeffaflık
  ve kartlarda ve kapsüllerde ayarlanabilir bulanıklık.
- Her değerde her şeyi hizalı tutan ayarlanabilir kapsül kenar boşluğu.
- Yaklaşık 10 sunucu simgesi şekli ve **66 uygulama simgesi varyantı**
  (varsayılan, renkler, ülke bayrakları, emojiler ve daha fazlası).
- **Özel yazı tipleri**: Windows yazı tipleri ve yazı tipi dosyası içe aktarma,
  ayrıca özel metin rengi.
- Cam kapsül pop-up'lar, temayı izleyen kaydırma çubuğu, çok yuvarlak metin kutusu
  ve okunmuş ile okunmamış kanal arasında net kontrast.
- Discord'un resmi giriş sayfasının üzerinde kendi koyu mor görünümüyle giriş
  (form, QR, captcha ve MFA bozulmadan).
- Görünümü ve düzeni dosyaya kaydedip yükleme, tarzınızı başka bir bilgisayara taşımak için.

### Düzen düzenleyici ("Düzenleri taşı")

- Herhangi bir kapsülü veya kartı seçin ve o parçayı canlı olarak taşıyın, yeniden boyutlandırın ve rengini değiştirin;
  düzenleme paneli ekranın ortasındadır.
- Taşıma, çizimi **ve** tıklanabilir alanı birlikte taşır; parça doğru
  orana sabitlenir ve yakınlaştırma veya kenar boşluğu değiştiğinde kaybolmaz.
- Ana ekran, Ayarlar, profil, sunucu ve ana pop-up'lar için geçerlidir. Kısayol: `Ctrl+Shift+L`.

### Hareket ve animasyon

- Pencerelerde ve kapsüllerde compiz tarzı **wobbly** efekti, kendi açma/kapatmasıyla.
- Hızlı tıklamalarda bile akıcı kalan, yumuşak ekran, sekme ve hesap değiştirme
  animasyonları.
- Her şeyi kuru tercih edenler için tüm animasyonları kaldırma seçeneği.

### Günlük işlevler

- **Sınırsız favoriler** ("Favori sınırını kır" seçeneği, yalnızca yerel):
  kişileri, kanalları ve aramaları sabitleyin; sabitlenmiş bir DM listede yukarı ve aşağı çıkabilir.
- Kendi kapsülünde **hızlı hesap değiştirme**, üzerinde kaydırarak bile,
  diğer hesapların DM ve bahsetme bildirim kartıyla.
- Gönderilen mesajlar **sağda**, mesajlaşma tarzında; fotoğraf, nick, sunucu etiketi ve
  saat hizalı (Görünüm'de açma/kapatma).
- Sohbette aşağı ok, gönderdiğiniz son mesajı geri getirir.
- Tek tıklamayla sunucuyu sessize alma, sol tıklamada doğrudan Sunucu Ayarları
  ve NyxCord düzeninde gelen kutusu.
- Tıklayınca "bloop" sesi, özel ses içe aktarmayla.
- Basit mod ve nerd moduyla yeniden tasarlanmış **işlem görüntüleyici**.
- Geliştirici'de uygulama test modu (ID'yi yapıştırın ve onaylayın).
- Logoya çok tıklayanlar veya doğru kelimeyi yazanlar için gizli easter egg'ler.

### Ses ve mesajlar

- **Yerel Fake Voice**: Fake Mute ve Fake Deafen birlikte ve mikrofon ile
  kulaklık pop-up'larında senkronize, Ayarlar'da eğitim ve isteğe bağlı
  kısayolla.
- **Fake Message**: bir mesajın görünümünü yalnızca kendi ekranınızda düzenleyin, Discord'a
  hiçbir şey göndermeden.

### Music Workspace

- Discord'u sola kaydıran ve müzik çalışma alanını sağdan getiren müzik düğmesi;
  kalıcı mini oynatıcıyla ve durumu korunarak.
- İstemcinin içinde hafif YouTube: Google girişi, Ana Sayfa, arama, abonelikler,
  geçmiş ve kitaplık, varsayılan olarak 720p, tüketim uyarısıyla 1080p ve
  hafif kalmak için yalnızca ses modu.

### Diller

- Yeni işlevler aynı sürümde **uygulamanın tüm dillerine** çevrilmiş olarak doğar,
  hesapta ayarlanan dili izleyerek. Brezilya Portekizcesi
  projenin kaynak dilidir.

## Sürüm geçmişi

- **0.2** — NyxCord doğar: kendi adı, logosu ve çalıştırılabilir dosyası, tarayıcı tarzı
  sekmeler, yatay sunucular, Violet teması ve yerel rozetler.
- **0.3** — Ayarlar'da cam ve kapsüller halinde NyxCord düzeni.
- **0.4** — Temalar, arka plan resmi, ayarlanabilir blur ve neon, hap şeklinde metin kutusu,
  kapsül pop-up'lar ve renkli tema oluşturucu.
- **0.5** — Ayrı arka planlar, varsayılan 14px kenar boşluğu, üç kapsülde Arkadaşlar,
  kapsül rengi ve gradyanı, sunucu simgesi şekilleri, RGB neon, hızlı hesap
  değiştirme ve sınırsız yerel favoriler.
- **0.6** — Düzen düzenleyici, özel temada tam renk, Yapıştır düğmesi, gelen kutusu,
  yuvarlatılmış başlıklar, okunmuş kanal kontrastı ve işlem görüntüleyici.
- **0.7** — Yerel Fake Voice, Fake Message, özel yazı tipleri, özel metin rengi,
  66 uygulama simgesi varyantı, %0 ile %200 arası neon gücü ve ayrı Card ve
  Pop-Up şeffaflıkları.
- **0.8** — Tüm neonlarda RGB neon, neonun önünde bildirim noktası,
  yuvarlatılmış sunucu başlığı, YouTube'lu Music Workspace, tıklayınca bloop,
  görünüm ve düzeni kaydetme/yükleme, sağda mesajlar,
  diğer hesap bildirimleri, 202 ülke ve bölgenin bayrak simgeleri,
  camın "Estilo iOS 28" olarak yeniden adlandırılması ve wobbly animasyonu.

## Geliştiriliyor: 0.9

Şimdiye kadarki en büyük güncelleme inşa ediliyor:

- Yalnızca NyxCord düzeni, **tüm ekranlar yeniden tasarlanmış** — en küçükleri bile —
  ve tutarlı yerler ve başlıklarla yeniden düzenlenmiş Ayarlar.
- Kesinlikle her şeyde animasyon: düğmeler, hover, kategoriler, pop-up'lar,
  sessize alma/sesini açma, profil — hiçbir kuru geçiş yok, boştaki tüketim
  sıfıra yakın tutularak.
- Yeniden tasarlanmış ve yalnızca YouTube'lu Music Workspace.
- Avatar önbelleği düzeltmeleri, sunucu ve sekme değiştirirken crossfade,
  her zaman siyah özel başlık çubuğu ve yeni tasarımla uyumlu düzen düzenleyici.

## Lisans

**PolyForm Noncommercial License 1.0.0** altında dağıtılır — ticari olmayan amaçlarla
kullanım, değiştirme ve paylaşım serbesttir, [lisansın](../../LICENSE) bildirimleri korunarak.
Satmak veya para kazanmak için kullanmak yasaktır.

## Bağlantılar

- **Hub do DoVale** — Pedro'nun kişisel sitesi: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — @dovalexyz kanalı: https://www.youtube.com/@dovalexyz
- **GitHub** — oluşturucunun profili: https://github.com/dovalexyz
