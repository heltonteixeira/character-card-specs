# Character Card V2 Specification

> Based on the [Character Card V2 specification](https://github.com/malfoyslastname/character-card-spec-v2) by malfoyslastname (2023). Reviewed and corrected; see [CHANGELOG.md](CHANGELOG.md).

This document describes the complete Character Card V2 format: the V1 fields (nested inside `data`) and the fields added by V2. V1 refers to the format in use across the character card ecosystem as of May 4, 2023.

**This spec was validated on May 17, 2023 and is ready for adoption.** The `{{original}}` placeholder for `system_prompt` and `post_history_instructions` was added on June 22, 2023.

Application names and UI labels mentioned in this document reflect those applications as of 2023 and may be outdated.

This document is self-contained.

## Table of contents

- [Keywords](#keywords)
- [Purpose of V2](#purpose-of-v2)
- [Embedding methods](#embedding-methods)
- [Card object](#card-object)
- [CharacterBook object](#characterbook-object)
- [Prompt substitution](#prompt-substitution)
- [Fields](#fields)
  * [Fields inherited from V1](#fields-inherited-from-v1): [`name`](#name), [`description`](#description), [`personality`](#personality), [`scenario`](#scenario), [`first_mes`](#first_mes), [`mes_example`](#mes_example)
  * [`spec`](#spec)
  * [`spec_version`](#spec_version)
  * [`creator_notes`](#creator_notes)
  * [`system_prompt`](#system_prompt)
  * [`post_history_instructions`](#post_history_instructions)
  * [`alternate_greetings`](#alternate_greetings)
  * [`character_book`](#character_book)
  * [`tags`](#tags)
  * [`creator`](#creator)
  * [`character_version`](#character_version)
  * [`extensions`](#extensions)
- [CharacterBook fields](#characterbook-fields)
  * [CharacterBook](#characterbook)
  * [Entry](#entry)
- [Appendix: Implementation notes (informative)](#appendix-implementation-notes-informative)

## Keywords

Keywords are normative only when written in bold capitals.

- **MUST** / **MUST NOT**: An absolute requirement or prohibition. Adopting this specification requires following it.
- **SHOULD** / **SHOULD NOT**: A strong recommendation, but not a requirement. There may be valid reasons to deviate in particular circumstances, but the full implications must be understood and carefully weighed first.
- **MAY** / **MAY NOT**: A truly optional item. **MAY NOT** never expresses a prohibition; prohibitions use **MUST NOT**.
- **UNSPECIFIED**: Not defined by this specification; implementations decide.

## Purpose of V2

(Background, non-normative.)

The Character Card V2 specification is a character card format that adds new fields. It is aimed at the ecosystem of projects that use the V1 format. Its aims are:

- With the fields `system_prompt` and `post_history_instructions`, to give botmakers control over the experience that users have with their bots. Some of this control was first lost when users moved away from Character.AI, and then lost further when the "UJB/Jailbreak" technique (post-history instructions) was discovered. This is a source of frustration both for botmakers, who don't know what kind of experience their users are having, and for users, who have to fiddle with very sensitive and frustrating settings.
- With the field `character_book`, to make it more convenient to attach a lorebook to a character, so that users don't have to download and import two separate files. This creates a new distinction between "World book" and "Character book".
- With the field `creator_notes`, to make it easier for botmakers to communicate important information to users.
- With the field `alternate_greetings`, to add a useful new feature to character cards.

## Embedding methods

(Inherited from V1.)

- **JSON**: A `.json` file containing the card object, with no image. Discouraged, because it is less user-friendly.
- **PNG/APNG**: The card's JSON string, encoded as UTF-8 and then as base64, stored as the text of a PNG `tEXt` chunk with the keyword `chara` (lowercase).
- **WEBP**: Not covered by this specification, due to technical ambiguities.

## Card object

The V1 format can be described with this TypeScript definition:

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

The V2 format can be described with:

```ts
type TavernCardV2 = {
  spec: 'chara_card_v2'
  spec_version: '2.0' // May 8th addition
  data: {
    name: string
    description: string
    personality: string
    scenario: string
    first_mes: string
    mes_example: string

    // New fields start here
    creator_notes: string
    system_prompt: string
    post_history_instructions: string
    alternate_greetings: Array<string>
    character_book?: CharacterBook

    // May 8th additions
    tags: Array<string>
    creator: string
    character_version: string
    extensions: Record<string, any> // see the `extensions` section
  }
}
```

A frontend that supports both V1 and V2 would therefore use a type like this:

```ts
type TavernCard = TavernCardV1 | TavernCardV2
```

In plain JavaScript terms, given a card named `chara`:

If `chara.spec === undefined`, the card is treated as a V1 card. For a V1 card, this specification defines only the following fields:

- `chara.name`
- `chara.description`
- `chara.personality`
- `chara.scenario`
- `chara.first_mes`
- `chara.mes_example`

All of these fields are mandatory, and the empty string is their default. This is the V1 format.

If `chara.spec === 'chara_card_v2'`, the following fields are present (with the empty string as the default unless stated otherwise):

- `chara.data.name`
- `chara.data.description`
- `chara.data.personality`
- `chara.data.scenario`
- `chara.data.first_mes`
- `chara.data.mes_example`
- (New fields start here:)
- `chara.data.creator_notes`
- `chara.data.system_prompt`
- `chara.data.post_history_instructions`
- `chara.data.alternate_greetings` (default: empty array)
- `chara.data.tags` (default: empty array)
- `chara.data.creator`
- `chara.data.character_version`
- `chara.data.extensions` (default: `{}`)

`chara.data.character_book` may or may not be present.

All V1 fields follow the V1 definitions given in this document, except that they are nested inside the `data` property.

The V2 spec nests the old and new fields inside a `data` object to prevent V1-only editors from loading a V2 card as if it were a valid V1 card and then silently destroying its V2-only fields on save.

| Field (inside `data`) | Type | Required | Default |
|---|---|---|---|
| `name` | `string` | yes | `""` |
| `description` | `string` | yes | `""` |
| `personality` | `string` | yes | `""` |
| `scenario` | `string` | yes | `""` |
| `first_mes` | `string` | yes | `""` |
| `mes_example` | `string` | yes | `""` |
| `creator_notes` | `string` | yes | `""` |
| `system_prompt` | `string` | yes | `""` |
| `post_history_instructions` | `string` | yes | `""` |
| `alternate_greetings` | `Array<string>` | yes | `[]` |
| `character_book` | `CharacterBook` | no | absent |
| `tags` | `Array<string>` | yes | `[]` |
| `creator` | `string` | yes | `""` |
| `character_version` | `string` | yes | `""` |
| `extensions` | `Record<string, any>` | yes | `{}` |

`spec` (`"chara_card_v2"`) and `spec_version` (`"2.0"`) sit next to `data`, at the root of the card.

Optional properties (those marked `?` in a TypeScript definition, meaning that the property may be absent from the JSON) are allowed to be unsupported by editors and disregarded by frontends; however, they must never be destroyed if they are already in the data.

## CharacterBook object

```ts
/**
 * ? as in `name?: string` means the `name` property may be absent from the JSON
 * (aka this property is optional)
 * OPTIONAL PROPERTIES ARE ALLOWED TO BE UNSUPPORTED BY EDITORS AND DISREGARDED BY
 * FRONTENDS, however they must never be destroyed if already in the data.
 *
 * the `extensions` properties may contain arbitrary key-value pairs, but you are encouraged
 * to namespace the keys to prevent conflicts, and you must never destroy
 * unknown key-value pairs from the data. `extensions` is mandatory and must
 * default to `{}`. `extensions` exists for the character book itself, and for
 * each entry.
 **/
type CharacterBook = {
  name?: string
  description?: string
  scan_depth?: number // agnai: "Memory: Chat History Depth"
  token_budget?: number // agnai: "Memory: Context Limit"
  recursive_scanning?: boolean // no agnai equivalent. whether entry content can trigger other entries
  extensions: Record<string, any>
  entries: Array<{
    keys: Array<string>
    content: string
    extensions: Record<string, any>
    enabled: boolean
    insertion_order: number // if two entries inserted, lower "insertion order" = inserted higher
    case_sensitive?: boolean

    // FIELDS WITH NO CURRENT EQUIVALENT IN SILLY
    name?: string // not used in prompt engineering
    priority?: number // if token budget reached, lower priority value = discarded first

    // FIELDS WITH NO CURRENT EQUIVALENT IN AGNAI
    id?: number // not used in prompt engineering
    comment?: string // not used in prompt engineering
    selective?: boolean // if `true`, require a key from both `keys` and `secondary_keys` to trigger the entry
    secondary_keys?: Array<string> // see field `selective`. ignored if selective == false
    constant?: boolean // if true, always inserted in the prompt (within budget limit)
    position?: 'before_char' | 'after_char' // whether the entry is placed before or after the character defs
  }>
}
```

## Prompt substitution

In prompts sent to the AI, applications **MUST** replace the following placeholders in the fields `description`, `personality`, `scenario`, `first_mes` and `mes_example`. Matching is **case-insensitive**, so for example `<BOT>` and `<bot>` both work.

- `{{char}}` or `<BOT>`: replaced with the value of the card's `name` field.
- `{{user}}` or `<USER>`: replaced with the user's display name, as set in the application.

Applications **MUST** have a default value for the user's name.

Whether `{{user}}` and `<USER>` are replaced inside the `name` field is **UNSPECIFIED**.

## Fields

### Fields inherited from V1

These fields follow the V1 definitions, nested inside `data`.

#### `name`

Used to identify the character.

#### `description`

A description of the character.

It **SHOULD** be included in every prompt by default.

Names used for this field in application UIs (as of May 2023):

- ZoltanAI: "Personality"
- Agnai: "Persona Attributes" and `{{personality}}`
- SillyTavern: "Description"

#### `personality`

A short summary of the character's personality.

It **SHOULD** be included in every prompt by default.

Names used for this field in application UIs (as of May 2023):

- ZoltanAI: "Summary"
- Agnai: No name yet
- SillyTavern: "Personality summary"

#### `scenario`

The current context and circumstances of the conversation.

It **SHOULD** be included in every prompt by default.

#### `first_mes`

The first message sent by the chatbot, also known as the "greeting."

The chatbot **MUST** send the first message of the conversation, and that message **MUST** be the string in `first_mes`.

#### `mes_example`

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

### `spec`

The value for this field **MUST** be `"chara_card_v2"`.

Giving character cards a `spec` field makes it easier to create more card formats in the future, if needed.

### `spec_version`

The value for this field **MUST** be `"2.0"`.

If `spec` indicates a "major version", `spec_version` indicates a "minor version", that is, an extension to an existing spec. Future minor versions of the same spec **MUST** be non-breaking: they may add fields, but not remove fields or change the types of existing fields. This makes it easier to extend the Character Card V2 spec in the future.

### `creator_notes`

A field where creators can include information that will **never** be included in the prompts.

The value for this field **MUST NOT** be used inside prompts. The value for this field **SHOULD** be very discoverable for bot users (at least one paragraph **SHOULD** be displayed).

Frontends should aim to make the information in this field as discoverable as possible, so that botmakers can effectively communicate important usage notes, for example:

- "Bot optimized for GPT-4"
- "In your first response, introduce yourself"
- "High OAI temperature recommended (1.4)"

Screen real estate for at least one paragraph's worth of text should be reserved somewhere discoverable. The existing "Tagline" field on characterhub.org could map to `creator_notes`.

### `system_prompt`

Before V2, the system prompt was set by the user in the frontend settings. An example of common system prompt wording:

> Write {{char}}'s next reply in a fictional chat between {{char}} and {{user}}. Write 1 reply only in internet RP style, italicize actions, and avoid quotation marks. Use markdown. Be proactive, creative, and drive the plot and conversation forward. Write at least 1 paragraph, up to 4. Always stay in character and avoid repetition.

Cards may contain their own system prompt, **meant to completely replace the system prompt set by the user**.

Frontends' default behavior **MUST** be to replace what users understand to be the "system prompt" global setting with the value inside this field. (Exception: if the field value is an empty string, the user's "system prompt" setting or an internal fallback **MUST** be used.)

Frontends **MUST** support the `{{original}}` placeholder, which is replaced with the "system prompt" string that the frontend would have used in the absence of a character `system_prompt` (e.g. the user's own system prompt).

Frontends **MAY** offer ways to replace or supplement character cards' system prompts (in addition to directly editing the card), but it **MUST NOT** be the default behavior.

Rationale: this gives botmakers control over the experience users have with their bots. Frontends may still add a setting for the user's global system prompt to override this field, but it should not be the default. Alternatively, users can simply edit the card if they aren't satisfied with the botmaker's system prompt. Frontends may, if they want, create a setting for text that is appended or prepended to the character's system prompt, but this setting should be different from what is currently understood as the user's system prompt.

### `post_history_instructions`

System instructions written *after* the conversation history have a much stronger weight on current models' generations than instructions written *before* the conversation history (specifically, the system prompt and the `description` field). This was discovered months after the invention of Tavern cards.

Certain frontends have implemented this as a user setting that users can exploit. In Agnai, it is called "UJB" (ultimate jailbreak). In SillyTavern, it was called "Jailbreak" (now "Post-History Instructions").

Botmakers can choose to handle this for the user, if desired. The variety of post-history instructions that users employ makes it very difficult for botmakers to predict how their bot will behave for others, and often gives users a poorer experience than the botmakers intended.

Frontends' default behavior **MUST** be to replace what users understand to be the post-history instructions setting (historically "UJB" or "Jailbreak") with the value inside this field. (Exception: if the field value is an empty string, the user's post-history instructions setting or an internal fallback **MUST** be used.)

Frontends **MUST** support the `{{original}}` placeholder, which is replaced with the post-history instructions string that the frontend would have used in the absence of a character `post_history_instructions` (e.g. the user's own post-history instructions).

Frontends **MAY** offer ways to replace or supplement character cards' `post_history_instructions` (in addition to directly editing the card), but it **MUST NOT** be the default behavior.

Rationale: this gives botmakers control over the experience users have with their bots. Frontends may still add a setting for the user's global post-history instructions to override this field, but it should not be the default. Alternatively, users can simply edit the card if they aren't satisfied with the botmaker's post-history instructions. Frontends may, if they want, create a setting for text that is appended or prepended to the character's post-history instructions, but this setting should be different from what is currently understood as the user's own post-history instructions.

### `alternate_greetings`

Array of strings.

Each string is an alternate greeting, in addition to the one stored in the `first_mes` field. This allows botmakers to offer different starting scenarios for the same character.

Frontends **MUST** offer "swipes" on the character's first message, with each string inside this array being an additional "swipe".

The expected UX for this field is similar to the "swiping" mechanisms that Agnai and SillyTavern have implemented for non-greeting bot messages.

### `character_book`

A character-specific lorebook.

The type is `CharacterBook`, defined in [the CharacterBook object](#characterbook-object) section above; each of its fields is described in [CharacterBook fields](#characterbook-fields).

Terms:

- **Lorebook**: An object containing entries that are included in the prompt when
    specified keywords are found in the conversation history. The term was coined by
    NovelAI. Called "Memory Book" in Agnai and "World Info" in SillyTavern.
- **World book**: A *kind* of lorebook that is not tied to any character card,
    and applies to all of the user's chats. This is also what Agnai's Memory Book
    and SillyTavern's World Info are.
- **Character book**: A *kind* of lorebook that is embedded
    into character cards, and only applies to that character's chats.

Frontends **MUST** use the character lorebook by default.

Character editors **MUST** save character lorebooks in the specified format.

Character lorebooks **SHOULD** stack with the user's "world book"/"world info"/"memory book". (The character book **SHOULD** take full precedence over the world book.)

Rationale: it has become very common for character cards to be meant for use in combination with a specific World book. However, botmakers are not confident that users are properly getting their recommended world books, and the extra effort required for users to download and import external world books turns them away from using this kind of character card.

Character books should stack with world books, not replace them (this is a recommendation and not a requirement). If a user has an active world book, and a character card has a character book, then the active chat should pull from both books. The two lorebooks may use different weighting scales, so **the Character Book should be used first**, and then, if there is any remaining space allocated for the prompt's lorebook section, the World Book should be used second.

The format used is neither Agnai's nor SillyTavern's, but is compatible with the current features of both. Frontends may choose to ignore fields they don't support (they must still preserve them; see [Card object](#card-object)), but are encouraged to try to adapt them to their own system. The format differs from Agnai's and SillyTavern's because their formats might change over time; other frontends should not have to keep up with the format changes of other frontends, so there should be an immutable spec for character cards.

### `tags`

An array of strings (default: empty array).

There is no restriction on what strings are valid.

This field **SHOULD NOT** be used for prompt engineering. (Botmakers do not expect the tags to be used for this purpose.)

This field **MAY** be used for frontend sorting and filtering (which **SHOULD** be case-insensitive).

Characterhub.org and the Pygmalion booru already have tags, so V1 cards can easily be converted to V2 with tags, at least on Characterhub.

### `creator`

The name of the creator of the card.

This field **MUST NOT** be used for prompt engineering.

This field **MAY** be shown on frontends.

It is already present on characterhub.org and can be added automatically. Characterhub.org also supports anonymous upload, so a botmaker's name is not put in by accident.

### `character_version`

Version of the character card. This is a string, not a number.

This field **MUST NOT** be used for prompt engineering.

This field **MAY** be shown on frontends and used for sorting.

It is common for people to download multiple versions of the same character. This field makes it easier for applications to distinguish between versions. Characterhub already has an automatic versioning system.

### `extensions`

This field is for applications to store extra data that is not part of the specification.

This field **MUST** default to an empty object (`{}`).

This field **MAY** contain any arbitrary JSON key-value pairs. It is an object whose property names must be strings, and whose property values may be any valid JSON value.

Character editors **MUST NOT** destroy unknown key-value pairs when importing and exporting character cards.

Applications **MAY** store any unspecified data in this object.

Applications **SHOULD** namespace any key they use to prevent conflicts, e.g. `"agnai/voice": /* ... */` or `"agnai_voice": /* ... */` or `"agnai": { "voice": /* ... */ }`.

Example:

```json
{
  "data": {
    "extensions": {
      "text_color": "#ff3333",
      "agnai/voice": { "service": "elevenlabs", "id": "Bella" },
      "risu": {
        "expressions": {
          "happy": "https://cdn.risu.com/mary_happy.png",
          "sad": "https://cdn.risu.com/mary_sad.png"
        }
      }
    }
  }
}
```

## CharacterBook fields

These tables are derived from the type comments in [the CharacterBook object](#characterbook-object). Optional properties may be unsupported or disregarded by applications, but must never be destroyed if they are already in the data.

### CharacterBook

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | no | |
| `description` | `string` | no | |
| `scan_depth` | `number` | no | Agnai equivalent: "Memory: Chat History Depth". |
| `token_budget` | `number` | no | Agnai equivalent: "Memory: Context Limit". |
| `recursive_scanning` | `boolean` | no | Whether entry content can trigger other entries. No Agnai equivalent as of May 2023. |
| `extensions` | `Record<string, any>` | yes | Mandatory; **MUST** default to `{}`. Same rules as the card's [`extensions`](#extensions). |
| `entries` | `Array<Entry>` | yes | The entries (see [Entry](#entry)). |

### Entry

| Field | Type | Required | Description |
|---|---|---|---|
| `keys` | `Array<string>` | yes | |
| `content` | `string` | yes | |
| `extensions` | `Record<string, any>` | yes | Mandatory; **MUST** default to `{}`. Same rules as the card's [`extensions`](#extensions). |
| `enabled` | `boolean` | yes | |
| `insertion_order` | `number` | yes | If two entries are inserted, the one with the lower `insertion_order` is inserted higher (earlier) in the prompt. |
| `case_sensitive` | `boolean` | no | |
| `name` | `string` | no | Not used in prompt engineering. No equivalent in SillyTavern as of May 2023. |
| `priority` | `number` | no | If the token budget is reached, the entry with the lower priority value is discarded first. No equivalent in SillyTavern as of May 2023. |
| `id` | `number` | no | Not used in prompt engineering. No equivalent in Agnai as of May 2023. |
| `comment` | `string` | no | Not used in prompt engineering. No equivalent in Agnai as of May 2023. |
| `selective` | `boolean` | no | If `true`, require a key from both `keys` and `secondary_keys` to trigger the entry. No equivalent in Agnai as of May 2023. |
| `secondary_keys` | `Array<string>` | no | See `selective`. Ignored if `selective` is `false`. No equivalent in Agnai as of May 2023. |
| `constant` | `boolean` | no | If `true`, the entry is always inserted in the prompt (within the budget limit). No equivalent in Agnai as of May 2023. |
| `position` | `'before_char'` \| `'after_char'` | no | Whether the entry is placed before or after the character definitions. No equivalent in Agnai as of May 2023. |

## Appendix: Implementation notes (informative)

This appendix is informative. It records how widely used applications behaved when checked in December 2026, against the source revisions listed below. It adds no requirements. Where it differs from the normative text above, the normative text applies.

Sources checked:

- SillyTavern (`SillyTavern/SillyTavern`, branch `release`) @ `82b64a4`: `src/character-card-parser.js`, `src/endpoints/characters.js`, `public/scripts/world-info.js`, `public/scripts/PromptManager.js`, `public/scripts/power-user.js`, `public/script.js`, `public/index.html`
- RisuAI (`kwaroran/RisuAI`) @ `b50f29a`: `src/ts/characterCards.ts`, `src/ts/process/index.svelte.ts`
- Agnai (`agnaistic/agnai`) @ `739b1ab`: `common/characters.ts`, `web/pages/Character/port.ts`, `web/pages/Character/CreateCharacterForm.tsx`
- ZoltanAI character editor, `https://zoltanai.github.io/character-editor/`

### PNG chunks

- SillyTavern writes a second `tEXt` chunk with the keyword `ccv3` next to the `chara` chunk. It holds the same card relabeled as `chara_card_v3` / `"3.0"`. When reading, SillyTavern matches the keyword case-insensitively and prefers `ccv3` over `chara` (`src/character-card-parser.js`).
- RisuAI matches the keyword `chara` exactly (case-sensitively) when reading, and writes `chara` (`src/ts/characterCards.ts`).

### Root-level fields and the `data` object

- V2 cards exported by SillyTavern and Agnai also carry copies of the six V1 fields at the root of the card, next to `spec`, `spec_version` and `data`. SillyTavern additionally writes its own legacy root fields `creatorcomment`, `avatar`, `talkativeness`, `fav`, `tags` and `create_date` (`src/endpoints/characters.js`, `charaFormatData`; the stored `chat` field is removed on export by `unsetPrivateFields`; Agnai `common/characters.ts`).
- When reading a V2 card, SillyTavern copies the values from `data` over the root fields, so the values in `data` win (`src/endpoints/characters.js`, `readFromV2`).
- Because of these root copies, such V2 cards do load in V1-only editors, which partly defeats the reason given for nesting the fields in `data`.
- Cards without a `spec` field found in practice often carry extra root fields besides the six V1 fields, added by the application that wrote them. For example, SillyTavern keeps `creatorcomment`, `avatar`, `chat`, `talkativeness`, `fav`, `create_date` and `tags` at the root of the cards it stores, and when it imports a card without `spec`, it reads `creatorcomment`, `creator_notes`, `talkativeness`, `creator` and `tags` from the root (`src/endpoints/characters.js`, `charaFormatData`, `convertToV2` and `importFromJson`).

### Placeholder substitution

- SillyTavern also replaces `{{char}}` and `{{user}}` in `system_prompt` and `post_history_instructions`: both are passed through `baseChatReplace`, which calls `substituteParams` (`public/script.js`).
- RisuAI also runs `post_history_instructions` through its placeholder parser (`src/ts/process/index.svelte.ts`).

### `extensions` keys

- Not every application namespaces its keys. SillyTavern writes `talkativeness`, `fav`, `world` and `depth_prompt` directly in `data.extensions` (`src/endpoints/characters.js`, `charaFormatData`). Agnai writes `depth_prompt` alongside its namespaced `agnai` key (`common/characters.ts`). RisuAI writes `depth_prompt` alongside its namespaced `risuai` key (`src/ts/characterCards.ts`).

### Character book

- SillyTavern does not use an embedded `character_book` by default. When a card with an embedded book is opened, it asks the user whether to import the book ("This character has an embedded World/Lorebook. Would you like to import it now?"), and uses it only after import (`public/scripts/world-info.js`, `checkEmbeddedWorld`).
- SillyTavern's exported `character_book` contains only `entries` and `name`; the book-level `extensions` object is omitted (`src/endpoints/characters.js`, `convertWorldInfoToCharacterBook`).
- SillyTavern stores entry case sensitivity in `entry.extensions.case_sensitive` instead of the top-level `case_sensitive`, and reads only the `extensions` value on import (`src/endpoints/characters.js`, `convertWorldInfoToCharacterBook`; `public/scripts/world-info.js`, `convertCharacterBook`).
- SillyTavern writes `position` as `'before_char'` only for its position `0`, and as `'after_char'` for every other position; the real position is kept in `entry.extensions.position` (`src/endpoints/characters.js`, `convertWorldInfoToCharacterBook`).
- SillyTavern adds a non-spec `use_regex: true` field to every exported entry (`src/endpoints/characters.js`, `convertWorldInfoToCharacterBook`).

### Field names in application UIs

The names listed under [`description`](#description) and [`personality`](#personality) were recorded in May 2023 and are kept for historical reference.

- SillyTavern (`public/index.html`) still labels these fields "Description" and "Personality summary".
- The ZoltanAI character editor is no longer online: its URL returns HTTP 404.
- Agnai (`web/pages/Character/port.ts`) imports the V1 `description` and `personality` together into its persona text, which `web/pages/Character/CreateCharacterForm.tsx` labels "Personality". Agnai's separate field labeled "Description / Creator's notes" is not the V1 `description`; its V2 import fills it from `creator_notes`.
