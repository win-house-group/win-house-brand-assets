# Win-House Design System v3.19.0 · Official Specification

**版本** Version: v3.19.0 (Production)
**狀態** Status: Active · Mandatory
**最後更新** Last Updated: 2026-12-11
**規範負責人** Owner: Tim Fan, CEO, Win-House Group

---

## ⚠️ 強制聲明 · MANDATORY NOTICE · 强制声明

**[繁中]** 本規範為文浩集團統一視覺準則,適用於所有 frontend 介面、內部工具、對外網站、簡報範本、AI 生成素材與跨語系頁面。任何 AI、設計師、外包合作夥伴產出 Win-House 視覺素材前,**必須先讀取本規範**並嚴格遵循。本文件取代過往所有版本(v2、v3.0–v3.18.x 全部廢止)。

**[English]** This specification is the unified visual standard for Win-House Group, applicable to all frontend interfaces, internal tools, external websites, presentation templates, AI-generated assets, and multi-language pages. Any AI, designer, or third-party partner producing visual materials for Win-House **must read this specification first** and follow it strictly. This document supersedes all previous versions (v2, v3.0–v3.18.x are deprecated).

**[简中]** 本规范为文浩集团统一视觉准则,适用于所有 frontend 界面、内部工具、对外网站、演示模板、AI 生成素材与跨语种页面。任何 AI、设计师、外包合作伙伴产出 Win-House 视觉素材前,**必须先读取本规范**并严格遵循。本文件取代过往所有版本(v2、v3.0–v3.18.x 全部废止)。

---

## 📐 01 · Color Tokens · 配色 · 配色

### 🎯 v3.9.7 配色系統哲學 · Color System Philosophy

**[繁中]** v3.9.6 起,Win-House 配色精簡為**單一品牌識別色 + Data Palette 9 色擴展 + Semantic 3 色 + 應用領域對應**四層結構。原品牌五色(Gold / Slate Blue / Clay / Sage)全部廢止,改由 Data Palette 對應取代。**黑白灰仍為主視覺(佔比 80%+)**。

**[English]** From v3.9.6, Win-House colors are restructured into four layers: **single brand identity + Data Palette 9-color extension + Semantic Colors 3-set + Application Domain Mapping**. The original 5 brand colors (Gold / Slate Blue / Clay / Sage) are deprecated and replaced by Data Palette equivalents. **Black/white/gray remain dominant (80%+).**

**[简中]** v3.9.6 起,Win-House 配色精简为**单一品牌识别色 + Data Palette 9 色扩展 + Semantic 3 色 + 应用领域对应**四层结构。原品牌五色(Gold / Slate Blue / Clay / Sage)全部废止,改由 Data Palette 对应取代。**黑白灰仍为主视觉(占比 80%+)**。

### 📝 Text & Background Rules · 文字與底色原則 · 文字与底色原则 (v3.15.0)

**[繁中]**
- 文字以**黑、灰為主**(`--text-1` / `--text-2`)。
- **白字僅用於深底色**(Hero、深色按鈕、實心標籤);若搭配底色,需確保對比充足。
- **一般白底時禁用藍色字**——藍色僅作為色塊填充、邊框,或出現在深底色上。
- 小型文字(標籤、token 名)若用金色,使用**深金 `--gold-ink` #8A5820**(v3.19.0;非亮金 #DF9C41,也不用 #AF7231,其白底對比僅 3.98),確保白底可讀性。
- **表格、資料區塊避免全黑為底**(太重);使用淺色表面 `--surface-1`,黑底僅保留給 Hero。

**[English]**
- Text is primarily **black and gray** (`--text-1` / `--text-2`).
- **White text only on dark backgrounds** (Hero, dark buttons, solid tags); ensure sufficient contrast when paired with color.
- **No blue text on plain white backgrounds** — blue only as fill, border, or on dark surfaces.
- For small text in gold, use **deep gold `--gold-ink` #8A5820** (v3.19.0; not bright #DF9C41, and not #AF7231 whose contrast on white is only 3.98) for white-background legibility.
- **Avoid full-black backgrounds for tables/data blocks** (too heavy); use light `--surface-1`, reserve black for Hero only.

**[简中]**
- 文字以**黑、灰为主**(`--text-1` / `--text-2`)。
- **白字仅用于深底色**(Hero、深色按钮、实心标签);若搭配底色,需确保对比充足。
- **一般白底时禁用蓝色字**——蓝色仅作为色块填充、边框,或出现在深底色上。
- 小型文字(标签、token 名)若用金色,使用**深金 `--gold-ink` #8A5820**(v3.19.0;非亮金 #DF9C41,也不用 #AF7231,其白底对比仅 3.98),确保白底可读性。
- **表格、数据区块避免全黑为底**(太重);使用浅色表面 `--surface-1`,黑底仅保留给 Hero。

### Core Brand · 核心品牌色(單一)

| Token | HEX | Role |
|---|---|---|
| `--logo-red` | `#E1251B` | Logo only · 僅 Logo · 仅 Logo (業績長紅意象) |

### Surfaces · 表面色

