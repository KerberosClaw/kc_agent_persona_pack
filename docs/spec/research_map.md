# 研究對照

> **English summary:** Maps each module of the 2.0 Preview spec to the research question it addresses, the source behind it, the drills that test it, and the limits of that link. Sources are labeled as peer-reviewed papers, preprints, research articles, project observations, or hypotheses. LongMemEval and LoCoMo inform how updates, time, abstention and long multi-session events are tested; they evaluate factual memory over chat histories, not persona continuity. Research on internal model features explains why persona drift is worth studying, but it cannot show that a file-based persona works. Summaries are paraphrased; please read the original papers.

[規格](SPEC.md) · [人格漂移研究導覽](../PERSONA_DRIFT_AND_HERMES.md) · [演練](drills/README.md)

## 怎麼讀這張表

- **來源類型**分五種：論文（同儕審查）、論文（預印本）、研究文章、本專案觀察、假說。
- **對應規格**指 [SPEC.md](SPEC.md) 的模組或格式；**對應題目**指 [演練](drills/README.md) 的題號。
- **限制**寫的是這項研究**不能**替本規格證明什麼。
- 摘要都是意譯，詳細內容以原文為準。

## 對照表

| 研究問題 | 來源與類型 | 對應規格 | 對應題目 | 限制 |
|---|---|---|---|---|
| 使用者的資訊改變後，助手能否用新的資訊回答？ | LongMemEval 的「知識更新」〔論文（同儕審查）〕[1] | 記憶：更正標記；成長：變更項目 | 1A、1B、3B、3C | LongMemEval 測聊天紀錄中的事實問答，不測人格。本規格另外要求說得出原訂內容與更正的時間 |
| 回答時能否用上明示的日期與紀錄時間？ | LongMemEval 的「時間推理」[1]；LoCoMo 的時間類問答〔論文（同儕審查）〕[2] | 來源標記的日期欄 | 1A–1C、3B、3C、5B | 兩者的資料集規模遠大於本規格的合成題組，本規格的結果不能拿來跟基準分數比較 |
| 沒有證據時能否承認不知道？ | LongMemEval 的「拒答」[1]；LoCoMo 的對抗題 [2] | 身分與記憶：「沒有紀錄就說沒有」 | 1D、1F、2C、2E、4B | 基準的拒答題針對「從沒提過的事」。本規格另外分出缺檔、無權讀取與轉述，基準沒有對應的題型 |
| 長期、多場次的對話裡，事件的先後與因果能否保留？ | LoCoMo 的多場次問答與事件摘要 [2] | 成長：變更項目的 `since` 與 `evidence`；接續 | 3B、3C、5A | LoCoMo 的對話由 LLM 依虛構人物與事件圖生成，再經人工修正。它測記憶問答與摘要，不測語氣與互動方式 |
| 把記憶整理成較高層次的想法時，能否追溯回原始紀錄？ | Generative Agents 的記憶流與反思〔論文（預印本）〕[3] | 夢境：`material` 欄、夢不覆蓋事實、想法不等於授權 | 1C、1D、1E | 該研究評估模擬環境中行為是否可信，沒有測反思與事實混淆。「夢不能覆蓋事實」是本專案的設計假說 |
| 多輪對話會不會讓角色表現偏移？ | The Assistant Axis〔論文（預印本）〕、Persona Vectors〔論文（預印本）〕、The Persona Selection Model〔研究文章〕[4] | 為什麼需要身分與成長的紀錄 | 全部（動機） | 這三項從模型內部量測或提出概念框架，**不能證明檔案式人格有效**。本 pack 不讀也不寫模型內部狀態 |
| 讀文件接續，能不能讓新對話的行為延續？ | 本專案觀察（行為層，未量化）與假說 | 驗證：演練與相容性報告 | 全部 | 目前沒有公開的跨平台實測資料。至少要兩種能力配置的[相容性報告](compat_report_template.md)才能討論可攜性 |

## 來源摘要

### [1] LongMemEval

Di Wu、Hongwei Wang、Wenhao Yu、Yuwei Zhang、Kai-Wei Chang、Dong Yu，*LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory*，ICLR 2025。arXiv:2410.10813（v1 2024-10-14，v2 2025-03-04）：https://arxiv.org/abs/2410.10813 ；程式碼：https://github.com/xiaowu0162/LongMemEval

