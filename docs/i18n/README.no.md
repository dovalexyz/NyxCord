<div align="center">

[English (US)](../../README.md) · [Português (Brasil)](../../README.pt-BR.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · **Norsk** · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logo" width="180">

# NyxCord

**Discord på din måte: glasskapsler, lilla neon og animasjon overalt — virkelig lett.**

[![Versjon 0.8](https://img.shields.io/badge/versjon-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 under utvikling](https://img.shields.io/badge/0.9-under%20utvikling-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Lisens PolyForm Noncommercial](https://img.shields.io/badge/lisens-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lett RAM](https://img.shields.io/badge/RAM-noen%20titalls%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

En native Discord-klient skrevet i Rust, lett, rask og med eget design:
glasskapsler, avrundede hjørner, tilpassbar neon og animasjon overalt —
uten å bli en belastning for datamaskinen. I ro bruker NyxCord nesten
ingen prosessorkraft og holder seg på noen titalls MB RAM.

> Kildekoden blir snart publisert i dette repositoriet. Foreløpig
> dokumenterer denne siden hva NyxCord allerede har.

## Viktig advarsel

NyxCord er en **uoffisiell** klient og har ingen forbindelse til Discord Inc.
Bruk av uoffisielle klienter kan bryte Discords vilkår for bruk og kan
føre til begrensning eller utestengelse av kontoen. Bruk på eget ansvar.

Prosjektet er gratis og uten kommersielle formål (se [lisensen](../../LICENSE)).
Betalt Discord-funksjonalitet, som Nitro, selges fortsatt av Discord:
enhver kjøpsknapp fører til det offisielle nettstedet, ingenting belastes
inne i NyxCord.

## Hva NyxCord har

### Design og tilpasning

- Eget grensesnitt i **glasskapsler** med blur, servere vannrett øverst og
  **faner i nettleserstil** (ikon, tittel og X i hver fane, med en
  «+»-knapp for å åpne en ny).
- **Estilo iOS 28**: glassalternativet i grensesnittet, adskilt fra layoutet.
- Hvite, grå, mørke, Onyx- og Violet-temaer brukt på hele klienten,
  fargerike temaer og en **bygger for egne temaer** med opptil 10 farger
  i små sirkler, gradient med diagonal, loddrett eller vannrett retning
  og ekte maksimal farge (svart er virkelig `#000`).
- **Bakgrunnsbilde** separat for Innstillinger og startskjermen (opptil
  8K, med advarsel om anbefalt maksimum på 4K).
- Kapsfarge automatisk etter temaet eller manuelt, **neon på kantene**
  med farge, RGB-modus og styrke fra 0 til 200 %, separat gjennomsiktighet
  for Card og Pop-Up og justerbar uskarphet på cards og kapsler.
- Justerbar kapselmarg der alt forblir justert ved enhver verdi.
- Rundt 10 former for serverikoner og **66 varianter av appikonet**
  (standard, farger, lands flagg, emojier og mer).
- **Egne skrifttyper**: Windows-skrifttyper og import av skrifttypefil,
  i tillegg til egen farge på tekster.
- Pop-ups som glasskapsel, rullefelt som følger temaet, veldig rund
  tekstboks og tydelig kontrast mellom lest og ulest kanal.
- Innlogging med eget mørkelilla utseende over Discords offisielle
  innloggingsside (skjema, QR, captcha og MFA intakte).
- Lagre og laste utseende og layout i en fil for å ta looken din med til
  en annen pc.

### Layoutredigerer («Flytt layouts»)

- Velg en kapsel eller et card og flytt det, endre størrelsen og bytt
  farge på den delen live, med redigeringspanel midt på skjermen.
- Flytting flytter tegningen **og** det klikkbare området sammen; delen
  forblir forankret i riktig forhold og forsvinner ikke når zoom eller
  marg endres.
- Gjelder startskjerm, Innstillinger, profil, server og de viktigste
  pop-ups. Snarvei: `Ctrl+Shift+L`.

### Bevegelse og animasjon

- **wobbly**-effekt i compiz-stil på vinduer og kapsler, med egen toggle.
- Myke animasjoner ved bytte av skjerm, fane og konto, som forblir
  flytende selv ved raske klikk.
- Mulighet for å fjerne alle animasjoner for dem som foretrekker alt tørt.

### Hverdagsfunksjoner

- **Favoritter uten grense** (alternativet «Bryte favorittgrensen», kun
  lokalt): fest personer, kanaler og calls; en festet DM kan flyttes opp
  og ned på listen.
- **Raskt kontobytte** i egen kapsel, også ved å rulle over den, med
  varslings-card for DM-er og omtaler fra de andre kontoene.
- Sendte meldinger **til høyre**, i messenger-stil, med justert bilde,
  nick, servertag og klokkeslett (toggle i Utseende).
- Pil ned i chatten henter tilbake den siste meldingen du sendte.
- Demp server med ett klikk, Serverinnstillinger direkte med venstreklikk
  og innboks i NyxCord-layoutet.
- «bloop»-lyd ved klikk, med import av egen lyd.
- **Prosessviser** redesignet, med Enkel modus og Nerde-modus.
- Testmodus for apper i Utvikler (lim inn ID-en og bekreft).
- Skjulte easter eggs for dem som klikker for mye på logoen eller skriver
  det riktige ordet.

### Stemme og meldinger

- **Native Fake Voice**: Fake Mute og Fake Deafen sammen og synkroniserte
  i pop-ups for mikrofon og hodetelefoner, med veiledning i Innstillinger
  og valgfri snarvei.
- **Fake Message**: rediger utseendet til en melding bare på din skjerm,
  uten å sende noe til Discord.

### Music Workspace

- Musikknapp som skyver Discord til venstre og bringer musikk-workspacet
  inn fra høyre, med vedvarende mini-player og bevart tilstand.
- Slank YouTube inne i klienten: Google-innlogging, Home, søk,
  abonnementer, historikk og bibliotek, 720p som standard, 1080p med
  advarsel om forbruk og kun-lyd-modus for å forbli lett.

### Språk

- Nye funksjoner fødes oversatt til **alle språkene i appen** i samme
  versjon, etter språket som er satt på kontoen. Brasiliansk portugisisk
  er prosjektets kildespråk.

## Versjonshistorikk

- **0.2** — NyxCord fødes: eget navn, logo og kjørbar fil, faner i
  nettleserstil, servere vannrett, Violet-tema og lokale merker.
- **0.3** — Glass i Innstillinger og NyxCord-layout i kapsler.
- **0.4** — Temaer, bakgrunnsbilde, justerbar blur og neon, pilleformet
  tekstboks, kapsel-pop-ups og fargerik temabygger.
- **0.5** — Separate bakgrunner, standardmarg på 14px, Venner i tre
  kapsler, kapslenes farge og gradient, former for serverikoner,
  RGB-neon, raskt kontobytte og lokale favoritter uten grense.
- **0.6** — Layoutredigerer, full farge i eget tema, Lim inn-knapp,
  innboks, avrundede headers, kontrast for lest kanal og prosessviser.
- **0.7** — Native Fake Voice, Fake Message, egne skrifttyper, egen
  tekstfarge, 66 varianter av appikonet, neonstyrke fra 0 til 200 % og
  separate gjennomsiktigheter for Card og Pop-Up.
- **0.8** — RGB-neon på alle neon, varslingsprikk foran neonet, avrundet
  server-header, Music Workspace med YouTube, bloop ved klikk,
  lagre/laste utseende og layout, meldinger til høyre, varsler fra andre
  kontoer, flaggikoner for 202 land og territorier, glass omdøpt til
  «Estilo iOS 28» og wobbly-animasjon.

## Under utvikling: 0.9

Den største oppdateringen så langt er under bygging:

- Bare NyxCord-layout, med **alle skjermer redesignet** — selv de minste —
  og reorganiserte Innstillinger, med sammenhengende steder og titler.
- Animasjon i absolutt alt: knapper, hover, kategorier, pop-ups,
  demp/opphev demping, profil — ingen tørr overgang, mens forbruket i ro
  holdes nær null.
- Music Workspace redesignet og bare med YouTube.
- Rettelser for avatar-cache, crossfade ved bytte av server og fane, egen
  tittellinje alltid svart og layoutredigerer kompatibel med det nye designet.

## Lisens

Distribuert under **PolyForm Noncommercial License 1.0.0** — bruk, endring
og deling er tillatt til ikke-kommersielle formål, med bevaring av
merknadene i [lisensen](../../LICENSE). Å selge eller bruke den til å tjene
penger er ikke tillatt.

## Lenker

- **Hub do DoVale** — Pedros personlige nettsted: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — kanal @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — skaperens profil: https://github.com/dovalexyz
