# PyQt6 vs PySide6

**兩者都係建基於同一個 **Qt 6** C++ 框架嘅 Python 綁定，API 幾乎一樣，並唔存在「邊個已經淘汰」嘅問題；真正嘅分別主要喺 **授權條款（License）、官方地位、同埋少數工具／生態細節**。

### PyQt6 vs PySide6 核心對比

| 比較項目 | PyQt6 | PySide6 |
| --- | --- | --- |
| **維護方** | Riverbank Computing（第三方） | The Qt Company（Qt 官方） |
| **授權條款** | **GPL v3** 或商業授權 | **LGPL v3**（另有商業授權） |
| **閉源／商用友善度** | 較嚴格（唔買商業授權就唔可以閉源分發） | 相對友善（LGPL 允許動態連結作閉源／商業分發，需遵守 LGPL 義務） |
| **`.ui` 載入／編譯** | `pyuic6`、`uic.loadUi()` | `pyside6-uic`、`QUiLoader` |
| **`.qrc` 資源編譯** | 較少依賴傳統 `pyrcc6` | `pyside6-rcc`（輸出 `*_rc.py`） |
| **跟進 Qt 6 速度** | 緊貼（有時略遲少少或同步） | 官方同步，通常第一時間跟新模組 |

### 為什麼好多人會覺得 PyQt6 似「舊世代」？

1. **歷史包袱同教學多**：以前 PyQt4 / PyQt5 喺 Python 社群普及得好早，網上大量舊文、StackOverflow 答案都寫 `from PyQt5...` 或 `PyQt6`，令新手誤以為 PyQt 係舊派。
2. **官方重心轉移**：自 Qt 5/6 起，Qt 官方大力推 **Qt for Python（PySide6）**，文件同官方範例都以 PySide6 為主。

### 寫法上差幾遠？（其實好似）

```python
# PySide6
from PySide6.QtCore import Qt
from PySide6.QtWidgets import QApplication

# PyQt6
from PyQt6.QtCore import Qt
from PyQt6.QtWidgets import QApplication

```

除咗 `Qt.GlobalColor.transparent`、`QAction` 位置（Qt 6 兩者都放喺 `QtGui`）、同埋部分 signal/slot 語法細節之外，大部份元件名同邏輯都可以對住搬。

