這門課程的核心價值在於將計算機系統的垂直整合（Vertical Integration）徹底具象化：從高階語言的抽象語意，透過多層級的編譯、轉譯與指令解碼，最終落地為數位電路的物理狀態切換。

以下從高階軟體到底層硬體，完整剖析各層級的**核心演算法、資料結構、硬體架構與跨層介面**：

| 層級 | 核心抽象 (Abstraction) | 關鍵演算法 / 資料結構 / 電路 | 銜接下一層的關鍵介面 |
| --- | --- | --- | --- |
| **1. OS + Compiler** | 物件導向語言、系統服務 | 遞迴下降剖析、符號表、Free-list 堆積管理 | 程式碼生成 (Code Gen) → VM 碼 |
| **2. Virtual Machine** | 跨平台堆疊機架構 | 虛擬記憶體區段、堆疊幀 (Stack Frame) | VM 轉譯器 → 特定平台組合語言 |
| **3. Machine (ISA)** | 指令集架構、記憶體空間 | 兩階段組譯器、哈佛架構、記憶體映射 I/O | 指令解碼 (Decode) → 控制訊號 |
| **4. Microarchitecture** | 指令週期、計算與暫存 | 二補數 ALU、階層式 RAM 解碼樹、PC 邏輯 | 組合邏輯 + 循序邏輯電路 |
| **5. Logic Gates** | 布林代數、離散時間狀態 | NAND 完備性、漣波進位加法器、DFF 回授 | 物理電晶體與時脈電位切換 |

---

### 1. 高階軟體層：OS + Compiler（作業系統與編譯器）

這一層解決「如何將人類的邏輯結構化」以及「如何有效率地管理底層硬體資源」。

* **編譯器前端（Syntax Analysis）：**
* **詞法分析（Tokenizer）：** 透過有限狀態機（DFA）或正規表達式，過濾空白與註解，將原始碼字元流切分為具備語意標籤的 Token（關鍵字、識別字、常數、符號）。
* **語法剖析（Parser）：** 採用**遞迴下降剖析（Recursive Descent Parsing / LL(k)）**，依據上下文無關文法（CFG）驗證語法合法性，並建構出語法樹（Parse Tree / AST）。


* **編譯器後端（Code Generation）：**
* **符號表（Symbol Table）：** 維護巢狀作用域（Class-level 的 `static`/`field` 與 Subroutine-level 的 `argument`/`local`），記錄每個變數的名稱、型別、種類與連續索引值（Running Index）。
* **語意轉換：** 透過後序走訪（Post-order Traversal）將中序表達式轉為堆疊運算；為 `if/while` 動態生成唯一跳躍標籤；處理物件導向的方法呼叫（Method Dispatch）時，隱式將物件基底位址 `this` 作為 `argument 0` 傳入，並透過 `Memory.alloc` 在堆積（Heap）配置物件空間。


* **作業系統（OS 核心演算法）：**
* **記憶體管理（Heap Management）：** 維護空閒鏈結串列（Free-list），實作 `alloc`（使用 First-fit 或 Best-fit 策略尋找區塊並切割）與 `deAlloc`（回收區塊並處理碎片合併）。
* **基礎運算與繪圖：** 在沒有硬體乘除法器的情況下，透過位元移位（Bit-shifting）實作 $O(n)$ 乘法與除法，並用二分搜尋法實作開根號；繪圖庫則透過點陣字型與 Bresenham 演算法直接操作顯存位元。



---

### 2. 虛擬機器層：VM（Virtual Machine）

採用兩階段編譯（Two-tier Compilation）的樞紐，將高階語言與實體硬體解耦。

* **堆疊機架構（Stack Machine）：** 所有算術與邏輯指令（`add`, `sub`, `neg`, `eq`, `gt`, `lt`, `and`, `or`, `not`）皆隱式操作堆疊指標（`SP`）頂端的數值，徹底消除對特定 CPU 暫存器數量的依賴。
* **八大虛擬記憶體區段（Memory Segments）：** 將邏輯資料歸類為 `local`、`argument`、`this`、`that`、`constant`、`static`、`pointer` 與 `temp`，並由底層映射至實體 RAM 的特定基底位址（如 `LCL`, `ARG`, `THIS`, `THAT` 指標）。
* **函式呼叫協定與堆疊幀（Call Stack Protocol）：**
* **呼叫（`call f n`）：** 將呼叫端（Caller）的狀態依序壓入堆疊保存（`return-address`、`LCL`、`ARG`、`THIS`、`THAT`），重新計算被呼叫端（Callee）的 `ARG = SP - 5 - n` 與 `LCL = SP`，最後跳轉執行。
* **回傳（`return`）：** 暫存當前 `LCL` 為 `endFrame` 並取出 `retAddr`，將回傳值覆寫至呼叫端的 `ARG 0`（成為呼叫端的新堆疊頂端），重置 `SP = ARG + 1`，依序還原呼叫端的指標後跳回 `retAddr`。


* **開機引導碼（Bootstrap Code）：** 系統啟動時將 `SP` 初始化至特定位址（如 `256`），並強制發起對 `Sys.init` 的呼叫。

---

### 3. 實體機器層：Machine（ISA、Assembler 與系統架構）

