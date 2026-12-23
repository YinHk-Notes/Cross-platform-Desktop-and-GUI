# Qt

Qt 官方原生支援兩大類語言：**C++** 同 **Python**（透過 Qt for Python / PySide6），另外配合聲明式介面語言 **QML / JavaScript** 做現代動畫介面；至於其他主流語言，就要靠官方或社群維護嘅語言綁定（Bindings）。

### 1. 官方一級支援（Qt 原生）

- **C++**：Qt 嘅核心母語，效能最高、API 最齊全、文件最完整，適合重型桌面軟體（例如 Blender/Maya 插件生態以外嘅專業 CAD、DCC 工具）。
- **Python（PySide6 / Qt for Python)**：Qt 官方維護嘅 Python 綁定，直接調用底層 C++ 引擎，開發速度快、生態豐富，亦即係你而家整 `rig animation tool` 用緊嘅路線。
- **QML + JavaScript**：Qt 專為流暢動效、觸控與現代化 UI 設計嘅聲明式語言（通常搭配 C++ 或 Python 做底層邏輯）。

### 2. 常見第三方／社群語言綁定（Bindings）

如果想用其他語言寫 Qt，市面上都有成熟度唔同嘅橋接庫：

- **C# / .NET**：`Qml.Net`、`QtSharp`
- **Rust**：`cxx-qt`（KDAB 維護，目前 Rust 接 Qt 最主流方案）、`ritual`
- **Go**：`therecipe/qt`、`go-qt5` / `mappu/miqt`
- **Java / Kotlin**：`Qt Jambi`
- **Ruby / Lua / Haskell**：各有社群維護嘅綁定，但更新速度通常落後於官方 Qt 版本。

