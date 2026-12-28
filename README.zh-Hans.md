<div align="center">

<img src="images/icon.svg" width="96" height="96" alt="">

# handy.md

**边想边写**

原生的 Markdown 笔记应用，每篇笔记都是一个 `.md` 文件；流程图和思维导图直接画在笔记里，用你自己的 iCloud 或 WebDAV 同步。

[English](README.md) · 简体中文 · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[网站](https://handy.md/zh) · [App Store](https://apps.apple.com/app/id6841505039) · [下载 Mac 版](https://download.handy.md/Handy.dmg) · [体验编辑手感](https://handy.md/new?lang=zh) · [更新记录](https://handy.md/zh/changelog)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/hero-dark.webp">
  <img src="images/zh/hero-light.webp" width="880" alt="Mac 上的 handy.md：左边是文件夹和标签，中间是笔记列表，右边是一篇打开的、带图片的笔记。">
</picture>

</div>

## 为什么用 handy.md

**笔记就是普通文件。** 每篇笔记是文件夹里的一个 Markdown 文件，你写的内容一个字节都不会被改动。现在也好，二十年后也好，别的编辑器都能打开。

**不用预览窗口。** Markdown 符号只在光标所在的地方显示，光标移开就变成排好的样式，写和读在同一个地方。

**它是原生的。** 文字、表格、画板和导图都由 handy.md 用 Go 自己画出来，没有 webview，也不是 Electron。滚动一篇很长的笔记时，只需要画屏幕上看得见的部分。

## 图也是文字

画板、导图和图表都是笔记里的代码块。在屏幕上编辑画板或导图，handy.md 会同步更新对应的文字，所以文件在任何编辑器里都能读。画板的文字格式是开放的，规范在 [handymd/board](https://github.com/handymd/board)。

### 画板

便签、形状、连线、手写笔迹和导图放在同一块画布上，就在笔记的两段文字之间。

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/board-dark.webp">
  <img src="images/zh/board-light.webp" width="640" alt="笔记里的一块画板：两张便签连到方框，三个方框再连到一个手绘圈出的橙色椭圆，下方有一张小导图。">
</picture>
</div>

<details>
<summary>这块画板对应的文字</summary>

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

### 导图和图表

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/live-map-dark.webp">
  <img src="images/zh/live-map-light.webp" alt="一张「过年回家」的导图，分成带什么、见谁、会被问三个分支。">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/zh/live-charts-dark.webp">
  <img src="images/zh/live-charts-light.webp" alt="一张每月喝了几杯奶茶的图：柱子是杯数，橙线是年初定的上限。">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**列表就是导图。** 带缩进的列表可以显示成导图，直接在导图上打字：<kbd>Tab</kbd> 添加子节点，<kbd>Return</kbd> 添加同级节点，原来的列表也跟着改。

</td>
<td valign="top">

**Mermaid 写在哪里就画在哪里。** 支持流程图、时序图、甘特图、柱状图等。流程图可以转成画板，再自由摆放。

</td>
</tr>
</table>

## 还能做什么

| 功能 | 说明 |
|---|---|
| **整理** | 多层文件夹、可以带子标签的 `#标签`、`[[双链]]` 和反链；提到了这篇笔记、但还没加链接的地方，反链里也会列出。属性用的是 YAML front matter。 |
| **搜索** | 快速打开（<kbd>⇧⌘P</kbd>）先模糊匹配标题，支持拼音，再搜索所有笔记的正文。搜索还能找出意思相近、但用词不同的笔记，支持中文和英文，用的模型就在设备上运行。 |
| **表格** | 每个单元格都是一个独立的编辑器，可以有格式、列表和链接。 |
| **公式** | 用 LaTeX 写，可以放在一行文字里，也可以独立成行，支持化学式。 |
| **收集** | 从网页、Word 或 Google 文档粘贴时保留格式。在 Mac 上，可以在任何应用里按全局快捷键随手记，也可以导入备忘录或 Obsidian 库。 |
| **历史版本** | 逐字对比一篇笔记和它以前的版本，也可以恢复。历史版本只存在各自的设备上。 |
| **导出** | 一篇笔记可以导出成 Markdown、纯文本、PDF 或网页；一个文件夹、一个标签或整个笔记库，可以导出成除 PDF 以外的这些格式。 |
| **AI 应用** | 自带 [MCP](https://modelcontextprotocol.io) 服务器，Claude、Cursor 等应用可以搜索和阅读你的笔记，你允许的话还能修改。它在你自己的 Mac 上运行，需要 Lifetime。 |

这些功能在[使用指南](https://handy.md/zh/guide/getting-started)里都有介绍。

### 给 AI 应用的 skill

有两个 skill 帮 AI 应用使用 handy.md。[`handy`](skills/handy/SKILL.md) 找到应用，连接它的 MCP 服务器，并处理你的笔记。[`board`](https://github.com/handymd/board/blob/main/skills/board/SKILL.md) 写画板、改画板。在 Claude Code 里输入：

```text
/plugin install handy --marketplace handymd/handy.md
/plugin install board --marketplace handymd/handy.md
```

其他支持 skill 的应用，把 skill 的文件夹复制到该应用存放 skill 的位置即可。

`handy` skill 要用 MCP 服务器，所以需要 Lifetime，而 Mac 版的 Lifetime 还没有开放购买。`board` skill 是免费的，没有 handy.md 也能用。

## 现在能用吗

能。iPhone、iPad 和 Mac 版都已经发布。

| 平台 | 状态 |
|---|---|
| iPhone、iPad | 在 [App Store](https://apps.apple.com/app/id6841505039) 下载，中国大陆和欧盟的 App Store 暂时还没有 |
| Mac | [在这里下载](https://download.handy.md/Handy.dmg)，需要 macOS 13 或更高版本，以后会自己更新。目前是免费版，它的 Lifetime 即将开放购买。 |
| 网页 | [handy.md/new](https://handy.md/new?lang=zh) 可以在浏览器里写一篇笔记，不需要账号。[app.handy.md](https://app.handy.md/) 还在测试，笔记存在浏览器里；用电脑上的 Chrome 或 Edge，还可以打开一个文件夹里的 `.md` 文件。 |

暂时没有 Windows 和 Android 版的计划。

可以一直免费写，没有时间限制。Lifetime（永久版）是一次买断，增加这些功能：通过你自己的 iCloud 或 WebDAV 服务器同步，自动合并冲突，供 AI 应用使用的 MCP 服务器，导出 PDF，另外五套主题，7 天以前的历史版本，以及购买后 12 个月内推出的每一项新功能。详见[价格](https://handy.md/zh/pricing)。

## 问题和建议

遇到问题或有建议，可以[新建 issue](https://github.com/handymd/handy.md/issues/new/choose)，用中文写就行。提之前可以先看看[使用指南](https://handy.md/zh/guide)和[常见问题](https://handy.md/zh/faq)，也许已经有答案。

issue 是公开的，请不要贴私人笔记、恢复码或密码。涉及隐私或购买的问题，请写信到 [support@handy.md](mailto:support@handy.md)。

## 关于这个仓库

这里放 handy.md 的介绍和 `handy` skill，也接收问题和建议。应用的源代码不在这里。

`handy` skill，也就是 [`skills/handy`](skills/handy) 文件夹，采用 [Apache License 2.0](skills/handy/LICENSE)，但不授予使用 handy.md 名称和图标的权利。

其余文字、图片、「handy.md」这个名称和图标 © 2026 handy.md，保留所有权利。画板格式有自己的仓库和许可证。
