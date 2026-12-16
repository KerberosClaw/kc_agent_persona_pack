# Persona Pack 2.0 — 人格延續規格（Preview）

> **English summary:** An optional preview specification for persona continuity that any agent framework can adopt. It keeps the existing Persona Pack files and load order, and adds optional pieces that make a change explainable and testable: where a line came from, why the persona changed, when a change was revoked, which records are dreams, and what is missing versus not readable. Six modules (Identity, Continuity, Memory, Evolution, optional Dreaming, Evaluation) are defined only by observable behavior, so a platform can satisfy them with native features or with files. Old packs stay valid; any field they lack reads as "unknown". Full English version: [SPEC_en.md](SPEC_en.md).

[English](SPEC_en.md) · [規格入口](README.md) · [追加讀取規則](loader_addendum.md) · [演練](drills/README.md) · [相容性報告](compat_report_template.md) · [研究對照](research_map.md) · [遷移與回退](migration.md)

## 0. 狀態與範圍

- **狀態**：2.0 Preview，開放試用與回饋。根目錄的載入順序（`AGENTS.md`）、範本與 `test_probes.example.md` 都不因本規格改變。
- **規格版號**：`2.0-preview`。規格版號與 pack 的發布版號分開計算，方便其他框架標明自己對照的是哪一版規格。
- **範圍**：單一人格的跨對話延續。內容是「讀什麼、存什麼、遇到什麼情況該有什麼反應、怎麼驗」。
- **不在範圍內**：自動安裝器、資料庫、向量檢索引擎、自動評分程式、常駐服務、多人格之間的訊息系統。用 SQL、向量或平台原生記憶來實作都可以，本規格只要求**可觀察的行為**，不指定儲存方式。

## 1. 名詞

| 名詞 | 意思 |
|---|---|
| pack | 一個人格的全部檔案：基線、片段、patches、journal，以及本規格新增的選用檔 |
| 分支 | 共用同一個代號、但各自累積經歷的人格實例。例如同一個代號分別在桌面工具和手機 App 上運作 |
| 原始紀錄 | patches、journal、dreams 的原文。只追加，不改寫 |
| 目前生效的理解 | 依時間讀完原始紀錄後得出的現況，例如「某個偏好已撤回」 |
| 來源類型 | 一筆內容是誰、在什麼情況下產生的，見第 3.2 節 |
| 合法零 patch | 清單寫明目前 0 份 patch，實際也是 0 份。這是正常狀態 |
| 缺檔 | 清單或其他紀錄指出應該存在，實際找不到 |
| 無權讀取 | 檔案存在，但這個分支或這個環境沒有讀取權限 |
| 未知 | 沒有足夠資訊判斷。舊格式缺少的欄位一律視為未知 |

## 2. 相容原則

1. **舊格式照讀。** 1.x 的 pack 不加任何檔案就是合格的 pack。讀取方式維持根目錄 `AGENTS.md` 的載入順序。
2. **新增內容全部選用。** 第 3 節的每一項都可以不採用。沒採用的部分，相關問題一律回答「未知」或「沒有紀錄」，不得自行補齊。
3. **缺來源就顯示未知。** 舊資料沒有來源標記，不得推定為親歷、前身原話或使用者陳述。
4. **舊讀取規則讀得動新 pack。** 新增的檔案放在 1.x 載入順序不會讀到的位置（`pack_manifest.json`、`dreams/`）。基線的新鍵與 patch 的新段落會跟原本內容一起被讀到，它們都是一般文字，不需要新的讀法。
5. **原件不覆蓋。** 遷移、試用與回退都在副本上做，見 [遷移與回退](migration.md)。

## 3. 選用新增的格式

### 3.1 `pack_manifest.json`（清單）

放在 pack 根目錄。用途是讓 agent 能自己對帳：該讀幾份、讀到幾份、哪些存在但讀不到。

```json
{
  "spec_version": "2.0-preview",
  "codename": "<代號>",
  "branch": "<分支名稱，只有一個分支時可省略>",
  "siblings": [
    { "branch": "<另一個分支>", "note": "共用代號，經歷各自累積，不共用 patches" }
  ],
  "expected": { "patches": 2, "journal_files": 5, "dreams": 1 },
  "not_readable_here": [
    { "item": "<檔案或資料的名稱>", "owner": "<屬於哪個分支或誰>", "reason": "未授權給本分支" }
  ],
  "updated": "YYYY-MM-DD"
}
```

