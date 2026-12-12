# Changelog

Every change made to the spec files relative to their upstream sources is recorded here.

Finding IDs (`V1-01`, `V2-07`, `V3-22`, …) label the findings of the review audit. Each table row below says what was changed and why. Where it matters, the row cites the upstream line or the pinned implementation source used as evidence. Baseline commit `eb6d617` holds the files exactly as they were before this review.

## 2026-12-11: first review

### Summary for implementers

Most changes are editorial: grammar, sentence case, consistent formatting, and tables that render correctly on GitHub. **The changes below can affect an implementation:**

**V1 and V2**
- **PNG embedding corrected (V1-01, V2-01).** Upstream said the card is stored in the "`Chara` EXIF metadata field". In fact it is a PNG `tEXt` chunk with the keyword `chara` (lowercase), containing the card JSON encoded as UTF-8 and then as base64. RisuAI matches the keyword exactly, so `Chara` does not work.
- **Cards without `spec` (V1-03).** The old statement that such a card "contains nothing but" the six V1 fields is false for real files. Such a card is now described as a V1 card, of which this spec defines only the six fields.

**V3** (marked NORMATIVE in the table below; each one fixes an upstream error or contradiction, or undoes a silent change in the previous copy)
- `@@is_greeting`: the example referred to `first_msg`; the field is `first_mes` (V3-07).
- Emotion assets: the default emotion is the asset whose **`name`** is `neutral`, not whose `type` is `neutral` (V3-08).
- `constant`: removed "ignored when `use_regex` is true", a copy-paste error from `secondary_keys` (V3-09).
- Decorator fallback example: the direction was reversed (V3-10).
- `@@activate_only_after` fallback: "after" changed to "until" the user's input has been received N times (V3-11).
- `@@activate_only_every`: removed a sentence that contradicted the fallback rule. The fallback now reads "until the user's input has been received N times since the counter was last reset" (V3-12).
- `@@keep_activate_after_match` / `@@dont_activate_after_match`: "matched more than once" changed to "matched at least once" (V3-13).
- PNG `chara` backfill: the paragraph now says what upstream meant, i.e. *writing* a V2 object for older readers, not reading one (V3-15).
- `@@depth`: restored the upstream `@@after` sentence that the previous copy had dropped (V3-17).
- `{{char}}` uses `nickname` (**MUST**); `<char>` and `<bot>` use `nickname` (**SHOULD**). This restores the upstream split, which the previous copy had merged into a single **MUST** (V3-21).
- `assets[].uri` now lists the `__asset:{path}` form that upstream defines for PNG-embedded assets (V3-22).
- `@@instruct_depth` counts tokens, not messages (V3-24).
- `selective` and `secondary_keys` may be undefined, matching the TypeScript types (V3-25).
- `spec_version`: the "older version" condition was inverted (V3-26).
- The SillyTavern "compatibility notes" moved to an informative appendix and lost the **SHOULD**/**MUST** wording that upstream never had (V3-04).
- `**CAN**` changed to `**MAY**`, and "**MUST** not" changed to "**MUST NOT**" (V3-19, V3-41).

**Literal values left unchanged on purpose:** `embeded://` (misspelled in upstream, but it is the literal value implementations use), `chara-ext-asset_:`, `ccdefault:`, `__asset:`, all `spec`/`spec_version` values, enum values, and key, decorator and macro names.

### Changes in all three files
- Added a **Source** line under each title, pointing at the upstream repository.
- Made the **Keywords** definitions identical in all three files. "**MAY NOT**" is defined as never expressing a prohibition, and keywords are normative only when written in bold capitals.
- Made the **PNG/APNG embedding**, **Prompt substitution** and inherited field text identical where V2 and V3 did not change the meaning. V3's inherited V1/V2 field sections were synced to the V2 wording.
- Put every field name, macro and literal in backticks, and every type in a table in backticks (GitHub hides a bare `Array<string>` as "Array").
- Normalized dates to the "May 4, 2023" style (dates inside the upstream TypeScript comments are kept).
- Replaced "Silly" with "SillyTavern". Labelled the application names and UI labels from 2023 as historical.
- Added **Appendix: Implementation notes (informative)** to each file. It covers how SillyTavern, RisuAI and Agnai actually behave, verified against pinned source commits. It adds no requirements.

### Known open issues (not changed, by design)
- **`spec_version` as a float** (V3): "3.10" parses as 3.1, which is less than "3.9" (upstream issue #11). The text still describes float comparison, as upstream does.
- **`IN ANY CASE` precedence** (V3-14): upstream defines no order when several **IN ANY CASE** rules conflict, e.g. `enabled: false` vs `@@activate`. No precedence was invented. The appendix records what SillyTavern and RisuAI do where that was verified.
- **Asset `{type}`** (V3-23): the `other`/"platform-specific `{type}`" rule and the `x_` prefix rule still overlap, as in upstream.
- **"MUST use the character lorebook by default"** (V2/V3): SillyTavern only uses an embedded lorebook after the user imports it. This is recorded in the appendix, and the requirement is unchanged.

### SPEC_V1.md: all findings


Baseline: `SPEC_V1.md` at commit `eb6d617` (previous copy of upstream `malfoyslastname/character-card-spec-v2` @ `8083fb3`, `spec_v1.md`).

| ID | Severity | Status | What changed | NORMATIVE? |
|---|---|---|---|---|
| V1-01 | high | fixed | PNG/APNG bullet replaced with the canonical block: a PNG `tEXt` chunk with the lowercase keyword `chara`, not the `"Chara"` EXIF field. No inline note (maintainer decision 1). Reader-side keyword matching (SillyTavern case-insensitive and prefers `ccv3`; RisuAI exact; Agnai first `tEXt` chunk) moved to the appendix. | No |
| V1-02 | medium | fixed | Same canonical bullet states "encoded as UTF-8 and then as base64". | No |
| V1-03 | medium | fixed | Rewrote the `spec === undefined` sentence: a V1 card has no `spec`; a card without `spec` is treated as V1, which tells it apart from `"chara_card_v2"`/`"chara_card_v3"`; this specification defines only the six fields. The false "contains nothing but the six fields" claim is gone. Extra root fields written by SillyTavern and the spec-less Pygmalion/Gradio format are in the appendix. The audit's "importers should ignore unknown fields" sentence was not added (it would be a new recommendation). | No |
| V1-04 | low | fixed | "All fields are mandatory, and every field **MUST** default to the empty string, not `null` or absent/`undefined`." Wording only; the **MUST** and its scope are unchanged. Importer leniency (SillyTavern `?? ''`, RisuAI fallbacks) is described in the appendix. | No |
| V1-05 | medium | fixed | Both `first_mes` **MUST**s kept; sentence copy-edited ("send the first message of the conversation"). SillyTavern's behaviour with an empty `first_mes` (no greeting, user writes first) is in the appendix. | No |
| V1-06 | medium | fixed | Subheading changed to the canonical "Names used for this field in application UIs (as of May 2023):" in both lists; "Silly" → "SillyTavern". ZoltanAI and Agnai entries kept as historical. Current SillyTavern labels, ZoltanAI's 404 and Agnai's current mapping/labels are in the appendix. | No |
| V1-07 | low | fixed | Substitution paragraph replaced with the canonical block: "applications **MUST** replace the following placeholders in the fields …". The second rule reworded to "Applications **MUST** have a default value for the user's name." Same keywords and meaning. | No |
| V1-08 | low | fixed | All macros in prose put in backticks (`{{char}}`, `{{user}}`, `{{personality}}`). The `mes_example` code sample is unchanged. | No |
| V1-09 | low | fixed | Canonical block adds a blank line before the list and consistent final periods. | No |
| V1-10 | low | fixed | Canonical Keywords block: "**MAY NOT** never expresses a prohibition; prohibitions use **MUST NOT**." | No |
| V1-11 | low | fixed | Canonical Keywords block bolds each term separately (`**MUST** / **MUST NOT**`, etc.). | No |
| V1-12 | low | fixed | "Details for each field follows" → "follow". | No |
| V1-13 | low | fixed | "circumstances to the conversation" → "circumstances of the conversation". | No |
| V1-14 | low | fixed | Example fence labelled ```` ```text ````. | No |
| V1-15 | low | fixed | Final period added after the `<START>` parenthetical; "e.g." → "for example,"; "System" → "system". | No |
| V1-16 | low | fixed | "The current format" → "The V1 format". | No |
| V1-17 | low | fixed | JSON bullet replaced with the canonical "**JSON**: A `.json` file containing the card object, with no image. Discouraged, because it is less user-friendly." Upstream order (JSON first) kept. | No |
| V1-18 | low | fixed | "It **MUST** be expected that botmakers format …" → "Applications **MUST** expect card creators to format …". Same keyword and meaning; actor named. | No |
| V1-19 | low | fixed | Agnai reading WEBP from EXIF `UserComment` recorded in the appendix as a fact only. The audit's speculation that this is the origin of the "EXIF" wording was not included. WEBP line kept as out of scope (canonical wording). | No |
| V1-20 | medium | fixed (V1 side) | V1 uses the canonical PNG/APNG, substitution, keywords and front-facing-names blocks, and the V1-03/V1-13 fixes. SPEC_V2.md and SPEC_V3.md are handled by their own editors. | No |
| V1-21 | low | fixed | Superseded by the canonical Keywords core block, which is identical in all three files. The audit's optional "these definitions are taken from …" note was not added (no inline editorial notes). | No |
| V1-22 | low | fixed | "This exists for reference in case of ambiguity, or for future new implementers." → "This document exists for reference in case of ambiguity, and for new implementers." | No |

No normative keyword was added, removed or changed. Outside the Keywords section, the body has the same bold keywords as before (6 **MUST**, 4 **SHOULD**, 2 **MAY**, 1 **UNSPECIFIED**). The new bold labels **JSON**, **PNG/APNG** and **WEBP** come from the canonical embedding block and are not keywords. The old bold sentence "**Not covered by the spec due to technical ambiguities.**" lost its bold, per the canonical block.

#### Copy-edit summary

Added the canonical "Source" line under the H1. Dated V1 as "May 4, 2023". Replaced the Keywords definitions, embedding list and prompt-substitution section with the canonical shared blocks. Put types in the field table in backticks (`` `string` ``). Added articles and subjects to fragment sentences ("A description of the character.", "It **SHOULD** be included in every prompt by default.", "The first message sent by the chatbot, also known as the "greeting.""). Rewrapped hard-wrapped normative paragraphs onto single lines. Reworded the `mes_example` pruning sentence ("By default, example conversations **SHOULD** be included in the prompt only until …") without changing its meaning. Literal strings (`<BOT>`, `<USER>`, `{{char}}`, `{{user}}`, `<START>`, `Haruhi`, `"greeting."`, `"Start a new conversation."`, `TavernCardV1`, field names) are unchanged. The only changed literal is the chunk keyword, from the wrong `"Chara"` to `chara`, per V1-01. All heading anchors are unchanged; one TOC entry was added for the appendix, and every TOC link resolves (checked with GitHub slug rules).

#### Appendix contents

`## Appendix: Implementation notes (informative)`, with sources pinned to SillyTavern `release` @ `82b64a45c34facbc98ff4b9f33c067d3ccab6a17`, RisuAI `main` @ `b50f29ab63d644626fd90c065f037d786da30056`, Agnai `dev` @ `739b1abf9b8ae1c7d36f4e5aed74f81b36f73039`, and the ZoltanAI editor URL.

- **Reading and writing the `chara` chunk** (V1-01, V1-19): how SillyTavern writes it and reads it (case-insensitive, prefers `ccv3`); RisuAI's exact matching of `chara`/`ccv3`; Agnai reading the first `tEXt` chunk; Agnai reading WEBP from EXIF `UserComment`.
- **Cards without `spec`** (V1-03): extra root fields that SillyTavern reads and writes; the spec-less Pygmalion/Gradio format and how SillyTavern and Agnai tell it apart from V1; RisuAI treating non-V2/V3 PNG cards as off-spec V1.
- **Missing fields** (V1-04): SillyTavern's `?? ''` import and its `name`/`char_name` requirement; RisuAI's `"unknown name"` / `"unknown first message"` / `""` fallbacks.
- **Empty `first_mes`** (V1-05): SillyTavern shows no greeting when `first_mes` is empty (`public/script.js` `getChatResult`).
- **Placeholders** (`<CHAR>` question, audit open question 6): SillyTavern's case-insensitive replacement and its `<CHAR>` alias (not part of V1); RisuAI's `bot` alias and `{{char}}` returning the nickname when one is set (not part of V1).
- **Field names in application UIs** (V1-06): the May 2023 lists are historical; SillyTavern's current labels; ZoltanAI is offline (HTTP 404); Agnai's V1 mapping into "Personality" and its unrelated "Description / Creator's notes" field.

#### Open questions / skipped

- **`<CHAR>` in RisuAI.** Only SillyTavern was verified to accept `<CHAR>` (`public/scripts/macros.js`), so the appendix names SillyTavern only. Add RisuAI if someone verifies it in source.
- **V1-04 scope.** "When a card is written, every field **MUST** default to the empty string" states the existing **MUST** as a rule for writers. The keyword and its meaning are unchanged. Importers are lenient in practice (see the appendix).
- Nothing was skipped. The optional parts of V1-19 (speculation about where the "EXIF" wording came from) and V1-21 (a provenance note) were dropped because they are unverified or would be inline editorial content.

### SPEC_V2.md: all findings


Baseline: commit `eb6d617` (original copy). Upstream: `malfoyslastname/character-card-spec-v2` @ `8083fb3`.

| ID | Severity | Status | What changed | NORMATIVE? |
|---|---|---|---|---|
| V2-01 | high | fixed | Embedding methods now use the canonical PNG/APNG block (upstream order, JSON first): UTF-8 then base64, PNG `tEXt` chunk, keyword `chara` (lowercase). "EXIF" and the capitalised "Chara" are gone. The optional `ccv3` sentence went to the appendix, not inline. | no |
| V2-02 | medium | fixed | Every type cell in the three tables is now in backticks (`string`, `number`, `boolean`, `Array<string>`, `Record<string, any>`, `CharacterBook`). `entries` is typed `` `Array<Entry>` `` and links to [Entry](SPEC_V2.md#entry). | no |
| V2-03 | medium | fixed | `chara.data.alternate_greetings` is annotated "(default: empty array)" in the field list. | no |
| V2-04 | medium | fixed | "may choose not to ignore … encouraged try" became "may choose to ignore fields they don't support (they must still preserve them; see [Card object](SPEC_V2.md#card-object)), but are encouraged to try to adapt them". Lowercase "must"; it restates the existing preservation rule. | no |
| V2-05 | medium | fixed | `insertion_order` table row: "the one with the lower `insertion_order` is inserted higher (earlier) in the prompt". The TS comment is unchanged. | no |
| V2-06 | medium | fixed | Rationale sentence kept (reworded under V2-21). The `spec === undefined` paragraph was rewritten so it is true: a card without `spec` is treated as V1, and this spec defines only the six fields for it. Root-level duplicates, SillyTavern's legacy root fields, `readFromV2` precedence, extra root fields on spec-less cards, and the fact that this weakens the nesting rationale all went to the appendix. | no |
| V2-07 | medium | fixed (appendix only) | No normative change (maintainer Q3). The appendix records that SillyTavern substitutes in `system_prompt` and `post_history_instructions` (`public/script.js`, `baseChatReplace`), and that RisuAI parses `post_history_instructions`. `alternate_greetings` and RisuAI's `system_prompt` were left out, because the audit did not verify them with a source (see Open questions). | no |
| V2-08 | low | fixed | "In Silly, it's called "Jailbreak"" became "In SillyTavern, it was called "Jailbreak" (now "Post-History Instructions")" (`PromptManager.js` L2024–2028). In the MUST sentence, the README parenthetical "(the Agnai UJB and the Silly Jailbreak)" was removed and the setting is described neutrally as "the post-history instructions setting (historically "UJB" or "Jailbreak")". The same neutral wording replaces "ujb/jailbreak" in the exception, the `{{original}}` sentence and the rationale. The keywords and their meaning are unchanged. | no |
| V2-09 | low | fixed | Factual sentence added after the validation line: the `{{original}}` placeholder for `system_prompt` and `post_history_instructions` was added on June 22, 2023 (upstream `README.md` L3–4). | no |
| V2-10 | low | fixed | Table text "No current equivalent in Silly/Agnai" and "No Agnai equivalent" became "No equivalent in SillyTavern/Agnai as of May 2023". The TS comments are unchanged. Global 2023 sentence added near the top (maintainer Q6). | no |
| V2-11 | low | fixed | `{{char}}` and `{{user}}` are in backticks in the Prompt substitution section (canonical block), and `{{personality}}` in the Agnai entry. The quoted system prompt example is unchanged. | no |
| V2-12 | low | fixed | The `mes_example` fence is now ` ```text `. | no |
| V2-13 | low | fixed | `post_history_instructions` is in backticks in the MAY sentence. | no |
| V2-14 | low | fixed | "Screen estate … paragraph' worth" became "Screen real estate … paragraph's worth". | no |
| V2-15 | low | fixed | "all of the user's chat" became "all of the user's chats". | no |
| V2-16 | low | fixed | `characterhub.com` became `characterhub.org` (twice) in `creator`. The chub.ai rename is not mentioned; the global 2023 sentence covers it. | no |
| V2-17 | low | fixed | Removed the stray `"` after `}` in the namespacing example. | no |
| V2-18 | low | fixed (appendix only) | The example is unchanged. The un-namespaced SillyTavern keys (`talkativeness`, `fav`, `world`, `depth_prompt`) and Agnai's and RisuAI's `depth_prompt` are recorded in the appendix. No inline note, per maintainer rule 1. | no |
| V2-19 | low | fixed | TS comment `// see details for explanation` became `// see the \`extensions\` section`. This is the only change in any TS block. | no |
| V2-20 | low | fixed | TOC: the six inherited fields are linked, CharacterBook fields gained sub-items [CharacterBook](SPEC_V2.md#characterbook) and [Entry](SPEC_V2.md#entry), and an Appendix entry was added. All 38 internal links resolve, and there are no duplicate slugs. | no |
| V2-21 | low | fixed | The nesting rationale now reads "…to prevent V1-only editors from loading a V2 card as if it were a valid V1 card and then silently destroying its V2-only fields on save." | no |
| V2-22 | low | fixed | "circumstances to the conversation" became "circumstances of the conversation", matching SPEC_V1.md (V1-13). | no |

No **NORMATIVE** changes. The set and count of bold keywords outside the Keywords section are identical to the baseline (MUST 20, MUST NOT 6, SHOULD 10, SHOULD NOT 1, MAY 9, UNSPECIFIED 1). The Keywords and Prompt substitution sections were replaced with the canonical blocks. The substitution block's wording changes the grammatical subject, from "the fields … MUST replace" to "applications MUST replace", and also rephrases "A default value … MUST exist", without changing what is required.

#### Copy-edit summary

- **Source and history lines:** added the Source line under the H1, the `{{original}}` history sentence, and one global sentence saying that application names and UI labels reflect 2023 and may be outdated. "Purpose of V2" is marked "(Background, non-normative.)" in its first line (Q7).
- **Canonical blocks:** used verbatim for Keywords, Embedding methods, Prompt substitution and the front-facing names subheading. "Silly" became "SillyTavern" throughout the prose. The TS comments ("SILLY") are untouched.
- **Inherited V1 fields:** the `name` … `mes_example` sections were aligned word for word with the current SPEC_V1.md. This includes "Applications **MUST** expect card creators to format example conversations like this:", the final period after the `<START>` parenthetical, and "It **SHOULD** be included in every prompt by default." The shared sections were compared by script and are byte-identical, apart from the heading level.
- **General copy-edit:** fixed articles, agreement and punctuation across the document. Examples: "frontend that supports … therefore", "Before V2, the system prompt…", "system prompts", "character's", "that" for restrictive "which", "NovelAI", "Called "Memory Book"", "weighting scales", "world books", "for prompt engineering", "sorting and filtering (which **SHOULD** be case-insensitive)", "Characterhub already has", "key-value pairs", and "that is, an extension to an existing spec".
- **Kept unchanged:** everything listed in the audit under "should NOT be changed". This includes the `post_history_instructions` `{{original}}` correction, the "global UJB/Jailbreak" rationale fix (now worded neutrally), "has a character book", the internal links, the `UNSPECIFIED` definition, the defaults table, the `spec`/`spec_version` MUST wording, lowercase "should"/"may" in the Rationale paragraphs, and the lowercase "must never be destroyed" (Q5).
- **Unchanged blocks:** all TS blocks except the V2-19 comment, and the JSON example.

#### Appendix contents

"Appendix: Implementation notes (informative)". Sources: SillyTavern `release` @ `82b64a4`, RisuAI @ `b50f29a`, Agnai @ `739b1ab`, and the ZoltanAI URL.
- **PNG chunks:** SillyTavern writes a `ccv3` chunk next to `chara`, reads keywords case-insensitively and prefers `ccv3`. RisuAI matches `chara` exactly.
- **Root-level fields:** SillyTavern and Agnai write root-level copies of the V1 fields, and SillyTavern also writes its legacy root fields. `readFromV2` makes `data` win. These copies weaken the nesting rationale (V2-06). Spec-less cards carry extra root fields.
- **Placeholder substitution:** SillyTavern substitutes in `system_prompt` and `post_history_instructions`. RisuAI parses `post_history_instructions` (V2-07).
- **`extensions` keys:** un-namespaced `talkativeness`, `fav`, `world` and `depth_prompt` (V2-18).
- **Character book:**
  - SillyTavern does not use an embedded book until the user imports it (Q2; the MUST is unchanged).
  - SillyTavern omits the book-level `extensions`.
  - Case sensitivity is stored in `entry.extensions.case_sensitive`.
  - `position` collapses to `after_char`, and the real value is kept in `extensions.position`.
  - SillyTavern adds a non-spec `use_regex: true`.
- **Field names in application UIs:** the May 2023 names are historical. SillyTavern's labels are still accurate, ZoltanAI is offline, and the Agnai mapping has changed. The wording is the same as the SPEC_V1.md appendix, and the sources are verified in the V1 audit (V1-06).

#### Open questions / skipped

- **Substitution in `alternate_greetings` (V2-07)** and RisuAI's substitution in `system_prompt` are not in the appendix, because they have not been verified in source yet.

### SPEC_V3.md: all findings


Baseline: commit `eb6d617` (previous copy). Upstream reference: `kwaroran/character-card-spec-v3` @ `f3a86af` (`SPEC_V3.md`, `concepts.md`). Implementation evidence: SillyTavern `release` @ `82b64a4`, RisuAI `main` @ `b50f29a`, `@risuai/ccardlib` 0.4.2 (as pinned in the audit). "Upstream Lnnn" refers to upstream `SPEC_V3.md`.

| ID | Severity | Status | What changed | NORMATIVE? |
|---|---|---|---|---|
| V3-01 | high | fixed | The SillyTavern notes moved to the appendix. They now say that `use_regex` is always `true` (`convertWorldInfoToCharacterBook()`: "ST keys are always regex") and that plain keys then fail a literal reading of the `use_regex` rule. RisuAI's reset to `false` (`characterCards.ts` L1117–1118) is recorded. | No (informative) |
| V3-02 | medium | fixed | Appendix: `position` is `"before_char"` for SillyTavern position 0 and `"after_char"` otherwise; the numeric position is kept in `extensions.position`. | No (informative) |
| V3-03 | medium | fixed | Removed the "Compatibility notes (observed in a SillyTavern V3 export)" section from "Card object". Rewritten as "Appendix → SillyTavern": `ccv3` is a relabelled V2 object, JSON export is V2, imported fields are carried through, and the omitted-field claims hold only for characters created in SillyTavern. | No (informative) |
| V3-04 | medium | fixed | Removed every bold keyword from the compatibility material: 4×**SHOULD**, 1×**MUST** and 1×**MUST NOT** in the old section, plus the importer **SHOULD**s under `group_only_greetings` (old L466) and Lorebook `extensions` (old L562). The advice is kept, phrased informatively, in the appendix ("Importing cards from several applications"). None of it is in upstream (upstream issue #10 is open). | **NORMATIVE** (removes 6 **SHOULD**, 1 **MUST**, 1 **MUST NOT** that upstream never had) |
| V3-05 | low | fixed | Appendix: `create_date` is ISO 8601 in current versions; tags 1.10.0/1.12.0 used `humanizedISO8601DateTime()`. | No (informative) |
| V3-06 | medium | fixed | Every type cell in the field table is now in backticks (`` `Array<string>` ``, `` `Array<object>` ``, `` `Record<…>` ``, `` `string[]` ``, `` `string` ``, `` `number` ``, `` `Lorebook` ``). | No |
| V3-07 | medium | fixed | `@@is_greeting`: `first_msg` → `first_mes` (upstream L500; TS field `first_mes`; RisuAI `lorebook.svelte.ts` `is_greeting` compares `fmIndex + 1`, so 0 = `first_mes`). | **NORMATIVE** (wrong field name in a **MUST** example) |
| V3-08 | medium | fixed | Emotion default: "element that `type` is `neutral`" → "the element whose `name` is `neutral`" (upstream L184 contradicts its own sentence, where for emotions `type` is `emotion` and `name` names the emotion). The sentence is restructured with the same single **SHOULD**. | **NORMATIVE** |
| V3-09 | medium | fixed | `constant`: deleted "if `use_regex` is true, this field **SHOULD** be ignored" (upstream L344, copied from `secondary_keys` L304). Evidence: RisuAI `lorebook.svelte.ts` skips key/regex search entirely when `alwaysActive` (constant) is set: `if(!activated \|\| forceState !== 'none' \|\| fullLore[i].alwaysActive){ //skip the search }`. Recorded in the appendix. | **NORMATIVE** (−1 **SHOULD**) |
| V3-10 | medium | fixed | Fallback example: the direction is reversed so that `@@activate_only_after 4` is the fallback of `@@risu_only_decorator 4` and `@@instruct_depth 5` the fallback of `@@depth 5` (upstream L399 contradicts the code block L402–405 and L408). Also fixed a text/code mismatch in the chained example: the prose named `@@activate_only_after` while the code block shows `@@@activate_only_every` (upstream L410 vs L415 have the same mismatch with `activate_after`/`activate_every`). The prose now says `@@activate_only_every`. Evidence: `@risuai/ccardlib` `decorator.parse` and SillyTavern `parseDecorators()` evaluate an `@@@` line only when the preceding decorator failed. | **NORMATIVE** (example under a **SHOULD**) |
| V3-11 | medium | fixed | `@@activate_only_after` fallback rule: "after user's input is received [value]th time" → "until the user's input has been received [value] times" (upstream L424 contradicts the main rule L422 and `concepts.md`). RisuAI: `if(chatLength < int){ activated = false }`. | **NORMATIVE** |
| V3-12 | medium | fixed | `@@activate_only_every`: deleted the contradictory paragraph "If how chat logs are counted are impossible to determine, the application **SHOULD** activate." (upstream L430). Kept the user-input fallback (upstream L432) with the "until … times" correction and a clear counter-reset sentence; its "otherwise ignore this decorator" fallback already results in normal activation. `concepts.md`: "if user's message count is not divisible by N, then the lorebook entry would not be active." RisuAI: `if(chatLength % int !== 0){ activated = false }`. | **NORMATIVE** (−1 **SHOULD**) |
| V3-13 | medium | fixed | `@@keep_activate_after_match` / `@@dont_activate_after_match`: "matched before more than once" → "has been considered as a match at least once before" (upstream L436, L440; `concepts.md` "active after a match"; RisuAI sets `__internal_ka_<id>` / `__internal_da_<id>` on the first match). | **NORMATIVE** |
| V3-14 | medium | partially | Each **IN ANY CASE** sentence is now grammatical ("**SHOULD** be considered …"). `enabled` now has bold `**IN ANY CASE**` (upstream L328 has plain caps; with the new "normative only when bold" rule, leaving it plain would have weakened it). No precedence rule was invented. The appendix records the verified behaviour: SillyTavern checks `@@activate` before `@@dont_activate`; RisuAI's forced state is set by whichever of `@@activate`, `@@dont_activate` or `@@keep_/dont_activate_after_match` is parsed last. The precedence of `enabled: false` over decorators is not verified; see open questions. | **NORMATIVE** (formatting only: +1 bold **IN ANY CASE**) |
| V3-15 | medium | fixed | PNG backfill paragraph rewritten so that it describes writing a V2 object into a `chara` chunk (the upstream wording, L26, read as importing). The warning string is verbatim; **MAY** / **SHOULD** / **SHOULD** are kept. Evidence: SillyTavern `character-card-parser.js` `write()` writes `chara` plus `ccv3`; RisuAI's V3 PNG writes only `ccv3`. Also "On backfilling V2" → "When writing a V2 backfill". | **NORMATIVE** (meaning corrected; keywords unchanged) |
| V3-16 | medium | fixed | "Decorators are a string" → "A decorator is a line …". Added one factual sentence: decorators are written on lines at the start of `content`, as in the examples (upstream L386–395 shows exactly this). The parsing details (contiguous leading block, name/value split, comma split and trim) are in the appendix (`@risuai/ccardlib` `decorator.parse`; SillyTavern `parseDecorators()`). No inline note. | No |
| V3-17 | low | fixed | Restored the upstream sentence "If the decorator `@@after` is present, the application **SHOULD** ignore this decorator." under `@@depth` (upstream L444), with no inline note. Rationale: the copy dropped it silently. `@@after` is not defined by the spec and RisuAI has no `after` case (it has `end`); this is recorded in the appendix. | **NORMATIVE** (+1 **SHOULD**, restores upstream) |
| V3-18 | low | fixed | Keywords replaced by the canonical shared block. **MAY NOT** = "truly optional; never a prohibition". Upstream's contradictory "or the adjective 'forbidden'" (upstream L12) is not restored. The RFC synonyms are kept as one sentence, and the V3 terms are listed after it. No inline note. | No (shared block; meaning of **MAY NOT** unchanged) |
| V3-19 | low | fixed | `entries`: "**CAN** be empty array" → "**MAY** be an empty array" (upstream L288; `CAN` is undefined). | **NORMATIVE** (**CAN** → **MAY**) |
| V3-20 | medium | fixed | In prose, "lorebook field(s)" → "lorebook entry/entries" wherever an entry is meant (`token_budget`, `keys`, `content`, `use_regex`, `enabled`, `insertion_order`, `case_sensitive`, `constant`, optional fields, `priority`, `@@additional_keys`, `@@exclude_keys`, `@@dont_activate`, `@@activate`, `@@position`). The "Lorebook fields" heading is unchanged. Added "It corresponds to the `CharacterBook` type of the V2 specification." under `character_book`. No inline note. | No |
| V3-21 | medium | fixed | Prompt substitution now uses the canonical block, adapted. `{{char}}`, `<BOT>` or `<CHAR>` → `name`, or `nickname` if non-empty; using `nickname` is a **MUST** for `{{char}}` and a **SHOULD** for `<BOT>`/`<CHAR>` (matched case-insensitively). This restores upstream semantics (upstream L145 **SHOULD**, L572 **MUST**; RisuAI `cbs.ts` `char` returns `nickname \|\| name`). `{{user}}` uses the canonical wording. | **NORMATIVE** (the merged **MUST** is split back into **MUST** + **SHOULD**) |
| V3-22 | medium | fixed | `assets.uri` allowed forms now include "an `__asset:{path}` URI for an asset stored in a PNG/APNG `chara-ext-asset_:{path}` chunk", resolving the contradiction between upstream L30 (which defines `__asset:`) and L174 (which omits it) the way RisuAI behaves: `characterCards.ts` L1418–1419 writes `__asset:N` into `assets[].uri`, and import L910 accepts it. SillyTavern `charx.js` also accepts `__asset:`. | **NORMATIVE** (widens the allowed values of a **MUST**; no keyword change) |
| V3-23 | low | partially | Grammar fixed ("an icon", "another type of asset", `{type}` in backticks). `x_` is unchanged. RisuAI's `x-risu-asset` is recorded in the appendix. The tension between `other`/"platform-specific `{type}`" and the `x_` rule is left as upstream wrote it; see open questions. | No |
| V3-24 | low | fixed | `@@instruct_depth`: "cannot insert … into the chat logs" → "into the text"; "greater than the total message count" → "total token count"; "added to the prompt chat logs […]th tokens" → "inserted into the prompt text at the […]th token" (upstream L460, L466–467; copied from `@@depth`, but this decorator is token-based and non-chat only). | **NORMATIVE** |
| V3-25 | low | fixed | `secondary_keys`: "**MUST** be an array of strings" → "… or undefined"; `selective`: "**MUST** be a boolean" → "… or undefined". This matches the TS (`secondary_keys?`, `selective?`) and the pattern used for `case_sensitive`/`constant`. | **NORMATIVE** (relaxes **MUST** to match the type) |
| V3-26 | low | partially | Old L194 "If the application is older than the version of the specification" → "If the Character Card object uses an older version of the specification than the application supports" (upstream L131 is inverted: an older application cannot know newer defaults). The float-comparison problem ("3.10" vs "3.1", upstream issue #11) is not addressed in the text because inline notes are not allowed; see open questions. | **NORMATIVE** (condition corrected; keyword unchanged) |
| V3-27 | low | fixed | `@@ignore_on_max_context` reworded: when the context is at maximum, the entry **SHOULD NOT** be considered a match; alternatively it can be the first entry trimmed; `priority`/`token_budget` still apply otherwise. The single **SHOULD NOT** is kept (the alternative is non-normative "can", because upstream's garbled "**SHOULD NOT** … or trimmed first" cannot carry the keyword). RisuAI: `priority = -1000` (appendix). | No |
| V3-28 | low | fixed | Heading `{{comment: A}}` → `{{comment:A}}`, as approved. Its anchor changes from `#comment-a` to `#commenta`; nothing linked to it. | No |
| V3-29 | low | fixed | `{{roll:N}}`: "random number between 1 and N" → "random integer from 1 to N, inclusive" (RisuAI `Math.floor(Math.random()*sides)+1`). RisuAI's lowercase-only `d` is in the appendix (Q6). | No (clarification; keywords unchanged) |
| V3-30 | low | fixed | Removed the stray `"` in `"agnai": { "voice": /* ... */ }`. | No |
| V3-31 | low | fixed | "**SHOULD** use concatenate" → "**SHOULD** concatenate". | No |
| V3-32 | low | fixed | "…`extensions` field, which is specified in V2 specification" → links to [`extensions`](SPEC_V3.md#extensions) (card) and [`extensions`](SPEC_V3.md#extensions-1) (Lorebook/entry). | No |
| V3-33 | medium | fixed | Added the canonical V3 "Source" line under the H1. License text is left to README/NOTICE (Q9). | No |
| V3-34 | low | fixed | Deleted the two exact duplicates "Frontends **MUST** use the character lorebook by default." and "Character editors **MUST** save character lorebooks in the specified format." (old L329, L331); both are still stated in the first `character_book` paragraph. Kept the "stack with world book" sentence for its precedence parenthetical. | No (−2 **MUST** in count, but no requirement removed) |
| V3-35 | low | fixed | `source`: "array string" → "array of strings"; "determine as" → "treat it as an array of IDs or HTTP/HTTPS URLs"; "If the `source` is a URI" → "If an element of `source` is a URL". | No |
| V3-36 | low | fixed | The legacy sentence is aligned with the canonical PNG block (UTF-8 → base64, `tEXt` chunk, keyword `chara`, lowercase). The WEBP sentence now attributes the exclusion to V1/V2 and says V3 does not define it either. The "Chara" EXIF wording is removed. | No |
| V3-37 | low | fixed | Inherited V2 wording: "may choose not to ignore … encouraged try" → "may choose to ignore … encouraged to try"; characterhub.com → characterhub.org; "all of the user's chat" → "chats"; "circumstances to" → "circumstances of"; macros (`{{char}}`, `{{user}}`, `{{personality}}`) in backticks; `post_history_instructions` in backticks; the `mes_example` fence is now `text`; "Silly" → "SillyTavern"; front-facing names subheading is canonical; stray `"` (V3-30). "paragraph' worth" does not occur in V3. | No |
| V3-38 | low | fixed | All 26 internal links resolve (GitHub-slug simulation). Appendix added to the TOC. Only `{{comment:A}}`'s anchor changed. Explicit `<a id>` anchors were not added. | No |
| V3-39 | low | fixed | "These field are optional. application **MAY** implement these fields and ignore them." → "These fields are optional. Applications **MAY** choose not to implement them." | No |
| V3-40 | low | fixed | Kept the previous copy's fix "scenario section" (upstream L514 says "background section", a copy-paste error). No inline note. | No |
| V3-41 | low | fixed | Applied the whole grammar table plus a full sentence-case pass (upstream issue #9). Keyword-formatting changes: "**MUST** not be more than one" → "**MUST NOT**"; "**MUST** not add anything" → "**MUST NOT**"; "the application **MAY** not support the new features" → "might not support" (this describes the content of the alert, not a permission). "**MAY** not save" → "**MAY** choose not to save". `@@role`: "the lorebook entry **SHOULD** consider `content` field as a role" → "the application **SHOULD** send the `content` field with the role given by the decorator's value". | **NORMATIVE** (formatting: 2× **MUST** not → **MUST NOT**; 1× **MAY** removed with no change in meaning) |

**Keyword count reconciliation (baseline → edited):** MUST 132→129, MUST NOT 19→22, SHOULD 166→161, SHOULD NOT 31→32, MAY 71→72, MAY NOT 1→2, IN ANY CASE 5→6, UNSPECIFIED 2→2, CAN 1→0. Every delta is explained by: the Keywords block (V3-18), V3-04, V3-21, V3-34, V3-41, V3-14, V3-09, V3-12, V3-17 and V3-19.

#### Copy-edit summary

Full sentence-case and grammar pass over the whole file (upstream issue #9). This covers sentence-initial capitals, articles ("a object/image/AI" → "an"), agreement ("there is multiple" → "there are"), missing "be" ("**SHOULD** considered" → "**SHOULD** be considered"), "its" vs "it's", "on prompt engineering" → "in prompt engineering", "chat based" → "chat-based", "case sensitive" → "case-sensitive", "could be embedded" → "can be embedded", and "Object" → "object". Paths and other literals are in backticks (CHARX directories, `{type}`, `@@role` values, `tEXt`). The TypeScript blocks are byte-identical to the baseline. No literal identifier changed: `embeded://`, `chara-ext-asset_:`, `ccdefault:`, `__asset:`, `chara`, `ccv3`, `lorebook_v3`, `card.json`, enum values, and decorator and macro names were all verified. The previous copy's correct silent fixes to upstream are all kept:
- `secondary_keys` as an array of strings
- the completed `selective` sentence
- the `ext` field
- `@@role` `content`
- `@@reverse_depth` "isn't chat-based"
- `@@position` "scenario section"
- `@@is_user_icon` `assets`
- `{{pick:…}}` with a single colon
- the fallback names `@@activate_only_after` and `@@activate_only_every`
- the `post_history_instructions` `{{original}}` fix
- the `character_book` "stack with global lorebooks" fix
- the typo fixes

Lowercase "should/may/must" in the Rationale paragraphs and the **IN ANY CASE** definition are left non-normative.

#### Appendix contents

"Appendix: Implementation notes (informative)", with the canonical intro and a sources list (SillyTavern `82b64a4` plus tags 1.10.0/1.12.0; RisuAI `b50f29a`; `@risuai/ccardlib` 0.4.2):

- **SillyTavern** covers the following. Every item is audit-verified:
  - no separate V3 format: `ccv3` is a relabelled V2 object, and the JSON export is V2
  - `ccv3` is read in preference to `chara`
  - imported fields are carried through, so the omitted-field claims apply only to characters created in SillyTavern
  - root-level legacy fields, and `create_date` formats by version
  - no `group_only_greetings`
  - lorebook built as `{entries, name}`
  - the omitted optional fields, and `case_sensitive` stored in `extensions`
  - the entry fields written
  - `position` mapping
  - `use_regex` always `true`
  - un-namespaced `extensions` keys
  - the embedded lorebook is not used until it is imported (`checkEmbeddedWorld()`, from the V2 audit, same commit)
  - `charx.js` URI prefixes
  - decorator parsing and `@@activate` before `@@dont_activate`
  - "Jailbreak" is now "Post-History Instructions" (`PromptManager.js`, from the V2 audit, same commit)
- **RisuAI** covers:
  - `creation_date` in ms
  - `x-risu-asset`
  - entry keys `mode` and `folder`
  - no `chara` backfill in the V3 PNG export, `__asset:` URIs, and both chunk-name forms read
  - CHARX directory names `image/` and `model/`, `module.risum`, `x_meta/`
  - CharX-JPEG
  - standalone lorebook `{type:'risu'}` and ccardlib's `chara_book_v3` (Q3)
  - V2→V3 defaults `[]` and `false` (Q5)
  - `use_regex` reset on import, regex applied to `secondary_keys`, `@@additional_keys` and `@@exclude_keys`, and `constant` independent of `use_regex` (Q4, V3-09)
  - decorator parsing via ccardlib (V3-16)
  - forced-state resolution, last one parsed wins (V3-14)
  - `@@activate_only_after`, `@@ignore_on_max_context` and `@@is_greeting`, and that there is no `@@after` (V3-17)
  - CBS: `{{char}}` and `{{bot}}`, `{{roll}}` integer with lowercase `d` only (Q6), `{{pick:}}` and `{{pick::}}`, `\,`
  - `{{hidden_key}}` matched in ordinary chat scans (Q7)
- **Importing cards from several applications** (informative advice):
  - resolve assets via `uri`
  - ignore unknown zip members
  - ignore root-level fields other than `spec`, `spec_version` and `data`
  - treat a missing `group_only_greetings` as `[]` and a missing Lorebook `extensions` as `{}`
  - values > 10^11 are probably milliseconds
- **Historical references**: the ZoltanAI, Agnai and SillyTavern names, characterhub.org and the Pygmalion booru are as of May 2023.

#### Open questions / skipped

1. **V3-14, `enabled: false` vs `@@activate` / `@@keep_activate_after_match`:** how implementations resolve this was not verified, so it is not in the spec. Unverified observation: RisuAI's card-import conversion (`characterCards.ts`) does not appear to read `enabled`. The precedence between `@@keep_activate_after_match` and `@@dont_activate_after_match` is also unspecified upstream.
2. **V3-26, float comparison of `spec_version`** ("3.10" == "3.1" < "3.9"; upstream issue #11): the text is unchanged. See "Known open issues" above.
3. **V3-23, `other` / platform-specific `{type}` vs the `x_` prefix:** left as upstream wrote it.
4. **Third-party `lorebook_v3` writers:** not verified in source, so they are left out of the appendix.
5. **Inherited V1/V2 text:** V3's inherited field sections (`name` … `mes_example`, `system_prompt`, `post_history_instructions`, `alternate_greetings`, `tags`, `character_version`, `extensions`) were synced to the SPEC_V2.md wording after editing. So V2-04, V2-08, V2-12, V2-15, V2-16, V2-17 and V2-22 apply to V3 too. In `character_book`, V3 leaves out V2's "(they must still preserve them; see Card object)", because V3 only says applications **MAY** keep unknown fields.
6. **Anchors (V3-38):** no explicit `<a id>` anchors were added. GitHub's `-1`/`-2` suffix anchors for the repeated Lorebook and entry headings (`name`, `extensions`, …) still work.
