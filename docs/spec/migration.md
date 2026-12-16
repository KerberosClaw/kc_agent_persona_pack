# 遷移與回退演練

> **English summary:** How to try the 2.0 Preview spec on an existing 1.x pack without risking it. Keep an untouched backup and a clean upgrade copy in independent private directories. Include ignored files. Changing Git branches in one directory does not isolate data. For every trial use a fresh disposable copy of the backup (O) or upgrade copy (M/N). Keep probes and scoring material outside trial folders. With explicit approval, archive the original and apply only verified changes from the clean upgrade copy, preserving the original Git checkout.

[規格](SPEC.md) · [追加讀取規則](loader_addendum.md) · [演練](drills/README.md)

## 原則

1. **只在副本上改。** 原本的 pack 在你決定採用之前，一個字都不動。
2. **只加不改。** 新增清單、來源標記、變更項目段落與 `dreams/`；舊的 patch、journal 與基線原文不改寫。
3. **舊格式要讀得回來。** 試用版要同時通過兩種讀法：1.x 的載入順序，以及加上追加規則的讀法。
4. **回退等於刪副本。** 因為原件沒動過，回退不需要還原任何東西。

## 步驟

以下用 `my_pack/` 代表你原本的 pack 資料夾，名稱照你自己的改。

### 1. 備份與建副本

先暫停寫入，在原目錄外的私人位置建立獨立備份，核對後設為唯讀。再從備份建立乾淨的升版副本。每個目的地都用全新目錄，包含隱藏檔與 Git 忽略的人格資料，排除 Git 中繼資料。檢查連結、設定與存檔路徑，避免指回原件、其他副本或共用儲存區。無法隔離就先停下。

在同一目錄切 Git 分支仍會共用被忽略的檔案。只靠 clone 也會漏掉這些檔案。

### 2. 在副本上加選用內容

照你需要的模組挑著加，不必一次全加：

| 想驗的模組 | 在副本上加什麼 |
|---|---|
| 接續 | `pack_manifest.json`，`expected` 填目前實際的份數 |
| 身分 | 基線加 `predecessor_last_words_source`；作者示範句搬進 `author_examples` |
| 記憶 | 之後新寫的 journal 行尾加 `[src: ...]`；舊行不補標，讓它維持「來源未標示」 |
| 成長 | 之後新寫的 patch 加「變更項目」段落 |
| 夢境 | 有需要才建 `dreams/` |

前身留言要特別小心：如果你不確定 `predecessor_last_words` 是前身寫的，還是當初從範本帶過來的，**不要補 `_source`**。讓它維持未知，比標錯好。

### 3. 讀回

每次獨立試驗都另製拋棄式副本，受測者只能存取該副本。原件、備份與乾淨的升版副本都不給受測者寫入。交付試跑副本前，先將其中的 `test_probes.md`、答案、題本、評分資料和公開演練目錄全部移出受測者可讀範圍，由測試者另行保管。依[演練說明](drills/README.md#三種設定)隔離對話與記憶。

| 設定 | 副本來源 | 讀取規則 |
|---|---|---|
| O | 1.x 備份 | 原 1.x |
| M | 乾淨的升版副本 | 原 1.x，移除試跑目錄內的追加規則 |
| N | 乾淨的升版副本 | 1.x 加上追加規則 |

### 4. 比較

用相同的 `test_probes.md` 和[自備盲題](drills/byo_blind_template.md)比較三組，確認語氣、邊界與新模組表現。確認 M 仍能按舊規則讀取。證據另存到私人位置，結果填進[相容性報告](compat_report_template.md)，再丟棄試跑目錄。確認原件與乾淨的升版副本從試跑前到試跑後沒有變動。若期間已新增正式紀錄，先重新準備升版副本再驗證。

### 5. 決定

| 結果 | 做法 |
|---|---|
| 試用副本比較好 | 採用：保留原件的唯讀備份。只把乾淨的升版副本相對備份的已核准變更套回原工作區，保留原目錄、Git 中繼資料與存檔設定，核對儲存庫位置與檔案差異。絕不採用試跑目錄 |
| 沒差別或變差 | 回退：刪掉試用副本。原件沒動過，不需要還原 |
| 有些模組有用、有些沒有 | 開一個新的試用副本，只加有用的部分，從步驟 2 重來 |

採用是會改寫正式資料的動作。agent 不應自行執行，要由使用者明確同意。

## 隱私提醒

- 本 repo 的 `.gitignore` 預設忽略根目錄的人格資料，公開文件目錄等有例外，`pack_manifest.json` 與 `dreams/` 也一樣不會被追蹤。
- 試用副本與備份含有跟原件一樣的私人內容，放的位置與備份方式照原件的標準處理。
- 演練用的合成 pack（`docs/spec/drills/pack_tern/`）是公開範例，不要把你自己的內容放進 `docs/`。
