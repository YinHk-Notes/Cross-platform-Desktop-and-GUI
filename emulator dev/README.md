# Emulator dev

市面上絕大多數主流、效能要求高嘅模擬器都係用 **C++**（尤其 C++17 / C++20）開發，其次係 **C**（偏重復古主機同 libretro core），近年亦有一批新世代專案轉用 **Rust** 或 **C#**。

以下按主流模擬器實際使用嘅技術棧分類整理：


### 1. 主流模擬器實際 Tech Stack 一覽

| 模擬器 | 目標平台 | 核心語言 | UI / 視窗 / 輸入 | 圖形後端 / 重點技術 |
| --- | --- | --- | --- | --- |
| **Dolphin** | GameCube / Wii | **C++** | Qt6 (桌面) / SDL | Vulkan, Direct3D 11/12, OpenGL, Metal；自研 PowerPC JIT |
| **PCSX2** | PlayStation 2 | **C++** | Qt6 / SDL | Vulkan, D3D11/12, OpenGL, Metal；自研 Emotion Engine / VU JIT |
| **RPCS3** | PlayStation 3 | **C++** | Qt6 | Vulkan, OpenGL；LLVM + 自研 SPU/PPU Recompiler |
| **Ryujinx** | Nintendo Switch | **C# (.NET)** | Avalonia UI / SDL | Vulkan, OpenGL；自研 ARMeilleure JIT |
| **Citra / Azahar** | Nintendo 3DS | **C++** | Qt6 / SDL | Vulkan, OpenGL；Dynarmic (ARM JIT) |
| **PPSSPP** | PSP | **C++** | 自研 UI / Qt / SDL | Vulkan, D3D11, OpenGL；自研 MIPS JIT |
| **DuckStation** | PlayStation 1 | **C++** | Qt6 / Dear ImGui / SDL | Vulkan, D3D11/12, OpenGL；高精準度 PGXP |
| **mGBA** | Game Boy Advance | **C / C++** | Qt / SDL / Libretro | OpenGL / Software renderer |
| **ares / higan** | 多平台復古主機 | **C++** | 自研跨平台 UI 層 (hiro) | OpenGL / Vulkan / Metal；著重 Cycle-accurate |
| **SameBoy** | Game Boy / GBC | **C** | Cocoa (macOS) / SDL | OpenGL / Metal；極高精準度 |
| **MAME** | 街機 / 舊電腦 | **C++** | 自研 OSD / BGFX / SDL | BGFX, OpenGL, D3D；龐大裝置與 CPU 核心庫 |
| **SkyEmu / Ares-like 新專案** | GBA / NDS / 復古 | **C / Rust** | Dear ImGui / SDL / eframe | OpenGL / Vulkan / WebAssembly (Wasm) |



### 2. 市面設計模式嘅幾個明顯趨勢

1. **核心同前端分離（Core vs. Frontend）**
* 幾乎所有成熟專案都會將「模擬核心（CPU、記憶體匯流排、PPU/GPU、APU）」寫成獨立 library，唔綁死特定 OS API。
* 好處係可以同時輸出 **桌面獨立版**（配 Qt6 或 Dear ImGui）、**Libretro Core**（直接接入 RetroArch），甚至編譯成 **WebAssembly** 喺瀏覽器行。


2. **UI 框架兩大陣營**
* **完整桌面體驗（設定多、金手指、控制器映射）**：**Qt6** 幾乎壟斷咗 Dolphin、PCSX2、RPCS3、DuckStation、mGBA。
* **輕量 / 開發者導向 / 跨平台（含網頁與掌機）**：**SDL2/3 + Dear ImGui** 越嚟越多新專案採用，因為打包細、渲染快、寫除錯視窗極方便。


3. **圖形 API 標準化**
* 現代 3D 主機模擬器基本全部以 **Vulkan** 作為主力高效能後端，再保留 **OpenGL** 做舊硬件相容（macOS 則透過 **MoltenVK** 轉 Metal，或直接寫原生 Metal）。


4. **語言生態變化**
* **C++ 依然佔 80% 以上**：主要因為現成成熟嘅 ARM/x86 JIT 庫（例如 *Dynarmic*、*xbyak*）同幾十年累積嘅模擬器參考碼都係 C++。
* **C# 與 Rust 證明可行**：Ryujinx 證明咗現代 .NET 嘅 AOT/JIT 同 SIMD 足以應付 Switch 級別模擬；而 Rust 則喺 GB/GBA/NDS/PS1 等新專案好受歡迎，特別適合想同時編譯去桌面同 WebAssembly 嘅作者。



如果你有心目中想參考或研究嘅特定主機世代，我可以再拆解嗰個世代最常見嘅架構陷阱（例如時序同步、MMU 模擬或者 JIT 設計）。
