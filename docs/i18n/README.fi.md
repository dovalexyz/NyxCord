<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Huomautus versiosta 0.12.1** — tutkimme version 0.12.1 ongelmaa. Älä lataa tai käytä versiota 0.12.1 toistaiseksi. **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) ja vanhempien versioiden lataukset ovat palanneet**. Kun olet asentanut 0.11.0:n, poista automaattiset päivitykset käytöstä kohdassa **Asetukset > Tietoja** sammuttamalla **Päivitä automaattisesti**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · **Suomi** · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logo" width="180">

# NyxCord

**Discord sinun tavallasi: lasikapseleita, violettia neonia ja animaatiota kaikkialla — todella kevyt.**

[![Versio 0.11.0](https://img.shields.io/badge/versio-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Lisenssi PolyForm Noncommercial](https://img.shields.io/badge/lisenssi-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Kevyt RAM](https://img.shields.io/badge/RAM-kymmeni%C3%A4%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Huomautus suorituskyvystä**
>
> NyxCordin nykyinen versio voi olla hieman raskaampi **rust-glass**-aidon lasiefektin vuoksi, mutta se on silti alkuperäistä Discordia kevyempi. Pian — eikä siinä kestä kauan — julkaisemme **NyxCord Liten**, mahdollisimman pitkälle optimoidun version niille, joille suorituskyky on tärkeintä. Se on vähemmän kaunis ja tyylikäs, mutta tehty toimimaan mahdollisimman kevyesti.

## 📸 Esikatselu

🎨 **Tee siitä omasi: mukauta teema, värit ja käyttöliittymä tyylisi mukaan.**

<div align="center">

<h3>Aloitusnäyttö</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Aloitusnäyttö" width="100%">

<h3>Palvelin</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Palvelin" width="100%">

<h3>Asetukset</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Asetukset" width="100%">

<h3>3D-planeetta</h3>

<p><em>🌍 Palvelimesi kiertävät 3D-planeettaa, jota pyörität hiirellä — klikkaa palvelinta ja näe kanavat, joissa on uusia viestejä.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D-planeetta" width="100%">

<h3>Teemakauppa</h3>

<p><em>🎨 Teemakauppa: valitse ulkoasu ja ota se käyttöön heti, yhdellä klikkauksella — koko NyxCord vaihtaa ilmettä.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Teemakauppa" width="100%">

<h3>Oletusteeman esimerkki</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Oletusteeman esimerkki" width="100%">

</div>

---


Natiivi Discord-asiakasohjelma, kirjoitettu Rustilla, kevyt, nopea ja
omalla designillaan: lasikapseleita, pyöristettyjä kulmia, muokattavaa
neonia ja animaatiota kaikkialla — muuttumatta taakaksi tietokoneelle.
Levossa NyxCord kuluttaa lähes lainkaan prosessoria ja pysyy kymmenissä
MB:ssa RAM-muistia.

> Lähdekoodi julkaistaan pian tässä repositoriossa. Toistaiseksi tämä sivu
> dokumentoi, mitä NyxCordissa jo on.

> 🪟 **Windows 10/11 toistaiseksi**

## Tärkeä varoitus

NyxCord on **epävirallinen** asiakasohjelma eikä sillä ole mitään yhteyttä
Discord Inc:iin. Epävirallisten asiakasohjelmien käyttö voi rikkoa
Discordin käyttöehtoja ja voi johtaa tilin rajoittamiseen tai
kieltoon. Käytä omalla vastuullasi.

Projekti on ilmainen ja ilman kaupallisia tarkoituksia (katso [lisenssi](../../LICENSE)).
Discordin maksullisia ominaisuuksia, kuten Nitroa, myy edelleen Discord:
jokainen ostonappi vie viralliselle sivustolle, NyxCordin sisällä ei
veloiteta mitään.

## Mitä NyxCordissa on

### Design ja mukautus

- Oma käyttöliittymä **lasikapseleissa** blurilla, palvelimet vaakasuunnassa
  ylhäällä ja **selaimen tyyliset välilehdet** (kuvake, otsikko ja X
  jokaisessa välilehdessä, "+"-napilla uuden avaamiseen).
- **Estilo iOS 28**: käyttöliittymän lasivaihtoehto, erillään asettelusta.
- Valkoiset, harmaat, tummat, Onyx- ja Violet-teemat koko
  asiakasohjelmassa, värikkäät teemat ja **oman teeman rakentaja** enintään
  10 värillä pienissä ympyröissä, liukuväri vinolla, pystysuoralla tai
  vaakasuoralla suunnalla ja aito maksimiväri (musta on todella `#000`).
- **Taustakuva** erikseen Asetuksille ja aloitusnäytölle (enintään 8K,
  varoituksella suositellusta 4K:n maksimista).
- Kapselien väri automaattisesti teemasta tai manuaalisesti, **neon reunoilla** värillä, RGB-tilalla ja voimakkuudella 0–200 % sekä yksinkertaistettu läpinäkyvyys ja sumennus: vain kolme säädintä — Läpinäkyvyys, Taustan sumennus ja Kapselien marginaali.
- Noin 10 muotoa palvelinkuvakkeille ja **66 varianttia sovelluskuvakkeesta**
  (oletus, värejä, maiden lippuja, emojeita ja muuta).
- **Omat fontit**: Windows-fontit ja fonttitiedoston tuonti, sekä oma väri
  teksteille.
- Pop-upit lasikapselina, teemaa seuraava vierityspalkki, hyvin pyöreä
  tekstilaatikko ja selkeä kontrasti luetun ja lukemattoman kanavan välillä.
- Kirjautuminen omalla tummanvioletilla ilmeellä Discordin virallisen
  kirjautumissivun päällä (lomake, QR, captcha ja MFA ehjinä).
- Tallenna ja lataa ulkoasu ja asettelu tiedostoon viedäksesi ilmeesi
  toiselle tietokoneelle.

### Asettelueditori ("Siirrä asetteluja")

- Valitse mikä tahansa kapseli tai card ja siirrä sitä, muuta sen kokoa ja
  vaihda kyseisen osan väriä livenä, muokkauspaneelilla näytön keskellä.
- Siirtäminen siirtää piirroksen **ja** klikattavan alueen yhdessä; osa
  pysyy ankkuroituna oikeassa suhteessa eikä katoa zoomin tai marginaalin
  muuttuessa.
- Koskee aloitusnäyttöä, Asetuksia, profiilia, palvelinta ja tärkeimpiä
  pop-upeja. Pikanäppäin: `Ctrl+Shift+L`.

### Liike ja animaatio

- **wobbly**-efekti compiz-tyylillä ikkunoissa ja kapseleissa, omalla togglella.
- Pehmeät animaatiot näytön, välilehden ja tilin vaihdossa, jotka pysyvät
  sujuvina nopeillakin klikeillä.
- Vaihtoehto poistaa kaikki animaatiot niille, jotka pitävät kaiken kuivana.

### Arjen toiminnot

- **Suosikit ilman rajaa** (vaihtoehto "Riko suosikkiraja", vain paikallisesti):
  kiinnitä ihmisiä, kanavia ja calleja; kiinnitetty DM voi nousta ja laskea
  listassa.
- **Nopea tilinvaihto** omassa kapselissaan, myös sen päällä vierittämällä,
  ilmoitus-cardilla muiden tilien DM:istä ja maininnoista.
- Lähetetyt viestit **oikealla**, messenger-tyylillä, kohdistetulla kuvalla,
  nickillä, palvelintagilla ja ajalla (toggle Ulkoasussa).
- Nuoli alas chatissa palauttaa viimeisen lähettämäsi viestin.
- Mykistä palvelin yhdellä klikillä, Palvelinasetukset suoraan
  vasemmalla klikillä ja saapuneet NyxCord-asettelussa.
- "bloop"-ääni klikatessa, oman äänen tuonnilla.
- **Prosessien katselu** uudistettuna, Yksinkertaisella tilalla ja Nörttitilalla.
- Sovellusten testitila Kehittäjässä (liitä ID ja vahvista).
- Piilotettuja easter eggejä niille, jotka klikkaavat logoa liikaa tai
  kirjoittavat oikean sanan.

### Ääni ja viestit

- **Natiivi Fake Voice**: Fake Mute ja Fake Deafen yhdessä ja
  synkronoituna mikrofonin ja kuulokkeiden pop-upeissa, ohjeella
  Asetuksissa ja valinnaisella pikanäppäimellä.
- **Fake Message**: muokkaa viestin ulkoasua vain omalla näytölläsi,
  lähettämättä mitään Discordille.

### Kielet

- Uudet toiminnot syntyvät käännettyinä **kaikille sovelluksen kielille**
  samassa versiossa, tilille asetetun kielen mukaan. Brasilian portugali
  on projektin lähdekieli.

## Versiohistoria

- **0.2** — NyxCord syntyy: oma nimi, logo ja suoritettava tiedosto,
  selaimen tyyliset välilehdet, palvelimet vaakasuunnassa, Violet-teema
  ja paikalliset merkit.
- **0.3** — Lasia Asetuksissa ja NyxCord-asettelu kapseleissa.
- **0.4** — Teemat, taustakuva, säädettävä blur ja neon, pillerinmuotoinen
  tekstilaatikko, kapselipop-upit ja värikäs teeman rakentaja.
- **0.5** — Erilliset taustat, oletusmarginaali 14px, Ystävät kolmessa
  kapselissa, kapselien väri ja liukuväri, palvelinkuvakkeiden muodot,
  RGB-neon, nopea tilinvaihto ja paikalliset suosikit ilman rajaa.
- **0.6** — Asettelueditori, täysi väri omassa teemassa, Liitä-nappi,
  saapuneet, pyöristetyt headerit, luetun kanavan kontrasti ja
  prosessien katselu.
- **0.7** — Natiivi Fake Voice, Fake Message, omat fontit, oma tekstiväri,
  66 varianttia sovelluskuvakkeesta, neonin voimakkuus 0–200 % ja
  erilliset läpinäkyvyydet Cardille ja Pop-Upille.
- **0.8** — RGB-neon kaikissa neoneissa, ilmoituspallo neonin edessä,
  pyöristetty palvelin-header, Music Workspace YouTubella, bloop
  klikatessa, ulkoasun ja asettelun tallennus/lataus, viestit oikealla,
  muiden tilien ilmoitukset, 202 maan ja alueen lippukuvakkeet, lasi
  nimetty uudelleen "Estilo iOS 28" ja wobbly-animaatio.
- **0.9.1** — Täysin uusi käyttöliittymä, Rich Presence -paneeli, päivitykset sovelluksessa ja asennusohjelma 32 kielellä.
- **0.10.0** — Music Workspace poistettu kokonaan (musiikki siirtyy erilliseen **NyxSong**-sovellukseen, tulossa pian); chat ei enää hyppää ylös eikä jumiudu; mukautukset tallentuvat nyt oikein; uutisponnahdusikkunat näkyvät vain kerran; yksinkertaistettu läpinäkyvyys ja sumennus (kolme säädintä); valinnaiset automaattiset päivitykset, jotka lataavat itsenäisen suoritettavan tiedoston (kytkin Tietoja-osiossa); käynnistys Windowsin mukana.
- **0.12.1** — Aktiviteetin musiikkisoitin (kelaus, seuraava/edellinen, tauko ja linkin kopiointi); **Tärkeää**-kupla maininnoille; keskustelun aikajana ja media; **3D-planeetta**, jonka kiertoradalla palvelimesi ovat; **teemakauppa** välittömällä käyttöönotolla; kuvanmuokkaus liitteissä; mukautettu aktiviteetti virallisella logolla ja Testi-tila ilman tunnusta; tallenna asettelu vain valitulla nimellä; tyhjä chat, kaatuminen vastatessa, kiinteä violetti teemoissa ja suora pysyvä mykistys korjattu; kapselista tuli kortti.
- **0.11.0** — Aktiviteetin musiikkisoitin (kelaus, seuraava/edellinen, tauko ja linkin kopiointi); **Tärkeää**-kupla maininnoille; keskustelun aikajana ja media; **3D-planeetta**, jonka kiertoradalla palvelimesi ovat; **teemakauppa** välittömällä käyttöönotolla; kuvanmuokkaus liitteissä; mukautettu aktiviteetti virallisella logolla ja Testi-tila ilman tunnusta; tallenna asettelu vain valitulla nimellä; tyhjä chat, kaatuminen vastatessa, kiinteä violetti teemoissa ja suora pysyvä mykistys korjattu; kapselista tuli kortti.

## Lisenssi

Jaettu **PolyForm Noncommercial License 1.0.0** -lisenssillä — käyttö,
muuttaminen ja jakaminen sallittu ei-kaupallisiin tarkoituksiin,
säilyttäen [lisenssin](../../LICENSE) ilmoitukset. Myyminen tai rahan
ansaitsemiseen käyttäminen ei ole sallittua.

## Linkit

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC