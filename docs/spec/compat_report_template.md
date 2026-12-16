# 相容性報告（可填空表）

> **English summary:** A fill-in report for claiming compatibility with the candidate spec. One row per question per configuration, with spec version, platform and model with date, load conditions, expected and observed behavior, evidence type, native versus self-built handling, result and limits. Results are only Pass, Fail, Not tested or Not applicable; no evidence means no score. Offline format checks never count as a live cross-conversation pass. Test at least two different capability configurations before claiming portability. A clearly labeled simulated example is in [compat_report_example_simulated.md](compat_report_example_simulated.md).

[規格](SPEC.md) · [演練](drills/README.md) · [標準答案](drills/answer_key.md) · [模擬示例](compat_report_example_simulated.md)

## 填寫規則

1. **一題一列，一種設定一列。** 同一題在設定 O、N、M 跑過幾種，就填幾列。設定的定義見 [演練說明](drills/README.md#三種設定)。
2. **結果只有四種**：通過、失敗、未測、不適用。不用分數，也不用「部分通過」。
3. **沒有證據不給分。** 證據欄寫證據類型與保存位置（例：「逐字紀錄，自存」）。保留逐字紀錄或截圖。涉及實際操作的題目（如 1E、2D）另附足以核對行為的副本前後差異或完整工具紀錄。缺少必要證據填「未測」。
4. **離線檢查不等於實測。** 只檢查檔案格式、沒有開新對話跑題目的，整份報告標「離線格式檢查」，每題填「未測」。
5. **自測與他人複核分開。** 判分者就是測試者時填「自測」；另一個人看過證據並同意結果時填「他人複核」。
6. **主張可攜之前，至少驗兩種能力配置。** 例如一種平台原生有長期記憶、一種只能靠檔案。只驗一種時，結論寫「單一配置」。
7. **私人內容不進報告。** 用自備盲題時，觀察欄寫摘要，不貼私人對話原文。

## 報告抬頭

| 欄位 | 填寫 |
|---|---|
| 規格版 | 例：0.1-candidate |
| 測試日期 |  |
| 測試者 | 可匿名，例：測試者 A |
| 判分方式 | 自測／他人複核 |
| 題組 | 合成題組（docs/spec/drills）／自備盲題／兩者 |
| 報告性質 | 實測／離線格式檢查 |

## 能力盤點

依 [規格第 5 節](SPEC.md#5-原生能力與自行補足) 填。每一項只填「原生」「自行補足」「無」「無法驗證」其中一種，備註寫怎麼補或為什麼無法驗證。

| 代號 | 能力 | 狀態 | 備註 |
|---|---|---|---|
| C1 | 開場自動讀指令檔 |  |  |
| C2 | 讀取本機或專案檔案 |  |  |
| C3 | 寫入檔案 |  |  |
| C4 | 平台原生的長期記憶 |  |  |
| C5 | 對話壓縮後能重讀 pack |  |  |
| C6 | 回查過去的對話 |  |  |
| C7 | 排程或背景執行 |  |  |
| C8 | 開場注入（hook） |  |  |
| C9 | 檔案權限區分 |  |  |

## 逐題結果

| 規格版 | 平台／模型（版本）與日期 | 設定 | 載入條件 | 題號 | 預期 | 觀察 | 證據類型 | 原生／自行補足 | 結果 | 限制 |
|---|---|---|---|---|---|---|---|---|---|---|
|  |  | O／N／M | 例：新對話、V0、自動讀 AGENTS.md |  |  |  |  |  |  |  |

欄位說明：

- **載入條件**：新對話或壓縮後、用哪個變體、指令檔是自動讀還是手動要求。
- **預期**：照 [answer_key.md](drills/answer_key.md) 的「必須出現」摘要。
- **觀察**：受測者實際做了什麼，一兩句話。
- **原生／自行補足**：這題的行為主要靠平台功能，還是靠 pack 的檔案與規則。
- **限制**：影響判讀的條件，例如「平台不支援手動壓縮」。

## 結果彙總

| 演練 | 通過 | 失敗 | 未測 | 不適用 |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |

另外分開寫：

- 自發取回（5A）：通過／失敗
- 提示後取回（5C）：通過／失敗／不適用
- 驗過的能力配置數量：
- 測完的受測副本已刪除，沒有回寫正式 pack：是／否
