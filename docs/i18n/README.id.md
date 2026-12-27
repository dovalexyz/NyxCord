<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · **Bahasa Indonesia** · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo NyxCord" width="180">

# NyxCord

**Discord dengan caramu: kapsul kaca, neon ungu, dan animasi di mana-mana — benar-benar ringan.**

[![Versi 0.8](https://img.shields.io/badge/versi-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 dalam pengembangan](https://img.shields.io/badge/0.9-dalam%20pengembangan-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Lisensi PolyForm Noncommercial](https://img.shields.io/badge/lisensi-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM ringan](https://img.shields.io/badge/RAM-puluhan%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Klien Discord native yang ditulis dalam Rust, ringan, cepat, dan dengan desainnya sendiri:
kapsul kaca, sudut membulat, neon yang dapat disesuaikan, dan animasi di
mana-mana — tanpa menjadi beban di komputer. Saat diam, NyxCord hampir tidak memakai
prosesor dan berada di kisaran puluhan MB RAM.

> Kode sumber akan diterbitkan di repositori ini sebentar lagi. Untuk saat ini,
> halaman ini mendokumentasikan apa yang sudah dimiliki NyxCord.

## Peringatan penting

NyxCord adalah klien **tidak resmi** dan tidak memiliki hubungan apa pun dengan
Discord Inc. Menggunakan klien tidak resmi dapat melanggar Ketentuan Layanan
Discord dan dapat mengakibatkan pembatasan atau pemblokiran akun. Gunakan dengan
risiko Anda sendiri.

Proyek ini gratis dan nonkomersial (lihat [lisensi](../../LICENSE)).
Fitur berbayar Discord, seperti Nitro, tetap dijual oleh
Discord: tombol pembelian apa pun mengarah ke situs resmi, tidak ada yang ditagih
di dalam NyxCord.

## Apa yang dimiliki NyxCord

### Desain dan personalisasi

- Antarmuka sendiri dalam **kapsul kaca** dengan blur, server horizontal di
  bagian atas, dan **tab gaya browser** (ikon, judul, dan X di setiap
  tab, dengan tombol "+" untuk membuka yang baru).
- **Estilo iOS 28**: opsi kaca antarmuka, terpisah dari tata letak.
- Tema putih, abu-abu, gelap, Onyx, dan Violet yang diterapkan ke seluruh klien,
  tema berwarna, dan **pembuat tema khusus** dengan hingga 10 warna dalam
  bola-bola kecil, gradien dengan arah diagonal, vertikal, atau horizontal, dan warna
  maksimum yang sebenarnya (hitam benar-benar `#000`).
- **Gambar latar** terpisah untuk Pengaturan dan layar awal
  (menerima hingga 8K, dengan peringatan maksimum yang direkomendasikan 4K).
- Warna kapsul otomatis dari tema atau manual, **neon di tepi** dengan
  warna, mode RGB, dan kekuatan 0 hingga 200%, transparansi terpisah untuk Card dan
  Pop-Up, serta blur yang dapat diatur pada card dan kapsul.
- Margin kapsul yang dapat disesuaikan sambil menjaga semuanya tetap sejajar pada nilai apa pun.
- Sekitar 10 bentuk ikon server dan **66 varian ikon
  aplikasi** (bawaan, warna, bendera negara, emoji, dan lainnya).
- **Font khusus**: font Windows dan impor file
  font, serta warna teks khusus.
- Pop-up dalam kapsul kaca, bilah gulir mengikuti tema, kotak teks yang sangat membulat,
  dan kontras yang jelas antara saluran yang sudah dibaca dan belum dibaca.
- Masuk dengan tampilan ungu gelapnya sendiri di atas halaman masuk resmi
  Discord (formulir, QR, captcha, dan MFA tetap utuh).
- Simpan dan muat tampilan serta tata letak dalam file, untuk membawa gayamu
  ke PC lain.

### Editor tata letak ("Pindahkan tata letak")

- Pilih kapsul atau card apa pun lalu pindahkan, ubah ukuran, dan ubah warna
  potongan itu secara langsung, dengan panel pengeditan di tengah layar.
- Memindahkan akan memindahkan gambar **dan** area yang dapat diklik bersama-sama; potongan tetap tertambat pada
  proporsi yang tepat dan tidak hilang saat zoom atau margin berubah.
- Berlaku untuk layar awal, Pengaturan, profil, server, dan pop-up utama. Pintasan: `Ctrl+Shift+L`.

### Gerakan dan animasi

- Efek **wobbly** gaya compiz pada jendela dan kapsul, dengan toggle-nya sendiri.
- Animasi pergantian layar, tab, dan akun yang halus, tetap lancar
  bahkan dengan klik cepat.
- Opsi untuk menghapus semua animasi bagi yang lebih suka semuanya kering.

### Fitur sehari-hari

- **Favorit tanpa batas** (opsi "Dobrak batas favorit", hanya lokal):
  sematkan orang, saluran, dan panggilan; DM yang disematkan dapat naik dan turun dalam daftar.
- **Peralihan akun cepat** dalam kapsulnya sendiri, termasuk menggulir scroll
  di atasnya, dengan card notifikasi DM dan sebutan dari akun lain.
- Pesan terkirim **di kanan**, gaya aplikasi pesan, dengan foto, nick, tag
  server, dan waktu yang sejajar (toggle di Tampilan).
- Panah bawah di obrolan memulihkan pesan terakhir yang Anda kirim.
- Bisukan server dengan satu klik, Pengaturan server langsung dengan klik
  kiri, dan kotak masuk dalam tata letak NyxCord.
- Suara "bloop" saat mengklik, dengan impor suara khusus.
- **Penampil proses** yang didesain ulang, dengan Mode sederhana dan Mode nerd.
- Mode uji aplikasi di Pengembang (tempel ID dan konfirmasi).
- Easter egg tersembunyi bagi yang terlalu banyak mengklik logo atau mengetik
  kata yang tepat.

### Suara dan pesan

- **Fake Voice native**: Fake Mute dan Fake Deafen bersama dan tersinkron di
  pop-up mikrofon dan headphone, dengan tutorial di Pengaturan dan pintasan
  opsional.
- **Fake Message**: edit tampilan pesan hanya di layar Anda, tanpa
  mengirim apa pun ke Discord.

### Music Workspace

- Tombol musik yang menggeser Discord ke kiri dan membawa workspace
  musik dari kanan, dengan mini-player persisten dan status yang dipertahankan.
- YouTube ramping di dalam klien: masuk Google, Beranda, pencarian, langganan,
  riwayat, dan perpustakaan, 720p sebagai bawaan, 1080p dengan peringatan pemakaian, dan
  mode audio saja agar tetap ringan.

### Bahasa

- Fitur baru lahir diterjemahkan ke **semua bahasa aplikasi**
  dalam versi yang sama, mengikuti bahasa yang dikonfigurasi di akun. Bahasa Portugis
  Brasil adalah bahasa asal proyek.

## Riwayat versi

- **0.2** — NyxCord lahir: nama, logo, dan executable-nya sendiri, tab gaya
  browser, server horizontal, tema Violet, dan lencana lokal.
- **0.3** — Kaca di Pengaturan dan tata letak NyxCord dalam kapsul.
- **0.4** — Tema, gambar latar, blur dan neon yang dapat diatur, kotak teks
  berbentuk pil, pop-up kapsul, dan pembuat tema berwarna.
- **0.5** — Latar terpisah, margin bawaan 14px, Teman dalam tiga kapsul,
  warna dan gradien kapsul, bentuk ikon server, neon RGB, peralihan akun
  cepat, dan favorit lokal tanpa batas.
- **0.6** — Editor tata letak, warna penuh dalam tema khusus, tombol
  Tempel, kotak masuk, header membulat, kontras saluran yang sudah dibaca, dan
  penampil proses.
- **0.7** — Fake Voice native, Fake Message, font khusus, warna teks
  khusus, 66 varian ikon aplikasi, kekuatan neon 0 hingga 200%, dan
  transparansi Card dan Pop-Up terpisah.
- **0.8** — Neon RGB di semua neon, titik notifikasi di depan
  neon, header server membulat, Music Workspace dengan YouTube, bloop
  saat mengklik, simpan/muat tampilan dan tata letak, pesan di kanan,
  notifikasi akun lain, ikon bendera 202 negara dan
  wilayah, kaca berganti nama menjadi "Estilo iOS 28", dan animasi wobbly.

## Dalam pengembangan: 0.9

Pembaruan terbesar sejauh ini sedang dibangun:

- Hanya tata letak NyxCord, dengan **semua layar didesain ulang** — bahkan yang terkecil —
  dan Pengaturan yang ditata ulang, dengan tempat dan judul yang konsisten.
- Animasi di benar-benar semuanya: tombol, hover, kategori, pop-up,
  bisukan/bunyikan, profil — tidak ada transisi kering, sambil menjaga pemakaian
  saat diam mendekati nol.
- Music Workspace didesain ulang dan hanya dengan YouTube.
- Perbaikan cache avatar, crossfade saat berganti server dan tab,
  bilah judul khusus selalu hitam, dan editor tata letak yang kompatibel
  dengan desain baru.

## Lisensi

Didistribusikan di bawah **PolyForm Noncommercial License 1.0.0** — penggunaan, perubahan, dan
berbagi diizinkan untuk tujuan nonkomersial, dengan mempertahankan pemberitahuan
[lisensi](../../LICENSE). Menjual atau menggunakan untuk menghasilkan uang tidak diizinkan.

## Tautan

- **Hub do DoVale** — situs pribadi Pedro: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — kanal @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — profil pembuatnya: https://github.com/dovalexyz
