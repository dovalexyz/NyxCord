<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Pranešimas apie 0.12.1 versiją** — tiriame 0.12.1 versijos problemą. Kol kas neatsisiųskite ir nenaudokite 0.12.1. **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) ir senesnių versijų atsisiuntimai grįžo**. Įdiegę 0.11.0, išjunkite automatinius naujinimus skiltyje **Nustatymai > Apie**, išjungdami **Naujinti automatiškai**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · **Lietuvių** · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord logotipas" width="180">

# NyxCord

**Discord tavo būdu: stiklinės kapsulės, violetinis neonas ir animacija visur — tikrai lengvas.**

[![Versija 0.11.0](https://img.shields.io/badge/versija-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![PolyForm Noncommercial licencija](https://img.shields.io/badge/licencija-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lengva RAM](https://img.shields.io/badge/RAM-de%C5%A1imtys%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Pastaba apie našumą**
>
> Dabartinė NyxCord versija dėl **rust-glass** tikro stiklo efektų gali būti šiek tiek sunkesnė, tačiau vis tiek yra lengvesnė už originalų Discord. Netrukus — ir tai neužtruks ilgai — išleisime **NyxCord Lite**, kiek įmanoma optimizuotą versiją tiems, kuriems našumas svarbiausias. Ji bus mažiau graži ir stilinga, bet sukurta veikti kuo lengviau.

## 📸 Peržiūra

🎨 **Padaryk savaip: pritaikyk temą, spalvas ir sąsają pagal savo skonį.**

<div align="center">

<h3>Pradžios ekranas</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Pradžios ekranas" width="100%">

<h3>Serveris</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Serveris" width="100%">

<h3>Nustatymai</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Nustatymai" width="100%">

<h3>3D planeta</h3>

<p><em>🌍 Tavo serveriai skrieja aplink 3D planetą, kurią suki pele — spustelėk serverį ir pamatyk kanalus su naujomis žinutėmis.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D planeta" width="100%">

<h3>Temų parduotuvė</h3>

<p><em>🎨 Temų parduotuvė: pasirink išvaizdą ir pritaikyk iš karto, vienu spustelėjimu — visas NyxCord pakeičia veidą.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Temų parduotuvė" width="100%">

<h3>Numatytosios temos pavyzdys</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Numatytosios temos pavyzdys" width="100%">

</div>

---


Natūralus Discord klientas, parašytas Rust kalba, lengvas, greitas ir su savo dizainu:
stiklinės kapsulės, suapvalinti kampai, pritaikomas neonas ir animacija
visur — netapdamas našta kompiuteriui. Ramybės būsenoje NyxCord beveik nenaudoja
procesoriaus ir lieka dešimčių MB RAM ribose.

> Šaltinio kodas netrukus bus paskelbtas šiame saugykloje. Kol kas
> šis puslapis dokumentuoja tai, ką NyxCord jau turi.

> 🪟 **Windows 10/11 kol kas**

## Svarbus įspėjimas

NyxCord yra **neoficialus** klientas ir neturi jokio ryšio su
Discord Inc. Neoficialių klientų naudojimas gali pažeisti Discord
paslaugų sąlygas ir gali lemti paskyros apribojimą ar užblokavimą. Naudokite savo
rizika.

Projektas nemokamas ir nekomercinis (žr. [licenciją](../../LICENSE)).
Mokamos Discord funkcijos, pavyzdžiui Nitro, ir toliau parduodamos paties
Discord: bet koks pirkimo mygtukas veda į oficialią svetainę, NyxCord viduje
niekas neapmokestinama.

## Ką turi NyxCord

### Dizainas ir pritaikymas

- Sava sąsaja iš **stiklinių kapsulių** su blur, serveriai horizontaliai
  viršuje ir **naršyklės stiliaus skirtukai** (piktograma, pavadinimas ir X kiekviename
  skirtuke, su „+“ mygtuku naujam atidaryti).
- **Estilo iOS 28**: stiklinė sąsajos parinktis, atskira nuo išdėstymo.
- Balta, pilka, tamsi, Onyx ir Violet temos, taikomos visam klientui,
  spalvotos temos ir **pritaikomos temos kūrėjas** su iki 10 spalvų
  burbuliukuose, gradientu įstrižai, vertikaliai ar horizontaliai ir tikra maksimalia
  spalva (juoda tikrai yra `#000`).
- **Fono paveikslėlis** atskiras Nustatymams ir pradžios ekranui
  (priima iki 8K, su įspėjimu apie rekomenduojamą maksimumą 4K).
- Kapsulių spalva automatiškai iš temos arba rankiniu būdu, **neonas kraštuose** su spalva, RGB režimu ir stiprumu nuo 0 iki 200 %, bei supaprastintas skaidrumas ir suliejimas: tik trys valdikliai — Skaidrumas, Fono suliejimas ir Kapsulių paraštė.
- Apie 10 serverio piktogramos formų ir **66 programos piktogramos variantai**
  (numatytoji, spalvos, šalių vėliavos, emodžiai ir dar daugiau).
- **Pritaikomi šriftai**: Windows šriftai ir šrifto failo importavimas,
  taip pat pritaikoma tekstų spalva.
- Pop-up langai stiklinėje kapsulėje, slinkties juosta pagal temą, labai apvalus teksto
  laukelis ir aiškus kontrastas tarp perskaityto ir neperskaityto kanalo.
- Prisijungimas su sava tamsiai violetine išvaizda virš oficialaus Discord prisijungimo
  puslapio (forma, QR, captcha ir MFA nepaliesti).
- Išvaizdos ir išdėstymo išsaugojimas bei įkėlimas iš failo, kad savo stilių perkeltum
  į kitą kompiuterį.

### Išdėstymų redaktorius („Perkelti išdėstymus“)

- Pasirink bet kurią kapsulę ar kortelę ir perkelk, pakeisk dydį bei tos dalies spalvą
  gyvai, su redagavimo skydeliu ekrano centre.
- Perkėlimas perkelia piešinį **ir** paspaudžiamą sritį kartu; dalis lieka prikabinta teisinga
  proporcija ir nedingsta keičiant mastelį ar paraštę.
- Galioja pradžios ekranui, Nustatymams, profiliui, serveriui ir pagrindiniams pop-up langams. Spartusis klavišas: `Ctrl+Shift+L`.

### Judėjimas ir animacija

- **wobbly** efektas compiz stiliumi languose ir kapsulėse, su savu jungikliu.
- Sklandžios ekrano, skirtuko ir paskyros keitimo animacijos, liekančios sklandžios
  net spaudžiant greitai.
- Parinktis pašalinti visas animacijas tiems, kurie viską mėgsta sausai.

### Kasdienės funkcijos

- **Mėgstamiausi be ribos** (parinktis „Sulaužyti mėgstamiausių ribą“, tik vietoje):
  prisek žmones, kanalus ir skambučius; prisegtą DM galima kelti aukštyn ir žemyn sąraše.
- **Greitas paskyros keitimas** savoje kapsulėje, net slenkant scroll
  virš jos, su kitų paskyrų DM ir paminėjimo pranešimo kortele.
- Išsiųstos žinutės **dešinėje**, susirašinėjimo stiliumi, su nuotrauka, nick, serverio žyme ir
  laiku lygiuotais (jungiklis Išvaizdoje).
- Rodyklė žemyn pokalbyje grąžina paskutinę tavo išsiųstą žinutę.
- Serverio nutildymas vienu paspaudimu, Serverio nustatymai tiesiai kairiuoju
  paspaudimu ir gautieji NyxCord išdėstyme.
- „bloop“ garsas paspaudus, su pritaikomo garso importavimu.
- **Procesų peržiūra**, perdaryta, su Paprastu režimu ir nerd režimu.
- Programų testavimo režimas Kūrėjo skiltyje (įklijuok ID ir patvirtink).
- Paslėpti easter egg tiems, kurie per daug spaus logo arba įves teisingą
  žodį.

### Balsas ir žinutės

- **Natūralus Fake Voice**: Fake Mute ir Fake Deafen kartu ir sinchronizuoti
  mikrofono ir ausinių pop-up languose, su pamoka Nustatymuose ir pasirenkamu
  sparčiuoju klavišu.
- **Fake Message**: redaguok žinutės išvaizdą tik savo ekrane, nieko nesiųsdamas
  į Discord.

### Kalbos

- Naujos funkcijos gimsta išverstos į **visas programos kalbas**
  toje pačioje versijoje, pagal paskyroje nustatytą kalbą. Brazilijos
  portugalų kalba yra projekto kilmės kalba.

## Versijų istorija

- **0.2** — Gimsta NyxCord: savi pavadinimas, logotipas ir vykdomasis failas, naršyklės stiliaus
  skirtukai, serveriai horizontaliai, Violet tema ir vietiniai ženkliukai.
- **0.3** — Stiklas Nustatymuose ir NyxCord išdėstymas kapsulėmis.
- **0.4** — Temos, fono paveikslėlis, reguliuojami blur ir neonas, teksto laukelis
  piliule, pop-up langai kapsulėje ir spalvotos temos kūrėjas.
- **0.5** — Atskiri fonai, numatytoji 14px paraštė, Draugai trijose kapsulėse,
  kapsulių spalva ir gradientas, serverio piktogramos formos, RGB neonas, greitas paskyros
  keitimas ir vietiniai mėgstamiausi be ribos.
- **0.6** — Išdėstymų redaktorius, visa spalva pritaikomoje temoje, mygtukas
  Įklijuoti, gautieji, suapvalintos antraštės, perskaityto kanalo kontrastas ir
  procesų peržiūra.
- **0.7** — Natūralus Fake Voice, Fake Message, pritaikomi šriftai, pritaikoma tekstų
  spalva, 66 programos piktogramos variantai, neono stiprumas nuo 0 iki 200% ir
  atskiri Card bei Pop-Up skaidrumai.
- **0.8** — RGB neonas visuose neonas, pranešimo taškelis prieš
  neoną, suapvalinta serverio antraštė, Music Workspace su YouTube, bloop
  paspaudus, išvaizdos ir išdėstymo išsaugojimas/įkėlimas, žinutės dešinėje,
  kitų paskyrų pranešimai, 202 šalių ir teritorijų vėliavų piktogramos,
  stiklas pervadintas į „Estilo iOS 28“ ir wobbly animacija.
- **0.9.1** — Visiškai nauja sąsaja, Rich Presence skydelis, atnaujinimai programoje ir diegimo programa 32 kalbomis.
- **0.10.0** — Music Workspace visiškai pašalintas (muzika keliasi į atskirą **NyxSong** programą, netrukus); pokalbis nebešoka į viršų ir nebeužšąla; pritaikymai dabar išsaugomi teisingai; naujienų iššokantys langai rodomi tik kartą; supaprastintas skaidrumas ir suliejimas (trys valdikliai); neprivalomi automatiniai atnaujinimai, atsisiunčiantys savarankišką vykdomąjį failą (jungiklis skiltyje Apie); paleidimas su Windows.
- **0.12.1** — Veiklos muzikos grotuvas (ieška, kitas/ankstesnis, pauzė ir nuorodos kopijavimas); **Svarbu** burbulas paminėjimams; pokalbio laiko juosta ir medija; **3D planeta** su jūsų serveriais orbitoje; **temų parduotuvė** su momentiniu pritaikymu; nuotraukų redaktorius prieduose; tinkinta veikla su oficialiu logotipu ir Testavimo režimas be ID; išsaugoti išdėstymą tik pasirinktu pavadinimu; tuščias pokalbis, gedimas atsakant, fiksuota violetinė temose ir tiesioginis nuolatinis nutildymas pataisyti; kapsulė tapo kortele.
- **0.11.0** — Veiklos muzikos grotuvas (ieška, kitas/ankstesnis, pauzė ir nuorodos kopijavimas); **Svarbu** burbulas paminėjimams; pokalbio laiko juosta ir medija; **3D planeta** su jūsų serveriais orbitoje; **temų parduotuvė** su momentiniu pritaikymu; nuotraukų redaktorius prieduose; tinkinta veikla su oficialiu logotipu ir Testavimo režimas be ID; išsaugoti išdėstymą tik pasirinktu pavadinimu; tuščias pokalbis, gedimas atsakant, fiksuota violetinė temose ir tiesioginis nuolatinis nutildymas pataisyti; kapsulė tapo kortele.

## Licencija

Platinama pagal **PolyForm Noncommercial License 1.0.0** — naudojimas, keitimas ir
dalijimasis leidžiami nekomerciniais tikslais, išlaikant [licencijos](../../LICENSE) pranešimus.
Parduoti ar naudoti pinigams uždirbti neleidžiama.

## Nuorodos

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC