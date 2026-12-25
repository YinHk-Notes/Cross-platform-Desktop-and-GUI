要將多個 `.ui`（例如 `main_window.ui`、多個 `QDialog`、Dock/Inspector `QWidget`）真正 **combine / connect** 成一套可運作嘅 PySide6 程式，重點係用 **Build 腳本先轉成 `ui_*.py` + `resources_rc.py`**，再喺 Python 用 **Controller / Coordinator** 串連所有視窗、Menu、Mode 同 Signal/Slot。

### 1. 一次過編譯晒所有 `.ui` 同 `.qrc`（確保 `resources_rc` 搵得到）

先用 `pyside6-rcc` 編譯資源，再用 `pyside6-uic` 逐個轉 `.ui`：

```bash
pyside6-rcc resources.qrc -o resources_rc.py
pyside6-uic main_window.ui -o ui_main_window.py
pyside6-uic export_dialog.ui -o ui_export_dialog.py
pyside6-uic settings_dialog.ui -o ui_settings_dialog.py

```

* **注意 import 路徑**：如果 `ui_main_window.py` 入面寫 `import resources_rc`，而你將檔案放喺子資料夾（例如 `ui/generated/`），建議喺 build 腳本度統一用 `--from-imports` 或放喺同一個 package 層級，避免 `ModuleNotFoundError`。
* **驗證**：直接行 `python -c "import ui_main_window, resources_rc"`，冇報錯即代表資源同 UI 編譯成功。

### 2. 三層接駁法（UI 檔 → View 包裝 → App Controller）

唔好喺 `MainWindow` 直接 `new` 晒所有邏輯，亦唔好改 `ui_*.py`；改用 **Hub / Coordinator** 集中接駁：

```text
[resources.qrc] ──pyside6-rcc──► resources_rc.py
[*.ui]          ──pyside6-uic──► ui_*.py
                                     │
                 ┌───────────────────┼───────────────────┐
                 ▼                   ▼                   ▼
         MainWindow (QMain)  ExportDialog (QDlg)  InspectorDock (QWidget)
                 │                   │                   │
                 └───────────────────┼───────────────────┘
                                     ▼
                         AppController (Signal/Slot Hub)
                                     │
                                     ▼
                         RigState / ExportService

```

#### A. 每個 `.ui` 各自包成一個薄 Class

* **Dock / 子面板（`.ui` 根節點係 `QWidget`）**：負責顯示屬性或發射 `value_changed(dict)`。
* **Dialog（`.ui` 根節點係 `QDialog`）**：負責 `exec()` 彈窗、驗證輸入、回傳設定值。
* **MainWindow（`.ui` 根節點係 `QMainWindow`）**：掛載 `menu_Tool`、`Transform`（Move / Rotate / Scale / Rect）、`QActionGroup` 同 Dock/StatusBar。

#### B. 用 `AppController` 將佢哋 Connect 埋一齊

```python
from PySide6.QtCore import QObject, Signal
from PySide6.QtGui import QActionGroup
from PySide6.QtWidgets import QDockWidget, QMainWindow

from ui_export_dialog import Ui_ExportDialog
from ui_main_window import Ui_MainWindow
from ui_settings_dialog import Ui_SettingsDialog
from PySide6.QtWidgets import QDialog


class ExportDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.ui = Ui_ExportDialog()
        self.ui.setupUi(self)


class SettingsDialog(QDialog):
    theme_selected = Signal(str)

    def __init__(self, parent=None):
        super().__init__(parent)
        self.ui = Ui_SettingsDialog()
        self.ui.setupUi(self)
        self.ui.combo_theme.currentTextChanged.connect(self.theme_selected.emit)


class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.ui = Ui_MainWindow()
        self.ui.setupUi(self)
        self._setup_transform_group()

    def _setup_transform_group(self):
        self.transform_group = QActionGroup(self)
        self.transform_group.setExclusive(True)
        for name in (
            "action_Transform_Move",
            "action_Transform_Rotate",
            "action_Transform_Scale",
            "action_Transform_Rect",
        ):
            action = getattr(self.ui, name)
            action.setCheckable(True)
            self.transform_group.addAction(action)
        self.ui.action_Transform_Move.setChecked(True)


class AppController(QObject):
    def __init__(self, main_window: MainWindow):
        super().__init__(main_window)
        self.mw = main_window
        self.settings_dlg: SettingsDialog | None = None

        # 1. Menu / Action -> 模式或視窗
        self.mw.transform_group.triggered.connect(self._on_transform_mode)
        self.mw.ui.action_Export.triggered.connect(self.open_export)
        self.mw.ui.action_Settings.triggered.connect(self.open_settings)

        # 2. 如果有 Dock Widget（由另一個 .ui 載入），喺度掛入 MainWindow
        # dock = QDockWidget("Inspector", self.mw)
        # dock.setWidget(inspector_widget)
        # self.mw.addDockWidget(Qt.DockWidgetArea.RightDockWidgetArea, dock)

    def _on_transform_mode(self, action):
        mode = action.objectName().removeprefix("action_Transform_").lower()
        self.mw.statusBar().showMessage(f"Tool: {mode}")

    def open_export(self):
        dlg = ExportDialog(self.mw)
        if dlg.exec():
            # 讀 dlg.ui.* 數值並交畀匯出函式
            pass

    def open_settings(self):
        if self.settings_dlg is None:
            self.settings_dlg = SettingsDialog(self.mw)
            self.settings_dlg.theme_selected.connect(self.apply_theme)
        self.settings_dlg.show()
        self.settings_dlg.raise_()

    def apply_theme(self, theme: str):
        # 同時更新 QSS 同所有已建立視窗嘅 Icon 色
        pass

```

### 3. 常見卡位排查（Connect 唔到多數係呢 3 樣）

1. **`objectName` 對唔上**：Qt Designer 改完名但未重跑 `pyside6-uic`，`getattr(self.ui, ...)` 會拋 `AttributeError`；改完 `.ui` 一定要先重新編譯。
2. **Dialog 冇設 `parent` 或未保留參考**：非模態 Dialog（`show()`）唔掛喺 `self` / `AppController` 會被 Python GC 回收或彈完即閃；Modal Dialog 用 `exec()` 最穩。
3. **跨視窗狀態亂改 Widget**：唔好喺 `ExportDialog` 入面直接 `self.parent().ui.menubar...` 改主畫面；改用 `Signal` 通知 `AppController`，由佢統一更新 `MainWindow` 同其他面板。

* **驗證**：啟動程式後，依次測試 (a) `Tool -> Transform` 4 個選項單選互斥、(b) `action_Export` 開啟並關閉 `ExportDialog`、(c) `action_Settings` 切換主題後狀態列／視窗同步更新。
