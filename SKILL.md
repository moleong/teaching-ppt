---
name: teaching-ppt
description: >
  為中學物理／STEM 製作單檔 HTML 教材，負責簡報或閱讀式頁面結構、公式、互動、
  響應式、主題與列印；物理插圖交由 physics-svg-figures 生成及驗收。
  用於製作教學 PPT、課堂簡報、講解網頁、教學網頁、課堂練習、練習題解答、
  講義、把內容做成簡報／閱讀式網頁／投影用網頁。輸出為內聯 CSS/JS 的單一 HTML。
---

# Teaching PPT Skill

## 用途

為中學物理（或 STEM）課堂製作教學用 HTML 素材。支援兩種形式：

| 形式 | 用途場景 | 特點 |
|------|----------|------|
| **簡報式**（PPT 風格） | 課堂投影、師生互動 | 深色背景、逐頁翻頁、click-to-reveal 揭曉答案 |
| **閱讀式**（網頁風格） | 課後自學、參考答案、講義 | 淺色背景、卷動閱讀、題目答案直接展示 |

輸出均為單一 HTML 檔，內聯所有 CSS/JS，可直接雙擊在瀏覽器打開，不需伺服器。

## 起步方式

### 第一步：詢問形式

使用本 skill 時，**先問用戶想製作哪種形式**：

| 選項 | 名稱 | 適合場景 | 對應模板 |
|------|------|----------|----------|
| 1 | **簡報式** | 課堂投影、師生互動、逐步揭曉答案 | `assets/template.html` |
| 2 | **閱讀式** | 課後自學、參考答案、講義形式 | `assets/template-reader.html` |
| 2b | **閱讀式（進階）** | 長講義、需要章節導航或部分題目答案可揭曉 | `assets/template-reader-advanced.html` |
| 2c | **閱讀式（解答範本）** | 計算題詳解講義、測試／練習題參考答案（五段式＋導航欄＋點擊揭曉） | `assets/template-solution.html` |

- 若內容含複雜公式（分數、希臘符號巢狀等），簡報式可選 `template-latex.html`
- 閱讀式暫無離線 LaTeX 版本（MathJax CDN 已足夠），日後有離線需求再追加

### 第二步：複製模板並填寫內容

1. 複製對應模板到用戶指定的目標路徑（通常是 `teaching/` 下）
2. 改檔名為 `{主題}-{用途}.html`
3. 根據用戶提供的教學內容，修改模板中的預留區塊
4. 保留模板中的 CSS/JS 部分不動

如果沒有 `assets/` 下的模板可用，也可以從現有範例提取骨架複製。

## Slide 類型與設計模式

### 1. 封面（.slide.cover）
```html
<section class="slide cover active">
  <h1>大標題</h1>
  <div class="subtitle">副標題 · 用途</div>
  <div class="meta">學科 · 單元</div>
</section>
```

### 2. 目錄（.toc）
```html
<ul class="toc">
  <li><span class="num">1.</span>概念名<span class="desc">— 簡述</span></li>
</ul>
```

### 3. 概念講解（.content + .card-grid / table / .callout）
- **兩欄對比**：用 `.card-grid` + `.card.r1` / `.card.r2`，左邊紅右邊綠
- **表格**：標準 `table`，th 用紅底，重點行用 `.label` 標亮
- **提示區塊**：`.callout` 黃邊框；`.callout.danger` 紅邊框；`.callout.ok` 綠邊框

### 4. 填空題（data-reveal + .blank）
```html
<section class="slide" data-reveal="true">
  <div class="callout">
    溫度是 <span class="blank" data-fill="分子平均動能">分子平均動能</span> 的標誌
  </div>
  <div class="reveal-hint" data-hint>按 空格鍵 / 點擊 顯示填空答案</div>
</section>
```
- 答案用 `.blank` 包，內文是答案本身（預設 `color: transparent`）
- **單個點擊顯示**：每個 `.blank` 綁定 click 事件，`e.stopPropagation(); this.classList.toggle('show')`，點擊單個填空只顯示該填空答案，不觸發整頁 reveal
- CSS 需定義 `.blank.show`（與 `.revealed .blank` 共用相同樣式），並給 `.blank` 加 `cursor: pointer`
- Space/點擊 slide 空白處 仍會整頁 reveal（顯示全部填空），方便課堂統一揭曉
- 不需 `.answer-box.hidden` — 填空答案直接內嵌在 `.blank` 元素中

