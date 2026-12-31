<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **0.12.1 sürümü hakkında duyuru** — 0.12.1 sürümündeki bir sorunu araştırıyoruz. Şimdilik 0.12.1'i indirmeyin veya kullanmayın. **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) ve daha eski sürümlerin indirmeleri geri döndü**. 0.11.0'ı kurduktan sonra **Ayarlar > Hakkında** bölümünde **Otomatik güncelle** seçeneğini kapatın.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Türkçe** · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord logosu" width="180">

# NyxCord

**Discord senin tarzında: cam kapsüller, mor neon ve her yerde animasyon — gerçekten hafif.**

[![Sürüm 0.11.0](https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![PolyForm Noncommercial lisansı](https://img.shields.io/badge/lisans-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Hafif RAM](https://img.shields.io/badge/RAM-onlarca%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Performans bildirimi**
>
> NyxCord’un mevcut sürümü, **rust-glass** gerçek cam efektleri nedeniyle biraz daha ağır olabilir; ancak yine de orijinal Discord’dan daha hafiftir. Yakında —çok uzun sürmeyecek— performansı her şeyin önünde tutanlar için olabildiğince optimize edilmiş **NyxCord Lite** sürümünü yayınlayacağız. Daha az güzel ve şık olacak, ancak mümkün olan en hafif şekilde çalışmak üzere tasarlanacak.

## 📸 Önizlemeler

🎨 **Kendi tarzına göre kişiselleştir: tema, renkler ve arayüz tamamen sana kalmış.**

<div align="center">

<h3>Ana ekran</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Ana ekran" width="100%">

<h3>Sunucu</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Sunucu" width="100%">

<h3>Ayarlar</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Ayarlar" width="100%">

<h3>3D Gezegen</h3>

<p><em>🌍 Sunucuların, fareyle döndürdüğün bir 3D gezegenin yörüngesinde — bir sunucuya tıkla ve yeni mesajlı kanalları gör.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D Gezegen" width="100%">

<h3>Tema Mağazası</h3>

<p><em>🎨 Tema Mağazası: bir görünüm seç ve tek tıkla anında uygula — NyxCord'un tamamı yüz değiştirir.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Tema Mağazası" width="100%">

<h3>Varsayılan Tema Örneği</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Varsayılan Tema Örneği" width="100%">

</div>

---


Rust ile yazılmış yerel bir Discord istemcisi; hafif, hızlı ve kendi tasarımına sahip:
cam kapsüller, yuvarlatılmış köşeler, özelleştirilebilir neon ve her yerde
animasyon — bilgisayara yük olmadan. Boştayken NyxCord neredeyse hiç
işlemci kullanmaz ve onlarca MB RAM seviyesinde kalır.

> Kaynak kodu yakında bu depoda yayınlanacak. Şimdilik
> bu sayfa NyxCord'un şimdiden sahip olduklarını belgeliyor.

> 🪟 **Windows 10/11 şimdilik**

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
- Kapsül rengi temadan otomatik veya manuel, renk, RGB modu ve %0 ila %200 arası güçle **kenarlarda neon** ve sadeleştirilmiş saydamlık ve bulanıklık: yalnızca üç denetim — Saydamlık, Arka plan bulanıklığı ve Kapsül kenar boşluğu.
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
- **0.9.1** — Tamamen yeni arayüz, Rich Presence paneli, uygulama içi güncellemeler ve 32 dilde yükleyici.
- **0.10.0** — Music Workspace tamamen kaldırıldı (müzik ayrı **NyxSong** uygulamasına taşınıyor, yakında); sohbet artık yukarı zıplamıyor ve donmuyor; kişiselleştirmeler artık doğru kaydediliyor; yenilik açılır pencereleri yalnızca bir kez görünüyor; sadeleştirilmiş saydamlık ve bulanıklık (üç denetim); bağımsız çalıştırılabilir dosyayı indiren isteğe bağlı otomatik güncellemeler (Hakkında bölümünde anahtar); Windows ile başlat.
- **0.12.1** — Etkinlik müzik çaları (ileri/geri sarma, sonraki/önceki, duraklatma ve bağlantıyı kopyalama); bahsetmeler için **Önemli** baloncuğu; konuşma zaman çizelgesi ve medyası; sunucularınızın yörüngede olduğu **3D Gezegen**; anında uygulanan **tema mağazası**; eklerde fotoğraf düzenleyici; resmi logolu özel etkinlik ve ID olmadan Test modu; düzeni yalnızca seçilen adla kaydetme; boş sohbet, yanıtlarken çökme, temalarda sabit mor ve doğrudan kalıcı sessize alma düzeltildi; kapsül karta dönüştü.
- **0.11.0** — Etkinlik müzik çaları (ileri/geri sarma, sonraki/önceki, duraklatma ve bağlantıyı kopyalama); bahsetmeler için **Önemli** baloncuğu; konuşma zaman çizelgesi ve medyası; sunucularınızın yörüngede olduğu **3D Gezegen**; anında uygulanan **tema mağazası**; eklerde fotoğraf düzenleyici; resmi logolu özel etkinlik ve ID olmadan Test modu; düzeni yalnızca seçilen adla kaydetme; boş sohbet, yanıtlarken çökme, temalarda sabit mor ve doğrudan kalıcı sessize alma düzeltildi; kapsül karta dönüştü.

## Lisans

**PolyForm Noncommercial License 1.0.0** altında dağıtılır — ticari olmayan amaçlarla
kullanım, değiştirme ve paylaşım serbesttir, [lisansın](../../LICENSE) bildirimleri korunarak.
Satmak veya para kazanmak için kullanmak yasaktır.

## Bağlantılar

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC