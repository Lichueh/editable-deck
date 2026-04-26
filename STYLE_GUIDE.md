# editable-deck · Style Guide

Visual + interaction language used by `template.html`. 改 deck 之前先讀完，以免破壞既有美感。

設計語彙來源：esther-website-1 的 `A-infinite-canvas-v2.html`（米白底 + dashed 卡片 + 點點格線 + canvas 連接線）+ cna-medialab-presentation 的 `presentation_v2.html`（翻頁互動骨架）。

---

## 1. 色票

CSS variables 都定義在 `:root` 與 `[data-theme="dark"]`。除非使用者指定，**不要動色票**。

### Light（預設）

| Variable | Value | 用途 |
|---|---|---|
| `--primary` | `#4A7CC9` | 主藍（手繪風藍） |
| `--primary-dark` | `#2F5FA8` | 深藍強調 |
| `--accent` | `#4A7CC9` | 同 primary |
| `--yellow` | `#FFD93D` | 重點黃（chip 底色、強調） |
| `--yellow-light` | `rgba(255,217,61,0.18)` | 黃色 hover/標籤底 |
| `--yellow-border` | `rgba(255,217,61,0.5)` | 黃色 dashed 邊框 |
| `--bg` | `#fefcf6` | 米白主背景 |
| `--bg-secondary` | `#f5f0e6` | 次背景（程式碼、淡色卡片） |
| `--text` | `#1a1a1a` | 主文字 |
| `--text-secondary` | `#555` | 次文字 |
| `--text-muted` | `#999` | 灰字 |
| `--card-bg` | `#ffffff` | 卡片底 |
| `--card-border` | `rgba(74,124,201,0.35)` | 藍 dashed 邊 |
| `--blue-border` | `rgba(74,124,201,0.35)` | 同上 |
| `--grid-dot` | `rgba(74,124,201,0.13)` | 點點格線 |
| `--green` `--red` `--purple` `--orange` | 標準色 | 強調卡片（少用） |

### Dark

`[data-theme="dark"]` overrides — 主背景轉藍灰 `#15202B`，米白文字 `#F5F0E6`，dashed 邊框透明度提高。切換邏輯由 `toggleTheme()` 處理，狀態存 `localStorage.theme`。

---

## 2. 字體

**只用無襯線**。Google Fonts import：

```
Noto Sans TC (400 / 500 / 700 / 900) + Inter (400 / 500 / 600 / 700)
```

font stack：`"Noto Sans TC", "Inter", "Source Han Sans TC", "Microsoft JhengHei", "PingFang TC", sans-serif`

歷史來源：原本有 Caveat 手寫體（用於大數字、divider 標題、Thank You），2026-04-23 17:45 全部改成黑體 weight 900 + 字級下修 30-40%（理由：手寫體中文 fallback 太醜）。**不要復用 Caveat 或 cursive**。

---

## 3. 視覺基礎

### 3.1 背景：米白 + 點點格線

```css
html, body {
  background: var(--bg);
  background-image: radial-gradient(circle, var(--grid-dot) 1.2px, transparent 1.2px);
  background-size: 28px 28px;
}
```

### 3.2 邊框：dashed 為主

幾乎所有卡片/方框都用 `border: 2px dashed var(--card-border)`，hover 時轉 `solid` 並加陰影。**不要用 1px solid 細線**——會跟既有風格不協調。

### 3.3 圓角

卡片 `border-radius: 12px–16px`；徽章/chip `8px–10px`；按鈕 `999px`（pill）或 `4–6px`（小）。

### 3.4 陰影

```css
--card-shadow: 0 2px 12px rgba(74,124,201,0.07);
--card-shadow-hover: 0 6px 24px rgba(74,124,201,0.15);
```

---

## 4. 結構元素

### 4.1 Layout

```
┌─────────┬─────────────────────────────┐
│         │ #progress (top 3px bar)     │
│ #sidebar│ ┌─────────────────────────┐ │
│ 200px   │ │ #slides-container       │ │
│ collap- │ │   .slide.active         │ │
│ sible   │ │   …                     │ │
│ to 0    │ └─────────────────────────┘ │
└─────────┴─────────────────────────────┘
       (mobile: sidebar 130px)
```

### 4.2 Sidebar (`#sidebar`)

