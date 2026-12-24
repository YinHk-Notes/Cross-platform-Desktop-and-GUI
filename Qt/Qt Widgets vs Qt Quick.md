# Qt Widgets vs Qt Quick

**Qt Widgets** 同 **Qt Quick** 係 Qt 框架入面兩套**截然不同嘅 UI 技術路線**。簡單講：**Qt Widgets 偏傳統桌面工程／工具軟件（類似 Windows 傳統應用程式）；Qt Quick（配合 QML）偏現代動態介面、觸控同流暢動畫（類似手機 App 或現代網頁前端）。**



## 核心差異對比

| 比較維度 | **Qt Widgets** | **Qt Quick (QML)** |
| --- | --- | --- |
| **開發語言／方式** | **純 Python / C++**（或經 **Qt Designer** 畫 `.ui`） | **QML**（宣告式語言，寫法似 JSON/CSS）＋ JavaScript / Python 邏輯 |
| **渲染底層** | 主要靠 CPU 繪製傳統控件（可局部嵌入 `QOpenGLWidget`） | 原生建基於 **GPU Scene Graph**（OpenGL / Vulkan / Metal / D3D） |
| **外觀與風格** | 原生桌面感強（MenuBar、DockWidget、TreeView、密集表單） | 高度客製化、扁平化、圓角、半透明、滑動轉場 |
| **動畫與手勢** | 較生硬，寫複雜轉場動畫好繁瑣 | **極強**，內建狀態機、物理彈性動畫、多點觸控手勢 |
| **視覺化工具** | **Qt Designer**（你啱啱搵到嗰隻 `designer6.exe`） | **Qt Design Studio**（另一套獨立工具，類似 Figma 轉 QML） |
| **學習曲線（Python 開發者）** | **較低**：全 Python 思維，物件導向直接操控 | **中偏高**：要學多一套 QML 語法同 Property Binding 思維 |



## 各自適合咩場景？

### 1. 揀 **Qt Widgets** 嘅情況（最常見於桌面工具）

* **密集數據與專業工具**：IDE、3D/2D 編輯器（例如 Spine / Blender 風格嘅屬性面板、時間軸、圖層樹、Dockable 視窗）、科學儀器控制台。
* **想要現成複雜控件**：`QTreeView`、`QTableView`、`QDockWidget`、`QSplitter` 呢類桌面生產力元件，Widgets 生態最成熟齊全。
* **配合自訂 OpenGL 畫布**：外圍用 Widgets 做工具列同 Inspector，中間放一個 `QOpenGLWidget`（用 ModernGL 畫圖），兩者配合非常直接。

### 2. 揀 **Qt Quick (QML)** 嘅情況

* **現代消費級介面／車載／嵌入式觸控屏**：需要 60/120fps 絲滑過場動畫、卡片滑動、動態特效（例如 Tesla 車機、智能家電屏幕、現代媒體播放器）。
* **設計師主導視覺**：UI 唔跟傳統作業系統框框，成個畫面都要自己設計視覺語言。


## 對你而家嘅實用建議

1. **你啱啱裝好嘅 `designer6.exe` 只支援 Qt Widgets**：佢只可以畫 `.ui` 檔（`QMainWindow`、`QWidget` 嗰套），唔係用嚟寫 QML 嘅。
2. **如果你寫緊桌面編輯器／動畫工具**：**Qt Widgets** 絕對係首選。你會大量用到停靠面板（Dock）、樹狀結構（骨骼層級）、數值微調框（SpinBox）同鍵盤快捷鍵，用 Widgets 開發速度會快好多，亦唔使額外學 QML 語法。
3. **兩者可唔可以混用？**：技術上可以用 `QQuickWidget` 將 QML 嵌入 Widgets，但一般桌面工具無必要增加呢層複雜度。
