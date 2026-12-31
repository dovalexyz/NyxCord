<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Melding over versie 0.12.1** — we onderzoeken een probleem in 0.12.1. Download of gebruik 0.12.1 voorlopig niet. De downloads voor **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) en oudere versies zijn terug**. Schakel na het installeren van 0.11.0 automatische updates uit in **Instellingen > Over** door **Automatisch updaten** uit te zetten.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · **Nederlands** · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-logo" width="180">

# NyxCord

**Discord op jouw manier: glascapsules, paarse neon en animatie overal — echt licht.**

[![Versie 0.11.0](https://img.shields.io/badge/versie-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licentie PolyForm Noncommercial](https://img.shields.io/badge/licentie-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Licht RAM-gebruik](https://img.shields.io/badge/RAM-tientallen%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Prestatiemelding**
>
> De huidige versie van NyxCord kan iets zwaarder zijn door de echte glaseffecten van **rust-glass**, maar blijft lichter dan de originele Discord. Binnenkort — en het duurt niet lang — brengen we **NyxCord Lite** uit, een maximaal geoptimaliseerde versie voor wie prestaties vooropstelt. Deze wordt minder mooi en stijlvol, maar zo licht mogelijk om te draaien.

## 📸 Voorbeelden

🎨 **Maak het van jou: personaliseer thema, kleuren en interface op jouw manier.**

<div align="center">

<h3>Startscherm</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Startscherm" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Instellingen</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Instellingen" width="100%">

<h3>3D-planeet</h3>

<p><em>🌍 Je servers in een baan om een 3D-planeet die je met de muis draait — klik op een server en zie de kanalen met nieuwe berichten.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D-planeet" width="100%">

<h3>Themawinkel</h3>

<p><em>🎨 Themawinkel: kies een look en pas hem meteen toe, met één klik — heel NyxCord krijgt een nieuw gezicht.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Themawinkel" width="100%">

<h3>Voorbeeld van standaardthema</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Voorbeeld van standaardthema" width="100%">

</div>

---


Een native Discord-client geschreven in Rust, licht, snel en met een eigen
design: glascapsules, afgeronde hoeken, aanpasbare neon en animatie
overal — zonder een last voor je computer te worden. In rust verbruikt
NyxCord bijna geen processor en blijft het bij tientallen MB RAM.

> De broncode wordt binnenkort in deze repository gepubliceerd. Voorlopig
> documenteert deze pagina wat NyxCord al heeft.

> 🪟 **Windows 10/11 voorlopig**

## Belangrijke waarschuwing

NyxCord is een **onofficiële** client en heeft geen enkele band met
Discord Inc. Het gebruik van onofficiële clients kan de
servicevoorwaarden van Discord schenden en kan leiden tot beperking of
een ban van je account. Gebruik op eigen risico.

Het project is gratis en zonder commerciële doeleinden (zie de [licentie](../../LICENSE)).
Betaalde Discord-functies, zoals Nitro, worden nog steeds door Discord
verkocht: elke koopknop leidt naar de officiële site, er wordt niets
binnen NyxCord in rekening gebracht.

## Wat NyxCord heeft

### Design en personalisatie

- Eigen interface in **glascapsules** met blur, servers horizontaal
  bovenaan en **tabbladen in browserstijl** (pictogram, titel en X in elk
  tabblad, met een "+"-knop om een nieuw tabblad te openen).
- **Estilo iOS 28**: de glasoptie van de interface, los van de lay-out.
- Witte, grijze, donkere, Onyx- en Violet-thema's toegepast op de hele
  client, kleurrijke thema's en een **maker voor eigen thema's** met tot
  10 kleuren in bolletjes, verloop met diagonale, verticale of horizontale
  richting en echte maximale kleur (zwart is echt `#000`).
- **Achtergrondafbeelding** apart voor de Instellingen en het startscherm
  (tot 8K, met waarschuwing voor het aanbevolen maximum van 4K).
- Capsulekleur automatisch uit het thema of handmatig, **neon aan de randen** met kleur, RGB-modus en sterkte van 0 tot 200%, en vereenvoudigde transparantie en vervaging: slechts drie bedieningselementen — Transparantie, Achtergrondvervaging en Capsulemarge.
- Ongeveer 10 vormen voor serverpictogrammen en **66 varianten van het
  app-pictogram** (standaard, kleuren, vlaggen van landen, emoji's en meer).
- **Eigen lettertypen**: Windows-lettertypen en import van een
  lettertypebestand, plus eigen kleur voor teksten.
- Pop-ups als glascapsule, schuifbalk die het thema volgt, heel rond
  tekstvak en duidelijk contrast tussen gelezen en ongelezen kanaal.
- Inloggen met eigen donkerpaarse look over de officiële inlogpagina van
  Discord (formulier, QR, captcha en MFA intact).
- Uiterlijk en lay-out opslaan en laden in een bestand, om je look mee te
  nemen naar een andere pc.

### Lay-outeditor ("Lay-outs verplaatsen")

- Selecteer een capsule of card en verplaats hem, pas de grootte aan en
  verander de kleur van dat onderdeel live, met bewerkingspaneel in het
  midden van het scherm.
- Verplaatsen verplaatst het ontwerp **en** het klikbare gebied samen;
  het onderdeel blijft in de juiste verhouding verankerd en verdwijnt
  niet bij verandering van zoom of marge.
- Geldt voor startscherm, Instellingen, profiel, server en de
  belangrijkste pop-ups. Sneltoets: `Ctrl+Shift+L`.

### Beweging en animatie

- **wobbly**-effect in compiz-stijl op vensters en capsules, met eigen toggle.
- Soepele animaties bij wisselen van scherm, tabblad en account, die
  vloeiend blijven zelfs bij snelle klikken.
- Optie om alle animaties te verwijderen voor wie alles liever strak heeft.

### Dagelijkse functies

- **Favorieten zonder limiet** (optie "Favorietenlimiet doorbreken",
  alleen lokaal): zet personen, kanalen en calls vast; een vastgezette DM
  kan in de lijst omhoog en omlaag.
- **Snel wisselen van account** in een eigen capsule, ook door erover te
  scrollen, met meldingscard voor DM's en vermeldingen van de andere accounts.
- Verzonden berichten **rechts**, in messengerstijl, met uitgelijnde foto,
  nickname, servertag en tijd (toggle in Uiterlijk).
- Pijl omlaag in de chat haalt het laatste bericht terug dat je hebt verzonden.
- Server dempen met één klik, Serverinstellingen direct met linkermuisknop
  en inbox in de NyxCord-lay-out.
- "bloop"-geluid bij klikken, met import van een eigen geluid.
- **Procesviewer** opnieuw ontworpen, met Eenvoudige modus en Nerd-modus.
- Testmodus voor apps in Ontwikkelaar (plak het ID en bevestig).
- Verborgen easter eggs voor wie te veel op het logo klikt of het juiste
  woord typt.

### Spraak en berichten

- **Native Fake Voice**: Fake Mute en Fake Deafen samen en gesynchroniseerd
  in de pop-ups van microfoon en koptelefoon, met tutorial in de
  Instellingen en optionele sneltoets.
- **Fake Message**: bewerk het uiterlijk van een bericht alleen op jouw
  scherm, zonder iets naar Discord te sturen.

### Talen

- Nieuwe functies worden in dezelfde versie vertaald geboren voor **alle
  talen van de app**, volgens de taal die op het account is ingesteld.
  Braziliaans-Portugees is de brontaal van het project.

## Versiegeschiedenis

- **0.2** — NyxCord wordt geboren: eigen naam, logo en uitvoerbaar
  bestand, tabbladen in browserstijl, servers horizontaal, Violet-thema
  en lokale badges.
- **0.3** — Glas in de Instellingen en NyxCord-lay-out in capsules.
- **0.4** — Thema's, achtergrondafbeelding, regelbare blur en neon,
  pilvormig tekstvak, capsulepop-ups en kleurrijke themamaker.
- **0.5** — Aparte achtergronden, standaardmarge van 14px, Vrienden in
  drie capsules, kleur en verloop van de capsules, vormen voor
  serverpictogrammen, RGB-neon, snel wisselen van account en lokale
  favorieten zonder limiet.
- **0.6** — Lay-outeditor, volledige kleur in het eigen thema,
  Plakken-knop, inbox, afgeronde headers, contrast voor gelezen kanaal
  en procesviewer.
- **0.7** — Native Fake Voice, Fake Message, eigen lettertypen, eigen
  tekstkleur, 66 varianten van het app-pictogram, neonsterkte van 0 tot
  200% en aparte transparanties voor Card en Pop-Up.
- **0.8** — RGB-neon op alle neons, meldingsbolletje vóór de neon,
  afgeronde serverheader, Music Workspace met YouTube, bloop bij klikken,
  uiterlijk en lay-out opslaan/laden, berichten rechts, meldingen van
  andere accounts, vlagpictogrammen van 202 landen en gebieden, glas
  hernoemd naar "Estilo iOS 28" en wobbly-animatie.
- **0.9.1** — Volledig nieuwe interface, Rich Presence-paneel, updates in de app en een installatieprogramma in 32 talen.
- **0.10.0** — Music Workspace volledig verwijderd (muziek verhuist naar de aparte **NyxSong**-app, binnenkort); chat springt niet meer omhoog en bevriest niet meer; aanpassingen worden nu goed opgeslagen; nieuwspop-ups verschijnen maar één keer; vereenvoudigde transparantie en vervaging (drie bedieningselementen); optionele automatische updates die het losse uitvoerbare bestand downloaden (schakelaar in Over); starten met Windows.
- **0.12.1** — Muziekspeler van activiteit (zoeken, volgende/vorige, pauzeren en link kopiëren); **Belangrijk**-bubbel voor vermeldingen; tijdlijn en media van gesprek; **3D-planeet** met je servers in een baan; **themashop** met direct toepassen; foto-editor in bijlagen; aangepaste activiteit met officieel logo en Testmodus zonder ID; lay-out opslaan met alleen de gekozen naam; lege chat, crash bij antwoorden, vast paars in thema's en direct permanent dempen opgelost; capsule werd kaart.
- **0.11.0** — Muziekspeler van activiteit (zoeken, volgende/vorige, pauzeren en link kopiëren); **Belangrijk**-bubbel voor vermeldingen; tijdlijn en media van gesprek; **3D-planeet** met je servers in een baan; **themashop** met direct toepassen; foto-editor in bijlagen; aangepaste activiteit met officieel logo en Testmodus zonder ID; lay-out opslaan met alleen de gekozen naam; lege chat, crash bij antwoorden, vast paars in thema's en direct permanent dempen opgelost; capsule werd kaart.

## Licentie

Gedistribueerd onder de **PolyForm Noncommercial License 1.0.0** —
gebruik, wijziging en delen zijn toegestaan voor niet-commerciële
doeleinden, met behoud van de vermeldingen in de [licentie](../../LICENSE).
Verkopen of gebruiken om geld te verdienen is niet toegestaan.

## Links

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC