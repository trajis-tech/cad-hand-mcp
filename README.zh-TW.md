# cad-hand-mcp

**讓 AI 建立和編輯 DXF 圖面，並保存每個版本的 MCP 伺服器。**

> **開發中，還沒有正式發布。** 第一次發布前，設計還在擴充。以下說明的是目前的程式碼；可以照[開發](#開發)一節 clone 下來執行。

cad-hand 用 CADCraft 的 400 多個 AutoCAD 風格指令編輯圖面。AI 提交（commit）之前，檔案完全不會被寫入。提交時只寫入這次修改的部分，檔案其他每個位元組都保持原樣，而且要通過三項檢查才會寫入。每個版本都保存在圖檔旁邊。

它的搭檔 [cad-eye](https://github.com/trajis-tech/cad-eye-mcp) 是 AI 自己操作的 CAD 檢視器：可以縮放、平移、點選、量測，也能比對 DXF、DWG 和 Gerber 檔案的版本。兩者各自是獨立的下載檔，少了另一個也能運作。AI 客戶端同時執行兩者時，它們會自己找到對方並完成握手，不需要任何設定（見[兩者一起使用](#cad-hand-和-cad-eye-一起使用)）。

刻意把寫圖和讀圖分成兩個伺服器，是因為：

- **只有你加上的地方才能寫入。** cad-eye 除了自己的快取不寫任何檔案，所以用戶端可以讓它自行操作，不必每一步都確認。會寫檔的只有 cad-hand，而且只有你加上它才有。
- **編輯結果由沒有參與修改的工具檢查。** cad-hand 改完圖之後，cad-eye 會把結果和上一個版本比對（`compare(revision=n)`），並回報畫面上沒顯示的內容（`check`）。
- **只讀圖時工具更少。** 檢查、量測、比對都不需要編輯工具，只需要讀圖的模型就不會拿到它們。

[English](README.md)

## AI 怎麼編輯

一次編輯的流程：

1. 用 `open_drawing` 開啟 DXF 或 DWG，或用 `new_drawing` 開一張新圖。
2. 用 `run_command` 執行 CADCraft 指令，參數是 JSON，例如 `move {handles:["1F"], delta:[5,0]}` 或 `layer.new {name:"Walls", color:"red"}`。`find_commands` 可以查指令名稱和參數。`undo`、`redo` 也是指令。
3. 用 `look` 看加上未提交修改的圖面，用 `preview` 看提交時會寫入什麼。
4. 用 `commit` 附上說明寫入，或用 `discard` 放棄修改。

| 工具 | 功能 |
|---|---|
| `open_drawing` / `new_drawing` | 開啟要編輯的 DXF 或 DWG，或在一個還不存在的路徑開新圖 |
| `drawing_info` | 編輯中圖面的圖元數量、範圍、圖層、圖塊、配置和樣式，以及工作狀態：檔案、版本、未提交的指令 |
| `find_commands` | 用指令名稱、標籤或別名的一部分搜尋 CADCraft 指令，並列出 JSON 參數 |
| `run_command` | 對圖面執行指令；修改在提交前都只是暫存。會開啟、讀取或寫入檔案的指令會被拒絕 |
| `entities` / `find_text` | 圖元的 handle 和幾何（可依類型、圖層、範圍或選取篩選），以及文字和它們的 handle |
| `look` | 編輯中圖面的圖片，全圖或指定範圍 |
| `preview` | 提交時會新增、刪除、修改哪些記錄，但不寫入 |
| `commit` | 所有檢查都通過才寫入未提交的修改，並記錄成一個版本 |
| `discard` | 放棄未提交的修改 |
| `history` / `restore` | 列出版本；把較早的版本寫回去，記成一個新版本 |

### 提交時寫入什麼

CADCraft 自己也能存檔，但它會依自己讀到的內容把整個檔案重寫一遍：它讀不懂的記錄會被丟掉，其餘的也會換成它自己的寫法。cad-hand 則是把修改寫進原本的檔案。它算出這次修改新增、刪除、改動了哪些記錄，只把這些放進檔案，其他每筆記錄都一個位元組不差地保留。繪製順序的修改會寫進檔案的繪製順序表，所以其他軟體讀到的也是新的順序。

必須通過三項檢查才會寫入：

1. 這次沒動到的每筆記錄，在寫出的檔案中位元組完全相同，順序也相同。
2. CADCraft 讀回寫出的檔案，得到的就是它編輯後的圖面。
3. 和 CADCraft 沒有共用任何程式碼的 [ezdxf](https://github.com/mozman/ezdxf) 比對寫出的檔案和原檔，找不到這次修改宣告以外的變動，也沒有多出結構錯誤。

只要有一項沒通過，就不會寫入，修改保持未提交，並說明原因。[docs/write-benchmark.md](docs/write-benchmark.md) 把同樣的修改在 13 個檔案上分別用 CADCraft 自己存檔和用 cad-hand 寫入，統計兩者各保留了多少。

有些圖面只能照 CADCraft 存出的樣子整份寫入：

- **DWG** 會寫成旁邊同名的 DXF，DWG 本身永遠不會被改動。CADCraft 讀取 DWG 時說它略過的東西（它不保留的物件種類、讀不出來的記錄），開圖時會列在 `left_out_of_dwg`，也會記在第一個版本裡。AutoCAD R12 以前的 DWG 會被拒絕，因為 CADCraft 會把它讀成空圖。
- **新圖** 沒有原檔可以保留。
- **CADCraft 會存成其他版本的檔案**（R12、R14，以及 I-DEAS 等軟體的輸出）只有在提交時指定 `upgrade=true` 才會整份寫入。版本 0 保留原檔，這個版本也會列出整份寫入時少了哪些種類的記錄。

### 每個版本都會保存

cad-hand 寫入的每張圖，旁邊都會有一個 `.cad-hand/<檔名>/` 資料夾。版本 0 是 cad-hand 第一次看到時的檔案，之後每次提交加一個版本。每個版本會記錄：

- 說明；
- 執行了哪些指令；
- 改了什麼；
- 檢查結果；
- CADCraft 和 cad-hand 的版本。

如果在 cad-hand 上次寫入之後，有其他程式存過這張圖，下次提交時會先把當時的檔案記成一個版本，不會遺失任何內容。修改還沒提交時，如果圖檔在磁碟上被改動，就不會覆寫它。`restore` 會把較早的版本寫回去並記成新版本，歷史紀錄永遠不會刪除任何東西。格式是一般檔案（JSON Lines 紀錄檔和 gzip 壓縮的 DXF），說明見 [docs/history-format.md](docs/history-format.md)。

### cad-hand 和 cad-eye 一起使用

兩個伺服器都能單獨運作：cad-hand 不需要檢視器，cad-eye 也帶著自己的一份讀取程式，能讀 cad-hand 保存的版本。兩者在同一個 AI 客戶端裡執行時，不論誰先啟動，都會在啟動時找到對方，並確認彼此的握手版本和版本紀錄格式相容。之後 AI 在兩邊的回應裡都看得到對方：

- cad-hand 的 `open_drawing` 會說 cad-eye 是否正顯示這張圖。
- 每次提交或還原後，cad-hand 會通知 cad-eye。cad-eye 的回覆放在提交結果的 `cad_eye` 裡：它是否正顯示這張圖，以及要怎麼在那裡看這次修改。
- cad-eye 的 `open_drawing` 會回報 `paired`：cad-hand 的版本、它正在編輯哪張圖；如果正是畫面上這張，還會說它有幾個指令尚未提交（畫面上的檔案還沒有這些修改）。

因此 AI 可以用檢視器檢查自己的修改：`compare(revision=n)` 把檔案和某個版本逐一比對圖元，`open_drawing(path, revision=n)` 可以開啟舊版本。

兩者不相容時，會說明該更新哪一個：握手版本完全對不上，或某一方讀得懂的版本紀錄格式比另一方寫的舊，都會寫在 `paired` 裡。單獨執行時不會有任何多餘訊息：沒有另一個伺服器，回應裡就不會提到它。兩邊的自我檢查（`--check`）都會說明另一個是否在執行、握手是否成功。

## 安裝

從 [Releases](https://github.com/trajis-tech/cad-hand-mcp/releases) 頁面下載 `cad-hand-<版本>.zip`，解壓縮到一個專用的資料夾，再在裡面執行安裝器（見下方）。同一頁的 `SHA256SUMS` 列出 zip 的檢查碼。也可以 clone 這個 repository：

```sh
git clone https://github.com/trajis-tech/cad-hand-mcp.git
cd cad-hand-mcp
```

安裝器會把所有東西放進該資料夾的 `runtime/`：portable Python、Python 套件、CADCraft 引擎和中日文字型。不會動到系統的 Python、PATH、登錄檔或系統字型。每個下載檔都固定版本，並依 [`runtime.lock.json`](runtime.lock.json) 驗證 SHA-256。要移除時，刪掉整個資料夾即可。

**Windows**（PowerShell）：

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

**Linux / macOS**：

```sh
./install.sh
```

下載量約 150 MB。安裝完成後會自動檢查：在 cad-hand 自己的工作資料夾做一次修改，並跑完三項檢查；最後印出註冊用的指令。

## 連接 MCP 客戶端

cad-hand 透過 stdio 使用 MCP。安裝資料夾裡的執行檔在 Windows 是 `cad-hand-mcp.cmd`，Linux/macOS 是 `cad-hand-mcp`。

**Claude Code**

```sh
claude mcp add cad-hand -- "D:\path\to\cad-hand-2.0.0\cad-hand-mcp.cmd"
```

**Claude Desktop、Cursor、VS Code 等**（JSON 設定）：

```json
{
  "mcpServers": {
    "cad-hand": { "command": "D:\\path\\to\\cad-hand-2.0.0\\cad-hand-mcp.cmd" }
  }
}
```

用同樣的方式加上 [cad-eye](https://github.com/trajis-tech/cad-eye-mcp)，AI 就能查看自己改了什麼；兩者會自動配對。

接著就可以這樣問：「把 D:\\plans\\floor2.dxf 北牆上的門往東移 600 mm，提交之後和上一版比對，確認沒有動到其他東西。」

## 運作方式

```
AI 客戶端 ──MCP──▶ cad-hand（Python）──MCP──▶ cadcraft-cli mcp（無頭 CADCraft）
                     │ 把修改接進原檔、                  執行指令，存出修改前後
                     │ 保存版本紀錄                      的圖面
                     └─ ezdxf：獨立檢查寫出的檔案
```

cad-hand 和 cad-eye 共用 `src/cad_core`（CADCraft 用戶端、ezdxf 讀檔、比對、版本紀錄讀取和下面的配對），兩個 repository 和兩個下載檔都各自帶著一份。

### 兩個伺服器怎麼找到對方

- 每個執行中的伺服器都在使用者自己的資料夾裡占一個位置：Windows 是 `%LOCALAPPDATA%\cad-mcp\peers`，macOS 是 `~/Library/Caches/cad-mcp/peers`，Linux 是 `~/.cache/cad-mcp/peers`（只用每個 MCP 客戶端都會傳給伺服器的環境變數，所以在終端機執行的自我檢查也會找同一個地方）。這個位置是一個由作業系統鎖住的檔案，伺服器執行期間一直鎖著；伺服器結束（即使是當掉）時就會釋放，不會刪除任何檔案。旁邊是伺服器的名片：名稱、版本、支援的握手版本、讀得懂的版本紀錄格式、它的行程和 AI 客戶端，以及監聽埠和權杖。
- 監聽埠只接受 `127.0.0.1` 的連線，而且只回應帶著名片上權杖的訊息，只有同一個使用者讀得到這個權杖。Linux 和 macOS 上這個資料夾的權限是 `0700`。名片上記有所在的電腦，所以透過網路共用的家目錄不會讓不同電腦上的伺服器配對。
- 伺服器啟動時會向另一種伺服器中還在執行的那些打招呼（`hello`）；對方回 `welcome`，附上雙方都支援的最新握手版本，或回 `incompatible`，說明該更新哪一個。之後雙方就認得彼此。位置被釋放的伺服器，在下一次回應時就會被遺忘。
- 由同一個 AI 客戶端啟動的伺服器會標示 `same_client`；同時有好幾個在執行時，優先採用同一個客戶端的（兩個客戶端同時開著時，各自啟動自己的一組）。
- `CAD_MCP_PEERS` 可以指定其他資料夾，設為 `off` 則讓伺服器不參與配對。

### 設定

這些環境變數的名稱和 cad-eye 共用，cad-eye 也讀同樣的變數。

| 環境變數 | 說明 |
|---|---|
| `CAD_EYE_CADCRAFT` | 改用指定的 `cadcraft-cli` 執行檔，不用內附的 |
| `CAD_EYE_RUNTIME` | 改用 `./runtime` 以外的 runtime 資料夾 |
| `CAD_EYE_CACHE` | cad-hand 工作檔的資料夾（預設為系統暫存資料夾） |
| `CAD_MCP_PEERS` | cad-hand 和 cad-eye 互相尋找的資料夾（兩者必須用同一個），設為 `off` 則讓伺服器不參與配對 |

## 限制

- cad-hand 只寫 DXF：DWG 的修改會寫進同名的 DXF。
- 它透過 CADCraft 的指令編輯，所以 CADCraft 做得到的它才做得到。CADCraft 自己把某個修改寫錯時，檢查會拒絕寫入。已知的兩種情況是清除（purge）仍在使用中的表格圖塊，以及複製多欄 MTEXT。
- CADCraft 不會移動、旋轉或縮放 3D 實體、面域（region）、本體（body）和代理物件（其他應用程式建立的物件，例如 AutoCAD Mechanical 的零件），卻回報已經做了。這類指令之後的 commit 會被拒絕，並列出沒有改到的圖元。
- 每次提交都要讀檔好幾次：CADCraft 和 ezdxf 各讀一次結果，ezdxf 還要讀一次原檔。20 萬個圖元的圖（48 MB），一次提交約需 70 到 85 秒；一般的圖不到 1 秒。
- 已在 Windows x64 和 Linux x64 測試，macOS（Apple Silicon）也在 CI 通過測試和下載檔的安裝。Windows ARM、Linux ARM 和 Intel Mac 版本已固定好下載來源，但還沒測試。

## 開發

```sh
runtime/python/python -I scripts/fetch_samples.py           # 下載範例圖檔到 samples/
runtime/python/python -I -m unittest discover -s tests      # 跑測試（Linux/macOS 用 runtime/python/bin/python3）
runtime/python/python -I scripts/bench_write.py             # 重新產生 docs/write-benchmark.md
```

`scripts/bench_write.py` 會在下載的範例和測試用圖檔上執行修改；加上 `--large` 會加入一張產生的 20 萬圖元圖面。有一個編輯器測試也會用到下載的 DWG，沒有範例時會跳過。

`scripts/build_release.py` 會在 `dist/` 建立下載檔：`cad-hand-<版本>.zip` 和 `SHA256SUMS`。`tests/test_release.py` 會把它解壓縮到專用的資料夾並從那裡執行，同時封鎖 cad-eye 的套件：它必須能完整載入並通過自我檢查。`tests/test_two_servers.py` 透過 stdio 執行 cad-hand 和 cad-eye，兩者各自從自己的 repository、用自己的 runtime 執行，確認不論誰先啟動都能配對。它需要在這個 repository 旁邊 clone 並安裝好 cad-eye-mcp（或把 `CAD_EYE_REPO` 設成它的位置），否則會跳過。CI 會為它 checkout 並安裝 cad-eye-mcp，也會在 Windows、Linux 和 macOS 上單獨安裝 zip。

`src/cad_core`、安裝器、`runtime.lock.json`、`scripts/build_release.py`、`scripts/install_runtime.py`、`scripts/fetch_samples.py`、`tests/fixtures`，以及 `test_peers.py`、`test_release.py`、`test_two_servers.py` 這三個測試，在 cad-eye-mcp 裡都完全相同。修改它們時要兩個 repository 一起改；兩邊不一致時 CI 會發出警告。

## 授權

MIT。第三方元件和它們的授權列在 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
