<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Meddelande om version 0.12.1** — vi undersöker ett problem i 0.12.1. Ladda inte ner eller använd 0.12.1 tills vidare. Nedladdningarna för **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) och äldre versioner är tillbaka**. Efter att du har installerat 0.11.0 stänger du av automatiska uppdateringar i **Inställningar > Om** genom att inaktivera **Uppdatera automatiskt**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · **Svenska** · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logotyp" width="180">

# NyxCord

**Discord på ditt sätt: glaskapslar, lila neon och animation överallt — verkligt lätt.**

[![Version 0.11.0](https://img.shields.io/badge/version-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licens PolyForm Noncommercial](https://img.shields.io/badge/licens-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lätt RAM](https://img.shields.io/badge/RAM-n%C3%A5gra%20tiotal%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Prestandameddelande**
>
> Den nuvarande versionen av NyxCord kan vara lite tyngre på grund av de riktiga glaseffekterna från **rust-glass**, men den är fortfarande lättare än original-Discord. Snart — och det dröjer inte länge — släpper vi **NyxCord Lite**, en version optimerad så mycket som möjligt för dem som sätter prestanda först. Den blir mindre snygg och stilfull, men byggd för att köras så lätt som möjligt.

## 📸 Förhandsvisning

🎨 **Gör det till ditt eget: anpassa tema, färger och gränssnitt på ditt sätt.**

<div align="center">

<h3>Startskärm</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Startskärm" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Inställningar</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Inställningar" width="100%">

<h3>3D-planet</h3>

<p><em>🌍 Dina servrar kretsar runt en 3D-planet du snurrar med musen — klicka på en server och se kanalerna med nya meddelanden.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D-planet" width="100%">

<h3>Temabutik</h3>

<p><em>🎨 Temabutik: välj en look och tillämpa den direkt, med ett klick — hela NyxCord byter ansikte.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Temabutik" width="100%">

<h3>Exempel på standardtema</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Exempel på standardtema" width="100%">

</div>

---


En native Discord-klient skriven i Rust, lätt, snabb och med egen design:
glaskapslar, rundade hörn, anpassningsbar neon och animation överallt —
utan att bli en belastning för datorn. I vila förbrukar NyxCord nästan
ingen processorkraft och håller sig på några tiotal MB RAM.

> Källkoden kommer snart att publiceras i det här repositoriet. Tills
> vidare dokumenterar den här sidan vad NyxCord redan har.

> 🪟 **Windows 10/11 tills vidare**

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
- Kapselfärg automatiskt från temat eller manuellt, **neon på kanterna** med färg, RGB-läge och styrka från 0 till 200 % samt förenklad genomskinlighet och oskärpa: bara tre kontroller — Genomskinlighet, Bakgrundsoskärpa och Kapselmarginal.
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
- **0.9.1** — Helt nytt gränssnitt, Rich Presence-panel, uppdateringar i appen och ett installationsprogram på 32 språk.
- **0.10.0** — Music Workspace helt borttaget (musiken flyttar till den separata **NyxSong**-appen, kommer snart); chatten hoppar inte längre upp eller fryser; anpassningar sparas nu korrekt; nyhetspopup-fönster visas bara en gång; förenklad genomskinlighet och oskärpa (tre kontroller); valfria automatiska uppdateringar som laddar ned den fristående körbara filen (reglage i Om); starta med Windows.
- **0.12.1** — Musikspelare från aktivitet (sök, nästa/föregående, paus och kopiera länk); **Viktigt**-bubbla för omnämnanden; tidslinje och media för konversationen; **3D-planet** med dina servrar i omloppsbana; **temabutik** med omedelbar tillämpning; fotoredigerare i bilagor; anpassad aktivitet med officiell logotyp och Test-läge utan ID; spara layout endast med valt namn; tom chatt, krasch vid svar, fast lila i teman och direkt permanent tystnad åtgärdade; kapseln blev kort.
- **0.11.0** — Musikspelare från aktivitet (sök, nästa/föregående, paus och kopiera länk); **Viktigt**-bubbla för omnämnanden; tidslinje och media för konversationen; **3D-planet** med dina servrar i omloppsbana; **temabutik** med omedelbar tillämpning; fotoredigerare i bilagor; anpassad aktivitet med officiell logotyp och Test-läge utan ID; spara layout endast med valt namn; tom chatt, krasch vid svar, fast lila i teman och direkt permanent tystnad åtgärdade; kapseln blev kort.

## Licens

Distribuerad under **PolyForm Noncommercial License 1.0.0** — användning,
ändring och delning är tillåtna för icke-kommersiella syften, med
bevarande av meddelandena i [licensen](../../LICENSE). Att sälja eller använda
den för att tjäna pengar är inte tillåtet.

## Länkar

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC