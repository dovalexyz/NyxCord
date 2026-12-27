<div align="center">

[English (US)](../../README.md) · [Português (Brasil)](../../README.pt-BR.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord 標誌" width="180">

# NyxCord

**用你的方式使用 Discord：玻璃膠囊、紫色 neon，以及無處不在的動畫 — 真正輕量。**

[![版本 0.8](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 開發中](https://img.shields.io/badge/0.9-%E9%96%8B%E7%99%BC%E4%B8%AD-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![授權 PolyForm Noncommercial](https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 幾十 MB](https://img.shields.io/badge/RAM-%E5%B9%BE%E5%8D%81%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

以 Rust 撰寫的原生 Discord 用戶端，輕量、快速，並擁有自己的設計：
玻璃膠囊、圓角、可自訂的 neon，以及無處不在的動畫 — 同時不會成為電腦的負擔。
閒置時，NyxCord 幾乎不佔用處理器，RAM 也只有幾十 MB。

> 原始碼即將發佈到此儲存庫。目前，本頁介紹 NyxCord 已經具備的功能。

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
- 膠囊顏色可依主題自動或手動設定，**邊緣 neon** 可調整顏色、RGB 模式和 0 到 200% 的強度，
  Card 和 Pop-Up 分別設定透明度，卡片和膠囊的模糊也可調整。
- 膠囊邊距可調整，在任何數值下都能保持全部對齊。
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

### Music Workspace

- 音樂按鈕會將 Discord 向左滑動，並從右側帶入音樂工作區，
  帶有持久的迷你播放器和保留的狀態。
- 用戶端內精簡的 YouTube：Google 登入、首頁、搜尋、訂閱、記錄和媒體庫，
  預設 720p，1080p 帶有用量提示，還有保持輕量的僅音訊模式。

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

## 開發中：0.9

迄今最大的更新正在建構中：

- 僅使用 NyxCord 版面配置，**所有畫面都重新設計** — 甚至最小的畫面 —
  設定也重新組織，位置和標題保持一致。
- 真正無處不在的動畫：按鈕、hover、類別、彈出視窗、靜音/取消靜音、個人檔案 —
  沒有任何生硬的轉場，同時閒置佔用保持接近於零。
- 重新設計且僅使用 YouTube 的 Music Workspace。
- 頭像快取修復、切換伺服器和分頁時的交叉淡化、始終為黑色的自訂標題列，
  以及與新設計相容的版面配置編輯器。

## 授權

在 **PolyForm Noncommercial License 1.0.0** 下散布 — 允許基於非商業目的
使用、修改和分享，並保留[授權](../../LICENSE)聲明。不允許出售或用於賺錢。

## 連結

- **Hub do DoVale** — Pedro 的個人網站：https://dovalexyz.github.io/DoValeHub/
- **YouTube** — @dovalexyz 頻道：https://www.youtube.com/@dovalexyz
- **GitHub** — 建立者個人檔案：https://github.com/dovalexyz
