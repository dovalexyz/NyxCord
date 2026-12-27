<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · **Svenska** · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logotyp" width="180">

# NyxCord

**Discord på ditt sätt: glaskapslar, lila neon och animation överallt — verkligt lätt.**

[![Version 0.8](https://img.shields.io/badge/version-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 under utveckling](https://img.shields.io/badge/0.9-under%20utveckling-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licens PolyForm Noncommercial](https://img.shields.io/badge/licens-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lätt RAM](https://img.shields.io/badge/RAM-n%C3%A5gra%20tiotal%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

En native Discord-klient skriven i Rust, lätt, snabb och med egen design:
glaskapslar, rundade hörn, anpassningsbar neon och animation överallt —
utan att bli en belastning för datorn. I vila förbrukar NyxCord nästan
ingen processorkraft och håller sig på några tiotal MB RAM.

> Källkoden kommer snart att publiceras i det här repositoriet. Tills
> vidare dokumenterar den här sidan vad NyxCord redan har.

## Viktig varning

NyxCord är en **inofficiell** klient och har ingen koppling till Discord Inc.
Att använda inofficiella klienter kan bryta mot Discords användarvillkor
och kan leda till begränsning eller avstängning av kontot. Använd på egen risk.

Projektet är gratis och utan kommersiella syften (se [licensen](../../LICENSE)).
Betalfunktioner hos Discord, som Nitro, säljs fortfarande av Discord: varje
köpknapp leder till den officiella webbplatsen, ingenting debiteras inne i
NyxCord.

## Vad NyxCord har

### Design och anpassning

- Eget gränssnitt i **glaskapslar** med blur, servrar horisontellt längst
  upp och **flikar i webbläsarstil** (ikon, titel och X i varje flik, med
  en "+"-knapp för att öppna en ny).
- **Estilo iOS 28**: glasalternativet i gränssnittet, skilt från layouten.
- Vita, grå, mörka, Onyx- och Violet-teman tillämpade på hela klienten,
  färgglada teman och en **byggare för egna teman** med upp till 10 färger
  i små cirklar, gradient med diagonal, vertikal eller horisontell
  riktning och äkta maxfärg (svart är verkligen `#000`).
- **Bakgrundsbild** separat för Inställningar och startskärmen (upp till
  8K, med varning om rekommenderat max på 4K).
- Kapselfärg automatiskt efter temat eller manuellt, **neon på kanterna**
  med färg, RGB-läge och styrka från 0 till 200 %, separat transparens för
  Card och Pop-Up och justerbar oskärpa på cards och kapslar.
- Justerbar kapselmarginal där allt förblir justerat vid varje värde.
- Runt 10 former för serverikoner och **66 varianter av appikonen**
  (standard, färger, länders flaggor, emojier och mer).
- **Egna typsnitt**: Windows-typsnitt och import av typsnittsfil, samt
  egen färg på texter.
- Pop-ups som glaskapsel, rullningslist som följer temat, mycket rund
  textruta och tydlig kontrast mellan läst och oläst kanal.
- Inloggning med eget mörklila utseende över Discords officiella
  inloggningssida (formulär, QR, captcha och MFA intakta).
- Spara och ladda utseende och layout i en fil för att ta med din look
  till en annan dator.

### Layoutredigerare ("Flytta layouts")

- Välj en kapsel eller ett card och flytta det, ändra storlek och byt
  färg på den delen live, med redigeringspanel mitt på skärmen.
- Flyttning flyttar ritningen **och** det klickbara området tillsammans;
  delen förblir förankrad i rätt proportion och försvinner inte när zoom
  eller marginal ändras.
- Gäller startskärm, Inställningar, profil, server och de viktigaste
  pop-ups. Snabbkommando: `Ctrl+Shift+L`.

### Rörelse och animation

- **wobbly**-effekt i compiz-stil på fönster och kapslar, med egen toggle.
- Mjuka animationer vid byte av skärm, flik och konto, som förblir
  flytande även vid snabba klick.
- Alternativ för att ta bort alla animationer för dem som föredrar allt torrt.

### Vardagsfunktioner

- **Favoriter utan gräns** (alternativet "Bryt favoritgränsen", endast
  lokalt): fäst personer, kanaler och calls; en fäst DM kan flyttas upp
  och ned i listan.
- **Snabbt kontobyte** i egen kapsel, även genom att rulla över den, med
  notis-card för DM:er och omnämnanden från de andra kontona.
- Skickade meddelanden **till höger**, i messenger-stil, med justerat
  foto, nick, servertagg och tid (toggle i Utseende).
- Pil ned i chatten hämtar tillbaka det senaste meddelandet du skickade.
- Stäng av ljudet för en server med ett klick, Serverinställningar direkt
  med vänsterklick och inkorg i NyxCord-layouten.
- "bloop"-ljud vid klick, med import av eget ljud.
- **Processvisare** omdesignad, med Enkelt läge och Nörd-läge.
- Testläge för appar i Utvecklare (klistra in ID:t och bekräfta).
- Dolda easter eggs för dem som klickar för mycket på logotypen eller
  skriver rätt ord.

### Röst och meddelanden

- **Native Fake Voice**: Fake Mute och Fake Deafen tillsammans och
  synkroniserade i pop-ups för mikrofon och hörlurar, med handledning i
  Inställningar och valfritt snabbkommando.
- **Fake Message**: redigera utseendet på ett meddelande bara på din
  skärm, utan att skicka något till Discord.

### Music Workspace

- Musikknapp som glider Discord åt vänster och tar in musik-workspacet
  från höger, med bestående mini-player och bevarat tillstånd.
- Slank YouTube inne i klienten: Google-inloggning, Home, sökning,
  prenumerationer, historik och bibliotek, 720p som standard, 1080p med
  varning om förbrukning och endast-ljud-läge för att förbli lätt.

### Språk

- Nya funktioner föds översatta till **alla appens språk** i samma
  version, enligt språket som är inställt på kontot. Brasiliansk
  portugisiska är projektets källspråk.

## Versionshistorik

- **0.2** — NyxCord föds: eget namn, logotyp och körbar fil, flikar i
  webbläsarstil, servrar horisontellt, Violet-tema och lokala märken.
- **0.3** — Glas i Inställningar och NyxCord-layout i kapslar.
- **0.4** — Teman, bakgrundsbild, justerbar blur och neon, pillerformad
  textruta, kapsel-pop-ups och färgglad temabyggare.
- **0.5** — Separata bakgrunder, standardmarginal på 14px, Vänner i tre
  kapslar, kapslarnas färg och gradient, former för serverikoner,
  RGB-neon, snabbt kontobyte och lokala favoriter utan gräns.
- **0.6** — Layoutredigerare, full färg i eget tema, Klistra in-knapp,
  inkorg, rundade headers, kontrast för läst kanal och processvisare.
- **0.7** — Native Fake Voice, Fake Message, egna typsnitt, egen
  textfärg, 66 varianter av appikonen, neonstyrka från 0 till 200 % och
  separata transparenser för Card och Pop-Up.
- **0.8** — RGB-neon på alla neon, notisprick framför neonet, rundad
  server-header, Music Workspace med YouTube, bloop vid klick,
  spara/ladda utseende och layout, meddelanden till höger, notiser från
  andra konton, flaggikoner för 202 länder och territorier, glas omdöpt
  till "Estilo iOS 28" och wobbly-animation.

## Under utveckling: 0.9

Den största uppdateringen hittills håller på att byggas:

- Bara NyxCord-layout, med **alla skärmar omdesignade** — även de minsta —
  och omorganiserade Inställningar, med sammanhängande platser och titlar.
- Animation i absolut allt: knappar, hover, kategorier, pop-ups,
  stäng av/slå på ljud, profil — ingen torr övergång, medan förbrukningen
  i vila hålls nära noll.
- Music Workspace omdesignad och bara med YouTube.
- Rättelser för avatar-cache, crossfade vid byte av server och flik, egen
  titellist alltid svart och layoutredigerare kompatibel med den nya designen.

## Licens

Distribuerad under **PolyForm Noncommercial License 1.0.0** — användning,
ändring och delning är tillåtna för icke-kommersiella syften, med
bevarande av meddelandena i [licensen](../../LICENSE). Att sälja eller använda
den för att tjäna pengar är inte tillåtet.

## Länkar

- **Hub do DoVale** — Pedros personliga webbplats: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — kanal @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — skaparens profil: https://github.com/dovalexyz