- 200px 寬，固定左側，垂直排版
- header（site title + sub）→ `nav#sidebar-list`（動態建立的 `.sb-item`）→ footer（page indicator + ◀▶ + theme toggle）
- 收合：`body.sidebar-collapsed` 把 sidebar `translateX(-200px)`，slides container `left:0`，按鈕箭頭翻轉
- 狀態存 `localStorage.sidebarCollapsed`
- 鍵盤快捷：`[`、`]`、`\` 都觸發 toggle

### 4.3 Slide (`.slide`)

- `position:absolute; inset:0;` 全螢幕；`opacity:0` 預設
- `.slide.active`：`opacity:1; transform: translateX(0)`
- 進場/退場 class：`enter-from-right`、`enter-from-left`、`exit-to-left`、`exit-to-right`，420ms transition
- 內距預設 `padding: 8vw`（slide-title）或 `8vw 8vw`，特殊 slide（rq-academic、has-browser）會 override

### 4.4 常用 slide modifier

| Class | 效果 |
|---|---|
| `slide-title` | 封面：超大 h1 + meta |
| `demo-break` | 米白點點背景 break slide（演示時間之類的轉場） |
| `rq-academic-slide` | 學術版研究問題列表 padding + align |
| `has-browser` / `hero-browser` | iframe browser-window 滿版 |

### 4.5 PART 標籤

絕對定位左上角：`<div class="part-label"><span class="part-num">PART 01</span><span class="part-sep">/</span><span class="part-name">研究背景</span></div>`

黃底 dashed 圓角 chip。位於該 part 第一張 slide 左上 `top:22 left:32`。

---

## 5. 元件庫

每張 slide 從 template.html 抄對應 class 即可。常用：

- **`.tag`** — 紅/紫/藍底白字小膠囊，h2 上方
- **`.title-meta`** — dashed 圓角 badge，封面副標
- **`.stat-row` / `.stat-item`** — 數字 + 標籤 + 來源（背景數據頁）
- **`.compare-grid` + `.compare-arrow`** — 左右對比 + 中間黃箭頭
- **`.pipeline-sketch` + `.sk-box` + `.arrow`** — 手繪風 pipeline（不規則 border-radius + ±1.2-1.8 度旋轉 + SVG 波浪箭頭）
- **`.sk-eval`** — pipeline 上方紅色「評估點」標註 + SVG 紅波浪底線
- **`.cards-grid` + `.card`** — 通用卡片網格
- **`.rq-academic-list` + `.rq-academic-item`** — 學術論文風 RQ 列表
- **`.fourstage-grid` + `.fs-card`** — 四階段 timeline
- **`.browser-window` (`.big`)** — macOS 風瀏覽器視窗包 iframe（紅黃綠 dots + URL bar + 「↗ 開啟新分頁」按鈕）
- **`.boot-terminal`** — 終端機開機動畫（demo-break slide 用）
- **`.ref-link`** — 黃底 pill 外連（▶ 前綴、↗ 後綴）
- **`#shortcut-hint`** — 底部置中的快捷鍵提示條（dashed 圓 pill）；內含 `.sh-key`（dashed 小膠囊）與 `.sh-sep`（灰點分隔）；預設 opacity 0.55、hover 變實線+不透明；`body.sidebar-collapsed` 切換 left；`body.edit-mode` 與 `:fullscreen` 都自動隱藏（避免和 edit-hint 打架、避免簡報模式時干擾畫面）

---

## 6. Edit Mode（核心功能 · 不可破壞）

### 6.1 觸發

- 鍵盤 `E`（不含修飾鍵）切換
- `body.edit-mode` class 為狀態旗標
- 顯示頂部黃底虛線 hint：「點擊任何文字即可編輯　·　再按 E 結束　·　改動會自動存到瀏覽器」
- 顯示右下角 `#edit-toolbar`：3 個按鈕（下載為 HTML / 還原原稿 / 結束編輯）

### 6.2 contentEditable 注入

`toggleEditMode()` 進入時，對 selectors 字串列出的所有 class 設 `contentEditable='true'`。新增 slide 用了未列入的 class 必須加進該 selectors 字串，否則無法被編輯。

