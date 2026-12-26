## Tauri
Tauri是一個開源的軟體框架，使用者可以通過Web前端技術為Linux、macOS、Windows、Android和iOS建立跨平台的桌面和移動應用程式。該框架在技術上基於Rust後端和JavaScript前端，使用Tao、Wry等渲染庫在本地的WebView庫上執行。 Tauri比現有的類似框架更輕量級。

Tauri 2 喺成個架構入面唔係「遊戲引擎」、唔係「前端框架」、亦唔係「打包工具（Vite）」——佢嘅真正角色係 「原生作業系統外殼（Native OS Shell）＋ 安全橋樑（IPC Bridge）＋ 跨平台打包管線」。


Tauri 2（Tauri v2） 是一個用 Rust 驅動的超輕量級跨平台應用程式開發框架，能讓你用一套網頁前端程式碼（HTML、CSS、JavaScript），同時打包出桌面（Windows、macOS、Linux）及手機（iOS、Android）的原生應用程式。


### 點運作？（How it works）

Tauri 2 的運作架構主要分為前端介面層、後端核心層，以及連接兩者的通訊橋樑（IPC），具體運作方式可參考 Tauri 架構指南：
1. 前端介面層（System WebView）
	- 你可以自由使用任何主流前端框架（如 React、Vue、Svelte 或純 HTML/JS）來設計畫面。
	- Tauri 不會自己打包瀏覽器，而是透過底層庫 TAO 建立原生視窗，再用 WRY 直接借用作業系統自帶的網頁渲染器來顯示畫面：
		- Windows：WebView2
		- macOS / iOS：WKWebView
		- Linux：WebKitGTK
		- Android：Android System WebView
2. 後端核心層（Rust Core & 原生插件）
	- 應用程式的底層邏輯、檔案讀寫、系統托盤或硬體控制等重度工作，交由編譯成原生機器碼的 Rust 處理，效能極快。
	- 針對手機端的特定功能（如相機掃描、生物辨識、NFC），Tauri 2 支援透過外掛系統（Plugins）直接綁定 Swift（iOS） 和 Kotlin（Android） 的原生代碼。
3. 安全通訊橋樑（IPC 進程間通訊）
	- 出於安全考量，前端網頁運行在沙盒（Sandbox）環境中，無法直接存取電腦檔案或系統資源。
	- 當前端需要執行系統操作（例如儲存檔案）時，會透過 JavaScript 的 invoke() 函數發出請求。
	- 這個請求會經由 IPC（Inter-Process Communication）通道傳遞給 Rust 後端；Rust 驗證權限（Capabilities）通過後，才執行對應的 #[tauri::command] 函數，並把結果回傳給前端顯示。


### ref
https://v2.tauri.app/
