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

> 關於 OS 的設計哲學、分層架構、記憶體管理與 I/O 原理，已獨立整理於 [設計與運作原理.md](設計與運作原理.md)。

---

## 5. 各模組實作重點

### 5.1 Math：以軟體實作整數運算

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

### 5.2 Memory：RAM 存取與堆積管理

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

### 5.3 Array：陣列的底層實作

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

### 5.4 Screen：圖形輸出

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

### 5.5 Output：文字輸出與字型

文字模式將 512 × 256 的像素螢幕抽象成 **23 列 × 64 行** 的字元格：

- 每個字元佔 **8 × 11** 像素框（含右側 2 欄與底部 1 列間距）。
- `initMap()` 建立 `charMaps`（127 個字元的點陣圖），每個字元由 11 個列值組成。
- `printChar(c)`：依字元碼取得 bitmap，逐列畫到目前游標位置，然後游標右移。
- `printString` / `printInt`：逐字元輸出；`printInt` 會將整數轉成字串（十進位）。
- `moveCursor(i, j)`、`println()`、`backSpace()`：處理游標移動、換行與倒退刪除。
- 特殊字元：newline = 128、backspace = 129、double quote = 34。

### 5.6 Keyboard：鍵盤輸入

鍵盤透過記憶體映射 `RAM[24576]` 與 CPU 溝通：

- 按下按鍵時，該位址存放按鍵的 character code；沒有按鍵時為 0。
- **`keyPressed()`**：直接讀取 `RAM[24576]`。
- **`readChar()`**：等待按鍵被按下（值 ≠ 0），記錄字元，再等待按鍵放開（值 = 0），回顯字元並回傳。
- **`readLine(message)`**：反覆讀字元直到 newline，處理 backspace，組成 `String` 回傳。
- **`readInt(message)`**：讀取一行後呼叫 `String.intValue()` 轉成整數。

支援的動作鍵包括：newline 128、backspace 129、方向鍵 130–133、Home/End/PageUp/PageDown/Insert/Delete/ESC、F1–F12 等。

### 5.7 String：字串型別

`String` 以一個固定容量的 `Array buffer` 加上 `buffer_len`（容量）與 `str_len`（目前長度）實作：

- `new(maxLength)`、`dispose()`：建立與釋放緩衝區。
- `length`、`charAt`、`setCharAt`、`appendChar`、`eraseLastChar`：基本字元操作。
- `intValue()`：實作 **string → int**，支援開頭負號，遇到非數字字元停止。
- `setInt(number)`：實作 **int → string**，以遞迴取末位數字。
- `newLine()` = 128、`backSpace()` = 129、`doubleQuote()` = 34。

### 5.8 Sys：系統服務

提供啟動、停止、延遲與錯誤處理，是整個 OS 的入口與結束點（詳見第 4 節）。

---

## 6. 目錄結構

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

## 7. 建置與測試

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

## 8. 開發順序建議

依講義建議，各模組可獨立開發、互不衝突：

- **Screen、Output、String、Keyboard、Sys**：使用各自附帶的 `Main.jack` 測試程式，單獨開發與驗證。
- **Memory、Array、Math**：使用附帶的 `.jack`、`.tst`、`.cmp` 檔進行自動化測試。

由於模組之間高度相依，實務上可先完成 `Math` 與 `Memory`，再往上建構 `Array`、`String`、`Output`、`Screen`、`Keyboard`，最後由 `Sys` 串接啟動流程。

---

## 9. 學習心得與延伸

- **抽象的力量**：OS 把「記憶體位址、螢幕 bit、鍵盤暫存器」等低階細節，包裝成 `Array`、`String`、`drawLine`、`readInt` 等高階介面，讓應用程式設計師不必面對硬體。
- **軟體也能實作硬體功能**：Hack 沒有乘除指令，但透過移位相加、遞迴長除法與二元搜尋，仍能在軟體層完成數學運算；其演算法思路與硬體乘法器、除法器其實一致。
- **記憶體管理**：從最簡單的 bump allocator，到以 freeList 實作的 best-fit/first-fit 配置器，再到碎片化與 defragmentation 的取捨，是理解真實 OS 記憶體管理的絕佳縮影。
- **圖形與字型**：點陣字型、位元遮罩、Bresenham 直線與圓形演算法，說明了「像素如何變成畫面」。
- **真實 OS 仍缺少什麼**：本課程的 OS 沒有多執行緒、多行程、檔案系統、shell／視窗、安全機制與網路通訊，這些都是後續可以延伸研究的方向。

---

## 10. 參考資料

- Nisan, N. & Schocken, S., *The Elements of Computing Systems: Building a Modern Computer from First Principles*, 2nd Edition, MIT Press.
- Nand2Tetris 官方網站：<https://www.nand2tetris.org>
- Chapter 12 投影片（Operating System）：[Google Drive](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)
- 原始程式來源：[ccc115a/co](https://github.com/ccc115a/co/tree/main/nand2tetris/12)
