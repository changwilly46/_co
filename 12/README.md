# Nand2Tetris Project 12：Jack 作業系統（Operating System）

本資料夾是 **Nand2Tetris / From Nand to Tetris** 課程的 **Project 12：Build the OS**。
專案目標是用 Jack 語言，從零開始實作一套完整的 **Jack OS**，把底層 Hack 硬體封裝成應用程式可直接呼叫的服務，讓電腦真正具備「作業系統」的能力。

> 完成 Project 12 之後，Hack 電腦就從一顆 CPU 與記憶體，變成一台可以執行 Pong、處理輸入輸出、管理記憶體與物件的完整電腦。

---

## 1. 專案簡介

在 Nand2Tetris 的軟體堆疊中，Project 12 位於最上層：

```
應用程式 (Jack)
      │
      ▼
   Jack OS        ← Project 12（本專案）
      │
      ▼
  編譯器 / VM      ← Project 10、11
      │
      ▼
  VM 翻譯器        ← Project 7、8
      │
      ▼
  組合語言 / CPU   ← Project 4、5、6
      │
      ▼
   邏輯閘 (Nand)   ← Project 1、2、3
```

作業系統的角色，是提供兩大類服務：

- **語言擴充（Language extensions）**：數學運算、字串、陣列、輸入、文字輸出、圖形輸出等。
- **系統服務（System services）**：記憶體管理、I/O 裝置驅動、啟動流程（booting）等。

在 Hack 平台上，OS 本身也是以 Jack 撰寫、編譯成 VM 程式碼後執行，因此 OS 程式與使用者程式在硬體眼中並沒有特權差別。這讓我們可以用同一套工具鏈，實作出一個「麻雀雖小、五臟俱全」的作業系統。

---

## 2. 學習來源

