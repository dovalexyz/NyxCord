<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Hinweis zu Version 0.12.1** — wir untersuchen ein Problem in 0.12.1. Lade 0.12.1 vorerst nicht herunter und nutze sie nicht. Die Downloads für **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) und ältere Versionen sind zurück**. Deaktiviere nach der Installation von 0.11.0 die automatischen Updates unter **Einstellungen > Über**, indem du **Automatisch aktualisieren** ausschaltest.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · **Deutsch** · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord-Logo" width="180">

# NyxCord

**Discord auf deine Art: Glaskapseln, lila Neon und Animation überall — wirklich leicht.**

[![Version 0.11.0](https://img.shields.io/badge/version-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Lizenz PolyForm Noncommercial](https://img.shields.io/badge/lizenz-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Wenig RAM](https://img.shields.io/badge/RAM-einige%20Dutzend%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Hinweis zur Leistung**
>
> Die aktuelle Version von NyxCord kann wegen der echten Glaseffekte von **rust-glass** etwas schwerer sein, bleibt aber leichter als das originale Discord. Bald — und es wird nicht lange dauern — veröffentlichen wir **NyxCord Lite**, eine maximal optimierte Version für alle, denen Leistung am wichtigsten ist. Sie wird weniger schön und stylisch sein, dafür aber so leicht wie möglich laufen.

## 📸 Vorschau

🎨 **Mach es zu deinem: Personalisiere Theme, Farben und Oberfläche nach deinem Geschmack.**

<div align="center">

<h3>Startbildschirm</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Startbildschirm" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Einstellungen</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Einstellungen" width="100%">

<h3>3D-Planet</h3>

<p><em>🌍 Deine Server kreisen um einen 3D-Planeten, den du mit der Maus drehst — klicke auf einen Server und sieh die Kanäle mit neuen Nachrichten.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D-Planet" width="100%">

<h3>Theme-Store</h3>

<p><em>🎨 Theme-Store: Wähle einen Look und wende ihn sofort mit einem Klick an — ganz NyxCord bekommt ein neues Gesicht.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Theme-Store" width="100%">

<h3>Beispiel: Standard-Theme</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Beispiel: Standard-Theme" width="100%">

</div>

---


Ein nativer Discord-Client, geschrieben in Rust, leicht, schnell und mit
eigenem Design: Glaskapseln, abgerundete Ecken, anpassbares Neon und
Animation überall — ohne den Computer zu belasten. Im Leerlauf verbraucht
NyxCord fast keine Prozessorleistung und bleibt bei einigen Dutzend MB RAM.

> Der Quellcode wird bald in diesem Repository veröffentlicht. Bis dahin
> dokumentiert diese Seite, was NyxCord bereits kann.

> 🪟 **Windows 10/11 vorerst**

## Wichtiger Hinweis

NyxCord ist ein **inoffizieller** Client und steht in keiner Verbindung zu
Discord Inc. Die Nutzung inoffizieller Clients kann gegen die
Nutzungsbedingungen von Discord verstoßen und zu einer Einschränkung oder
Sperrung des Kontos führen. Die Nutzung erfolgt auf eigenes Risiko.

Das Projekt ist kostenlos und nicht kommerziell (siehe die [Lizenz](../../LICENSE)).
Kostenpflichtige Discord-Funktionen wie Nitro werden weiterhin von Discord
verkauft: Jeder Kauf-Button führt zur offiziellen Website, in NyxCord wird
nichts abgerechnet.

## Was NyxCord kann

### Design und Anpassung

- Eigene Oberfläche in **Glaskapseln** mit blur, Servern horizontal oben
  und **Tabs im Browserstil** (Symbol, Titel und X in jedem Tab, mit
  „+“-Button zum Öffnen eines neuen).
- **Estilo iOS 28**: die Glasoption der Oberfläche, getrennt vom Layout.
- Weiße, graue, dunkle, Onyx- und Violet-Themes, angewendet auf den ganzen
  Client, farbige Themes und ein **Editor für eigene Themes** mit bis zu
  10 Farben in kleinen Kreisen, Farbverlauf mit diagonaler, vertikaler
  oder horizontaler Richtung und echter Maximalfarbe (Schwarz ist wirklich
  `#000`).
- **Hintergrundbild** getrennt für die Einstellungen und den Startbildschirm
  (bis 8K, mit Hinweis auf das empfohlene Maximum von 4K).
- Kapselfarbe automatisch nach Theme oder manuell, **Neon an den Rändern** mit Farbe, RGB-Modus und Stärke von 0 bis 200 % sowie vereinfachte Transparenz und Unschärfe: nur drei Regler — Transparenz, Hintergrundunschärfe und Kapselabstand.
- Rund 10 Formen für Serversymbole und **66 Varianten des App-Symbols**
  (Standard, Farben, Länderflaggen, Emojis und mehr).
- **Eigene Schriftarten**: Windows-Schriftarten und Import einer
  Schriftdatei, dazu eine eigene Textfarbe.
- Pop-ups als Glaskapsel, Scrollbalken passend zum Theme, sehr rundes
  Textfeld und klarer Kontrast zwischen gelesenen und ungelesenen Kanälen.
- Login in eigenem dunkellila Look über der offiziellen Discord-Loginseite
  (Formular, QR, captcha und MFA bleiben unverändert).
- Aussehen und Layout in einer Datei speichern und laden, um deinen Look
  auf einen anderen PC mitzunehmen.

### Layout-Editor („Layouts verschieben“)

- Wähle eine beliebige Kapsel oder Card und verschiebe sie, ändere ihre
  Größe und Farbe live, mit Bearbeitungspanel in der Bildschirmmitte.
- Verschieben bewegt die Darstellung **und** den klickbaren Bereich
  zusammen; das Element bleibt im richtigen Verhältnis verankert und
  verschwindet nicht bei Zoom- oder Abstandsänderungen.
- Gilt für Startbildschirm, Einstellungen, Profil, Server und die
  wichtigsten Pop-ups. Tastenkürzel: `Ctrl+Shift+L`.

### Bewegung und Animation

- **wobbly**-Effekt im compiz-Stil bei Fenstern und Kapseln, mit eigenem Toggle.
- Sanfte Animationen beim Wechsel von Bildschirm, Tab und Konto, die auch
  bei schnellen Klicks flüssig bleiben.
- Option, alle Animationen zu entfernen, für alle, die es lieber ganz
  schlicht mögen.

### Alltagsfunktionen

- **Favoriten ohne Limit** (Option „Favoritenlimit aufheben“, nur lokal):
  Personen, Kanäle und Calls anheften; angeheftete DMs lassen sich in der
  Liste nach oben und unten verschieben.
- **Schneller Kontowechsel** in eigener Kapsel, auch durch Scrollen darüber,
  mit Benachrichtigungs-Card für DMs und Erwähnungen der anderen Konten.
- Gesendete Nachrichten **rechts**, im Messenger-Stil, mit ausgerichtetem
  Foto, Nickname, Server-Tag und Uhrzeit (Toggle unter Aussehen).
- Pfeil nach unten im Chat holt deine zuletzt gesendete Nachricht zurück.
- Server mit einem Klick stummschalten, Servereinstellungen direkt per
  Linksklick und Posteingang im NyxCord-Layout.
- „bloop“-Sound beim Klicken, mit Import eines eigenen Sounds.
- Neu gestalteter **Prozess-Viewer**, mit einfachem Modus und Nerd-Modus.
- Testmodus für Apps unter Entwickler (ID einfügen und bestätigen).
- Versteckte Easter Eggs für alle, die zu oft auf das Logo klicken oder
  das richtige Wort eingeben.

### Sprache und Nachrichten

- **Natives Fake Voice**: Fake Mute und Fake Deafen zusammen und
  synchronisiert in den Pop-ups für Mikrofon und Kopfhörer, mit Tutorial
  in den Einstellungen und optionalem Tastenkürzel.
- **Fake Message**: Ändere das Aussehen einer Nachricht nur auf deinem
  Bildschirm, ohne etwas an Discord zu senden.

### Sprachen

- Neue Funktionen erscheinen in derselben Version übersetzt in **alle
  Sprachen der App**, entsprechend der im Konto eingestellten Sprache.
  Brasilianisches Portugiesisch ist die Ausgangssprache des Projekts.

## Versionsverlauf

- **0.2** — NyxCord entsteht: eigener Name, eigenes Logo und eigene
  ausführbare Datei, Tabs im Browserstil, Server horizontal, Violet-Theme
  und lokale Abzeichen.
- **0.3** — Glas in den Einstellungen und NyxCord-Layout in Kapseln.
- **0.4** — Themes, Hintergrundbild, einstellbares blur und Neon,
  pillenförmiges Textfeld, Kapsel-Pop-ups und farbiger Theme-Editor.
- **0.5** — Getrennte Hintergründe, Standardabstand von 14px, Freunde in
  drei Kapseln, Farbe und Farbverlauf der Kapseln, Formen für
  Serversymbole, RGB-Neon, schneller Kontowechsel und lokale Favoriten
  ohne Limit.
- **0.6** — Layout-Editor, volle Farbe im eigenen Theme,
  Einfügen-Button, Posteingang, abgerundete Header, Kontrast für gelesene
  Kanäle und Prozess-Viewer.
- **0.7** — Natives Fake Voice, Fake Message, eigene Schriftarten, eigene
  Textfarbe, 66 Varianten des App-Symbols, Neonstärke von 0 bis 200 % und
  getrennte Transparenzen für Card und Pop-Up.
- **0.8** — RGB-Neon bei allen Neons, Benachrichtigungspunkt vor dem Neon,
  abgerundeter Server-Header, Music Workspace mit YouTube, bloop beim
  Klicken, Aussehen und Layout speichern/laden, Nachrichten rechts,
  Benachrichtigungen anderer Konten, Flaggen-Symbole von 202 Ländern und
  Gebieten, Glas in „Estilo iOS 28“ umbenannt und wobbly-Animation.
- **0.9.1** — Komplett neue Oberfläche, Rich-Presence-Panel, Updates in der App und ein Installer in 32 Sprachen.
- **0.10.0** — Music Workspace komplett entfernt (Musik zieht in die separate **NyxSong**-App um, demnächst); der Chat springt nicht mehr nach oben und friert nicht mehr ein; Anpassungen werden jetzt richtig gespeichert; Neuigkeiten-Pop-ups erscheinen nur einmal; vereinfachte Transparenz und Unschärfe (drei Regler); optionale automatische Updates, die die eigenständige ausführbare Datei herunterladen (Schalter in „Über“); mit Windows starten.
- **0.12.1** — Musikplayer aus der Aktivität (Suchen, Weiter/Zurück, Pause und Link kopieren); **Wichtig**-Blase für Erwähnungen; Zeitleiste und Medien der Unterhaltung; **3D-Planet** mit deinen Servern in der Umlaufbahn; **Theme-Shop** mit sofortiger Anwendung; Fotoeditor in Anhängen; benutzerdefinierte Aktivität mit offiziellem Logo und Testmodus ohne ID; Layout nur mit dem gewählten Namen speichern; leerer Chat, Absturz beim Antworten, festes Lila in Themes und direktes dauerhaftes Stummschalten behoben; Kapsel wurde zur Karte.
- **0.11.0** — Musikplayer aus der Aktivität (Suchen, Weiter/Zurück, Pause und Link kopieren); **Wichtig**-Blase für Erwähnungen; Zeitleiste und Medien der Unterhaltung; **3D-Planet** mit deinen Servern in der Umlaufbahn; **Theme-Shop** mit sofortiger Anwendung; Fotoeditor in Anhängen; benutzerdefinierte Aktivität mit offiziellem Logo und Testmodus ohne ID; Layout nur mit dem gewählten Namen speichern; leerer Chat, Absturz beim Antworten, festes Lila in Themes und direktes dauerhaftes Stummschalten behoben; Kapsel wurde zur Karte.

## Lizenz

Vertrieben unter der **PolyForm Noncommercial License 1.0.0** — Nutzung,
Änderung und Weitergabe sind für nicht kommerzielle Zwecke erlaubt, unter
Beibehaltung der Hinweise der [Lizenz](../../LICENSE). Verkaufen oder damit
Geld verdienen ist nicht erlaubt.

## Links

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC