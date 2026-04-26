---
name: editable-deck
description: "Build a single-file HTML slide deck (一頁一翻頁簡報) with the dashed hand-drawn aesthetic and **in-browser edit mode** (按 E 直接編輯文字、Cmd/Ctrl+S 匯出、localStorage 草稿). Use when the user asks for a 簡報 / slides / deck / 投影片 in HTML, references this skill by name, or asks for something 'like the CNA MCP 簡報'. Output is one self-contained .html file — no build step, opens directly in any browser. Powered by template.html (visual + interaction skeleton) and STYLE_GUIDE.md (visual language)."
---

# editable-deck

Build a single-file, fully self-contained HTML slide deck with:

- 一頁一翻頁互動（鍵盤 / 觸控 / 邊緣點擊）
- 左側 collapsible sidebar 導覽
- 米白底 + dashed 虛線手繪風（見 `STYLE_GUIDE.md`）
- 深淺主題切換（localStorage 持久化）
- **可編輯模式（必須保留）**：按 `E` 進入後任何文字都可直接點擊編輯，自動存到 localStorage，按 `Cmd/Ctrl+S` 下載含改動的 HTML

## When to invoke

- 使用者明確說「做一份簡報 / 投影片 / 一頁一翻頁的 HTML deck」
- 使用者要做「跟 CNA MCP 簡報那種風格一樣的」、「dashed 風格」、「手繪風 deck」
- 使用者提供 markdown deck source 並要轉成 HTML 簡報
- 使用者要修改既有的 editable-deck 產出（從 localStorage 草稿、下載的 HTML 等）

## Files in this skill

| 檔案 | 用途 |
|---|---|
| `template.html` | 完整骨架（CSS + 全部 JS + 一份 CNA MCP 範例 slide）。**所有新 deck 都從這份拷貝開始**，再替換 slide 內容與 sidebar `titles` 陣列 |
| `STYLE_GUIDE.md` | 視覺語言（顏色、字體、dashed 卡片、connector 曲線、主題、edit-mode UI 規範） |
| `example-deck-source.md` | Markdown deck source 範例（CNA MCP 簡報的內容腳本） |

## Procedure（每次叫用都照這個流程）

### Step 1 — 拿到內容腳本

問使用者要哪一種輸入：

1. **Markdown deck source**（推薦）— 一份 .md 列出每張 slide 的標題、要點、視覺提示。格式參考 `example-deck-source.md`。
2. **直接口述** — 使用者用對話列出每張 slide 的內容。
3. **既有 HTML / PDF / 草稿** — 使用者貼進來，我們抽內容。

如果使用者沒給內容直接說「幫我做一份 deck」，**問清楚主題、目標聽眾、預估張數、報告人 + 日期**才動工。

### Step 2 — 拷貝 template.html 為起點

```bash
cp ~/.claude/skills/editable-deck/template.html <user-project>/<deck-name>.html
```

不要從零寫。template.html 是經過大量視覺迭代的成熟骨架，**整段 `<style>`、`<script>`、sidebar 結構、edit toolbar、edit hint、navigation handlers 全部要保留**。新 deck 只該動：

- `<head>` 裡的 `<title>`
- `<aside id="sidebar">` 裡的 `#sidebar-title` 與 `#sidebar-sub`
- `<div id="slides-container">` 裡的所有 `<div class="slide" data-slide="N">` — 替換成新內容
- `<script>` 裡的 `titles` 陣列（line ~4241，sidebar 文字標籤陣列，順序與張數對應 slides）
- `<script>` 裡的 `DRAFT_KEY` 常數（line ~4108）— **每份 deck 都換成獨一無二的 key**，例如 `'fashion-flipper-slides-draft-v1'`，避免不同 deck 共用 localStorage 互相覆寫草稿

### Step 3 — 替換 slide 內容

每張 slide 用 `<div class="slide" data-slide="N">…</div>`，N 從 0 開始連續整數。`data-slide="0"` 那張要加 `slide-title active` class（封面 + 預設啟用）。可用的 slide 模式（直接抄 template.html 對應段落）：

