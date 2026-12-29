<div align="center">

<img src="images/icon.svg" width="96" height="96" alt="">

# handy.md

**Think and write.**

A native Markdown notes app where each note is a plain `.md` file. Draw flowcharts and mind maps right in the note, and sync through your own iCloud or WebDAV server.

English · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[Website](https://handy.md) · [App Store](https://apps.apple.com/app/id6841505039) · [Download for Mac](https://download.handy.md/Handy.dmg) · [Try the editor](https://handy.md/new) · [What's new](https://handy.md/changelog)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/hero-dark.webp">
  <img src="images/en/hero-light.webp" width="880" alt="handy.md on a Mac: folders and tags on the left, the list of notes, and an open note with a picture.">
</picture>

</div>

## Why handy.md

**Notes are ordinary files.** Each note is one Markdown file in a folder, kept byte for byte as you wrote it. Any other editor can open it, today or in twenty years.

**There is no preview pane.** Markdown marks show only around the cursor. Move away and the text is formatted, so you write and read in the same place.

**It is native.** handy.md draws its own text, tables, boards and mind maps, in Go. There is no web view and no Electron, and scrolling a long note costs no more than what is on screen.

## Drawings are text too

Boards, mind maps and diagrams are fenced code blocks in the note. Edit a board or a mind map on screen and handy.md updates its text, so the file stays readable in any editor. The text of a board is an open format, with its specification at [handymd/board](https://github.com/handymd/board).

### Boards

Sticky notes, shapes, connectors, handwriting and mind maps on one canvas, between two paragraphs of a note.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/board-dark.webp">
  <img src="images/en/board-light.webp" width="640" alt="A board in a note: two sticky notes lead to three boxes, the boxes to an orange ellipse circled by hand, with a small mind map below.">
</picture>
</div>

<details>
<summary>The text behind this board</summary>

````markdown
```board
note n1 0,0 150x150 "Feedback:\ncan't find search" fill=yellow
note n2 0,180 150x150 "Make New Note\neasier to see" fill=green
round-rect a 230,20 150x56 "Search on top" stroke=blue size=18
round-rect b 230,120 150x56 "Tag strip" stroke=blue size=18
round-rect c 230,220 150x56 "Note list" stroke=blue size=18
ellipse d 445,108 160x80 "New home" fill=orange size=18
n1 -> a
n2 -> c
a -> d
b -> d
c -> d
ink s1 432,84 186x126 width=3 d=M6,60c-2,-30,38,-56,88,-55c52,1,92,22,91,53c-1,30,-42,54,-92,53c-48,-1,-86,-20,-88,-50c-1,-14,10,-28,26,-36
mindmap m 0,440 "- Next\n  - Mockups\n    - Light\n    - Dark\n  - Review\n  - Ship"
```
````

</details>

### Mind maps and charts

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/live-map-dark.webp">
  <img src="images/en/live-map-light.webp" alt="A mind map of Thanksgiving, with three branches: Who makes what, Don't bring up, and Take home.">
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/en/live-charts-dark.webp">
  <img src="images/en/live-charts-light.webp" alt="A chart of gym visits in each month of the year, as bars, with a line at January's goal.">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**A list is a mind map.** Show a nested list as a map and type on the map: <kbd>Tab</kbd> adds a child, <kbd>Return</kbd> a sibling, and the list follows.

</td>
<td valign="top">

**Mermaid is drawn in place.** Flowcharts, sequence diagrams, Gantt charts, bar charts and more. Turn a flowchart into a board to arrange it freely.

</td>
</tr>
</table>

## What else it does

| Feature | What it does |
|---|---|
| **Organize** | Nested folders, `#tags` with subtags, `[[wiki links]]` and backlinks, which also list mentions that aren't linked yet. Properties are YAML front matter. |
| **Search** | Quick Open (<kbd>⇧⌘P</kbd>) matches titles fuzzily, Pinyin included, then the text of every note. Search also finds notes about the same thing in other words, in English and Chinese, with a model that runs on the device. |
| **Tables** | Every cell is an editor of its own, with formatting, lists and links. |
| **Formulas** | LaTeX, within a line of text or on lines of its own, chemistry included. |
| **Capture** | Paste from the web, Word or Google Docs with formatting kept. On a Mac, take a quick note from any app with a global shortcut, and import Apple Notes or an Obsidian vault. |
| **Version history** | Compare a note with an earlier version, word by word, and restore it. History is kept on each device. |
| **Export** | One note as Markdown, plain text, PDF or a web page. A folder, a tag or the whole library in any of these but PDF. |
| **AI apps** | A built-in [MCP](https://modelcontextprotocol.io) server lets Claude, Cursor and others search and read your notes, and change them if you allow it. It runs on your Mac, and is part of Lifetime. |

The [user guide](https://handy.md/guide/getting-started) covers each of these.

### Skills for AI apps

Two skills help an AI app work with handy.md. [`handy`](skills/handy/SKILL.md) finds the app, connects to its MCP server and works with your notes. [`board`](https://github.com/handymd/board/blob/main/skills/board/SKILL.md) writes and changes boards. In Claude Code, type:

```text
/plugin install handy --marketplace handymd/handy.md
/plugin install board --marketplace handymd/handy.md
```

For another app that reads skills, copy the skill's folder to where the app keeps its own.

The `handy` skill needs the MCP server, so it needs Lifetime, which isn't on sale for the Mac download yet. The `board` skill is free, and works without handy.md.

## Availability

handy.md is out for iPhone, iPad and Mac.

| Platform | Status |
|---|---|
| iPhone, iPad | On the [App Store](https://apps.apple.com/app/id6841505039), but not yet in mainland China or the European Union |
| Mac | [Download it here](https://download.handy.md/Handy.dmg). It needs macOS 13 or later, and updates itself. This is the free version for now; Lifetime for it is coming soon. |
| Web | [handy.md/new](https://handy.md/new) edits one note in the browser, with no account. [app.handy.md](https://app.handy.md/), in testing, keeps your notes in the browser. In Chrome or Edge on a computer, it can also open a folder of `.md` files. |

There are no plans for Windows or Android right now.

Writing is free, with no time limit. Lifetime, a one-time purchase, adds sync through your own iCloud or WebDAV server, automatic merging of conflicts, the MCP server for AI apps, PDF export, five more themes, version history older than 7 days, and every feature released in the 12 months after you buy. See [Pricing](https://handy.md/pricing).

## Questions and problems

[Open an issue](https://github.com/handymd/handy.md/issues/new/choose) to report a problem or suggest something, in any of the five languages. Look through the [guide](https://handy.md/guide) and the [FAQ](https://handy.md/faq) first: the answer may be there.

Issues are public. Please don't post private notes, recovery codes or passwords. For anything private, or about a purchase, write to [support@handy.md](mailto:support@handy.md).

## About this repository

This repository holds handy.md's introduction and the `handy` skill, and takes reports and ideas. The app's source code isn't here.

The `handy` skill, the folder [`skills/handy`](skills/handy), is under the [Apache License 2.0](skills/handy/LICENSE), which doesn't grant rights to the handy.md name or icon.

The rest of the text, the pictures, the name "handy.md" and the icon are © 2026 handy.md, all rights reserved. The board format has a repository and a license of its own.