### 5. 題目 + 解析（.question + .callout.ok.hidden）
```html
<section class="slide" data-reveal="true">
  <div class="slide-header">
    <span class="slide-tag">題 1</span>
    <span class="slide-title">標題</span>
  </div>
  <div class="question">
    <p><span class="sub-q">（1）</span> 第一小問...</p>
    <p><span class="sub-q">（2）</span> 第二小問...</p>
  </div>
  <div class="reveal-hint" data-hint>按 空格鍵 / 點擊 顯示解析</div>
  <div class="callout ok hidden" data-answer>
    <span class="callout-title">解析：</span><br>
    <div class="answer-step"><span class="step-num">（1）</span> 第一小問解析...</div>
    <div class="answer-step"><span class="step-num">（2）</span> 第二小問解析...</div>
  </div>
</section>
```
- `.question`：題目文字區，子問題用 `.sub-q` 包編號（青色高亮）
- `.callout.ok.hidden`：解析區預設隱藏，揭曉後顯示；`.callout-title` 為標題，`.answer-step` + `.step-num` 分步呈現
- 長解析會自動捲動；iPad 上揭曉後題目會自動縮小，騰出空間給答案

### 6. 插圖與 UI 圖示

- 力學圖、電路圖、定量函數圖及掃描原圖重繪：載入 `physics-svg-figures`，本 skill 不自行推導圖內幾何或符號規則。
- 全螢幕按鈕等 UI 圖示及純裝飾圖形：可用本模板的內聯 SVG，不需載入繪圖 skill。
- 插圖整合、主題變數與顯示尺寸見「教材插圖整合」。

### 7. 公式展示
- 大公式：`.big-formula`（獨立展示，預設 `calc(3.2vw * var(--fs-scale))`）
- 行內公式框：`.formula`（嵌入內容中，預設 `calc(2.0vw * var(--fs-scale))`）
- **字號原則**：公式不宜過大，佔據畫面 1/4–1/3 為宜，留足空間給說明文字

### 8. 逐步顯示（data-step-reveal）
```html
<section class="slide" data-step-reveal="true">
  <div class="slide-header">
    <span class="slide-tag">標籤</span>
    <span class="slide-title">頁標題</span>
  </div>
  <div class="reveal-step">
    <!-- 第一個區塊：問題描述或第一個概念 -->
  </div>
  <div class="reveal-step">
    <!-- 第二個區塊：例子或深入說明 -->
  </div>
  <div class="reveal-step">
    <!-- 第三個區塊：總結或結論 -->
  </div>
  <div class="reveal-hint" data-hint>按 空格鍵 / 點擊 逐步揭曉</div>
</section>
```
- 每個 `.reveal-step` 是一個區塊，預設 `opacity: 0`
- 按 Space 逐一顯示（`.visible` 添加後 `opacity: 1`）
- 全部顯示後再按 Space 才進入下一頁
- 離開該頁時自動重置，下次回來需重新揭曉
- **與 `data-reveal` 的區別**：`data-step-reveal` 是逐步顯示區塊；`data-reveal` 是整頁一次性揭曉

### 9. 總結（.summary-list）
```html
<ul class="summary-list">
  <li><span class="em">關鍵詞</span> 說明</li>
</ul>
```

## 閱讀式網頁（Reader Style）

### 用途

- 課後自學、學生回家複習
- 練習題參考答案直接對照
- 講義形式，可印製或發給學生

### 模板

複製 `assets/template-reader.html` 起步。

若講義較長、需要**章節導航列**或**部分題目答案可點擊揭曉**，改用 `assets/template-reader-advanced.html`：

