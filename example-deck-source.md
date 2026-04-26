# Example deck source

範例 markdown deck source。給 Claude 看這個格式，它就能依此產生對應的 HTML deck。

實際使用時：每張 slide 一個 H2，附上 layout 提示與內文要點。Claude 會把它對應到 `template.html` 裡的 slide class（`.stat-row`, `.cards-grid`, `.pipeline-sketch` 等）。

---

## Slide 0 · 封面

- 主標：Editable Deck — 一頁一翻頁簡報模板
- 副標 / 報告人 / 日期：報告人 · 2026-04-26
- Layout：`slide-title`（h1 + title-meta）

## Slide 1 · 功能（stat-row 三欄）

- Tag：可編輯
- H2：邊看邊改，瀏覽器內直接編
- 三欄：
  - `E` — 按一下進入編輯模式，任何文字都能改
  - `⌘S` — 把改動下載成 HTML，含所有內容與互動
  - `∞` — 改動自動存到 localStorage，重新整理仍在
- Layout：`.stat-row` + 3 × `.stat-item`（`.stat-num` + `.stat-label`）

## Slide 2 · 視覺（cards-grid 四卡）

- Tag：視覺語彙
- H2：Dashed 手繪風 × 米白點點背景
- 四張卡片：
  - 米白底 + 點點格線：背景 #fefcf6 + radial-gradient 28px 點陣
  - 2px dashed 邊框：所有卡片預設虛線，hover 轉實線
  - 藍 #4A7CC9 + 黃 #FFD93D：主色用藍，重點用黃
  - Noto Sans TC + Inter：無襯線，繁中與英文兼容
- Layout：`.cards-grid` + 4 × `.card`（h4 + p）

## Slide 3 · 互動（pipeline-sketch）

- Tag：互動
- H2：Pipeline
- 五個方塊串連：
  1. 翻頁 — ←→ / 空白 / 邊緣點擊
  2. 編輯 — 按 E · 點任何文字
  3. 自動存 — localStorage
  4. 下載 — ⌘S · YYYY-MM-DD.html
  5. 全螢幕 — 按 F
- Layout：`.pipeline-sketch` + `.sk-box`（`.sk-label` + `.sk-sub`）+ `.arrow`

## Slide 4 · 開始

- 主標：開始你的簡報
- 副標：從這份模板拷一份 · 把 5 張 slide 換成自己的內容 · 別忘了改 DRAFT_KEY
- Layout：`slide-title`（h1 + title-meta）

---

## Sidebar 標籤

```js
const titles = ['封面', '功能', '視覺', '互動', '開始'];
```

## DRAFT_KEY

```js
const DRAFT_KEY = 'your-deck-name-draft-v1';  // 改成 deck 專屬 key
```
