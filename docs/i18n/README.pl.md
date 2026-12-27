<div align="center">

[English (US)](../../README.md) · [Português (Brasil)](../../README.pt-BR.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · **Polski** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo NyxCord" width="180">

# NyxCord

**Discord po Twojemu: szklane kapsuły, fioletowy neon i animacje wszędzie — naprawdę lekki.**

[![Wersja 0.8](https://img.shields.io/badge/wersja-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 w trakcie rozwoju](https://img.shields.io/badge/0.9-w%20trakcie%20rozwoju-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licencja PolyForm Noncommercial](https://img.shields.io/badge/licencja-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Lekki na RAM](https://img.shields.io/badge/RAM-dziesi%C4%85tki%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Natywny klient Discorda napisany w Rust — lekki, szybki i z własnym
designem: szklane kapsuły, zaokrąglone rogi, konfigurowalny neon i animacje
wszędzie, bez obciążania komputera. W spoczynku NyxCord zużywa prawie
zerowo procesora i mieści się w dziesiątkach MB RAM.

> Kod źródłowy zostanie wkrótce opublikowany w tym repozytorium. Na razie
> ta strona dokumentuje to, co NyxCord już ma.

## Ważne ostrzeżenie

NyxCord to klient **nieoficjalny** i nie ma żadnego związku z Discord Inc.
Korzystanie z nieoficjalnych klientów może naruszać Warunki korzystania z
usługi Discord i może skutkować ograniczeniem lub zbanowaniem konta.
Korzystasz na własną odpowiedzialność.

Projekt jest darmowy i niekomercyjny (zobacz [licencję](../../LICENSE)).
Płatne funkcje Discorda, takie jak Nitro, nadal sprzedaje Discord: każdy
przycisk zakupu prowadzi na oficjalną stronę, nic nie jest pobierane
wewnątrz NyxCord.

## Co ma NyxCord

### Design i personalizacja

- Własny interfejs w **szklanych kapsułach** z blur, serwery poziomo na
  górze i **karty w stylu przeglądarki** (ikona, tytuł i X na każdej karcie,
  z przyciskiem „+” do otwierania nowej).
- **Estilo iOS 28**: szklana opcja interfejsu, oddzielona od układu.
- Motywy biały, szary, ciemny, Onyx i Violet zastosowane w całym kliencie,
  kolorowe motywy oraz **twórca własnego motywu** z maksymalnie 10 kolorami
  w kółkach, gradientem o kierunku ukośnym, pionowym lub poziomym i
  prawdziwym maksymalnym kolorem (czarny to naprawdę `#000`).
- **Obraz tła** osobny dla Ustawień i ekranu głównego (obsługuje do 8K,
  z ostrzeżeniem o zalecanym maksimum 4K).
- Kolor kapsuł automatyczny z motywu lub ręczny, **neon na krawędziach** z
  kolorem, trybem RGB i siłą od 0 do 200%, osobna przezroczystość dla Card
  i Pop-Up oraz regulowany blur na kartach i kapsułach.
- Regulowany margines kapsuł, z zachowaniem wyrównania przy każdej wartości.
- Około 10 kształtów ikony serwera i **66 wariantów ikony aplikacji**
  (domyślny, kolory, flagi krajów, emoji i więcej).
- **Własne czcionki**: czcionki Windows i import pliku czcionki, a także
  własny kolor tekstów.
- Pop-upy w szklanej kapsule, pasek przewijania zgodny z motywem, bardzo
  okrągłe pole tekstowe i wyraźny kontrast między przeczytanym a
  nieprzeczytanym kanałem.
- Logowanie z własnym ciemnofioletowym wyglądem na oficjalnej stronie
  logowania Discorda (formularz, QR, captcha i MFA bez zmian).
- Zapisywanie i wczytywanie wyglądu oraz układu do pliku, aby przenieść
  swój wygląd na inny PC.

### Edytor układów („Przenieś układy”)

- Wybierz dowolną kapsułę lub kartę i przesuwaj, zmieniaj rozmiar oraz
  kolor tego elementu na żywo, z panelem edycji na środku ekranu.
- Przesuwanie porusza rysunkiem **i** obszarem klikalnym razem; element
  pozostaje zakotwiczony we właściwych proporcjach i nie znika przy zmianie
  zoomu lub marginesu.
- Działa dla ekranu głównego, Ustawień, profilu, serwera i głównych
  pop-upów. Skrót: `Ctrl+Shift+L`.

### Ruch i animacje

- Efekt **wobbly** w stylu compiz na oknach i kapsułach, z własnym
  przełącznikiem.
- Płynne animacje zmiany ekranu, karty i konta, które pozostają płynne
  nawet przy szybkich kliknięciach.
- Opcja usunięcia wszystkich animacji dla tych, którzy wolą wszystko na
  sucho.

### Codzienne funkcje

- **Ulubione bez limitu** (opcja „Przełam limit ulubionych”, tylko lokalnie):
  przypinaj osoby, kanały i rozmowy; przypiętą DM można przesuwać w górę i
  w dół listy.
- **Szybka zmiana konta** we własnej kapsule, także przez przewijanie
  scrolla nad nią, z kartą powiadomień o DM i wzmiankach z innych kont.
- Wysłane wiadomości **po prawej**, w stylu komunikatora, ze zdjęciem,
  nickiem, tagiem serwera i godziną wyrównanymi (przełącznik w Wyglądzie).
- Strzałka w dół na czacie przywraca ostatnią wysłaną przez Ciebie wiadomość.
- Wyciszanie serwera jednym kliknięciem, Ustawienia serwera bezpośrednio
  lewym kliknięciem i skrzynka odbiorcza w układzie NyxCord.
- Dźwięk „bloop” przy kliknięciu, z importem własnego dźwięku.
- Przeprojektowany **podgląd procesów**, z Trybem prostym i Trybem nerd.
- Tryb testowania aplikacji w sekcji Deweloper (wklej ID i potwierdź).
- Ukryte easter eggi dla tych, którzy klikną za dużo razy w logo lub
  wpiszą właściwe słowo.

### Głos i wiadomości

- **Natywny Fake Voice**: Fake Mute i Fake Deafen razem i zsynchronizowane
  w pop-upach mikrofonu i słuchawek, z samouczkiem w Ustawieniach i
  opcjonalnym skrótem.
- **Fake Message**: edytuj wygląd wiadomości tylko na swoim ekranie, bez
  wysyłania czegokolwiek do Discorda.

### Music Workspace

- Przycisk muzyki, który przesuwa Discorda w lewo i przyciąga workspace
  muzyczny z prawej, z trwałym mini-playerem i zachowanym stanem.
- Odchudzony YouTube wewnątrz klienta: logowanie Google, Home,
  wyszukiwanie, subskrypcje, historia i biblioteka, 720p domyślnie, 1080p
  z ostrzeżeniem o zużyciu oraz tryb tylko audio, aby było lekko.

### Języki

- Nowe funkcje rodzą się przetłumaczone na **wszystkie języki aplikacji** w
  tej samej wersji, zgodnie z językiem ustawionym na koncie. Brazylijski
  portugalski jest językiem źródłowym projektu.

## Historia wersji

- **0.2** — NyxCord się rodzi: własna nazwa, logo i plik wykonywalny, karty
  w stylu przeglądarki, serwery poziomo, motyw Violet i lokalne odznaki.
- **0.3** — Szkło w Ustawieniach i układ NyxCord w kapsułach.
- **0.4** — Motywy, obraz tła, regulowane blur i neon, pole tekstowe w
  kształcie pigułki, pop-upy w kapsułach i twórca kolorowego motywu.
- **0.5** — Osobne tła, domyślny margines 14px, Znajomi w trzech kapsułach,
  kolor i gradient kapsuł, kształty ikon serwerów, neon RGB, szybka zmiana
  konta i lokalne ulubione bez limitu.
- **0.6** — Edytor układów, pełny kolor w własnym motywie, przycisk Wklej,
  skrzynka odbiorcza, zaokrąglone nagłówki, kontrast przeczytanego kanału i
  podgląd procesów.
- **0.7** — Natywny Fake Voice, Fake Message, własne czcionki, własny kolor
  tekstów, 66 wariantów ikony aplikacji, siła neonu od 0 do 200% i osobne
  przezroczystości Card i Pop-Up.
- **0.8** — Neon RGB we wszystkich neonach, kropka powiadomienia przed
  neonem, zaokrąglony nagłówek serwera, Music Workspace z YouTube, bloop
  przy kliknięciu, zapisywanie/wczytywanie wyglądu i układu, wiadomości po
  prawej, powiadomienia z innych kont, ikony flag 202 krajów i terytoriów,
  szkło przemianowane na „Estilo iOS 28” i animacja wobbly.

## W trakcie rozwoju: 0.9

Największa jak dotąd aktualizacja jest w budowie:

- Tylko układ NyxCord, ze **wszystkimi ekranami przeprojektowanymi** — nawet
  najmniejszymi — i zreorganizowanymi Ustawieniami, ze spójnymi miejscami i
  tytułami.
- Animacje absolutnie wszędzie: przyciski, hover, kategorie, pop-upy,
  wyciszanie/odciszanie, profil — żadnego suchego przejścia, przy
  zachowaniu zużycia w spoczynku bliskiego zeru.
- Music Workspace przeprojektowany i tylko z YouTube.
- Poprawki cache awatarów, crossfade przy zmianie serwera i karty,
  własny pasek tytułu zawsze czarny i edytor układów zgodny z nowym
  designem.

## Licencja

Dystrybuowany na licencji **PolyForm Noncommercial License 1.0.0** —
używanie, zmienianie i udostępnianie dozwolone do celów niekomercyjnych,
z zachowaniem informacji z [licencji](../../LICENSE). Sprzedaż lub
używanie w celu zarabiania pieniędzy nie jest dozwolone.

## Linki

- **Hub do DoVale** — osobista strona Pedro: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — kanał @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — profil twórcy: https://github.com/dovalexyz
