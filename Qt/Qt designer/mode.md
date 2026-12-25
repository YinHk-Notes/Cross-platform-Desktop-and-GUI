# Mode
喺 **Qt Designer** 入面，頂部工具列／`Edit` 選單嗰幾個 **Mode（編輯模式）**，主要係用來切換你喺畫布上做緊邊類操作（快捷鍵一般係 `F3`–`F6`）：

| 模式 | 快捷鍵 | 主要用途 | 你而家整 UI 時最常用嘅情境 |
| --- | --- | --- | --- |
| **Edit Widgets** | `F3` | 擺位、揀元件、改大小、套用 Layout、編輯 Menu Bar / `Type Here` | 平時絕大部分時間都留喺呢度；如果 `Type Here` 卡住，有時切去第 4 個模式再切返嚟會順手啲 |
| **Edit Signals/Slots** | `F4` | 用滑鼠喺畫布直接拉線連 `signal` → `slot` | 簡單原型測試時用；正式專案（尤其 PySide6）多數留返喺 Python 寫 `.connect()` |
| **Edit Buddies** | `F5` | 將 `QLabel` 同輸入元件（例如 `QLineEdit`）配對，撳快捷鍵時跳去對應輸入框 | 表單／設定視窗先需要，Menu 結構唔會用到 |
| **Edit Tab Order** | `F6` | 設定 `Tab` 鍵喺表單元件之間跳轉嘅順序 | 對話框或輸入頁先會用 |

### 實戰建議

* **返返去 `Edit Widgets`（`F3`）**：如果你之前喺其他 mode 撳過，切返 `F3` 先會恢復正常拖放同選單編輯。
* **避開畫布拉線陷阱**：`Edit Signals/Slots`（`F4`）喺複雜介面好易令你以為撳緊元件但其實係拉緊線；寫 PySide6 桌面工具時，UI 檔專心放結構同 `objectName`，signal/slot 同 `QActionGroup` 放喺 Python 會易維護好多。
