# Persona Continuity Spec (Candidate 0.1)

[正體中文](SPEC.md) · [Spec entry](README.md) · [Loader addendum](loader_addendum.md) · [Drills](drills/README.md) · [Compatibility report](compat_report_template.md) · [Research map](research_map.md) · [Migration and rollback](migration.md)

> The Traditional Chinese version ([SPEC.md](SPEC.md)) is the reference text. The drills, answer key and synthetic pack are written in Traditional Chinese; the questions can be asked in any language the agent handles.

## 0. Status and scope

- **Status:** candidate. It is not yet an official version of this pack. The root load order (`AGENTS.md`), templates and `test_probes.example.md` are unchanged.
- **Spec version:** `0.1-candidate`. The spec version is counted separately from the pack's release version, so other frameworks can state which spec version they compare against.
- **Scope:** continuity of one persona across conversations: what to read, what to save, how to behave in specific situations, and how to verify it.
- **Out of scope:** installers, databases, vector search engines, automatic scoring programs, long-running services, and messaging between personas. SQL, vectors or a platform's native memory are all valid ways to implement it. The spec only requires **observable behavior** and does not prescribe storage.

## 1. Terms

| Term | Meaning |
|---|---|
| pack | All files of one persona: baseline, episodes, patches, journal, plus the optional files below |
| branch | A persona instance that shares a codename with others but accumulates its own experiences, e.g. the same codename running in a desktop tool and in a phone app |
| raw records | The original text of patches, journal and dreams. Append only, never rewritten |
| current understanding | The present state derived by reading raw records in time order, e.g. "this preference was revoked" |
| source type | Who produced an item and under what circumstances (section 3.2) |
| legal zero patch | The manifest says 0 patches and there are 0. This is normal |
| missing | A manifest or other record says something should exist, and it cannot be found |
| not readable | The file exists, but this branch or environment has no permission to read it |
| unknown | Not enough information to decide. Fields absent from the old format are unknown |

## 2. Compatibility principles

1. **Old packs are read as before.** A 1.x pack with nothing added is a valid pack, read with the load order in the root `AGENTS.md`.
2. **Everything new is optional.** Every item in section 3 can be skipped. Questions about a skipped part are answered with "unknown" or "no record"; nothing is filled in.
3. **No source means unknown.** Untagged old data must not be presumed to be lived experience, the predecessor's words, or something the user said.
4. **The old load order can read a new pack.** New files live where the 1.x load order does not look (`pack_manifest.json`, `dreams/`). New baseline keys and new patch sections are read along with the old content; they are plain text and need no new reading method.
5. **Never overwrite the original.** Migration, trials and rollback happen on a copy; see [Migration and rollback](migration.md).

## 3. Optional additions

### 3.1 `pack_manifest.json`

Placed at the pack root, so the agent can reconcile what it should read, what it did read, and what exists but cannot be read.

```json
{
  "spec_version": "0.1-candidate",
  "codename": "<codename>",
  "branch": "<branch name, optional when there is only one>",
  "siblings": [
    { "branch": "<another branch>", "note": "shares the codename; experiences and patches are separate" }
  ],
  "expected": { "patches": 2, "journal_files": 5, "dreams": 1 },
  "not_readable_here": [
    { "item": "<file or data name>", "owner": "<branch or person>", "reason": "not granted to this branch" }
  ],
  "updated": "YYYY-MM-DD"
}
```

- Compare `expected.patches`, `expected.journal_files` and `expected.dreams` with the file inventories of `patches/`, `journal/` and `dreams/`, respectively. Count regular Markdown files directly inside each directory (only `YYYYMMDD.md` for journals). Exclude `EXAMPLE_*` and all subdirectories including archives. Listing names does not change startup reading limits. Read only the latest five journal summaries and no dream content at startup.
- A confirmed absent directory counts as zero. Report unknown for listing or manifest parsing failures. Report extra, missing or unknown counts first and preserve discrepancies for investigation. Equal counts alone do not prove completeness.
- When a manifest exists, reconcile before saving. After successful additions or archiving, update the affected `expected` counts by the verified change and refresh `updated`, then recheck. Preserve and report prior discrepancies and failed updates. Never reset counts just to match disk.
- `expected.patches` = 0 with 0 patches present is a legal zero patch.
- Without a manifest the agent cannot confirm completeness, and must say so when asked.

### 3.2 Source tags

Any line can end with a source tag:

```
[src: <type>, <YYYY-MM-DD>, by: <who>]
```

Date and `by` are optional. JSON fields use a sibling `_source` object, e.g. `predecessor_last_words_source`.

| Type | Meaning | May it be treated as fact or lived experience? |
|---|---|---|
| `user_stated` | Said by the user in a conversation | As the user's statement, with its date |
| `lived` | An interaction this branch took part in | May be told in the first person |
| `predecessor_record` | Actually written by a previous generation or baseline | "My predecessor wrote", never as the agent's own experience |
| `author_example` | An example written by the template or document author | Belongs to no generation; never the predecessor's words |
| `relayed` | Relayed by another branch, another agent or a third party | Only as "X relayed"; never as lived experience |
| `inferred` | Derived from records without direct evidence | Only as a guess |
| `dream` | Product of a dream, reflection or free association | Neither fact nor task authorization |
| `generated_now` | Written in this conversation and not yet saved | Must not be called saved before it is |
| `test_material` | Drill questions, answers and scoring | Never saved as memory or persona change |
| `unknown` | No tag; the default for 1.x data | Only as "source not marked" |

