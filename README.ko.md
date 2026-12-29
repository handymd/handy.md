<div align="center">

<img src="images/icon.svg" width="96" height="96" alt="">

# handy.md

**생각하며 쓰다**

노트 하나가 `.md` 파일 하나인 네이티브 Markdown 노트 앱입니다. 순서도와 마인드맵을 노트 안에 바로 그리고, 내 iCloud나 WebDAV 서버로 동기화합니다.

[English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · 한국어

[웹사이트](https://handy.md/ko) · [App Store](https://apps.apple.com/app/id6841505039) · [Mac용 다운로드](https://download.handy.md/Handy.dmg) · [편집기 써 보기](https://handy.md/new?lang=ko) · [업데이트 내역](https://handy.md/ko/changelog)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ko/hero-dark.webp">
  <img src="images/ko/hero-light.webp" width="880" alt="Mac의 handy.md: 왼쪽에 폴더와 태그, 가운데에 노트 목록, 오른쪽에 그림이 있는 노트가 열려 있습니다.">
</picture>

</div>

## handy.md를 쓰는 이유

**노트는 보통 파일입니다.** 노트 하나가 폴더에 있는 Markdown 파일 하나이고, 쓴 내용은 한 바이트도 바꾸지 않습니다. 지금이든 20년 뒤든 다른 편집기로 열 수 있습니다.

**미리보기 창이 없습니다.** Markdown 기호는 커서 주변에만 보입니다. 커서가 떠나면 서식이 적용된 모습으로 바뀌므로, 쓰는 자리에서 그대로 읽습니다.

**네이티브 앱입니다.** 글자, 표, 보드, 마인드맵을 handy.md가 Go로 직접 그립니다. 웹 뷰도 Electron도 쓰지 않습니다. 긴 노트를 스크롤할 때도 화면에 보이는 부분만 그립니다.

## 그림도 텍스트입니다

보드, 마인드맵, 다이어그램은 모두 노트 안의 코드 블록입니다. 화면에서 보드나 마인드맵을 편집하면 handy.md가 해당 텍스트도 고치므로, 어떤 편집기에서든 파일을 읽을 수 있습니다. 보드의 텍스트 형식은 공개되어 있으며, 명세는 [handymd/board](https://github.com/handymd/board)에 있습니다.

### 보드

스티커 메모, 도형, 연결선, 손글씨, 마인드맵을 한 캔버스에 놓습니다. 노트의 문단과 문단 사이에 들어갑니다.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ko/board-dark.webp">
  <img src="images/ko/board-light.webp" width="640" alt="노트 안의 보드: 스티커 메모 두 장이 상자로 이어지고, 상자 세 개가 손으로 동그라미 친 주황색 타원으로 이어집니다. 아래에는 작은 마인드맵이 있습니다.">
</picture>
</div>

<details>
<summary>이 보드의 텍스트</summary>

````markdown
```board
note n1 0,0 150x150 "사용자 의견:\n검색이 안 보여요" fill=yellow
note n2 0,180 150x150 "새로운 노트 버튼\n더 눈에 띄게" fill=green
round-rect a 230,20 150x56 "상단 검색창" stroke=blue size=18
round-rect b 230,120 150x56 "태그 줄" stroke=blue size=18
round-rect c 230,220 150x56 "노트 목록" stroke=blue size=18
ellipse d 460,110 130x76 "새 홈" fill=orange size=18
n1 -> a
n2 -> c
a -> d
b -> d
c -> d
ink s1 432,84 186x126 width=3 d=M6,60c-2,-30,38,-56,88,-55c52,1,92,22,91,53c-1,30,-42,54,-92,53c-48,-1,-86,-20,-88,-50c-1,-14,10,-28,26,-36
mindmap m 0,440 "- 다음 단계\n  - 시안\n    - 라이트\n    - 다크\n  - 리뷰\n  - 공개"
```
````

</details>

### 마인드맵과 다이어그램

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ko/live-map-dark.webp">
  <img src="images/ko/live-map-light.webp" alt="김장 마인드맵: 재료, 사람, 끝나고, 세 갈래로 나뉩니다.">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ko/live-charts-dark.webp">
  <img src="images/ko/live-charts-light.webp" alt="달마다 마신 커피 잔 수를 나타낸 차트: 막대는 아이스 아메리카노, 선은 따뜻한 아메리카노입니다.">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**목록이 곧 마인드맵입니다.** 들여 쓴 목록을 마인드맵으로 보고, 그 위에서 바로 입력하세요. <kbd>Tab</kbd>은 하위 노드를, <kbd>Return</kbd>은 같은 수준의 노드를 추가하며 원래 목록도 함께 바뀝니다.

</td>
<td valign="top">

**Mermaid는 쓴 자리에 그려집니다.** 순서도, 시퀀스 다이어그램, 간트 차트, 막대 차트 등을 지원합니다. 순서도는 보드로 변환해 자유롭게 배치할 수 있습니다.

</td>
</tr>
</table>

## 그 밖의 기능

| 기능 | 설명 |
|---|---|
| **정리** | 여러 단계로 중첩되는 폴더, 하위 태그를 둘 수 있는 `#태그`, `[[위키 링크]]`와 백링크를 씁니다. 백링크에는 아직 링크하지 않은 언급도 나옵니다. 속성은 YAML front matter입니다. |
| **검색** | 빠른 열기(<kbd>⇧⌘P</kbd>)는 먼저 제목을 유사 검색하고(병음 포함), 이어서 모든 노트의 본문을 찾습니다. 영어와 중국어 노트는 쓰인 낱말이 달라도 같은 내용을 다룬 것까지 찾으며, 여기에 쓰는 모델은 기기에서 실행됩니다. |
| **표** | 셀 하나하나가 독립된 편집기여서 서식, 목록, 링크를 넣을 수 있습니다. |
| **수식** | LaTeX으로 씁니다. 줄 안에도, 별도의 줄에도 넣을 수 있고 화학식도 지원합니다. |
| **모으기** | 웹, Word, Google Docs에서 서식을 유지한 채 붙여넣습니다. Mac에서는 어느 앱에서든 전역 단축키로 빠른 메모를 적고, ‘메모’ 앱이나 Obsidian 보관함을 가져올 수 있습니다. |
| **버전 기록** | 노트를 이전 버전과 단어 단위로 비교하고 복원할 수 있습니다. 기록은 각 기기에 저장됩니다. |
| **내보내기** | 노트 하나를 Markdown, 일반 텍스트, PDF, 웹 페이지로 내보냅니다. 폴더, 태그 또는 보관함 전체는 PDF를 뺀 나머지 형식으로 내보낼 수 있습니다. |
| **AI 앱** | 들어 있는 [MCP](https://modelcontextprotocol.io) 서버로 Claude, Cursor 같은 앱이 노트를 검색하고 읽을 수 있으며, 허용하면 고칠 수도 있습니다. 서버는 사용자의 Mac에서 실행되며, Lifetime이 필요합니다. |

각 기능은 [사용 안내](https://handy.md/ko/guide/getting-started)에서 설명합니다.

### AI 앱을 위한 스킬

AI 앱에서 handy.md를 쓰도록 돕는 스킬이 두 가지 있습니다. [`handy`](skills/handy/SKILL.md)는 앱을 찾아 MCP 서버에 연결하고 노트를 다룹니다. [`board`](https://github.com/handymd/board/blob/main/skills/board/SKILL.md)는 보드를 쓰고 고칩니다. Claude Code에서는 다음과 같이 입력합니다.

```text
/plugin install handy --marketplace handymd/handy.md
/plugin install board --marketplace handymd/handy.md
```

스킬을 지원하는 다른 앱에서는 스킬 폴더를 그 앱이 스킬을 두는 위치에 복사하세요.

`handy` 스킬은 MCP 서버를 쓰므로 Lifetime이 필요합니다. Mac용 Lifetime은 아직 판매하지 않습니다. `board` 스킬은 무료이며 handy.md 없이도 쓸 수 있습니다.

## 지원 현황

iPhone, iPad, Mac용이 나와 있습니다.

| 플랫폼 | 상태 |
|---|---|
| iPhone, iPad | [App Store](https://apps.apple.com/app/id6841505039)에서 다운로드할 수 있습니다. 중국 본토와 유럽 연합의 App Store에는 아직 없습니다 |
| Mac | [여기에서 다운로드](https://download.handy.md/Handy.dmg)하세요. macOS 13 이상이 필요하며 업데이트는 앱이 스스로 합니다. 지금은 무료 버전이고, Lifetime은 곧 판매합니다. |
| 웹 | [handy.md/new](https://handy.md/new?lang=ko)에서 계정 없이 브라우저로 노트 하나를 쓸 수 있습니다. 테스트 중인 [app.handy.md](https://app.handy.md/)에서는 노트가 브라우저에 저장됩니다. 컴퓨터의 Chrome이나 Edge에서는 폴더에 있는 `.md` 파일도 열 수 있습니다. |

Windows와 Android 버전은 당분간 계획이 없습니다.

기간 제한 없이 무료로 쓸 수 있습니다. Lifetime(평생 이용권)은 한 번만 결제하며, 사용자의 iCloud나 WebDAV 서버를 통한 동기화, 충돌 자동 병합, AI 앱을 위한 MCP 서버, PDF 내보내기, 추가 테마 다섯 가지, 7일이 지난 버전 기록, 그리고 구입 후 12개월 안에 나온 모든 새 기능이 포함됩니다. 자세한 내용은 [가격](https://handy.md/ko/pricing)에 있습니다.

## 질문과 문제 신고

문제를 알리거나 제안하려면 [이슈를 열어](https://github.com/handymd/handy.md/issues/new/choose) 주세요. 한국어로 써도 됩니다. 먼저 [가이드](https://handy.md/ko/guide)와 [자주 묻는 질문](https://handy.md/ko/faq)을 살펴보세요. 답이 이미 있을 수 있습니다.

이슈는 공개됩니다. 개인 노트, 복구 코드, 비밀번호는 올리지 마세요. 공개하기 어려운 내용이나 구입에 관한 문의는 [support@handy.md](mailto:support@handy.md)로 보내 주세요.

## 이 저장소에 대하여

handy.md의 소개와 `handy` 스킬을 담고, 문제 신고와 제안을 받는 저장소입니다. 앱의 소스 코드는 여기에 없습니다.

`handy` 스킬, 곧 [`skills/handy`](skills/handy) 폴더에는 [Apache License 2.0](skills/handy/LICENSE)이 적용됩니다. 다만 handy.md라는 이름과 아이콘을 쓸 권리는 포함되지 않습니다.

그 밖의 글, 그림, “handy.md”라는 이름과 아이콘은 © 2026 handy.md가 모든 권리를 보유합니다. 보드 형식에는 별도의 저장소와 라이선스가 있습니다.
