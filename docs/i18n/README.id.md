<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Pemberitahuan tentang versi 0.12.1** — kami sedang menyelidiki masalah pada 0.12.1. Jangan mengunduh atau menggunakan 0.12.1 untuk saat ini. Unduhan untuk **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) dan versi sebelumnya sudah kembali**. Setelah menginstal 0.11.0, matikan pembaruan otomatis di **Pengaturan > Tentang** dengan menonaktifkan **Perbarui otomatis**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · **Bahasa Indonesia** · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo NyxCord" width="180">

# NyxCord

**Discord dengan caramu: kapsul kaca, neon ungu, dan animasi di mana-mana — benar-benar ringan.**

[![Versi 0.11.0](https://img.shields.io/badge/versi-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Lisensi PolyForm Noncommercial](https://img.shields.io/badge/lisensi-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM ringan](https://img.shields.io/badge/RAM-puluhan%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Pemberitahuan performa**
>
> Versi NyxCord saat ini mungkin sedikit lebih berat karena efek kaca asli **rust-glass**, tetapi tetap lebih ringan daripada Discord asli. Segera — dan tidak akan lama — kami akan merilis **NyxCord Lite**, versi yang dioptimalkan semaksimal mungkin untuk mereka yang mengutamakan performa. Versi ini akan kurang cantik dan bergaya, tetapi dibuat agar berjalan seringan mungkin.

## 📸 Pratinjau

🎨 **Jadikan milikmu: sesuaikan tema, warna, dan antarmuka dengan caramu.**

<div align="center">

<h3>Layar utama</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Layar utama" width="100%">

<h3>Server</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Server" width="100%">

<h3>Pengaturan</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Pengaturan" width="100%">

<h3>Planet 3D</h3>

<p><em>🌍 Servermu mengorbit planet 3D yang kamu putar dengan mouse — klik server dan lihat channel dengan pesan baru.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — Planet 3D" width="100%">

<h3>Toko Tema</h3>

<p><em>🎨 Toko Tema: pilih tampilan dan terapkan seketika, sekali klik — seluruh NyxCord berganti wajah.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Toko Tema" width="100%">

<h3>Contoh Tema Bawaan</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Contoh Tema Bawaan" width="100%">

</div>

---


Klien Discord native yang ditulis dalam Rust, ringan, cepat, dan dengan desainnya sendiri:
kapsul kaca, sudut membulat, neon yang dapat disesuaikan, dan animasi di
mana-mana — tanpa menjadi beban di komputer. Saat diam, NyxCord hampir tidak memakai
prosesor dan berada di kisaran puluhan MB RAM.

> Kode sumber akan diterbitkan di repositori ini sebentar lagi. Untuk saat ini,
> halaman ini mendokumentasikan apa yang sudah dimiliki NyxCord.

> 🪟 **Windows 10/11 untuk saat ini**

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
- Warna kapsul otomatis dari tema atau manual, **neon di tepi** dengan warna, mode RGB, dan kekuatan 0 hingga 200%, serta transparansi dan blur yang disederhanakan: hanya tiga kontrol — Transparansi, Blur latar, dan Margin kapsul.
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
- **0.9.1** — Antarmuka yang benar-benar baru, panel Rich Presence, pembaruan di dalam aplikasi, dan penginstal dalam 32 bahasa.
- **0.10.0** — Music Workspace dihapus sepenuhnya (musik pindah ke aplikasi terpisah **NyxSong**, segera hadir); chat tidak lagi melompat ke atas atau membeku; kustomisasi kini tersimpan dengan benar; pop-up berita hanya muncul sekali; transparansi dan blur yang disederhanakan (tiga kontrol); pembaruan otomatis opsional yang mengunduh executable mandiri (sakelar di Tentang); mulai bersama Windows.
- **0.12.1** — Pemutar musik aktivitas (geser, berikutnya/sebelumnya, jeda, dan salin tautan); gelembung **Penting** untuk sebutan; linimasa dan media percakapan; **Planet 3D** dengan server Anda mengorbit; **toko tema** dengan penerapan instan; editor foto di lampiran; aktivitas kustom dengan logo resmi dan mode Tes tanpa ID; simpan tata letak hanya dengan nama pilihan; chat kosong, crash saat membalas, ungu tetap di tema, dan bisu permanen langsung diperbaiki; kapsul menjadi kartu.
- **0.11.0** — Pemutar musik aktivitas (geser, berikutnya/sebelumnya, jeda, dan salin tautan); gelembung **Penting** untuk sebutan; linimasa dan media percakapan; **Planet 3D** dengan server Anda mengorbit; **toko tema** dengan penerapan instan; editor foto di lampiran; aktivitas kustom dengan logo resmi dan mode Tes tanpa ID; simpan tata letak hanya dengan nama pilihan; chat kosong, crash saat membalas, ungu tetap di tema, dan bisu permanen langsung diperbaiki; kapsul menjadi kartu.

## Lisensi

Didistribusikan di bawah **PolyForm Noncommercial License 1.0.0** — penggunaan, perubahan, dan
berbagi diizinkan untuk tujuan nonkomersial, dengan mempertahankan pemberitahuan
[lisensi](../../LICENSE). Menjual atau menggunakan untuk menghasilkan uang tidak diizinkan.

## Tautan

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC