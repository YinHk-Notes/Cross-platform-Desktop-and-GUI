

日本出名嘅跨平台桌面軟件（尤其創作工具、引擎同通訊軟件）有一個好明顯嘅共通點：**絕大部分重度創作／商用工具都係「C++ 核心 + 跨平台 UI 框架（如 Qt / Java / 自研引擎）」**，而現代輕量工具先至轉向 Electron 或 Flutter。

以下列出幾款最具代表性嘅日本跨平台 Desktop App 及其 Tech Stack：

| 軟件名稱 | 開發商 | 類型 | 支援平台 | 核心 Tech Stack（語言 / UI 框架 / 底層） |
| --- | --- | --- | --- | --- |
| **Clip Studio Paint** | Celsys | 插畫／漫畫／動畫 | Win, macOS（+ iPad/iOS/Android） | **C++ / C** 核心引擎 + **Celsys 自研跨平台 UI** + OpenGL / DirectX / Metal + SQLite |
| **Live2D Cubism Editor** | Live2D Inc. | 2D 動態模型製作 | Win, macOS | **Java（JVM / Swing 擴展）** + **C++**（Cubism Core 運算庫）+ **OpenGL（JOGL）** |
| **MediBang Paint / FireAlpaca** | MediBang / PGN | 免費插畫／漫畫 | Win, macOS, Linux（+ 行動端） | **C++** + **Qt**（桌面版界面與筆刷引擎）+ OpenGL |
| **Pixel Composer / Aseprite 類日系工具（如 EDGE / GraphicsGale 生態延伸）** | — | 點陣圖／創作 | Win, macOS | 日系獨立工具多用 **C++ / C#** 搭 **OpenGL / SDL** 或 **GameMaker / Godot** 自繪介面 |
| **RPG Maker MZ / MV** | Gotcha Gotcha Games (Kadokawa) | 遊戲製作引擎編輯器 | Win, macOS | **C++**（編輯器底層與性能模組）+ **NW.js（Chromium + Node.js）**（運行環境與部分工具鏈） |
| **Pixel Game Maker MV** | Gotcha Gotcha Games | 2D 動作遊戲引擎 | Win（運行器跨平台） | **C++** + **Cocos2d-x** 引擎架構 + OpenGL |
| **VOICEVOX** | Hiroshiba（開源社群） | AI 語音合成（ずんだもん等） | Win, macOS, Linux | **TypeScript + Vue.js + Electron**（前端介面）+ **Python / C++ + ONNX Runtime**（語音推理引擎） |
| **VTube Studio** | DenchiSoft（日本市場極普及） | VTuber 面部捕捉 | Win, macOS（+ iOS/Android） | **C# + Unity**（跨平台渲染、Live2D SDK 整合與攝像頭追蹤） |
| **LINE（桌面版）** | LY Corporation | 即時通訊 | Win, macOS | **C++**（跨平台核心通訊與加密層）+ **Qt / 原生 UI**（macOS 部分採用 Swift/Objective-C 混合） |
| **Chatwork（桌面版）** | Kubell（前 Chatwork） | 企業通訊協作 | Win, macOS, Linux | **Electron + TypeScript / React**（Web 版包裝＋桌面通知／捷徑整合） |
| **Kibela / NotePM 類桌面客戶端** | 日系 SaaS 團隊 | 知識庫／筆記 | Win, macOS | **Electron** 或 **Tauri**（將日系 Web SaaS 封裝成桌面端） |

---

### 日本跨平台桌面開發嘅三個典型路線

1. **老牌創作與工業級軟件（Celsys、MediBang、Live2D）**：
* 好重視**低延遲筆壓、圖層記憶體管理同多端行為一致**，所以核心一定係 **C++**（Live2D 則用 Java 寫複雜時間軸同節點編輯器，核心變形演算法放喺 C++ Core），UI 唔會用 Electron，而係 **Qt、Java Swing/JOGL 或自研繪圖 UI**。


2. **遊戲編輯器與 VTuber 工具（RPG Maker、VTube Studio）**：
* 直接用 **Unity（C#）** 或 **NW.js / Electron** 借力現成嘅 2D/3D 渲染管線，方便支援用戶自寫 JS / C# 外掛。


3. **近年開源與 AI 工具（如 VOICEVOX）**：
* 採用「**Electron + Vue/React 做介面，後端掛 Python / C++ / ONNX Runtime**」嘅混合架構，因為 AI 模型推理用 Python/C++ 最快，而複雜音軌與參數調整介面用 Web 前端寫效率最高。
