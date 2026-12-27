<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · **Magyar** · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord logó" width="180">

# NyxCord

**A Discord a te módodon: üvegkapszulák, lila neon és animáció mindenhol — igazán könnyű.**

[![0.8 verzió](https://img.shields.io/badge/verzi%C3%B3-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 fejlesztés alatt](https://img.shields.io/badge/0.9-fejleszt%C3%A9s%20alatt-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![PolyForm Noncommercial licenc](https://img.shields.io/badge/licenc-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Könnyű RAM](https://img.shields.io/badge/RAM-n%C3%A9h%C3%A1ny%20t%C3%ADz%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Natív Discord-kliens Rustban írva, könnyű, gyors és saját designnal:
üvegkapszulák, lekerekített sarkok, testreszabható neon és animáció
mindenhol — anélkül, hogy teherré válna a számítógépen. Nyugalmi állapotban
a NyxCord szinte semmilyen processzort nem fogyaszt, és néhány tíz MB RAM
környékén marad.

> A forráskód hamarosan megjelenik ebben a repóban. Egyelőre ez az oldal
> dokumentálja, amivel a NyxCord már rendelkezik.

## Fontos figyelmeztetés

A NyxCord **nem hivatalos** kliens, és semmilyen kapcsolata nincs a
Discord Inc.-kel. A nem hivatalos kliensek használata sértheti a Discord
Szolgáltatási feltételeit, és a fiók korlátozásához vagy kitiltásához
vezethet. Saját felelősségre használd.

A projekt ingyenes és nem kereskedelmi célú (lásd a
[licencet](../../LICENSE)). A Discord fizetős funkcióit, például a Nitrót,
továbbra is a Discord árulja: minden vásárlási gomb a hivatalos oldalra
vezet, a NyxCord-on belül semmit nem számolnak fel.

## Mit tud a NyxCord

### Design és testreszabás

- Saját felület **üvegkapszulákban** blur effekttel, szerverek vízszintesen
  felül, és **böngészőstílusú lapok** (ikon, cím és X minden lapon, „+”
  gombbal új nyitásához).
- **Estilo iOS 28**: a felület üveg opciója, elkülönítve az elrendezéstől.
- Fehér, szürke, sötét, Onyx és Violet témák az egész kliensre alkalmazva,
  színes témák és **egyéni téma készítő** legfeljebb 10 színnel kis
  körökben, átlós, függőleges vagy vízszintes irányú színátmenettel és
  igazi maximális színnel (a fekete tényleg `#000`).
- **Háttérkép** külön a Beállításokhoz és a kezdőképernyőhöz (akár 8K-t is
  fogad, 4K ajánlott maximumra figyelmeztetve).
- Kapszulák színe automatikusan a témából vagy kézzel, **neon a széleken**
  színnel, RGB móddal és 0-tól 200%-ig terjedő erősséggel, külön
  átlátszóság Cardhoz és Pop-Uphoz, valamint állítható blur a kártyákon és
  kapszulákon.
- Állítható kapszulamargó, minden értéknél megőrizve az igazítást.
- Körülbelül 10 szerverikon-forma és **66 alkalmazásikon-változat**
  (alapértelmezett, színek, országzászlók, emojik és még több).
- **Egyéni betűtípusok**: Windows betűtípusok és betűtípusfájl importálása,
  valamint a szövegek egyéni színe.
- Pop-upok üvegkapszulában, a témát követő görgetősáv, nagyon kerek
  szövegmező és világos kontraszt az olvasott és olvasatlan csatorna között.
- Bejelentkezés saját sötétlila megjelenéssel a Discord hivatalos
  bejelentkezési oldala fölött (űrlap, QR, captcha és MFA érintetlenül).
- Megjelenés és elrendezés mentése és betöltése fájlba, hogy a kinézetedet
  átvihesd egy másik PC-re.

### Elrendezésszerkesztő („Elrendezések mozgatása”)

- Válassz ki bármely kapszulát vagy kártyát, és mozgasd, méretezd át és
  színezd át azt az elemet élőben, szerkesztőpanellel a képernyő közepén.
- A mozgatás a rajzot **és** a kattintható területet együtt mozgatja; az
  elem a megfelelő arányban marad rögzítve, és nem tűnik el zoom vagy margó
  változtatásakor.
- Érvényes a kezdőképernyőre, Beállításokra, profilra, szerverre és a fő
  pop-upokra. Gyorsbillentyű: `Ctrl+Shift+L`.

### Mozgás és animáció

- **Wobbly** hatás compiz stílusban az ablakokon és kapszulákon, saját
  kapcsolóval.
- Sima képernyő-, lap- és fiókváltási animációk, amelyek gyors kattintások
  mellett is folyamatosak maradnak.
- Minden animáció eltávolításának lehetősége azoknak, akik mindent szárazon
  szeretnek.

### Mindennapi funkciók

- **Korlátlan kedvencek** („Kedvencek korlátjának áttörése” opció, csak
  helyben): tűzz ki embereket, csatornákat és hívásokat; a kitűzött DM
  fel-le mozgatható a listában.
- **Gyors fiókváltás** saját kapszulában, akár a fölötte görgetéssel is, a
  többi fiók DM- és említésértesítő kártyájával.
- Elküldött üzenetek **jobbra**, messenger stílusban, fotóval, nickkel,
  szervercímkével és időponttal igazítva (kapcsoló a Megjelenésben).
- A lefelé nyíl a chatben visszaadja az utolsó elküldött üzenetedet.
- Szerver némítása egy kattintással, Szerverbeállítások közvetlenül bal
  kattintással és beérkező üzenetek NyxCord elrendezésben.
- „Bloop” hang kattintáskor, egyéni hang importálásával.
- Újratervezett **folyamatnéző**, Egyszerű móddal és Nerd móddal.
- Alkalmazástesztelő mód a Fejlesztőben (illeszd be az ID-t és erősítsd meg).
- Rejtett easter eggek azoknak, akik túl sokat kattintanak a logóra vagy
  beírják a megfelelő szót.

### Hang és üzenetek

- **Natív Fake Voice**: Fake Mute és Fake Deafen együtt és szinkronizálva a
  mikrofon és a fejhallgató pop-upjaiban, útmutatóval a Beállításokban és
  opcionális gyorsbillentyűvel.
- **Fake Message**: szerkeszd egy üzenet megjelenését csak a saját
  képernyődön, anélkül, hogy bármit elküldenél a Discordnak.

### Music Workspace

- Zene gomb, amely balra csúsztatja a Discordot és jobbról behozza a zenei
  workspace-t, állandó mini-playerrel és megőrzött állapottal.
- Karcsúsított YouTube a kliensen belül: Google bejelentkezés, Home,
  keresés, feliratkozások, előzmények és könyvtár, 720p alapértelmezettként,
  1080p fogyasztási figyelmeztetéssel és csak hang mód a könnyűségért.

### Nyelvek

- Az új funkciók **az alkalmazás összes nyelvére** lefordítva születnek
  ugyanabban a verzióban, a fiókon beállított nyelvet követve. A brazil
  portugál a projekt forrásnyelve.

## Verziótörténet

- **0.2** — Megszületik a NyxCord: saját név, logó és futtatható fájl,
  böngészőstílusú lapok, szerverek vízszintesen, Violet téma és helyi
  jelvények.
- **0.3** — Üveg a Beállításokban és NyxCord elrendezés kapszulákban.
- **0.4** — Témák, háttérkép, állítható blur és neon, pirula alakú
  szövegmező, pop-upok kapszulákban és színes témakészítő.
- **0.5** — Külön hátterek, 14px alapértelmezett margó, Barátok három
  kapszulában, kapszulák színe és színátmenete, szerverikon-formák, RGB
  neon, gyors fiókváltás és korlátlan helyi kedvencek.
- **0.6** — Elrendezésszerkesztő, teljes szín az egyéni témában, Beillesztés
  gomb, beérkező üzenetek, lekerekített fejlécek, olvasott csatorna
  kontrasztja és folyamatnéző.
- **0.7** — Natív Fake Voice, Fake Message, egyéni betűtípusok, szövegek
  egyéni színe, 66 alkalmazásikon-változat, neon erőssége 0-tól 200%-ig és
  külön Card és Pop-Up átlátszóságok.
- **0.8** — RGB neon minden neonban, értesítési pont a neon előtt,
  lekerekített szerverfejléc, Music Workspace YouTube-bal, bloop
  kattintáskor, megjelenés és elrendezés mentése/betöltése, üzenetek
  jobbra, értesítések más fiókokról, 202 ország és terület zászlóikonjai,
  üveg átnevezve „Estilo iOS 28”-ra és wobbly animáció.

## Fejlesztés alatt: 0.9

Az eddigi legnagyobb frissítés készül:

- Csak NyxCord elrendezés, **minden képernyő újratervezve** — még a
  legkisebbek is — és átszervezett Beállítások, koherens helyekkel és
  címekkel.
- Animáció abszolút mindenhol: gombok, hover, kategóriák, pop-upok,
  némítás/feloldás, profil — egyetlen száraz átmenet sem, miközben a
  nyugalmi fogyasztás nulla közelében marad.
- Music Workspace újratervezve és csak YouTube-bal.
- Avatar cache javítások, crossfade szerver- és lapváltáskor, egyéni
  címsor mindig feketén és az új designnal kompatibilis
  elrendezésszerkesztő.

## Licenc

**PolyForm Noncommercial License 1.0.0** alatt terjesztve — használat,
módosítás és megosztás engedélyezett nem kereskedelmi célokra, a
[licenc](../../LICENSE) értesítéseinek megtartásával. Eladni vagy
pénzkeresésre használni nem engedélyezett.

## Linkek

- **Hub do DoVale** — Pedro személyes oldala: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — @dovalexyz csatorna: https://www.youtube.com/@dovalexyz
- **GitHub** — az alkotó profilja: https://github.com/dovalexyz
