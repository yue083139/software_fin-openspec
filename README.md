# software_fin — Vibe Coding 課堂搶答系統（OpenSpec 組）

NCU SE6005 2026 軟體工程期末專題。老師匯入填空式學習單（Guided Notes），開啟搶答後各組線上作答，伺服器判定最快送出的組別；結束後揭曉結果，並把搶答成功的答案寫回原 Guided Notes 的填空格。

本 repo 以 **OpenSpec** 流程開發（proposal → design → specs → tasks → apply → archive）；姊妹 repo [`software_fin-speckit`](../software_fin-speckit) 以另一套流程實作**相同功能**。

## 專案特色

和一般搶答系統不同的地方（完整說明見 [`docs/product-trd.md`](docs/product-trd.md) §5）：

1. **公平判定以伺服器為準**：順位只看伺服器收到的先後，同題同時送出恰一組成功；時間計分的秒數也由伺服器計時，改電腦時間沒有用。
2. **作答隔離**：搶答結束前任何一組都看不到別組的答案或是否已送出；送往學生的資料一律先依「身分 × 階段」裁切，每條學生通道都有「看不到他組答案」的負例測試。
3. **不寫死儲存格座標**：匯入靠表頭文字（題號／作答／題目…）與合併儲存格定位，換一份版面不同的 Guided Notes 也能用（主規格 [`guided-notes-import`](openspec/specs/guided-notes-import/spec.md)）。
4. **直接讀寫雲端 Google 試算表、原檔不動**：老師以 Google 帳號登入，匯入時先複製「<原標題>_作答情況」副本，讀題與寫回都對這份副本；xlsx 上傳／下載為備援（變更卡 [`guided-notes-sheets-sync`](openspec/changes/archive/2026-11-26-guided-notes-sheets-sync/)）。
5. **一套題目、多種玩法**：經典搶答、只計對錯、時間計分三種模式，可再加雙倍分數與組隊；計分規則是可替換的策略（[`docs/trd-game-modes.md`](docs/trd-game-modes.md)）。
6. **第一次使用不用碰終端機**：雙擊 `start.cmd`、缺工具自動代裝、自動開老師頁、Google 設定精靈、手機連線一鍵開（變更卡 [`easy-setup`](openspec/changes/archive/2026-11-26-easy-setup/)）。
7. **兩套開發方法、同一個產品**：與 SpecKit 組程式碼逐字相同，共用文件由 `make gate-parity` 逐位元組比對（[`docs/parity.md`](docs/parity.md)）。
8. **AI 代理開發，但有紀律**：變更分 S／B／C 三檔決定評審深度，門禁附「錯時會紅」的負例，S／B 檔附人工驗證紀錄（[`CLAUDE.md`](CLAUDE.md)、[`docs/workflow.md`](docs/workflow.md)、[`docs/manual-verification.md`](docs/manual-verification.md)）。

## OpenSpec 組怎麼組織規格（和 SpecKit 組的差別）

兩組做的是同一個產品，差別在規格怎麼長出來、放在哪裡：

| | OpenSpec 組（本 repo） | SpecKit 組（[`software_fin-speckit`](../software_fin-speckit)） |
|---|---|---|
| 一張卡的流程 | proposal → design → specs（增量）→ tasks → apply → **archive** | constitution → specify＋PlantUML 圖 → clarify → plan → tasks → analyze → implement |
| 行為規格放哪 | **按能力**累積在主規格 [`openspec/specs/`](openspec/specs/)（13 個能力，如 `activity-lifecycle`、`results-view`）；卡合入後 `openspec archive` 把增量併進主規格 | **按功能**各自一份 `specs/<編號>-<卡名>/spec.md`，不另併成總規格 |
| 卡放哪 | 進行中在 `openspec/changes/<卡名>/`，完成後移到 [`openspec/changes/archive/<日期>-<卡名>/`](openspec/changes/archive/) | `specs/<編號>-<卡名>/`，編號即順序 |
| 決策怎麼寫 | proposal 首屏 3–5 行決策摘要、design 每條決策帶「證偽欄」（[`openspec/config.yaml`](openspec/config.yaml) 規則） | 憲章約束＋plan／research，另畫組件／類別／時序圖（Diagram First） |
| 專屬門禁 | `make gate-openspec`：全部卡與主規格嚴格驗證 | `make gate-speckit`（憲章填妥）、`gate-diagrams`／`gate-diagrams-syntax`（每張圖有 PNG、語法正確） |

