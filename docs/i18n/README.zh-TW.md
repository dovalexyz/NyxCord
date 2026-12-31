<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **關於 0.12.1 版本的通知** — 我們正在調查 0.12.1 的問題。目前請勿下載或使用 0.12.1。**[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) 及更早版本的下載已經恢復**。安裝 0.11.0 後，請在**設定 > 關於應用程式**中關閉**自動更新**。

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord 標誌" width="180">

# NyxCord

**用你的方式使用 Discord：玻璃膠囊、紫色 neon，以及無處不在的動畫 — 真正輕量。**

[![版本 0.11.0](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![授權 PolyForm Noncommercial](https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 幾十 MB](https://img.shields.io/badge/RAM-%E5%B9%BE%E5%8D%81%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ 效能說明**
>
> 目前版本的 NyxCord 可能會因為 **rust-glass** 的真實玻璃效果而稍重一些，但仍然比原版 Discord 更輕。很快——不會等太久——我們將推出 **NyxCord Lite**，這是為效能優先的使用者盡可能最佳化的版本。它不會那麼漂亮、時尚，但會盡可能輕量執行。

## 📸 預覽

🎨 **依你的方式自訂：主題、顏色和介面都由你決定。**

<div align="center">

<h3>主畫面</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — 主畫面" width="100%">

<h3>伺服器</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — 伺服器" width="100%">

<h3>設定</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — 設定" width="100%">

<h3>3D 星球</h3>

<p><em>🌍 你的伺服器環繞著一顆可用滑鼠旋轉的 3D 星球——點擊伺服器即可查看有新訊息的頻道。</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D 星球" width="100%">

<h3>主題商店</h3>

<p><em>🎨 主題商店：選一個外觀，一鍵立即套用——整個 NyxCord 換一張臉。</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — 主題商店" width="100%">

<h3>預設主題範例</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — 預設主題範例" width="100%">

</div>

---


以 Rust 撰寫的原生 Discord 用戶端，輕量、快速，並擁有自己的設計：
玻璃膠囊、圓角、可自訂的 neon，以及無處不在的動畫 — 同時不會成為電腦的負擔。
閒置時，NyxCord 幾乎不佔用處理器，RAM 也只有幾十 MB。

> 原始碼即將發佈到此儲存庫。目前，本頁介紹 NyxCord 已經具備的功能。

> 🪟 **Windows 10/11（目前）**

## 重要提示

NyxCord 是**非官方**用戶端，與 Discord Inc. 沒有任何關聯。
使用非官方用戶端可能違反 Discord 的服務條款，並可能導致帳號受限或被停權。
請自行承擔風險。

本專案免費且不作商業用途（見[授權](../../LICENSE)）。
Nitro 等 Discord 付費功能仍由 Discord 販售：任何購買按鈕都會前往官方網站，
NyxCord 內不會收取任何費用。

## NyxCord 的功能

### 設計與個人化

- 自有介面採用帶 blur 的**玻璃膠囊**，伺服器在頂部橫向排列，並有
  **瀏覽器風格分頁**（每個分頁都有圖示、標題和 X，並有「+」按鈕開啟新分頁）。
- **Estilo iOS 28**：介面的玻璃選項，與版面配置分離。
- 白色、灰色、深色、Onyx 和 Violet 主題套用於整個用戶端，還有彩色主題，
  以及可使用多達 10 種顏色圓點的**自訂主題建立器**，漸層支援對角、垂直或水平方向，
  並且是真正的最大顏色（黑色確實是 `#000`）。
- 設定和主畫面分別設定的**背景圖片**
  （最高支援 8K，並提示建議上限為 4K）。
- 膠囊顏色可依主題自動或手動設定，**邊緣霓虹**帶顏色、RGB 模式和 0 到 200% 的強度，透明度和模糊也已簡化：只有三個控制項 — 透明度、背景模糊和膠囊邊距。
- 約 10 種伺服器圖示形狀，以及 **66 種應用程式圖示變體**
  （預設、顏色、國家旗幟、表情符號等）。
- **自訂字型**：Windows 字型和匯入字型檔案，還有自訂文字顏色。
- 玻璃膠囊彈出視窗、跟隨主題的捲軸、非常圓的文字方塊，
  以及已讀頻道和未讀頻道之間的清晰對比。
- 在 Discord 官方登入頁之上呈現的自有深紫色登入外觀
  （表單、QR、captcha 和 MFA 保持不變）。
- 將外觀和版面配置儲存到檔案並載入，把你的視覺風格帶到另一台 PC。

### 版面配置編輯器（「移動版面配置」）

- 選擇任意膠囊或卡片，透過畫面中央的編輯面板即時移動、調整大小
  並更改該部件的顏色。
- 移動會同時移動畫面**和**可點擊區域；部件會錨定在正確的比例上，
  改變縮放或邊距時不會消失。
- 適用於主畫面、設定、個人檔案、伺服器和主要彈出視窗。快速鍵：`Ctrl+Shift+L`。

### 動態與動畫

- 視窗和膠囊上的 compiz 風格 **wobbly** 效果，帶有獨立開關。
- 切換畫面、分頁和帳號的流暢動畫，即使快速點擊也能保持順暢。
- 為偏好一切乾脆俐落的人提供移除所有動畫的選項。

### 日常功能

- **無限制我的最愛**（「突破我的最愛上限」選項，僅限本機）：
  釘選人物、頻道和通話；釘選的 DM 可以在清單中上下移動。
- 在專用膠囊中**快速切換帳號**，包括在其上捲動切換，
  並顯示其他帳號 DM 和提及的通知卡片。
- 已傳送訊息顯示在**右側**，採用即時通訊風格，照片、暱稱、伺服器標籤和時間對齊
  （在外觀中開關）。
- 在聊天中按下向下箭頭可找回你最後傳送的訊息。
- 一鍵靜音伺服器，左鍵直接開啟伺服器設定，以及 NyxCord 版面配置的收件匣。
- 點擊時發出「bloop」聲音，支援匯入自訂聲音。
- 重新設計的**處理程序檢視器**，帶有簡單模式和極客模式。
- 開發人員中的应用程式測試模式（貼上 ID 並確認）。
- 為過度點擊標誌或輸入正確詞語的人準備的隱藏彩蛋。

### 語音與訊息

- **原生 Fake Voice**：Fake Mute 和 Fake Deafen 在麥克風和耳機彈出視窗中
  一起同步，設定中有教學，並有可選快速鍵。
- **Fake Message**：只在你的畫面上編輯一則訊息的外觀，
  不向 Discord 傳送任何內容。

### 語言

- 新功能在同一版本中就會翻譯成**應用程式的所有語言**，
  並遵循帳號中設定的語言。巴西葡萄牙語是本專案的來源語言。

## 版本記錄

- **0.2** — NyxCord 誕生：自有名稱、標誌和執行檔，瀏覽器風格分頁，
  橫向伺服器，Violet 主題和本機徽章。
- **0.3** — 設定中的玻璃效果和膠囊式 NyxCord 版面配置。
- **0.4** — 主題、背景圖片、可調整 blur 和 neon、藥丸形文字方塊、
  膠囊彈出視窗和彩色主題建立器。
- **0.5** — 分離的背景、14px 預設邊距、三膠囊好友畫面、
  膠囊顏色和漸層、伺服器圖示形狀、RGB neon、快速切換帳號和無限制本機我的最愛。
- **0.6** — 版面配置編輯器、自訂主題完整顏色、貼上按鈕、收件匣、
  圓角標題列、已讀頻道對比和處理程序檢視器。
- **0.7** — 原生 Fake Voice、Fake Message、自訂字型、自訂文字顏色、
  66 種應用程式圖示變體、0 到 200% 的 neon 強度，以及 Card 和 Pop-Up 分離的透明度。
- **0.8** — 所有 neon 的 RGB neon、neon 前方的通知圓點、圓角伺服器標題列、
  帶 YouTube 的 Music Workspace、點擊 bloop、儲存/載入外觀和版面配置、右側訊息、
  其他帳號通知、202 個國家和地區的旗幟圖示、玻璃更名為「Estilo iOS 28」，
  以及 wobbly 動畫。
- **0.9.1** — 全新介面、Rich Presence 面板、應用程式內更新，以及 32 種語言的安裝程式。
- **0.10.0** — 完全移除了 Music Workspace（音樂將遷移到獨立應用程式 **NyxSong**，即將推出）；聊天不再向上跳或卡住；自訂現在可以正確儲存；新聞彈出視窗只顯示一次；透明度和模糊已簡化（三個控制項）；可選的自動更新，下載獨立執行檔（在「關於」中切換）；隨 Windows 啟動。
- **0.12.1** — 活動音樂播放器（拖動進度、下一首/上一首、暫停和複製連結）；提及的**重要**氣泡；對話時間軸和媒體；伺服器環繞的**3D 星球**；即時套用的**主題商店**；附件中的相片編輯器；帶官方標誌的自訂活動和無 ID 測試模式；僅以所選名稱儲存版面；空聊天、回覆時當機、主題中固定紫色和直接永久靜音已修復；膠囊變為卡片。
- **0.11.0** — 活動音樂播放器（拖動進度、下一首/上一首、暫停和複製連結）；提及的**重要**氣泡；對話時間軸和媒體；伺服器環繞的**3D 星球**；即時套用的**主題商店**；附件中的相片編輯器；帶官方標誌的自訂活動和無 ID 測試模式；僅以所選名稱儲存版面；空聊天、回覆時當機、主題中固定紫色和直接永久靜音已修復；膠囊變為卡片。

## 授權

在 **PolyForm Noncommercial License 1.0.0** 下散布 — 允許基於非商業目的
使用、修改和分享，並保留[授權](../../LICENSE)聲明。不允許出售或用於賺錢。

## 連結

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC