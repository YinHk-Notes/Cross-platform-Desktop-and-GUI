# Qt Style Sheets

**唔係一模一樣**。QSS（Qt Style Sheets）係受 CSS 啟發、語法**好似** CSS，但只係實作咗其中一部分，仲加入咗 Qt 自己嘅 Selector 同 Pseudo-state（例如 `:hover`、`:checked`、`::menu-indicator`、Sub-controls）。

### 相同／相近嘅地方

* 基本結構一樣：`Selector { property: value; }`。
* 常見樣式屬性差唔多：`color`、`background-color`、`border`、`border-radius`、`padding`、`margin`、`font-size`、`font-weight`。
* 支援 Comment（`/* ... */`）同逗號串聯多個 Selector。

### 主要分別（最易踩坑）

| 項目 | CSS（Web） | QSS（Qt / PySide6） |
| --- | --- | --- |
| **Selector 類型** | Tag、`.class`、`#id`、屬性選擇器、複雜 Combinator | Qt Class 名（`QPushButton`）、`#objectName`、有限度屬性／子代寫法 |
| **Layout / 版面引擎** | Flexbox、Grid、`position: sticky`、`calc()`、`vh/vw` | **唔負責排版**，主要靠 Qt Layout（`QVBoxLayout` 等）做 |
| **盒模型（Box Model）** | 較完整、一致；`margin` 折疊同 `box-sizing` 成熟 | 支援 `margin`/`padding`/`border`，但部分 Widget（尤其 `QPushButton`）要加 `border` 先會乖乖食 `background-color` |
| **Sub-controls（子元件）** | 冇呢個概念 | 用 `::` 指元件內部零件，例如 `QComboBox::drop-down`、`QMenuBar::item` |
| **繼承與優先級** | 完整 Cascade、specificity、`!important` | 簡化版；**`font` 同 `color` 唔一定會好似網頁咁自動傳晒落所有 Widget**，有時要明寫 Selector |
| **動畫／進階效果** | CSS Transitions、Keyframe Animations、Backdrop Filter | 基本冇；動畫多數交返畀 Qt Animation Framework 或 Python 寫 |

### 實戰小貼士（配合 Qt Designer / PySide6）

-  **改 `QPushButton` 背景色成日唔生效**：加一行 `border: 1px solid ...;` 或者 `border: none;`，Qt 就會按你嘅 `background-color` 重畫。
- **想精準改某一個元件**：用 `#objectName`（例如 `#pushButton_save`），唔好淨靠 `QMainWindow` 層級繼承。
- **跨平台／多視窗管理**：如果之後要用 `style.qss` 載入，記得留意路徑（尤其打包或分開放喺 `ui/` / `styles/` 資料夾時）。



### ref
https://doc.qt.io/qt-6/stylesheet-reference.html \
https://doc.qt.io/qtforpython-6/overviews/qtwidgets-stylesheet-reference.html \
https://doc.qt.io/qt-6/stylesheet.html