- 開啟固定頂部導航（fixed）：在 `<body>` 加上 `data-nav="true"`，並把各區塊加上 `id`。
- 導航區塊位置：`<nav>` 與 `.nav-panel` 必須放在 `<body>` 之後、`.container` 之前（fixed 定位，勿放在文檔流中間，否則會遮擋內容）。
- 開啟單題 reveal：在 `.question` 加上 `data-reveal="true"`。
- 教學內容區塊用 `.section`，題目區塊用 `.question`，樣式會自動區分。
- 詳解建議三段式：`.step`（第一性原理推導）→ `.callout.danger`（對抗式審查：列常見迷思並反駁）→ `.answer-box`（✅ 最終答案）；題型標籤用 `<span class="badge">`（如「多選」「補償法」），放在題目 `h2` 末尾。
- 導航列右側 `.nav-tools` 含字級縮放鈕（A−／100%／A+）：全站以 `--fs-scale` 縮放，localStorage 持久化（key `teaching-fs-scale`）；元件字級須用 `em`（不要用 rem/px）才能隨動。
- `<body>` 後的 `<noscript>` 降級區塊（無 JS 時答案直接顯示、游標還原）必須保留。
- 目錄連結會隨捲動自動高亮當前章節（`.is-active`，由 JS 的 `updateCurrentChapter` 同步）。
- 寬屏適配（2026-10 起內建）：字級 `clamp(16px, 1.6vw + 4px, 60px)`——≤750px 維持 16px 不變、iPad 橫向（1180px）≈23px、FHD ≈35px、4K 封頂 60px；欄寬 `58em`，每行恆約 58 字。導航列高 2.6em、按鈕 1.8em、錨點讓位 3.5em，皆隨字級等比放大（寬屏字放大時導航不破版）。與 A−/A+ 的 `--fs-scale` 相乘、互不衝突。
- 全屏按鈕：`fsToggle`（導航列 A+ 與 ↑ 之間，內聯 SVG 展開/縮回圖示），點擊或快捷鍵 `F` 切換 Fullscreen API；**嵌入環境被拒時**（如 Apps Script 的 sandbox iframe 無 `allowfullscreen`）顯示降級 toast，引導 iPad「分享 → 加入主畫面」替代做法。直接開 HTML 檔則可正常全屏。
- 教材插圖的顯示寬度由宿主 CSS 設定；上限寬度用 **em**（如 `.diagram { max-width:25em; }`），不要把 `width`／`max-width` 內聯進繪圖 skill 回交的 SVG。
- 顯示公式間距（2026-11 起內建）：`.formula { padding: 2px 0; margin: 4px 0; }` ＋ `mjx-container[display="true"] { margin: 0.35em 0 !important; }`——後者覆寫 MathJax v3 預設 1em 邊距（預設未覆寫時公式上下各 ~36px、極浪費版面；壓縮後每側 ~12px）。兩條規則須同時存在，缺一不可。

### 結構模式

#### 1. 頁面標題
```html
<h1>物理練習題解答</h1>
```

#### 2. 題目區塊（.question）
```html
<div class="question">
  <h2>1. 題目標題</h2>
  <p>題目描述...</p>
  <div class="answer">
    <div class="step">解析步驟...</div>
    <p><strong>答案：</strong>最終答案</p>
  </div>
</div>
```
- `.question`：題目卡片，白色背景 + 圓角 + 陰影
- `h2`：題號 + 標題（藍色 `#2980b9`）
- `.answer`：答案區，淺藍背景 `#e8f4fc` + 左邊框 `#3498db`
- `.step`：分步解析，可有多個

#### 3. 子問題
```html
<p><span class="sub-q">（1）</span> 第一小問...</p>
```
- `.sub-q`：子問題編號，藍色高亮

#### 4. 提示 / 注意 / 小結區塊
```html
<div class="callout">
  <strong>提示：</strong>補充說明文字
</div>
<div class="callout danger">
  <strong>注意：</strong>常見錯誤提醒
</div>
<div class="callout ok">
  <strong>小結：</strong>關鍵結論
</div>
```

#### 5. 公式
使用 MathJax CDN（已內建在模板中）：
- **行內公式**：`\( \frac{1}{2}mv^2 \)`
- **獨立公式**：`\[ \frac{1}{2}mv_0^2 = mgh \]` 或 `$$...$$`

#### 6. 插圖

物理／STEM 插圖一律由 `physics-svg-figures` 驗收；此處只設定頁面尺寸、主題和外距。預設上限寬度可用 `max-width:{viewBox寬÷16}em`，例如 viewBox 寬 420 → `26.25em`；這是頁面排版預設，不是圖的物理規則。

### 解答格式規範（五段式，2026-12 定稿）

計算題詳解（講義、參考答案）一律採用本節格式，模板 `assets/template-solution.html`，參考實例 `teaching/子彈穿木塊-講義.html`、`teaching/機械振動和機械波單元測試-講義.html`、`public/Teaching_Resources/F6/第3章-牛頓運動定律-單元測試-詳解.html`（五段式＋導航＋揭曉＋步驟掛軌最全實例）。格式源自手寫考試解答的給分點結構：每個給分點（原理、原始方程、結果）在頁面上是視覺可分的獨立元素。