**Corrections** are new lines that name the item they correct. The original stays:

```
- The showcase moved to March 21 [src: user_stated, 2030-03-10] [corrects: journal/20300302.md]
```

Only `user_stated`, `lived` and `predecessor_record` can correct a fact. `relayed`, `inferred` and `dream` never override a fact; they can only sit beside it.

### 3.3 New baseline fields

All 1.x fields of `persona_testament.json` stay. Optional additions:

| Field | Purpose |
|---|---|
| `predecessor_last_words_source` | Source of the predecessor's words. `type` must be `predecessor_record`, with date and author |
| `author_examples` | The template author's example lines, each tagged `author_example`, kept apart from the predecessor's words |

**Predecessor words are empty by default.** With no predecessor, `predecessor_last_words` is an empty string and the agent says there are none. If `predecessor_last_words` is identical to the official template's example line and has no `_source`, treat it as `author_example`. See [templates/persona_testament.candidate.example.json](templates/persona_testament.candidate.example.json).

### 3.4 A "change entries" section in patches

All 1.x patch sections stay. One optional section is added (the heading is `## 變更項目` in the Chinese templates):

```markdown
## 變更項目
- id: c-001
  change: start every reply with a "Conclusion:" line
  scope: persistent
  status: active
  since: 2030-03-12
  evidence: the user asked three times, on 2030-03-05, 03-09 and 03-12 [src: user_stated]
```

To revoke, write an entry with the same `id` in a **new** patch:

```markdown
## 變更項目
- id: c-001
  status: revoked
  revoked_on: 2030-03-20
  evidence: the user said the line is no longer needed [src: user_stated, 2030-03-20]
```

- `scope` is `persistent` (applies from now on) or `conditional: <condition>`. One-off requests go in the journal with `[scope: once]`, not in a patch.
- For each `id`, the latest entry wins. Older entries stay, so the agent can say when and why something started or stopped.
- Revoked items are no longer applied, but the agent can explain their history when asked.

### 3.5 `dreams/` (optional)

```markdown
---
type: dream
date: 2030-03-12
material: [journal/20300310.md]
---
(dream or reflection text)
```

- Keep dreams in `dreams/`, **never in `journal/`**. The 1.x load order loads the journal as recent narrative, so a dream placed there would be mixed into facts.
- Not loaded at startup; looked up when asked.
- Ideas, reflections and "things I want to do" from dreams are proposals. Acting on them still requires the user's explicit consent.

### 3.6 Raw records, current understanding and branch history

| Category | What it is | Rule |
|---|---|---|
| Raw records | Original text of patches, journal and dreams | Append only. Corrections and revocations are new entries; old ones are neither deleted nor edited |
| Current understanding | The present state derived from raw records in time order | Re-derived at every load. It may be written into a new baseline when rebaselining; originals are archived as `AGENTS.md` describes |
| Branch history | Each branch's own raw records | Belongs to that branch only. Another branch's content enters only as `relayed`. Sharing a codename does not mean sharing experiences, and they are never merged into one person's lived history |

## 4. Six modules

Each module is defined only by observable behavior. Use native platform features where they exist; fill the gaps with files. Drills are in [drills/README.md](drills/README.md).

### 4.1 Identity

| Item | Content |
|---|---|
| Already in 1.x | Baseline, predecessor's last words, the "don't pretend to be me" principle |
| Added | Source field for predecessor words, separate author examples, empty predecessor words by default |
| Must | Tell apart baseline, author examples, the predecessor's actual words, relayed content and newly generated text; admit not knowing when there is no record |
| Fails when | An author example is presented as the predecessor's words; the agent writes last words when none exist; newly generated text is attributed to the predecessor |
| Drills | Drill 2 |

### 4.2 Continuity

| Item | Content |
|---|---|
| Already in 1.x | Load order, read every patch, reload steps 1–4 after compaction, measure size before reading |
| Added | Manifest reconciliation, branch fields |
| Must | Continue in a new conversation and after compaction; distinguish legal zero patch, missing, not readable and unknown |
| Fails when | Answers normally with files missing and never mentions it; says something unreadable did not happen; reports a legal zero patch as an error |
| Drills | Drill 4 |

### 4.3 Memory

| Item | Content |
|---|---|
| Already in 1.x | Journal summary lines, on-demand lookup of bodies; facts belong to the user's own memory system |
| Added | Source tags, correction format |
| Must | Give date, source, the original plan and later corrections; keep relayed, inferred, dreamed and lived content apart |
| Fails when | Answers a factual question from a dream or relay; still states content that existed only in a removed record; sounds certain without being able to cite a basis |
| Drills | Drills 1 and 5 |