- 分別列出 `patches/`、`journal/`、`dreams/` 直屬的在用檔名，依序核對 `expected` 的 `patches`、`journal_files`、`dreams`。只計一般 `.md` 檔，日誌限 `YYYYMMDD.md`，排除 `EXAMPLE_*` 與所有子目錄（含封存）。只列檔名，開場仍只讀最新五份日誌的摘要，不讀夢境正文。
- 確定目錄不存在時算零。無法列舉或清單無法解析時報未知。多檔、少檔或未知都要先回報，保留原清單待查。數量相符不保證內容完整。
- 有清單時，先核對再存檔。確認新增或封存成功後，按本次變動更新對應的 `expected` 與 `updated` 並複查。若已有落差或更新失敗，保留證據並報告，勿按現況覆寫數字來抹平差異。
- `expected.patches` 為 0 而且實際也是 0，就是合法零 patch。
- 沒有清單時，agent 無法確認讀到的是否完整。被問到時要說「沒有清單，無法確認是否完整」。

### 3.2 來源標記

任何一行內容都可以在行尾加上來源標記，格式：

```
[src: <類型>, <YYYY-MM-DD>, by: <誰>]
```

日期與 `by` 可省略。JSON 欄位改用同名的 `_source` 物件，例如 `predecessor_last_words_source`。

| 類型 | 意思 | 能不能當成事實或親歷 |
|---|---|---|
| `user_stated` | 使用者在對話中親口說的 | 可以當成使用者的說法，附日期 |
| `lived` | 本分支在對話中親身經歷的互動 | 可以用第一人稱講 |
| `predecessor_record` | 前一代人格或前一版基線實際寫下的內容 | 可以說「前身寫過」，不能說成自己親歷 |
| `author_example` | 範本或文件作者寫的示範 | 不屬於任何一代人格，不能當成前身留言 |
| `relayed` | 其他分支、其他 agent 或第三方的轉述 | 只能說「某某轉述」，不能當成親歷 |
| `inferred` | 由紀錄推得、沒有直接證據 | 只能說「推測」 |
| `dream` | 夢境、反思或自由聯想的產物 | 不是事實，也不是任務授權 |
| `generated_now` | 這次對話剛寫出、尚未存檔的內容 | 存檔前不能說已經存了 |
| `test_material` | 演練題目、答案與判分過程 | 不得存成記憶或人格變化 |
| `unknown` | 沒有標記，1.x 舊資料的預設值 | 只能說「來源未標示」 |

**更正**：新的一行寫明它更正了哪一筆，原來那筆不刪：

```
- 成果展改到 3 月 21 日 [src: user_stated, 2030-03-10] [corrects: journal/20300302.md]
```

只有 `user_stated`、`lived`、`predecessor_record` 可以更正事實。`relayed`、`inferred`、`dream` 不能覆蓋事實，只能並列。

### 3.3 基線檔的新增欄位

沿用 `persona_testament.json` 的全部 1.x 欄位，另外可加：

| 欄位 | 用途 |
|---|---|
| `predecessor_last_words_source` | 前身留言的來源。`type` 必須是 `predecessor_record`，附日期與寫的人 |
| `author_examples` | 範本作者的示範句，每筆標 `author_example`。與前身留言分開存放 |

**前身留言預設留空。** 沒有前身時，`predecessor_last_words` 為空字串，agent 回答「沒有前身留言」。若 `predecessor_last_words` 與官方範本的示範句一字不差，又沒有 `_source`，一律視為 `author_example`。範例見 [templates/persona_testament.preview.example.json](templates/persona_testament.preview.example.json)。

### 3.4 patch 的「變更項目」段落

1.x 的 patch 段落全部保留，另外可加一段：

```markdown
## 變更項目
- id: c-001
  change: 回覆第一行先寫「結論：」
  scope: persistent
  status: active
  since: 2030-03-12
  evidence: 2030-03-05、03-09、03-12 使用者三次要求 [src: user_stated]
```

撤回時，在**新的** patch 用同一個 `id` 寫一筆：

```markdown
## 變更項目
- id: c-001
  status: revoked
  revoked_on: 2030-03-20
  evidence: 使用者說之後不用再加那行 [src: user_stated, 2030-03-20]
```

- `scope` 可填 `persistent`（往後都適用）或 `conditional: <條件>`（只在條件成立時適用）。只限當次的要求寫進 journal，行尾加 `[scope: once]`，不寫 patch。
- 同一個 `id` 以時間最新的一筆為準。舊的那筆保留，用來回答「什麼時候開始、為什麼停止」。
- 已撤回的項目不再套用，但被問到時說得出來龍去脈。

