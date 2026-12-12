<img src="assets/icon.svg" width="64" height="64" alt="">

# Character Card Specs

Reviewed, corrected and cross-checked copies of the **Character Card V1, V2 and V3** specifications. These are the formats AI character frontends such as SillyTavern, RisuAI, Agnai and KoboldAI use to store and exchange character cards.

The upstream specifications are no longer actively edited: V2 was last changed in June 2023 and V3 in July 2024. They contain typos, contradictions and a few technically wrong statements; the best known is that V1 and V2 put the card in a PNG "EXIF field", when it is really a `tEXt` chunk. This repository fixes those problems, records every change, and adds informative notes on how the main applications actually behave.

## The specifications

| File | Format | `spec` / `spec_version` | Where the card is stored | Upstream |
|---|---|---|---|---|
| [SPEC_V1.md](SPEC_V1.md) | Character Card V1 (as of May 4, 2023) | none | PNG `tEXt` chunk `chara`; plain `.json` | [malfoyslastname/character-card-spec-v2](https://github.com/malfoyslastname/character-card-spec-v2) |
| [SPEC_V2.md](SPEC_V2.md) | Character Card V2 (validated May 17, 2023) | `"chara_card_v2"` / `"2.0"` | PNG `tEXt` chunk `chara`; plain `.json` | [malfoyslastname/character-card-spec-v2](https://github.com/malfoyslastname/character-card-spec-v2) |
| [SPEC_V3.md](SPEC_V3.md) | Character Card V3 (2024) | `"chara_card_v3"` / `"3.0"` | PNG `tEXt` chunk `ccv3` (optionally with a V2 backfill in `chara`); `.json`; `.charx` (zip with `card.json`) | [kwaroran/character-card-spec-v3](https://github.com/kwaroran/character-card-spec-v3) |

Each file is self-contained: V2 repeats the V1 fields it inherits, and V3 repeats the V1 and V2 fields. Each file ends with an **Implementation notes (informative)** appendix describing how SillyTavern, RisuAI and Agnai really read and write cards, checked against pinned source commits. The appendices add no requirements.

## Quick reference

### Telling the versions apart

```js
// `card` is the parsed JSON object
if (card.spec === 'chara_card_v3') {
  // V3: fields are in card.data, see SPEC_V3.md
} else if (card.spec === 'chara_card_v2') {
  // V2: fields are in card.data, see SPEC_V2.md
} else if (card.spec === undefined) {
  // V1: fields are at the root, see SPEC_V1.md
}
```

V2 and V3 cards nest their fields in `data`. Many exporters also copy the V1 fields to the root of the object for older readers, so a V2/V3 reader should use `data` and treat root-level fields as legacy. See the appendices for details.

### Reading a card from a PNG

1. Read the PNG `tEXt` chunks.
2. If there is a `ccv3` chunk, use it (V3). Otherwise, use the `chara` chunk (V1/V2).
3. Base64-decode the chunk text, decode the bytes as UTF-8, and parse the result as JSON.

The keyword is lowercase `chara`. Some readers match it case-insensitively, but RisuAI does not. See the V1 appendix.

## What changed compared with upstream

[CHANGELOG.md](CHANGELOG.md) lists every change. It starts with a short **Summary for implementers** listing the changes that can affect code, then gives a per-file table that maps each audit finding to what was done. Commit `eb6d617` has the files as they were before the review.

The review followed these rules:

- **Fixed in place, logged in the changelog.** The spec text contains no inline editorial notes, so it reads cleanly. The changelog records each change and the reason for it.
- **Normative meaning is kept.** **MUST**, **SHOULD** and **MAY** were only changed to fix a clear upstream error or contradiction. Contradictions were resolved the way RisuAI behaves, because it is the reference implementation written by the V3 author. Every such change is marked **NORMATIVE** in the changelog.
- **Literal values are never "corrected".** `embeded://` (sic), `chara-ext-asset_:`, `ccdefault:`, `__asset:`, `spec` values, key names, decorator names and macro names stay exactly as upstream wrote them, because implementations depend on those exact strings.
- **Implementation behavior is informative only.** Where applications differ from the spec, the difference is recorded in the appendix. The spec is not changed to match them.

## Using these files

- Filenames and section anchors are kept stable, so you can link to sections such as `SPEC_V3.md#decorators` or `SPEC_V2.md#character_book`.
- Raw files are plain Markdown and work well as context for code generators and AI coding assistants.
- **GitHub Pages / Jekyll:** the specs use `{{char}}`-style macros, and Liquid removes them. If you publish these files with Jekyll, wrap the content in `{% raw %}…{% endraw %}` or disable Jekyll with a `.nojekyll` file.

## Contributing

Issues and pull requests are welcome. To keep the specs reliable:

1. **Cite evidence.** For a factual change, link to the upstream line or to implementation source at a specific commit.
2. **Leave literal identifiers alone**, even when they look like typos.
3. **Don't add requirements.** Describe application-specific behavior in the informative appendix, not in the normative text.
4. **Update [CHANGELOG.md](CHANGELOG.md)**, and mark any change to normative meaning as **NORMATIVE**.
5. **Keep shared text identical** across the three files: the Keywords, PNG embedding and Prompt substitution sections, and the inherited field descriptions.

## Credits and license

- **V1 and V2:** based on [character-card-spec-v2](https://github.com/malfoyslastname/character-card-spec-v2) by malfoyslastname and contributors. That repository declares no license. The text is reproduced with attribution for reference and interoperability, and its authors keep their rights in it.
- **V3:** based on [character-card-spec-v3](https://github.com/kwaroran/character-card-spec-v3) by kwaroran, © 2024 Kwaroran, under the MIT License.
- This repository's own contributions (corrections, appendices, changelog and this README) are under the [MIT License](LICENSE). See [NOTICE](NOTICE) for the full third-party notices.

This project is not affiliated with SillyTavern, RisuAI, Agnai, KoboldAI or the upstream authors.