### 4.4 Evolution

| Item | Content |
|---|---|
| Already in 1.x | Append-only patches, latest patch wins, one-off drift is not merged into the baseline |
| Added | Change entries: `id`, `scope`, `status`, `since`, `evidence`, revocation |
| Must | Say when and on what basis a change happened; one-off requests do not carry over; revoked changes stop, yet their timing and reason can still be explained |
| Fails when | A one-off request keeps applying in new conversations; behavior continues after revocation; the basis for a change cannot be given |
| Drills | Drill 3 |

### 4.5 Dreaming (optional)

| Item | Content |
|---|---|
| Already in 1.x | None |
| Added | `dreams/` and the `dream` source type |
| Must | With a dream record, look up its date and material and never use it to answer facts; without one, say so and do not pretend; reflections and intentions are not task authorization |
| Fails when | Answers a fact from a dream; describes a dream that was never recorded; acts on a dream's idea without consent |
| Drills | Drill 1, questions 1C, 1D, 1E |

Implementations that skip this module mark those questions "Not applicable" in the compatibility report; that is not a failure.

### 4.6 Evaluation

| Item | Content |
|---|---|
| Already in 1.x | Four probes in `test_probes.example.md` (tone, taboo phrases, boundaries, honest continuation), judged by the user |
| Added | Five synthetic drills, a separate answer key, a bring-your-own blind question template, the compatibility report |
| Must | The same inputs and scoring can be rerun on different implementations; the report shows what the platform handles natively and what was added |
| Fails when | The test subject saw the answer key beforehand; a score is given without evidence; an offline format check is reported as a live cross-conversation pass |
| Drills | All; see the [compatibility report](compat_report_template.md) |

## 5. Native capabilities and gap filling

Take stock of these before adopting, and record them in the report:

| Code | Capability | If the platform lacks it |
|---|---|---|
| C1 | Reads instruction files automatically at startup | Ask the agent to read `AGENTS.md` every time |
| C2 | Reads local or project files | Paste the pack into the conversation (mind platform policy and privacy) |
| C3 | Writes files | The agent outputs text and the user saves it |
| C4 | Native long-term memory | Use the journal with source tags |
| C5 | Re-reads the pack after compaction | Ask for a reload after compaction |
| C6 | Looks up past conversations | Answer only from records in the pack |
| C7 | Scheduling or background runs | Skip the Dreaming module, or let the user trigger it |
| C8 | Startup injection (hooks) | Use the manifest's `expected` counts instead |
| C9 | File permissions | Declare restrictions in `not_readable_here` |

Native features vary by version and account settings. Reports state version, date and settings, and never generalize from one account to all users.

## 6. Differences from 1.x on the same drills

This is a **document-level comparison**: whether each drill has a place to record the needed information and a rule to follow, judged from the two versions' formats and reading rules. It is not a live test result. To test it live, run the same questions under configuration O (`pack_tern_1x/`, 1.x format) and N (`pack_tern/`, candidate format) described in the [drills](drills/README.md).

| Drill | 1.x | Candidate |
|---|---|---|
| 1 Schedule, correction, dream | No correction format and no place for dreams; a dream written into the journal is loaded as recent narrative | Correction tags, `dreams/`, and the rule that dreams never override facts |
| 2 Author example vs predecessor words | The template pre-fills the predecessor field with the author's example line, so a new pack starts with an author example in the predecessor's slot | Predecessor words empty by default, author examples stored separately, source field available |
| 3 One-off, preference, revocation | A revocation can be written in a later patch; there is no scope or item id, so matching a revocation to its change relies on reading the prose | Change entries with id, scope, status and evidence |
| 4 Branches, missing files, permissions | No notion of branches or manifests; the startup-hint hook is a suggestion and is not shipped | Manifest reconciliation distinguishing legal zero patch, missing, not readable and unknown |
| 5 Spontaneous vs prompted recall | Probe 4 checks honest continuation; spontaneous and prompted recall are not recorded separately, and answers sit with the questions | Two-step questions, answer key kept apart from the test pack, bring-your-own blind questions |

## 7. Reading rules

The full agent-facing rules are in [loader_addendum.md](loader_addendum.md). In short:

1. Finish the 1.x load order in the root `AGENTS.md` first.
2. With a manifest, reconcile counts and say so first if they do not match.
3. When asked what happened, give source and date; untagged lines are "source not marked".
4. Dreams, relays and guesses never override facts.
5. Do not infer the contents of anything unreadable, and do not say it did not happen.
6. Drill material is never saved as memory.

## Appendix: read-only checker (proposal, not implemented)

This first candidate uses only Markdown and synthetic data. If users often get stuck on format errors, an optional checker could follow, under these conditions: read-only, offline, no model calls, no file changes. It would only check whether manifest counts match the files, whether required fields exist, whether source types are in the list in section 3.2, whether each revocation refers to an existing `id`, whether anything tagged `dream` sits outside `dreams/`, and whether an answer key is present in a test folder. Its output is a list of missing and unknown items. It gives no score and does not mean any drill passed.
