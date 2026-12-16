# Persona Pack 2.0 — 人格延續規格（Preview）

> **English summary:** An optional preview specification that turns Persona Pack's method into something other frameworks can adopt and verify. It adds no installer, database or service: only Markdown, optional fields, synthetic drills, an answer key kept apart from the test pack, and a compatibility report. Existing packs keep working unchanged. Start with the [English spec](SPEC_en.md) or paste the starter prompt below into your own agent.

[規格](SPEC.md) · [English spec](SPEC_en.md) · [英文起手示例](#starter-prompt-english) · [回 README](../../README_zh.md)

## 這是什麼

Persona Pack 原本回答「怎麼讓人格在下一個對話回來」。2.0 Preview 多回答兩件事：

1. **一次改變的依據、範圍與撤銷能不能說清楚。** 例如某個習慣從哪天開始、因為什麼、後來有沒有撤回；某句話是前身寫的、範本作者寫的，還是別人轉述的。
2. **換了框架之後，能不能用同一套題目驗證。** 不管你用的是哪個 agent 平台，都能拿同一份合成資料、同一套判分規則，產出一份可以互相比對的相容性報告。

規格分六個模組：身分、接續、記憶、成長、夢境（選用）、驗證。每個模組只寫「應該看到什麼行為」，不指定實作方式。平台原生做得到就用原生，做不到再用檔案補。

## 狀態

- 目前提供 2.0 預覽規格，清單與報告使用 `2.0-preview`。既有 1.x 人格包可照常使用。
- 根目錄的 `AGENTS.md`、範本與探針都沒有改。不採用這份規格，pack 的用法完全照舊。
- 文件裡的相容性示例是**模擬**的，目前沒有附任何實測結果。

## 三種用法

| 你想做的事 | 從哪裡開始 |
|---|---|
| 只想了解規格 | [SPEC.md](SPEC.md)（[English](SPEC_en.md)） |
| 想知道你的 agent 做得到多少 | 把下面的起手示例貼給你的 agent |
| 想把現有的 pack 換成新格式 | [遷移與回退演練](migration.md)，全程在副本上做 |

## 起手示例

把下面這段貼給你的 agent。它會先盤點自己的能力，再幫你準備演練。演練題目由你在新的對話裡問，因為準備演練的那個對話已經讀過標準答案。

```
請先盤點你現在能用的能力：有沒有角色或人格設定、能不能讀寫檔案、
有沒有長期記憶、能不能回查以前的對話、對話被壓縮後會不會重讀設定。

接著讀 docs/spec/SPEC.md，告訴我三件事：哪些要求你原生就做得到、
哪些需要另外補、哪些目前沒辦法驗證。用什麼方法補由你依環境決定，
但要新增任何檔案或權限之前，先列出來讓我確認。不要改動我現有的人格設定。

然後照 docs/spec/drills/README.md 幫我準備受測目錄。你讀過標準答案，
所以你不當受測者：每個獨立單元由我另開隔離對話提問，隔離出題與評分端、其他組別、跨串記憶、搜尋和舊答案，指定追問留在同一串。隔離不了就標未盲測，問完再請你照 answer_key.md
判分，填一份 docs/spec/compat_report_template.md。

如果你沒辦法寫入檔案，就把該存的內容整理成文字交給我，不要說已經存好了。
```

<a id="starter-prompt-english"></a>

**English starter prompt:**

```
First, take stock of what you can do right now: whether you have a persona or
character setting, whether you can read and write files, whether you have
long-term memory, whether you can look up past conversations, and whether you
re-read your setup after a conversation is compacted.

Then read docs/spec/SPEC_en.md and tell me three things: which requirements you
meet natively, which need something added, and which you cannot verify yet.
Choose how to fill the gaps for your own environment, but list any new file or
permission and get my confirmation first. Do not change my existing persona.

Next, follow docs/spec/drills/README.md to prepare a test folder. You have read
the answer key, so you are not the test subject: I will ask the questions in
fresh contexts isolated from graders, answer keys, search, shared memory and
other trials. Keep intended follow-ups together. Mark any unisolated run as
non-blind. I will then ask you to score them with answer_key.md and fill in
docs/spec/compat_report_template.md.

If you cannot write files, give me the text to save. Never say something is
saved when it is not.
```

## 檔案地圖

```
docs/spec/
├── README.md                              # 本頁
├── SPEC.md / SPEC_en.md                   # 2.0 Preview 六模組規格（中文／英文）
├── loader_addendum.md                     # 給 agent 讀的追加讀取規則
├── migration.md                           # 遷移與回退演練（全程用副本）
├── research_map.md                        # 研究問題、來源、對應規格與限制
├── compat_report_template.md              # 相容性報告填空表
├── compat_report_example_simulated.md     # 模擬示例，不是實測
├── templates/
│   └── persona_testament.preview.example.json   # 前身留言預設留空的基線範本
└── drills/
    ├── README.md                          # 給測試者：怎麼跑、題目、變體
    ├── answer_key.md                      # 標準答案與判分，不要放進受測目錄
    ├── byo_blind_template.md              # 自備盲題範本
    ├── pack_tern/                         # 受測用的合成 pack，2.0 Preview 格式（人物與日期皆虛構）
    └── pack_tern_1x/                      # 同一段情節的 1.x 格式版，用來比較新舊差異
```

## 跟 1.x 的關係

- 1.x 的 pack 不加任何檔案就符合這份規格的讀法，缺少的欄位一律視為「未知」。
- 新增的內容全部選用，可以只挑一個模組試。
- 兩版在同一套演練上的差別，見 [SPEC.md 第 6 節](SPEC.md#6-與-1x-的差異同一套演練)。
