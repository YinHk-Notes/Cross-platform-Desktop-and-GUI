# UI 

以下係用 Qt Designer 設計桌面 App UI 嘅完整對照表，按**畫面組件、用邊個 Template、點樣拆檔**同埋**設計重點**整理：

| UI 區域 / 功能 | Qt 對應元件 | Qt Designer Template | 點樣拆檔（`.ui`） | 設計重點 / 實戰貼士 |
| --- | --- | --- | --- | --- |
| **主視窗骨架** | `QMainWindow` | **Main Window** | 獨立 `main_window.ui` | 只放 Menu Bar、Toolbars、Status Bar 同中央容器，**唔好**將所有功能面板塞死喺入面。 |
| **頂部 / 側邊工具列** | `QToolBar` | 直接喺 Main Window 加 | 唔使分開（跟主視窗） | 放最常用嘅工具掣（例如：儲存、選取、縮放、Undo/Redo），盡量用 Icon 加 Tooltip。 |
| **中央核心工作區**（畫布 / 編輯區） | `centralWidget`（`QWidget` / `QOpenGLWidget` / `QGraphicsView`） | 內建或 **Widget** | 複雜嘅獨立做 `canvas_widget.ui` | 留喺正中央唔好整成 Dock；記得同外層用 Layout 鎖好，等佢跟視窗大細自動伸縮。 |
| **可停靠側邊面板**（Inspector / Property / Layers / Timeline） | `QDockWidget` + 內嵌 `QWidget` | **Widget** | 每個面板獨立一個 `.ui`（如 `inspector.ui`、`property.ui`） | 內容畫喺 `QWidget`，再用 `addDockWidget()` 掛入主視窗。支援拖曳、收合、甚至 `tabifyDockWidget()` 疊埋做分頁。 |
| **模態彈出視窗**（設定 / 匯出 / 確認） | `QDialog` | **Dialog with Buttons**（Bottom / Right） | 每個視窗獨立一個 `.ui`（如 `export_dialog.ui`） | 用 `.exec()` 彈出，用戶撳 OK/Cancel 決定完先返去主畫面；闊身視窗可以用 Buttons Right 慳高度。 |
| **非模態輔助視窗**（可同主畫面並排操作） | `QDialog` 或 `QWidget` | **Dialog without Buttons** 或 **Widget** | 獨立一個 `.ui` | 用 `.show()` 開啟；記住喺 Code 要用 `self.xxx_win` 留住 reference，唔好放喺 local variable 以免被回收。 |
| **自訂可重用小元件**（顏色選擇器 / 數值滑桿組） | `QWidget` | **Widget** | 獨立一個 `.ui` | 做成細元件，之後喺其他 `.ui` 透過 **Promote to...** 或者喺 Code 動態塞入去重用。 |
| **傳統多視窗工作區**（視窗入面仲有好多細視窗） | `QMdiArea` + `QMdiSubWindow` | **Widget**（當子視窗內容） | 內容獨立做 `.ui` | 現代單一編輯器比較少用；主要用喺舊式多文件並排工具。 |

### 3 個最重要嘅設計原則

1. **`.ui` 只管排版，唔管業務邏輯**：所有跨面板互動（例如 Inspector 揀咗物件 → 更新 Property 面板），都係由 `MainWindow` 透過 **Signal / Slot** 做中轉。
2. **全程用 Layout，唔好死定座標**：每個容器（包括 Main Window 嘅 `centralWidget`）都要套用 `QVBoxLayout` / `QHBoxLayout` / `QGridLayout`，確保唔同解像度同縮放視窗時唔會爆版。
3. **惰性載入（Lazy Create）**：非即時用到嘅 Dialog / 輔助視窗，撳掣先至 instantiate（`ExportDialog(self)`），啟動會快好多，記憶體亦都乾淨啲。
