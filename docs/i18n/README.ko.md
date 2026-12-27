<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="NyxCord 로고" width="180">

# NyxCord

**내 방식대로 쓰는 Discord: 유리 캡슐, 보라색 neon, 그리고 모든 곳의 애니메이션 — 정말로 가볍습니다.**

[![버전 0.8](https://img.shields.io/badge/%EB%B2%84%EC%A0%84-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 개발 중](https://img.shields.io/badge/0.9-%EA%B0%9C%EB%B0%9C%20%EC%A4%91-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![라이선스 PolyForm Noncommercial](https://img.shields.io/badge/%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM 수십 MB](https://img.shields.io/badge/RAM-%EC%88%98%EC%8B%AD%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Rust로 작성된 네이티브 Discord 클라이언트로, 가볍고 빠르며 자체 디자인을 갖추고 있습니다:
유리 캡슐, 둥근 모서리, 사용자 지정 가능한 neon, 그리고 모든 곳의 애니메이션 — 컴퓨터에
부담이 되지 않으면서요. 유휴 상태에서는 NyxCord가 프로세서를 거의 사용하지 않고
RAM도 수십 MB 수준에 머뭅니다.

> 소스 코드는 곧 이 저장소에 공개될 예정입니다. 그동안 이 페이지는
> NyxCord에 이미 있는 기능을 설명합니다.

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
- 테마에 따른 자동 또는 수동 캡슐 색상, 색상·RGB 모드·0~200% 강도를 조절하는
  **가장자리 neon**, Card와 Pop-Up에 따로 적용되는 투명도, 그리고 카드와
  캡슐의 조절 가능한 흐림 효과.
- 어떤 값에서도 모든 것이 정렬된 상태를 유지하는 조절 가능한 캡슐 여백.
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

### Music Workspace

- Discord를 왼쪽으로 밀고 오른쪽에서 음악 워크스페이스를 가져오는 음악 버튼.
  계속 유지되는 미니 플레이어와 보존되는 상태를 갖추고 있습니다.
- 클라이언트 안의 가벼운 YouTube: Google 로그인, 홈, 검색, 구독, 기록,
  보관함, 기본 720p, 소비량 안내가 있는 1080p, 그리고 가볍게 유지하기 위한
  오디오 전용 모드.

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

## 개발 중: 0.9

지금까지 가장 큰 업데이트가 만들어지고 있습니다:

- NyxCord 레이아웃만 사용하며, **모든 화면이 새롭게 디자인**됩니다 — 가장 작은 화면까지 —
  그리고 설정은 위치와 제목이 일관되도록 재구성됩니다.
- 말 그대로 모든 곳의 애니메이션: 버튼, hover, 카테고리, 팝업,
  음소거/음소거 해제, 프로필 — 건조한 전환은 하나도 없으며, 유휴 상태의
  소비량은 0에 가깝게 유지됩니다.
- 새롭게 디자인되고 YouTube만 사용하는 Music Workspace.
- 아바타 캐시 수정, 서버와 탭 전환 시 크로스페이드, 항상 검은색인 사용자 지정
  제목 표시줄, 새 디자인과 호환되는 레이아웃 편집기.

## 라이선스

**PolyForm Noncommercial License 1.0.0**에 따라 배포됩니다 — 비상업적 목적의
사용, 변경, 공유가 허용되며 [라이선스](../../LICENSE) 고지를 유지해야 합니다.
판매하거나 돈을 벌기 위해 사용하는 것은 허용되지 않습니다.

## 링크

- **Hub do DoVale** — Pedro의 개인 사이트: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — @dovalexyz 채널: https://www.youtube.com/@dovalexyz
- **GitHub** — 제작자 프로필: https://github.com/dovalexyz
