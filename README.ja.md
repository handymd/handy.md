<div align="center">

<img src="images/icon.svg" width="96" height="96" alt="">

# handy.md

**考えながら、書く。**

ネイティブのMarkdownノートアプリ。ノートは1つひとつが`.md`ファイルです。フローチャートもマインドマップもノートに直接描けて、自分のiCloudやWebDAVで同期できます。

[English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · 日本語 · [한국어](README.ko.md)

[Webサイト](https://handy.md/ja) · [App Store](https://apps.apple.com/app/id6841505039) · [Mac版をダウンロード](https://download.handy.md/Handy.dmg) · [エディタを試す](https://handy.md/new?lang=ja) · [更新履歴](https://handy.md/ja/changelog)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ja/hero-dark.webp">
  <img src="images/ja/hero-light.webp" width="880" alt="Macのhandy.md。左にフォルダとタグ、中央にノートのリスト、右に画像の入ったノートが開いている。">
</picture>

</div>

## handy.mdの特長

**ノートは、ふつうのファイルです。** ノート1つがフォルダの中のMarkdownファイル1つで、書いた内容は1バイトも変えずに保存します。今でも20年後でも、ほかのエディタで開けます。

**プレビュー画面はありません。** Markdownの記号は、カーソルのまわりにだけ現れます。カーソルが離れると整った表示に変わるので、同じ場所で書いて、そのまま読めます。

**ネイティブです。** 文字も表もボードもマインドマップも、handy.mdがGoで自ら描画します。WebViewもElectronも使っていません。長いノートのスクロールでも、描くのは画面に見えている部分だけです。

## 図もテキスト

ボード、マインドマップ、図は、どれもノートの中のコードブロックです。ボードやマインドマップを画面上で編集すると、handy.mdが元のテキストも書き換えます。だから、どのエディタでもファイルを読めます。ボードのテキスト形式はオープンで、仕様は[handymd/board](https://github.com/handymd/board)にあります。

### ボード

付箋、図形、コネクタ、手書き、マインドマップを1枚のキャンバスに。ノートの段落と段落の間に置けます。

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ja/board-dark.webp">
  <img src="images/ja/board-light.webp" width="640" alt="ノートの中のボード。2枚の付箋から四角へ、3つの四角から、手書きの丸で囲んだオレンジ色の楕円へ線がつながり、下に小さなマインドマップがある。">
</picture>
</div>

<details>
<summary>このボードの元のテキスト</summary>

````markdown
```board
note n1 0,0 150x150 "感想：\n検索が\n見つからない" fill=yellow
note n2 0,180 150x150 "新規ボタン\n目立たせる" fill=green
round-rect a 230,20 150x56 "上に検索欄" stroke=blue size=18
round-rect b 230,120 150x56 "タグの帯" stroke=blue size=18
round-rect c 230,220 150x56 "ノート一覧" stroke=blue size=18
ellipse d 460,110 130x76 "新ホーム" fill=orange size=18
n1 -> a
n2 -> c
a -> d
b -> d
c -> d
ink s1 432,84 186x126 width=3 d=M6,60c-2,-30,38,-56,88,-55c52,1,92,22,91,53c-1,30,-42,54,-92,53c-48,-1,-86,-20,-88,-50c-1,-14,10,-28,26,-36
mindmap m 0,440 "- 次にやること\n  - デザイン案\n    - ライト\n    - ダーク\n  - レビュー\n  - 公開"
```
````

</details>

### マインドマップと図

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ja/live-map-dark.webp">
  <img src="images/ja/live-map-light.webp" alt="大掃除のマインドマップ。分担、捨てる、開けない、の3つの枝に分かれている。">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ja/live-charts-dark.webp">
  <img src="images/ja/live-charts-light.webp" alt="月ごとに食べたラーメンの杯数のグラフ。棒が杯数、線が医者に言われた上限。">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**リストがマインドマップになります。** 字下げしたリストをマップで表示し、その上で文字を打てます。<kbd>Tab</kbd>で子ノード、<kbd>Return</kbd>で兄弟ノードを追加すると、元のリストも変わります。

</td>
<td valign="top">

**Mermaidは書いた場所に描かれます。** フローチャート、シーケンス図、ガントチャート、棒グラフなどに対応します。フローチャートはボードに変換して、自由に配置できます。

</td>
</tr>
</table>

## そのほかの機能

| 機能 | できること |
|---|---|
| **整理** | 入れ子のフォルダ、サブタグもつけられる`#タグ`、`[[Wikiリンク]]`とバックリンク。バックリンクには、まだリンクになっていない言及も並びます。プロパティはYAMLフロントマターです。 |
| **検索** | クイックオープン（<kbd>⇧⌘P</kbd>）は、まずタイトルをあいまい検索し（ピンインにも対応）、続けて全ノートの本文を探します。英語と中国語のノートでは、言葉が違っても同じことについて書いたノートが見つかります。そのためのモデルはデバイス上で動きます。 |
| **表** | セルの1つひとつが独立したエディタで、書式、リスト、リンクを使えます。 |
| **数式** | LaTeXで書きます。文の中にも、独立した行にも置けて、化学式にも対応します。 |
| **取り込み** | Webページ、Word、Googleドキュメントから、書式を保ったままペーストできます。Macでは、どのアプリからでも使えるグローバルショートカットでの「さっとメモ」、「メモ」アプリやObsidianの保管庫の読み込みにも対応します。 |
| **バージョン履歴** | 以前のバージョンと単語単位で比べて、復元できます。履歴はそれぞれのデバイスに保存されます。 |
| **書き出し** | 1つのノートを、Markdown、プレーンテキスト、PDF、Webページに書き出せます。フォルダ、タグ、ライブラリ全体は、PDF以外の形式で書き出せます。 |
| **AIアプリ** | 内蔵の[MCP](https://modelcontextprotocol.io)サーバを通じて、ClaudeやCursorなどがノートを検索して読み、許可すれば編集もできます。サーバは自分のMacで動きます。Lifetimeが必要です。 |

それぞれの使い方は[ガイド](https://handy.md/ja/guide/getting-started)で説明しています。

### AIアプリ向けのスキル

AIアプリでhandy.mdを使うためのスキルが2つあります。[`handy`](skills/handy/SKILL.md)はアプリを見つけてMCPサーバにつなぎ、ノートを扱います。[`board`](https://github.com/handymd/board/blob/main/skills/board/SKILL.md)はボードを書いたり直したりします。Claude Codeでは次のように入力します。

```text
/plugin install handy --marketplace handymd/handy.md
/plugin install board --marketplace handymd/handy.md
```

スキルに対応したほかのアプリでは、スキルのフォルダを、そのアプリがスキルを置く場所にコピーしてください。

`handy`スキルはMCPサーバを使うため、Lifetimeが必要です。Mac版のLifetimeは、まだ販売していません。`board`スキルは無料で、handy.mdがなくても使えます。

## 提供状況

iPhone、iPad、Mac版を公開しています。

| プラットフォーム | 状況 |
|---|---|
| iPhone、iPad | [App Store](https://apps.apple.com/app/id6841505039)でダウンロードできます。中国本土とEUのApp Storeでは、まだ公開していません |
| Mac | [こちらからダウンロード](https://download.handy.md/Handy.dmg)できます。macOS 13以降が必要で、アップデートはアプリが自分で行います。いまのところ無料版で、Lifetimeは近日販売します。 |
| Web | [handy.md/new](https://handy.md/new?lang=ja)では、アカウントなしで、ブラウザでノートを1つ書けます。テスト中の[app.handy.md](https://app.handy.md/)では、ノートがブラウザに保存されます。パソコンのChromeかEdgeなら、フォルダにある`.md`ファイルも開けます。 |

WindowsとAndroidの予定は、今のところありません。

期限なく無料で書き続けられます。Lifetime（買い切り版）のお支払いは一度だけです。自分のiCloudやWebDAVサーバを使った同期、競合の自動統合、AIアプリ向けのMCPサーバ、PDFの書き出し、5つの追加テーマ、7日より前のバージョン履歴、そして購入から12か月以内に公開された新機能が加わります。[価格](https://handy.md/ja/pricing)をご覧ください。

## 質問と不具合の報告

不具合の報告や提案は、[issue](https://github.com/handymd/handy.md/issues/new/choose)に日本語でお寄せください。その前に[ガイド](https://handy.md/ja/guide)と[よくある質問](https://handy.md/ja/faq)もご覧ください。答えが見つかるかもしれません。

issueは公開されます。個人的なノート、復旧コード、パスワードは書かないでください。公開したくない内容や購入については、[support@handy.md](mailto:support@handy.md)までメールでお問い合わせください。

## このリポジトリについて

handy.mdの紹介と`handy`スキルを置き、不具合の報告や提案を受け付けるリポジトリです。アプリのソースコードはここにはありません。

`handy`スキル（[`skills/handy`](skills/handy)フォルダ）には[Apache License 2.0](skills/handy/LICENSE)が適用されます。ただし、handy.mdの名前とアイコンを使う権利は含まれません。

そのほかの文章、画像、「handy.md」の名前とアイコンは © 2026 handy.md、無断転載を禁じます。ボードの形式には、専用のリポジトリとライセンスがあります。
