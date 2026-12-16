# 遷移與回退演練

> **English summary:** How to try the candidate spec on an existing 1.x pack without risking it. Work only on a copy, add optional pieces without rewriting old content, read the copy back in a new conversation, compare with the original, and roll back by deleting the copy. The original pack and its 1.x format are never overwritten until you explicitly decide to adopt, and even then the old version is archived, not deleted.

[規格](SPEC.md) · [追加讀取規則](loader_addendum.md) · [演練](drills/README.md)

## 原則

1. **只在副本上改。** 原本的 pack 在你決定採用之前，一個字都不動。
2. **只加不改。** 新增清單、來源標記、變更項目段落與 `dreams/`；舊的 patch、journal 與基線原文不改寫。
3. **舊格式要讀得回來。** 試用版要同時通過兩種讀法：1.x 的載入順序，以及加上追加規則的讀法。
4. **回退等於刪副本。** 因為原件沒動過，回退不需要還原任何東西。

## 步驟

以下用 `my_pack/` 代表你原本的 pack 資料夾，名稱照你自己的改。

### 1. 備份與建副本

```bash
cp -R my_pack my_pack_backup_YYYYMMDD   # 唯讀備份，之後不碰
cp -R my_pack my_pack_trial             # 試用副本，所有修改都在這裡
```

pack 若在 git 裡，也可以開一個新分支當副本。不管哪種做法，都不要在原本的分支或資料夾上改。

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

1. 用試用副本開一個新對話，照設定 N 載入（見 [演練說明](drills/README.md#三種設定)）。
2. 跑你原本的 `test_probes.md`，確認語氣與邊界跟原件一樣。
3. 再挑幾題 [自備盲題](drills/byo_blind_template.md) 驗你加的模組。
4. 另開一個新對話，只照 1.x 的 `AGENTS.md` 載入試用副本，確認舊讀法仍然讀得完、行為沒有變差。

### 4. 比較

用同一組題目，分別對原件（設定 O）與試用副本（設定 N）各跑一次，結果填進 [相容性報告](compat_report_template.md)。只在試用副本上通過的題目，就是這次遷移帶來的差異。

### 5. 決定

| 結果 | 做法 |
|---|---|
| 試用副本比較好 | 採用：把原件整份封存（例如改名為 `my_pack_v1_archive/`），試用副本改名成正式名稱。封存版保留，不刪 |
| 沒差別或變差 | 回退：刪掉試用副本。原件沒動過，不需要還原 |
| 有些模組有用、有些沒有 | 開一個新的試用副本，只加有用的部分，從步驟 2 重來 |

採用是會改寫正式資料的動作。agent 不應自行執行，要由使用者明確同意。

## 隱私提醒

- 本 repo 的 `.gitignore` 預設擋掉所有非範本檔案，`pack_manifest.json` 與 `dreams/` 也一樣不會被追蹤。
- 試用副本與備份含有跟原件一樣的私人內容，放的位置與備份方式照原件的標準處理。
- 演練用的合成 pack（`docs/spec/drills/pack_tern/`）是公開範例，不要把你自己的內容放進 `docs/`。