所以在本 repo：**想知道系統「現在」怎麼運作，看主規格**；想知道某個功能「為什麼這樣做、怎麼驗的」，看封存的變更卡（`proposal.md`、`design.md`、`tasks.md`、`verification.md`）。

## 功能一覽

全部已合入 `dev`。下表「變更卡」連到封存卡（決策、任務與驗證紀錄），「主規格」是該功能併入的能力；人工驗證步驟在 [`docs/manual-verification.md`](docs/manual-verification.md) 對應場次；卡片總表見 [`docs/parity.md`](docs/parity.md) §4。

**題目匯入與寫回**

| 功能 | 說明 | 變更卡 | 主規格 |
|---|---|---|---|
| 匯入 Guided Notes | 從 Google 試算表匯入（建立「_作答情況」副本）或上傳 xlsx（≤5 MB，備援）；依表頭與合併儲存格找題號、作答欄與題組 | [`guided-notes-import`](openspec/changes/archive/2026-11-12-guided-notes-import/)、[`guided-notes-sheets-sync`](openspec/changes/archive/2026-11-26-guided-notes-sheets-sync/) | [`guided-notes-import`](openspec/specs/guided-notes-import/spec.md)、[`google-account`](openspec/specs/google-account/spec.md) |
| 題目敘述 | 讀取可選的題目欄（逐子題）；學生在搶答開始後才看到，準備階段只看得到題號 | [`question-text`](openspec/changes/archive/2026-11-26-question-text/) | [`guided-notes-import`](openspec/specs/guided-notes-import/spec.md) |
| 寫回 Guided Notes | 結束後把每題得主答案寫進副本的填空格（題組寫在子題標籤右邊），畫面給副本連結；另可下載「<原檔名>_作答情況.xlsx」 | [`guided-notes-export`](openspec/changes/archive/2026-11-12-guided-notes-export/)、[`guided-notes-sheets-sync`](openspec/changes/archive/2026-11-26-guided-notes-sheets-sync/) | [`guided-notes-export`](openspec/specs/guided-notes-export/spec.md) |
| 匯出結果 CSV | 結束後「下載完整結果 CSV」：每題每組一列，含題號、組別、答案、順位、是否得主、判定、本題得分、活動總分；未作答組別也留列；UTF-8 BOM、公式前綴答案以文字輸出 | [`csv-export`](openspec/changes/archive/2026-11-29-csv-export/) | [`results-export`](openspec/specs/results-export/spec.md) |

**搶答模式與計分**

| 功能 | 說明 | 變更卡 | 主規格 |
|---|---|---|---|
| 經典搶答 | 全部題目同時開放；每組每題送出一次、不可改；題組一次送出全部子題；答案 ≤200 字；最先送出者得分 | [`buzz-answering`](openspec/changes/archive/2026-11-12-buzz-answering/) | [`buzz-answering`](openspec/specs/buzz-answering/spec.md) |
| 答對／答錯檢查 | 經典搶答結束後依順位逐題檢查：答錯換下一組、答對鎖定、全錯無得主、可「重設本題」；得主、得分、學生畫面與匯出跟著變 | [`answer-review`](openspec/changes/archive/2026-11-26-answer-review/) | [`buzz-answering`](openspec/specs/buzz-answering/spec.md)、[`results-view`](openspec/specs/results-view/spec.md) |
| 只計對錯 | 不比速度比正確：結束後進「判定中」，老師逐筆標對錯；匯入檔有參考答案欄時可「採用全部建議」 | [`game-mode-framework`](openspec/changes/archive/2026-11-14-game-mode-framework/) | [`game-modes`](openspec/specs/game-modes/spec.md) |
| 時間計分（Kahoot 式） | 老師逐題開放，每題時限 5–120 秒由伺服器計時，可提早結束；答越快分越高（最高 1000 分 × 倍率）；每題揭曉後公開各組名次（不含答案與分數） | [`mode-timed-scoring`](openspec/changes/archive/2026-11-14-mode-timed-scoring/) | [`timed-scoring`](openspec/specs/timed-scoring/spec.md) |
| 雙倍分數 | 準備階段把任一題設為 ×2 分，任何模式適用，學生看得到標記 | [`question-settings`](openspec/changes/archive/2026-11-14-question-settings/) | [`question-settings`](openspec/specs/question-settings/spec.md) |
| 組隊 | 一組最多 6 台裝置，第二台起憑 6 碼邀請碼加入；組內任一人送出代表全組；搶答中組員看得到本組草稿（老師與他組看不到） | [`team-mode`](openspec/changes/archive/2026-11-14-team-mode/) | [`team-mode`](openspec/specs/team-mode/spec.md) |

