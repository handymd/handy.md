<div align="center">

<img src="images/icon.svg" width="96" height="96" alt="">

# handy.md

**邊想邊寫**

原生的 Markdown 筆記 App，每篇筆記都是一個 `.md` 檔案；流程圖和心智圖直接畫在筆記裡，用你自己的 iCloud 或 WebDAV 同步。

[English](README.md) · [简体中文](README.zh-Hans.md) · 繁體中文 · [日本語](README.ja.md) · [한국어](README.ko.md)

[網站](https://handy.md/zh) · [試用編輯器](https://handy.md/new?lang=zh) · [更新紀錄](https://handy.md/zh/changelog)（網站為簡體中文）

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/hero-dark.webp">
  <img src="images/zh/hero-light.webp" width="880" alt="Mac 上的 handy.md：左邊是檔案夾和標籤，中間是筆記列表，右邊是一篇打開的、有圖片的筆記。介面為簡體中文。">
</picture>

</div>

## 為什麼用 handy.md

**筆記就是普通檔案。** 每篇筆記是檔案夾裡的一個 Markdown 檔案，你寫的內容一個位元組都不會被改動。現在也好，二十年後也好，別的編輯器都能打開。

**不用預覽視窗。** Markdown 符號只在游標所在的地方顯示，游標移開就變成排好的樣式，寫和讀在同一個地方。

**它是原生的。** 文字、表格、畫板和心智圖都由 handy.md 用 Go 自己畫出來，沒有 webview，也不是 Electron。捲動一篇很長的筆記時，只需要畫螢幕上看得見的部分。

## 圖也是文字

畫板、心智圖和圖表都是筆記裡的程式碼區塊。在螢幕上編輯畫板或心智圖，handy.md 會同步更新對應的文字，所以檔案在任何編輯器裡都能讀。畫板的文字格式正在整理成一份開放的規範，放在 [handymd/board](https://github.com/handymd/board)。

### 畫板

便條、形狀、連線、手寫筆跡和心智圖放在同一塊畫布上，就在筆記的兩段文字之間。

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/board-dark.webp">
  <img src="images/zh/board-light.webp" width="640" alt="筆記裡的一塊畫板：兩張便條連到方框，三個方框再連到一個手繪圈出的橙色橢圓，下方有一張小心智圖。">
</picture>
</div>

<details>
<summary>這塊畫板對應的文字（圖中是簡體中文）</summary>

````markdown
```board
note n1 0,0 150x150 "用户反馈：\n找不到搜索" fill=yellow
note n2 0,180 150x150 "新建按钮\n要更显眼" fill=green
round-rect a 230,20 150x56 "顶部搜索框" stroke=blue size=18
round-rect b 230,120 150x56 "标签横条" stroke=blue size=18
round-rect c 230,220 150x56 "笔记列表" stroke=blue size=18
ellipse d 460,110 130x76 "新首页" fill=orange size=18
n1 -> a
n2 -> c
a -> d
b -> d
c -> d
ink s1 432,84 186x126 width=3 d=M6,60c-2,-30,38,-56,88,-55c52,1,92,22,91,53c-1,30,-42,54,-92,53c-48,-1,-86,-20,-88,-50c-1,-14,10,-28,26,-36
mindmap m 0,440 "- 下一步\n  - 视觉稿\n    - 浅色\n    - 深色\n  - 评审\n  - 上线"
```
````

</details>

### 心智圖和圖表

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/live-map-dark.webp">
  <img src="images/zh/live-map-light.webp" alt="一張「過年回家」的心智圖，分成帶什麼、見誰、會被問三個分支。">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/live-charts-dark.webp">
  <img src="images/zh/live-charts-light.webp" alt="一張每月喝了幾杯奶茶的圖：長條是杯數，橙線是年初定的上限。">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**列表就是心智圖。** 有縮排的列表可以顯示成心智圖，直接在心智圖上打字：<kbd>Tab</kbd> 加入子節點，<kbd>Return</kbd> 加入同級節點，原來的列表也跟著改。

</td>
<td valign="top">

**Mermaid 寫在哪裡就畫在哪裡。** 支援流程圖、時序圖、甘特圖、長條圖等。流程圖可以轉成畫板，再自由擺放。

</td>
</tr>
</table>

## 還能做什麼

| 功能 | 說明 |
|---|---|
| **整理** | 多層檔案夾、可以有子標籤的 `#標籤`、`[[雙向連結]]` 和反向連結；提到了這篇筆記、但還沒加上連結的地方，反向連結裡也會列出。屬性用的是 YAML front matter。 |
| **搜尋** | 快速開啟（<kbd>⌘P</kbd>）先模糊匹配標題，支援拼音，再搜尋所有筆記的內文。搜尋還能找出意思相近、但用詞不同的筆記，用的模型就在裝置上執行。 |
| **表格** | 每個儲存格都是一個獨立的編輯器，可以有格式、列表和連結。 |
| **收集** | 從網頁、Word 或 Google 文件貼上時保留格式。可以儲存網頁，在任何 App 裡按全域快速鍵隨手記，也可以匯入備忘錄或 Obsidian 庫。 |
| **密碼** | 用兩對直線 `\|\|` 把密碼括起來，螢幕上只顯示六個圓點。開啟加密後，檔案裡存的是密文，用 Touch ID、Face ID 或登入密碼驗證後才能看到。 |
| **歷史版本** | 逐字對比一篇筆記和它以前的版本，也可以回復。歷史版本只存在各自的裝置上。 |
| **輸出** | 一篇筆記可以輸出成 Markdown、純文字、PDF、網頁或 EPUB；一個檔案夾、一個標籤或整個筆記庫，除了 PDF 以外的這些格式都能輸出。 |
| **AI App** | 內建 [MCP](https://modelcontextprotocol.io) 伺服器，Claude、Cursor 等 App 可以搜尋和閱讀你的筆記，你允許的話還能修改。它在你自己的電腦上執行。 |

這些功能在[使用指南](https://handy.md/zh/guide/getting-started)裡都有介紹。

### 給 AI App 的 skill

有兩個 skill 幫 AI App 使用 handy.md。[`handy`](skills/handy/SKILL.md) 找到 App，連接它的 MCP 伺服器，並處理你的筆記。[`board`](https://github.com/handymd/board/blob/main/skills/board/SKILL.md) 寫畫板、改畫板。在 Claude Code 裡輸入：

```text
/plugin install handy --marketplace handymd/handy.md
/plugin install board --marketplace handymd/handy.md
```

其他支援 skill 的 App，把 skill 的資料夾複製到該 App 存放 skill 的位置即可。

## 現在能用嗎

handy.md 目前是 0.6.0 版，還沒有正式推出。

| 平台 | 狀態 |
|---|---|
| iPhone、iPad、Mac | 最先上架 App Store，是同一個 App，只需購買一次 |
| Windows、Android | 正在開發，還沒有推出日期 |
| 網頁 | [handy.md/new](https://handy.md/new?lang=zh) 可以在瀏覽器裡寫一篇筆記，不需要帳號。能打開你自己筆記庫（在 iCloud 或 WebDAV 伺服器上）的網頁版正在測試。 |

可以一直免費書寫，沒有時間限制。永久版是一次買斷，增加這些功能：透過你自己的 iCloud 或 WebDAV 伺服器同步，自動合併衝突，供 AI App 使用的 MCP 伺服器，輸出 PDF、網頁和 EPUB，範本，另外五套主題，以及 7 天以前的歷史版本。

## 問題和建議

遇到問題或有建議，可以[新增 issue](https://github.com/handymd/handy.md/issues/new/choose)，用中文寫就行。提出之前可以先看看[使用指南](https://handy.md/zh/guide)和[常見問題](https://handy.md/zh/faq)（網站為簡體中文），也許已經有答案。

issue 是公開的，請不要貼私人筆記、復原碼或密碼。涉及隱私或購買的問題，請寫信到 [support@handy.md](mailto:support@handy.md)。

## 關於這個儲存庫

這裡放 handy.md 的介紹和 `handy` skill，也接收問題和建議。App 的原始碼不在這裡。

`handy` skill，也就是 [`skills/handy`](skills/handy) 資料夾，採用 [Apache License 2.0](skills/handy/LICENSE)，但不授予使用 handy.md 名稱和圖示的權利。

其餘文字、圖片、「handy.md」這個名稱和圖示 © 2026 handy.md，保留所有權利。畫板格式有自己的儲存庫和授權條款。
