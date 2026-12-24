# Qt desiigner

**Qt Designer** 係 Qt 框架嘅**視覺化介面（GUI）拖拉設計工具**，主要用嚟畫 Widgets 介面（`QMainWindow`、`QDialog`、`QWidget`、按鈕、輸入框、表格、Layout 等），並儲存成 **`.ui`（XML 格式）** 檔案。

佢嘅核心定位係「畫面同邏輯分離」：你唔使靠人手寫幾百行排版座標去估掣放喺邊，畫完介面之後再喺 C++、PySide6 或 PyQt 駁入業務邏輯。

Qt python 用pyside6 designer tool

## 核心功能與介面分區

* **Widget Box（元件箱）**：拖拉 Layout（Horizontal/Vertical/Grid/Form）、Spacer、Button、Input、Container 同 Model-Based View。
* **Form / Canvas（畫布）**：即時預覽視窗比例、縮放同排版結構。
* **Object Inspector（物件樹）**：睇清楚父子階層同每個元件嘅 `objectName`（程式碼會靠呢個名搵元件）。
* **Property Editor（屬性編輯器）**：改文字、字型、大小策略（Size Policy）、Tab 順序同 Qt Style Sheet（QSS）。
* **Signals & Slots Editor / Action Editor**：設定基本訊號槽連線或 Menu/Toolbar 動作。



## 喺 Python（PySide6 / PyQt）點用？

一般有兩種載入 `.ui` 嘅路線：

1. **Runtime 動態載入（開發時最快）**
改完 `.ui` 存檔即刻見到效果，唔使每次重新轉檔；缺點係部署時要跟埋 `.ui` 檔，亦少咗靜態型別提示。
2. **預先編譯成 Python 檔（例如 `uic`）**
將 `.ui` 轉做 `ui_*.py`，再由自己嘅 `MainWindow` 類別繼承或組合；方便 IDE 做 autocomplete 同型別檢查。


## 優點同邊界

| 適合用 Qt Designer | 唔太適合／要額外補救 |
| --- | --- |
| 表單、工具列、設定頁、對話框、面板排版 | 高度動態生成嘅元件（例如按資料即時增減複雜子視窗） |
| 團隊分工（有人專責版面、有人寫邏輯） | 自訂 OpenGL/Vulkan 渲染畫布（通常只用 `QOpenGLWidget` 當容器，入面自己畫） |
| 快速驗證版面同 Layout 伸縮行為 | 現代 QML/Qt Quick 動畫介面（呢邊多數用 Qt Design Studio 或 QML） |

### 常見踩坑

* **唔用 Layout 就放掣**：視窗一拉大就會走位或重疊；通常要先排好 Layout 再調 Spacer／Size Policy。
* **直接改編譯出嚟嘅 `ui_*.py`**：下次重新產生會被覆蓋，正確做法係寫獨立 controller／wrapper 去包住佢。
* **Qt Designer 唔係完整 IDE**：佢管唔到 Git、除錯、打包或完整專案建置，通常會配合 Qt Creator、PyCharm 或 VS Code 一齊用。


## ref
https://doc.qt.io/qtforpython-6/tools/pyside-designer.html \
https://doc.qt.io/qt-6/qtdesigner-manual.html \
https://ithelp.ithome.com.tw/m/articles/10289916 \
https://realpython.com/qt-designer-python/