**活動與畫面**

| 功能 | 說明 | 變更卡 | 主規格 |
|---|---|---|---|
| 進場與階段 | 老師金鑰／學生選組取得組別憑證，一組一台裝置、老師可「釋放」；預設 4 組、可設 2–50 組；準備中 → 搶答中 →（判定中）→ 已結束，即時推送到所有畫面 | [`app-skeleton`](openspec/changes/archive/2026-11-12-app-skeleton/)、[`team-limit-50`](openspec/changes/archive/2026-11-28-team-limit-50/) | [`activity-lifecycle`](openspec/specs/activity-lifecycle/spec.md) |
| 即時結果與揭曉 | 老師隨時看「題號 × 組別」表（答案、順位、得主、得題數）；學生結束後才看到得主、全部答案與順位 | [`results-view`](openspec/changes/archive/2026-11-12-results-view/) | [`results-view`](openspec/specs/results-view/spec.md) |
| 即時搶答快訊 | 搶答中老師頁右上角跳出「<組> 搶下第 N 題！」等快訊（3 秒、最多疊 4 則） | [`live-feed`](openspec/changes/archive/2026-11-27-live-feed/) | [`results-view`](openspec/specs/results-view/spec.md) |
| 前三名領獎台＋彩帶 | 結束後老師頁與學生結果頁顯示亞軍／冠軍／季軍領獎台（同分同名次），出現時灑一次彩帶 | [`results-podium`](openspec/changes/archive/2026-11-27-results-podium/)、[`podium-confetti`](openspec/changes/archive/2026-11-27-podium-confetti/) | [`results-view`](openspec/specs/results-view/spec.md) |
| 工作檯介面 | antd 版型：玻璃頂欄、左側導覽、內容卡；學生頁手機可用 | [`web-workbench`](openspec/changes/archive/2026-11-26-web-workbench/) | [`activity-lifecycle`](openspec/specs/activity-lifecycle/spec.md) |

**連線、安全與啟動**

| 功能 | 說明 | 變更卡 | 主規格 |
|---|---|---|---|
| 手機掃 QR code | 老師頁一鍵「開啟手機連線」（Cloudflare 快速通道），QR code 換成公開網址，手機用 4G 也能連 | [`student-qr`](openspec/changes/archive/2026-11-26-student-qr/)、[`easy-setup`](openspec/changes/archive/2026-11-26-easy-setup/) | [`remote-access`](openspec/specs/remote-access/spec.md) |
| 老師身分保護 | 老師頁只能在本機開，公開網址打老師端點一律拒絕；金鑰載入後自網址列移除（只存本分頁）；金鑰錯誤時顯示「老師金鑰錯誤」與重開方式 | [`student-qr`](openspec/changes/archive/2026-11-26-student-qr/)、[`teacher-key-hidden`](openspec/changes/archive/2026-11-26-teacher-key-hidden/)、[`teacher-key-error`](openspec/changes/archive/2026-11-26-teacher-key-error/) | [`activity-lifecycle`](openspec/specs/activity-lifecycle/spec.md)、[`remote-access`](openspec/specs/remote-access/spec.md) |
| 啟動即用 | `start.cmd` 缺 uv／Node.js 時詢問以 winget 代裝；自動開老師頁；「開始前的設定」清單；Google 設定精靈（免手編 `.env`、免重啟） | [`easy-setup`](openspec/changes/archive/2026-11-26-easy-setup/) | [`local-launch`](openspec/specs/local-launch/spec.md)、[`google-account`](openspec/specs/google-account/spec.md) |