**多題試卷的預設範式**（2026-12-03 起）：固定導航列＋章節目錄（`body[data-nav="true"]`，scroll-spy 高亮）與每題點擊揭曉（`.question[data-reveal="true"]`＋`.reveal-hint`）為**多題測試／練習詳解的默認**——導航價值 ∝ 文件長度，揭曉對應「先自己做、再對答案」的使用方式；單題講義或概念講義可移除 nav、不用 reveal 直接展示。無 JS 時 `<noscript>` 降級為答案直接顯示；列印時答案全顯、hint 與導航隱藏。

#### 整體框架：「解：…答：」

- `.solution-label`「解：」標頭劃出解答區起點；`.final-answer`「答：」一行總結全部小問結果（細上邊線分隔＋粗體，不縮排）。
- 兩者屬於全題，不屬於任何小問。

#### 每小問五段式（強制順序）

1. **原理陳述**（`.principle`）：一句話指明階段與適用定律（「子彈與木塊碰撞階段，水平方向動量守恆。」），**寫在任何公式之前**——對應「先選模型再計算」，是第一給分點，屬強制結構而非可選樣式。粗體主題句，不墊底色。
2. **原始方程**：定律的符號原始形式（`mv_0 = mv + MV`），不代數字。
3. **符號求解**：`\Rightarrow` 解出目標量符號式（`V = \frac{m(v_0-v)}{M}`）。
4. **數值代入**：數值連單位進入等號鏈，**每一項都帶單位**（`\frac{1}{2} \times 0.010 \times 500^2\;\mathrm{J}`），中間結果亦逐項帶單位（`1250\;\mathrm{J} - 50.0\;\mathrm{J} - 8.00\;\mathrm{J}`）——單位是逐步量綱自檢，不是答案的裝飾。採「每項末尾掛單位」的手寫慣例，不寫 `0.010\;\mathrm{kg} \times (500\;\mathrm{m/s})^2` 全因子式（過寬、收益相同）。
5. **結果收束**（`.result`）：`\therefore` 或等號鏈終點，含單位；∴/⇒ 符號本身即訊號，不墊底色。

#### 排版規則

- **公式靠左**：`mjx-container[display="true"] { text-align: left !important; }`——解答是連續文本，與原理句共用一條左側閱讀軸線；置中會令每條公式左端點參差。**必須 `!important`**：MathJax v3 運行時注入的置中樣式順序在頁面 `<style>` 之後，同優先級會勝出（`margin` 壓縮規則同理）。
- **多行計算鏈以等號對齊**：用 `\begin{aligned} ... &= ... \end{aligned}`，「=」形成垂直軌表達「同一量的逐次改寫」；單行 ⇒ 鏈保持一行。
- **懸掛縮排**：`.step { padding-left: 2.75em }` ＋ `.principle { text-indent: -2.75em }`——題號（1）（2）（3）在容器左緣形成導軌，原理句文字與所有公式對齊題號右緣；原理句折行時第二行同樣對齊題號右方。單位用 em 隨字級縮放。**標籤用固定寬盒**（2026-12-03 起）：`.answer .sub-q { display: inline-block; width: 2.75em; margin-right: 0 }`——自然字寬（（1）≈2.5em、解：=2em）會令原理句首字、公式、run-in 首字各自起點不同；固定寬盒令標籤右緣**恒等於** 2.75em 內容軸線，全部內容精確同軸，「不要超過小題號」由結構保證。**注意**：inline-block 標籤盒是 block container，會繼承掛軌的負 text-indent 把盒內文字推出盒外（run-in 解：曾被推出容器左緣）——標籤盒必須加 `text-indent: 0`。
- **無小題號時內容同軸**：`.answer > *:not(.solution-label):not(.step):not(.final-answer) { margin-left: 2.75em; }`——沒有（1）題號時「解：」本身即標籤掛左軌，其後所有內容（原理句、敘述、公式、結果行）同樣對齊 2.75em 內容軸線；「答：」內容與標籤同行，不縮排。全文件只允許一條內容軸線。**注意**：此規則與 `mjx-container[display] { margin: 0.35em 0 !important }` 衝突（shorthand 的 `!important` 會連 margin-left 一起蓋掉，獨立公式縮排失效）——mjx 邊距必須分寫 `margin-top` / `margin-bottom`。
- **run-in 解：**（2026-12-03 起）：無小題號時「解：」不獨佔一行，用 `<p class="principle lead"><span class="solution-label">解：</span>首句原理…</p>` 接入首句（`.principle.lead { text-indent: -2.75em }`，與題號同一掛軌機制）——每題省一行，且合教科書慣例；有小題號時「解：」維持獨立行（後接 .step 結構）。`.solution-label` 同用 2.75em 固定寬盒，首字與公式同軸（「不要超過解：」）。
- **步驟標籤掛軌**（2026-12-03 起）：題目不分小問但解答分步驟時，参照小問排版，**步驟標籤一律用（1）（2）…編號**（不用「第一步」——7em 長標籤無法與小題號共用軸線）：`<p class="step-head"><span class="sub-q">（1）</span><strong>隔離繩：</strong>首句…</p>`（`text-indent: -2.75em` 掛軌），標籤在左軌、內容對齊 2.75em；**只粗體描述語**（步驟首句是內容本身，不像原理句是短主題句，整句加粗會過重）。「易錯提醒」「A 錯／B 對」等並列辨析不是步驟序列，不適用。
- **不附速查表類附錄**（2026-12-03 起）：詳解講義不加「常用規律速查」類總表——其內容與各節判據卡、各題原理句重複（同一資訊第三次複述），稀釋注意力；刪除時須連動移除導航目錄對應連結。
- **窄屏取消縮排**（2026-12-03 起）：≤640px 時 2.75em ≈ 44px 佔可用寬度約 14%，軸線讓位給內容——media query 將 `.step` padding、`.principle` text-indent、無題號 margin-left 全部歸零；桌面保留完整懸掛縮排。
- **長鏈窄屏**：`mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; }`，容器內捲動、不撐破版面。
- **解答區單色塊**：只有 `.answer` 淺藍底一個色塊；內部層級靠字重（粗體原理句）與符號（⇒/∴）表達，**禁止逐行墊底色**（斑馬紋會分散注意力）。
- **callout 是注意力錨點**：解答區安靜後，語義色只留給解答區之外的 `.callout.ok`（小結）與 `.callout.danger`（注意）；**每題各 ≤2 行、總共 ≤2 個**，內容不得與原理句重複。
- **避免工具類撞名**：勿定義 `.ok`／`.em`／`.blue` 等與 callout variant 同名的 utility class（曾令 `class="callout ok"` 整段文字變綠）。