- 原始程式與測試資料：[ccc115a/co - nand2tetris/12](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
- 課程講義（Chapter 12 Operating System 投影片）：
  [Google Drive PDF](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- 官方課程網站：<https://www.nand2tetris.org>

本 README 的內容參考上述教材與講義整理而成，並對照本資料夾中的各模組實作。

---

## 3. Jack OS 模組總覽

Jack OS 由 8 個類別（class）組成，每個類別負責一組服務：

| 模組 | 主要職責 | 關鍵 API |
|------|----------|----------|
| `Math.jack` | 整數數學運算（乘法、除法、平方根、絕對值等） | `multiply`、`divide`、`sqrt`、`abs`、`min`、`max` |
| `Memory.jack` | RAM 存取與堆積（heap）記憶體管理 | `peek`、`poke`、`alloc`、`deAlloc` |
| `Array.jack` | 陣列型別的建立與釋放 | `Array.new`、`dispose` |
| `Screen.jack` | 圖形輸出（像素、線、矩形、圓） | `drawPixel`、`drawLine`、`drawRectangle`、`drawCircle` |
| `Output.jack` | 文字輸出（字型、游標、換行、倒退） | `printChar`、`printString`、`printInt`、`println`、`moveCursor` |
| `Keyboard.jack` | 鍵盤輸入 | `keyPressed`、`readChar`、`readLine`、`readInt` |
| `String.jack` | 字串型別與字串／整數轉換 | `new`、`appendChar`、`intValue`、`setInt` |
| `Sys.jack` | 系統啟動（bootstrap）、停止、等待、錯誤處理 | `init`、`halt`、`wait`、`error` |

---

## 4. 系統啟動流程（Bootstrapping）

Hack 電腦的啟動合約如下：

```
硬體：reset 後執行 ROM[0] 的指令
VM：  在 ROM[0] 放置  sp = 256 ; call Sys.init
OS：  Sys.init 依序初始化各 OS 模組，最後呼叫 Main.main()
Jack：程式執行從 Main.main() 開始
```

`Sys.init()` 的初始化順序（本專案實作）：

```jack
function void init() {
    do Math.init();      // 建立 2 的次方表
    do Output.init();    // 字型對照表、游標
    do Screen.init();    // 圖形緩衝區
    do Keyboard.init();  // 鍵盤記憶體映射
    do Memory.init();    // 堆積與 freeList
    do Main.main();      // 進入使用者程式
    do Sys.halt();       // 主程式結束後停止
}
```

初始化順序反映模組的相依性：越底層的模組應越早初始化。其中 `Memory`（heap 與 freeList）是 `Array`、`String`、`Math`、`Output` 等模組配置記憶體的基礎，實務上應確保配置器在任何 `alloc` 之前就緒；本資料夾的 `Sys.jack` 沿用課程範例的順序，實際部署時需確認記憶體配置器已可使用。

`halt()` 以無窮迴圈停止 CPU；`wait(duration)` 以忙等待（busy-waiting）計數迴圈模擬延遲；`error(errorCode)` 會在螢幕印出 `ERR<code>` 後停止。

---

## 5. 作業系統設計與運作原理

### 5.1 設計定位：以「函式庫」形式實作的 OS

Jack OS 並不是傳統意義上的核心（kernel），而是一組以 Jack 撰寫的**類別庫**，與應用程式一起被編譯成 VM 程式碼後執行。因此：

- 沒有 system call、trap、中斷向量或特權模式（privileged mode）。
- 呼叫 OS 服務，本質上就只是一次普通的 VM 函式呼叫。
- OS 程式與使用者程式在 Hack 硬體眼中完全平等，任何程式都可以直接 `Memory.poke` 到任意位址。

這種設計換來的好處是**極簡與可教學性**：整套 OS 可以用同一套 Jack 工具鏈開發、除錯與測試，不需要另外撰寫組合語言或處理硬體細節。代價則是缺少隔離與保護，這在真實 OS 中通常由核心模式與記憶體保護機制負責。

整個系統建立在四個「合約」之上：

| 層級 | 合約內容 |
|------|----------|
| 硬體 | reset 後從 `ROM[0]` 開始執行指令 |
| VM | 在 `ROM[0]` 放置 `sp = 256` 與 `call Sys.init` |
| OS | `Sys.init` 初始化所有 OS 模組，最後呼叫 `Main.main()` |
| Jack | 程式執行從 `Main.main()` 開始 |

### 5.2 分層架構與相依關係

Jack OS 採分層設計，上層只依賴下層，讓每個模組可以獨立開發與測試（講義稱之為「反向工程」策略：用其餘 n−1 個已可執行的模組來支撐第 n 個模組）。

```
                 Sys（啟動、停止、延遲、錯誤）
                /            |             \
          Output          Keyboard        Screen
          /    \              |              |
      String   Array ────────┴──────────── Math
                 |                            |
               Memory  ← RAM / heap / 記憶體映射 I/O
```

各層的職責：

- **硬體抽象層**：`Memory`（RAM 讀寫、heap 管理、記憶體映射 I/O）與 `Math`（在 ALU 之上提供乘除、平方根等運算）。
- **資料型別層**：`Array` 提供連續記憶體區塊；`String` 以 `Array` 為緩衝區，實作字串與整數互轉。
- **裝置／輸出層**：`Screen` 操作螢幕記憶體；`Output` 在其上實作字元與游標；`Keyboard` 讀取鍵盤暫存器並搭配 `Output`、`String` 完成輸入。
- **系統層**：`Sys` 負責串接啟動流程並提供停止、延遲、錯誤等服務。

這種分層讓「換掉某一層的實作」不會影響其他層，例如 `Screen` 只透過 `Math` 與螢幕記憶體工作，不必知道 `Output` 如何畫字。

### 5.3 啟動與執行模型

開機時，VM 會先把堆疊指標設為 256，再呼叫 `Sys.init`。`Sys.init` 依序初始化各模組後進入 `Main.main()`，主程式結束後由 `Sys.halt()` 以無窮迴圈停住 CPU。

OS 在整個程式生命週期中只初始化一次，之後各模組以 **static 類別變數**保存全域狀態，這正是 Jack OS 的「作業系統狀態」：

| 模組 | 主要靜態狀態 | 作用 |
|------|--------------|------|
| `Math` | `powers_of_two` | 2 的次方表，供位元判斷與平方根使用 |
| `Memory` | `freeList`、`heap` | 堆積空閒串列 |
| `Screen` | `screen`、`cur_colour` | 螢幕基底位址與目前顏色 |
| `Output` | `charMaps`、`cursor_x/y` | 字型點陣圖與游標位置 |
| `Keyboard` | `keyboard` | 鍵盤暫存器位址（24576） |

Jack 的三種變數剛好對應三種角色：`static` 是 OS／類別的全域狀態、`field` 是物件狀態、`local` 是函式堆疊上的區域變數。由於 OS 是單執行緒、且服務以函式呼叫同步執行，這些 static 狀態不需要鎖或原子操作。

### 5.4 記憶體設計與 heap 管理

Hack 的位址空間在 OS 眼中是一塊可自由存取的陣列：

| 區段 | 位址 | 用途 |
|------|------|------|
| Stack | 0 – 2047 | VM 的呼叫堆疊與暫存資料 |
| Heap | 2048 – 16383 | OS 配置給物件與陣列的動態記憶體 |
| Screen | 16384 – 24575 | 螢幕記憶體映射 |
| Keyboard | 24576 | 鍵盤記憶體映射 |

`Memory` 的關鍵設計技巧是：把 `static Array memory` 設為 `0`，此後 `memory[addr]` 的編譯結果就等同於 `RAM[addr]`，於是 `peek`／`poke` 可以極簡地封裝任意位址的讀寫。

heap 配置器以**單向空閒串列（freeList）**管理可用區塊：

- 每個空閒區塊有兩個 header word：`length`（含 header 的總長）與 `next`（下一個空閒區塊）。
- `alloc(size)` 以 **best-fit** 掃描 freeList，找到放得下的最小區塊；必要時將區塊切開，回傳資料區起始位址。
- 每個已配置區塊在資料前保留一個 `ALLOC_SIZE` header，記錄「含 header 的總長」，`deAlloc` 便靠它還原大小。
- `deAlloc` 把區塊接回 freeList，並嘗試與前後相鄰的空閒區塊**合併（coalescing）**，降低碎裂。

這種設計的優點是實作簡單、可預測；缺點是沒有垃圾回收，程式必須手動 `dispose`，長期反覆配置／釋放仍可能造成外部碎裂（external fragmentation），必要時得靠 defragmentation 解決。

### 5.5 裝置驅動：記憶體映射 I/O 與輪詢

Hack 沒有獨立的 I/O 指令，所有裝置都透過**記憶體映射（memory-mapped I/O）**存取：

- **螢幕**：16384 起共 8192 個 16-bit word，每個 word 代表 16 個水平像素，每列 32 個 word。
- **鍵盤**：`RAM[24576]` 存放目前按鍵的 character code，沒按鍵時為 0。

因此驅動程式的工作，就是把高階操作翻譯成「對特定記憶體位址的讀寫」：

- `Screen.drawPixel` 先算出 `address = y*32 + x/16`，再用位元遮罩設定或清除對應 bit。
- `Output` 將字元的 11×8 點陣圖逐列寫入螢幕記憶體，並維護游標狀態（換行、倒退、回顯）。
- `Keyboard.keyPressed` 直接讀 `RAM[24576]`；`readChar` 以兩個輪詢迴圈實作**邊緣偵測**：先等待按下（值 ≠ 0），再等待放開（值 = 0），最後回顯字元。

由於沒有中斷（interrupt），OS 採用**輪詢（polling）**模型：需要輸入時就反覆檢查裝置暫存器；`Sys.wait` 也是以忙等待消耗 CPU 來模擬延遲。這使得 I/O 是阻塞式的，但換來非常單純的同步模型。

### 5.6 以軟體演算法補足硬體不足

Hack 的 ALU 只有算術與邏輯運算，沒有乘法、除法、平方根指令，因此 `Math` 必須用演算法在軟體層補足：

- **乘法**：移位相加，將乘數逐位展開並累加被乘數的左移結果。
- **除法**：遞迴長除法，用「除以 2 的冪」逐步決定商數的每個位元。
- **平方根**：在 `0 ~ 2^(n/2)` 之間做二元搜尋，找出最大的 `y` 使 `y² ≤ x`。
- **圖形**：以 Bresenham 演算法畫直線、以 `dx = √(r² − dy²)` 畫圓，全部由 CPU 以像素為單位完成。

這些演算法與硬體乘法器、除法器背後的想法一致，也說明了作業系統／執行環境如何「用軟體延伸硬體能力」。在 16-bit 的 Hack 上，乘法與除法約為 `O(N)` 次加法、整體 `O(N²)`，但 `N = 16`，實務上可視為常數時間。

### 5.7 設計取捨與限制

Jack OS 刻意保持精簡，理解它的限制有助於理解真實 OS 的複雜度：

- **單一執行流**：沒有多執行緒、多行程、排程器或中斷處理。
- **無保護機制**：OS 與應用程式同一權限，任何程式都能直接改寫記憶體或裝置。
- **手動記憶體管理**：沒有 GC，物件需自行釋放；配置器只做基本的合併，仍可能碎裂。
- **阻塞式 I/O**：輸入靠輪詢等待，等待期間 CPU 無法做其他事。
- **缺少檔案系統、shell／視窗、安全與網路**：這些都是真實 OS 必備、但本專案未實作的部分。

儘管如此，這套 OS 已足以支撐 `String`、圖形輸出、鍵盤輸入與 Pong 遊戲，完整展現「從 Nand 到作業系統」的軟硬體整合，也提供了設計與實作 OS 軟體的具體體驗。

---

## 6. 各模組實作重點

### 6.1 Math：以軟體實作整數運算

Hack 的 ALU 只有加減與位元運算，沒有乘除指令，因此乘、除、平方根都必須用演算法實作。

- **乘法 `multiply(x, y)`**：移位相加法（shift-and-add）。
  將 `y` 以二進位展開，逐位檢查；若第 `i` 位為 1，就把 `x << i` 累加到結果。
  每次迴圈 `shiftedX = shiftedX + shiftedX`（即左移一位），共 16 次，時間複雜度 `O(n)`。

  ```jack
  while (j < 16) {
      if (Math.bit(y, j)) { let sum = sum + shiftedX; }
      let shiftedX = shiftedX + shiftedX;
      let j = j + 1;
  }
  ```

- **`bit(x, n)`**：利用 `init()` 預先建立的 `powers_of_two` 陣列做位元遮罩判斷，避免昂貴的移位。
- **除法 `divide(x, y)`**：遞迴式長除法。先取絕對值，遞迴計算 `x / (2y)`，再依餘數決定目前位元是 0 或 1，最後補回正負號。
- **平方根 `sqrt(x)`**：在 `0 ~ 2^(n/2)` 之間做二元搜尋（從 `j = 7` 到 `0`），找出最大的 `y` 使 `y² ≤ x`；並以 `approx_squared > 0` 偵測乘法溢位。
- **`abs` / `min` / `max`**：以條件判斷直接實作。

### 6.2 Memory：RAM 存取與堆積管理

Hack 的記憶體配置：

| 區段 | 位址範圍 | 用途 |
|------|----------|------|
| RAM | 0 – 16383 | 一般資料（含 stack 0–2047、heap 2048–16383） |
| Screen | 16384 – 24575 | 螢幕記憶體映射 |
| Keyboard | 24576 | 鍵盤記憶體映射 |

- **`peek` / `poke`**：Jack 是弱型別語言，將 `static Array memory` 設為 `0` 後，`memory[addr]` 就等同於 `RAM[addr]`，因此可直接封裝任意位址的讀寫。
- **`alloc(size)`**：從 heap（起始 2048）配置區塊。本實作使用 **best-fit** 策略，在 `freeList` 中尋找最合適的空閒區塊，配置後回傳資料區起始位址。
- **`deAlloc(object)`**：將區塊還原到 `freeList`，並嘗試與相鄰空閒區塊合併，減少碎裂。
- 每個空閒區塊以兩個 header word 記錄 `length`（含 header）與 `next`；已配置區塊則在資料前保留一個 `ALLOC_SIZE` header。

### 6.3 Array：陣列的底層實作

Jack 的陣列其實就是一段連續記憶體，`Array` 類別刻意保持極簡：

```jack
function Array new(int size) {
    return Memory.alloc(size);
}
method void dispose() {
    do Memory.deAlloc(this);
}
```

`new` 必須是 `function`（而非 constructor），因為陣列物件本身不需要額外的欄位；長度與邊界檢查由使用者自行負責。

### 6.4 Screen：圖形輸出

Hack 螢幕為 **512 × 256** 黑白像素，映射到 8192 個 16-bit word（16384–24575）。

- **`drawPixel(x, y)`**：
  `address = y * 32 + x / 16`，再以位元遮罩設定或清除對應 bit。
  本實作使用 `Math.two_to_the(15 - (x & 15))`，將最左邊的像素對應到 MSB（bit 15），符合 Hack 螢幕的位元排列。

  ```jack
  let address = (y * 32) + (x / 16);
  let mask = Math.two_to_the(15 - (x & 15));
  if (cur_colour) {
      let screen[address] = screen[address] | mask;
  } else {
      let screen[address] = screen[address] & ~mask;
  }
  ```

- **`drawLine(x1, y1, x2, y2)`**：以 Bresenham 直線演算法為基礎，並將水平線、垂直線、對角線分別處理以提升效率；水平線會一次填滿整個 word 的中段。
- **`drawRectangle`**：逐列呼叫水平線繪製。
- **`drawCircle(cx, cy, r)`**：對每個 `dy` 計算 `dx = sqrt(r² - dy²)`，再畫水平線，形成填滿的圓。

### 6.5 Output：文字輸出與字型

文字模式將 512 × 256 的像素螢幕抽象成 **23 列 × 64 行** 的字元格：

- 每個字元佔 **8 × 11** 像素框（含右側 2 欄與底部 1 列間距）。
- `initMap()` 建立 `charMaps`（127 個字元的點陣圖），每個字元由 11 個列值組成。
- `printChar(c)`：依字元碼取得 bitmap，逐列畫到目前游標位置，然後游標右移。
- `printString` / `printInt`：逐字元輸出；`printInt` 會將整數轉成字串（十進位）。
- `moveCursor(i, j)`、`println()`、`backSpace()`：處理游標移動、換行與倒退刪除。
- 特殊字元：newline = 128、backspace = 129、double quote = 34。

### 6.6 Keyboard：鍵盤輸入

鍵盤透過記憶體映射 `RAM[24576]` 與 CPU 溝通：

- 按下按鍵時，該位址存放按鍵的 character code；沒有按鍵時為 0。
- **`keyPressed()`**：直接讀取 `RAM[24576]`。
- **`readChar()`**：等待按鍵被按下（值 ≠ 0），記錄字元，再等待按鍵放開（值 = 0），回顯字元並回傳。
- **`readLine(message)`**：反覆讀字元直到 newline，處理 backspace，組成 `String` 回傳。
- **`readInt(message)`**：讀取一行後呼叫 `String.intValue()` 轉成整數。

支援的動作鍵包括：newline 128、backspace 129、方向鍵 130–133、Home/End/PageUp/PageDown/Insert/Delete/ESC、F1–F12 等。

### 6.7 String：字串型別

`String` 以一個固定容量的 `Array buffer` 加上 `buffer_len`（容量）與 `str_len`（目前長度）實作：

- `new(maxLength)`、`dispose()`：建立與釋放緩衝區。
- `length`、`charAt`、`setCharAt`、`appendChar`、`eraseLastChar`：基本字元操作。
- `intValue()`：實作 **string → int**，支援開頭負號，遇到非數字字元停止。
- `setInt(number)`：實作 **int → string**，以遞迴取末位數字。
- `newLine()` = 128、`backSpace()` = 129、`doubleQuote()` = 34。

### 6.8 Sys：系統服務

提供啟動、停止、延遲與錯誤處理，是整個 OS 的入口與結束點（詳見第 4 節）。

---

## 7. 目錄結構

```
12/
├── README.md              本說明文件
├── Math.jack              Math 模組實作
├── Memory.jack            Memory 模組實作
├── Array.jack             Array 模組實作
├── Screen.jack            Screen 模組實作
├── Output.jack            Output 模組實作
├── Keyboard.jack          Keyboard 模組實作
├── String.jack            String 模組實作
├── Sys.jack               Sys 模組實作
│
├── MathTest/              Math 測試程式與 .tst / .cmp
├── MemoryTest/            Memory 測試程式（含 MemoryDiag）
├── ArrayTest/             Array 測試程式
├── ScreenTest/            Screen 測試程式與執行結果
├── OutputTest/            Output 測試程式與執行結果
├── KeyboardTest/          Keyboard 測試程式與執行結果
├── StringTest/            String 測試程式與執行結果
└── SysTest/               Sys 測試程式
```

各模組旁附有 `.md` 文件（例如 `Math.jack.md`），針對個別實作做更詳細的說明；測試資料夾中亦包含編譯後的 `.vm` 檔與執行結果（`.gif` / `.png`）。

---

## 8. 建置與測試

### 使用 VM Emulator（推薦）

1. 以 Jack 編譯器將要測試的資料夾（例如 `MathTest`）編譯成 `.vm`。
2. 將該資料夾載入 **VM Emulator** 執行。
3. VM Emulator 內建其餘 OS 模組的實作，因此可以一次只開發／測試一個模組：
   - 你實作的類別會由你的程式碼服務；
   - 其餘 OS 呼叫則由模擬器內建的 OS 服務。

### 使用 CPU Emulator（完整測試）

1. 將 `nand2tetris/tools/os` 中其餘 7 個 OS 的 `.vm` 檔複製到測試資料夾。
2. 編譯整個資料夾。
3. 以 VM Translator 將資料夾翻譯成單一 `.asm` 檔。
4. 載入 **CPU Emulator** 執行。

### 最終驗收

1. 複製 `nand2tetris/projects/11/Pong` 資料夾。
2. 將自己編譯出的 8 個 OS `.vm` 檔放入該資料夾。
3. 在 VM Emulator 中載入並執行 Pong——能正常遊玩，即代表 OS 實作成功。

---

## 9. 開發順序建議

依講義建議，各模組可獨立開發、互不衝突：

- **Screen、Output、String、Keyboard、Sys**：使用各自附帶的 `Main.jack` 測試程式，單獨開發與驗證。
- **Memory、Array、Math**：使用附帶的 `.jack`、`.tst`、`.cmp` 檔進行自動化測試。

由於模組之間高度相依，實務上可先完成 `Math` 與 `Memory`，再往上建構 `Array`、`String`、`Output`、`Screen`、`Keyboard`，最後由 `Sys` 串接啟動流程。

---

## 10. 學習心得與延伸

- **抽象的力量**：OS 把「記憶體位址、螢幕 bit、鍵盤暫存器」等低階細節，包裝成 `Array`、`String`、`drawLine`、`readInt` 等高階介面，讓應用程式設計師不必面對硬體。
- **軟體也能實作硬體功能**：Hack 沒有乘除指令，但透過移位相加、遞迴長除法與二元搜尋，仍能在軟體層完成數學運算；其演算法思路與硬體乘法器、除法器其實一致。
- **記憶體管理**：從最簡單的 bump allocator，到以 freeList 實作的 best-fit/first-fit 配置器，再到碎片化與 defragmentation 的取捨，是理解真實 OS 記憶體管理的絕佳縮影。
- **圖形與字型**：點陣字型、位元遮罩、Bresenham 直線與圓形演算法，說明了「像素如何變成畫面」。
- **真實 OS 仍缺少什麼**：本課程的 OS 沒有多執行緒、多行程、檔案系統、shell／視窗、安全機制與網路通訊，這些都是後續可以延伸研究的方向。

---

## 11. 參考資料

- Nisan, N. & Schocken, S., *The Elements of Computing Systems: Building a Modern Computer from First Principles*, 2nd Edition, MIT Press.
- Nand2Tetris 官方網站：<https://www.nand2tetris.org>
- Chapter 12 投影片（Operating System）：[Google Drive](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- 原始程式來源：[ccc115a/co](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