尚未實作：公平順位（X-03）。見 [`docs/parity.md`](docs/parity.md) §4。

## Demo 影片與影片沒展示到的部分

Demo 影片：[2026 軟體工程 期末專題 Vibe Coding 課堂搶答系統－19 組（OpenSpec）](https://www.youtube.com/watch?v=vVF74uxCOWo)（4:28）。姊妹組影片：[SpecKit 版](https://www.youtube.com/watch?v=lkOLuUTmWgw)（4:34）。

影片展示的是**經典搶答**一輪：開場說明老師金鑰（沒有金鑰的學生改網址也拿不到老師權限）→ 逐一切換三種模式並口頭說明 → 手機掃 QR code → Google 帳號登入、從 Google 試算表匯入 → 組數設 50 → 學生選組加入、老師「釋放」裝置 → 第 1 組（電腦）與第 2 組（手機）作答，老師表即時出現答案與順位、右上角跳出搶答快訊 → 結束搶答、領獎台 → 第 1 題第 1 順位按「答錯」、改由第 2 順位得分並按「答對」→ 匯出到 Google 試算表並**打開副本**看到答案寫入 → 口頭帶過下載 xlsx 與 CSV → 重置活動。

和 SpecKit 版影片的分工：SpecKit 版有示範**雙倍分數**與「開始前的設定」清單；本片則說明老師金鑰、逐一介紹三種模式，並出現「下載完整結果 CSV」鈕，但沒示範雙倍分數。兩片都有打開匯出後的副本。兩片都沒有實際跑只計對錯、時間計分與組隊。

下列功能與細節本片**沒有展示**或只帶過，請照連結的文件與人工驗證場次確認：

| 沒展示到的 | 怎麼用／行為 | 看哪裡 |
|---|---|---|
| OpenSpec 開發流程本身 | 影片只在開場提到 OpenSpec；每張卡的 proposal（決策摘要）／design（證偽欄）／specs 增量／tasks／verification，以及合併後的主規格都在 repo 裡 | 上方「OpenSpec 組怎麼組織規格」；[`openspec/changes/archive/`](openspec/changes/archive/)、[`openspec/specs/`](openspec/specs/)、[`openspec/project.md`](openspec/project.md)、[`docs/workflow.md`](docs/workflow.md) |
| 啟動與第一次設定 | 雙擊 `start.cmd`（缺 uv／Node.js 時詢問代裝）→ 自動開老師頁；「開始前的設定」清單；Google 設定精靈六步、貼上用戶端 ID／密鑰立即生效；「找不到 cloudflared」時的安裝指令 | 本檔「開始使用」第 1–3 步；人工驗證場次 H |
| 只計對錯模式 | 影片只切到這個選項並口頭說明：結束後進「判定中」，老師逐筆標正確／錯誤；匯入檔有參考答案欄時可「採用全部建議」；得主是**最早送出的正確答案**（匯出寫回它） | [`game-mode-framework`](openspec/changes/archive/2026-11-14-game-mode-framework/)、主規格 [`game-modes`](openspec/specs/game-modes/spec.md)；人工驗證場次 B |
| 時間計分模式 | 影片只切到這個選項並口頭說明：老師逐題開放、每題 5–120 秒伺服器計時、可提早結束；答越快分越高；每題揭曉後公開名次（不含他組答案與分數） | [`mode-timed-scoring`](openspec/changes/archive/2026-11-14-mode-timed-scoring/)、[`docs/trd-game-modes.md`](docs/trd-game-modes.md)；人工驗證場次 D |
| 雙倍分數 | 準備階段在題目清單勾選，該題得分 ×2，任何模式適用，學生看得到標記 | [`question-settings`](openspec/changes/archive/2026-11-14-question-settings/)；人工驗證場次 C |
| 組隊 | 影片沒勾「組隊」：一組最多 6 台、第二台起憑 6 碼邀請碼加入，搶答開始與釋放時換碼；組內任一人送出代表全組；搶答中組員看得到本組草稿 | [`team-mode`](openspec/changes/archive/2026-11-14-team-mode/)；人工驗證場次 E |
| 釋放裝置的意思 | 影片口述為「解散這一組」，實際是**釋放該組綁定的裝置**（組別仍在、可重新加入）：未開組隊時一組只能一台，裝置關掉或選錯組後由老師在「組別與裝置」區按「釋放」 | [`app-skeleton`](openspec/changes/archive/2026-11-12-app-skeleton/)；本檔「常見問題」 |
| 作答隔離 | 影片沒特別說明：搶答結束前學生畫面看不到別組的答案或是否已送出，結束後才揭曉 | 「專案特色」第 2 點；主規格 [`results-view`](openspec/specs/results-view/spec.md)；人工驗證場次 A |
| 作答規則細節 | 每組每題只能送一次、送出後不可改；題組一次送出全部子題；答案 ≤200 字、不可空白；同題同時送出時以伺服器收到的先後為準 | 主規格 [`buzz-answering`](openspec/specs/buzz-answering/spec.md) |
| 答對／答錯檢查的其他情況 | 全部順位都答錯時該題沒有得主；按錯可「重設本題」；沒檢查的題維持最快者得主；匯出跟著檢查結果 | 本檔「一場活動」第 5 步；[`answer-review`](openspec/changes/archive/2026-11-26-answer-review/) |
| 老師身分保護的其他層 | 影片只說明金鑰：另外老師頁只能在本機（`127.0.0.1`）開，手機連線的公開網址打老師端點一律拒絕；金鑰載入後自網址列移除；金鑰錯誤時顯示「老師金鑰錯誤」與重開方式 | [`student-qr`](openspec/changes/archive/2026-11-26-student-qr/)、[`teacher-key-hidden`](openspec/changes/archive/2026-11-26-teacher-key-hidden/)、[`teacher-key-error`](openspec/changes/archive/2026-11-26-teacher-key-error/)；人工驗證場次 F、G |
| CSV 內容 | 影片只口頭提到下載：每題每組一列，含答案、順位、得主、判定與分數；未作答組別也留列 | [`csv-export`](openspec/changes/archive/2026-11-29-csv-export/)、主規格 [`results-export`](openspec/specs/results-export/spec.md)；人工驗證場次 L |
| 領獎台彩帶與快訊細節 | 影片有出現領獎台與快訊但沒說明：領獎台出現時灑一次彩帶；快訊 3 秒、最多疊 4 則 | [`results-podium`](openspec/changes/archive/2026-11-27-results-podium/)、[`live-feed`](openspec/changes/archive/2026-11-27-live-feed/)、[`podium-confetti`](openspec/changes/archive/2026-11-27-podium-confetti/)；人工驗證場次 I–K |
| 使用限制 | 伺服器重啟即清空活動與 Google 登入（結束後先匯出）；搶答結束前勿改動副本版面；每次重啟手機連線網址都會變 | 本檔「一場活動」末段「限制」 |

| 文件 | 內容 |
|---|---|
| [`docs/product-trd.md`](docs/product-trd.md) | **第一次看專案先讀這份**：產品一句話、功能一覽、專案特色、架構與閱讀路線 |
| [`docs/requirements.md`](docs/requirements.md) | 需求基線（兩組共用，編號 R-／X-／P-） |
| [`docs/parity.md`](docs/parity.md) | 兩組功能一致協議、共用技術選型、功能清單與未決事項 |
| [`docs/trd-game-modes.md`](docs/trd-game-modes.md)、[`docs/research/competitors.md`](docs/research/competitors.md) | 多模式搶答 TRD（時間計分、雙倍分數、組隊等）與競品探索 |
| [`CLAUDE.md`](CLAUDE.md)／`AGENTS.md` | AI 代理工程規範（Claude Code／Codex） |
| [`docs/workflow.md`](docs/workflow.md) | 開發工作流導讀 |
| [`docs/manual-verification.md`](docs/manual-verification.md) | 人工驗證手冊（需求 P-05）：給組員照做的場次與結果表 |
| [`docs/demo-recording.md`](docs/demo-recording.md) | Demo 影片錄製指南：課程要求對照、錄前準備、分鏡時間表（≤ 4:40）、OpenSpec／SpecKit 兩部的差異段落、錄後檢查表 |
| [`openspec/`](openspec/) | 專案脈絡、行為規格與變更卡（評分檢驗 proposal／spec／design／tasks） |

## 開始使用（老師／Demo）

第一次使用照下面五步走，約 15 分鐘（其中 Google 設定約 5–10 分鐘，只做一次）。之後每次只要第 2 步。

### 1. 準備工具（只要一次）

只需要 Windows 與網路。**不用自己先裝任何東西**：第 2 步的 `start.cmd` 發現缺 uv 或 Node.js 時會問「要幫你用 winget 安裝嗎？(Y/N)」，輸入 **Y** 就自動裝（可能跳出「是否允許變更」視窗，按「是」）；只認 Y／y，直接按 Enter 視為不裝。Python 不用另外裝，uv 會自動下載。

想自己先裝也可以，在 PowerShell 執行：

```powershell
winget install --id astral-sh.uv -e
winget install --id OpenJS.NodeJS.LTS -e
```

### 2. 啟動

在檔案總管雙擊 repo 根目錄的 **`start.cmd`**（習慣終端機的人執行 `make dev` 也一樣）。第一次會先安裝前端依賴，約一兩分鐘。伺服器就緒後會**自動用預設瀏覽器開老師頁**，網址列載入後只剩 `http://127.0.0.1:8000/#/teacher`（老師金鑰已移到這個分頁的記憶，重新整理仍可用）。

那個黑色視窗就是伺服器：**關掉它活動就結束、資料清空**（結束前請先匯出）。視窗裡也印著老師頁與學生頁網址，瀏覽器沒自動開時用它：

```
老師頁（只能在本機開啟）：http://127.0.0.1:8000/#/teacher?key=<每次啟動隨機產生>
學生頁：http://127.0.0.1:8000/
```

老師頁網址含老師金鑰，不要給學生。老師頁**只能在本機**（`127.0.0.1`）開；學生頁可以在本機分頁開，或讓手機掃 QR code（第 3 步）。

### 3. 照「開始前的設定」清單完成三項

老師頁最上方有一張「**開始前的設定**」卡，列出三項目前狀態；點任一列會跳到對應區塊。

**(1) Google 帳號**（課程規定 Guided Notes 要直接讀寫雲端 Google 試算表）

第一次會顯示「伺服器未設定 Google OAuth 用戶端」與六步**設定精靈**。每一步都有 Google Cloud Console 的直達連結（新分頁開），找不到頁面時照該步的「找不到時」用 Console 上方搜尋列：

1. **建立專案**：名稱隨意（例：課堂搶答），建立後確認上方專案選單已切到它。
2. **啟用 Google Sheets API**：按「啟用」。
3. **啟用 Google Drive API**：按「啟用」。
4. **設定目標對象與測試使用者**：Google Auth Platform 第一次會要你填應用程式名稱與聯絡信箱；目標對象選「**外部**」、發布狀態保持「**測試中**」，在「測試使用者」加入**你要登入的 Google 帳號**（沒加的帳號登入時會看到「已封鎖存取權」）。
5. **建立用戶端**：類型選「**網頁應用程式**」，「已授權的重新導向 URI」按精靈的「複製」貼上 `http://127.0.0.1:8000/api/google/callback`（JavaScript 來源留空），建立後畫面會顯示用戶端 ID 與密鑰。
6. **貼上用戶端 ID 與密鑰**按「儲存設定」：伺服器寫進 repo 根目錄的 `.env`（不會進版本控制），**立即生效、不用重啟**。格式不對會顯示「用戶端 ID 格式不符…」或「用戶端密鑰格式不符（應以 GOCSPX- 開頭）」。

存好後按「**以 Google 帳號登入**」：瀏覽器開新分頁到 Google，選第 4 步加入的帳號 → 看到「**Google 尚未驗證這個應用程式**」按「**繼續**」（這是測試中的應用程式的正常畫面）→ 權限頁**全部勾選**後按「繼續」→ 新分頁顯示「登入完成，可關閉此分頁」，老師頁變成「已登入：<你的帳號>」。之後可在同一區「變更設定」「清除設定」（已登入時要先登出）。

**(2) 手機連線**（選用：要讓學生用手機掃 QR code 才需要）

在「學生連結」區按「**開啟手機連線**」，約 5 秒後 QR code 換成 `https://….trycloudflare.com/` 公開網址，手機用 4G 也能連；新網址約 **1 分鐘**後才連得上。第一次用會顯示「找不到 cloudflared」與安裝指令 `winget install --id Cloudflare.cloudflared -e`（有「複製指令」鈕），在 PowerShell 裝好後再按一次即可，不用重啟。搶答開始後不能關閉手機連線（以免手機上的組別斷線）；每次重啟伺服器網址都會不同。不開手機連線時，學生頁就在**同一台電腦**的分頁開。

**(3) 匯入題目**

把課程「題組＋單題」範本（或你自己的 Guided Notes）在 Google 試算表「檔案 → 建立副本」到自己的雲端硬碟，複製網址貼到「題目與匯入」區按「**從 Google 試算表匯入**」：系統會在你的雲端硬碟複製一份「**<原標題>_作答情況**」，題目從這份副本讀，原試算表不動。題目清單會列出每題題號與題目敘述（題組顯示每個子題）。沒有 Google 設定時可改「選擇 xlsx 檔 → 上傳 xlsx」（備援）。

### 4. 一場活動

1. **學生加入**：手機掃「學生連結」區的 QR code，或在電腦開學生頁，選組別加入；每組一台裝置（開「組隊」時一組最多 6 台，第二台起憑邀請碼）。準備階段學生只看得到題號。
2. （選用）選**模式**（經典搶答／只計對錯／時間計分）、在題目清單勾**雙倍分數**。
3. 老師按「**開始搶答**」：學生每題輸入欄上方出現題目敘述，各組作答、送出（每題每組一次，題組一次送出全部子題）。老師的「作答狀況與結果」表即時看到每組答案與順位；**學生看不到別組的答案或是否已送出**。
4. 老師按「**結束搶答**」：學生看到每題得主、全部答案與順位、各組得題數。
5. **依順位檢查答對／答錯**（經典搶答）：結束後老師表每題從第 1 順位開始標「檢查中」，答案錯了按「**答錯**」換下一組、對了按「**答對**」鎖定；得主、得分與學生畫面會跟著變，全部答錯該題就沒有得主。沒檢查的題維持最快者得主。按錯了可「重設本題」。
6. 按「**匯出到 Google 試算表**」：每題得主答案寫進「<原標題>_作答情況」副本的填空格（題組寫在每個子題標籤右邊），畫面出現副本連結。另可按「下載 xlsx（備援）」得到「<原檔名>_作答情況.xlsx」。
7. 要再玩一場：在「已結束」按「重置活動」（保留題目與設定、清空作答）。

限制：伺服器重啟即清空活動與 Google 登入（結束後請先匯出）；搶答結束前請勿改動副本的版面（插入列、改分頁名），否則答案可能寫錯格；從 Google 匯入時「下載 xlsx」只含值與合併、不含格式；未開組隊時一組只能一個分頁，分頁關閉後由老師在「組別與裝置」區按「釋放」。

完整操作與驗收步驟見 [`docs/manual-verification.md`](docs/manual-verification.md)；錄 Demo 影片見 [`docs/demo-recording.md`](docs/demo-recording.md)。

### 5. 常見問題

| 狀況 | 怎麼辦 |
|---|---|
| 瀏覽器沒有自動開 | 黑色視窗會印「沒有自動開啟瀏覽器，請手動開上面的老師頁網址」：複製視窗裡的老師頁網址貼到瀏覽器。不想自動開：`make dev` 前設 `QUIZ_NO_BROWSER=1`，或 `python -m quiz_server --no-browser`。 |
| 手機掃 QR code 打不開 | 新通道網址約 1 分鐘後才連得上，稍等再重掃；每次重啟伺服器網址都會換，要重新開手機連線、重掃。 |
| 老師頁顯示「老師金鑰錯誤」 | 關掉分頁或開了新分頁時會這樣（金鑰只存在原分頁）：用黑色視窗印的完整老師頁網址重開，或回首頁重新輸入金鑰。 |
| 老師頁顯示「老師頁只能在本機開啟」 | 用了手機連線的公開網址開老師頁：改用 `http://127.0.0.1:8000` 開。 |
| 「Google 登入已過期，請重新登入」或「請先以 Google 帳號登入」 | 伺服器重啟後要重新登入；到「Google 帳號」區按「以 Google 帳號登入」。 |
| 登入時「已封鎖存取權」 | 這個帳號不在測試使用者名單：回精靈第 4 步把它加入。 |
| 找不到 cloudflared | 照「學生連結」區顯示的指令在 PowerShell 安裝，裝好再按「開啟手機連線」。 |
| 一組的分頁被拒絕加入 | 該組已有裝置：老師在「組別與裝置」區按「釋放」，或開「組隊」。 |

### 附錄：進階／備援——手動設定 `.env`

設定精靈其實就是幫你寫 repo 根目錄的 `.env`。不想用精靈時，可以複製 `.env.example` 成 `.env`，填入：

```
GOOGLE_CLIENT_ID=<用戶端 ID>
GOOGLE_CLIENT_SECRET=<用戶端密鑰>
```

存檔後重新啟動伺服器。`.env` 不會進版本控制；若系統環境變數另設了 `GOOGLE_CLIENT_ID`／`GOOGLE_CLIENT_SECRET`，重新啟動後以系統環境變數為準。開發者也可用 `make dev-tunnel`（`--tunnel`）在啟動時就開手機連線。

## 開發

除了上面兩個工具，另需 GNU make 與 bash（Windows 用 Git Bash；make 可用 `winget install --id GnuWin32.Make -e`，再把 `C:\Program Files (x86)\GnuWin32\bin` 加進 PATH）。

```bash
make hooks            # clone 後一次：pre-push 鉤子擋推 main／dev
uv sync --group dev   # 門禁工具依賴
make dev              # 啟動（缺依賴自動安裝）
make test             # 單元測試：server、門禁腳本、前端
make gate-pr          # 開 PR 前的門禁，CI 跑同一套
make help             # 全部指令
```

| 位置 | 內容 |
|---|---|
| `server/quiz_server/` | 後端（FastAPI＋WebSocket）：`activity.py` 活動狀態、`judging.py` 搶答判定、`guided_notes.py` 匯入匯出、`views.py` 依角色裁切資料、`app.py` 路由 |
| `web/src/` | 前端（React＋Vite）：`pages/` 各畫面、`api.ts` 呼叫後端、`live.ts` 即時連線 |
| `contracts/api.md` | API 契約，兩組共用；要改先提 OpenSpec 提案經負責人批准 |
| `server/tests/`、`web/src/pages/*.test.tsx` | 測試 |
| `openspec/specs/`、`openspec/changes/archive/` | 主規格與已封存的變更卡（proposal／design／specs／tasks／verification） |

改程式的流程：從 `origin/dev` 開分支 → 依 [`CLAUDE.md`](CLAUDE.md) 定檔（S／B／C）→ 開 PR 到 `dev`，門禁全綠才合併。詳見 [`docs/workflow.md`](docs/workflow.md)。

## 狀態

| 卡 | 狀態 |
|---|---|
| 專案建置（治理文件、OpenSpec 初始化、門禁、CI） | 已完成 |
| 二十二張卡（`app-skeleton`～`csv-export`） | 已合入 `dev`，見上方「功能一覽」、`openspec/changes/archive/` 各卡 `verification.md` 與主規格 `openspec/specs/` |
| 功能卡 | 見 [`docs/parity.md`](docs/parity.md) §4 |