軟硬體的分水嶺，定義了軟體能對硬體下達的精確契約——**指令集架構（ISA）**。

* **系統架構：** 採用**哈佛架構（Harvard Architecture）**（指令記憶體 ROM 與資料記憶體 RAM 分離，可同時讀取指令與存取資料），透過位址匯流排、資料匯流排與控制匯流排連接 CPU 與周邊。
* **指令編碼（Instruction Encoding）：**
* **A-Instruction（定址指令，MSB=0）：** 將 15 位元常數或記憶體位址載入 `A` 暫存器。
* **C-Instruction（運算指令，MSB=1）：** 透過固定位元欄位（`111 a cccccc ddd jjj`）同時控制 ALU 運算模式（`a`, `c`）、結果寫入目標（`d`：A/D/M）與條件跳躍判斷（`j`）。


* **兩階段組譯器（Two-Pass Assembler）：**
* **第一階段：** 掃描組合語言，忽略註解與空白，計算真實 ROM 位址，將所有 `(LABEL)` 偽指令記錄進符號表。
* **第二階段：** 解析預定義符號（如 `R0-R15`, `SCREEN`, `KBD`），為新出現的 `@variable` 依序分配靜態 RAM 位址（從 16 開始），最後將助記符一對一查表轉換為 16 位元二進位機器碼。


* **記憶體映射 I/O（Memory-Mapped I/O）：** 螢幕與鍵盤不需專用 I/O 指令，而是直接映射至 RAM 的特定位址區段；寫入螢幕緩衝區（Screen Buffer）的每一個位元直接對應實體像素的亮滅，讀取鍵盤暫存器即可取得當前按鍵的掃描碼（Scan Code）。

---

### 4. 微架構層：Microarchitecture（CPU 核心、暫存器與主記憶體）

將二進位機器碼轉化為具體的資料路徑（Datapath）與控制路徑（Control Path）。

* **指令週期（Fetch-Decode-Execute）：** 程式計數器（PC）輸出位址至 ROM 讀取指令；控制邏輯解碼位元欄位並路由至對應的多工器；ALU 執行運算；在時脈邊緣（Clock Edge）觸發時，將結果鎖存進目標暫存器或 RAM。
* **算術邏輯單元（ALU）：** 不需要獨立的減法器電路，而是利用二補數（Two's Complement）特性（$x - y = \neg(\neg x + y)$），僅透過 6 個控制位元（`zx, nx, zy, ny, f, no`）就能在單一組合電路中組合出 18 種以上的算術與位元邏輯功能，並同步輸出狀態旗標（`zr` 判斷零、`ng` 判斷負數）供跳躍邏輯使用。
* **暫存器與 PC：**
* `D` 暫存器專職存放運算資料；`A` 暫存器身兼兩職（存放資料，或作為 RAM 讀寫指標 `M` 與 ROM 跳躍目標）。
* `PC` 內部具備優先權控制邏輯：`reset` > `load`（跳躍） > `inc`（循序執行 `PC+1`） > `hold`。


* **階層式主記憶體（RAM Hierarchy）：** 透過樹狀擴展（Register → RAM8 → RAM64 → ... → RAM16K），將位址線拆分為高位元（選擇子記憶體模組）與低位元（模組內定位），搭配 `DMux` 路由寫入致能訊號（`load`）與 `Mux` 彙整輸出資料，實現 $O(1)$ 的隨機存取。

---

### 5. 基礎硬體層：Gates（數位邏輯與布林代數）

所有數位系統的物理基石，證明了「複雜計算」皆可化約為極簡的布林運算。

* **功能完備性（Functional Completeness）：** 根據布林代數與笛摩根定律（De Morgan's Laws），任何布林函數皆可寫成標準積之和（Sum of Products）形式；而 **NAND（反及閘）** 具備功能完備性，單靠 NAND 即可合成 `NOT`、`AND`、`OR`、`XOR`，進而建構出負責資料路由的多工器（`Mux`）與解多工器（`DMux`）。
* **組合邏輯（Combinational Logic）：** 輸出僅取決於當前輸入，沒有時間與記憶概念。從半加器（Half-Adder）串接成全加器（Full-Adder），再組裝成 16 位元**漣波進位加法器（Ripple-Carry Adder）**，構成 ALU 的計算骨架。
* **循序邏輯（Sequential Logic）：** 引入全域時脈訊號（Clock）**將連續的物理時間離散化（週期性的 tick/tock），消除組合電路的傳遞延遲（Propagation Delay）與競爭危害（Race Condition）。以最基礎的**正反器（DFF, Data Flip-Flop）作為原子記憶元件，透過「`Mux` + `DFF` 的回饋迴路」實現 1-bit 暫存器（`Bit`），讓電路得以跨時脈週期穩定保存系統狀態。

---

這五個層級共同構成了計算機科學最核心的工程哲學——**抽象化與實作的嚴格隔離**。在開發高階編譯器時，我們只需信任 VM 的堆疊規格；在設計 CPU 時，我們只需信任邏輯閘的真值表。正是這種層層封裝的契約設計，讓人類得以在極其龐大的系統複雜度中，建構出穩定運作的現代電腦。