### 設計規範

| 項目 | 值 | 用途 |
|------|-----|------|
| 背景 | `#f8f9fa`（淺灰白） | 長時間閱讀不累眼 |
| 字色 | `#333`（深灰） | 印刷友好 |
| 題目卡片 | 白色 + 圓角 8px + 陰影 | 視覺分層 |
| 答案區 | `#e8f4fc` + 左邊框 `#3498db` | 與題目區分明顯 |
| 標題色 | `#2c3e50` / `#2980b9` | 層級分明 |
| 容器寬度 | `max-width: 58em` 居中（每行恆約 58 字） | 桌面最佳閱讀行寬；字級隨屏寬放大時欄寬等比跟隨 |
| 字體 | `Microsoft JhengHei` 優先 | 中文最佳顯示 |

### 與簡報式的對照

| 特性 | 簡報式 | 閱讀式 |
|------|--------|--------|
| 背景 | 深色 `#1a1a2e` | 淺色 `#f8f9fa` |
| 導航 | 鍵盤翻頁、觸控滑動 | 卷動瀏覽 |
| 答案展示 | click-to-reveal 揭曉 | 直接展示 |
| 字體單位 | `vw`（視口寬度） | `em/px`（固定比例） |
| 公式引擎 | KaTeX（離線）或 Unicode | MathJax CDN |
| 適合場景 | 課堂投影 | 課後自學、講義 |
| 列印 | 強制分頁、白底 | 白底、去除陰影 |

## LaTeX 模式（opt-in）

### 何時用
含複雜公式時——分數、希臘符號、上下標巢狀、求和 / 積分。
**純文字、簡單代數題用原 `template.html` 即可**，別讓所有教材都吃 ~470 KB KaTeX 資產。

### 起步
複製 `assets/template-latex.html` 到目標路徑，改檔名後即可寫 LaTeX 公式。
這份模板已內聯 KaTeX 0.16.10（CSS + JS + 7 個 WOFF2 字體 base64）+ 自動渲染啟動程式碼，**完全離線可播**，原檔案約 470 KB。

