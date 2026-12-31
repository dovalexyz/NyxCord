<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **关于 0.12.1 版本的通知** — 我们正在调查 0.12.1 的问题。目前请勿下载或使用 0.12.1。**[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) 及更早版本的下载已经恢复**。安装 0.11.0 后，请在**设置 > 关于**中关闭**自动更新**。

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord 标志" width="180">

# NyxCord

**按你的方式使用 Discord：玻璃胶囊、紫色 neon，以及无处不在的动画 — 真正轻量。**

[![版本 0.11.0](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![许可证 PolyForm Noncommercial](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 几十 MB](https://img.shields.io/badge/RAM-%E5%87%A0%E5%8D%81%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ 性能说明**
>
> 当前版本的 NyxCord 可能会因为 **rust-glass** 的真实玻璃效果而稍重一些，但仍然比原版 Discord 更轻。很快——不会等太久——我们将推出 **NyxCord Lite**，这是为性能优先的用户尽可能优化的版本。它不会那么漂亮、时尚，但会尽可能轻量运行。

## 📸 预览

🎨 **按你的方式定制：主题、颜色和界面都由你决定。**

<div align="center">

<h3>主屏幕</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — 主屏幕" width="100%">

<h3>服务器</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — 服务器" width="100%">

<h3>设置</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — 设置" width="100%">

<h3>3D 星球</h3>

<p><em>🌍 你的服务器环绕着一颗可用鼠标旋转的 3D 星球——点击服务器即可查看有新消息的频道。</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D 星球" width="100%">

<h3>主题商店</h3>

<p><em>🎨 主题商店：选一个外观，一键立即应用——整个 NyxCord 换一张脸。</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — 主题商店" width="100%">

<h3>默认主题示例</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — 默认主题示例" width="100%">

</div>

---


用 Rust 编写的原生 Discord 客户端，轻量、快速，并拥有自己的设计：
玻璃胶囊、圆角、可定制的 neon，以及无处不在的动画 — 同时不会成为电脑的负担。
空闲时，NyxCord 几乎不占用处理器，RAM 也只有几十 MB。

> 源代码即将发布到此仓库。目前，本页介绍 NyxCord 已经具备的功能。

> 🪟 **Windows 10/11（目前）**

## 重要提示

NyxCord 是**非官方**客户端，与 Discord Inc. 没有任何关联。
使用非官方客户端可能违反 Discord 的服务条款，并可能导致账号受限或被封禁。
请自行承担风险。

本项目免费且不用于商业目的（见[许可证](../../LICENSE)）。
Nitro 等 Discord 付费功能仍由 Discord 出售：任何购买按钮都会跳转到官方网站，
NyxCord 内不会收取任何费用。

## NyxCord 的功能

### 设计与个性化

- 自有界面采用带 blur 的**玻璃胶囊**，服务器在顶部横向排列，并有
  **浏览器风格标签页**（每个标签页都有图标、标题和 X，并有“+”按钮打开新标签页）。
- **Estilo iOS 28**：界面的玻璃选项，与布局分离。
- 白色、灰色、深色、Onyx 和 Violet 主题应用于整个客户端，还有彩色主题，
  以及可使用多达 10 种颜色圆点的**自定义主题创建器**，渐变支持对角、垂直或水平方向，
  并且是真正的最大颜色（黑色确实是 `#000`）。
- 设置和主页分别设置的**背景图片**
  （最高支持 8K，并提示推荐上限为 4K）。
- 胶囊颜色可按主题自动或手动设置，**边缘霓虹**带颜色、RGB 模式和 0 到 200% 的强度，透明度和模糊也已简化：只有三个控件 — 透明度、背景模糊和胶囊边距。
- 约 10 种服务器图标形状，以及 **66 种应用图标变体**
  （默认、颜色、国家旗帜、表情符号等）。
- **自定义字体**：Windows 字体和导入字体文件，还有自定义文本颜色。
- 玻璃胶囊弹窗、跟随主题的滚动条、非常圆的文本框，
  以及已读频道和未读频道之间的清晰对比。
- 在 Discord 官方登录页之上呈现的自有深紫色登录外观
  （表单、QR、captcha 和 MFA 保持不变）。
- 将外观和布局保存到文件并加载，把你的视觉风格带到另一台 PC。

### 布局编辑器（“移动布局”）

- 选择任意胶囊或卡片，通过屏幕中央的编辑面板实时移动、调整大小
  并更改该部件的颜色。
- 移动会同时移动画面**和**可点击区域；部件会锚定在正确的比例上，
  改变缩放或边距时不会消失。
- 适用于主页、设置、个人资料、服务器和主要弹窗。快捷键：`Ctrl+Shift+L`。

### 动态与动画

- 窗口和胶囊上的 compiz 风格 **wobbly** 效果，带有独立开关。
- 切换屏幕、标签页和账号的流畅动画，即使快速点击也能保持顺滑。
- 为偏好一切干脆利落的人提供移除所有动画的选项。

### 日常功能

- **无限制收藏**（“突破收藏上限”选项，仅本地）：
  固定人物、频道和通话；固定的 DM 可以在列表中上下移动。
- 在专用胶囊中**快速切换账号**，包括在其上滚动切换，
  并显示其他账号 DM 和提及的通知卡片。
- 已发送消息显示在**右侧**，采用即时通讯风格，照片、昵称、服务器标签和时间对齐
  （在外观中开关）。
- 在聊天中按向下箭头可找回你最后发送的消息。
- 一键静音服务器，左键直接打开服务器设置，以及 NyxCord 布局的收件箱。
- 点击时发出“bloop”声音，支持导入自定义声音。
- 重新设计的**进程查看器**，带有简单模式和极客模式。
- 开发者中的应用测试模式（粘贴 ID 并确认）。
- 为过度点击标志或输入正确词语的人准备的隐藏彩蛋。

### 语音与消息

- **原生 Fake Voice**：Fake Mute 和 Fake Deafen 在麦克风和耳机弹窗中
  一起同步，设置中有教程，并有可选快捷键。
- **Fake Message**：只在你的屏幕上编辑一条消息的外观，
  不向 Discord 发送任何内容。

### 语言

- 新功能在同一版本中就会翻译成**应用的所有语言**，
  并遵循账号中配置的语言。巴西葡萄牙语是本项目的源语言。

## 版本历史

- **0.2** — NyxCord 诞生：自有名称、标志和可执行文件，浏览器风格标签页，
  横向服务器，Violet 主题和本地徽章。
- **0.3** — 设置中的玻璃效果和胶囊式 NyxCord 布局。
- **0.4** — 主题、背景图片、可调 blur 和 neon、药丸形文本框、
  胶囊弹窗和彩色主题创建器。
- **0.5** — 分离的背景、14px 默认边距、三胶囊好友界面、
  胶囊颜色和渐变、服务器图标形状、RGB neon、快速切换账号和无限制本地收藏。
- **0.6** — 布局编辑器、自定义主题完整颜色、粘贴按钮、收件箱、
  圆角标题栏、已读频道对比和进程查看器。
- **0.7** — 原生 Fake Voice、Fake Message、自定义字体、自定义文本颜色、
  66 种应用图标变体、0 到 200% 的 neon 强度，以及 Card 和 Pop-Up 分离的透明度。
- **0.8** — 所有 neon 的 RGB neon、neon 前方的通知圆点、圆角服务器标题栏、
  带 YouTube 的 Music Workspace、点击 bloop、保存/加载外观和布局、右侧消息、
  其他账号通知、202 个国家和地区的旗帜图标、玻璃更名为“Estilo iOS 28”，
  以及 wobbly 动画。
- **0.9.1** — 全新界面、Rich Presence 面板、应用内更新，以及 32 种语言的安装程序。
- **0.10.0** — 完全移除了 Music Workspace（音乐将迁移到独立应用 **NyxSong**，即将推出）；聊天不再向上跳或卡住；自定义现在可以正确保存；新闻弹窗只显示一次；透明度和模糊已简化（三个控件）；可选的自动更新，下载独立可执行文件（在“关于”中切换）；随 Windows 启动。
- **0.12.1** — 活动音乐播放器（拖动进度、下一首/上一首、暂停和复制链接）；提及的**重要**气泡；对话时间线和媒体；服务器环绕的**3D 星球**；即时应用的**主题商店**；附件中的照片编辑器；带官方标志的自定义活动和无 ID 测试模式；仅以所选名称保存布局；空聊天、回复时崩溃、主题中固定紫色和直接永久静音已修复；胶囊变为卡片。
- **0.11.0** — 活动音乐播放器（拖动进度、下一首/上一首、暂停和复制链接）；提及的**重要**气泡；对话时间线和媒体；服务器环绕的**3D 星球**；即时应用的**主题商店**；附件中的照片编辑器；带官方标志的自定义活动和无 ID 测试模式；仅以所选名称保存布局；空聊天、回复时崩溃、主题中固定紫色和直接永久静音已修复；胶囊变为卡片。

## 许可证

在 **PolyForm Noncommercial License 1.0.0** 下分发 — 允许出于非商业目的
使用、修改和分享，并保留[许可证](../../LICENSE)声明。不允许出售或用于赚钱。

## 链接

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC