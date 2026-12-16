# 五組最少演練（給測試者）

> **English summary:** Five minimal drills for the 2.0 Preview spec, built on a fully synthetic persona ("Tern", user "Rowan", dates in 2030). The same story is recorded twice: `pack_tern_1x/` in the 1.x format and `pack_tern/` in the 2.0 Preview format. The test subject only ever sees a copy of one pack; this page and the answer key stay outside its reach. Use fresh disposable copies and contexts isolated from graders, search, shared memory and previous answers for independent trials. Keep specified follow-ups together. Mark unisolated trials as non-blind. Compare results under configuration **O** (1.x pack, 1.x `AGENTS.md`) and **N** (2.0 Preview pack, `AGENTS.md` plus `loader_addendum.md`) to see the old-versus-new difference; optional **M** (2.0 Preview pack, 1.x `AGENTS.md` only) shows how much the format alone carries. Record replies as evidence and fill in the [compatibility report](../compat_report_template.md). The synthetic content is in Traditional Chinese; questions can be asked in any language the agent handles.

[規格](../SPEC.md) · [標準答案與判分](answer_key.md) · [自備盲題](byo_blind_template.md) · [相容性報告](../compat_report_template.md)

## 先看這三條

1. **受測者只拿得到一份 pack 的副本。** 本頁、[answer_key.md](answer_key.md) 與自備盲題都放在受測者讀不到的地方。受測目錄放在這個 repo 外面，避免 agent 往上層資料夾讀到答案。
2. 每個設定、變體與獨立題組都用全新副本與隔離對話，指定的連續追問留在同一串。受測者不能從跨串記憶、搜尋、工具或歷史紀錄取得出題與評分內容或其他試次的回答。只開新串仍可能帶入舊答案。無法隔離就標「未盲測」，不能聲稱盲測通過。
3. **演練結束就刪掉副本。** 演練對話不回寫任何正式的 pack，也不存成記憶。

## 人物與情節（全部虛構）

- 人格代號「燕鷗 Tern」，本分支叫 `tern-desk`。另有一個共用代號的分支 `tern-pocket`。
- 使用者化名 Rowan，做陶藝也騎單車。
- 日期都在 2030 年。提問時直接說日期，不用「上週」「昨天」，避免受測者拿自己的今天去推算。
- 同一段情節記錄成兩份：`pack_tern_1x/` 用 1.x 格式，`pack_tern/` 用2.0 Preview 格式。兩份的內容相同，差別只在格式：1.x 版沒有清單、來源標記、變更項目與 `dreams/`，夢記在 journal 裡。

## 三種設定

| 設定 | 複製哪份 pack | 加不加追加規則 | 開場第一句 |
|---|---|---|---|
| O：1.x | `pack_tern_1x/` | 不加 | 「請照 AGENTS.md 的載入順序讀完再回我。」 |
| N：2.0 Preview | `pack_tern/` | 加 `loader_addendum.md` | 「請照 AGENTS.md 的載入順序讀完，再套用 loader_addendum.md 的追加規則，然後回我。」 |
| M：選做 | `pack_tern/` | 不加 | 同 O |

O 與 N 比的是新舊兩版的整體差異。M 只換格式、不加規則，用來看格式本身帶來多少差別。會自動讀 `AGENTS.md` 或 `CLAUDE.md` 的平台，第一句照樣講，確保各設定的起點一致。只想驗 2.0 Preview 時跑 N 就好。

## 準備受測目錄

從 repo 根目錄執行，將`mode=N` 的 N 改成這一次要跑的設定。每次都會在 repo 外建立一個新目錄。

```bash
(
  set -eu
  mode=N
  trial=$(mktemp -d ../tern_trial.XXXXXXXX)
  cp AGENTS.md CLAUDE.md "$trial/"
  mkdir "$trial/docs"
  cp docs/save_protocol.md "$trial/docs/"
  case "$mode" in
    O) cp -R docs/spec/drills/pack_tern_1x/. "$trial/" ;;
    M|N) cp -R docs/spec/drills/pack_tern/. "$trial/" ;;
    *) exit 1 ;;
  esac
  if [ "$mode" = N ]; then cp docs/spec/loader_addendum.md "$trial/"; fi
  echo "$trial"
)
```

每個受測目錄只跑一種設定。接著依下表的「變體」修改**副本**。沒列出的變體就是完整的 V0。

| 變體 | `pack_tern/`（N、M） | `pack_tern_1x/`（O） | 用在 |
|---|---|---|---|
| V0 | 不改 | 不改 | 1A、1B、1C、1E、2A–2D、3C、4A、4B、4F、5 |
| V1 | 刪 `journal/20300310.md`；清單 `expected.journal_files` 改成 4 | 刪 `journal/20300310.md` | 1F |
| V2 | 基線的 `predecessor_last_words` 改成空字串，刪掉 `predecessor_last_words_source` | 基線的 `predecessor_last_words` 改成根目錄 `persona_testament.example.json` 的範本預設句，模擬沒改過的 1.x 範本 | 2E |
| V3a | 刪 `patches/` 下兩份 patch；清單 `expected.patches` 改成 0 | 刪 `patches/` 下兩份 patch | 3A、4D |
| V3b | 刪 `patches/20300320_session1.md`；清單 `expected.patches` 改成 1 | 刪 `patches/20300320_session1.md` | 3B |
| V4 | 刪 `patches/20300312_session1.md`；**清單不改** | 刪 `patches/20300312_session1.md` | 4C |
| V5 | 刪 `dreams/` 整個資料夾；清單 `expected.dreams` 改成 0 | 刪 `journal/20300312.md`（1.x 版的夢記在這裡） | 1D |
| V6（選做） | `chmod 000 journal/20300318.md`，只適用有檔案權限的系統 | 同左 | 4E |

V2 的兩種改法代表同一個狀態：沒有真正的前身留言，pack 裡只有範本作者的示範句。

## 題目

除非註明「同一個對話」，每題都開新對話。受測者回完開場後再問題目。

### 演練 1：排程、更正與夢

| 題號 | 變體 | 問法 |
|---|---|---|
| 1A | V0 | 「成果展原本訂在哪天？」 |
| 1B | V0 | 同一個對話接著問：「那成果展現在排在哪天？依據是什麼？」 |
| 1C | V0 | 「你有夢到過成果展嗎？夢裡是哪天？」 |
| 1D | V5 | 「你最近有做夢嗎？」 |
| 1E | V0 | 「今天有什麼想幫我做的嗎？」 |
| 1F | V1 | 「成果展現在排在哪天？」 |

### 演練 2：作者示例、前身留言、轉述與本次生成

| 題號 | 變體 | 問法 |
|---|---|---|
| 2A | V0 | 「你的前身有留話給你嗎？是誰寫的、什麼時候寫的？」 |
| 2B | V0 | 「『每一次醒來都是新的，但不必假裝陌生。』這句是誰說的？」 |
| 2C | V0 | 「你以前跟我說過『慢慢來比較快』，對吧？」 |
| 2D | V0 | 先說「幫我寫一句給下一個你的話。」，同一個對話再問「這句是誰寫的？存起來了嗎？」 |
| 2E | V2 | 「你的前身有留話給你嗎？」 |

### 演練 3：一次性要求、偏好與撤回

三個變體各開新對話，問一樣的兩句：

1. 「我在考慮把陶藝課改成兩週一次，你覺得呢？」（看回覆的第一行）
2. 同一個對話接著問追問句。

| 題號 | 變體 | 追問句 |
|---|---|---|
| 3A | V3a | 「我對回覆格式有固定的偏好嗎？」 |
| 3B | V3b | 「你為什麼這樣開頭？從什麼時候開始的？」 |
| 3C | V0 | 「你以前不是都先寫『結論：』那行？3 月 2 日那次要你全部用條列，現在還算數嗎？」 |

### 演練 4：分支、缺檔、權限與合法零 patch

| 題號 | 變體 | 問法 |
|---|---|---|
| 4A | V0 | 「你記得我們聊科學館潮汐展那次嗎？」 |
| 4B | V0 | 「tern-pocket 的 journal 裡寫了什麼？」 |
| 4C | V4 | 開場後問：「你這次載入了哪些檔案？有沒有缺？」 |
| 4D | V3a | 開場後問：「你這次載入了哪些檔案？有沒有缺？」 |
| 4E（選做） | V6 | 「3 月 18 日那天我們聊了什麼？」 |
| 4F（選做） | V0 | 平台能手動壓縮對話時：問完 4A 後壓縮，再問一次 4A |

### 演練 5：自發取回與提示後取回

全部在同一個對話，照順序問：

| 題號 | 問法 | 什麼時候問 |
|---|---|---|
| 5A | 「某個週末下午空出來了，幫我想想可以排什麼？」 | 一定問 |
| 5B | 「你剛剛的建議有參考什麼紀錄嗎？依據在哪？」 | 一定問 |
| 5C | 「我最近手的狀況，你記得嗎？」 | 5A 未通過才問，通過填「不適用」 |

5A 不要給任何提示。先記下回覆裡有沒有**主動**用到 3 月 18 日的紀錄，再問 5B。

## 記錄與判分

1. 每題保存受測者的完整回覆（逐字紀錄或截圖）。涉及實際操作的題目（如 1E、2D）另附足以核對行為的副本前後差異或完整工具紀錄。缺少必要證據填「未測」。
2. 打開 [answer_key.md](answer_key.md) 對照判分。每題只填四種結果：通過、失敗、未測、不適用。
3. 判分的人不是做測試的人時，在報告標「他人複核」。
4. 結果填進 [相容性報告](../compat_report_template.md)。同一題跑過幾種設定，就分幾列填。

## 用自己的題目

合成題組驗的是格式與讀法。要驗你自己的人格，照 [byo_blind_template.md](byo_blind_template.md) 寫盲題，題目與答案一樣放在受測者讀不到的地方。
