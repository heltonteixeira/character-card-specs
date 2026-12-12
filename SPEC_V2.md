# Character Card V2 Specification

This document describes the complete Character Card V2 format: the V1 fields (nested inside `data`) and the fields added by V2. V1 refers to the format in use across the character card ecosystem as of May 4th 2023.

**This spec was validated on May 17th 2023 and is ready for adoption.**

This document is self-contained.

## Table of contents

- [Keywords](#keywords)
- [Purpose of V2](#purpose-of-v2)
- [Embedding methods](#embedding-methods)
- [Card object](#card-object)
- [CharacterBook object](#characterbook-object)
- [Prompt substitution](#prompt-substitution)
- [Fields](#fields)
  * [Fields inherited from V1](#fields-inherited-from-v1): `name`, `description`, `personality`, `scenario`, `first_mes`, `mes_example`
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

## Keywords

- **MUST/MUST NOT**: Adoption of this spec requires adhering to this requirement.
- **SHOULD**/**SHOULD NOT**: A strong recommendation, but not a requirement.
    There may be very specific cases where this can be ignored, but the
    implications must be fully understood.
- **MAY/MAY NOT**: A truly optional proposition.
- **UNSPECIFIED**: Not defined by this specification; implementations decide.

## Purpose of V2

The Character Card V2 specification is a format for character cards containing new fields, aimed at the ecosystem of projects using the V1 format. Its aims:

- With the fields `system_prompt` and `post_history_instructions`, to give botmakers control over the experience that users have with their bots. Some of this control was first lost when abandoning Character.AI, and then further lost when the "UJB/Jailbreak" tech was discovered. It is a source of frustration for both botmakers who don't know what kind of experience their users are having, and for users who have to fiddle with very sensitive and frustrating settings.
- With the field `character_book`, to make it more convenient to attach a lorebook to a character, so users don't have to download and import two separate files. This creates a new "World book" vs "Character book" distinction.
- With the field `creator_notes`, to make it easier for botmakers to communicate important information to users.
- With the field `alternate_greetings`, to add a new useful feature to the character cards.

## Embedding methods

(Inherited from V1.)

- .json file with no image. Discouraged for user-friendliness.
- PNG/APNG: JSON string encoded in base64 inside the "Chara" EXIF metadata field.
- WEBP: **Not covered by the spec due to technical ambiguities.**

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
    extensions: Record<string, any> // see details for explanation
  }
}
```

A frontend supporting both V1 and V2 would hence use a type looking like:

```ts
type TavernCard = TavernCardV1 | TavernCardV2
```

In plain JavaScript terms, given a card named `chara`:

If `chara.spec === undefined`, then the card contains nothing but:

- `chara.name`
- `chara.description`
- `chara.personality`
- `chara.scenario`
- `chara.first_mes`
- `chara.mes_example`

And all these fields are mandatory (empty string being the default). This is the V1 format.

If `chara.spec === 'chara_card_v2'`, then the following fields are present (empty string as the default unless specified otherwise):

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
- `chara.data.alternate_greetings`
- `chara.data.tags` (default: empty array)
- `chara.data.creator`
- `chara.data.character_version`
- `chara.data.extensions` (default: `{}`)

`chara.data.character_book` may or may not be present.

All V1 fields follow the V1 definitions given in this document, other than being nested inside the `data` property.

The reason why old and new fields are nested into a `data` object in the V2 spec is to prevent V1-only editors from successfully loading a V2 card, but silently destroying its V2-only fields.

| Field (inside `data`) | Type | Required | Default |
|---|---|---|---|
| `name` | string | yes | `""` |
| `description` | string | yes | `""` |
| `personality` | string | yes | `""` |
| `scenario` | string | yes | `""` |
| `first_mes` | string | yes | `""` |
| `mes_example` | string | yes | `""` |
| `creator_notes` | string | yes | `""` |
| `system_prompt` | string | yes | `""` |
| `post_history_instructions` | string | yes | `""` |
| `alternate_greetings` | Array<string> | yes | `[]` |
| `character_book` | CharacterBook | no | absent |
| `tags` | Array<string> | yes | `[]` |
| `creator` | string | yes | `""` |
| `character_version` | string | yes | `""` |
| `extensions` | Record<string, any> | yes | `{}` |

`spec` (`"chara_card_v2"`) and `spec_version` (`"2.0"`) sit next to `data`, at the root of the card.

Optional properties (those marked `?` in a TypeScript definition, meaning the property may be absent from the JSON) are allowed to be unsupported by editors and disregarded by frontends; however they must never be destroyed if already in the data.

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

In prompts sent to the AI, the fields `description`, `personality`, `scenario`, `first_mes`, and `mes_example` **MUST** replace the following magic strings, with a **case-insensitive** search (e.g. `<BOT>` and `<bot>` both work):
- {{char}} or `<BOT>` to the value of the card's `name` field
- {{user}} or `<USER>` to the application's set display name.

A default value for the user's name **MUST** exist.

Whether {{user}} and `<USER>` should be replaced inside the `name` field is an **UNSPECIFIED** edge case.

## Fields

### Fields inherited from V1

These fields follow the V1 definitions, nested inside `data`.

#### `name`

Used to identify a character.

#### `description`

Description of the character.

**SHOULD** be included by default in every prompt.

Front-facing alternative names used by existing projects:

- ZoltanAI: "Personality"
- Agnai: "Persona Attributes" and "{{personality}}"
- Silly: "Description"

#### `personality`

A short summary of the character's personality.

**SHOULD** be included by default in every prompt.

Front-facing alternative names used by existing projects:

- ZoltanAI: "Summary"
- Agnai: No name yet
- Silly: "Personality summary"

#### `scenario`

The current context and circumstances to the conversation.

**SHOULD** be included by default in every prompt.

#### `first_mes`

First message sent by the chatbot, also known as "greeting."

The chatbot **MUST** be the first one to send a message, and that message
**MUST** be the string inside `first_mes`.

#### `mes_example`

Example conversations. It **MUST** be expected that botmakers format example
conversations like this:

```
<START>
{{user}}: hi
{{char}}: hello
<START>
{{user}}: hi
Haruhi: hello
```

`<START>` marks the beginning of a new conversation and **MAY** be transformed
(e.g. into an OpenAI System message saying "Start a new conversation.")

Example conversations **SHOULD**, by default, only be included in the prompt
until actual conversation fills up the context size, and then be pruned to make
room for actual conversation history. This behavior **MAY** be configurable by the user.

### `spec`

The value for this field **MUST** be `"chara_card_v2"`.

Ensuring character cards have a `spec` field makes it easier to create more card formats in the future, if needed.

### `spec_version`

The value for this field **MUST** be `"2.0"`.

If `spec` indicates a "major version", `spec_version` indicates "minor versions", or extensions to an existing spec. Future minor versions for the same spec **MUST** be non-breaking, i.e. they may add fields, but not remove them or change the type of existing fields. This makes it easier to extend the Character Card V2 spec in the future.

### `creator_notes`

A field where creators can include information that will **never** be included in the prompts.

The value for this field **MUST NOT** be used inside prompts. The value for this field **SHOULD** be very discoverable for bot users (at least one paragraph **SHOULD** be displayed).

Frontends should aim to make the information in this field as discoverable as possible so that botmakers can effectively communicate important usage notes, for example:

- "Bot optimized for GPT-4"
- "In your first response, introduce yourself"
- "High OAI temperature recommended (1.4)"

Screen estate for at least one paragraph' worth of text should be reserved somewhere discoverable. The existing field on characterhub.org named "Tagline" could map to `creator_notes`.

### `system_prompt`

Up until V2, system prompt was set by the user in the frontend settings. An example of common system prompt wording might be:

> Write {{char}}'s next reply in a fictional chat between {{char}} and {{user}}. Write 1 reply only in internet RP style, italicize actions, and avoid quotation marks. Use markdown. Be proactive, creative, and drive the plot and conversation forward. Write at least 1 paragraph, up to 4. Always stay in character and avoid repetition.

Cards may contain their own system prompt, **meant to completely replace the system prompt set by the user**.

Frontends' default behavior **MUST** be to replace what users understand to be the "system prompt" global setting with the value inside this field. (Exception: if the field value is an empty string, the user's "system prompt" setting or an internal fallback **MUST** be used.)

Frontends **MUST** support the `{{original}}` placeholder, which is replaced with the "system prompt" string that the frontend would have used in the absence of a character `system_prompt` (e.g. the user's own system prompt).

Frontends **MAY** offer ways to replace or supplement character cards' system prompt (in addition to directly editing the card), but it **MUST NOT** be the default behavior.

Rationale: this gives botmakers control over the experience users have with their bots. Frontends may still add a setting for the user's global system prompt to override this field, but it should not be the default. Alternatively, users can simply edit the card if they aren't satisfied with the botmaker's system prompt. Frontends may, if they want, create a setting for a text that is appended or prepended to the character system prompts, but this setting should be different from what is currently understood as the user system prompt.

### `post_history_instructions`

System instructions written *after* the conversation history have a much stronger weight on current models' generations than instructions written *before* the conversation history (specifically, the system prompt and the `description` field). This was discovered months after the invention of Tavern cards.

This has been implemented for users to exploit in certain frontends as a user setting. In Agnai, it's called "UJB" (ultimate jailbreak). In Silly, it's called "Jailbreak".

Botmakers can choose to handle this for the user, if desired. The variety of post-history instructions users are employing makes it very difficult for a botmaker to predict how their bot will behave for others, and indeed, often causes users to have poorer experiences than the botmakers intended.

Frontends' default behavior **MUST** be to replace what users understand to be the "ujb/jailbreak" setting (the Agnai UJB and the Silly Jailbreak) with the value inside this field. (Exception: if the field value is an empty string, the user's "ujb/jailbreak" setting or an internal fallback **MUST** be used.)

Frontends **MUST** support the `{{original}}` placeholder, which is replaced with the "ujb/jailbreak" string that the frontend would have used in the absence of a character `post_history_instructions` (e.g. the user's own ujb/jailbreak).

Frontends **MAY** offer ways to replace or supplement character cards' post_history_instructions (in addition to directly editing the card), but it **MUST NOT** be the default behavior.

Rationale: this gives botmakers control over the experience users have with their bots. Frontends may still add a setting for the user's global UJB/Jailbreak to override this field, but it should not be the default. Alternatively, users can simply edit the card if they aren't satisfied with the botmaker's post-history instructions. Frontends may, if they want, create a setting for a text that is appended or prepended to the character post-history instructions, but this setting should be different from what is currently understood as the UJB/Jailbreak.

### `alternate_greetings`

Array of strings.

Each string represents an additional alternate greeting to the one stored in the `first_mes` field. This allows botmakers to offer different starting scenarios for the same character.

Frontends **MUST** offer "swipes" on character first messages, each string inside this array being an additional "swipe".

The expected UX for this field is similar to the "swiping" mechanisms Agnai and Silly have implemented for non-greeting bot messages.

### `character_book`

A character-specific lorebook.

The type is `CharacterBook`, defined in [the CharacterBook object](#characterbook-object) section above; each of its fields is described in [CharacterBook fields](#characterbook-fields).

Terms:

- **Lorebook**: An object containing entries which are included in the prompt when
    specified keywords are found in the conversation history. Term coined by
    Novel.AI. Named Memory Book in Agnai and World Info in Silly.
- **World book**: A *kind* of lorebook which is not tied to any character card,
    and applies to all of the user's chat. This is also what Agnai's Memory Book
    and Silly's World Info are.
- **Character book**: A *kind* of lorebook which is embedded
    into character cards, and only applied for that character's chats.

Frontends **MUST** use the character lorebook by default.

Character editors **MUST** save character lorebooks in the specified format.

Character lorebook **SHOULD** stack with user "world book"/"world info"/"memory book". (Character book **SHOULD** take full precedence over world book.)

Rationale: it has become very common for character cards to be meant to be used in combination with a specific World book. However, botmakers are not confident that users are properly getting their recommended world books, and the extra effort required for users to download and import external worldbooks turns them away from using this kind of character card.

Character books should stack with world books, not replace them (this is a recommendation and not a requirement). If a user has an active world book, and a character card has a character book, then the active chat should pull from both books. The two lorebooks may use different weighing scales, so **the Character Book should be used first**, and then if there is any remaining space allocated for the prompt's lorebook section, the World Book should be used second.

The format used is neither Agnai's nor Silly's, but is compatible with the current features of both. Frontends may choose not to ignore fields they don't support, but are encouraged try to adapt them to their own system. The format differs from Agnai's and Silly's because their formats might change over time; other frontends should not have to keep up with the format changes of other frontends, so there should be an immutable spec for character cards.

### `tags`

An array of strings (default: empty array).

There is no restriction on what strings are valid.

This field **SHOULD NOT** be used in the prompt engineering. (Botmakers do not expect the tags to be used for this purpose.)

This field **MAY** be used for frontend sorting/filtering purposes (**SHOULD** be
case-insensitive).

characterhub.org and the pygmalion booru already have tags, so V1 cards can be easily converted to V2 with tags, at least on characterhub.

### `creator`

The name of the creator of the card.

This field **MUST NOT** be used for prompt engineering.

This field **MAY** be shown on frontends.

It is already present on characterhub.com and can be added automatically. Characterhub.com also supports anonymous upload, so a botmaker's name is not put in by accident.

### `character_version`

Version of the character card. This is a string, not a number.

This field **MUST NOT** be used for prompt engineering.

This field **MAY** be shown on frontends and used for sorting.

It is common for people to download multiple versions of the same character. This field makes it possible for applications to more easily distinguish between versions. Characterhub has an automatic versioning system already.

### `extensions`

This field is for applications to store extra data that is not part of the specification.

This field **MUST** default to an empty object (`{}`).

This field **MAY** contain any arbitrary JSON key-value pair. It is an object whose property names must be strings, and whose property values may be any valid JSON value.

Character editors **MUST NOT** destroy unknown key-value pairs when importing and exporting character cards.

Applications **MAY** store any unspecified data in this object.

Applications **SHOULD** namespace any key they use to prevent conflicts, e.g.
`"agnai/voice": /* ... */` or `"agnai_voice": /* ... */` or `"agnai": { "voice": /* ... */ }"`.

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

Derived from the type comments in [the CharacterBook object](#characterbook-object). Optional properties may be unsupported or disregarded by applications but must never be destroyed if already in the data.

### CharacterBook

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | no | |
| `description` | string | no | |
| `scan_depth` | number | no | Agnai equivalent: "Memory: Chat History Depth". |
| `token_budget` | number | no | Agnai equivalent: "Memory: Context Limit". |
| `recursive_scanning` | boolean | no | Whether entry content can trigger other entries. No Agnai equivalent. |
| `extensions` | Record<string, any> | yes | Mandatory; **MUST** default to `{}`. Same rules as the card's [`extensions`](#extensions). |
| `entries` | Array | yes | The entries (below). |

### Entry

| Field | Type | Required | Description |
|---|---|---|---|
| `keys` | Array<string> | yes | |
| `content` | string | yes | |
| `extensions` | Record<string, any> | yes | Mandatory; **MUST** default to `{}`. Same rules as the card's [`extensions`](#extensions). |
| `enabled` | boolean | yes | |
| `insertion_order` | number | yes | If two entries are inserted, the lower `insertion_order` is inserted higher. |
| `case_sensitive` | boolean | no | |
| `name` | string | no | Not used in prompt engineering. No current equivalent in Silly. |
| `priority` | number | no | If the token budget is reached, the entry with the lower priority value is discarded first. No current equivalent in Silly. |
| `id` | number | no | Not used in prompt engineering. No current equivalent in Agnai. |
| `comment` | string | no | Not used in prompt engineering. No current equivalent in Agnai. |
| `selective` | boolean | no | If `true`, require a key from both `keys` and `secondary_keys` to trigger the entry. No current equivalent in Agnai. |
| `secondary_keys` | Array<string> | no | See `selective`. Ignored if `selective` is false. No current equivalent in Agnai. |
| `constant` | boolean | no | If true, always inserted in the prompt (within budget limit). No current equivalent in Agnai. |
| `position` | `'before_char'` \| `'after_char'` | no | Whether the entry is placed before or after the character defs. No current equivalent in Agnai. |