### 怎麼寫公式
- **區塊公式**（獨立一行）：`<div class="formula">$$\frac{p_1V_1}{T_1} = \frac{p_2V_2}{T_2}$$</div>`
- **行內公式**：`溫度 $T_1 = 273\;\mathrm{K}$ 時，氣體...`
- **公式回顧頁的 `.law`**：用 `$...$` + `\dfrac` 強制大尺寸：`<div class="law">$\dfrac{p_1}{T_1} = \dfrac{p_2}{T_2}$</div>`

KaTeX 會在頁面載入時掃描整份 `body`，看到 `$$...$$` / `$...$` 自動渲染，無需手動標 class。

### 已知避坑（完整對照與雷區見 `assets/latex-cookbook.md`）
- **`\text{}` 內禁用 Unicode `·`**（KaTeX 會誤映射為 `\cdotp` 命令並渲染失敗）
  → 用 `\mathrm{atm \cdot L/(mol \cdot K)}` 代替 `\text{atm·L/(mol·K)}`
- 中文下標：`T_{\text{右}}`（`\text{}` 內可放中文）
- `%` 要逃逸：`20\%`（LaTeX 中 `%` 是註解符號）
- 多字符上下標必須加 `{}`：`10^{-2}`、`x_{12}`（單字符可省）

### 升級已存在的 Unicode HTML
若想把已寫好的（用 Unicode 字元）教材回頭升級為 LaTeX 模式：
```bash
python assets/upgrade-to-latex.py <html_path> --mapping <mapping.json>
```
腳本是 idempotent（已升級過的檔重跑不會破壞）。對照表 JSON 格式見 `upgrade-to-latex.py` 開頭 docstring。

### 換 KaTeX 版本 / 加字體
跑 `assets/build-katex.py`，會從 jsdelivr 重抓 KaTeX，重建 `assets/katex-inline.html` + `assets/template-latex.html`。
若要支援 `\mathcal`、`\mathfrak` 等花俏字體，編輯 `build-katex.py` 中的 `CORE_FONTS` 加入對應字體名再重跑。

## 設計規範

| 項目 | 值 | 用途 |
|------|-----|------|
| 背景 | `#1a1a2e`（深藍黑） | 投影機暗室，眼睛不累 |
| 主色 | `#f5a623`（橙色） | 公式、重點標記 |
| 輔色1 | `#e94560`（紅色） | 錯誤、危險、否定 |
| 輔色2 | `#2ecc71`（綠色） | 正確、確認、提示 |
| 輔色3 | `#4ecdc4`（青色） | 輔助說明 |
| 字體單位 | `calc(vw * var(--fs-scale))` | 自適應解析度 + A+/A− 縮放控制 |
| 文字 | `Microsoft JhengHei` 優先 | 中文最佳顯示 |

## 內容正確性規範

### 計算結果的有效數字

- 練習題解答中**所有計算得出的數值結果一律取 3 位有效數字**（如 \(\pi\times0.03 = 0.0942\ \mathrm{m/s}\)、\(2\pi\sqrt{0.30/9.8} = 1.10\ \mathrm{s}\)、\(8/1.5 = 5.33\ \mathrm{m/s}\)）。
- 一律不動：由整數／準確數據精確算出的值（200 N、1.25 Hz、8 cm、比值 9:16 等）、題目給定數據本身、圖讀估計值（如 f ≈ 0.3 Hz，本質只能讀 1 位）、計算式中間的保護位（如 2π × 1.118）。
- 同一結果若同時出現在計算式行與「答案：」行，**兩處都要改**；修改前用 python3 精確核算每個數值。
- 注意：前導零不算有效數字（0.0942 是 3 位），小數末尾的零算（1.10 是 3 位）。



### 並聯的符號記法

