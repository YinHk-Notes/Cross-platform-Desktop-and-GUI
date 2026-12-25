# Qt for python

最權威係 Qt 官方嘅 Qt for Python 文件，入面有齊模組 API 參考同教學，另外亦有寫得比較易讀嘅第三方指南可以對照睇。

#### 主要文件入口

- Qt for Python Modules API：列齊 QtCore、QtGui、QtWidgets 同 QtOpenGL 等模組索引，查 class 方法同屬性最準。
- PySide6.QtWidgets 文件：針對桌面視窗、Layout、Dialog、Model/View 同自訂 widget 嘅詳細說明與教學連結。
- Python GUIs（PySide6 指南）：適合由淺入深睇 Signals/Slots、Layouts、Model/View、多執行緒同打包，比純 API 字典易消化。
- pytest-qt 文件：如果你想日後幫編輯器寫 UI／signal 測試，可以參考佢嘅 fixture 用法。

https://doc.qt.io/qtforpython-6/gettingstarted.html

#### 查文件時最慳時間嘅做法

- 先分模組再搜 class：視窗同 Dock 搵 QtWidgets，事件／DPI／影像搵 QtGui，訊號同計時器搵 QtCore。
- 留意版本與 Python 支援：PyPI 上 PySide6（例如 6.12.x 系列）已涵蓋 Python 3.10–3.15，但部分 C++ 轉譯例子仍會保留舊習慣，寫前核對返你環境嘅簽名。
- 直接用 PyCharm 睇 docstring：綁好 interpreter 後喺編輯器按 Ctrl+Q（或 hover）查常用方法，通常快過開瀏覽器逐頁搵。

### ref
https://www.qt.io/academy/course-catalog?q=python#getting-started-with-qt-for-python \
https://doc.qt.io/qt-6/gettingstarted.html \
https://www.pythonguis.com/tutorials/pyside6-first-steps-qt-designer/
