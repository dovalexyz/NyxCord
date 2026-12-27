<div align="center">

[English (US)](../../README.md) · [Português (Brasil)](../../README.pt-BR.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · **Română** · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo-ul NyxCord" width="180">

# NyxCord

**Discord în felul tău: capsule de sticlă, neon violet și animație peste tot — cu adevărat ușor.**

[![Versiunea 0.8](https://img.shields.io/badge/versiune-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 în dezvoltare](https://img.shields.io/badge/0.9-%C3%AEn%20dezvoltare-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licența PolyForm Noncommercial](https://img.shields.io/badge/licen%C8%9B%C4%83-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM ușoară](https://img.shields.io/badge/RAM-zeci%20de%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Client Discord nativ scris în Rust, ușor, rapid și cu design propriu:
capsule de sticlă, colțuri rotunjite, neon personalizabil și animație
peste tot — fără să devină o povară pentru calculator. În repaus, NyxCord
consumă aproape nimic din procesor și rămâne în zona zecilor de MB de RAM.

> Codul-sursă va fi publicat în curând în acest depozit. Deocamdată, această
> pagină documentează ce are deja NyxCord.

## Avertisment important

NyxCord este un client **neoficial** și nu are nicio legătură cu Discord
Inc. Folosirea clienților neoficiali poate încălca Termenii de Serviciu ai
Discord și poate duce la restricționarea sau banarea contului. Folosește-l
pe propriul risc.

Proiectul este gratuit și fără scop comercial (vezi
[licența](../../LICENSE)). Resursele plătite ale Discord, cum ar fi Nitro,
continuă să fie vândute de Discord: orice buton de cumpărare duce la site-ul
oficial, nimic nu este taxat în interiorul NyxCord.

## Ce are NyxCord

### Design și personalizare

- Interfață proprie în **capsule de sticlă** cu blur, servere pe orizontală
  în partea de sus și **file în stil browser** (pictogramă, titlu și X pe
  fiecare filă, cu buton „+” pentru a deschide una nouă).
- **Estilo iOS 28**: opțiunea de sticlă a interfeței, separată de layout.
- Teme alb, gri, închis, Onyx și Violet aplicate în tot clientul, teme
  colorate și **creator de temă personalizată** cu până la 10 culori în
  biluțe, gradient cu direcție diagonală, verticală sau orizontală și
  culoare maximă adevărată (negrul este `#000` chiar).
- **Imagine de fundal** separată pentru Setări și pentru ecranul principal
  (acceptă până la 8K, cu avertisment de maxim recomandat de 4K).
- Culoarea capsulelor automată după temă sau manuală, **neon pe margini** cu
  culoare, mod RGB și putere de la 0 la 200%, transparență separată pentru
  Card și Pop-Up și blur reglabil pe carduri și capsule.
- Margine a capsulelor ajustabilă, menținând totul aliniat la orice valoare.
- Aproximativ 10 forme de pictogramă de server și **66 de variante de
  pictogramă a aplicației** (implicită, culori, steaguri de țări, emoji și
  altele).
- **Fonturi personalizate**: fonturi Windows și import de fișier de font,
  plus culoare personalizată a textelor.
- Pop-up-uri în capsulă de sticlă, bară de derulare urmând tema, casetă de
  text foarte rotundă și contrast clar între canal citit și necitit.
- Autentificare cu aspect propriu violet închis peste pagina oficială de
  autentificare Discord (formular, QR, captcha și MFA intacte).
- Salvare și încărcare a aspectului și layoutului în fișier, pentru a-ți
  duce vizualul pe alt PC.

### Editor de layouturi („Mută layouturile”)

- Selectează orice capsulă sau card și mută, redimensionează și schimbă
  culoarea acelei piese live, cu panou de editare în centrul ecranului.
- Mutarea mișcă desenul **și** zona clicabilă împreună; piesa rămâne
  ancorată în proporția corectă și nu dispare la schimbarea zoomului sau a
  marginii.
- Valabil pentru ecranul principal, Setări, profil, server și pop-up-urile
  principale. Scurtătură: `Ctrl+Shift+L`.

### Mișcare și animație

- Efect **wobbly** în stil compiz pe ferestre și capsule, cu toggle propriu.
- Animații line de schimbare a ecranului, filei și contului, care rămân
  fluide chiar și cu clicuri rapide.
- Opțiune de a elimina toate animațiile pentru cine preferă totul sec.

### Funcții de zi cu zi

- **Favorite fără limită** (opțiunea „Rupe limita de favorite”, doar local):
  fixează persoane, canale și apeluri; DM-ul fixat poate urca și coborî în
  listă.
- **Schimbare rapidă de cont** în capsulă proprie, inclusiv derulând scrollul
  peste ea, cu card de notificare DM și mențiuni ale celorlalte conturi.
- Mesaje trimise **la dreapta**, în stil messenger, cu poză, nick, tag de
  server și oră aliniate (toggle în Aspect).
- Săgeata în jos în chat recuperează ultimul mesaj pe care l-ai trimis.
- Dezactivarea sunetului serverului cu un clic, Setările serverului direct
  la clic stânga și inbox în layout NyxCord.
- Sunet de „bloop” la clic, cu import de sunet personalizat.
- **Vizualizator de procese** reproiectat, cu Mod simplu și Mod nerd.
- Mod de testare a aplicațiilor în Dezvoltator (lipește ID-ul și confirmă).
- Easter egg-uri ascunse pentru cine dă clic prea mult pe logo sau tastează
  cuvântul potrivit.

### Voce și mesaje

- **Fake Voice nativ**: Fake Mute și Fake Deafen împreună și sincronizate în
  pop-up-urile microfonului și căștilor, cu tutorial în Setări și scurtătură
  opțională.
- **Fake Message**: editează aspectul unui mesaj doar pe ecranul tău, fără a
  trimite nimic la Discord.

### Music Workspace

- Buton de muzică care glisează Discord spre stânga și aduce workspace-ul de
  muzică din dreapta, cu mini-player persistent și stare păstrată.
- YouTube slim în interiorul clientului: autentificare Google, Home,
  căutare, abonamente, istoric și bibliotecă, 720p ca implicit, 1080p cu
  avertisment de consum și mod doar audio pentru a rămâne ușor.

### Limbi

- Funcțiile noi se nasc traduse în **toate limbile aplicației** în aceeași
  versiune, urmând limba configurată în cont. Portugheza braziliană este
  limba de origine a proiectului.

## Istoricul versiunilor

- **0.2** — NyxCord se naște: nume, logo și executabil proprii, file în stil
  browser, servere pe orizontală, tema Violet și insigne locale.
- **0.3** — Sticlă în Setări și layout NyxCord în capsule.
- **0.4** — Teme, imagine de fundal, blur și neon reglabile, casetă de text
  în formă de pilulă, pop-up-uri în capsulă și creator de temă colorată.
- **0.5** — Fundaluri separate, margine implicită de 14px, Prieteni în trei
  capsule, culoare și gradient ale capsulelor, forme de pictogramă de
  server, neon RGB, schimbare rapidă de cont și favorite locale fără limită.
- **0.6** — Editor de layouturi, culoare completă în tema personalizată,
  buton Lipește, inbox, headere rotunjite, contrast de canal citit și
  vizualizator de procese.
- **0.7** — Fake Voice nativ, Fake Message, fonturi personalizate, culoare
  personalizată a textelor, 66 de variante de pictogramă a aplicației,
  putere a neonului de la 0 la 200% și transparențe separate Card și Pop-Up.
- **0.8** — Neon RGB în toate neoanele, biluță de notificare în fața
  neonului, header de server rotunjit, Music Workspace cu YouTube, bloop la
  clic, salvare/încărcare aspect și layout, mesaje la dreapta, notificări de
  la alte conturi, pictograme cu steaguri a 202 țări și teritorii, sticla
  redenumită „Estilo iOS 28” și animație wobbly.

## În dezvoltare: 0.9

Cea mai mare actualizare de până acum este în construcție:

- Doar layout NyxCord, cu **toate ecranele reproiectate** — chiar și cele
  mai mici — și Setări reorganizate, cu locuri și titluri coerente.
- Animație în absolut tot: butoane, hover, categorii, pop-up-uri,
  mute/unmute, profil — nicio tranziție seacă, menținând consumul în repaus
  aproape de zero.
- Music Workspace reproiectat și doar cu YouTube.
- Corecții de cache de avatare, crossfade la schimbarea serverului și filei,
  bară de titlu personalizată mereu neagră și editor de layouturi compatibil
  cu noul design.

## Licență

Distribuit sub **PolyForm Noncommercial License 1.0.0** — utilizare,
modificare și partajare permise în scopuri necomerciale, păstrând
notificările din [licență](../../LICENSE). Vânzarea sau folosirea pentru a
câștiga bani nu este permisă.

## Linkuri

- **Hub do DoVale** — site-ul personal al lui Pedro: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — canalul @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — profilul creatorului: https://github.com/dovalexyz