- 並聯一律寫 `//`（如 \(\;R_{ab}=(5+5)//15+6=12\,\Omega\;\)），**不用** `\parallel`（∥）。
- 閱讀式（MathJax）與簡報式（KaTeX）皆直接寫 `//` 即可渲染；與課本手寫慣例一致。

## 教材插圖整合

### 唯一正本與不可用情況

- SVG 內的物理、拓撲、幾何、圖內標註、符號和 viewBox 裁剪以 `physics-svg-figures` 為正本。
- 本 skill 只負責 SVG 外的頁面排版、明暗主題、響應式及列印。
- 繪圖 skill 不可用時，不得憑印象補畫複雜物理圖；標記插圖為「未完成繪圖驗證」並向用戶說明。
- 完整接口見繪圖 skill 的 `references/integration-contract.md`，不要把該文件複製成本 skill 的另一套細則。

### 主題色接口

在四個模板 `:root` 提供圖的實際色值；繪圖端保留淺色 fallback。

```css
/* 淺色講義 */
:root {
  --figure-structure: #333; --figure-fill: #fff;
  --figure-gravity: #333; --figure-motion: #e74c3c;
  --figure-force: #2980b9; --figure-guide: #7f8c8d;
  --figure-current: #d63384; --figure-before: #3498db;
  --figure-after: #e74c3c;
}
/* 深色簡報須另設高對比值；列印時切回淺色值。 */
```

不得只改頁面背景而保留深色圖中的 `#333` 結構線。顏色之外仍保留文字、形狀或線型冗余。

### 尺寸、留白與列印

- 宿主設定 `.diagram { display:block; width:100%; height:auto; margin:6px auto; }` 及個圖 `max-width`。
- 圖內 viewBox 已由繪圖 skill 整理；不要在本 skill 再手裁。
- 多圖共同比例、對齊或刻意留白由宿主在需求中提出，繪圖端以 `data-viewbox="preserve"` 保留。
- 容器成為寬度限制時，裁 viewBox 可能放大內容；以實際渲染為準，不假設「只裁不放大」。
- 深色簡報列印時覆寫所有圖色變數為紙面值，並檢查填充遮罩沒有遮斷導線或支承。

### 兩層驗收

1. **圖本身**：確認繪圖 skill 已完成物理／拓撲、幾何、原圖、標註及例外驗收。
2. **頁面整合**：在明暗主題、手機／平板／寬屏及列印檢查對比、縮放、多圖 ID、橫向溢出和分頁。

## 互動規範

| 輸入 | 行為 |
|------|------|
| **Space / Enter / 左鍵點擊 / iPad tap** | **揭曉題**：toggle 揭曉 ↔ 隱藏（留在當頁）；**非揭曉題**：前進 |
| **→ / PageDown** | 前進（若揭曉題已揭曉,離開時自動重置） |
| **← / PageUp** | 後退（同樣離開時自動重置） |
| **右鍵點擊（桌機）** | 前進（同 →,攔截 browser context menu） |
| **左滑（touch）** | 前進（同 →） |
| **右滑（touch）** | 後退（同 ←） |
| **Home / End** | 跳到首頁/末頁 |
| **F** | 全螢幕切換 |
| **+ / −** | 字體放大 / 縮小（步進 0.1，範圍 0.7–1.6） |
| **0** | 字體重置為 100% |
| **Ctrl + P** | 列印（自動白底 + 分頁 + HUD 與控制組隱藏） |

**揭曉模式對照**：

| 模式 | 標記 | Space / 點擊行為 | 適用場景 |
|------|------|-------------------|----------|
| 逐步顯示 | `data-step-reveal="true"` | 逐一顯示 `.reveal-step` 區塊，全部顯示後才前進 | 概念講解、分步推導 |
| 整頁揭曉 | `data-reveal="true"` | toggle 整頁揭曉 ↔ 隱藏 | 填空題、答案統一揭曉 |
| 無互動 | 無標記 | 直接前進 | 封面、目錄、已完整展示的內容 |

**關鍵**：離開揭曉頁（無論方向）時，該頁自動重置為 fresh 狀態 — 下次回到該頁需要重新揭曉。

## iPad / 觸控適配

- `viewport-fit=cover` + `apple-mobile-web-app-capable`
- `touch-action: manipulation` 消除 300 ms tap delay
- `@media (orientation: portrait)` 全盤字體放大（直握 iPad 時 vw 字體會過小），**且同樣受 A+/A− 縮放控制**
- 觸控滑動判斷：水平位移 > 50 px、時間 < 0.6 s、|dx| > |dy| 才觸發；點擊控制組與 iOS 提示氣泡時不觸發翻頁
- iOS / iPadOS 全屏限制：點全屏按鈕時顯示提示「Safari 分享 → 加到主畫面」
- `@media print`：白底 + 去除 HUD + 去除控制組 + 保留答案

## 命名約定

- 檔名：`{主題}-{用途}.html`
- **用途詞統一**：閱讀式產物檔名結尾用「**講義**」（如 `選修3第5章-原子核-講義.html`），簡報式產物檔名結尾用「**簡報**」（如 `選修3第5章-原子核-簡報.html`）
- **棄用** `閱讀版`、`簡報式` 作為檔名結尾（既有舊檔保留原名，不追溯改名；「簡報式／閱讀式」保留為形式名稱，僅用於選擇模板）
- 其他用途仍可用：`課堂練習`、`概念講解`、`例題`、`複習`
- 全部用中文檔名，方便老師快速辨識
- 放置路徑：`teaching/` 或 `teaching/單元名/`

### 章節講義命名（2026-12-03 起，源自 F6 統一實踐）

章節式詳解講義（如 `public/Teaching_Resources/F6/`）統一為「章級連字號、節級空格節號」：

| 級別 | 格式 | 例子 |
|------|------|------|
| 章級（涵蓋整章） | `第N章-主題-類型.html` | `第3章-牛頓運動定律-單元測試.html` |
| 節級（對應單節） | `第N章 節號 主題-類型.html` | `第4章 4.2 拋體運動-習題講義.html` |

- **類型詞彙表**：`單元測試`／`單元練習`／`習題講義`／`講義`／`互動講義`——類型詞即結尾，不再叠加「詳解」「講義」後綴（如不用 `-單元測試-詳解.html`、`-習題-講義.html`）。
- 章節歸屬不明的專題（如汽車起動）歸入相關章，用章級格式。
- 改名時必須連動更新索引頁連結（如 `Teaching_Resources/F6.html`），並全 repo grep 檔名確認無其他入站連結。

## 驗證清單

### 簡報式驗證

每次生成後，主動確認：
1. 在瀏覽器開啟，封面正常顯示
2. Space → 揭曉答案 → → 進下一頁（正確節奏；注意揭曉題上 Space 是 toggle 顯示/隱藏，會留在當頁）
3. → → 直接翻頁（不卡在中間揭曉狀態）
4. ← 回上一頁，確認填空/答案已重置（方便重播）
5. DevTools Device Mode → iPad Pro portrait → 字體可讀
6. 長解析頁：Space 揭曉 → 確認可捲動查看完整內容；iPad 上確認題目自動縮小
7. 點擊右上角 A+/A−，確認所有字體同步縮放、排版不變形；確認到達 0.7/1.6 時按鈕自動 disabled
8. Ctrl+P 預覽列印，確認白底 + 自動分頁 + 控制組隱藏
9. 檔案是單一 HTML（無外部依賴）
10. 含物理插圖時，確認已由 `physics-svg-figures` 驗收，再檢查深色對比、頁面縮放、多圖 ID 與列印；本 skill 不重跑另一套圖內規則

### 閱讀式驗證

每次生成後，主動確認：
1. 在瀏覽器開啟，標題與題目卡片正常顯示
2. 卷動瀏覽，確認所有題目與答案完整可見
3. DevTools Device Mode → iPhone SE / iPad → 確認響應式排版正常（padding 縮小、字體可讀）
4. 確認公式由 MathJax 正確渲染（行內 `\(...\)` 與獨立 `\[...\]` 均正常）
4b. 含計算題詳解時，對照「解答格式規範（五段式）」逐項檢查：原理句先行、逐項單位、公式靠左（`!important` 生效）、多行鏈等號對齊、懸掛縮排對齊題號右緣、解答區單色塊、callout ≤2 個
5. Ctrl+P 預覽列印，確認白底 + 去除陰影 + 題目卡片邊框保留
6. 檔案是單一 HTML（MathJax CDN 除外）
7. 寬屏檢查：視窗拉至 ≥1440px（或用 Device Mode 設 1920px），確認字與 SVG 圖同步放大、每行字數不變（約 58 字）、無橫向捲軸；SVG 上限寬度須為 em 而非 px
8. （進階模板）點導航列 ⛶ 或按 `F`，確認全屏可切換、圖示隨狀態變換；若頁面部署在 Apps Script 等嵌入環境，確認被拒時顯示降級提示而非靜默失敗
9. 含物理插圖時，確認已由 `physics-svg-figures` 驗收，再檢查手機／寬屏縮放、實際標籤淨空、多圖 ID、橫向捲軸與列印；本 skill 不重跑另一套圖內規則

## 參考範例

- `h:/bigleong/Project_P/teaching/分子動能與內能-概念講解.html`
  - 12 頁：概念講解 + SVG 勢能曲線 + 彈簧類比 + 填空模式
- `h:/bigleong/Project_P/teaching/分子動能與內能-課堂練習.html`
  - 7 頁：題目 + 解析揭曉 + 計算題模式
