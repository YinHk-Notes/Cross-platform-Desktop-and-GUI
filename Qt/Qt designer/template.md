# Qt Template


開 Qt Designer 整新 UI（New Form）嗰陣，預設會有 **5 個 template** 揀。其實佢哋嘅分別在於「最外層個容器（Base Class）」唔同，同埋有冇預先幫你放好啲標準按鈕（Button Box）或者選單列。

以下係每個 template 嘅用途：

### 1. Main Window (`QMainWindow`)

- **特點**：最完整嘅主視窗框架。佢預設已經內建咗 **Menu Bar（頂部選單列）**、**Toolbars（工具列）**、**Dock Widgets（可停靠側邊欄）** 同 **Status Bar（底部狀態列）** 嘅位置。
- **幾時用**：整成個軟件嘅主介面（例如剪片軟件、繪圖工具、2D 骨骼綁定編輯器呢類有頂部選單、左右面板、中間係畫布嘅 Desktop App），揀呢個就最啱。

### 2. Widget (`QWidget`)

- **特點**：最基本、最「吉」嘅空白畫布。無選單列、無狀態列，亦都無任何預設按鈕。
- **幾時用**：
- 整**自訂小元件**（Custom Widget），之後再嵌返入去個 Main Window 入面用（例如單獨整一個「屬性面板」或者「顏色選擇器」）。
- 或者你想整一個好簡單嘅獨立小工具視窗，唔需要 Menu Bar 果啲嘢。

### 3. Dialog with Buttons Bottom (`QDialog`)

- **特點**：一個對話框視窗，底部中間/右邊預先放好咗 **OK / Cancel** 按鈕（`QDialogButtonBox`）。
- **幾時用**：整彈出式視窗（Popup / Modal Dialog），例如「設定視窗（Preferences）」、「匯出選項」、「確認資料」呢類要用戶揀完之後撳確定或者取消嘅介面。

### 4. Dialog with Buttons Right (`QDialog`)

- **特點**：同上面一樣係 `QDialog`，只係將 **OK / Cancel** 按鈕放喺**右邊直排**。
- **幾時用**：視乎你個視窗嘅排版比例。如果個 Dialog 偏向橫向（闊身但唔係好高），放喺右邊可以慳返垂直空間，睇落會順眼啲。

### 5. Dialog without Buttons (`QDialog`)

- **特點**：一樣係對話框，但**無預設任何按鈕**。
- **幾時用**：當你想自己設計個彈出視窗嘅按鈕同排版（例如登入視窗得一個「Login」掣、進度條視窗、或者純粹彈出嚟顯示資訊嘅 About 視窗）。



**簡單總結點揀：**

* 整軟件個**主介面** → 揀 **Main Window**
* 整要撳確定/取消嘅**彈出視窗** → 揀 **Dialog**
* 整**子元件 / 空白面板**再組裝入主視窗 → 揀 **Widget**

*(註：就算揀咗 `Dialog` 定 `Widget`，佢哋入面用起上嚟分別唔算太大，最主要係 `QDialog` 原生支援 `.exec()` 做模態彈出同埋按 `Esc` 關閉視窗。)*