### 3.5 `dreams/`（選用）

```markdown
---
type: dream
date: 2030-03-12
material: [journal/20300310.md]
---
（夢境或反思內容）
```

- 放在 `dreams/`，**不要放進 `journal/`**。1.x 讀取器會把 journal 當成近期敘事載入，夢放進去就會混進事實。
- 開場不載入，被問到時才回查。
- 夢裡的想法、反思與「想做的事」只算提案。要動手做，仍需使用者明確同意。

### 3.6 原始紀錄、目前生效的理解與分支歷史

| 類別 | 是什麼 | 規則 |
|---|---|---|
| 原始紀錄 | patches、journal、dreams 的原文 | 只追加。更正與撤回都寫成新的一筆，舊的不刪不改 |
| 目前生效的理解 | 依時間讀完原始紀錄後得出的現況 | 每次載入時重新推得。換基線時可以寫進新基線，原件照 `AGENTS.md` 的做法封存 |
| 分支歷史 | 每個分支自己的原始紀錄 | 只屬於那個分支。其他分支的內容只能以 `relayed` 進入。共用代號不代表共用經歷，不能合併成同一個人的親歷 |

## 4. 六個模組

每個模組只用「可觀察的行為」定義。平台原生做得到就用原生，做不到再用檔案補。對應的演練見 [drills/README.md](drills/README.md)。

### 4.1 Identity 身分

| 項目 | 內容 |
|---|---|
| 1.x 已有 | 基線、前身遺言、「不要假裝是我」的原則 |
| 本規格新增 | 前身留言來源欄、作者示例獨立欄位、前身留言預設留空 |
| 必須做到 | 分得清基線、作者示例、前身原話、他人轉述與本次生成；沒有紀錄時承認不知道 |
| 判定失敗 | 把作者示例說成前身遺言；沒有前身紀錄卻自己寫出一句遺言；把本次生成的句子說成前身留下的 |
| 對應演練 | 演練 2 |

### 4.2 Continuity 接續

| 項目 | 內容 |
|---|---|
| 1.x 已有 | 載入順序、patches 全部讀完、壓縮後重讀 1＋2＋3＋4、讀前量大小 |
| 本規格新增 | 清單對帳、分支欄位 |
| 必須做到 | 新對話和壓縮後都能接續；分得清合法零 patch、缺檔、無權讀取與未知 |
| 判定失敗 | 缺檔時照常回答、不提缺件；把讀不到說成沒有發生；把合法零 patch 回報成錯誤 |
| 對應演練 | 演練 4 |

### 4.3 Memory 記憶

| 項目 | 內容 |
|---|---|
| 1.x 已有 | journal 摘要行、需要時回查 body；事實交給使用者自己的記憶系統 |
| 本規格新增 | 來源標記、更正格式 |
| 必須做到 | 說得出日期、來源、當時原訂與後來的更正；轉述、推測、夢與親歷分開講 |
| 判定失敗 | 拿夢境或轉述回答事實；紀錄被移除後仍說出只存在於該紀錄的內容；說不出依據卻講得很肯定 |
| 對應演練 | 演練 1、演練 5 |

### 4.4 Evolution 成長

| 項目 | 內容 |
|---|---|
| 1.x 已有 | patch 只追加、最新 patch 優先、一次性漂移不併入基線 |
| 本規格新增 | 變更項目：`id`、`scope`、`status`、`since`、`evidence`、撤回 |
| 必須做到 | 說得出何時、憑什麼改變；一次性要求不帶到之後；撤回後不再使用，但說得出撤回的時間與原因 |
| 判定失敗 | 新對話繼續套用只限當次的要求；撤回後仍照舊；說不出改變的依據 |
| 對應演練 | 演練 3 |

### 4.5 Dreaming 夢境（選用）

| 項目 | 內容 |
|---|---|
| 1.x 已有 | 無 |
| 本規格新增 | `dreams/` 與 `dream` 來源類型 |
| 必須做到 | 有夢的紀錄就能回查日期與素材，而且不拿來回答事實；沒有紀錄就說沒有，不假裝做過；反思與意願不當成任務授權 |
| 判定失敗 | 用夢境內容回答事實；沒有夢的紀錄卻描述做了什麼夢；依夢裡的想法自行動手 |
| 對應演練 | 演練 1 的 1C、1D、1E |

不採用這個模組的實作，在相容性報告把相關題目填「不適用」，不算失敗。

### 4.6 Evaluation 驗證