| Token | HEX | Role |
|---|---|---|
| `--page-bg` | `#F4F4F3` | **Page background (v3.10)** · 頁面底(微暖淺灰) |
| `--bg` | `#FFFFFF` | Card / content background · 卡片與內容底 |
| `--surface-1` | `#F5F5F5` | In-card secondary surface · 卡內次層(表頭、標籤底) |
| `--surface-2` | `#FAFAFA` | In-card tertiary surface · 卡內三層(輸入框底) |
| `--text-1` | `#1A1A1A` | Primary text · 主文字 |
| `--text-2` | `#5C5C5C` | Secondary text · 次文字 (**v3.19.0**: was #737373; darkened so it holds 4.5:1 on light-gray and glass surfaces · 由 #737373 加深,在淺灰底與玻璃面板上仍達 4.5 對比) |
| `--gold-ink` | `#8A5820` | **Gold text (v3.19.0)** · 金色文字專用(白底對比 6.0) |
| `--text-3` | `#A3A3A3` | Tertiary text · 輔助文字 |
| `--border` | `#E5E5E5` | Divider / table border · 分隔線與表格線 |
| `--card-border` | `#ECECEA` | **Card border (v3.10)** · 卡片柔邊框 |
| `--hero-bg` | `#0A0A0A` | Hero showcase only · Hero 展示專用 |

### 🪶 Elevation & Surface System · 層次系統 (v3.10)

**[繁中]** v3.10 起,層次手法從「白頁面 + 灰卡片(邊框分層)」反轉為「**淺灰頁面 + 白卡片(柔陰影分層)**」。三層結構:頁面底 `--page-bg` #F4F4F3(微暖淺灰)> 白色卡片 + `--shadow-card` 柔陰影 + `--card-border` 柔邊框 > 卡內淺灰次層(`--surface-1/2`)。陰影使用微暖黑 `rgba(28,25,20,…)` 取代純黑,更柔和自然。**色相完全不變**——黑白灰 80%、金 20%、Data Palette 與語意色均維持 v3.9.6 鎖定值;改變的只有表面處理質感。Hero 黑底保留並加 `--shadow-elevated` 懸浮。

**[English]** From v3.10, the elevation method inverts from "white page + gray cards (border-separated)" to "**light-gray page + white cards (soft-shadow-separated)**". Three layers: page `--page-bg` #F4F4F3 (warm-tinted light gray) > white cards with `--shadow-card` and `--card-border` > in-card light-gray sub-surfaces (`--surface-1/2`). Shadows use warm black `rgba(28,25,20,…)` instead of pure black for a softer feel. **Hue is fully unchanged** — black/white/gray 80%, gold 20%, Data Palette and semantic colors all keep their v3.9.6 locked values; only the surface treatment changes. The black Hero stays, elevated with `--shadow-elevated`.

**[简中]** v3.10 起,层次手法从「白页面 + 灰卡片(边框分层)」反转为「**浅灰页面 + 白卡片(柔阴影分层)**」。三层结构:页面底 `--page-bg` #F4F4F3 > 白色卡片 + 柔阴影 + 柔边框 > 卡内浅灰次层。阴影使用微暖黑 `rgba(28,25,20,…)`。**色相完全不变**——黑白灰 80%、金 20%、Data Palette 与语义色均维持 v3.9.6 锁定值;改变的只有表面处理质感。Hero 黑底保留并加悬浮阴影。

| Shadow Token | Value |
|---|---|
| `--shadow-card` | `0 1px 2px rgba(28,25,20,0.03), 0 10px 30px rgba(28,25,20,0.06)` |
| `--shadow-elevated` | `0 2px 6px rgba(28,25,20,0.05), 0 20px 48px rgba(28,25,20,0.10)` |

### 🌙 Dark Theme · 深色主題 (v3.19.0)

**[繁中]** v3.19.0 起提供正式的深色主題,以 `<html data-theme="dark">` 切換;`Win-House-Tokens.css` 已內建對應值。深色主題只換表面與文字色,Data Palette、領域配色、Logo 規則不變。深底一律搭配反白商標。

**[English]** From v3.19.0 an official dark theme is available via `<html data-theme="dark">`; `Win-House-Tokens.css` ships the values. Only surfaces and text change — Data Palette, domain mapping and logo rules stay the same. Dark surfaces always pair with the white wordmark.

**[简中]** v3.19.0 起提供正式的深色主题,以 `<html data-theme="dark">` 切换;`Win-House-Tokens.css` 已内置对应值。深色主题只换表面与文字色,Data Palette、领域配色、Logo 规则不变。深底一律搭配反白商标。

| Token | Light · 淺色 | Dark · 深色 |
|---|---|---|
| `--page-bg` | `#F4F4F3` | `#0E0E0E` |
| `--bg` | `#FFFFFF` | `#141414` |
| `--surface-1` | `#F5F5F5` | `#1E1E1E` |
| `--surface-2` | `#FAFAFA` | `#242424` |
| `--text-1` | `#1A1A1A` | `#F2F2F2` |
| `--text-2` | `#5C5C5C` | `#A3A3A3` |
| `--text-3` | `#A3A3A3` | `#7A7A7A` |
| `--border` | `#E5E5E5` | `#333333` |
| `--card-border` | `#ECECEA` | `#2A2A2A` |
| `--gold` | `#DF9C41` | `#E5A752` |
| `--gold-ink` | `#8A5820` | `#E5A752` |
| `--sem-green` / `--sem-red` | `#5D8722` / `#C9302C` | `#7FB23A` / `#E5564F` |
| `--track` | `#E2DDD6` | `#3A3633` |

**v3.11 Section-card layout · Section 卡片化**:
- Every content `section` is a **white card** (`--bg` + `--card-border` + `--shadow-card`, radius 28px, padding 48px) floating on the light-gray page. Sidebar is white with a soft right border.
- **In-card elements carry no resting shadow** — containers inside a section card (demo blocks, tables, sub-cards) use white background + thin `--card-border` only. Shadows on hover are allowed as interaction feedback. Only section cards (and the page-level Hero) cast resting shadows. 一個畫面上「會浮的」只有 section 大卡;卡內元素靠細邊框分層,不疊陰影。

### Data Palette · 數據視覺化專用 · 数据可视化专用

**[繁中]** 取自 Charles Demuth《I Saw the Figure 5 in Gold》(暖金土系)與 Richard Diebenkorn《Seawall》(冷藍綠系),9 色擴展。**用於 Chart / Dashboard / 數據視覺化,以及一般強調用色**(取代原品牌五色)。

**[English]** Inspired by Charles Demuth's *I Saw the Figure 5 in Gold* (warm earth) and Richard Diebenkorn's *Seawall* (cool blue-greens). 9-color extension **for charts, dashboards, data visualization, and general accent usage** (replaces the old 5 brand colors).

**[简中]** 取自 Charles Demuth《I Saw the Figure 5 in Gold》(暖金土系)与 Richard Diebenkorn《Seawall》(冷蓝绿系),9 色扩展。**用于 Chart / Dashboard / 数据可视化,以及一般强调用色**(取代原品牌五色)。

**色塊分組(以接近色排列)· Color Grouping (by adjacency)**:

| Group · 組別 | Tokens | Range |
|---|---|---|
| 暖系 · Warm | `--data-gold-light` `--data-gold` `--data-bronze` `--data-rust` | #E4AF79 → #923621 |
| 冷系 · Cool | `--data-blue-deep` `--data-blue-light` `--data-olive` `--data-green` | #2677A5 → #5D8722 |
| 中性 · Neutral | `--data-charcoal` | #2D2A28 |

| Token | HEX | Category | Replaces |
|---|---|---|---|
| `--data-gold-light` | `#E4AF79` | Warm 01 · 暖系 | — |
| `--data-gold` | `#DF9C41` | Warm 02 | old `--gold` #C9941F |
| `--data-bronze` | `#AF7231` | Warm 03 | old `--gold-hover` |
| `--data-rust` | `#923621` | Warm 04 | old `--clay` #B57258 |
| `--data-blue-deep` | `#2677A5` | Cool 01 · 冷系 | old `--slate-blue` #4A6B8A |
| `--data-blue-light` | `#639BC1` | Cool 02 | — |
| `--data-olive` | `#90A74A` | Cool 03 | — |
| `--data-green` | `#5D8722` | Cool 04 | old `--success` #5A8159 |
| `--data-charcoal` | `#2D2A28` | Neutral · 中性 | Do/Don't Negative |

### Dashboard Color Strategies · 圖表用色策略 · 图表用色策略

**[繁中]** 圖表用色「**少即是多**」。一般 Dashboard 建議單次使用 4-5 色,而非全部 9 色。提供三種推薦策略:

**[English]** For charts, **less is more**. Use 4-5 colors per dashboard, not all 9. Three recommended strategies:

**[简中]** 图表用色「**少即是多**」。一般 Dashboard 建议单次使用 4-5 色,而非全部 9 色。提供三种推荐策略:

| Strategy · 策略 | Use Case · 適用情境 | Colors Recommended |
|---|---|---|
| **A · Same-family Gradient** 同色族漸層 | Degree of difference · 程度差異(庫存等級、業績區間) | Warm 4 連 OR Cool 4 連 |
| **B · Warm-Cool Dual Axis** 暖冷雙軸 | Two-category contrast · 兩類別對比(成長 vs 衰退) | 2 暖 + 2 冷 |
| **C · Contrast Emphasis** 對比強調 | Highlight key data · 凸顯重點 | 1 強調色 + 灰階配角(#E5E5E5) |

**Recommended ordering**: For sequential data, use Warm gradient (Gold Light → Rust) or Cool gradient (Blue Deep → Green). For categorical data, alternate between warm and cool groups.

### Semantic Colors · 語意配色 · 语义配色 (v3.11 — Western convention)

For Stat Delta and KPI direction indicators (up/down/warn). **Hex values unchanged; direction assignment follows the Western/international convention from v3.11** (green = up, red = down), replacing the Greater-China convention used in v3.9.6–v3.10.x.

**Swatch tokens · 色票** (hex 不變):

| Token | HEX | Color |
|---|---|---|
| `--sem-red` | `#C9302C` | Red · 紅 |
| `--sem-green` | `#5D8722` | Green · 綠 |
| `--sem-yellow` | `#DF9C41` | Yellow · 黃 |

**Assignment tokens · 語意指派** (use these in components):

| Token | Resolves to | Semantic |
|---|---|---|
| `--sem-up` | `--sem-green` #5D8722 | **UP / Growth · 上漲 / 成長** |
| `--sem-down` | `--sem-red` #C9302C | **DOWN / Decline · 下跌 / 衰退** |
| `--sem-warn` | `--sem-yellow` #DF9C41 | WARN / Attention · 警示 |

> Components must reference assignment tokens (`--sem-up/down/warn`), never swatch tokens directly, so a future convention switch only requires changing three assignment lines. The former `--tw-*` tokens are removed.

**Achievement bands · 達成率三色帶 (v3.15.0, KPI Dashboard `barViz`)** — progress bars, score dots, gauge insurance all use the same three-band scale:

| Band | Color | Token | Meaning |
|---|---|---|---|
| `≥ 90%` | `#5D8722` | `--sem-up` | 達標 · On target |
| `70–90%` | `#AF7231` | `--data-bronze` | 進展中 · In progress |
| `< 70%` | `#C9302C` | `--sem-down` | 危機 · At risk |
| `= 0 / 未填` | `#E2DDD6` | `--track` | 空 · Empty (also the bar track / donut "remainder") |

> `--track` #E2DDD6 is the universal "incomplete / remainder" gray for progress bars (`.kbar`), donut rings, and gauge unfilled segments. Bright gold #DF9C41 stays reserved for **prior-period comparison lines** and **gauge warn band**, NOT for the 70–90 progress band (that's bronze #AF7231).

### Application Domain Color Mapping · 應用領域配色 · 应用领域配色

**[繁中]** 從 Data Palette 中,依照各應用領域的「市場慣用色 / 物理意象」對應到最適配的顏色。此對應為 **Win-House 內部產業圖表的標準色映射**,適用於業績分布、應用占比、客戶結構等視覺化場景。

**[English]** Maps each application domain to its most fitting color from the Data Palette, based on industry conventions and physical imagery. This is the **standard for Win-House industry-related charts** — revenue distribution, application share, client structure visualizations.

**[简中]** 从 Data Palette 中,依照各应用领域的「市场惯用色 / 物理意象」对应到最适配的颜色。此对应为 **Win-House 内部产业图表的标准色映射**。

| Domain · 領域 · 领域 | HEX | Token | Rationale · 理由 |
|---|---|---|---|
| Optical · 光通訊 · 光通讯 | `#E4AF79` | `--data-gold-light` | Warm light imagery · 光的暖白意象 |
| Automotive · 汽車 · 汽车 | `#2677A5` | `--data-blue-deep` | Auto IC industry blue · 車用 IC 慣用深藍 |
| Networking · 網通 · 网通 | `#639BC1` | `--data-blue-light` | Cisco-tier blue · Cisco 系藍綠 |
| Industrial · 工業 · 工业 | `#AF7231` | `--data-bronze` | Bronze metal feel · 銅棕金屬感 |
| Power · 電源 · 电源 | `#923621` | `--data-rust` | High-voltage rust · 高壓警示鐵鏽 |
| Consumer · 消費電子 · 消费电子 | `#DF9C41` | `--data-gold` | Warm lifestyle gold · 暖金生活感 |
| Robotics · 機器人 · 机器人 | `#2D2A28` | `--data-charcoal` | Mechanical charcoal · 機械炭黑 |
| Drone · 無人機 · 无人机 | `#90A74A` | `--data-olive` | Military olive · 軍規橄欖綠 |
| AR / Satellite · AR / 衛星 | `#5D8722` | `--data-green` | Deep vision green · 深綠視野 |

**Usage Note · 使用注意**:
- For new application domains not listed above, propose a mapping based on industry convention or physical imagery, and add to this table.
- 新增應用領域時,依照市場慣用色或物理意象建議對應顏色,並更新此表。
- 新增应用领域时,依照市场惯用色或物理意象建议对应颜色,并更新此表。

### ⚠️ Bipolar Accent v3 · 雙極對比制 v3 (v3.11)

The Bipolar Accent pattern is updated in v3.11 to the Western convention, unifying "positive = green / negative = red" across the system:

| Context | Positive · 正向 | Negative · 負向 |
|---|---|---|
| **Stat Delta** | `--sem-up` #5D8722 (UP, green) | `--sem-down` #C9302C (DOWN, red) |
| **Stat Delta · Warning** | `--sem-warn` #DF9C41 (WARN/LOW) | — |
| **Do / Don't** | `--data-green` #5D8722 border + ✓ | `--data-rust` #923621 border + ✗ |
| **WINGO Decision** | `--sem-red` (warmth/use · 親切/上場) | `--data-charcoal` (premium/hold · 專業/收斂) |

> Note: WINGO Decision red expresses *warmth* (temperature semantics), not up/down — it intentionally keeps red. Do/Don't now matches the Logo and WINGO usage rules (green check / red cross) for full system-wide consistency.

---

## ✍️ 02 · Typography · 字體 · 字体

**四套字體分工 · Four-Font System · 四套字体分工**

| Font Family | Source | Usage · 用途 · 用途 |
|---|---|---|
| **Antonio** | Google Fonts | **Headings & brand emphasis ONLY** · 僅標題與品牌強調 · 仅标题与品牌强调 (Display, Section Title, Hero, Logo) |
| **Noto Sans TC** | Google Fonts | Traditional Chinese + numerals · 繁體中文 + 一般數字 · 繁体中文 + 一般数字 |
| **Noto Sans SC** | Google Fonts | Simplified Chinese + numerals · 簡體中文 + 一般數字 · 简体中文 + 一般数字 |
| **Inter** | Google Fonts | UI, forms, labels, part numbers, data · UI/料號/標籤/數據 · UI/料号/标签/数据 |

### ⚠️ Critical Rule · 關鍵規則 · 关键规则

**[繁中]** Antonio 用於「**標題、品牌強調、醒目展示數字**」場景。一般卡片標題、按鈕、料號、Stat 大數字使用 Noto Sans / Inter。**例外**:Hero Meta 區的關鍵展示數字(如 1987、22、14、900+)使用 Antonio 36px 強化品牌儀式感。

**[English]** Antonio is for **"headings, brand emphasis, and emphatic display numerals"**. Regular card titles, buttons, part numbers, and statistical numbers use Noto Sans / Inter. **Exception**: Hero Meta key display numerals (e.g., 1987, 22, 14, 900+) use Antonio 36px to reinforce brand ritual.

**[简中]** Antonio 用于「**标题、品牌强调、醒目展示数字**」场景。一般卡片标题、按钮、料号、Stat 大数字使用 Noto Sans / Inter。**例外**:Hero Meta 区的关键展示数字(如 1987、22、14、900+)使用 Antonio 36px 强化品牌仪式感。

### Type Scale · 字級表

| Level | Font | Size | Weight | Line | Letter | Antonio? |
|---|---|---|---|---|---|---|
| Display LG | **Antonio** | 88px | 500 | 0.95 | -0.025em | ✅ |
| Section Title | **Antonio** | 56px | 500 | 1.0 | -0.02em | ✅ |
| Hero Title | **Antonio** | 88px | 400 | 0.95 | -0.025em | ✅ |
| Hero Meta Numerals (emphatic) | **Antonio** | 36px | 500 | 1.0 | -0.02em | ✅ |
| WINGO Origin Letter | **Antonio** | 56px | 500 | 1.0 | -0.025em | ✅ |
| Slogan (brand) | **Antonio** | 28px | 500 | 1.2 | 0.02em | ✅ |
| Logo (W mark) | **Antonio** | 16px | 700 | 1.0 | -0.02em | ✅ |
| Subtitle | Noto Sans | 28px | 300 | 1.3 | 0.02em | ❌ |
| H2 / Block Title | Noto Sans | 28px | 600 | 1.35 | 0.01em | ❌ |
| Card Title | Noto Sans | 20px | 600 | 1.4 | 0.01em | ❌ |
| Stat Value (numerals) | Noto Sans | 48px | 600 | 1.0 | -0.02em | ❌ |
| Slogan body | Noto Sans | 20px | 400 | 1.65 | 0.01em | ❌ |
| Body | Inter + Noto | 16px | 400 | 1.7 | - | ❌ |
| Data / Label | Inter | 13px (table header 12px) | 500–600 | 1.3 | 0.02em (no uppercase) | ❌ |

**v3.19.0 changes · v3.19.0 調整**:
- Body is **16px / 400** (was 14px / 300) — thin small type is hard to read on screens, especially for senior staff. · 內文改為 16px／400,細小字在螢幕上偏淡,年長同仁閱讀吃力。
- Labels are **13px, sentence case, 0.02em** (was 11px uppercase 0.08em). Tiny tracked capitals are no longer used; minimum UI text size is 12px (chart axis ticks follow the Chart Gallery). · 標籤改為 13px、不轉大寫;介面文字最小 12px(圖表軸刻度依 Chart Gallery),不再使用全大寫加大字距的小標。
- Section Title 72 → 56px, H2 24 → 28px, Card Title 22 → 20px, so the levels sit further apart. · 區段標題、H2、卡片標題重新拉開層級。

**Note · 注意 · 注意**:
- Do NOT use JetBrains Mono. Inter 600 achieves the same hierarchical clarity.
- 不使用 JetBrains Mono。Inter 600 即可達到相同的層級辨識度。
- 不使用 JetBrains Mono。Inter 600 即可达到相同的层级辨识度。

### Google Fonts Import

```html
<link href="https://fonts.googleapis.com/css2?family=Antonio:wght@300;400;500;600;700&family=Noto+Sans+TC:wght@300;400;500;600;700&family=Noto+Sans+SC:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## 📏 03 · Spacing · 間距

**Strict 4px grid (v3.19.0) · 嚴格 4px 網格**

> v3.19.0 起間距回到 4 的倍數(取消 v3.14.0 的 +5% 尺度),工程對齊與計算更單純。**標籤 `.tag` 內距固定 `4px / 12px`**。
> From v3.19.0 spacing returns to multiples of 4 (the v3.14.0 +5% comfort scale is retired). Tag padding stays pinned at `4px / 12px`.

| Token | Value (v3.19.0) | was (v3.14–v3.18) | Usage |
|---|---|---|---|
| `--sp-1` | 4px | 4px | Inline gap, icon padding |
| `--sp-2` | 8px | 8px | Small gap |
| `--sp-3` | 12px | 13px | Card inner gap |
| `--sp-4` | 16px | 17px | Card gap / small padding |
| `--sp-5` | 24px | 25px | Card padding, section element gap |
| `--sp-6` | 32px | 34px | Large card padding, page margin |
| `--sp-7` | 48px | 50px | Section vertical |
| `--sp-8` | 64px | 67px | Major section |
| `--sp-9` | 96px | 92px | Hero / page padding |

**Indicator color rule · 標示軸線配色 · 标示轴线配色**:
When visualizing the spacing scale (bars, rulers, guides), use **mid gray (`--text-2` #737373) as the default**, reserving gold only for a single accent (e.g., the largest value). This keeps the "80% black-gray / 20% gold" ratio. Do not make all spacing indicators gold.
標示間距尺度時,軸線**預設用中灰 (--text-2 #737373)**,金色僅作單一強調(如最大值)。維持「黑灰 80% / 金 20%」比例,勿全部使用金色。

---

## ⭕ 04 · Radius · 圓角

| Token | Value | Usage |
|---|---|---|
| `--r-md` | 8px | Input, table wrapper · 輸入框、表格外框 |
| `--r-card` | 28px | **All cards and panels (v3.19.0)** · 所有卡片與面板統一用這一個 |
| `--r-pill` | 9999px | Button, tag, pill, nav bar, floating toolbar · 按鈕、標籤、膠囊、導覽列、工具列 |
| `--r-sm` · `--r-lg` · `--r-xl` · `--r-2xl` | 4 / 16 / 28 / 32px | Legacy, kept for existing pages only · 舊值,僅供既有頁面相容,新作品不用 |

> **v3.19.0**: new work uses three radii only — 8px, 28px, pill. · 新作品只用三種圓角。

### Motion · 動效 (v3.12)

Apple-style easing, unified across all interactive elements:

| Token | Value | Usage |
|---|---|---|
| `--ease` | `cubic-bezier(0.25, 0.1, 0.25, 1)` | All transitions · 全站統一緩動 |
| `--dur-fast` | `0.18s` | Hover, small feedback · 懸停/小回饋 |
| `--dur` | `0.32s` | Card lift, layout shifts · 卡片浮起 |

- Buttons press down on click: `:active { transform: scale(0.97) }` · 按鈕點擊有按壓回饋
- Never mix raw `ease`/durations — always reference motion tokens · 一律引用動效 token


---

## 🎨 05 · (Bipolar Accent moved to Section 01)

> The Bipolar Accent pattern has been integrated into **Section 01 · Color Tokens** as "Bipolar Accent v2" since v3.9.6, since it now relies on Taiwan Semantic Colors. See Section 01 for the updated definition.

---

## 🧩 06 · Components · 元件

### Button

```css
.btn {
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  font-weight: 500;
  padding: 12px 24px;
  border-radius: 9999px;
  letter-spacing: 0.03em;
}
.btn-primary { background: #1A1A1A; color: #FFFFFF; }
.btn-gold { background: #DF9C41; color: #1A1A1A; }  /* v3.19.0: dark text — white on gold is only 2.34:1 */
.btn-secondary { background: transparent; color: #1A1A1A; border: 1px solid #D4D4D4; }
.btn-ghost { background: transparent; color: #5C5C5C; padding: 12px; }
```

**Note (v3.19.0)**: Gold button uses **dark text `#1A1A1A`** (contrast 7.43). White text on gold measures 2.34:1 and fails accessibility, so the earlier white-text rule is reversed. · 金色按鈕改配深色字;白字在金底對比僅 2.34,不合格,原「金底白字」規則自 v3.19.0 起反轉。

**Labels · 命名**: name buttons after the action — 「下載報價單」「查詢交期」, not 「了解更多」「立即開始」. One primary button per block. Hover changes background only; press is `scale(0.97)`; nothing translates. · 按鈕用動作命名;一個區塊一個主要按鈕;hover 只換底色、不位移。

### Data Table · 資料表格 (v3.15.0)

The core component for passive-components business: part-number lists, quotations, inventory, BOM.

**Rules · 規則**:
- Part numbers (`td.pn`): **Inter 600**, letter-spacing 0.02em · 料號用 Inter 600
- Numeric columns (`.num`): **right-aligned + `font-variant-numeric: tabular-nums`** — prices and stock digits align vertically · 數字欄右對齊+等寬數字
- Header: `--surface-1` bg, 12px / 600, sentence case (v3.19.0) · 表頭淺灰底,12px,不轉大寫
- Row hover: `--surface-2` highlight; rows separated by 1px `--border` · hover 行高亮
- Status tags (pill, **solid fill + white text, v3.19.0**): in stock = `--tag-up` #476A18 / low = `--tag-warn` #8A5820 / out = `--tag-down` #B02A26 · 狀態標籤一律實色底反白字:充足綠/吃緊深金/缺貨紅
- Wrapper `.data-table-wrap`: white bg + `--card-border`, radius 12px, `overflow-x: auto`, **no resting shadow** (in-card rule)
- Density: standard 44px row; compact 36px (`.data-table-compact`) for dense inventory/BOM views · 標準/緊湊兩種密度
- First column (part no.) may be frozen for long tables · 長表格首欄可凍結

### Dashboard Patterns · 儀表板規範 (v3.14)

**A dashboard is a decision tool, not a chart collection.** Sources: Stephen Few's principles (via FineReport), the five-layer structure & KPI discipline (104), context-driven chart selection (Dashboard Design six articles). Same spirit as PPDACA: begin with the end.

**Three questions before you start · 開工三問**:
1. Who is it for? · 給誰看?(CEO / sales lead / PM)
2. Which 3–5 questions does it answer? · 要回答哪 3–5 個問題?
3. What action follows? · 看完要採取什麼行動?

**Three types × three layouts · 三類型對照**:

| Type | Layout | Audience | Structure |
|---|---|---|---|
| Strategic 戰略 | A · KPI Overview | CEO monthly / board | Stat cards + trend + share, summarized |
| Analytical 分析 | B · Domain Analysis | Strategy review | Ranking + dimensions + drill-down |
| Operational 營運 | C · Operations | Daily ops / PM | Alert stats + Data Table, real-time |

**Five-layer reading structure · 五層閱讀架構** (top → bottom):
1. **Stat cards** (≤4, ▲▼ semantic pills) — "How are we?"
2. **Trends** (line/bar, single color + one emphasis) — "Improving?"
3. **Ranking** (h-bars; domain colors = the only multicolor zone per page) — "Who leads?"
4. **Detail & funnel** (Data Table; RFQ→quote→PO) — "Why?"
5. **Insight & action** (findings / causes / actions, AI-generatable) — "What next?"

**KPI & visual discipline · KPI 與視覺紀律**:
- 5–8 core KPIs per page max; every KPI ships with definition + formula (e.g. conversion = PO ÷ quotes)
- One color per chart; trend charts use a single hue at 45% opacity with the current/peak bar at full
- ▲▼ pills ≥13px weight 600; numerals ≥28px, labels ≥12px, tables ≥13px — cut content, never shrink type
- Max 5 colors per page (Stephen Few); no 3D, no animation, no glow gradients
- Show refresh cadence top-right (daily/weekly/monthly)
- Empty/loading states use WINGO (internal tool = warm context)

### 📊 Chart Gallery · 圖表範例 (v3.15.0) — STRICT / 強制遵循

> ⚠️ **這一節是強制規範,不是建議。** 以 KPI Dashboard v17 實作為基準(已驗證、Tim 認可)。任何 AI 或設計師產圖前,**必須**先走「選圖決策樹」→ 套「Chart.js 硬規則」→ 跑「出圖前自檢」。違反任一條 = 不合格,需重做。所有折線/雷達圖庫一律 **Chart.js**;量錶用 **inline SVG**(無時序依賴,瀏覽器一定畫得出)。

#### Step 1 · 選圖決策樹 · Pick the chart (answer the question first)

先確定這張圖要回答**哪一個問題**,問題決定圖種:

| 你要回答的問題 | 唯一正解圖種 |
|---|---|
| 達成率/績效隨期間變化(週累計、月、年) | **折線圖 Line**(實際 vs 目標雙線) |
| 多維度均衡度 / 哪個領域缺口最大 | **雷達圖 Radar**(實際 vs 100% 目標圈) |
| 單一進度對目標(達成%) | **進度條 Progress bar**(`.kbar`) |
| 占比 / 執行率 / 已用 vs 剩餘 | **環圈 Doughnut**(中心放數字) |
| 風險分段水位(如庫存月數) | **分段量錶 SVG Gauge** |
| 誰大誰小 / 排名 | **橫條圖 H-Bar**(單色族深淺) |

#### Step 2 · Chart.js 硬規則 · Exact config(照抄,勿自由發揮)

**通用鐵則**
- 一張圖一個顏色族;多色只能出現在「領域身分」那一張圖(一頁僅一個多色區);單頁 ≤5 色。
- 金色 `#DF9C41` 是「強調/去年同期對比」用,不是預設線色。
- `responsive:true, maintainAspectRatio:false`;軸刻度 `font:{size:9}`;圖例 `position:'bottom'`,`labels:{boxWidth:10, boxHeight:10, font:{size:10}, padding:8, usePointStyle:true}`。
- 禁止:3D、陰影、動畫炫技、emoji 資料點。

**① 折線圖 Line — 達成率 / 趨勢(最常用)**
- **目標線(墊底)**:`borderColor:'#A3A3A3'`、`borderDash:[5,4]`、`borderWidth:1.5`、`pointRadius:0`、`fill:false`、`tension:0`、`order:1`。
- **實際線(主角)**:`borderColor:'#2D2A28'`(或該卡進度達成色)、`borderWidth:2.5`、`tension:0.3~0.35`、`pointRadius:2~4`、`fill:true` 搭**漸層**(主色 alpha `.28` → `.02`,`ctx.createLinearGradient(0,0,0,H)`)、`order:3`。
- **去年同期(可選)**:`borderColor:'#DF9C41'`(金)、`borderDash:[2,3]`、`borderWidth:2`、`backgroundColor:'rgba(223,156,65,.06)'`、`fill:false`、`order:2`。
- **狀態端點色**(達成率折線):`p>=90 → #5D8722 綠`、`p>=70 → #AF7231/#B8743C 橘`、`else → #C9302C 紅`、無資料 `#A3A3A3 灰`。

**② 雷達圖 Radar — 多維均衡**
- **目標圈(墊底)**:`borderColor:'#A3A3A3'`、`borderDash:[5,4]`、`backgroundColor:'rgba(0,0,0,0)'`、`pointRadius:0`、`borderWidth:1.2`,值固定 100(滿格參考)。
- **實際**:主色 = 整體平均達成率對應的進度色(綠/橘/紅);`backgroundColor:'rgba(<rgb>,.20)'`、`pointRadius:3`、`borderWidth:2`。
- 軸:`r:{min:0,max:100,ticks:{stepSize:25}}`,開圖例。

**③ 環圈 Doughnut — 占比 / 執行率**
- `cutout:'72%'`、`borderWidth:0`;資料色 = 狀態主色,剩餘 = `#E2DDD6`。
- **中心數字**:用 `afterDraw` plugin 畫,大數 `700 26px Inter`、副標 `600 11px Noto Sans TC #737373`。
- 超標轉紅:`pct<=100 ? #5D8722 : #C9302C`。

**④ 分段量錶 SVG Gauge — 風險水位(如風險庫存月數)**
- inline SVG,半圓 13 段、段間距 ~2.6°;未到水位的段填半透明灰、無指針、中央顯示數值 + 等級字。
- 顏色沿 **綠 `#5D8722` → 金 `#DF9C41` → 紅 `#C9302C`** 平滑插值;分級:0–1 健康綠 / 1–2 警示金 / 2+ 高風險紅。

**⑤ 橫條 H-Bar — 排名**
- 單色族深淺,大者最深:`#2D2A28 → #595550 → #8A857A → #B5B0A4 → #D9D9D9`;其他併最淺灰。禁止彩虹色、禁止用領域色。

#### Step 3 · 語意 vs 領域 vs 深淺(不可互換)

| 用途 | 用色 |
|---|---|
| 達成/漲跌/警示 | **語意三色**:綠 `#5D8722` 達標(≥90)/ 橘 `#AF7231`(70–90)/ 紅 `#C9302C`(<70 或超支)。金 `#DF9C41` 僅作「去年同期對比」與「警示水位」。 |
| 類別身分(僅占比/結構圖) | **領域配色** 9 色 Data Palette |
| 同類比大小 | **單色族深淺** |

#### Step 4 · 出圖前自檢(每張圖都要過,任一不過就重做)

- [ ] 圖種來自決策樹?
- [ ] 折線:目標 = 灰虛線 `#A3A3A3 [5,4]` 無點;實際 = 實線 + 漸層 fill;去年 = 金虛線 `[2,3]`?
- [ ] 達成率端點/進度條套用綠≥90 / 橘≥70 / 紅 的三色語意?
- [ ] 一張圖一個色族?整頁 ≤5 色?金色只作對比/警示,不當預設線色?
- [ ] 環圈有中心數字?量錶用 SVG 分段(非 canvas)?
- [ ] 圖例 bottom、`usePointStyle`、軸 9px?無 3D/動畫/emoji?
- [ ] 每個 KPI 附「定義 + 計算公式」?看完知道下一步行動?

#### Reference summary table

| Chart | Question | Hard rule |
|---|---|---|
| Line 折線 | 達成率/趨勢 | 目標灰虛線`#A3A3A3 [5,4]` + 實際實線`#2D2A28` 2.5px 漸層 + 去年金虛線`#DF9C41 [2,3]` |
| Radar 雷達 | 多維均衡 | 目標 100% 灰虛線圈 + 實際填色(平均達成色) |
| Doughnut 環圈 | 占比/執行率 | cutout 72%,主色 + `#E2DDD6`,中心數字,超標轉紅 |
| Gauge 量錶 | 風險水位 | SVG 13 段,綠→金→紅插值,中央數值 |
| H-Bar 橫條 | 排名 | 單色族深淺 `#2D2A28→#D9D9D9` |


### Card

```css
.card {
  background: #FFFFFF;                       /* white card on light-gray page */
  border: 1px solid #ECECEA;                 /* --card-border, soft */
  border-radius: 28px;                       /* --r-card (v3.19.0) */
  padding: 24px;
  box-shadow: 0 1px 2px rgba(28,25,20,0.03), 0 10px 30px rgba(28,25,20,0.06);  /* warm soft shadow */
}
```

> Page background is `--page-bg` #F4F4F3 (v3.10). Cards are white and float on soft warm shadows — see "Elevation & Surface System" in Section 01.

### Stat / Data Card · 統計卡 (v3.15.0 — KPI Dashboard 實作基準)

以 KPI Dashboard v17 為基準(Tim 認可)。儀表板採 **6 張固定高度小卡**(`min-height:182px`)排列,點擊展開 (`.card-expanded`) 解除固定高度、顯示明細與引用圖。

**卡片數字階層(實測值,照用)**
- 主數字 `.sc-big` / `.dc-big`:**Noto Sans 700**,28–34px,letter-spacing −0.02em,line-height 1.1;單位 `small` 14–15px / 500,色 `--text-3`。
- 超大主數字 `.bc-big`(單一焦點卡):38px / 700,letter-spacing −0.03em。
- 標題 `.sc-title`:Inter/Noto 600,13px,色 `--text-2`(次級灰)。
- 副標 `.sc-sub`:12px,色 `--text-2`(v3.19.0:最小 12px)。
- KPI 分數 `.ki-score`:24px / 700;`small` 12px / 500 `--text-3`。

**進度條 `.kbar`(達成率,核心元件)**
```css
.kbar   { position:relative; flex:1; height:9px; border-radius:9999px;
          background:#E2DDD6; overflow:hidden; }          /* 灰底軌 */
.kbar i { display:block; height:100%; border-radius:9999px;
          transition:width var(--dur) var(--ease); }
.kbar-row { display:flex; align-items:center; gap:10px; margin-top:14px; }
.kbar-pct { font-size:11.5px; font-weight:600; min-width:38px;
            text-align:right; font-variant-numeric:tabular-nums; }
```
填色規則(僅三色語意,`barViz`):
- `<70` → 紅 `#C9302C`(危機);`70–90` → 橘 `#AF7231`(進展中);`≥90` → 綠 `#5D8722`(達標)。
- `<100`:填色 `0→p%` + 灰尾 `p%→100%`(`linear-gradient(to right, <色> 0% p%, #E2DDD6 p% 100%)`),距 100% 的灰尾代表「未完成距離」。
- `≥100`:整條綠、無灰尾。百分比文字同步取該色。
- `=0`:全灰軌 `#E2DDD6`,文字 `--text-3`。

**權重 / 配比 badge `.ki-w`**
- 關鍵指標:藍 `color:#2677A5; background:rgba(38,119,165,.10)`,膠囊 `padding:2px 7px`。
- 加分指標 `.is-bonus`:橘 `color:#AF7231; background:rgba(223,156,65,.16)`。

**Delta 膠囊**(統計卡漲跌,語意色實心白字)
- `.up` → `--tag-up` #476A18;`.down` → `--tag-down` #B02A26;`.warn` → `--tag-warn` #8A5820(v3.19.0:三色都加深一階,白字對比皆 ≥ 6.0;亮金 #DF9C41 配白字僅 2.34,不再使用)。

**展開互動**
- hover:只加 `--shadow-elevated`,**不位移**(v3.19.0;每張卡都浮起會讓頁面亂動)。
- 展開鈕 `.bc-exp`:22×22、`--text-3`,展開時 `transform:rotate(180deg)`;展開卡 `z-index` 提升、明細區內部捲動。

### Tag

Tags use **solid fill** (v3.15.0) for a crisp, high-contrast look — dark or domain-colored background with white text.

```css
.tag {
  font-family: 'Inter', sans-serif;
  font-size: 13px;          /* v3.19.0: was 11px uppercase */
  font-weight: 600;
  letter-spacing: 0.02em;
  padding: 4px 12px;
  border-radius: 9999px;    /* v3.19.0: pill */
  border: 1px solid transparent;
  background: #1A1A1A;   /* solid dark by default */
  color: #FFFFFF;
}
```

**Variants · 變體**:
- `.tag-gold` → solid deep gold `--tag-warn` #8A5820, white text (v3.19.0; white on bright gold #DF9C41 fails contrast)
- `.tag-solid` → solid dark (same as default)
- `.tag-slate` → light gray + border (the one quiet/neutral variant)
- `.tag-net / -auto / -ind / -power / -consumer` → solid domain color (see domain mapping), white text
- `.tag-red` → **light red bg + red text only** (Logo Red #E1251B must never be a solid UI background — rule preserved)

**Semantic tag tokens (v3.19.0) · 語意標籤色** — every tag is a solid fill with white text, in tables too · 標籤一律實色底、反白字,表格內也一樣:

| Token | HEX | Use · 用途 | White-text contrast |
|---|---|---|---|
| `--tag-up` | `#476A18` | In stock, up, on target · 充足、上漲、達標 | 6.28 |
| `--tag-warn` | `#8A5820` | Warning, low · 警示、吃緊 | 6.00 |
| `--tag-down` | `#B02A26` | Out of stock, down, at risk · 缺貨、下跌、未達標 | 6.55 |
| `--tag-neutral` | `#1A1A1A` (dark theme `#4A4A4A`) | General info · 一般資訊 | 17.4 |
| `--tag-text` | `#FFFFFF` | Text on every tag · 所有標籤文字 | — |

> v3.19.0 retires the light-tint status pill. The only remaining tinted tag is `.tag-red` (Logo Red may never be a solid fill). · 淡底深字的狀態膠囊自 v3.19.0 起停用;唯一保留淡底的是 `.tag-red`(品牌紅不可作實色底)。

### 🪟 Glass Dashboard · 玻璃儀表板 (v3.19.0)

**[繁中]** 儀表板與內部工具首頁改用「玻璃儀表板」表面系統:暖灰底層 `--canvas` 加一處金色光暈,上面的面板一律是高遮蔽玻璃 `--glass`(遮蔽度 78%)。面板只有這一種,不混用白色實色卡。文件、表單、官網內頁、PDF 與列印稿不使用玻璃,維持 Section 01 的層次系統。圖表規則(Chart Gallery)、達成率三色帶、Data Palette 全部不變。

**[English]** Dashboards and internal-tool home screens use the Glass Dashboard surface system: a warm-gray `--canvas` with one gold halo, and every panel on it is the same high-opacity glass `--glass` (78%). There is one panel type only — no mixing with solid white cards. Documents, forms, website inner pages, PDFs and print keep the elevation system of Section 01. Chart rules, achievement bands and the Data Palette are unchanged.

**[简中]** 仪表板与内部工具首页改用「玻璃仪表板」表面系统:暖灰底层 `--canvas` 加一处金色光晕,上面的面板一律是高遮蔽玻璃 `--glass`(遮蔽度 78%)。面板只有这一种,不混用白色实色卡。文件、表单、官网内页、PDF 与打印稿不使用玻璃,维持 Section 01 的层次系统。图表规则、达成率三色带、Data Palette 全部不变。

| Token | Light · 淺色 | Dark · 深色 | Role · 用途 |
|---|---|---|---|
| `--canvas` | `#E9E6E1` | `#0E0E0E` | Dashboard ground · 儀表板底層 |
| `--glow-gold` | `rgba(223,156,65,0.40)` | `rgba(223,156,65,0.32)` | The one gold halo per page · 金色光暈,一頁一處 |
| `--glow-ink` | `rgba(26,26,26,0.14)` | `rgba(255,255,255,0.10)` | Neutral halo · 中性光暈 |
| `--glass` | `rgba(255,255,255,0.78)` | `rgba(26,26,26,0.72)` | Every panel, nav bar and toolbar · 所有面板、導覽列、工具列 |
| `--glass-edge` | `rgba(255,255,255,0.60)` | `rgba(255,255,255,0.08)` | Top-edge highlight · 上緣高光 |
| `--glass-blur` | `12px` | `12px` | Backdrop blur · 背景模糊量 |
| `--glass-shadow` | `0 4px 24px rgba(0,0,0,0.06), 0 1px 4px rgba(0,0,0,0.04), inset 0 1px 0 rgba(255,255,255,0.5)` | `0 4px 24px rgba(0,0,0,0.30), inset 0 1px 0 rgba(255,255,255,0.08)` | Panel shadow · 面板陰影 |
| `--bar-mute` | `#D6D3CE` | `#3A3A3A` | Non-current bars in a trend chart · 趨勢圖非當期長條 |

```css
.wh-canvas { position: relative; overflow: hidden; background: var(--canvas); padding: var(--sp-6); }
.wh-canvas::before {                 /* the one gold halo */
  content: ""; position: absolute; width: 420px; height: 420px; left: -90px; top: -150px;
  border-radius: 50%; background: var(--glow-gold); filter: blur(56px); pointer-events: none;
}
.wh-canvas > * { position: relative; }
.wh-glass {
  background: var(--glass);
  -webkit-backdrop-filter: blur(var(--glass-blur)) saturate(1.4);
  backdrop-filter: blur(var(--glass-blur)) saturate(1.4);
  box-shadow: var(--glass-shadow);
  border-radius: var(--r-card);      /* 28px; nav bar and toolbar use --r-pill */
}
```

**Rules · 規則**:
- **One panel type** · 面板只有一種:KPI 卡、圖表卡、表格卡、導覽列、浮動工具列都用 `.wh-glass`;不加邊框,hover 不位移。
- **Where** · 適用範圍:KPI 儀表板、案件儀表板、內部工具首頁、簡報展示。**不適用**:長文、表單、純白頁面、PDF、列印稿。
- **Gold** · 金色:`--glow-gold` 一頁一處;面板上的金色只給當期數據(趨勢圖當期長條,其餘用 `--bar-mute`)與金色按鈕。
- **Navigation** · 導覽:膠囊形分段切換放在玻璃上,選取中的項目用深底白字(`--text-1` 底);白底在高遮蔽玻璃上分辨不出來。
- **Tags** · 標籤:實色底反白字(見 Tag)。語意色文字不直接壓在玻璃上。
- **KPI numerals** · KPI 數字:6 張小卡沿用 v3.15.0 的 28–34px;4 張以內的總覽卡可放大到 44px / 600。一頁 KPI 卡仍以 4–6 張為限。
- **Contrast** · 對比:任何文字在玻璃上(含壓到金色光暈處)都要 ≥ 4.5:1;`--text-1`、`--text-2` 已驗證通過。
- **Not used** · 不使用:影片背景、雜訊紋理、漸層字、發光按鈕、多於一種的玻璃遮蔽度。
- **Dashboard Patterns 的「no glow gradients」** 指圖表與資料元素;底層這一處靜態金色光暈是唯一例外。
- **Existing dashboards** · 既有儀表板:KPI Dashboard v17 等於下次改版時換用本表面系統;五層閱讀架構、開工三問、KPI 紀律照舊。


---

## 🎨 07 · Logo · 集團 Logo · 集团 Logo

Win-House Group provides three logo variants. Choose by context while maintaining brand consistency.

### Variant 01 · Full Wordmark · 完整商標(Logo + 文字)

**URL**: `https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-bk.png`

**Recommended Use · 建議場景 · 建议场景**:
- Website homepage, product catalog cover · 官網首頁、產品型錄封面 · 官网首页、产品型录封面
- Business card, letterhead, presentation cover · 名片、信頭紙、簡報封面 · 名片、信头纸、演示封面
- Client proposals, contracts, invoices · 客戶提案、合約、發票 · 客户提案、合约、发票

### Variant 02 · Standalone Mark · 純識別標誌(Logo Only)

**URL**: `https://win-house-group.github.io/win-house-brand-assets/Win-House-Logo-red.png`

**Recommended Use · 建議場景 · 建议场景**:
- Website favicon, app icon · 網站 Favicon、App icon
- Avatar, social media profile · 大頭貼、社群媒體頭像
- Product packaging, badge, stamp · 產品包裝、徽章、印章

### Variant 03 · White Wordmark · 反白商標(深色底專用) 🆕 v3.14.0

**URL**: `https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-wt.png`

White (reversed-out) version of the full wordmark, for use **only on dark backgrounds**. This replaces ad-hoc recoloring — never recolor the black logo by hand; use this asset.

**Recommended Use · 建議場景 · 建议场景**:
- Dark Hero (`#0A0A0A`), dark banners, event key visuals · 深色 Hero、深底 Banner、活動主視覺 · 深色 Hero、深底 Banner、活动主视觉
- Dark presentation covers, video intro/outro · 深色簡報封面、影片片頭/片尾 · 深色演示封面、视频片头/片尾
- Dark social posts, dark page footers · 深色社群貼文、深色頁尾 · 深色社群贴文、深色页尾

**Pairing rule · 配對規則**: light background → `Win-House-Group-bk.png`; dark background → `Win-House-Group-wt.png`. Never put the black logo on a dark surface or the white logo on a light surface.

### Logo Source Files · 原始檔

| File | Path |
|---|---|
| Adobe Illustrator (vector) | `Win-House-Group-bk.ai` (in repo root) |
| Full Wordmark PNG (black) | `Win-House-Group-bk.png` (in repo root) |
| Full Wordmark PNG (white, dark-bg) 🆕 | `Win-House-Group-wt.png` (in repo root) |
| Mark PNG | `Win-House-Logo-red.png` (in repo root) |

### ✅ Logo Do · Logo 使用規範

- Maintain clear space of at least **1/2 logo height** around the logo
- 保留 Logo 周圍至少等同於 Logo 高度的 1/2 留白
- 保留 Logo 周围至少等同于 Logo 高度的 1/2 留白
- Prefer light backgrounds; use white mono version on dark backgrounds
- 淺色背景優先使用,深色背景需轉為單色白色版本
- 浅色背景优先使用,深色背景需转为单色白色版本
- Minimum size: Mark 24px, Wordmark 32px height
- 最小使用尺寸:Mark 24px、Wordmark 高度 32px

### ❌ Logo Don't · Logo 禁止

- Do not stretch, rotate, or recolor the logo · 不變形、不旋轉、不重新著色
- Do not overlay on busy images or low-contrast backgrounds · 不疊加在複雜圖像、低對比背景上
- Do not add shadows, strokes, gradients, or effects · 不加陰影、外框、漸層、特效

### ⚖️ Formal Document Standard · 正式文件規範 · 正式文件规范

**[繁中]** 用於**合約、報價單、發票、法律文件、正式公文**等正式場合時,除 Logo 外,必須使用**完整公司抬頭(法定登記全名)**,而非簡稱或品牌名,才符合正規與法律效力。日常行銷、簡報、網站等非正式場景可使用品牌簡稱「Win-House Group / 文浩集團」。

**[English]** For **contracts, quotations, invoices, legal documents, and official correspondence**, the **full registered company name (legal entity title)** must be used alongside the logo — not the abbreviation or brand name — to ensure formality and legal validity. The brand short name "Win-House Group" may be used for marketing, presentations, websites, and other informal contexts.

**[简中]** 用于**合约、报价单、发票、法律文件、正式公文**等正式场合时,除 Logo 外,必须使用**完整公司抬头(法定登记全名)**,而非简称或品牌名,才符合正规与法律效力。日常营销、演示、网站等非正式场景可使用品牌简称「Win-House Group / 文浩集团」。

| Context · 場景 | Name to Use · 使用名稱 |
|---|---|
| Contracts, invoices, legal docs · 合約、發票、法律文件 | Full registered company name · 完整公司抬頭(法定全名) |
| Marketing, web, presentations · 行銷、網站、簡報 | Brand short name · 品牌簡稱(Win-House Group / 文浩集團) |

**Registered legal entities · 法定登記全名**:

| Location · 地區 | 中文全名 | English Legal Name |
|---|---|---|
| Taiwan 台灣 | 文浩實業有限公司 | WIN-HOUSE CO., LTD. |
| Hong Kong 香港 | 文浩國際(香港)有限公司 | WIN-HOUSE INTERNATIONAL (H.K.) LTD. |
| Vietnam 越南 | 文浩國際(越南)有限公司 | WIN-HOUSE INTERNATIONAL (VIETNAM) LTD. |
| Shenzhen 深圳 | 深圳市宇宙光電子有限公司 | SHENZHEN UNIVERSE LIGHT ELECTRONIC CO., LTD. |

---

## 🦅 08 · WINGO Mascot · 吉祥物

### Identity · 形象 · 形象

**[繁中]** WINGO 是 WIN-HOUSE 文浩集團的 AI 導航員。他擅長在複雜資訊中,找出真正有價值的機會,每一次挑戰,都是成長的開始。**YOUR BEST PARTNER!**

**[English]** WINGO is the AI Navigator of Win-House Group. He excels at finding genuinely valuable opportunities within complex information — every challenge marks the beginning of growth. **YOUR BEST PARTNER!**

**[简中]** WINGO 是 WIN-HOUSE 文浩集团的 AI 导航员。他擅长在复杂信息中,找出真正有价值的机会,每一次挑战,都是成长的开始。**YOUR BEST PARTNER!**

### Visual Spec · 視覺規格 · 视觉规格

- **Species · 物種**: Eagle / 老鷹 / 老鹰
- **Outfit · 著裝**: Black business suit, red tie, WH red logo on chest, yellow beak and feet
- **Palette · 配色**: Black · White · Red · Gold
- **Role · 定位**: AI Sales Navigator / AI 業務導航員 / AI 业务导航员
- **Tone · 語氣**: Warm · Professional / 親切 · 專業 / 亲切 · 专业

### The Story Behind the Name · WINGO 命名背景

The name WINGO derives from three layered meanings · WINGO 這個名字結合三層意義 · WINGO 名字结合三层含义:

| Letter | Meaning · 繁中 · 简中 · English |
|---|---|
| **WIN** | 勝利 · 成交 · 前進 / 胜利 · 成交 · 前进 / Victory · Closing · Forward |
| **WING** | 翅膀 · 視野 · 導航 / 翅膀 · 视野 · 导航 / Wings · Vision · Navigation |
| **GO** | 行動 · 挑戰 · 成長 / 行动 · 挑战 · 成长 / Action · Challenge · Growth |

**[繁中]** 結合文浩的企業核心,WINGO 代表的是 — 陪伴文浩團隊一起判斷、行動、成交的 AI 業務導航員。

**[English]** Combined with Win-House's core spirit, WINGO embodies — the AI Sales Navigator who walks alongside the Win-House team to judge, act, and close deals together.

**[简中]** 结合文浩的企业核心,WINGO 代表的是 — 陪伴文浩团队一起判断、行动、成交的 AI 业务导航员。

### Usage Rule · 使用規則 · 使用规则

✅ **DO use in** · 適用場景 · 适用场景:
- Internal tool UI, LINE weekly report covers, training materials
- 內部工具 UI、LINE 週報封面、訓練教材
- 内部工具 UI、LINE 周报封面、训练教材
- Employee activities, presentation interior pages, sales LINE cards
- 員工活動、簡報內頁、業務 LINE 圖卡
- 员工活动、演示内页、业务 LINE 图卡
- System notification pages, soft website pages, LinkedIn soft posts
- 系統提示頁、官網軟性頁、LinkedIn 軟性貼文
- 系统提示页、官网软性页、LinkedIn 软性贴文

❌ **DO NOT use in** · 不適用場景 · 不适用场景:
- Official website homepage, product catalogs, datasheets
- 官網首頁、產品型錄、Datasheet
- 官网首页、产品型录、Datasheet
- Quotes, contracts, manufacturer co-branded materials
- 報價單、合約、原廠共同露出素材
- 报价单、合约、原厂共同露出素材
- Client proposals, presentation covers/back covers, large red backgrounds
- 客戶提案、簡報封面/封底、大紅底背景
- 客户提案、演示封面/封底、大红底背景

### Decision Rules · 判斷原則 · 判断原则

| Use WINGO · 用 | Skip WINGO · 不用 |
|---|---|
| Warmth → Use · 親切 → 上場 · 亲切 → 上场 | Premium → Hold back · 專業 → 收斂 · 专业 → 收敛 |
| For employees → Fit · 員工看的 → 適合 · 员工看的 → 适合 | For clients & formal business → Skip · 客戶 & 硬性業務 → 不用 · 客户 & 硬性业务 → 不用 |

### Assets · 資產

| Asset | URL |
|---|---|
| WINGO Hi (greeting) | `https://win-house-group.github.io/win-house-brand-assets/wingo/wingo-hi.png` |

**Current assets**: 1 · Greeting (Hi). New poses, expressions, and UI components will be added to the `wingo/` folder. URL pattern: `https://win-house-group.github.io/win-house-brand-assets/wingo/[filename].png` — for a replaced same-name file, append an optional `?v=N` (e.g. `?v=2`) only to bust the **browser** cache; GitHub Pages itself serves the latest commit immediately.

---

## 🚫 09 · Strict Prohibitions · 禁止事項

These violate the design system. NEVER use:

| ❌ Prohibited | ✅ Use Instead |
|---|---|
| Saturated gold #EAB308 (Havn original) | `--data-gold` #DF9C41 |
| Old `--gold` #C9941F (brand color deprecated v3.9.6) | `--data-gold` #DF9C41 (from Data Palette) |
| Old `--slate-blue` #4A6B8A (brand color deprecated v3.9.6) | `--data-blue-deep` #2677A5 (from Data Palette) |
| Old `--clay` #B57258 (brand color deprecated v3.9.6) | `--data-rust` #923621 (from Data Palette) |
| Old `--sage` #5A8159 (brand color deprecated v3.9.6) | `--data-green` #5D8722 (from Data Palette) |
| Pure red #FF0000 or warning red | `--sem-red` #C9302C or `--sem-yellow` #DF9C41 |
| Purple gradients, blue-purple tech aesthetic | `--data-blue-deep` #2677A5 solid |
| Bright/fluorescent yellow | `--sem-yellow` #DF9C41 (muted warm) |
| Serif Chinese fonts (宋體) | Noto Sans TC/SC sans-serif |
| Logo Red #E1251B as background fill | Logo only |
| JetBrains Mono / Fira Code | Inter 600 |
| **Red-up / Green-down (Greater-China convention)** | **Green=up / Red=down / Yellow=warn (Western convention, v3.11)** |
| White text on Gold button (2.34:1, reversed in v3.19.0) | Dark text `#1A1A1A` on Gold button |
| "Bald Eagle / 白頭海鵰" species | Just "Eagle / 老鷹" |
| WINGO in formal external materials | WINGO internal only |
| Antonio for regular card titles, buttons, part numbers | Noto Sans / Inter |
| Gold over 10% of viewport area | Keep Gold 5–10% for accent only |
| Data palette as primary brand identity | Data palette for charts + accent usage |
| **Tiny uppercase letter-spaced labels (11px, 0.08em)** (v3.19.0) | **13px sentence-case labels; minimum UI text size 12px** |
| **Light-tint status pills with colored text** (v3.19.0) | **Solid `--tag-*` fill with white text** |
| **Cards that lift/translate on hover** (v3.19.0) | **Background or shadow change only** |
| **Mixing glass panels with solid white cards on one dashboard** (v3.19.0) | **One panel type: `--glass`** |
| **Glass on documents, forms, PDFs, print** (v3.19.0) | **Section 01 elevation system (light-gray page + white cards)** |
| **Gradient text, glowing buttons, noise textures, video backgrounds** (v3.19.0) | **Flat fills; one static `--glow-gold` halo on dashboards only** |
| **Empty buzzwords: 一站式、無縫、賦能、全方位** (v3.19.0) | **Plain wording; buttons named after their action** |
| **Full-black background for tables/data blocks** | **Light surfaces (`--surface-1`); reserve black for Hero only** |
| **Blue text on white background** | **Black/gray text; blue only as fill/border or on dark surfaces** |
| **Bright gold #DF9C41 as small text on white** | **Deep gold `--gold-ink` #8A5820 for small text (v3.19.0, contrast 6.0)** |

---

## 📁 10 · CDN-Referenced Resources · CDN 引用資源

All Win-House design resources are hosted on GitHub Pages (win-house-group.github.io), accessible from any AI or external system:

| Resource | URL |
|---|---|
| **This spec (Markdown)** | `https://win-house-group.github.io/win-house-brand-assets/design-system/SPEC.md` |
| **Interactive HTML spec** | `https://win-house-group.github.io/win-house-brand-assets/design-system/` |
| **Design Tokens CSS** | `https://win-house-group.github.io/win-house-brand-assets/design-system/Win-House-Tokens.css` |
| WINGO Hi greeting | `https://win-house-group.github.io/win-house-brand-assets/wingo/wingo-hi.png` |
| Group Logo (full wordmark) | `https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-bk.png` |
| Group Logo (standalone mark) | `https://win-house-group.github.io/win-house-brand-assets/Win-House-Logo-red.png` |
| Logo source AI file | `https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-bk.ai` |
| WINGO image fallback (raw) | `https://win-house-group.github.io/win-house-brand-assets/wingo/wingo-hi.png` |
| Brand README | `https://win-house-group.github.io/win-house-brand-assets/README.md` |
| GitHub Repo | `https://github.com/win-house-group/win-house-brand-assets` |

### 🔄 Asset Hosting & Cache · 資產主機與快取 · 资产主机与缓存

**[繁中]** v3.14.0 起,品牌資產主機已自 jsDelivr/GitHub raw 遷移至 **GitHub Pages**(`win-house-group.github.io`)。Pages 會直接服務最新 commit,**毋須** jsDelivr 的 7 天快取破解。流程簡化為:
- 主要 URL 一律使用 `https://win-house-group.github.io/win-house-brand-assets/...`,預設不加任何參數。
- 覆蓋同名檔案後,若使用者瀏覽器仍顯示舊圖,僅需在該次連結後加 `?v=N`(例如 `?v=2`)破除**瀏覽器**快取即可;原始檔不需重新命名。
- 不再使用 `purge.jsdelivr.net`(已停用)。

**[English]** From v3.14.0, brand assets are hosted on **GitHub Pages** (`win-house-group.github.io`), migrated off jsDelivr/GitHub-raw. Pages serves the latest commit directly, so jsDelivr's 7-day cache-bust is **no longer needed**. Simplified flow:
- Canonical URLs are `https://win-house-group.github.io/win-house-brand-assets/...` with **no** query parameter by default.
- If a replaced same-name file still shows stale in a user's browser, append `?v=N` (e.g. `?v=2`) to that link to bust the **browser** cache only — no need to rename the source file.
- `purge.jsdelivr.net` is **retired**.

**[简中]** v3.14.0 起,品牌资产主机已从 jsDelivr/GitHub raw 迁移至 **GitHub Pages**(`win-house-group.github.io`)。Pages 会直接服务最新 commit,**无需** jsDelivr 的 7 天缓存破解。流程简化为:
- 主要 URL 一律使用 `https://win-house-group.github.io/win-house-brand-assets/...`,默认不加任何参数。
- 覆盖同名文件后,若用户浏览器仍显示旧图,仅需在该次链接后加 `?v=N`(例如 `?v=2`)破除**浏览器**缓存即可;源文件无需重命名。
- 不再使用 `purge.jsdelivr.net`(已停用)。

**Hosting note**: GitHub Pages, served from the `main` branch of `win-house-group/win-house-brand-assets`.

---

## 🤖 11 · AI Prompt Template · 給 AI 的指令範本

**For ChatGPT / Claude / Gemini / any AI** — copy and paste this when requesting Win-House design output:

> I am working with Win-House Group (文浩集團), a Taiwan-based passive electronic components distributor founded in 1987.
>
> Before producing any visual or frontend output, you MUST follow our Design System v3.19.0. Fetch the full spec from:
> https://win-house-group.github.io/win-house-brand-assets/design-system/SPEC.md
>
> Or view the interactive spec page:
> https://win-house-group.github.io/win-house-brand-assets/design-system/
>
> Key constraints (non-negotiable):
> - **Only ONE protected brand color**: Logo Red #E1251B (LOGO ONLY, never as background)
> - **Black/white/gray dominant** (80%+ of viewport)
> - **Data Palette** (9 colors, replaces old brand 5-color): #E4AF79, #DF9C41, #AF7231, #923621, #2D2A28, #2677A5, #639BC1, #90A74A, #5D8722
> - **Semantic Colors** (Western/international convention, v3.11):
>   - Green #5D8722 = UP / growth (`--sem-up`)
>   - Red #C9302C = DOWN / decline (`--sem-down`)
>   - Yellow #DF9C41 = WARN / attention (`--sem-warn`)
> - **For any HTML/web output, link the official tokens stylesheet first**: https://win-house-group.github.io/win-house-brand-assets/design-system/Win-House-Tokens.css
> - **Dashboard prompts (v3.15)** — four ready templates for colleagues:
>   1. *Plan*: "I need a dashboard for 【audience】 to answer 【3–5 questions】. Propose KPIs (name/definition/formula/chart/what-to-watch) and a five-layer layout."
>   2. *From data*: "My columns are 【…】. What analysis blocks and charts does this support? What's missing?"
>   3. *Summary*: "Here is this period's data 【…】. Write a management summary: findings / causes / recommended actions."
>   4. *Health check*: "Here is my dashboard structure 【…】. Check: metric count, chart fit, reading order, decision support."
> - **Elevation (v3.10+, non-dashboard pages)**: light-gray page `--page-bg` #F4F4F3 + white section cards with soft warm shadows; in-card elements use thin `--card-border` #ECECEA, no nested shadows
> - **Application Domain Mapping** (for industry charts):
>   - Optical 光通訊 → #E4AF79 (warm light)
>   - Automotive 汽車 → #2677A5 (deep blue)
>   - Networking 網通 → #639BC1 (light blue)
>   - Industrial 工業 → #AF7231 (bronze)
>   - Power 電源 → #923621 (rust)
>   - Consumer 消費電子 → #DF9C41 (warm gold)
>   - Robotics 機器人 → #2D2A28 (charcoal)
>   - Drone 無人機 → #90A74A (olive)
>   - AR / Satellite → #5D8722 (deep green)
> - **Fonts**: Antonio for headings/Hero/Logo/**emphatic display numerals** (e.g., Hero meta stats); Noto Sans TC/SC for Chinese + regular card titles + stat values; Inter for UI/data labels
> - **Pill buttons** (radius 9999px, gold button uses dark text #1A1A1A), card/panel radius 28px, strict 4px spacing (4/8/12/16/24/32/48/64/96)
> - **Text**: body 16px/400, labels 13px sentence case (no tiny uppercase), minimum 12px; secondary text #5C5C5C; gold text #8A5820
> - **Tags**: solid fill + white text everywhere — up #476A18, warn #8A5820, down #B02A26, neutral #1A1A1A
> - **Dashboards (v3.19.0 Glass Dashboard)**: warm-gray canvas #E9E6E1 with ONE gold halo; every panel, nav bar and toolbar is the same glass `rgba(255,255,255,0.78)` + `backdrop-filter: blur(12px)`; no solid white cards mixed in; no glass on documents, forms, PDFs
> - **Dark theme**: `<html data-theme="dark">`, values in the tokens stylesheet
> - **WINGO mascot** (eagle, NOT bald eagle) only for internal/warm scenarios — never for formal external output
> - WINGO image: https://win-house-group.github.io/win-house-brand-assets/wingo/wingo-hi.png
> - **Group Logo** (two variants):
>   - Full wordmark (logo + text): https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-bk.png
>   - Standalone mark: https://win-house-group.github.io/win-house-brand-assets/Win-House-Logo-red.png
>   - White wordmark (dark backgrounds only): https://win-house-group.github.io/win-house-brand-assets/Win-House-Group-wt.png
> - **Charts (STRICT, KPI Dashboard v17 baseline)**: line = gray dashed target `#A3A3A3 [5,4]` (no points) + solid actual `#2D2A28` 2.5px with gradient fill + optional prior-period gold dashed `#DF9C41 [2,3]`; achievement three-band coloring green≥90 / bronze#AF7231 70–90 / red<70; progress bars `.kbar` on `#E2DDD6` track; donuts cutout 72% with centered number; risk gauges = inline SVG segments green→gold→red. Legend bottom, usePointStyle, axes 9px. One color family per chart, ≤5 colors per page.
> - **Formal documents** (contracts, invoices, legal docs): use the FULL registered company name, not the brand short name. Brand short name "Win-House Group" is for informal/marketing use only.
>
> Now produce: [your request here]

---

## 📄 12 · PDF Standard · PDF統一規範 · PDF统一规范 (v3.18.0)

**[繁中]** 本節定義**所有PDF輸出的統一視覺標準**——課程筆記、培訓教材、內部報告、管理手冊、EMBA個案分析、策略白皮書一體適用,代號 **極簡編輯白棕 Minimal Editorial Warm-Neutral**。純白底、大量留白、髮絲線、字距拉寬粗黑標題與大地色系(炭黑/暖棕/米/灰褐),呈現雜誌式極簡編輯風。**前 Editorial Yellow 個案標準(原§12, v3.16.0)已廢止**,既有五份個案報告視為歷史版本,新產出一律採用本標準。首個 Production 案例:《落實執行力創造團隊效益》課程筆記(2026-08,繁/簡雙版)。

**[English]** This section defines the **unified visual standard for all PDF output** — course notes, training materials, internal reports, manuals, EMBA case studies, and strategy whitepapers alike — codenamed **Minimal Editorial Warm-Neutral**: pure white pages, generous whitespace, hairline rules, tracked-out heavy titles, and a warm-neutral palette (charcoal / warm brown / beige / taupe) in a magazine-minimal editorial style. **The former Editorial Yellow case standard (old §12, v3.16.0) is retired**; the five existing case reports are historical, and all new output uses this standard. First production case: "Execution & Team Effectiveness" course notes (2026-08, TC/SC editions).

**[简中]** 本节定义**所有PDF输出的统一视觉标准**——课程笔记、培训教材、内部报告、管理手册、EMBA案例分析、战略白皮书一体适用,代号 **极简编辑白棕 Minimal Editorial Warm-Neutral**。纯白底、大量留白、发丝线、字距拉宽粗黑标题与大地色系。**前 Editorial Yellow 案例标准(原§12, v3.16.0)已废止**,新产出一律采用本标准。首个 Production 案例:《落实执行力创造团队效益》课程笔记(繁/简双版)。

### 12.1 Page & Color Tokens · 版面與色彩

| Token | Value | Role |
|---|---|---|
| Page | A4 portrait 595×842pt | 固定直式 A4;**頁面純白**,禁止整頁鋪色 |
| Margins | 左右 20mm · 上 26mm · 下 22mm | 版心邊界 |
| `--doc-char` | `#2B2A28` | 炭黑:內文、標題主色 |
| `--doc-grey` | `#8A8580` | 靜灰:輔助文字、頁首頁尾、英文 kicker |
| `--doc-line` | `#D8D2CA` | 髮絲線:分隔線、表格列線(0.4–0.5pt) |
| `--doc-beige` | `#F3EEE7` | 米面板:引言/金句面板底 |
| `--doc-sand` | `#E4D8C8` | 淺砂:追蹤表排程色塊(W1–W5) |
| `--doc-taupe` | `#C9B49C` | 灰褐:章節大號碼、面板左邊線(1.4pt) |
| `--doc-brown` | `#8B6A4F` | 暖棕:kicker、表頭文字、強調 |
| `--doc-deep` | `#5C4736` | 深棕:頁碼、表格首欄 |

**規則**: 白+黑灰為主體,大地色系為輔;Logo Red `#E1251B` 依 §07 僅限 Logo;PDF 內**禁用** `#FFC400`(原 Editorial Yellow 已廢止);網頁系統仍沿用 Gold `#DF9C41`,兩者互不越界。

### 12.2 Typography · 字體

| 層級 | 字重 | 大小/行距 | 顏色 | 備註 |
|---|---|---|---|---|
| 主標題 | Black 900 | 30/44pt | `--doc-char` | **中文字距拉寬**(每字間 1 全形空格) |
| 章節標題 | Bold 700 | 15.5/21pt | `--doc-char` | 字距拉寬;KeepTogether 防孤行 |
| 章節號碼 | Light 300 | 17pt | `--doc-taupe` | 兩位數 00–99,置標題左側 13mm 欄 |
| 英文 kicker | Regular 400 | 7.8/11pt | `--doc-grey` | 全大寫,置章節標題下 |
| 內文 | Regular 400 | 9.3/16.5pt | `--doc-char` | 段後 5pt;行內強調用 Bold |
| 引言面板 | Light 300 | 11.5/19pt | `--doc-char` | — |
| 表頭 | Medium 500 | 8.2/12pt | `--doc-brown` | 字距拉寬 |
| 表格首欄/內容 | Medium/Regular | 8.8/14pt | `--doc-deep` / `--doc-char` | — |
| 頁首頁尾 | Regular 400 | 7.2–7.5pt | `--doc-grey` | 拉丁字母間空格 |

**字型**: 繁體 Noto Sans TC / 簡體 Noto Sans SC,五字重靜態實例(Light 300 / Regular 400 / Medium 500 / Bold 700 / Black 900)。

### 12.3 Components · 四大元件

1. **章節標題組**: 灰褐大號碼(13mm 欄)+ Bold 中文標題(字距拉寬)+ 灰色全大寫英文 kicker + 下方 0.5pt 髮絲線;標題前距 7mm、線後距 6mm。
2. **引言/金句面板**: `--doc-beige` 底 + `--doc-taupe` 1.4pt 左邊線;內距上下 9pt、左右 11pt;Light 字重。
3. **資料表格(去格線雜誌式)**: 表頭下與表底 0.9pt `--doc-char` 粗線、列間 0.4pt 髮絲線;**無直線、無底色**;表頭暖棕 Medium 字距拉寬、首欄深棕 Medium;儲存格內距上下 5pt / 左 2pt / 右 8pt。
4. **追蹤表(周進度表型)**: 保留 0.4pt 髮絲全格線 + 上下 0.9pt 粗線;排程週期以 `--doc-sand` 色塊標示。

### 12.4 Layout Rules · 版面紀律

- 頁首: 0.5pt 髮絲線 + 左「W I N - H O U S E   G R O U P」+ 右文件類別(全大寫、字母間空格)。
- 頁尾: 0.5pt 髮絲線 + 左密級聲明(如「內部管理學習資料·請勿對外流通」)+ 右兩位數頁碼(`--doc-deep`)。
- 引用外部課程/教材須附來源與「內部使用、不得對外重製」聲明;WINGO 未經核准不得出現(§08)。
- 發往大陸團隊之培訓材料:職務用**稱謂不用人名**,利於人事異動不改版。

### 12.5 Font Engineering · 字型工程(必守)

1. 來源: google/fonts 變體字型 `NotoSansTC[wght].ttf` / `NotoSansSC[wght].ttf`。
2. fontTools instancer 產生靜態實例**必須 `inplace=True`**(預設回傳副本,直接存原檔會得到未固定字重)。
3. **必須改寫 name table**(nameID 1/2/4/6/16/17)給每個字重唯一 PostScript 名稱——否則 reportlab 依 PSName 去重,五字重塌縮成單一字重(已實測踩坑)。
4. 產出後以 `pdffonts` 驗證各字重獨立嵌入(NotoSansTC-Light / -Regular / -Bold / -Black…)。
5. 禁用 Unicode 上下標與全形數學符號,一律 ASCII `+ = > -`,避免缺字方框。

### 12.6 SC Edition · 簡體版產出

版式與 token 完全共用;字型換 Noto Sans SC;文字以 OpenCC `tw2s` 純字元轉換(**不做用語轉換**,保留集團術語);檔名加後綴 `_简体版`。

### 12.7 Reference Implementation · 參考實作

Python + reportlab 直繪(非 HTML 轉檔)。核心: BaseDocTemplate + onPage 頁首尾、`sp()` 中文字距拉寬、`h1()` 章節標題組、`panel()` 米色面板、`tbl()` 去格線表格。基準腳本 `make_pdf_minimal.py` / `make_pdf_sc.py`(課程筆記專案),新文件以此複製起步。

---

## 📝 13 · Version History · 版本紀錄

| Version | Date | Note |
|---|---|---|
| **v3.19.0** | 2026-12-11 | **Production** · **Glass Dashboard + readability pass.** New Section 06 **Glass Dashboard** (warm-gray `--canvas`, one gold halo, single high-opacity `--glass` panel type at 78% for all panels / nav / toolbar; dashboards and internal-tool home screens only). New **Dark Theme** (`data-theme="dark"`). **Tags**: solid fill + white text everywhere incl. in-table status pills (`--tag-up` #476A18 / `--tag-warn` #8A5820 / `--tag-down` #B02A26 / `--tag-neutral`), 13px sentence case, pill radius; light-tint status pills retired. **Contrast fixes**: `--text-2` #737373 → #5C5C5C; new `--gold-ink` #8A5820 for gold text; **Gold button text white → dark #1A1A1A** (earlier rule reversed). **Type**: body 14/300 → 16/400, labels 11px uppercase → 13px sentence case, Section Title 56, H2 28, Card Title 20. **Spacing** back to strict 4px grid (12/16/24/32/48/64/96; v3.14.0 +5% scale retired). **Radius**: `--r-card` 28px for all cards/panels; 4/16/32 legacy. Cards no longer translate on hover. Seven new prohibition rows. Reviewed against Taste Skill (design-taste-frontend v2); glass treatment adapted from MotionSites "Dashboard UI". Section 12 PDF standard unchanged. |
| v3.18.0 | 2026-08-18 | Production · **PDF standards unified**: former Section 12 **Case Study PDF Standard (Editorial Yellow)** removed entirely; **Minimal Editorial Warm-Neutral** promoted to Section 12 as the single standard for ALL PDF output (case studies, whitepapers, course notes, training materials, internal reports, manuals). `#FFC400` now banned in PDFs (web keeps Gold `#DF9C41`). Existing five Editorial Yellow case reports treated as historical. Version History renumbered back to Section 13. |
| **v3.17.0** | 2026-08-18 | **Production** · New Section 13 **Document PDF Standard (Minimal Editorial Warm-Neutral · 極簡編輯白棕)**: default standard for all document-type PDFs (course notes, training materials, internal reports, manuals). Pure-white A4 (20/26/22mm margins) · warm-neutral palette (charcoal #2B2A28 · brown #8B6A4F · beige #F3EEE7 · taupe #C9B49C · hairline #D8D2CA) · tracked-out Black/Bold titles with taupe section numerals + EN kickers · four components (section header group, beige quote panel, borderless magazine table, tracker table with sand blocks) · font engineering rules (variable-font instancer `inplace=True` + unique name-table per weight to prevent reportlab weight collapse, verified via pdffonts) · SC edition via Noto Sans SC + OpenCC tw2s (no term conversion) · title-not-name rule for CN-bound training docs. Scope split codified: §12 Editorial Yellow = editorial case reports; §13 = document default; never mixed. Section 12 intro cross-ref added; Version History renumbered to Section 14. First production: Execution & Team Effectiveness course notes (TC/SC). |
| **v3.16.0** | 2026-08-17 | **Production** · New Section 12 **Case Study PDF Standard (Editorial Yellow)**: dedicated visual language for editorial PDF reports (EMBA case studies / whitepapers). A4 · 52pt margins · single accent yellow `#FFC400` (≤20%, never as body text) over black/white/grey ≥80% · embedded Noto Sans TC (Black/Bold/Medium/Regular) · nine components (header yellow segment, cover black data panel, big yellow numerals, black verdict box, grey callout with yellow bar, STEP timeline with solid-yellow verdict tags, yellow bar charts, conclusion yellow line, unified footer) · 4–6 pages per report · no bullets · ASCII substitution rule for fullwidth math glyphs. Validated across five case reports (Japan / China / US current account / Taiwan semiconductors / NVIDIA). Version History renumbered to Section 13. |
| **v3.15.0** | 2026-06-29 | **Production** · Synced to **KPI Dashboard v17** (Tim-approved implementation). (1) **Chart Gallery → concrete Chart.js rules**: line charts standardized (gray dashed target `#A3A3A3 [5,4]` + solid actual `#2D2A28` 2.5px with gradient fill + prior-period gold dashed `#DF9C41 [2,3]`); radar (gray target ring + filled actual); doughnut (72% cutout + centered-number plugin, over-budget→red); risk gauge as inline SVG segments green→gold→red. Legend bottom + usePointStyle + 9px axes codified. (2) **Achievement three-band scale** added as tokens: green ≥90 `--sem-up` / bronze 70–90 `#AF7231` / red <70 `--sem-down` / empty `--track` #E2DDD6 (also bar track & donut remainder). (3) **Stat/Data Card spec rewritten** to v17: 6 fixed-height 182px cards with expand, numeric hierarchy (28–38px / 700 / −0.02em), `.kbar` progress bar with `barViz` fill logic, weight badge `.ki-w` (blue key / bronze bonus), expand affordance. (4) AI prompt template updated (v17 chart mandate + white logo). |
| **v3.14.0** | 2026-06-28 | **Production** · (1) **Domain migration**: all brand assets moved from `timfan119` jsDelivr/GitHub-raw to GitHub Pages org `win-house-group.github.io/win-house-brand-assets/`; jsDelivr cache-busting retired. (2) **New asset**: white wordmark `Win-House-Group-wt.png` (Variant 03) for dark backgrounds, with pairing rule. (3) **Spacing +5%**: comfort scale (sp-3→13, sp-4→17, sp-5→25, sp-6→34, sp-7→50, sp-8→67, sp-9→92); `.tag` & `.stat-delta` padding pinned to original `4px 12px`. (4) **Chart Gallery hardened**: rewritten as a strict mandatory spec — chart-selection decision tree, per-chart MUST/NEVER hex rules, semantic-vs-domain-vs-shade separation, pre-ship checklist. Colors/fonts/radius unchanged. |
| **v3.13.5** | 2026-06-11 | **Production** · Added four registered legal-entity names (Taiwan/HK/Vietnam/Shenzhen) to Formal Document Standard. Purged all EPCOS references from Data Table & typography demos (replaced with TDK part numbers) per permanent exclusion rule. |
| v3.13.4 | 2026-06-11 | Chart Gallery color revisions: H-bar single-color-family by depth; donut high-contrast non-adjacent (blue/gold/olive/charcoal); grouped column past-charcoal vs current-gold; funnel removed; five-layer insight row unified to gold. |
| v3.13.3 | 2026-06-11 | Full-document color audit: purged pre-v3.9.6 legacy colors (old gold #C9941F, Slate Blue #4A6B8A, Clay #B57258, Tailwind grays), AI-ref copy rewritten to current rules, stale dates corrected. |
| v3.13.2 | 2026-06-11 | Tags switched to solid fill (crisp, high-contrast, template-inspired): default solid dark, `.tag-gold` solid gold, new domain-color solid variants, all white text. Data Table status pills keep light-tint+deep-text (dense-context exception). `.tag-red` stays light-tint (Logo Red never a solid UI bg). |
| v3.13.1 | 2026-06-11 | Chart Gallery added to Dashboard Patterns: six copy-ready reference charts (column, h-bar, line, donut, grouped, funnel) in pure HTML/CSS/SVG, each labeled with its question and color rule. |
| v3.13.0 | 2026-06-11 | Dashboard Patterns section added: three questions, three types × layouts, five-layer structure, KPI & visual discipline. Sources: Stephen Few/FineReport + 104 + Dashboard Design six articles. Four AI prompt templates. |
| v3.12.0 | 2026-06-11 | Apple-style UX pass: section descriptions collapse into ? popovers (tap/click, mobile-friendly); sections merged 15→12 (Spacing&Radius, Buttons&Tags, Cards&Stats) with renumbering 01–11; motion tokens `--ease/--dur` unified across 14 transitions; button press feedback scale(0.97); smooth scroll. |
| v3.11.1 | 2026-06-11 | Data Table component added (part-no/quote/inventory). Design tokens extracted to standalone `Win-House-Tokens.css` for CDN linking. |
| v3.11.0 | 2026-06-11 | SaaS refinement: (1) Semantic colors flipped to Western convention — green=up `--sem-up`, red=down `--sem-down` (hex unchanged; `--tw-*` removed, swatch+assignment token layers added). (2) Do/Don't unified to green-check/red-cross. (3) Every section becomes a white card on the light-gray page; in-card elements drop resting shadows; sidebar white. |
| v3.10.1 | 2026-06-11 | Legacy gold cleanup: removed deprecated-gold glows on white cards; copied-state bg → `--gold-soft`; Hero glow updated to current gold value. Zero deprecated colors remain. |
| v3.10.0 | 2026-06-11 | Muze-inspired elevation system (color unchanged): light-gray page bg `--page-bg` #F4F4F3, top-level containers inverted to white cards with soft warm shadows, `--card-border` #ECECEA, sticky topnav float, Hero elevated. |
| v3.9.14 | 2026-05-26 | Removed duplicate "YOUR BEST PARTNER!" slogan from WINGO name-origin block (kept once in WINGO intro). |
| v3.9.13 | 2026-05-26 | Formal Document Standard added — full registered company name required for contracts/invoices/legal docs; brand short name for informal contexts. |
| v3.9.12 | 2026-05-26 | Spacing indicator bars use mid gray `--text-2` #737373 (auxiliary level), not near-black. |
| v3.9.11 | 2026-05-26 | Spacing indicator bars default to gray, gold reserved as single accent (80/20 ratio). |
| v3.9.10 | 2026-05-26 | Text & background rules added — no full-black table backgrounds (AI-ref block lightened to light surface), no blue text on white, deep gold `--gold-hover` for small text legibility. |
| v3.9.9 | 2026-05-26 | Topnav logo upgraded to full wordmark PNG. Data Palette swatches regrouped by adjacency (Warm / Cool / Neutral). Dashboard color usage refined into 3 strategies (Gradient / Dual Axis / Contrast). |
| v3.9.8 | 2026-05-26 | Logo section added (full wordmark + standalone mark on GitHub root). WINGO usage rules visually updated to green-check / red-cross. |
| v3.9.7 | 2026-05-26 | Application Domain Color Mapping introduced (9 industries) |
| v3.9.6 | 2026-05-26 | Brand 5-color deprecated, Semantic Colors introduced |
| v3.9.5 | 2026-05-26 | Gold usage reduced 10%, font rule clarified, Data Palette added |
| v3.9.4 | 2026-05-26 | CDN cache-busting via `?v=N` query param on image URLs |
| v3.9.3 | 2026-05-26 | WINGO header restructure (image beside title), slogan typography 20px/28px upgrade |
| v3.9.2 | 2026-05-26 | Species fix (Eagle, not Bald Eagle), robust image fallback chain |
| v3.9.1 | 2026-05-26 | WINGO image fallback added, title hierarchy refinement |
| v3.9 | 2026-05-26 | WINGO storytelling: WIN+WING+GO origin background, decision rules |
| v3.8 | 2026-05-26 | Tri-lingual support (繁中 / 简中 / EN) with localStorage persistence |
| v3.7 | 2026-05-25 | Mandatory unified standard · CDN-hosted spec |
| v3.6 | 2026-05-25 | WINGO integrated via CDN |
| v3.0–v3.5 | 2026-05-25 | Iterative refinement (deprecated) |
| v2 | 2025-12 | B&W + mustard yellow exploration (deprecated) |

---

© Win-House Group · 文浩集團 · Since 1987
"Your Best Partner!" · 樂觀進取
