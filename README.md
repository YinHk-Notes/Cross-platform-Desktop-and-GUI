## Cross-platform Desktop and GUI development

### 主流嘅桌面端 Framework
| **分類** | **Framework / Toolkit** | **語言／前端搭配** | **支援平台** | **打包／渲染機制** | **定位與常見用途** |
| --- | --- | --- | --- | --- | --- |
| **Web 包裝／混合** | **Electron** | JS/TS + HTML/CSS（React/Vue/Svelte） | Win, macOS, Linux | 內嵌 Chromium + Node.js | 生態最成熟、外掛多、開發快；體積與記憶體開銷較大 |
| **Web 包裝／混合** | **Tauri (v2)** | Rust 後端 + JS/TS 前端 | Win, macOS, Linux（+ 行動端） | 系統 WebView + 原生 IPC | 體積細、省資源、權限邊界嚴謹；需處理各系統 WebView 差異 |
| **Web 包裝／混合** | **Wails** | Go 後端 + JS/TS 前端 | Win, macOS, Linux | 系統 WebView + Go 單一執行檔 | 適合 Go 團隊做工具類桌面 App，比 Electron 輕量 |
| **Web 包裝／混合** | **Neutralinojs** | JS/TS + HTML/CSS | Win, macOS, Linux | 系統 WebView（無內建 Node） | 超輕量 Launcher、Tray 工具、Kiosk 介面 |
| **Web 包裝／混合** | **Electrobun** | TypeScript | Win, macOS, Linux | 新世代 TS 桌面運行時 | 追求更細打包與更快啟動嘅 TS 桌面路線 |
| **自繪跨平台 UI** | **Flutter Desktop** | Dart | Win, macOS, Linux（+ 手機/Web） | Skia / Impeller 自繪引擎 | 手機＋桌面共用 UI、動畫流暢；原生桌面細節需微調 |
| **自繪跨平台 UI** | **Compose Multiplatform** | Kotlin | Win, macOS, Linux（+ Android/iOS） | Skia 宣告式 UI | Android 生態轉桌面最順手，工具與資料介面為主 |
| **自繪跨平台 UI** | **Avalonia UI** | C# / .NET（XAML） | Win, macOS, Linux | 自繪渲染引擎 | .NET 陣營跨平台首選，Linux 支援度比 MAUI 完整 |
| **原生／工業級跨平台** | **Qt (Qt 6 / QML / PySide6)** | C++ / Python | Win, macOS, Linux（+ 嵌入式） | Widgets / QML 原生繪製 | 工業、CAD、影音、高穩定度軟體；需留意授權條款 |
| **原生／工業級跨平台** | **wxWidgets** | C++ / Python (wxPython) | Win, macOS, Linux | 呼叫各平台原生控制項 | 老牌開源桌面工具，傳統介面與檔案工具常見 |
| **原生／工業級跨平台** | **GTK (gtkmm / PyGObject)** | C / C++ / Rust / Python | Linux 為主（兼顧 Win/macOS） | Cairo / GSK 渲染 | GNOME 與 Linux 桌面生態核心，開源授權友善 |
| **Rust 原生 UI** | **iced** | Rust | Win, macOS, Linux | Elm 架構 + wgpu / 渲染後端 | 純 Rust 桌面 UI 候選，適合新專案與工具介面 |
| **Rust 原生 UI** | **GPUI** | Rust | Win, macOS, Linux | GPU 加速混合渲染 | 編輯器級高幀率互動（如 Zed 路線） |
| **Go 原生 UI** | **Fyne** | Go | Win, macOS, Linux（+ 行動端） | 自繪 Material 風格元件 | Go 單一執行檔跨平台小工具 |
| **微軟生態** | **WPF** | C# / .NET（XAML） | Windows | DirectX / WPF 管線 | 企業內網 ERP、傳統重表單系統維護與升級 |
| **微軟生態** | **WinUI 3** | C# / C++（XAML） | Windows | Windows App SDK / Fluent | 現代 Windows 原生外觀與最新系統 API 整合 |
| **微軟生態** | **.NET MAUI** | C# / .NET（XAML / Blazor Hybrid） | Win, macOS（+ iOS/Android） | 各平台原生控制項封裝 | 跨手機＋桌面的 .NET 方案；Linux 並非主力 |
| **Apple 生態** | **SwiftUI / AppKit** | Swift | macOS（可搭 iPadOS/iOS） | Metal / Core Animation | 最佳電池、動畫與系統質感，但只限 Apple 平台 |
| **即時模式／GPU 工具** | **Dear ImGui** | C++（另有 Dear PyGui 等綁定） | Win, macOS, Linux | GPU Immediate-mode 繪製 | 遊戲編輯器、Profiler、除錯面板、音訊／硬體控制臺 |
| **Python 腳本／原型** | **Tkinter / CustomTkinter / Toga** | Python | Win, macOS, Linux | 系統 Tk 或原生橋接（BeeWare） | 內部腳本、教學作業、快速 PoC；大型商業產品較少用 |

### Python 常用嘅 Desktop Framework
以下用一表整理 Python 常用嘅 Desktop Framework 同埋完整 Tech Stack：

| 類型／定位 | Framework / Toolkit | 渲染／UI 機制 | 支援平台 | 特點與取捨 |
| --- | --- | --- | --- | --- |
| **工業級／完整 GUI** | **PySide6** / **PyQt6** | Qt 6 綁定（Widgets + QML） | Win, macOS, Linux | 功能最齊、圖表／多視窗／MVC 最成熟；**PySide6** 係官方 LGPL 較友善，**PyQt6** 需留意 GPL／商業授權 |
| **現代輕量美化** | **CustomTkinter** | 基於 Tkinter 自繪現代元件 | Win, macOS, Linux | 上手極快、暗色模式靚，適合小工具；複雜排版與效能有限 |
| **標準庫零依賴** | **Tkinter** | 系統內建 Tk | Win, macOS, Linux | 唔使裝第三方庫、教學／腳本最方便；原生外觀較舊 |
| **原生跨平台（新世代）** | **Toga**（BeeWare） | 橋接各平台原生控制項 | Win, macOS, Linux（+ iOS/Android） | 追求原生外觀與多端；生態同成熟度仍不及 Qt |
| **Web UI 混合** | **pywebview** / **Eel** / **NiceGUI** | 系統 WebView 或本機 Web 服務包裝 | Win, macOS, Linux | 用 HTML/CSS/JS 寫介面、Python 處理邏輯；**pywebview** 較貼近桌面視窗，**NiceGUI** 偏 Dashboard／儀表板 |
| **節點／數據／AI 介面** | **Dear PyGui** | GPU 即時模式（基於 Dear ImGui） | Win, macOS, Linux | 繪圖與控制面板幀率高，適合監控、工具、原型；唔係傳統文件型 App |
| **老牌原生包裝** | **wxPython** | wxWidgets 綁定 | Win, macOS, Linux | 傳統桌面控制項完整，但近年社群活躍度較低 |