- 封面（slide-title）：`<h1>` + `.title-meta`
- 標題 + 段落 + 條列：`.tag` + `<h2>` + `<p>` + `<ul>`
- 三欄/四欄統計卡：`.stat-row` + `.stat-item`（數字 + 標籤 + 來源）
- 對比圖（左右 + 中間箭頭）：`.compare-grid` + `.compare-arrow`
- 手繪 Pipeline：`.pipeline-sketch` + `.sk-box` + `.arrow`（含 SVG 波浪線）
- Card grid：`.cards-grid` + `.card`
- RQ 學術表：`.rq-academic-list` + `.rq-academic-item`
- 4-stage timeline：`.fourstage-grid` + `.fs-card`
- iframe 嵌入瀏覽器：`.browser-window.big`
- PART 標籤：`.part-label`（黃底藍虛線，左上角絕對定位）

可疊用 modifier class：`demo-break`（米白 + 點點格線 break slide）、`rq-academic-slide`（學術表內距）、`has-browser hero-browser`（iframe 滿版）。

不需要刻意省 slide 數量；template.html 的 CSS 已經覆蓋常見排版需求，**寧可多複用既有 class，不要新發明**。

### Step 4 — 同步 sidebar

JS 裡的 `titles` 陣列必須跟 slides 數量對齊（每個元素是 sidebar 顯示的短標籤，例如 `'封面'`, `'背景'`, `'結論'`）。

### Step 5 — 驗證 edit mode 沒被破壞 ⚠️ 必檢

這是這個 skill 的核心功能。產出後務必確認：

1. `#edit-toolbar` 與 `#edit-hint` div 還在（line ~4097-4104）
2. 整段 `===== EDIT MODE =====` JS（toggleEditMode / saveDraft / autoSave / resetDraft / downloadHTML）原封不動（line ~4278-4399）
3. `DRAFT_KEY` 常數已改成 deck 專用的 key
4. keydown handler 裡 `E` 鍵的分支還在（line ~4189）
5. Cmd/Ctrl+S 的 keydown handler 還在（line ~4390-4394）
6. `toggleEditMode()` 裡的 `selectors` 字串若加了新的 class（例如新 slide 用了沒列入的 class 名稱），要把該 class 加進 selector list，否則該元素不會被 contentEditable

### Step 6 — 開瀏覽器自測

跟使用者確認：
- 翻頁：方向鍵 / 空白 / PageDown / PageUp / 邊緣點擊
- `E` 進編輯模式 → 點任何文字直接改 → `Cmd/Ctrl+S` 下載
- `[` 收合 sidebar
- `F` 全螢幕；`Home` / `End` 跳首末
- 重新整理後草稿仍在（自動 `loadDraft()`）

## 關鍵原則

1. **永遠從 template.html 拷貝起頭**。不要重建 CSS / 互動 / edit-mode JS。
2. **每份 deck 用獨立 DRAFT_KEY**，避免 localStorage 互撞。
3. **edit-mode 是核心**——任何修改都不能讓 `E` 鍵或 Cmd/Ctrl+S 失效。
4. **單檔自包含**——所有 CSS/JS inline，外部資源只允許 Google Fonts 與使用者明確要求的圖片/iframe。
5. **不引入框架**——不要 React、Vue、Tailwind CDN。手寫 HTML/CSS/JS。
6. **emoji 預設不用**——template.html 已經把所有 emoji/dingbat 拿掉，新 slide 也維持純文字+SVG 風格（除非使用者明確要求）。

## 失敗模式（避免）

- 從零開始寫 CSS → 失去手繪風視覺一致性
- 動到 `<script>` 區的 navigation / edit / sidebar 邏輯 → 互動破掉
- 忘記改 `DRAFT_KEY` → 新 deck 跟舊 deck 草稿互覆蓋
- 新 slide 用了不在 `selectors` 字串裡的 class → 那段文字進不了 edit mode
- Slide 索引不連續（data-slide 跳號）或 `titles` 陣列長度不符 → sidebar 對不上
