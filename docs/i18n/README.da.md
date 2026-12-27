<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · **Dansk** · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logo" width="180">

# NyxCord

**Discord på din måde: glaskapsler, lilla neon og animation overalt — virkelig let.**

[![Version 0.8](https://img.shields.io/badge/version-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 under udvikling](https://img.shields.io/badge/0.9-under%20udvikling-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licens PolyForm Noncommercial](https://img.shields.io/badge/licens-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Let RAM](https://img.shields.io/badge/RAM-et%20par%20tiere%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

En native Discord-klient skrevet i Rust, let, hurtig og med sit eget
design: glaskapsler, afrundede hjørner, tilpasselig neon og animation
overalt — uden at blive en belastning for computeren. I hvile bruger
NyxCord næsten ingen processorkraft og holder sig på et par tiere MB RAM.

> Kildekoden bliver snart offentliggjort i dette repository. Indtil videre
> dokumenterer denne side, hvad NyxCord allerede har.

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
- Kapselfarve automatisk efter temaet eller manuelt, **neon på kanterne**
  med farve, RGB-tilstand og styrke fra 0 til 200%, separat gennemsigtighed
  til Card og Pop-Up og justerbar sløring på cards og kapsler.
- Justerbar kapselmargen, hvor alt forbliver justeret ved enhver værdi.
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

### Music Workspace

- Musikknap, der glider Discord til venstre og bringer musik-workspacet
  ind fra højre, med vedvarende mini-player og bevaret tilstand.
- Slank YouTube inde i klienten: Google-login, Home, søgning,
  abonnementer, historik og bibliotek, 720p som standard, 1080p med
  advarsel om forbrug og kun-lyd-tilstand for at forblive let.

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

## Under udvikling: 0.9

Den største opdatering indtil nu er under opbygning:

- Kun NyxCord-layout, med **alle skærme redesignet** — selv de mindste —
  og reorganiserede Indstillinger, med sammenhængende steder og titler.
- Animation i absolut alt: knapper, hover, kategorier, pop-ups,
  slå lyd fra/til, profil — ingen tør overgang, mens forbruget i hvile
  holdes tæt på nul.
- Music Workspace redesignet og kun med YouTube.
- Rettelser til avatar-cache, crossfade ved skift af server og fane,
  egen titellinje altid sort og layouteditor kompatibel med det nye design.

## Licens

Distribueret under **PolyForm Noncommercial License 1.0.0** — brug,
ændring og deling er tilladt til ikke-kommercielle formål, med bevarelse
af meddelelserne i [licensen](../../LICENSE). At sælge eller bruge den til at
tjene penge er ikke tilladt.

## Links

- **Hub do DoVale** — Pedros personlige hjemmeside: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — kanal @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — skaberens profil: https://github.com/dovalexyz