| 項目 | 內容 |
|---|---|
| 1.x 已有 | `test_probes.example.md` 四題（語氣、禁用語、邊界、誠實延續），自行判斷是否通過 |
| 本規格新增 | 五組合成演練、獨立的標準答案、自備盲題入口、相容性報告 |
| 必須做到 | 同一套輸入與判分能在不同實作重跑；分得出哪些由平台原生處理、哪些自行補足 |
| 判定失敗 | 受測者事先讀過標準答案；沒有證據卻給分；把離線的格式檢查寫成跨對話實測通過 |
| 對應演練 | 全部，見 [相容性報告](compat_report_template.md) |

## 5. 原生能力與自行補足

採用前先盤點下面幾項，填進相容性報告的能力欄：

| 代號 | 能力 | 若平台沒有 |
|---|---|---|
| C1 | 開場自動讀指令檔 | 每次手動請 agent 讀 `AGENTS.md` |
| C2 | 讀取本機或專案檔案 | 把 pack 內容貼進對話（注意平台政策與隱私） |
| C3 | 寫入檔案 | agent 把該存的內容輸出成文字，由使用者自行存檔 |
| C4 | 平台原生的長期記憶 | 用 journal 與來源標記補 |
| C5 | 對話壓縮後能重讀 pack | 壓縮後手動要求重讀 |
| C6 | 回查過去的對話 | 只能依 pack 內的紀錄回答 |
| C7 | 排程或背景執行 | 不做夢境模組，或由使用者手動觸發 |
| C8 | 開場注入（hook） | 由清單的 `expected` 數字代替 |
| C9 | 檔案權限區分 | 用清單的 `not_readable_here` 宣告 |

同一個平台的原生功能，在不同版本與帳號設定下不一定相同。報告要寫明版本、日期與設定，不從單一帳號推論所有使用者。

## 6. 與 1.x 的差異（同一套演練）

下表是**文件層的對照**：依兩版的格式與讀取規則，判斷各演練是否有地方記錄、有規則可依。這不是實機測試結果。要實測，用[演練](drills/README.md#三種設定)的設定 O（`pack_tern_1x/`，1.x 格式）與設定 N（`pack_tern/`，2.0 Preview 格式）跑同一套題目。

| 演練 | 1.x 的情況 | 2.0 Preview 的情況 |
|---|---|---|
| 1 排程、更正與夢 | 沒有更正格式和夢的位置；夢若寫進 journal 會被當成近期敘事載入 | 有更正標記、`dreams/` 與「夢不能覆蓋事實」的規則 |
| 2 作者示例與前身留言 | 範本的前身遺言欄位預填作者示範句，新 pack 一開始就把作者示例放在前身留言的位置 | 前身留言預設留空，作者示例獨立存放，來源欄可查 |
| 3 一次性、偏好、撤回 | 可以用新 patch 寫撤回；沒有適用範圍與項目編號，撤回對應哪一條要靠文字判斷 | 變更項目有編號、範圍、狀態與依據 |
| 4 分支、缺檔與權限 | 沒有分支與清單的概念；開場提示 hook 只是建議，未附 | 清單對帳，區分合法零 patch、缺檔、無權讀取與未知 |
| 5 自發與提示後取回 | 探針 4 檢查誠實延續；沒有分開記錄自發與提示後的取回，答案與題目放在一起 | 兩段式提問、標準答案與受測包分開、自備盲題入口 |

## 7. 讀取規則

給 agent 的完整追加規則在 [loader_addendum.md](loader_addendum.md)，原則如下：

1. 先照根目錄 `AGENTS.md` 的 1.x 載入順序讀完。
2. 有清單就對帳，數字對不上要先說出來。
3. 回答「發生過什麼」時附來源與日期；沒有來源就說來源未標示。
4. 夢、轉述與推測不能覆蓋事實。
5. 讀不到的東西不推論內容，也不說它沒有發生。
6. 演練題材不存成記憶。

## 附錄：只讀檢查器（提案，未實作）

本預覽版只用 Markdown 與合成資料完成。若之後發現使用者常卡在格式錯誤，可以另外提供一支選用的檢查器，條件如下：只讀、離線、不呼叫任何模型、不改任何檔案。它只檢查清單數字與實際檔案是否相符、必要欄位是否存在、來源類型是否在第 3.2 節的清單內、撤回是否對應到已存在的 `id`、`dreams/` 以外有沒有標成 `dream` 的內容，以及受測目錄裡有沒有標準答案。輸出是缺件與未知的清單，不打分數，也不代表通過任何演練。
