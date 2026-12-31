<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Thông báo về phiên bản 0.12.1** — chúng tôi đang điều tra sự cố ở phiên bản 0.12.1. Hiện tại đừng tải xuống hoặc sử dụng 0.12.1. **Bản tải xuống [0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) và các phiên bản cũ đã trở lại**. Sau khi cài đặt 0.11.0, hãy tắt cập nhật tự động trong **Cài đặt > Giới thiệu** bằng cách tắt **Tự động cập nhật**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · **Tiếng Việt**

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo NyxCord" width="180">

# NyxCord

**Discord theo cách của bạn: viên nang thủy tinh, neon tím và hoạt ảnh ở mọi nơi — nhẹ thật sự.**

[![phiên bản 0.11.0](https://img.shields.io/badge/phi%C3%AAn%20b%E1%BA%A3n-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![giấy phép PolyForm Noncommercial](https://img.shields.io/badge/gi%E1%BA%A5y%20ph%C3%A9p-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM vài chục MB](https://img.shields.io/badge/RAM-v%C3%A0i%20ch%E1%BB%A5c%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Lưu ý về hiệu năng**
>
> Phiên bản NyxCord hiện tại có thể nặng hơn một chút do hiệu ứng kính thật của **rust-glass**, nhưng vẫn nhẹ hơn Discord gốc. Sắp tới — và sẽ không lâu đâu — chúng tôi sẽ phát hành **NyxCord Lite**, phiên bản được tối ưu tối đa cho những ai đặt hiệu năng lên hàng đầu. Nó sẽ kém đẹp và ít phong cách hơn, nhưng được tạo ra để chạy nhẹ nhất có thể.

## 📸 Xem trước

🎨 **Tùy chỉnh theo cách của bạn: chủ đề, màu sắc và giao diện do bạn quyết định.**

<div align="center">

<h3>Màn hình chính</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Màn hình chính" width="100%">

<h3>Máy chủ</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Máy chủ" width="100%">

<h3>Cài đặt</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Cài đặt" width="100%">

<h3>Hành tinh 3D</h3>

<p><em>🌍 Các máy chủ của bạn quay quanh một hành tinh 3D mà bạn xoay bằng chuột — nhấp vào máy chủ để xem các kênh có tin nhắn mới.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — Hành tinh 3D" width="100%">

<h3>Cửa hàng chủ đề</h3>

<p><em>🎨 Cửa hàng chủ đề: chọn một giao diện và áp dụng ngay, chỉ một cú nhấp — toàn bộ NyxCord đổi diện mạo.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Cửa hàng chủ đề" width="100%">

<h3>Ví dụ về chủ đề mặc định</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Ví dụ về chủ đề mặc định" width="100%">

</div>

---


Ứng dụng Discord gốc viết bằng Rust, nhẹ, nhanh và có thiết kế riêng:
viên nang thủy tinh, góc bo tròn, neon tùy chỉnh được và hoạt ảnh ở mọi nơi — mà không trở thành gánh nặng cho máy tính. Khi rảnh, NyxCord hầu như không dùng bộ xử lý và chỉ chiếm vài chục MB RAM.

> Mã nguồn sẽ sớm được công bố trong kho lưu trữ này. Hiện tại,
> trang này giới thiệu những gì NyxCord đã có.

> 🪟 **Windows 10/11 hiện tại**

## Thông báo quan trọng

NyxCord là ứng dụng **không chính thức** và không có liên hệ nào với
Discord Inc. Việc dùng ứng dụng không chính thức có thể vi phạm Điều khoản dịch vụ của
Discord và có thể dẫn đến hạn chế hoặc khóa tài khoản. Hãy tự chịu rủi ro.

Dự án miễn phí và không vì mục đích thương mại (xem [giấy phép](../../LICENSE)).
Các tính năng trả phí của Discord, như Nitro, vẫn do Discord bán: mọi nút mua đều dẫn tới trang web chính thức, không có gì bị tính phí trong NyxCord.

## NyxCord có gì

### Thiết kế và cá nhân hóa

- Giao diện riêng dạng **viên nang thủy tinh** với blur, máy chủ nằm ngang ở trên cùng và
  **tab kiểu trình duyệt** (biểu tượng, tiêu đề và X trên mỗi tab, với nút "+" để mở tab mới).
- **Estilo iOS 28**: tùy chọn thủy tinh của giao diện, tách khỏi bố cục.
- Chủ đề trắng, xám, tối, Onyx và Violet áp dụng cho toàn bộ ứng dụng,
  chủ đề màu và **trình tạo chủ đề tùy chỉnh** với tối đa 10 màu dạng chấm,
  chuyển sắc theo hướng chéo, dọc hoặc ngang và màu tối đa thật sự (đen là `#000` thật).
- **Hình nền** riêng cho Cài đặt và màn hình chính
  (hỗ trợ tới 8K, với cảnh báo mức tối đa khuyến nghị là 4K).
- Màu viên nang tự động theo chủ đề hoặc thủ công, **neon ở các cạnh** với màu, chế độ RGB và cường độ từ 0 đến 200%, cùng độ trong suốt và làm mờ được đơn giản hóa: chỉ ba điều khiển — Độ trong suốt, Làm mờ nền và Lề viên nang.
- Khoảng 10 hình dạng biểu tượng máy chủ và **66 biến thể biểu tượng ứng dụng**
  (mặc định, màu sắc, cờ các nước, biểu tượng cảm xúc và hơn nữa).
- **Phông chữ tùy chỉnh**: phông Windows và nhập tệp phông chữ, cùng màu văn bản tùy chỉnh.
- Cửa sổ bật lên dạng viên nang thủy tinh, thanh cuộn theo chủ đề, hộp văn bản rất tròn
  và độ tương phản rõ giữa kênh đã đọc và chưa đọc.
- Đăng nhập với diện mạo tím đậm riêng trên trang đăng nhập chính thức của Discord
  (biểu mẫu, QR, captcha và MFA nguyên vẹn).
- Lưu và tải diện mạo cùng bố cục vào tệp, để mang phong cách của bạn sang PC khác.

### Trình chỉnh sửa bố cục ("Di chuyển bố cục")

- Chọn bất kỳ viên nang hoặc thẻ nào và di chuyển, đổi kích thước và đổi màu của phần đó
  trực tiếp, với bảng chỉnh sửa ở giữa màn hình.
- Di chuyển sẽ di chuyển hình vẽ **và** vùng nhấp được cùng nhau; phần đó neo theo đúng tỉ lệ
  và không biến mất khi đổi thu phóng hoặc lề.
- Áp dụng cho màn hình chính, Cài đặt, hồ sơ, máy chủ và các cửa sổ bật lên chính. Phím tắt: `Ctrl+Shift+L`.

### Chuyển động và hoạt ảnh

- Hiệu ứng **wobbly** kiểu compiz trên cửa sổ và viên nang, với công tắc riêng.
- Hoạt ảnh chuyển màn hình, tab và tài khoản mượt mà, vẫn trôi chảy ngay cả khi nhấp nhanh.
- Tùy chọn loại bỏ mọi hoạt ảnh cho người thích mọi thứ khô gọn.

### Tính năng hằng ngày

- **Yêu thích không giới hạn** (tùy chọn "Phá giới hạn yêu thích", chỉ cục bộ):
  ghim người, kênh và cuộc gọi; DM đã ghim có thể lên xuống trong danh sách.
- **Chuyển tài khoản nhanh** trong viên nang riêng, kể cả cuộn chuột trên nó,
  với thẻ thông báo DM và nhắc đến từ các tài khoản khác.
- Tin nhắn đã gửi ở **bên phải**, kiểu ứng dụng nhắn tin, với ảnh, biệt danh, thẻ máy chủ
  và thời gian thẳng hàng (công tắc trong Diện mạo).
- Mũi tên xuống trong trò chuyện khôi phục tin nhắn cuối cùng bạn đã gửi.
- Tắt tiếng máy chủ bằng một cú nhấp, Cài đặt máy chủ trực tiếp bằng nhấp trái
  và hộp thư đến trong bố cục NyxCord.
- Âm thanh "bloop" khi nhấp, với nhập âm thanh tùy chỉnh.
- **Trình xem tiến trình** được thiết kế lại, với Chế độ đơn giản và Chế độ nerd.
- Chế độ thử nghiệm ứng dụng trong Nhà phát triển (dán ID và xác nhận).
- Trứng phục sinh ẩn cho người nhấp vào logo quá nhiều hoặc gõ đúng từ.

### Giọng nói và tin nhắn

- **Fake Voice gốc**: Fake Mute và Fake Deafen cùng nhau và đồng bộ trong
  cửa sổ bật lên của micrô và tai nghe, với hướng dẫn trong Cài đặt và phím tắt tùy chọn.
- **Fake Message**: chỉnh sửa diện mạo của một tin nhắn chỉ trên màn hình của bạn,
  không gửi gì tới Discord.

### Ngôn ngữ

- Tính năng mới ra đời đã dịch sang **mọi ngôn ngữ của ứng dụng** trong cùng phiên bản,
  theo ngôn ngữ cấu hình trong tài khoản. Tiếng Bồ Đào Nha Brazil là ngôn ngữ gốc của dự án.

## Lịch sử phiên bản

- **0.2** — NyxCord ra đời: tên, logo và tệp thực thi riêng, tab kiểu trình duyệt,
  máy chủ nằm ngang, chủ đề Violet và huy hiệu cục bộ.
- **0.3** — Thủy tinh trong Cài đặt và bố cục NyxCord dạng viên nang.
- **0.4** — Chủ đề, hình nền, blur và neon điều chỉnh được, hộp văn bản dạng viên thuốc,
  cửa sổ bật lên dạng viên nang và trình tạo chủ đề màu.
- **0.5** — Hình nền riêng, lề mặc định 14px, Bạn bè trong ba viên nang,
  màu và chuyển sắc của viên nang, hình dạng biểu tượng máy chủ, neon RGB, chuyển tài khoản nhanh
  và yêu thích cục bộ không giới hạn.
- **0.6** — Trình chỉnh sửa bố cục, màu đầy đủ trong chủ đề tùy chỉnh, nút Dán, hộp thư đến,
  tiêu đề bo tròn, tương phản kênh đã đọc và trình xem tiến trình.
- **0.7** — Fake Voice gốc, Fake Message, phông chữ tùy chỉnh, màu văn bản tùy chỉnh,
  66 biến thể biểu tượng ứng dụng, cường độ neon từ 0 đến 200% và độ trong suốt riêng của Card và Pop-Up.
- **0.8** — Neon RGB trên mọi neon, chấm thông báo phía trước neon, tiêu đề máy chủ bo tròn,
  Music Workspace với YouTube, bloop khi nhấp, lưu/tải diện mạo và bố cục, tin nhắn bên phải,
  thông báo tài khoản khác, biểu tượng cờ của 202 quốc gia và vùng lãnh thổ,
  thủy tinh đổi tên thành "Estilo iOS 28" và hoạt ảnh wobbly.
- **0.9.1** — Giao diện hoàn toàn mới, bảng Rich Presence, cập nhật trong ứng dụng và trình cài đặt bằng 32 ngôn ngữ.
- **0.10.0** — Music Workspace bị loại bỏ hoàn toàn (âm nhạc chuyển sang ứng dụng riêng **NyxSong**, sắp ra mắt); trò chuyện không còn nhảy lên hay bị treo; tùy chỉnh giờ được lưu đúng; cửa sổ bật lên tin tức chỉ hiện một lần; độ trong suốt và làm mờ được đơn giản hóa (ba điều khiển); cập nhật tự động tùy chọn tải xuống tệp thực thi độc lập (công tắc trong Giới thiệu); khởi động cùng Windows.
- **0.12.1** — Trình phát nhạc từ hoạt động (tua, tiếp/trước, tạm dừng và sao chép liên kết); bong bóng **Quan trọng** cho lượt nhắc; dòng thời gian và phương tiện của cuộc trò chuyện; **Hành tinh 3D** với máy chủ của bạn quay quanh; **cửa hàng chủ đề** áp dụng ngay; trình chỉnh sửa ảnh trong tệp đính kèm; hoạt động tùy chỉnh với logo chính thức và chế độ Thử nghiệm không cần ID; lưu bố cục chỉ với tên đã chọn; trò chuyện trống, sập khi trả lời, tím cố định trong chủ đề và tắt tiếng vĩnh viễn trực tiếp đã sửa; viên nang thành thẻ.
- **0.11.0** — Trình phát nhạc từ hoạt động (tua, tiếp/trước, tạm dừng và sao chép liên kết); bong bóng **Quan trọng** cho lượt nhắc; dòng thời gian và phương tiện của cuộc trò chuyện; **Hành tinh 3D** với máy chủ của bạn quay quanh; **cửa hàng chủ đề** áp dụng ngay; trình chỉnh sửa ảnh trong tệp đính kèm; hoạt động tùy chỉnh với logo chính thức và chế độ Thử nghiệm không cần ID; lưu bố cục chỉ với tên đã chọn; trò chuyện trống, sập khi trả lời, tím cố định trong chủ đề và tắt tiếng vĩnh viễn trực tiếp đã sửa; viên nang thành thẻ.

## Giấy phép

Phân phối theo **PolyForm Noncommercial License 1.0.0** — sử dụng, thay đổi và
chia sẻ được phép cho mục đích phi thương mại, giữ nguyên thông báo của
[giấy phép](../../LICENSE). Bán hoặc dùng để kiếm tiền là không được phép.

## Liên kết

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC