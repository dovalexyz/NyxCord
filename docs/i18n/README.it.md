<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Avviso sulla versione 0.12.1** — stiamo indagando su un problema nella 0.12.1. Per ora non scaricare né usare la 0.12.1. I download della **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) e delle versioni precedenti sono tornati**. Dopo aver installato la 0.11.0, disattiva gli aggiornamenti automatici in **Impostazioni > Informazioni**, spegnendo **Aggiorna automaticamente**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Italiano** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo di NyxCord" width="180">

# NyxCord

**Discord a modo tuo: capsule di vetro, neon viola e animazione ovunque — leggero davvero.**

[![Versione 0.11.0](https://img.shields.io/badge/versione-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licenza PolyForm Noncommercial](https://img.shields.io/badge/licenza-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM leggera](https://img.shields.io/badge/RAM-decine%20di%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Avviso sulle prestazioni**
>
> La versione attuale di NyxCord può essere un po’ più pesante a causa degli effetti di vetro reale di **rust-glass**, ma resta più leggera del Discord originale. Presto — e non ci vorrà molto — rilasceremo **NyxCord Lite**, una versione ottimizzata al massimo per chi mette le prestazioni al primo posto. Sarà meno bella e stilosa, ma progettata per essere il più leggera possibile.

## 📸 Anteprime

🎨 **Personalizzalo a modo tuo: tema, colori e interfaccia li scegli tu.**

<div align="center">

<h3>Schermata iniziale</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Schermata iniziale" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Impostazioni</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Impostazioni" width="100%">

<h3>Pianeta 3D</h3>

<p><em>🌍 I tuoi server in orbita attorno a un pianeta 3D che ruoti con il mouse: clicca un server e guarda i canali con nuovi messaggi.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — Pianeta 3D" width="100%">

<h3>Negozio di temi</h3>

<p><em>🎨 Negozio di temi: scegli un look e applicalo subito, con un clic — tutto NyxCord cambia faccia.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Negozio di temi" width="100%">

<h3>Esempio di tema predefinito</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Esempio di tema predefinito" width="100%">

</div>

---


Client Discord nativo scritto in Rust, leggero, veloce e con un design proprio:
capsule di vetro, angoli arrotondati, neon personalizzabile e animazione
ovunque — senza diventare un peso per il computer. A riposo, NyxCord consuma quasi niente di
processore e resta nell'ordine delle decine di MB di RAM.

> Il codice sorgente sarà pubblicato in questo repository a breve. Per ora,
> questa pagina documenta ciò che NyxCord ha già.

> 🪟 **Windows 10/11 per ora**

## Avviso importante

NyxCord è un client **non ufficiale** e non ha alcun legame con
Discord Inc. Usare client non ufficiali può violare i Termini di Servizio di
Discord e può comportare restrizioni o il ban dell'account. Usalo a tuo
rischio e pericolo.

Il progetto è gratuito e senza scopi commerciali (vedi la [licenza](../../LICENSE)).
Le funzioni a pagamento di Discord, come Nitro, continuano a essere vendute da
Discord: qualsiasi pulsante di acquisto porta al sito ufficiale, non viene addebitato nulla
dentro NyxCord.

## Cosa ha NyxCord

### Design e personalizzazione

- Interfaccia propria in **capsule di vetro** con blur, server in
  orizzontale in alto e **schede stile browser** (icona, titolo e X su ogni
  scheda, con pulsante "+" per aprirne una nuova).
- **Estilo iOS 28**: l'opzione vetro dell'interfaccia, separata dal layout.
- Temi bianco, grigio, scuro, Onyx e Violet applicati a tutto il client,
  temi colorati e **creatore di temi personalizzati** con fino a 10 colori in
  pallini, gradiente con direzione diagonale, verticale o orizzontale e colore
  massimo vero (il nero è davvero `#000`).
- **Immagine di sfondo** separata per le Impostazioni e per la schermata iniziale
  (accetta fino a 8K, con avviso di massimo consigliato di 4K).
- Colore delle capsule automatico dal tema o manuale, **neon sui bordi** con colore, modalità RGB e intensità da 0 a 200%, e trasparenza e sfocatura semplificate: solo tre controlli — Trasparenza, Sfocatura dello sfondo e Margine delle capsule.
- Circa 10 forme di icona del server e **66 varianti di icona
  dell'applicazione** (predefinita, colori, bandiere di paesi, emoji e altro).
- **Font personalizzati**: font di Windows e importazione di file di
  font, oltre al colore personalizzato dei testi.
- Pop-up in capsula di vetro, barra di scorrimento che segue il tema, casella di
  testo ben rotonda e contrasto netto tra canale letto e non letto.
- Accesso con aspetto proprio viola scuro sopra la pagina ufficiale di accesso di
  Discord (modulo, QR, captcha e MFA intatti).
- Salvare e caricare aspetto e layout in un file, per portare il tuo stile
  su un altro PC.

### Editor di layout ("Sposta layout")

- Seleziona qualsiasi capsula o scheda e sposta, ridimensiona e cambia il colore di
  quel pezzo in tempo reale, con pannello di modifica al centro dello schermo.
- Spostare muove il disegno **e** l'area cliccabile insieme; il pezzo resta ancorato nella
  proporzione giusta e non sparisce cambiando zoom o margine.
- Vale per schermata iniziale, Impostazioni, profilo, server e pop-up
  principali. Scorciatoia: `Ctrl+Shift+L`.

### Movimento e animazione

- Effetto **wobbly** stile compiz su finestre e capsule, con interruttore proprio.
- Animazioni fluide di cambio schermata, scheda e account, che restano fluide
  anche con clic rapidi.
- Opzione per rimuovere tutte le animazioni per chi preferisce tutto secco.

### Funzioni di tutti i giorni

- **Preferiti senza limite** (opzione "Rompi limite dei preferiti", solo locale):
  fissa persone, canali e chiamate; un DM fissato può salire e scendere nella lista.
- **Cambio rapido di account** nella sua capsula, anche scorrendo
  sopra di essa, con scheda di notifica di DM e menzioni degli altri account.
- Messaggi inviati **a destra**, stile messaggistica, con foto, nickname, tag del
  server e orario allineati (interruttore in Aspetto).
- La freccia giù nella chat recupera l'ultimo messaggio che hai inviato.
- Silenziare un server con un clic, Impostazioni del server direttamente con
  clic sinistro e posta in arrivo nel layout NyxCord.
- Suono "bloop" al clic, con importazione di suono personalizzato.
- **Visualizzatore di processi** ridisegnato, con Modalità semplice e Modalità nerd.
- Modalità test delle applicazioni in Sviluppatore (incolla l'ID e conferma).
- Easter egg nascosti per chi clicca troppo sul logo o digita la
  parola giusta.

### Voce e messaggi

- **Fake Voice nativo**: Fake Mute e Fake Deafen insieme e sincronizzati nei
  pop-up del microfono e delle cuffie, con tutorial nelle Impostazioni e scorciatoia
  opzionale.
- **Fake Message**: modifica l'aspetto di un messaggio solo sul tuo schermo, senza
  inviare nulla a Discord.

### Lingue

- Le funzioni nuove nascono tradotte in **tutte le lingue dell'applicazione**
  nella stessa versione, seguendo la lingua impostata sull'account. Il portoghese
  brasiliano è la lingua di origine del progetto.

## Cronologia delle versioni

- **0.2** — Nasce NyxCord: nome, logo ed eseguibile propri, schede stile
  browser, server in orizzontale, tema Violet e badge locali.
- **0.3** — Vetro nelle Impostazioni e layout NyxCord a capsule.
- **0.4** — Temi, immagine di sfondo, blur e neon regolabili, casella di testo a
  pillola, pop-up a capsula e creatore di temi colorati.
- **0.5** — Sfondi separati, margine predefinito di 14px, Amici in tre capsule,
  colore e gradiente delle capsule, forme di icona del server, neon RGB, cambio
  rapido di account e preferiti locali senza limite.
- **0.6** — Editor di layout, colore completo nel tema personalizzato, pulsante
  Incolla, posta in arrivo, intestazioni arrotondate, contrasto del canale letto e
  visualizzatore di processi.
- **0.7** — Fake Voice nativo, Fake Message, font personalizzati, colore
  personalizzato dei testi, 66 varianti di icona dell'applicazione, intensità del
  neon da 0 a 200% e trasparenze separate di Card e Pop-Up.
- **0.8** — Neon RGB su tutti i neon, pallino di notifica davanti al
  neon, intestazione del server arrotondata, Music Workspace con YouTube, bloop
  al clic, salvare/caricare aspetto e layout, messaggi a destra,
  notifiche di altri account, icone bandiera di 202 paesi e
  territori, vetro rinominato "Estilo iOS 28" e animazione wobbly.
- **0.9.1** — Interfaccia completamente nuova, pannello Rich Presence, aggiornamenti nell'app e programma di installazione in 32 lingue.
- **0.10.0** — Music Workspace rimosso del tutto (la musica passa all'app separata **NyxSong**, in arrivo); la chat non salta più in alto né si blocca; le personalizzazioni ora si salvano correttamente; i pop-up delle novità compaiono solo una volta; trasparenza e sfocatura semplificate (tre controlli); aggiornamenti automatici opzionali che scaricano l'eseguibile autonomo (interruttore in Informazioni); avvio con Windows.
- **0.12.1** — Player musicale dell'attività (cerca, successiva/precedente, pausa e copia link); bolla **Importante** per le menzioni; cronologia e media della conversazione; **Pianeta 3D** con i tuoi server in orbita; **negozio di temi** con applicazione immediata; editor foto negli allegati; attività personalizzata con logo ufficiale e modalità Test senza ID; salva layout solo con il nome scelto; chat vuota, crash rispondendo, viola fisso nei temi e silenzia diretto permanente corretti; la capsula è diventata scheda.
- **0.11.0** — Player musicale dell'attività (cerca, successiva/precedente, pausa e copia link); bolla **Importante** per le menzioni; cronologia e media della conversazione; **Pianeta 3D** con i tuoi server in orbita; **negozio di temi** con applicazione immediata; editor foto negli allegati; attività personalizzata con logo ufficiale e modalità Test senza ID; salva layout solo con il nome scelto; chat vuota, crash rispondendo, viola fisso nei temi e silenzia diretto permanente corretti; la capsula è diventata scheda.

## Licenza

Distribuito sotto la **PolyForm Noncommercial License 1.0.0** — uso, modifica e
condivisione consentiti per scopi non commerciali, mantenendo gli avvisi della
[licenza](../../LICENSE). Venderlo o usarlo per guadagnare non è consentito.

## Link

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC