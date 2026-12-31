<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **버전 0.12.1에 대한 공지** — 0.12.1의 문제를 조사 중입니다. 당분간 0.12.1을 다운로드하거나 사용하지 마세요. **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) 및 이전 버전의 다운로드가 돌아왔습니다**. 0.11.0을 설치한 후 **설정 > 정보**에서 **자동으로 업데이트**를 꺼서 자동 업데이트를 비활성화하세요.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord 로고" width="180">

# NyxCord

**내 방식대로 쓰는 Discord: 유리 캡슐, 보라색 neon, 그리고 모든 곳의 애니메이션 — 정말로 가볍습니다.**

[![버전 0.11.0](https://img.shields.io/badge/%EB%B2%84%EC%A0%84-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![라이선스 PolyForm Noncommercial](https://img.shields.io/badge/%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 수십 MB](https://img.shields.io/badge/RAM-%EC%88%98%EC%8B%AD%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ 성능 안내**
>
> 현재 NyxCord 버전은 **rust-glass**의 실제 유리 효과 때문에 조금 더 무거울 수 있지만, 그래도 오리지널 Discord보다는 가볍습니다. 곧 — 오래 걸리지 않을 것입니다 — 성능을 최우선으로 생각하는 분들을 위해 최대한 최적화한 **NyxCord Lite**를 출시하겠습니다. 덜 예쁘고 덜 스타일리시하겠지만, 가능한 한 가볍게 실행되도록 만들겠습니다.

## 📸 미리보기

🎨 **내 방식대로 꾸미세요: 테마, 색상, 인터페이스 모두 자유롭게 맞춤 설정할 수 있습니다.**

<div align="center">

<h3>홈 화면</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — 홈 화면" width="100%">

<h3>서버</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — 서버" width="100%">

<h3>설정</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — 설정" width="100%">

<h3>3D 행성</h3>

<p><em>🌍 마우스로 돌리는 3D 행성 주위를 서버들이 공전합니다 — 서버를 클릭하면 새 메시지가 있는 채널을 볼 수 있어요.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — 3D 행성" width="100%">

<h3>테마 상점</h3>

<p><em>🎨 테마 상점: 원하는 룩을 골라 한 번의 클릭으로 바로 적용 — NyxCord 전체의 얼굴이 바뀝니다.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — 테마 상점" width="100%">

<h3>기본 테마 예시</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — 기본 테마 예시" width="100%">

</div>

---


Rust로 작성된 네이티브 Discord 클라이언트로, 가볍고 빠르며 자체 디자인을 갖추고 있습니다:
유리 캡슐, 둥근 모서리, 사용자 지정 가능한 neon, 그리고 모든 곳의 애니메이션 — 컴퓨터에
부담이 되지 않으면서요. 유휴 상태에서는 NyxCord가 프로세서를 거의 사용하지 않고
RAM도 수십 MB 수준에 머뭅니다.

> 소스 코드는 곧 이 저장소에 공개될 예정입니다. 그동안 이 페이지는
> NyxCord에 이미 있는 기능을 설명합니다.

> 🪟 **Windows 10/11 (현재)**

## 중요 안내

NyxCord는 **비공식** 클라이언트이며 Discord Inc.와 아무런 관련이 없습니다.
비공식 클라이언트를 사용하면 Discord 서비스 약관을 위반할 수 있으며 계정 제한이나
차단으로 이어질 수 있습니다. 본인 책임하에 사용하세요.

이 프로젝트는 무료이며 상업적 목적이 없습니다([라이선스](../../LICENSE) 참조).
Nitro와 같은 Discord의 유료 기능은 계속 Discord가 판매합니다: 모든 구매 버튼은
공식 사이트로 이동하며, NyxCord 안에서는 아무것도 청구되지 않습니다.

## NyxCord의 기능

### 디자인 및 개인 설정

- blur가 있는 **유리 캡슐** 자체 인터페이스, 상단에 가로로 배치된 서버,
  그리고 **브라우저 스타일 탭**(각 탭에 아이콘, 제목, X가 있고 새 탭을 여는
  "+" 버튼이 있습니다).
- **Estilo iOS 28**: 레이아웃과 분리된 인터페이스의 유리 옵션입니다.
- 클라이언트 전체에 적용되는 흰색, 회색, 어두운색, Onyx, Violet 테마, 컬러 테마,
  그리고 최대 10가지 색상을 점으로 고르는 **사용자 지정 테마 제작기**. 그라데이션은
  대각선, 세로, 가로 방향을 지원하며 진짜 최대 색상까지 가능합니다(검정은 정말 `#000`입니다).
- 설정과 홈 화면에 따로 설정하는 **배경 이미지**
  (최대 8K까지 지원하며, 권장 최대값은 4K라는 안내가 표시됩니다).
- 캡슐 색상은 테마에서 자동 또는 수동, 색상·RGB 모드·0~200% 강도의 **가장자리 네온**, 그리고 단순해진 투명도와 블러: 컨트롤은 세 개뿐 — 투명도, 배경 블러, 캡슐 여백.
- 약 10가지 서버 아이콘 모양과 **66가지 앱 아이콘 변형**
  (기본, 색상, 국가 깃발, 이모지 등).
- **사용자 지정 글꼴**: Windows 글꼴과 글꼴 파일 가져오기,
  그리고 텍스트의 사용자 지정 색상.
- 유리 캡슐 팝업, 테마를 따르는 스크롤바, 아주 둥근 텍스트 상자,
  읽은 채널과 읽지 않은 채널 사이의 뚜렷한 대비.
- Discord 공식 로그인 페이지 위에 얹힌 자체 짙은 보라색 로그인 화면
  (양식, QR, captcha, MFA는 그대로입니다).
- 외관과 레이아웃을 파일로 저장하고 불러와 내 모습을 다른 PC로 가져갈 수 있습니다.

### 레이아웃 편집기("레이아웃 이동")

- 원하는 캡슐이나 카드를 선택하고 화면 중앙의 편집 패널에서 그 조각을
  실시간으로 이동, 크기 조절, 색상 변경할 수 있습니다.
- 이동하면 그림 **과** 클릭 가능한 영역이 함께 움직이며, 조각은 올바른 비율에
  고정되어 확대/축소나 여백을 바꿔도 사라지지 않습니다.
- 홈 화면, 설정, 프로필, 서버, 주요 팝업에 적용됩니다. 단축키: `Ctrl+Shift+L`.

### 움직임과 애니메이션

- 창과 캡슐에 적용되는 compiz 스타일 **wobbly** 효과, 자체 토글 포함.
- 화면, 탭, 계정 전환의 부드러운 애니메이션은 빠른 클릭에서도
  계속 매끄럽게 흐릅니다.
- 모든 것을 담백하게 선호하는 사람을 위해 모든 애니메이션을 제거하는 옵션.

### 일상 기능

- **무제한 즐겨찾기**("즐겨찾기 제한 깨기" 옵션, 로컬 전용):
  사람, 채널, 통화를 고정할 수 있으며 고정된 DM은 목록에서 위아래로 이동할 수 있습니다.
- 전용 캡슐에서의 **빠른 계정 전환**. 그 위에서 스크롤해도 전환되며,
  다른 계정의 DM과 멘션 알림 카드도 표시됩니다.
- 메신저 스타일로 **오른쪽**에 표시되는 보낸 메시지. 사진, 닉네임, 서버 태그,
  시간이 정렬됩니다(외관의 토글).
- 채팅에서 아래쪽 화살표를 누르면 마지막으로 보낸 메시지를 되찾을 수 있습니다.
- 한 번의 클릭으로 서버 음소거, 왼쪽 클릭으로 바로 서버 설정,
  NyxCord 레이아웃의 받은 편지함.
- 클릭할 때 나는 "bloop" 소리, 사용자 지정 소리 가져오기 포함.
- 간단 모드와 너드 모드를 갖춘 새롭게 디자인된 **프로세스 뷰어**.
- 개발자용 앱 테스트 모드(ID를 붙여 넣고 확인).
- 로고를 너무 많이 클릭하거나 올바른 단어를 입력하는 사람을 위한 숨겨진 이스터 에그.

### 음성 및 메시지

- **네이티브 Fake Voice**: 마이크와 헤드폰 팝업에서 함께 동기화되는
  Fake Mute와 Fake Deafen. 설정에 튜토리얼이 있고 선택적 단축키도 있습니다.
- **Fake Message**: Discord에 아무것도 보내지 않고 내 화면에서만 메시지의
  모습을 편집합니다.

### 언어

- 새 기능은 같은 버전에서 **앱의 모든 언어**로 번역되어 나오며,
  계정에 설정된 언어를 따릅니다. 브라질 포르투갈어가 프로젝트의 원본 언어입니다.

## 버전 기록

- **0.2** — NyxCord 탄생: 자체 이름, 로고, 실행 파일, 브라우저 스타일 탭,
  가로 서버, Violet 테마, 로컬 배지.
- **0.3** — 설정의 유리 효과와 캡슐로 된 NyxCord 레이아웃.
- **0.4** — 테마, 배경 이미지, 조절 가능한 blur와 neon, 알약 모양 텍스트 상자,
  캡슐 팝업, 컬러 테마 제작기.
- **0.5** — 분리된 배경, 기본 여백 14px, 세 개의 캡슐로 된 친구 화면,
  캡슐 색상과 그라데이션, 서버 아이콘 모양, RGB neon, 빠른 계정 전환,
  무제한 로컬 즐겨찾기.
- **0.6** — 레이아웃 편집기, 사용자 지정 테마의 완전한 색상, 붙여넣기 버튼,
  받은 편지함, 둥근 헤더, 읽은 채널 대비, 프로세스 뷰어.
- **0.7** — 네이티브 Fake Voice, Fake Message, 사용자 지정 글꼴,
  텍스트 사용자 지정 색상, 66가지 앱 아이콘 변형, 0~200% neon 강도,
  Card와 Pop-Up의 분리된 투명도.
- **0.8** — 모든 neon의 RGB neon, neon 앞에 표시되는 알림 점,
  둥근 서버 헤더, YouTube가 있는 Music Workspace, 클릭 시 bloop,
  외관과 레이아웃 저장/불러오기, 오른쪽 메시지, 다른 계정 알림,
  202개 국가 및 지역의 깃발 아이콘, "Estilo iOS 28"로 이름이 바뀐 유리 효과,
  그리고 wobbly 애니메이션.
- **0.9.1** — 완전히 새로운 인터페이스, Rich Presence 패널, 앱 내 업데이트, 32개 언어 설치 프로그램.
- **0.10.0** — Music Workspace 완전 제거(음악은 별도 **NyxSong** 앱으로 이동, 곧 출시); 채팅이 더 이상 위로 튀거나 멈추지 않음; 사용자 지정이 이제 제대로 저장됨; 새 소식 팝업은 한 번만 표시; 단순해진 투명도와 블러(컨트롤 세 개); 독립 실행 파일을 다운로드하는 선택적 자동 업데이트(정보의 토글); Windows와 함께 시작.
- **0.12.1** — 활동 음악 플레이어(탐색, 다음/이전, 일시 정지, 링크 복사); 멘션용 **중요** 버블; 대화 타임라인과 미디어; 서버가 궤도를 도는 **3D 행성**; 즉시 적용되는 **테마 스토어**; 첨부 파일 사진 편집기; 공식 로고가 있는 사용자 지정 활동과 ID 없는 테스트 모드; 선택한 이름만으로 레이아웃 저장; 빈 채팅, 답장 시 충돌, 테마의 고정 보라색, 직접 영구 음소거 수정; 캡슐이 카드가 되었습니다.
- **0.11.0** — 활동 음악 플레이어(탐색, 다음/이전, 일시 정지, 링크 복사); 멘션용 **중요** 버블; 대화 타임라인과 미디어; 서버가 궤도를 도는 **3D 행성**; 즉시 적용되는 **테마 스토어**; 첨부 파일 사진 편집기; 공식 로고가 있는 사용자 지정 활동과 ID 없는 테스트 모드; 선택한 이름만으로 레이아웃 저장; 빈 채팅, 답장 시 충돌, 테마의 고정 보라색, 직접 영구 음소거 수정; 캡슐이 카드가 되었습니다.

## 라이선스

**PolyForm Noncommercial License 1.0.0**에 따라 배포됩니다 — 비상업적 목적의
사용, 변경, 공유가 허용되며 [라이선스](../../LICENSE) 고지를 유지해야 합니다.
판매하거나 돈을 벌기 위해 사용하는 것은 허용되지 않습니다.

## 링크

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC