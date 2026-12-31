<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **バージョン 0.12.1 に関するお知らせ** — 0.12.1 の問題を調査中です。当面 0.12.1 をダウンロードしたり使用したりしないでください。**[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) 以前のバージョンのダウンロードが戻りました**。0.11.0 をインストールしたら、**設定 > アプリについて**で**自動的に更新する**をオフにして、自動更新を無効にしてください。

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCordのロゴ" width="180">

# NyxCord

**Discordをあなたの思い通りに：ガラスのカプセル、紫のneon、そしてあらゆる場所のアニメーション — 本当に軽量です。**

[![バージョン 0.11.0](https://img.shields.io/badge/%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![ライセンス PolyForm Noncommercial](https://img.shields.io/badge/%E3%83%A9%E3%82%A4%E3%82%BB%E3%83%B3%E3%82%B9-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 数十MB](https://img.shields.io/badge/RAM-%E6%95%B0%E5%8D%81MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ パフォーマンスに関するお知らせ**
>
> 現在のNyxCordは、**rust-glass**による本物のガラス効果のため少し重くなる場合がありますが、それでもオリジナルのDiscordより軽量です。近日中 — そう長くはかかりません — パフォーマンスを最優先する人向けに最大限最適化した**NyxCord Lite**をリリースします。見た目の美しさやスタイリッシュさは控えめになりますが、できる限り軽く動作するよう作られます。

## 📸 プレビュー

🎨 **自分好みにカスタマイズ：テーマも色もインターフェースも、あなたの自由です。**

<div align="center">

<h3>ホーム画面</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — ホーム画面" width="100%">

<h3>サーバー</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — サーバー" width="100%">

<h3>設定</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — 設定" width="100%">

<h3>3Dプラネット</h3>

<p><em>🌍 サーバーが、マウスで回せる3D惑星の周りを周回 — サーバーをクリックすると、新着メッセージのあるチャンネルが見られます。</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3Dプラネット" width="100%">

<h3>テーマストア</h3>

<p><em>🎨 テーマストア：見た目を選んでワンクリックで即適用 — NyxCord全体の顔が変わります。</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — テーマストア" width="100%">

<h3>デフォルトテーマの例</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — デフォルトテーマの例" width="100%">

</div>

---


Rustで書かれたネイティブなDiscordクライアント。軽量で高速、独自のデザインを備えています：
ガラスのカプセル、丸みを帯びた角、カスタマイズ可能なneon、そしてあらゆる場所のアニメーション — それでいてコンピューターの負担にはなりません。アイドル時、NyxCordはCPUをほとんど消費せず、RAMも数十MB程度に収まります。

> ソースコードは近日中にこのリポジトリで公開される予定です。現時点では、
> このページでNyxCordにすでに搭載されている機能を紹介します。

> 🪟 **Windows 10/11（現時点）**

## 重要なお知らせ

NyxCordは**非公式**クライアントであり、Discord Inc.とは一切関係ありません。
非公式クライアントの使用はDiscordの利用規約に違反する可能性があり、アカウントの制限や
停止につながる場合があります。自己責任でご利用ください。

このプロジェクトは無料で、商用目的ではありません（[ライセンス](../../LICENSE)を参照）。
NitroなどのDiscordの有料機能は引き続きDiscordによって販売されます：購入ボタンは
公式サイトへ移動し、NyxCord内で料金が請求されることはありません。

## NyxCordの機能

### デザインとカスタマイズ

- blur付きの**ガラスのカプセル**による独自インターフェース、上部に横並びのサーバー、
  そして**ブラウザ風タブ**（各タブにアイコン、タイトル、Xがあり、「+」ボタンで
  新しいタブを開けます）。
- **Estilo iOS 28**：レイアウトとは分離された、インターフェースのガラスオプション。
- クライアント全体に適用される白、グレー、ダーク、Onyx、Violetのテーマ、カラーテーマ、
  そして最大10色をドットで選べる**カスタムテーマ作成ツール**。グラデーションは
  斜め、縦、横の方向に対応し、本当の最大色まで使えます（黒は本当に`#000`です）。
- 設定画面とホーム画面で別々に設定できる**背景画像**
  （最大8Kまで対応、推奨上限は4Kという注意書き付き）。
- カプセルの色はテーマから自動または手動、色・RGBモード・0〜200%の強さを持つ**縁のネオン**、そしてシンプルになった透明度とぼかし：コントロールは3つだけ — 透明度、背景のぼかし、カプセルの余白。
- 約10種類のサーバーアイコンの形と、**66種類のアプリのアイコンバリエーション**
  （デフォルト、色、国の旗、絵文字など）。
- **カスタムフォント**：Windowsのフォントとフォントファイルのインポート、
  さらにテキストのカスタムカラー。
- ガラスのカプセル型ポップアップ、テーマに追従するスクロールバー、大きく丸い
  テキストボックス、そして既読チャンネルと未読チャンネルの明確なコントラスト。
- Discord公式ログインページの上に重なる、独自のダークパープルのログイン画面
  （フォーム、QR、captcha、MFAはそのままです）。
- 外観とレイアウトをファイルに保存・読み込みして、自分の見た目を別のPCへ
  持っていけます。

### レイアウトエディター（「レイアウトを移動」）

- 任意のカプセルやカードを選択し、画面中央の編集パネルでそのパーツを
  ライブで移動、サイズ変更、色変更できます。
- 移動すると描画**と**クリック可能な領域が一緒に動き、パーツは正しい比率に
  固定されるため、ズームや余白を変えても消えません。
- ホーム画面、設定、プロフィール、サーバー、主要なポップアップで有効です。
  ショートカット：`Ctrl+Shift+L`。

### 動きとアニメーション

- ウィンドウとカプセルに対するcompiz風の**wobbly**効果、専用のトグル付き。
- 画面、タブ、アカウントの切り替えにおける滑らかなアニメーションは、
  素早いクリックでも流れるように動き続けます。
- すべてをあっさりさせたい人のための、すべてのアニメーションを削除するオプション。

### 日常の機能

- **無制限のお気に入り**（「お気に入りの上限を突破」オプション、ローカルのみ）：
  人、チャンネル、通話を固定できます。固定したDMはリスト内で上下に移動できます。
- 専用カプセルでの**素早いアカウント切り替え**。その上でスクロールしても切り替えられ、
  他のアカウントのDMやメンションの通知カードも表示されます。
- メッセンジャー風に**右側**に表示される送信メッセージ。写真、ニックネーム、
  サーバータグ、時刻が揃います（外観のトグル）。
- チャットで下矢印を押すと、最後に送信したメッセージを取り戻せます。
- ワンクリックでサーバーをミュート、左クリックで直接サーバー設定、
  NyxCordレイアウトの受信トレイ。
- クリック時の「bloop」サウンド、カスタムサウンドのインポート付き。
- シンプルモードとオタクモードを備えた、再設計された**プロセスビューアー**。
- 開発者向けのアプリテストモード（IDを貼り付けて確認）。
- ロゴをクリックしすぎたり、正しい単語を入力したりした人のための隠しイースターエッグ。

### 音声とメッセージ

- **ネイティブFake Voice**：マイクとヘッドフォンのポップアップで一緒に同期する
  Fake MuteとFake Deafen。設定内にチュートリアルがあり、オプションの
  ショートカットも使えます。
- **Fake Message**：Discordに何も送信せず、自分の画面上だけでメッセージの
  見た目を編集できます。

### 言語

- 新機能は同じバージョンで**アプリのすべての言語**に翻訳されて登場し、
  アカウントに設定された言語に従います。ブラジルポルトガル語が
  プロジェクトの原語です。

## バージョン履歴

- **0.2** — NyxCord誕生：独自の名前、ロゴ、実行ファイル、ブラウザ風タブ、
  横並びのサーバー、Violetテーマ、ローカルバッジ。
- **0.3** — 設定画面のガラスと、カプセルによるNyxCordレイアウト。
- **0.4** — テーマ、背景画像、調整可能なblurとneon、ピル型テキストボックス、
  カプセル型ポップアップ、カラーテーマ作成ツール。
- **0.5** — 分離された背景、デフォルト余白14px、3つのカプセルのフレンド画面、
  カプセルの色とグラデーション、サーバーアイコンの形、RGB neon、
  素早いアカウント切り替え、無制限のローカルお気に入り。
- **0.6** — レイアウトエディター、カスタムテーマの完全な色、貼り付けボタン、
  受信トレイ、丸みを帯びたヘッダー、既読チャンネルのコントラスト、
  プロセスビューアー。
- **0.7** — ネイティブFake Voice、Fake Message、カスタムフォント、
  テキストのカスタムカラー、66種類のアプリのアイコンバリエーション、
  0〜200%のneonの強さ、CardとPop-Upの分離された透明度。
- **0.8** — すべてのneonにおけるRGB neon、neonの前に表示される通知ドット、
  丸みを帯びたサーバーヘッダー、YouTube付きMusic Workspace、クリック時の
  bloop、外観とレイアウトの保存・読み込み、右側のメッセージ、
  他のアカウントの通知、202の国と地域の旗アイコン、
  「Estilo iOS 28」へ改名されたガラス、そしてwobblyアニメーション。
- **0.9.1** — 完全に新しいインターフェース、Rich Presenceパネル、アプリ内アップデート、32言語対応のインストーラー。
- **0.10.0** — Music Workspaceを完全に削除（音楽は別アプリ**NyxSong**へ、近日公開）；チャットが勝手に上へ跳んだり固まったりしなくなりました；カスタマイズが正しく保存されるようになりました；新着ポップアップは1回だけ表示；透明度とぼかしをシンプル化（3つのコントロール）；単体実行ファイルをダウンロードする任意の自動アップデート（「情報」のトグル）；Windowsと同時に起動。
- **0.12.1** — アクティビティの音楽プレーヤー（シーク、次/前、一時停止、リンクをコピー）；メンション用の**重要**バブル；会話のタイムラインとメディア；サーバーが周回する**3D惑星**；即時適用の**テーマストア**；添付ファイルの写真エディター；公式ロゴ付きカスタムアクティビティとIDなしのテストモード；選択した名前だけでレイアウトを保存；空のチャット、返信時のクラッシュ、テーマの固定紫、直接の永久ミュートを修正；カプセルがカードになりました。
- **0.11.0** — アクティビティの音楽プレーヤー（シーク、次/前、一時停止、リンクをコピー）；メンション用の**重要**バブル；会話のタイムラインとメディア；サーバーが周回する**3D惑星**；即時適用の**テーマストア**；添付ファイルの写真エディター；公式ロゴ付きカスタムアクティビティとIDなしのテストモード；選択した名前だけでレイアウトを保存；空のチャット、返信時のクラッシュ、テーマの固定紫、直接の永久ミュートを修正；カプセルがカードになりました。

## ライセンス

**PolyForm Noncommercial License 1.0.0**の下で配布されています — 非商用目的での
使用、変更、共有が許可されており、[ライセンス](../../LICENSE)の表示を維持する必要があります。
販売したり、お金を稼ぐために使用したりすることは許可されていません。

## リンク

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC