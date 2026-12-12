# Character Card V1 Specification

> Based on the [Character Card V2 specification](https://github.com/malfoyslastname/character-card-spec-v2) by malfoyslastname (2023). Reviewed and corrected; see [CHANGELOG.md](CHANGELOG.md).

V1 refers to the format in use across the character card ecosystem as of May 4, 2023.

This document exists for reference in case of ambiguity, and for new implementers.

This document is self-contained.

## Table of contents

- [Keywords](#keywords)
- [Embedding methods](#embedding-methods)
- [Card object](#card-object)
- [Prompt substitution](#prompt-substitution)
- [Fields](#fields)
  * [`name`](#name)
  * [`description`](#description)
  * [`personality`](#personality)
  * [`scenario`](#scenario)
  * [`first_mes`](#first_mes)
  * [`mes_example`](#mes_example)
- [Appendix: Implementation notes (informative)](#appendix-implementation-notes-informative)

## Keywords

Keywords are normative only when written in bold capitals.

- **MUST** / **MUST NOT**: An absolute requirement or prohibition. Adopting this specification requires following it.
- **SHOULD** / **SHOULD NOT**: A strong recommendation, but not a requirement. There may be valid reasons to deviate in particular circumstances, but the full implications must be understood and carefully weighed first.
- **MAY** / **MAY NOT**: A truly optional item. **MAY NOT** never expresses a prohibition; prohibitions use **MUST NOT**.
- **UNSPECIFIED**: Not defined by this specification; implementations decide.

## Embedding methods

- **JSON**: A `.json` file containing the card object, with no image. Discouraged, because it is less user-friendly.
- **PNG/APNG**: The card's JSON string, encoded as UTF-8 and then as base64, stored as the text of a PNG `tEXt` chunk with the keyword `chara` (lowercase).
- **WEBP**: Not covered by this specification, due to technical ambiguities.

## Card object

The V1 format can be represented as this TypeScript type:

```ts
type TavernCardV1 = {
  name: string
  description: string
  personality: string
  scenario: string
  first_mes: string
  mes_example: string
}
```

All fields are mandatory, and every field **MUST** default to the empty string, not `null` or absent/`undefined`.

A V1 card has no `spec` field. A card without a `spec` field is treated as a V1 card; this is how V1 cards are told apart from later versions, whose `spec` is `"chara_card_v2"` or `"chara_card_v3"`. This specification defines only the six fields above.

| Field | Type | Required | Default |
|---|---|---|---|
| `name` | `string` | yes | `""` |
| `description` | `string` | yes | `""` |
| `personality` | `string` | yes | `""` |
| `scenario` | `string` | yes | `""` |
| `first_mes` | `string` | yes | `""` |
| `mes_example` | `string` | yes | `""` |

## Prompt substitution

In prompts sent to the AI, applications **MUST** replace the following placeholders in the fields `description`, `personality`, `scenario`, `first_mes` and `mes_example`. Matching is **case-insensitive**, so for example `<BOT>` and `<bot>` both work.

- `{{char}}` or `<BOT>`: replaced with the value of the card's `name` field.
- `{{user}}` or `<USER>`: replaced with the user's display name, as set in the application.

Applications **MUST** have a default value for the user's name.

Whether `{{user}}` and `<USER>` are replaced inside the `name` field is **UNSPECIFIED**.

## Fields

Details for each field follow.

### `name`

Used to identify the character.

### `description`

A description of the character.

It **SHOULD** be included in every prompt by default.

Names used for this field in application UIs (as of May 2023):

- ZoltanAI: "Personality"
- Agnai: "Persona Attributes" and `{{personality}}`
- SillyTavern: "Description"

### `personality`

A short summary of the character's personality.

It **SHOULD** be included in every prompt by default.

Names used for this field in application UIs (as of May 2023):

- ZoltanAI: "Summary"
- Agnai: No name yet
- SillyTavern: "Personality summary"

### `scenario`

The current context and circumstances of the conversation.

It **SHOULD** be included in every prompt by default.

### `first_mes`

The first message sent by the chatbot, also known as the "greeting."

The chatbot **MUST** send the first message of the conversation, and that message **MUST** be the string in `first_mes`.

### `mes_example`

Example conversations. Applications **MUST** expect card creators to format example conversations like this:

```text
<START>
{{user}}: hi
{{char}}: hello
<START>
{{user}}: hi
Haruhi: hello
```

`<START>` marks the beginning of a new conversation and **MAY** be transformed (for example, into an OpenAI system message saying "Start a new conversation.").

By default, example conversations **SHOULD** be included in the prompt only until the actual conversation fills the context size, and then be pruned to make room for the actual conversation history. This behavior **MAY** be configurable by the user.

## Appendix: Implementation notes (informative)

This appendix is informative. It records how widely used applications behaved when checked in December 2026, against the source revisions listed below. It adds no requirements. Where it differs from the normative text above, the normative text applies.

Sources checked:

- SillyTavern, branch `release`, commit `82b64a45c34facbc98ff4b9f33c067d3ccab6a17`: `src/character-card-parser.js`, `src/endpoints/characters.js`, `public/script.js`, `public/scripts/macros.js`, `public/scripts/macros/engine/MacroEngine.js`, `public/index.html`.
- RisuAI, branch `main`, commit `b50f29ab63d644626fd90c065f037d786da30056`: `src/ts/characterCards.ts`, `src/ts/pngChunk.ts`, `src/ts/cbs.ts`.
- Agnai, branch `dev`, commit `739b1abf9b8ae1c7d36f4e5aed74f81b36f73039`: `web/pages/Character/card-utils.ts`, `web/pages/Character/port.ts`, `web/pages/Character/CreateCharacterForm.tsx`.
- ZoltanAI character editor, `https://zoltanai.github.io/character-editor/`.

### Reading and writing the `chara` chunk

- SillyTavern (`src/character-card-parser.js`) writes the card as a `tEXt` chunk with the keyword `chara`, encoded as UTF-8 and then base64. It also writes a `ccv3` chunk. When reading, it matches the keywords `ccv3` and `chara` case-insensitively and prefers `ccv3` when both are present.
- RisuAI (`src/ts/pngChunk.ts`, `src/ts/characterCards.ts`) reads only `tEXt` chunks and matches the keywords `chara` and `ccv3` exactly, so a chunk named `Chara` is not recognized. It writes a `chara` chunk containing the base64-encoded JSON.
- Agnai (`web/pages/Character/card-utils.ts`) reads PNG and APNG cards from the first `tEXt` chunk in the file, whatever its keyword, and decodes it from base64 as UTF-8.
- Agnai reads WEBP cards from the EXIF `UserComment` field. This specification does not cover WEBP.

### Cards without `spec`

- V1 files found in practice often carry extra root-level fields added by the application that exported them. SillyTavern (`src/endpoints/characters.js`) reads `creatorcomment`, `creator_notes`, `talkativeness`, `creator` and `tags` from the root of a V1 card, and writes `avatar`, `create_date`, `talkativeness`, `creatorcomment` and `fav` at the root (its stored `chat` field is removed on export by `unsetPrivateFields`).
- The older Pygmalion/Gradio format (`char_name`, `char_persona`, `world_scenario`, `char_greeting`, `example_dialogue`) also has no `spec` field, but it is not a V1 card. SillyTavern treats a spec-less JSON card as V1 when it has a `name` field, and as Pygmalion/Gradio when it has a `char_name` field. Agnai (`web/pages/Character/port.ts`) checks for `char_name` first and then detects V1 by the presence of `mes_example`.
- RisuAI (`src/ts/characterCards.ts`) treats any PNG card whose `spec` is neither `"chara_card_v2"` nor `"chara_card_v3"` as an off-spec V1 card.

### Missing fields

- SillyTavern (`src/endpoints/characters.js`) imports V1 JSON cards with missing fields and treats each missing field as `""`. It does not import a spec-less JSON card that has neither a `name` nor a `char_name` field.
- RisuAI (`src/ts/characterCards.ts`) substitutes `"unknown name"` for a missing `name`, `"unknown first message"` for a missing `first_mes`, and `""` for a missing `description`, `personality` or `scenario`.

### Empty `first_mes`

- SillyTavern (`public/script.js`) adds the greeting to a new chat only when it is not empty. When `first_mes` is `""`, no greeting is shown and the user writes first.

### Placeholders

- SillyTavern (`public/scripts/macros.js`, `public/scripts/macros/engine/MacroEngine.js`) replaces `<USER>`, `<BOT>` and `{{...}}` macros case-insensitively. It also accepts `<CHAR>` as an alias for `{{char}}`; `<CHAR>` is not part of V1.
- RisuAI (`src/ts/cbs.ts`) accepts `bot` as an alias for `char`. Its `{{char}}` returns the character's nickname when one is set, and otherwise its name. Nicknames are not part of V1.

### Field names in application UIs

The names listed under [`description`](#description) and [`personality`](#personality) were recorded in May 2023 and are kept for historical reference.

- SillyTavern (`public/index.html`) still labels these fields "Description" and "Personality summary".
- The ZoltanAI character editor is no longer online: its URL returns HTTP 404.
- Agnai (`web/pages/Character/port.ts`) imports the V1 `description` and `personality` together into its persona text, which `web/pages/Character/CreateCharacterForm.tsx` labels "Personality". Agnai's separate field labeled "Description / Creator's notes" is not the V1 `description`; its V2 import fills it from `creator_notes`.
