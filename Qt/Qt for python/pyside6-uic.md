# `pyside6-uic`

**`pyside6-uic`**（User Interface Compiler）係 **PySide6** 內建嘅命令列工具，專門用來將你喺 **Qt Designer** 儲存嘅 **`.ui` 檔（XML 格式）** 編譯（轉換）成可以直接喺 Python `import` 同執行嘅 **`.py` 程式碼**。

### 1. 佢喺你個專案入面做緊咩？

1. **讀入 `.ui`**：讀取你在 Qt Designer 排好嘅介面結構（例如 `MainWindow`、`menu_Tool`、`Transform` 子選單、`action_Transform_Move` 呢啲元件同屬性）。
2. **輸出 `.py`**：生成一個標準 Python 檔（通常命名做 `ui_main_window.py`），入面包含一個 `Ui_MainWindow` class 同一個 `setupUi()` 方法，負責用 PySide6 程式碼將成個畫面同選單建立出嚟。
3. **配合 `pyside6-rcc`**：如果 `.ui` 入面有用到你整好嘅 `resources.qrc` 圖示，`pyside6-uic` 生成嘅程式碼會自動幫你 `import resources_rc`（只要檔名同路徑對應到，啲 icon 就會自動載入）。

### 2. 點樣用？

喺 Terminal（確保已經啟動你個虛擬環境 / Anaconda）執行：

```bash
pyside6-uic main_window.ui -o ui_main_window.py

```

* `main_window.ui`：你喺 Qt Designer 存檔嘅設計檔。
* `-o ui_main_window.py`：指定輸出嘅 Python 檔名。

### 3. 點樣喺主程式接駁？

你唔應該直接改 `ui_main_window.py`（因為每次改完 `.ui` 再重行 `pyside6-uic` 都會覆寫晒佢），而係喺你自己嘅 `main_window.py` 入面 `import` 佢：

```python
from PySide6.QtWidgets import QMainWindow
from ui_main_window import Ui_MainWindow

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.ui = Ui_MainWindow()
        self.ui.setupUi(self)  # 呢行就會建立晒你在 Qt Designer 擺好嘅 UI

        # 之後嘅邏輯（例如 QActionGroup、動態改 icon 顏色）全部寫喺呢度
        self.ui.action_Transform_Move.triggered.connect(self.on_move_clicked)

    def on_move_clicked(self):
        print("Move mode")

```

### 4. 用 `pyside6-uic` 嘅好處

* **有 IDE 自動補全**：因為佢係實體 `.py` 檔，喺 PyCharm 打 `self.ui.` 會即刻彈出 `action_Transform_Move`、`menu_Tool` 等屬性提示，唔怕打錯字（比直接喺程式 runtime 用 `QUiLoader` 讀 `.ui` 更適合中大型專案）。
* **啟動快、易打包**：將來用 PyInstaller 等工具打包成 `.exe` 時，唔使額外煩惱點樣將 `.ui` 檔跟住打包。
