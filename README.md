<div align="center">

**English (US)** · [Português (Brasil)](README.pt-BR.md) · [English (UK)](docs/i18n/README.en-GB.md) · [Español (España)](docs/i18n/README.es-ES.md) · [Español (Latinoamérica)](docs/i18n/README.es-419.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Italiano](docs/i18n/README.it.md) · [Nederlands](docs/i18n/README.nl.md) · [Polski](docs/i18n/README.pl.md) · [Русский](docs/i18n/README.ru.md) · [Українська](docs/i18n/README.uk.md) · [Türkçe](docs/i18n/README.tr.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [简体中文](docs/i18n/README.zh-CN.md) · [繁體中文](docs/i18n/README.zh-TW.md) · [Български](docs/i18n/README.bg.md) · [Čeština](docs/i18n/README.cs.md) · [Dansk](docs/i18n/README.da.md) · [Ελληνικά](docs/i18n/README.el.md) · [Suomi](docs/i18n/README.fi.md) · [हिन्दी](docs/i18n/README.hi.md) · [Hrvatski](docs/i18n/README.hr.md) · [Magyar](docs/i18n/README.hu.md) · [Bahasa Indonesia](docs/i18n/README.id.md) · [Lietuvių](docs/i18n/README.lt.md) · [Norsk](docs/i18n/README.no.md) · [Română](docs/i18n/README.ro.md) · [Svenska](docs/i18n/README.sv-SE.md) · [ไทย](docs/i18n/README.th.md) · [Tiếng Việt](docs/i18n/README.vi.md)

</div>
<div align="center">

<img src="assets/logo.png" alt="NyxCord logo" width="180">

# NyxCord

**Discord your way: glass capsules, purple neon, and animation everywhere — truly lightweight.**

[![Version 0.8](https://img.shields.io/badge/version-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 in development](https://img.shields.io/badge/0.9-in%20development-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![License PolyForm Noncommercial](https://img.shields.io/badge/license-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lightweight RAM](https://img.shields.io/badge/RAM-dozens%20of%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

A native Discord client written in Rust, lightweight, fast, and with its own design:
glass capsules, rounded corners, customizable neon, and animation
everywhere — without becoming a burden on your computer. When idle, NyxCord uses almost no
CPU and stays in the range of just dozens of MB of RAM.

> The source code will be published in this repository soon. For now,
> this page documents what NyxCord already has.

## Important notice

NyxCord is an **unofficial** client and has no affiliation with
Discord Inc. Using unofficial clients may violate Discord's Terms of Service
and may result in your account being restricted or banned. Use it at your
own risk.

The project is free and non-commercial (see the [license](LICENSE)).
Paid Discord features, such as Nitro, are still sold by
Discord: any purchase button leads to the official website, and nothing is charged
inside NyxCord.

## What NyxCord has

### Design and customization

- Its own interface in **glass capsules** with blur, servers arranged
  horizontally at the top, and **browser-style tabs** (icon, title, and X on each
  tab, with a "+" button to open a new one).
- **Estilo iOS 28**: the glass option for the interface, separate from the layout.
- White, gray, dark, Onyx, and Violet themes applied across the entire client,
  colorful themes, and a **custom theme creator** with up to 10 colors in
  dots, gradients with diagonal, vertical, or horizontal direction, and true maximum
  color (black is really `#000`).
- **Background image** set separately for Settings and for the home screen
  (supports up to 8K, with a warning that 4K is the recommended maximum).
- Capsule color automatic from the theme or manual, **neon on the edges** with
  color, RGB mode, and strength from 0 to 200%, separate transparency for Card and
  Pop-Up, and adjustable blur on cards and capsules.
- Adjustable capsule margin while keeping everything aligned at any value.
- About 10 server icon shapes and **66 app icon variants**
  (default, colors, country flags, emojis, and more).
- **Custom fonts**: Windows fonts and font file importing, plus custom
  text color.
- Glass capsule pop-ups, a scrollbar that follows the theme, a very round text
  box, and clear contrast between read and unread channels.
- Login with its own dark purple look over Discord's official login page
  (form, QR, captcha, and MFA intact).
- Save and load appearance and layout to a file, to take your look
  to another PC.

### Layout editor ("Move layouts")

- Select any capsule or card and move, resize, and change the color of
  that piece live, with an editing panel in the center of the screen.
- Moving moves the visuals **and** the clickable area together; the piece stays anchored at the
  right proportion and doesn't disappear when you change zoom or margin.
- Works for the home screen, Settings, profile, server, and main
  pop-ups. Shortcut: `Ctrl+Shift+L`.

### Motion and animation

- Compiz-style **wobbly** effect on windows and capsules, with its own toggle.
- Smooth screen, tab, and account switching animations that stay fluid
  even with rapid clicks.
- Option to remove all animations for those who prefer everything plain.

### Everyday features

- **Unlimited favorites** ("Break favorites limit" option, local only):
  pin people, channels, and calls; a pinned DM can move up and down the list.
- **Quick account switching** in its own capsule, including scrolling
  over it, with a notification card for DMs and mentions from other accounts.
- Sent messages **on the right**, messenger-style, with photo, nickname, server tag, and
  time aligned (toggle in Appearance).
- The down arrow in chat brings back the last message you sent.
- Mute a server with one click, Server Settings directly on
  left click, and an inbox in the NyxCord layout.
- "bloop" sound when clicking, with custom sound importing.
- Redesigned **process viewer**, with Simple mode and Nerd mode.
- App test mode in Developer (paste the ID and confirm).
- Hidden easter eggs for those who click the logo too much or type the
  right word.

### Voice and messages

- **Native Fake Voice**: Fake Mute and Fake Deafen together and synced in the
  microphone and headset pop-ups, with a tutorial in Settings and an optional
  shortcut.
- **Fake Message**: edit how a message looks only on your screen, without
  sending anything to Discord.

### Music Workspace

- A music button that slides Discord to the left and brings in the music workspace
  from the right, with a persistent mini-player and preserved state.
- A lean YouTube inside the client: Google login, Home, search, subscriptions,
  history, and library, 720p by default, 1080p with a usage warning, and
  audio-only mode to stay lightweight.

### Languages

- New features are born translated into **all of the app's languages**
  in the same version, following the language set on the account. Brazilian
  Portuguese is the project's source language.

## Version history

- **0.2** — NyxCord is born: its own name, logo, and executable, browser-style
  tabs, servers horizontally, Violet theme, and local badges.
- **0.3** — Glass in Settings and the NyxCord capsule layout.
- **0.4** — Themes, background image, adjustable blur and neon, pill-shaped text
  box, capsule pop-ups, and colorful theme creator.
- **0.5** — Separate backgrounds, default 14px margin, Friends in three capsules,
  capsule color and gradient, server icon shapes, RGB neon, quick
  account switching, and unlimited local favorites.
- **0.6** — Layout editor, full color in the custom theme, Paste
  button, inbox, rounded headers, read-channel contrast, and
  process viewer.
- **0.7** — Native Fake Voice, Fake Message, custom fonts, custom
  text color, 66 app icon variants, neon strength from 0 to 200%, and separate Card and Pop-Up transparencies.
- **0.8** — RGB neon on all neons, notification dot in front of the
  neon, rounded server header, Music Workspace with YouTube, bloop
  on click, save/load appearance and layout, messages on the right,
  notifications from other accounts, flag icons for 202 countries and
  territories, glass renamed to "Estilo iOS 28", and wobbly animation.

## In development: 0.9

The biggest update so far is being built:

- NyxCord layout only, with **every screen redesigned** — even the smallest ones —
  and Settings reorganized, with coherent places and titles.
- Animation on absolutely everything: buttons, hover, categories, pop-ups,
  mute/unmute, profile — no dry transitions, while keeping idle
  usage close to zero.
- Music Workspace redesigned and YouTube-only.
- Avatar cache fixes, crossfade when switching server and tab,
  an always-black custom title bar, and a layout editor compatible
  with the new design.

## License

Distributed under the **PolyForm Noncommercial License 1.0.0** — use, modification, and
sharing are allowed for non-commercial purposes, keeping the notices in the
[license](LICENSE). Selling it or using it to make money is not allowed.

## Links

- **Hub do DoVale** — Pedro's personal website: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — @dovalexyz channel: https://www.youtube.com/@dovalexyz
- **GitHub** — creator's profile: https://github.com/dovalexyz