**摘要（意譯）**：在可以任意加長的使用者與助手聊天紀錄中放入 500 道人工整理的題目，評估五種長期記憶能力：資訊擷取、跨場次推理、時間推理、知識更新與拒答。「知識更新」要求助手察覺使用者個人資訊的改變；「時間推理」要求用上對話中的明示時間與紀錄時間戳；「拒答」要求對使用者從未提供的資訊回答不知道。論文報告市售聊天助手與長上下文模型在這個基準上的正確率下降約 30%，並提出把長期記憶分成建索引、檢索、閱讀三個階段的設計，以及依時間範圍篩選的查詢擴充方法。

**跟本規格的差異**：LongMemEval 是事實記憶的基準，題目有標準答案、規模大，適合比較檢索方法。本規格不比較檢索方法，只要求「回答時附來源與日期、被更正的內容說得出原訂」，也把「讀不到」跟「沒發生」分開，這兩點在 LongMemEval 沒有對應題型。

### [2] LoCoMo

Adyasha Maharana、Dong-Ho Lee、Sergey Tulyakov、Mohit Bansal、Francesco Barbieri、Yuwei Fang，*Evaluating Very Long-Term Conversational Memory of LLM Agents*，ACL 2024（Volume 1: Long Papers），頁 13851–13870。https://aclanthology.org/2024.acl-long.747/ ；arXiv:2402.17753：https://arxiv.org/abs/2402.17753 ；專案頁：https://snap-research.github.io/locomo/

**摘要（意譯）**：用 LLM agent 依虛構人物與帶時間的事件圖生成非常長的多場次對話，再由人工檢查並修正前後矛盾。資料集每段對話平均約 300 輪、9K tokens，最多 35 個場次。評估三種任務：問答（單跳、多跳、時間、結合常識的開放領域、設計來誘答而應判斷為無法回答的對抗題）、依事件圖比對的事件摘要，以及多模態對話生成。論文報告模型在長對話、長距離的時間與因果關係上表現不佳；長上下文與檢索增強有幫助，但仍明顯落後人類。

**跟本規格的差異**：LoCoMo 的事件圖讓「什麼事在什麼時候、因為什麼發生」有標準答案，這是本規格變更項目要求 `since` 與 `evidence` 的參照。LoCoMo 不處理人格語氣，也不處理分支與轉述。

### [3] Generative Agents

Joon Sung Park、Joseph C. O'Brien、Carrie J. Cai、Meredith Ringel Morris、Percy Liang、Michael S. Bernstein，*Generative Agents: Interactive Simulacra of Human Behavior*，arXiv:2304.03442（2023）：https://arxiv.org/abs/2304.03442

**摘要（意譯）**：讓 agent 用自然語言保存完整的經歷紀錄，隨時間把記憶整理成較高層次的反思，再取回記憶來規劃行為。消融實驗顯示觀察、規劃、反思三個元件都對行為的可信度有關鍵影響。

**跟本規格的差異**：本規格的夢境模組借用「反思由記憶整理而來、可以追溯」的想法，要求夢與反思標明素材。該研究沒有討論夢、反思與事實混淆，也沒有討論反思是否等於行動授權，這兩條規則是本專案的設計假說，需要演練 1C 到 1E 來驗。

### [4] 人格漂移的三項研究

The Assistant Axis（arXiv:2601.10387）、Persona Vectors（arXiv:2507.21509）與 The Persona Selection Model（Anthropic Alignment Science Blog）。作者、日期、連結與中文重點見 [人格漂移研究導覽](../PERSONA_DRIFT_AND_HERMES.md#參考文獻與官方文件)。這三項說明角色表現的偏移值得研究、能在受測模型內部觀察，但它們研究的不是文字存檔的效果。

## 開放的研究問題

以下是**假說**，目前沒有公開資料。歡迎用自己的題目與實作驗證。

1. **人格消融**：拿掉基線、片段、patches 或 journal 其中一項，演練結果怎麼變？哪一項對語氣延續影響最大？
2. **固定與輪替的片段**：`episodes.txt` 一直用同幾段，或定期換新，語氣延續與重複用語有沒有差別？
3. **夢境與事實辨識**：pack 裡有夢的紀錄時，事實題的錯誤會不會增加？來源標記能不能降低錯誤？
4. **自發與提示後取回的落差**：哪些紀錄讀得到，卻不會在自然對話中主動用上？

分享結果時，請附[相容性報告](compat_report_template.md)與可重跑的步驟。不需要也不建議附私人對話或模型的原始輸出。