selectors 字串目前涵蓋：
- 基礎標籤：`h1`, `h2`, `h3`, `p`, `li`, `small`, `strong`, `code`, `em`, `b`
- 通用元件：`.tag`, `.sub-label`, `.title-meta`, `.divider-num`
- 特定 slide：`.stat-num`, `.stat-label`, `.stat-source`, `.share-label`, `.share-fill`, `.card h4`, `.card p`, `.mcp-col h4`, `.mcp-item`, `.mcp-center-title`, `.mcp-center-sub`, `.pt-num`, `.pt-label`, `.converge-note`, `.demo-badge`, `.demo-query`, `.demo-metric`, `.demo-obs`, `.demo-takeaway`, `.tension-title`, `.tension-desc`, `.tension-core`, `.rq-label`, `.rq-question`, `.rq-sub`, `.rq-variant`, `.fs-num`, `.fs-title`, `.fs-desc`, `.funnel-num`, `.funnel-label`, `.llm-name`, `.llm-tag`, `.var-name`, `.var-detail`, `.cond-icon`, `.cond-name`, `.cond-desc`, `.pg-dot`, `.pg-title`, `.pg-desc`, `.pg-status`, `.sk-label`, `.sk-sub`, `.sk-eval`, `.end-quote`

### 6.3 視覺回饋

- `body.edit-mode .slide [contenteditable]:hover` → 黃色 dashed outline + 黃底
- `body.edit-mode .slide [contenteditable]:focus` → 藍色 solid outline + 黃底（focus ring）

### 6.4 草稿儲存

- `DRAFT_KEY` 常數（**每份 deck 必改**，例如 `'fashion-flipper-draft-v1'`）
- 自動存：editing 時 `input` event → 1.5s debounce → `saveDraft(false)` → `localStorage.setItem(DRAFT_KEY, slidesContainer.innerHTML)`
- 結束編輯時也存一次（顯示 toast「已儲存至瀏覽器」）
- 儲存前先 `cloneNode` 並移除 `contenteditable` / `spellcheck` 屬性，避免污染快照
- 啟動 `loadDraft()` 立即跑（在 `querySelectorAll('.slide')` 之前），有草稿就把 `slidesContainer.innerHTML` 蓋掉

### 6.5 下載 HTML

- `Cmd/Ctrl+S`（必須在 edit mode 才觸發）或工具列「下載為 HTML」按鈕
- 對 `document.documentElement` 整顆 cloneNode → 移除所有 `contenteditable`/`spellcheck` 屬性 → 移除 `#edit-toolbar`/`#edit-hint` → 拿掉 `body.edit-mode` class
- Blob → `URL.createObjectURL` → `<a download="presentation-YYYY-MM-DD.html">`
- toast「HTML 已下載」

### 6.6 還原原稿

`resetDraft()` → confirm 對話框 → `localStorage.removeItem(DRAFT_KEY)` → `location.reload()`

### 6.7 導航守衛

- keydown handler 開頭：`if (document.activeElement && document.activeElement.isContentEditable) return;` → 編輯文字時不被翻頁鍵綁架
- click handler：`if (editMode) return;` → 編輯中邊緣點擊不翻頁

---

## 7. 翻頁互動

### 7.1 鍵盤

| 鍵 | 動作 |
|---|---|
| ←/↑/PageUp | 上一頁 |
| →/↓/Space/PageDown | 下一頁 |
| Home / End | 首頁 / 末頁 |
| F | 全螢幕切換 |
| E | 編輯模式切換 |
| `[` `]` `\` | sidebar 收合切換 |
| Cmd/Ctrl+S | （edit mode）下載 HTML |

### 7.2 觸控與滑鼠

- 觸控滑動 >50px → navigate
- 點擊畫面邊緣 15%（左/右）→ 上/下一頁（除非命中 button/a/.card/.thumb，或處於 edit mode）

### 7.3 結尾彩帶

到最後一張時 `spawnConfetti()` 灑 40 片彩屑（4500ms 後自動清掉）。

---

## 8. 寫新 slide 的注意事項

1. **slides 索引連續整數**：`data-slide="0"`, `"1"`, `"2"`, ... 不可跳號
2. **首張加 `active`**：`<div class="slide slide-title active" data-slide="0">`
3. **`titles` 陣列同步**：JS 裡 `const titles = ['封面', '背景', ..., '結尾']` 長度等於 slides 數
4. **DRAFT_KEY 改成 deck 專屬 key**
5. **不要 emoji / dingbat**：保持純文字 + SVG 風格（除非使用者明確要求）
6. **新 class 加進 edit selectors**：否則該段文字編輯模式打不開
7. **Mobile 響應式**：寬度 ≤ 768px 時 sidebar 縮為 130px、slide padding 縮減；新 slide 視需要加 `@media (max-width: 768px)` 規則
8. **避免動 `<script>`**：navigation / edit / sidebar 邏輯都已驗證過，新增功能用獨立 IIFE 包起來，不要改既有函式
