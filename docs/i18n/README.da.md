<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Meddelelse om version 0.12.1** — vi undersøger et problem i 0.12.1. Download eller brug ikke 0.12.1 indtil videre. Downloads til **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) og ældre versioner er tilbage**. Efter installation af 0.11.0 skal du slå automatiske opdateringer fra i **Indstillinger > Om** ved at deaktivere **Opdater automatisk**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · **Dansk** · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logo" width="180">

# NyxCord

**Discord på din måde: glaskapsler, lilla neon og animation overalt — virkelig let.**

[![Version 0.11.0](https://img.shields.io/badge/version-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licens PolyForm Noncommercial](https://img.shields.io/badge/licens-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Let RAM](https://img.shields.io/badge/RAM-et%20par%20tiere%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Bemærkning om ydeevne**
>
> Den nuværende version af NyxCord kan være lidt tungere på grund af de ægte glaseffekter fra **rust-glass**, men den er stadig lettere end den originale Discord. Snart — og det varer ikke længe — udgiver vi **NyxCord Lite**, en version optimeret mest muligt til dem, der sætter ydeevne først. Den bliver mindre flot og stilfuld, men bygget til at køre så let som muligt.

## 📸 Forhåndsvisning

🎨 **Gør det til dit eget: tilpas tema, farver og grænseflade på din måde.**

<div align="center">

<h3>Startskærm</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Startskærm" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Indstillinger</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Indstillinger" width="100%">

<h3>3D-planet</h3>

<p><em>🌍 Dine servere kredser om en 3D-planet, du drejer med musen — klik på en server og se kanalerne med nye beskeder.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D-planet" width="100%">

<h3>Tema-butik</h3>

<p><em>🎨 Tema-butik: vælg et look og anvend det med det samme, med ét klik — hele NyxCord skifter ansigt.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Tema-butik" width="100%">

<h3>Eksempel på standardtema</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Eksempel på standardtema" width="100%">

</div>

---


En native Discord-klient skrevet i Rust, let, hurtig og med sit eget
design: glaskapsler, afrundede hjørner, tilpasselig neon og animation
overalt — uden at blive en belastning for computeren. I hvile bruger
NyxCord næsten ingen processorkraft og holder sig på et par tiere MB RAM.

> Kildekoden bliver snart offentliggjort i dette repository. Indtil videre
> dokumenterer denne side, hvad NyxCord allerede har.

> 🪟 **Windows 10/11 indtil videre**

## Vigtig advarsel

NyxCord er en **uofficiel** klient og har ingen forbindelse til Discord Inc.
Brug af uofficielle klienter kan overtræde Discords servicevilkår og kan
føre til begrænsning eller udelukkelse af kontoen. Brug på eget ansvar.

Projektet er gratis og uden kommercielle formål (se [licensen](../../LICENSE)).
Betalte Discord-funktioner, såsom Nitro, sælges fortsat af Discord: enhver
købsknap fører til den officielle hjemmeside, intet opkræves inde i NyxCord.

## Hvad NyxCord har

### Design og tilpasning

- Egen grænseflade i **glaskapsler** med blur, servere vandret øverst og
  **faner i browserstil** (ikon, titel og X i hver fane, med en
  "+"-knap til at åbne en ny).
- **Estilo iOS 28**: glasindstillingen i grænsefladen, adskilt fra layoutet.
- Hvide, grå, mørke, Onyx- og Violet-temaer anvendt på hele klienten,
  farverige temaer og en **bygger til egne temaer** med op til 10 farver
  i små cirkler, gradient med diagonal, lodret eller vandret retning og
  ægte maksimal farve (sort er virkelig `#000`).
- **Baggrundsbillede** separat til Indstillinger og startskærmen (op til
  8K, med advarsel om anbefalet maksimum på 4K).
- Kapselfarve automatisk fra temaet eller manuelt, **neon på kanterne** med farve, RGB-tilstand og styrke fra 0 til 200 % samt forenklet gennemsigtighed og sløring: kun tre kontroller — Gennemsigtighed, Baggrundssløring og Kapselmargen.
- Omkring 10 former til serverikoner og **66 varianter af app-ikonet**
  (standard, farver, landes flag, emojis og mere).
- **Egne skrifttyper**: Windows-skrifttyper og import af skrifttypefil,
  samt egen farve til tekster.
- Pop-ups som glaskapsel, rullebjælke der følger temaet, meget rund
  tekstboks og klar kontrast mellem læst og ulæst kanal.
- Login med eget mørkelilla udseende over Discords officielle loginside
  (formular, QR, captcha og MFA intakte).
- Gem og indlæs udseende og layout i en fil for at tage dit look med til
  en anden pc.

### Layouteditor ("Flyt layouts")

- Vælg en kapsel eller et card og flyt det, ændr størrelse og skift farve
  på den del live, med redigeringspanel midt på skærmen.
- Flytning flytter tegningen **og** det klikbare område sammen; delen
  forbliver forankret i det rigtige forhold og forsvinder ikke ved ændring
  af zoom eller margen.
- Gælder startskærm, Indstillinger, profil, server og de vigtigste
  pop-ups. Genvej: `Ctrl+Shift+L`.

### Bevægelse og animation

- **wobbly**-effekt i compiz-stil på vinduer og kapsler, med egen toggle.
- Bløde animationer ved skift af skærm, fane og konto, som forbliver
  flydende selv ved hurtige klik.
- Mulighed for at fjerne alle animationer for dem, der foretrækker alt tørt.

### Hverdagsfunktioner

- **Favoritter uden grænse** (indstillingen "Bryd favoritgrænsen", kun
  lokalt): fastgør personer, kanaler og calls; en fastgjort DM kan flyttes
  op og ned på listen.
- **Hurtigt kontoskift** i egen kapsel, også ved at rulle over den, med
  notifikations-card til DM'er og omtaler fra de andre konti.
- Sendte beskeder **til højre**, i messenger-stil, med justeret foto,
  nick, servertag og tidspunkt (toggle i Udseende).
- Pil ned i chatten henter den sidste besked, du sendte, tilbage.
- Slå server lyd fra med ét klik, Serverindstillinger direkte med
  venstreklik og indbakke i NyxCord-layoutet.
- "bloop"-lyd ved klik, med import af egen lyd.
- **Procesviser** redesignet, med Simpel tilstand og Nørd-tilstand.
- Testtilstand for apps i Udvikler (indsæt ID'et og bekræft).
- Skjulte easter eggs til dem, der klikker for meget på logoet eller
  skriver det rigtige ord.

### Stemme og beskeder

- **Native Fake Voice**: Fake Mute og Fake Deafen sammen og synkroniserede
  i pop-ups til mikrofon og headset, med tutorial i Indstillinger og
  valgfri genvej.
- **Fake Message**: rediger udseendet af en besked kun på din skærm, uden
  at sende noget til Discord.

### Sprog

- Nye funktioner fødes oversat til **alle appens sprog** i samme version,
  efter det sprog, der er indstillet på kontoen. Brasiliansk portugisisk
  er projektets kildesprog.

## Versionshistorik

- **0.2** — NyxCord fødes: eget navn, logo og eksekverbar fil, faner i
  browserstil, servere vandret, Violet-tema og lokale badges.
- **0.3** — Glas i Indstillinger og NyxCord-layout i kapsler.
- **0.4** — Temaer, baggrundsbillede, justerbar blur og neon, pilleformet
  tekstboks, kapsel-pop-ups og farverig temabygger.
- **0.5** — Separate baggrunde, standardmargen på 14px, Venner i tre
  kapsler, kapslernes farve og gradient, former til serverikoner,
  RGB-neon, hurtigt kontoskift og lokale favoritter uden grænse.
- **0.6** — Layouteditor, fuld farve i eget tema, Indsæt-knap, indbakke,
  afrundede headers, kontrast for læst kanal og procesviser.
- **0.7** — Native Fake Voice, Fake Message, egne skrifttyper, egen
  tekstfarve, 66 varianter af app-ikonet, neonstyrke fra 0 til 200% og
  separate gennemsigtigheder til Card og Pop-Up.
- **0.8** — RGB-neon på alle neon, notifikationsprik foran neonet,
  afrundet server-header, Music Workspace med YouTube, bloop ved klik,
  gem/indlæs udseende og layout, beskeder til højre, notifikationer fra
  andre konti, flagikoner for 202 lande og territorier, glas omdøbt til
  "Estilo iOS 28" og wobbly-animation.
- **0.9.1** — Helt ny grænseflade, Rich Presence-panel, opdateringer i appen og et installationsprogram på 32 sprog.
- **0.10.0** — Music Workspace er fjernet helt (musik flytter til den separate **NyxSong**-app, kommer snart); chatten hopper ikke længere op eller fryser; tilpasninger gemmes nu korrekt; nyheds-pop-ups vises kun én gang; forenklet gennemsigtighed og sløring (tre kontroller); valgfrie automatiske opdateringer, der downloader den selvstændige eksekverbare fil (kontakt i Om); start med Windows.
- **0.12.1** — Musikafspiller fra aktivitet (søg, næste/forrige, pause og kopiér link); **Vigtigt**-boble til omtaler; tidslinje og medier for samtalen; **3D-planet** med dine servere i kredsløb; **temabutik** med øjeblikkelig anvendelse; fotoredigering i vedhæftede filer; brugerdefineret aktivitet med officielt logo og Test-tilstand uden ID; gem layout kun med det valgte navn; tom chat, nedbrud ved svar, fast lilla i temaer og direkte permanent lydløs rettet; kapsel blev til kort.
- **0.11.0** — Musikafspiller fra aktivitet (søg, næste/forrige, pause og kopiér link); **Vigtigt**-boble til omtaler; tidslinje og medier for samtalen; **3D-planet** med dine servere i kredsløb; **temabutik** med øjeblikkelig anvendelse; fotoredigering i vedhæftede filer; brugerdefineret aktivitet med officielt logo og Test-tilstand uden ID; gem layout kun med det valgte navn; tom chat, nedbrud ved svar, fast lilla i temaer og direkte permanent lydløs rettet; kapsel blev til kort.

## Licens

Distribueret under **PolyForm Noncommercial License 1.0.0** — brug,
ændring og deling er tilladt til ikke-kommercielle formål, med bevarelse
af meddelelserne i [licensen](../../LICENSE). At sælge eller bruge den til at
tjene penge er ikke tilladt.

## Links

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC