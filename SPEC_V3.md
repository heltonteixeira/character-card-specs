# Character Card V3 Specification

> Based on the [Character Card V3 specification](https://github.com/kwaroran/character-card-spec-v3) by kwaroran (2024, MIT). Reviewed and corrected; see [CHANGELOG.md](CHANGELOG.md).

This document describes the complete Character Card V3 specification (shortened to CCv3): the fields inherited from V1 and V2, the fields added by V3, the Lorebook format, decorators and curly braced syntaxes.

This document is self-contained. Sections taken over from the V1 and V2 specifications are repeated here.

## Table of contents

- [Keywords](#keywords)
- [Embedding methods](#embedding-methods)
- [Card object](#card-object)
- [Prompt substitution](#prompt-substitution)
- [Fields](#fields)
- [Lorebook](#lorebook)
- [Lorebook fields](#lorebook-fields)
- [Entry fields](#entry-fields)
- [Optional entry fields](#optional-entry-fields)
- [Decorators](#decorators)
- [Curly braced syntaxes](#curly-braced-syntaxes)
- [Appendix: Implementation notes (informative)](#appendix-implementation-notes-informative)

## Keywords

Keywords are normative only when written in bold capitals.

- **MUST** / **MUST NOT**: An absolute requirement or prohibition. Adopting this specification requires following it.
- **SHOULD** / **SHOULD NOT**: A strong recommendation, but not a requirement. There may be valid reasons to deviate in particular circumstances, but the full implications must be understood and carefully weighed first.
- **MAY** / **MAY NOT**: A truly optional item. **MAY NOT** never expresses a prohibition; prohibitions use **MUST NOT**.
- **UNSPECIFIED**: Not defined by this specification; implementations decide.

The terms REQUIRED and SHALL mean **MUST**; SHALL NOT means **MUST NOT**; RECOMMENDED means **SHOULD**; NOT RECOMMENDED means **SHOULD NOT**; OPTIONAL means **MAY**.

This specification also uses the following terms:

- **IN ANY CASE**: This phrase means that the application must do the action described in the sentence in any case, even if it violates other rules in the specification.
- Application: An application that uses the Character Card V3 specification.
- Character Editor: An editor that is used to create and edit Character Card V3 objects.
- Creator Note: A note that **SHOULD** be very discoverable for bot users.
- Regex pattern: A regular expression pattern that is used to match text, for example `/hello/i`.

## Embedding methods

### PNG/APNG

CharacterCardV3 objects can be embedded in PNG or APNG files. The CharacterCardV3 object **MUST** be embedded in the PNG or APNG file as a `tEXt` chunk. The `tEXt` chunk **MUST** be named `ccv3`, and its value **MUST** be the JSON string of the CharacterCardV3 object, encoded as UTF-8 and then as base64.

Applications **MAY** also write a Character Card V2 object (a "backfill") into a `chara` `tEXt` chunk of the same PNG/APNG file, for applications that only support V2. An application that writes such a backfill **SHOULD** put a warning for the user into the `creator_notes` field of that V2 object, such as: `This character card is Character Card V3, but it is loaded as a Character Card V2. Please use a Character Card V3 compatible application to use this character card properly.` The warning is not needed if the file is exported only as Character Card V2 and not as Character Card V3. The backfilled `chara` chunk **SHOULD** be trimmed on import.

If the application detects both a `chara` chunk and a `ccv3` chunk, the application **SHOULD** use the `ccv3` chunk.

PNG/APNG files **MAY** have additional `tEXt` chunks that work like the assets embedded in CHARX files. Such a `tEXt` chunk **MUST** be named `chara-ext-asset_:{path}`, and its value **MUST** be the base64-encoded binary data. The asset can then be accessed with the `__asset:{path}` URI. However, implementing this in new applications **SHOULD** be avoided, and CHARX files **SHOULD** be used instead.

Legacy (V1/V2) cards store the card's JSON string, encoded as UTF-8 and then as base64, as the text of a PNG `tEXt` chunk with the keyword `chara` (lowercase). WEBP embedding is not covered by the V1 and V2 specifications, due to technical ambiguities, and this specification does not define it either.

### JSON

CharacterCardV3 objects can be embedded in JSON files. The JSON file **MUST** be a CharacterCardV3 object.

### CHARX

CharacterCardV3 objects can be embedded in CHARX files. CHARX is a file format that is used to store a CharacterCardV3 object: a zip file that contains the CharacterCardV3 object as a JSON file, together with embedded assets. The CHARX file **MUST** contain a JSON file that holds the CharacterCardV3 object. This JSON file **MUST** be named `card.json` and be located at the root of the zip file. The assets embedded in the CHARX file can be accessed with `embeded://path/to/asset.png` URIs (not `embedded://`). The path is case-sensitive and separated by `/`. CHARX files use the `.charx` file extension.

A CHARX file **SHOULD** follow these rules when saving assets:
- If the asset is an image, such as `.png` or `.avif`, the asset **SHOULD** be saved in the `assets/{type}/images/` directory.
- If the asset is audio, such as `.mp3`, the asset **SHOULD** be saved in the `assets/{type}/audio/` directory.
- If the asset is a video, such as `.mp4` or `.webm`, the asset **SHOULD** be saved in the `assets/{type}/video/` directory.
- If the asset is a Live2D model, the assets **SHOULD** be saved in the `assets/{type}/l2d/` directory.
- If the asset is a 3D model, such as `.mmd` or `.obj`, the asset **SHOULD** be saved in the `assets/{type}/3d/` directory.
- If the asset is an AI model, such as `.safetensors`, `.ckpt` or `.onnx`, the asset **SHOULD** be saved in the `assets/{type}/ai/` directory.
- If the asset is a font, such as `.otf` or `.ttf`, the asset **SHOULD** be saved in the `assets/{type}/fonts/` directory.
- If the asset is programming code, such as `.lua` or `.js`, the asset **SHOULD** be saved in the `assets/{type}/code/` directory.
- If the asset is another type of file, the asset **SHOULD** be saved in the `assets/{type}/other/` directory.

This **MUST NOT** be taken to mean that the application must support these features, or that these directories always exist.

The `{type}` **SHOULD** be determined by where the asset is used. If the asset is used as an icon, the `{type}` **SHOULD** be `icon`. If the asset is used as a background, the `{type}` **SHOULD** be `background`. If the asset is used as an emotion, the `{type}` **SHOULD** be `emotion`. If the asset is used as a user icon, the `{type}` **SHOULD** be `user_icon`. If the asset is used as another type of asset, the `{type}` **SHOULD** be `other`. Platform-specific assets **MAY** use a platform-specific `{type}`.

Application-specific data can be stored as a JSON file in the root of the zip file. Frontends **MAY** use this file to store data that is not related to the CharacterCardV3 object.

The zip file **SHOULD NOT** be encrypted, and **SHOULD** use only characters in the ASCII range for the file names and file paths inside the zip file, to prevent compatibility issues.

Applications **MAY** reject a CHARX file if the file is too large, is corrupted, is not a valid zip file, is encrypted and the application does not support decryption, is encrypted and the password is incorrect, or has any other property that the application does not support.

## Card object

The CharacterCard object is a JSON object that contains the information about the character card. It is a superset of the V2 card object (`TavernCardV2`), except for the fields that are changed or removed. This document describes all of its fields, including the ones inherited from V1 and V2.

The CharacterCardV3 object can be described by this TypeScript interface:

```ts
interface CharacterCardV3 {
  spec: 'chara_card_v3'
  spec_version: '3.0'
  data: {
    // fields from CCV2
    name: string
    description: string
    tags: Array<string>
    creator: string
    character_version: string
    mes_example: string
    extensions: Record<string, any>
    system_prompt: string
    post_history_instructions: string
    first_mes: string
    alternate_greetings: Array<string>
    personality: string
    scenario: string

    // Changes from CCV2
    creator_notes: string
    character_book?: Lorebook

    // New fields in CCV3
    assets?: Array<{
      type: string
      uri: string
      name: string
      ext: string
    }>
    nickname?: string
    creator_notes_multilingual?: Record<string, string>
    source?: string[]
    group_only_greetings: Array<string>
    creation_date?: number
    modification_date?: number
  }
}
```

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
| `character_book` | `Lorebook` | no | absent |
| `tags` | `Array<string>` | yes | `[]` |
| `creator` | `string` | yes | `""` |
| `character_version` | `string` | yes | `""` |
| `extensions` | `Record<string, any>` | yes | `{}` |
| `assets` | `Array<object>` | no | see [`assets`](#assets) |
| `nickname` | `string` | no | absent |
| `creator_notes_multilingual` | `Record<string, string>` | no | absent |
| `source` | `string[]` | no | absent |
| `group_only_greetings` | `Array<string>` | yes | `[]` |
| `creation_date` | `number` | no | absent |
| `modification_date` | `number` | no | absent |

`spec` (`"chara_card_v3"`) and `spec_version` (`"3.0"`) sit next to `data`, at the root of the card. Old and new fields are nested in the `data` object so that older editors cannot silently destroy fields they do not know.

For future versions of the specification, the application **SHOULD** ignore the fields that are not present in the specification, but not reject the import of the CharacterCard object. The application **MAY** save the fields that are not present in the specification, so that they can be exported safely.

This **MUST NOT** be taken to mean that applications can add their own fields to the CharacterCard object. The application **MUST** follow the specification. For application-specific data, the application **MAY** save the data in the [`extensions`](#extensions) field.

## Prompt substitution

In prompts sent to the AI, applications **MUST** replace the following placeholders in the fields `description`, `personality`, `scenario`, `first_mes` and `mes_example`. Matching is **case-insensitive**, so for example `<BOT>` and `<bot>` both work.

- `{{char}}`, `<BOT>` or `<CHAR>`: replaced with the value of the card's `name` field, or with the value of its `nickname` field if that is a non-empty string. For `{{char}}`, using `nickname` is a **MUST** (see [`{{char}}`](#char)); for `<BOT>` and `<CHAR>`, it is a **SHOULD** (see [`nickname`](#nickname)).
- `{{user}}` or `<USER>`: replaced with the user's display name, as set in the application (or the current persona).

Applications **MUST** have a default value for the user's name.

Whether `{{user}}` and `<USER>` are replaced inside the `name` field is **UNSPECIFIED**.

Further curly braced syntaxes (macros) are defined in [Curly braced syntaxes](#curly-braced-syntaxes).

## Fields

### `spec`

The value of this field **MUST** be `"chara_card_v3"`. Applications **SHOULD NOT** consider the card as following the Character Card V3 specification if the value of this field is not equal to `"chara_card_v3"`.

### `spec_version`

The value of this field **MUST** be `"3.0"`. This field is used to determine the version of the Character Card object. For backward compatibility and for future versions of the specification, applications **SHOULD NOT** reject the Character Card object if the value of this field is not equal to `"3.0"`.

Whether `spec_version` denotes a newer version is determined by parsing the string as a float. If the float is greater than `3.0`, the application **SHOULD** consider the Character Card object as using a newer version of the specification. If the float is less than `3.0`, the application **SHOULD** consider the Character Card object as using an older version of the specification.

If the application does not support the newer version of the specification, the application **SHOULD** alert the user that the Character Card object was created with a newer version of the specification, and that the application might not support the new features added in that version. However, the application **SHOULD** support importing it.

If the Character Card object uses an older version of the specification than the application supports, the application **SHOULD** fill the missing fields with default values. The default fields are:

- Since version `"3.0"` is the first version of the specification, this does not happen with this version of the specification. No default fields are defined.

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

### `creator_notes`

The value of this field **MUST** be a string. This value **MUST** be considered as the creator notes if `creator_notes_multilingual` is undefined. If `creator_notes_multilingual` is present, the application **SHOULD** consider this field as the creator note for the `en` language if `creator_notes_multilingual` does not have a key for the `en` language; otherwise, the application **SHOULD** ignore this field.

The value of this field **MUST NOT** be used inside prompts. It **SHOULD** be very discoverable for bot users (at least one paragraph **SHOULD** be displayed). Creators can include information that will never be included in the prompts, for example:

- "Bot optimized for GPT-4"
- "In your first response, introduce yourself"
- "High OAI temperature recommended (1.4)"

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

The value of this field **MUST** be a Lorebook object or undefined. If this field is present, the application **SHOULD** consider this field as a character-specific lorebook. Applications **MUST** use the character lorebook by default, and character editors **MUST** save character lorebooks in the specified format. The character lorebook **SHOULD** stack with global lorebooks.

The Lorebook type is defined in [Lorebook](#lorebook). It corresponds to the `CharacterBook` type of the V2 specification.

Terms:

- **Lorebook**: An object containing entries that are included in the prompt when
    specified keywords are found in the conversation history. The term was coined by
    NovelAI. Called "Memory Book" in Agnai and "World Info" in SillyTavern.
- **World book**: A *kind* of lorebook that is not tied to any character card,
    and applies to all of the user's chats. This is also what Agnai's Memory Book
    and SillyTavern's World Info are.
- **Character book**: A *kind* of lorebook that is embedded
    into character cards, and only applies to that character's chats.

Character lorebooks **SHOULD** stack with the user's "world book"/"world info"/"memory book". (The character book **SHOULD** take full precedence over the world book.)

Rationale: it has become very common for character cards to be meant for use in combination with a specific World book. However, botmakers are not confident that users are properly getting their recommended world books, and the extra effort required for users to download and import external world books turns them away from using this kind of character card.

Character books should stack with world books, not replace them (this is a recommendation and not a requirement). If a user has an active world book, and a character card has a character book, then the active chat should pull from both books. The two lorebooks may use different weighting scales, so **the Character Book should be used first**, and then, if there is any remaining space allocated for the prompt's lorebook section, the World Book should be used second.

The format used is neither Agnai's nor SillyTavern's, but is compatible with the current features of both. Frontends may choose to ignore fields they don't support, but are encouraged to try to adapt them to their own system. The format differs from Agnai's and SillyTavern's because their formats might change over time; other frontends should not have to keep up with the format changes of other frontends, so there should be an immutable spec for character cards.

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

### `nickname`

The value of this field **MUST** be a string or undefined. If the value is present, `{{char}}`, `<char>` and `<bot>` **SHOULD** be replaced in the prompt with the value of this field instead of the `name` field.

### `creator_notes_multilingual`

The value of this field **MUST** be an object or undefined. If this field is present, the application **MUST** consider this field as multilingual creator notes. The keys of the object **MUST** be ISO 639-1 language codes, without a region code. The values of the object **MUST** be strings. The application **SHOULD** display the creator notes in the language that the user's client is set to. The application **MAY** provide language selection for creator notes.

### `source`

The value of this field **MUST** be an array of strings or undefined. If the value is present, the application **SHOULD** treat it as an array of IDs or HTTP/HTTPS URLs that point to the source of the character card.

This field **SHOULD NOT** be editable by the user. If an element of `source` is a URL, the application **MAY** provide a way to open it in a new tab.

Applications **SHOULD** only append elements to the `source` field, and **SHOULD NOT** remove or modify elements in the `source` field that were not added by the application. Elements appended by the application **MAY** be editable by the application.

However, if it significantly slows down the application, makes the application hard to use, or the source is harmful, the application **MAY** remove elements from the `source` field. If the application removes elements from the `source` field, the application **SHOULD** alert the user that the source was removed.

### `assets`

The value of this field **MUST** be an array of objects or undefined. If this field is undefined, the application **MUST** behave as if the value were this array:

```ts
[{
  type: 'icon',
  uri: 'ccdefault:',
  name: 'main',
  ext: 'png'
}]
```

The value **SHOULD** be treated as an array of the character's assets. Each object **MUST** have a `type` field, a `uri` field, a `name` field and an `ext` field. The `type` field **MUST** be a string, and the `uri` field **MUST** be a string. The `type` field **MUST** be the type of the asset. The `uri` field **MUST** be an HTTP or HTTPS URL of the asset, a base64 data URL, a path for embedded assets, an `__asset:{path}` URI for an asset stored in a PNG/APNG `chara-ext-asset_:{path}` chunk (see [PNG/APNG](#pngapng)), or `ccdefault:`. The path for embedded assets **SHOULD** follow this format: `embeded://path/to/asset.png`. This format is case-sensitive, and the path is separated by `/`. If the `uri` field is `ccdefault:`, the application **SHOULD** use the default asset for the type. How the default asset is determined is up to the application, except where this specification defines it. If the `uri` field is an HTTP or HTTPS URL or a base64 data URL, the application **SHOULD** use the asset from the URL. Applications **MAY** ignore elements whose `uri` is an HTTP URL that isn't HTTPS, for security reasons. Applications **MAY** check whether the asset URI is valid and the asset is accessible. Applications **MAY** ignore base64 data URLs if the application does not support the format of the asset, or if the asset is too large. Applications **MAY** add support for more URI types, such as `file://` or `ftp://`, but the URI type **SHOULD** be a valid URI type. If the URI type is not supported by the application, the application **MAY** ignore the asset. However, the application **SHOULD** support the `embeded://` and `ccdefault:` URI types, which are defined in this specification.

Where each asset is used is determined by the `type` field.
- If the `type` field is `icon`, the asset **SHOULD** be used as an icon or portrait of the character. If one of the assets is of type `icon`, the application **SHOULD** use the asset as the icon of the character card. If there are multiple assets of type `icon`, the application **SHOULD** use the main icon, let the user choose the icon, or change the icon dynamically. How the main icon is chosen is described below. If the `uri` field is `ccdefault:` and the card is embedded in a PNG/APNG file, `ccdefault:` **SHOULD** point to the PNG/APNG file itself or to a modified version of the PNG/APNG file.
- If the `type` field is `background`, the asset **SHOULD** be used as a background of the character card. If one of the assets is of type `background`, the application **SHOULD** use the asset as the background of the character card. If there are multiple assets of type `background`, the application **SHOULD** use the main background as the background of the character card, let the user choose the background, or change the background dynamically. How the main background is chosen is described below.
- If the `type` field is `user_icon`, the asset **SHOULD** be used as the user's icon. If one of the assets is of type `user_icon`, the application **SHOULD** use the asset as the user's icon. If there are multiple assets of type `user_icon`, the application **MAY** let the user choose the icon. If the `uri` field is `ccdefault:` and the card is embedded in a PNG/APNG file, `ccdefault:` **SHOULD NOT** point to the PNG/APNG file itself or to a modified version of the PNG/APNG file. If the application supports the feature known as "persona", the application **SHOULD** disable the persona feature if one or more of the assets are of type `user_icon`. Its use as an icon **MAY** be toggleable by the user, or by the application's persona settings.
- If the `type` field is `emotion`, the asset **SHOULD** be used as an emotion or expression of the character. How this asset is handled is up to the application.

This **MUST NOT** be taken to mean that the application must support these features. The application **MAY** ignore assets if it does not support the feature that the asset is used for, as determined by the `type` field.

The `name` field **MUST** be a string. This field **MAY** be used to identify the asset. This field **SHOULD NOT** be used in prompt engineering. If `type` is `emotion` and the application supports emotions, the application **SHOULD** use `name` to identify the emotion, such as `happy`, `sad` or `angry`, and use the element whose `name` is `neutral` as the default, if it exists. If `type` is `user_icon`, `name` **SHOULD** be used as the name of the user. If `type` is `icon` and `name` is `main`, the application **MUST** use the asset as the main icon of the character card, if the application supports icons. If there is more than one element whose `type` is `icon`, there **MUST** be one element whose `name` is `main`; there **MUST NOT** be fewer or more than one. If `type` is `background` and `name` is `main`, the application **MUST** use the asset as the main background of the character card, if the application supports backgrounds. If there is more than one element whose `type` is `background`, there **MUST NOT** be more than one element of type `background` whose `name` is `main`. If there is no element of type `background` whose `name` is `main`, the application **SHOULD** use the first element of type `background` as the main background.

For other types, it is up to the application how to use and write the `name` field. For example, the `name` field **MAY** be used as the name of a background, such as `forest`, `city` or `space`.

The `ext` field **MUST** be a string. This field **MUST** be the file extension of the asset, used for checking the format of the asset. This field **MUST** be in lowercase, and this field **MUST** be a valid file extension without the `.`, such as `png`. If the application does not support the file extension, the application **MAY** ignore the asset. `ext` may also be `unknown` for unknown file extensions.
Applications can decide which formats to support. However, applications **SHOULD** support at least the PNG, JPEG and WebP formats. If the `uri` field is `ccdefault:`, this field **SHOULD** be ignored.

If the application determines that the asset is not valid or not accessible, or the application does not support the feature that the asset is used for, the application **MAY** ignore the asset, but the application **SHOULD** keep the asset data so that it can be exported safely. If it is impossible or hard to save the asset data, the application **MAY** choose not to save the asset data and not to export it when exporting the CharacterCard object, but it **MUST** alert the user that the asset is not saved.

Applications **MAY** add more types of assets, but added types **SHOULD** start with `x_` to prevent conflicts with the types defined in this specification.

### `group_only_greetings`

The value of this field **MUST** be an array of strings. This field **MUST** be present. This field **MAY** be an empty array. This field **MUST** be used to define the greetings that the character card would use.

This value **SHOULD** be considered as the additional greetings that the character card would use, only for group chats.

### `creation_date`

The value of this field **MUST** be a number or undefined. This field **MAY** be used to determine the creation date of the character card. The value **MUST** be a Unix timestamp in seconds. Applications **SHOULD** add this field when the character card is created. Applications **SHOULD NOT** allow the user to edit this field. Applications **SHOULD NOT** modify this field if the value is already present. The time **MUST** be a Unix timestamp in seconds, in the UTC time zone. Applications **MAY** put `0` in this field to indicate that the creation date is unknown, for privacy or other reasons.

### `modification_date`

The value of this field **MUST** be a number or undefined. This field **MAY** be used to determine the modification date of the character card. The value **MUST** be a Unix timestamp in seconds. Applications **SHOULD** add or modify this field when the character card is exported, and **MAY** modify this field when the character card is modified. Applications **SHOULD NOT** allow the user to edit this field. The time **MUST** be a Unix timestamp in seconds, in the UTC time zone. Applications **MAY** put `0` in this field to indicate that the modification date is unknown, for privacy or other reasons.

## Lorebook

A Lorebook object is a JSON object that contains the information about a lorebook. The Lorebook object is used to define the lorebook entries and the lorebook itself.

The Lorebook object can be described by this TypeScript type:

```ts
type Lorebook = {
  name?: string
  description?: string
  scan_depth?: number
  token_budget?: number
  recursive_scanning?: boolean
  extensions: Record<string, any>
  entries: Array<{
    keys: Array<string>
    content: string
    extensions: Record<string, any>
    enabled: boolean
    insertion_order: number // if two entries inserted, lower "insertion order" = inserted higher
    case_sensitive?: boolean

    // V3 additions
    use_regex: boolean

    // On V2 it was optional, but on V3 it is required to implement
    constant?: boolean

    // Optional fields
    name?: string
    priority?: number
    id?: number | string
    comment?: string

    selective?: boolean
    secondary_keys?: Array<string>
    position?: 'before_char' | 'after_char'
  }>
}
```

If the application supports export and import of the Lorebook alone, the file **SHOULD** be JSON and follow this format, represented as a TypeScript interface:

```ts
{
  spec: 'lorebook_v3',
  data: Lorebook
}
```

For future versions of the specification, the application **SHOULD** ignore the fields that are not present in the specification, but not reject the import of the Lorebook object. The application **MAY** save the fields that are not present in the specification, so that they can be exported safely.

This **MUST NOT** be taken to mean that applications can add their own fields to the Lorebook object. The application **MUST** follow the specification. For application-specific data, the application **MAY** save the data in the [`extensions`](#extensions-1) field of the Lorebook or of an entry.

## Lorebook fields

These fields are inside the Lorebook object.

### `name`

The value of this field **MUST** be a string or undefined. This field **MAY** be used to identify the Lorebook. This field **SHOULD NOT** be used in prompt engineering.

### `description`

The value of this field **MUST** be a string or undefined. This field **MAY** be used to add comments to the Lorebook. This field **SHOULD NOT** be used in prompt engineering.

### `scan_depth`

The value of this field **MUST** be a number or undefined. If this field is present, the keys in the `keys` field of the lorebook entries **SHOULD** be considered as a match only if the most recent `scan_depth` messages contain the keys. If the context isn't chat-based, the client's environment doesn't support chat logs, or it is impossible to determine the recent messages, the application **SHOULD** ignore this field, and it is up to the application how to handle lorebook scanning.

### `token_budget`

The value of this field **MUST** be a number or undefined. If this field is present, the application **SHOULD** remove the lowest-priority lorebook entries if the total token count of the lorebook entries exceeds the value of this field. If this field is undefined, if the `priority` and `insertion_order` fields are not present in the lorebook entries, or if it is impossible to determine the total token count, how the application removes lorebook entries is up to the application.

### `recursive_scanning`

The value of this field **MUST** be a boolean or undefined. If this field is true, the application **MAY** consider lorebook entries as a match if the `content` field of other lorebook entries is a match, regardless of `scan_depth`. If this field is false, the application **MUST NOT** consider lorebook entries as a match if the `content` field of other lorebook entries is a match. If this field is undefined, the application can decide how to handle recursive scanning.

### `entries`

The value of this field **MUST** be an array of objects. This field **MUST** be present. This field **MAY** be an empty array.

### `extensions`

The value of this field **MUST** be an object. It **MUST** default to `{}`. It follows the same rules as the card's [`extensions`](#extensions) field: it **MAY** contain arbitrary JSON key-value pairs, applications **SHOULD** namespace their keys, and unknown key-value pairs **MUST NOT** be destroyed. It exists for the Lorebook itself and for each entry.

## Entry fields

These fields are inside each entry in the `entries` array.

### `keys`

The value of this field **MUST** be an array of strings.

The lorebook entry is considered as a match if the chat log contains one of the strings in `keys`, and the conditions of `scan_depth` and of the decorators are met. How the prompt is matched specifically is up to the application, unless other fields and decorators specify otherwise.

### `secondary_keys`

The value of this field **MUST** be an array of strings or undefined. If this value is present and `selective` is true, the lorebook entry **SHOULD NOT** be considered as a match if the chat log does not contain one of the strings in this value. It is ignored if `selective` is false. How the prompt is matched specifically is up to the application, unless other fields and decorators specify otherwise.

A decorator that modifies the behavior of the `keys` field also modifies the `secondary_keys` field. If `use_regex` is true, this field **SHOULD** be ignored.

### `selective`

The value of this field **MUST** be a boolean or undefined. If true, a key from both `keys` and `secondary_keys` is required to trigger the entry; it is used together with the `secondary_keys` field.

### `content`

The value of this field **MUST** be a string. If the entry is considered as a match, the application **MUST** add this field to the prompt.

This does not mean that if the lorebook entry matches multiple times, the content field is added multiple times. The application **MUST** add the content field only once.

If the content field is empty, the application **MUST NOT** add anything to the prompt, regardless of whether the lorebook entry matches.

The content field can contain decorators. If the content field contains decorators, the application **SHOULD** follow the rules defined by the decorators, and trim the decorators from the content field before adding it to the prompt. The newlines before and after the decorators **SHOULD** be trimmed as well.

### `use_regex`

The value of this field **MUST** be a boolean. If this value is true, the lorebook entry is considered as a match if the chat log matches one of the regex patterns in `keys`, instead of checking whether the chat log contains one of the strings in `keys`. If `keys` contains an invalid regex pattern, the application **MUST** consider the lorebook entry as not a match.

For performance reasons, applications **MAY** use only one regex pattern from the `keys` field: the one at the first index of the array.

### `enabled`

The value of this field **MUST** be a boolean. If this value is false, the lorebook entry **MUST NOT** be considered as a match **IN ANY CASE**.

### `insertion_order`

The value of this field **MUST** be a number. It determines the order of the lorebook entries in the prompt: the lower the number, the earlier the entry is added to the prompt. If entries have the same value, their order **SHOULD** be determined by the application.

If this field is present and the `priority` field is not present, the application **MAY** remove the lorebook entries with the lowest `insertion_order` first if the lorebook entries reach the `token_budget` limit.

If a decorator that modifies the position of the content field is present, the application **MAY** ignore or modify the behavior of this field.

### `case_sensitive`

The value of this field **MUST** be a boolean or undefined. If this value is true, the keys of the lorebook entry **SHOULD** be case-sensitive. If this field is false, the keys of the lorebook entry **SHOULD** be case-insensitive. If this field is undefined, the application **MAY** treat the keys of the lorebook entry as either case-sensitive or case-insensitive.

### `constant`

The value of this field **MUST** be a boolean or undefined. If this value is true, the lorebook entry **MUST** be considered as a match if the conditions of its decorators are met, regardless of the `keys` and `secondary_keys` fields.

### `extensions`

The value of this field **MUST** be an object. It **MUST** default to `{}`. It follows the same rules as the card's [`extensions`](#extensions) field. Applications such as SillyTavern store their own entry settings here; unknown key-value pairs **MUST NOT** be destroyed.

### `position`

The value of this field **MUST** be `'before_char'`, `'after_char'` or undefined. It determines whether the entry is placed before or after the character definitions. If a decorator that modifies the position of the `content` field is present, the application **MAY** ignore or modify the behavior of this field.

## Optional entry fields

These fields are inside each entry in the `entries` array. These fields are optional. Applications **MAY** choose not to implement them. However, even if the application does not implement these fields, the application **SHOULD** save these fields so that they can be exported safely.

### `name`

> AgnAI, Risu compatibility

The value of this field **MUST** be a string or undefined. This field **MAY** be used to identify the lorebook entry. This field **SHOULD NOT** be used in prompt engineering.

### `id`

> ST, Risu compatibility

The value of this field **MUST** be a string, a number or undefined. This field **MAY** be used to identify the lorebook entry. This field **SHOULD NOT** be used in prompt engineering.

### `comment`

> ST, Risu compatibility

The value of this field **MUST** be a string or undefined. This field **MAY** be used to add comments to the lorebook entry. This field **SHOULD NOT** be used in prompt engineering.

### `priority`

> AgnAI compatibility

The value of this field **MUST** be a number or undefined. If this field is present, the application **MAY** remove the lorebook entries with the lowest priority first if the lorebook entries reach the `token_budget` limit. If this field is undefined, applications **MAY** follow the `insertion_order` field instead.

## Decorators

Decorators are a way to add more complex features to lorebook entries without adding more fields. Decorators are added to the content field, and the application **SHOULD** follow the rules defined by the decorators.

A decorator is a line that starts with `@@` and ends with a newline. It can contain values that are separated by commas. Decorators are written on lines at the start of the `content` field, before the rest of the content, as in the examples below.

If the decorator name is not recognized by the application, or the value is not valid, the application **SHOULD** ignore the decorator. Applications **MAY** add more decorators for their own use. However, added decorators **SHOULD** start with `@@`, and should only use Latin characters and underscores for the name, in snake_case.

If there are multiple decorators with the same name, the application **SHOULD** only consider the first decorator with that name, unless it is a custom decorator made by the application, or this specification defines it to be used multiple times.

Decorators are used like this:

```
@@decorator_with_string_value value
@@another_decorator_with_string_value value
@@decorator_with_number_value 4
@@decorator_with_boolean_value true
@@decorator_with_multiple_values value1,value2,value3
@@decorator_without_value

Some lorebook content
```

Decorators can have fallback decorators. If the decorator is not recognized by the application, or the decorator is ignored, the application **SHOULD** check whether a fallback decorator is present. If the fallback decorator is present, the application **SHOULD** consider the fallback decorator instead of the original decorator; if not, the application **SHOULD** ignore the fallback decorator.

Fallback decorators use three `@` instead of two, and are placed right after the original decorator. For example, if you want `@@activate_only_after 4` to be the fallback of `@@risu_only_decorator 4`, and `@@instruct_depth 5` to be the fallback of `@@depth 5`, you would write it like this:

```
@@risu_only_decorator 4
@@@activate_only_after 4
@@depth 5
@@@instruct_depth 5
```

This way, if the application recognizes `@@risu_only_decorator`, it considers `@@risu_only_decorator`, and if it doesn't, it considers `@@activate_only_after`.

Applications **SHOULD** support multiple fallback decorators, as below. The fallbacks are checked from top to bottom. In the example below, if the application doesn't recognize `@@risu_only_decorator`, it checks whether it recognizes `@@agn_only_decorator`, and if it doesn't, it checks whether it recognizes `@@activate_only_every`. Applications **MAY** limit chains of fallback decorators to a certain length, but the limit **SHOULD** be at least 5.

```
@@risu_only_decorator 4
@@@agn_only_decorator 4
@@@activate_only_every 4
```

When writing a V2 backfill, the application **SHOULD** remove all decorators.

### `@@activate_only_after`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match until the number of assistant (or character) messages in the chat log is equal to or greater than the value of this decorator. If the context isn't chat-based, the application **SHOULD** ignore this decorator.

If it is impossible to determine how chat messages are counted, then instead of following the rule above, the application **SHOULD NOT** consider the lorebook entry as a match until the user's input has been received [decorator's value] times. If that is also impossible, the application **SHOULD** ignore this decorator.

### `@@activate_only_every`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match if the number of assistant (or character) messages in the chat log divided by the value of this decorator has a remainder. If the context isn't chat-based, the application **SHOULD** ignore this decorator.

If it is impossible to determine how chat messages are counted, then instead of following the rule above, the application **SHOULD NOT** consider the lorebook entry as a match until the user's input has been received [decorator's value] times since the counter was last reset. The counter is reset after the lorebook entry is considered as a match under this decorator's conditions. If that is also impossible, the application **SHOULD** ignore this decorator.

### `@@keep_activate_after_match`

This decorator does not have a value. If this decorator is present, the lorebook entry **SHOULD** be considered as a match **IN ANY CASE** if the lorebook entry has been considered as a match at least once before. If checking previous matches is impossible, the application **SHOULD** ignore this decorator.

### `@@dont_activate_after_match`

This decorator does not have a value. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match **IN ANY CASE** if the lorebook entry has been considered as a match at least once before. If checking previous matches is impossible, the application **SHOULD** ignore this decorator.

### `@@depth`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, the `content` field **SHOULD** be inserted into the chat log in the prompt at the [decorator's value]th message, counting from the most recent message to the oldest message. If the context isn't chat-based, the application **SHOULD** ignore this decorator. If the value of this decorator is greater than the total message count, the application **SHOULD** add the content field before the oldest message. If the value of this decorator is less than 1, the application **SHOULD** add the content field after the most recent message. If the decorator `@@after` is present, the application **SHOULD** ignore this decorator.

If the decorator's value is 0, the `@@role` decorator's value is `assistant`, and the client's environment supports prefill, the application **SHOULD** insert the content as a prefill message. If there is more than one prefill message, and the client's environment only supports one prefill message, the application **SHOULD** concatenate all prefill messages. This behavior **MAY** be enabled or disabled by the user.

Additionally, if the decorator's value is 0, and [its role is not `assistant` or the client's environment does not support prefill], the application **MAY** allow users to choose where the content is placed in the prompt.

If the application cannot insert the content field into the chat log, the application **SHOULD** follow this rule instead:
- If the value of this decorator is greater than the total message count, the application **SHOULD** put the content field into the prompt, in a low-priority position.
- Otherwise, the application **SHOULD** put the content field into the prompt, in a high-priority position.

How the high-priority and low-priority positions are located is determined by the application.

If the `@@position` decorator is present, the application **SHOULD** ignore this decorator.

### `@@instruct_depth`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, the `content` field **SHOULD** be inserted into the prompt text at the [decorator's value]th token, counting from the most recent text to the oldest text. If the context is chat-based, the application **SHOULD** ignore this decorator. If the value of this decorator is greater than the total token count, the application **SHOULD** add the content field before the oldest text. If the value of this decorator is less than 1, the application **SHOULD** add the content field after the most recent text.

If the decorator's value is 0 and the client's environment supports prefill, the application **SHOULD** insert the content as a prefill message. This behavior **MAY** be enabled or disabled by the user or the application.

Additionally, if the decorator's value is 0 and the client's environment does not support prefill, the application **MAY** allow users to choose where the content is placed in the prompt.

If the application cannot insert the content field into the text, the application **SHOULD** follow this rule instead:
- If the value of this decorator is greater than the total token count, the application **SHOULD** put the content field into the prompt, in a low-priority position.
- Otherwise, the application **SHOULD** put the content field into the prompt, in a high-priority position.

How the high-priority and low-priority positions are located is determined by the application.

If the `@@position` decorator is present, the application **SHOULD** ignore this decorator.

### `@@reverse_depth`

Same as `@@depth`, but the counting is reversed. It **MUST** behave like `@@depth <total message count> - [decorator's value]`. If the context isn't chat-based, the application **SHOULD** ignore this decorator.

If the `@@position` or `@@depth` decorator is present, the application **SHOULD** ignore this decorator.

### `@@reverse_instruct_depth`

Same as `@@instruct_depth`, but the counting is reversed. It **MUST** behave like `@@instruct_depth <total token count> - [decorator's value]`. If the context is chat-based, the application **SHOULD** ignore this decorator.

If the `@@position` or `@@instruct_depth` decorator is present, the application **SHOULD** ignore this decorator.

### `@@role`

This decorator's value **MUST** be `assistant`, `system` or `user`. If this decorator is present, the application **SHOULD** send the `content` field with the role given by the decorator's value. If the context isn't chat-based, or the client's environment doesn't support roles, the application **SHOULD** ignore this decorator.

### `@@scan_depth`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, then regardless of the `scan_depth` field of the lorebook, the keys in the `keys` field of the lorebook entry **SHOULD** only match if the most recent [decorator's value] messages contain the keys. If the context isn't chat-based, or it is impossible to determine the recent messages, the application **SHOULD** ignore this decorator.

### `@@instruct_scan_depth`

The value of this decorator **MUST** be a number, and it does not have multiple values. If this decorator is present, then regardless of the `scan_depth` field of the lorebook, the keys in the `keys` field of the lorebook entry **SHOULD** only match if the most recent [decorator's value] tokens contain the keys. If the context is chat-based, or it is impossible to determine the recent tokens, the application **SHOULD** ignore this decorator.

### `@@is_greeting`

This decorator's value **MUST** be a number, and it does not have multiple values. If this decorator is present, the lorebook entry **MUST NOT** be considered as a match if the index of the active greeting is not equal to the value of this decorator. The index **MUST** start from 0. For example, if the chat uses the default greeting (`first_mes`), the value of this decorator **MUST** be 0; if it uses the first element of `alternate_greetings`, the value of this decorator **MUST** be 1; if it uses the second element of `alternate_greetings`, the value of this decorator **MUST** be 2; and so on.

If the application does not support greetings, or checking the active greeting is not possible, the application **SHOULD** ignore this decorator.

### `@@position`

This decorator's value **MUST** be a string. If this decorator is present, the value of the lorebook entry's `content` field **SHOULD** be added to the corresponding position in the prompt.

Applications can choose which positions to support. All positions are optional. However, if the application doesn't support the value of this decorator, the application **SHOULD** ignore this decorator.

The corresponding position is determined as follows:
- If the value of this decorator is `"after_desc"`, the value of the lorebook entry's `content` field **SHOULD** be added after the `description` field of the CharacterCardV3 object.
- If the value of this decorator is `"before_desc"`, the value of the lorebook entry's `content` field **SHOULD** be added before the `description` field of the CharacterCardV3 object.
- If the value of this decorator is `personality`, the value of the lorebook entry's `content` field **SHOULD** be added to the personality section of the prompt. If the personality section does not exist, the application **SHOULD** ignore this decorator.
- If the value of this decorator is `scenario`, the value of the lorebook entry's `content` field **SHOULD** be added to the scenario section of the prompt. If the scenario section does not exist, the application **SHOULD** ignore this decorator.

Applications **MAY** add more positions. If the value is not recognized by the application, the application **SHOULD** ignore this decorator. How the corresponding position is determined **MAY** be editable by the user or the application.

### `@@ignore_on_max_context`

This decorator does not have a value. If this decorator is present and the context reaches its maximum number of tokens, the lorebook entry **SHOULD NOT** be considered a match; alternatively, it can be the first entry trimmed when the maximum context is reached. This applies regardless of the `priority` field and the `token_budget` field. It does not mean that the `priority` and `token_budget` fields stop applying to the entry.

If the application cannot check whether the maximum context is reached, the application **SHOULD** ignore this decorator.

### `@@additional_keys`

This decorator's value **MUST** be one or more strings separated by commas. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match if the chat log does not contain one of the strings in the decorator's value. How the prompt is matched specifically is up to the application, unless other fields and decorators specify otherwise.

If `use_regex` is true, then instead of the behavior above, the lorebook entry **SHOULD** be considered as a match if the chat log matches one of the values, which **SHOULD** be considered as regex patterns. If the decorator's value contains an invalid regex pattern, the application **MUST** consider the lorebook entry as not a match. However, applications **MAY** choose to ignore this decorator for performance reasons if `use_regex` is true.

A decorator that modifies the behavior of the `keys` field also modifies this decorator, regardless of the `use_regex` field.

This decorator can be used multiple times.

### `@@exclude_keys`

This decorator's value **MUST** be one or more strings separated by commas. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match if the chat log contains one of the strings in the decorator's value. How the prompt is matched specifically is up to the application, unless other fields and decorators specify otherwise.

A decorator that modifies the behavior of the `keys` field also modifies this decorator. If `use_regex` is true, this decorator **SHOULD** be ignored.

### `@@is_user_icon`

This decorator's value **MUST** be a string, and it does not have multiple values. If this decorator is present, the lorebook entry **SHOULD NOT** be considered as a match if the `name` of the active user icon, as specified in the `assets` field of the CharacterCardV3 object, is not equal to the value of this decorator. If the application does not support user icons, the application **SHOULD** ignore this decorator.

### `@@dont_activate`

This decorator does not have a value. If this decorator is present and the `@@activate` decorator is not present, the lorebook entry **SHOULD NOT** be considered as a match **IN ANY CASE**. If the `@@activate` decorator is present, this decorator **SHOULD** be ignored.

### `@@activate`

This decorator does not have a value. If this decorator is present, the lorebook entry **SHOULD** be considered as a match **IN ANY CASE**.

### `@@disable_ui_prompt`

This decorator's value **MUST** be a string. If this decorator is present, the application **MAY** disable the UI prompt whose type is equal to the value of this decorator.

The types of UI prompts are:
- `post_history_instructions`
- `system_prompt`

This **MUST NOT** be taken to mean that the application should support these UI prompt types. If the application does not support the UI prompts, the application **SHOULD** ignore this decorator.

Applications **MAY** add more types of UI prompts. If the value is not recognized by the application, the application **SHOULD** ignore this decorator.

## Curly braced syntaxes

Curly braced syntaxes (CBS for short), also known as macros, are used to replace placeholders in the prompt with specific values.

Applications are allowed to use these CBS anywhere they want, but applications **MUST** replace the CBS with the values that are defined in this specification. Applications **MAY** add more CBS. However, added CBS **MUST** start with `{{` and end with `}}`, to prevent conflicts with plain text and HTML. CBS **SHOULD** be detected case-insensitively.

### `{{char}}`

This CBS **MUST** be replaced with the value of the `nickname` field of the CharacterCard object. However, if the `nickname` field is undefined or an empty string, this CBS **MUST** be replaced with the value of the `name` field of the CharacterCard object.

### `{{user}}`

This CBS **MUST** be replaced with the display name that the client has set for the user, or with the current persona.

### `{{random:A,B,C...}}`

This CBS **MUST** be replaced with a random value from the comma-separated values. For example, `{{random:Hello,Hi,Hey}}` **MUST** be replaced with either `Hello`, `Hi` or `Hey`. A `,` can be escaped with `\,`.

### `{{pick:A,B,C...}}`

This CBS **MUST** be replaced with a random value from the comma-separated values. For example, `{{pick:Hello,Hi,Hey}}` **MUST** be replaced with either `Hello`, `Hi` or `Hey`. A `,` can be escaped with `\,`. The client **SHOULD** make an effort to replace this CBS with the same value for the same prompt.

### `{{roll:N}}`

This CBS **MUST** be replaced with a random integer from 1 to N, inclusive. For example, `{{roll:6}}` **MUST** be replaced with a random integer from 1 to 6. N can also start with `d`, which is case-insensitive. For example, `{{roll:d6}}` **MUST** be replaced with a random integer from 1 to 6.

### `{{// A}}`

This CBS **MUST** be replaced with an empty string, and **SHOULD NOT** be displayed to the user, regardless of the value of A. This value **SHOULD NOT** be used for matching lorebook entries.

### `{{hidden_key:A}}`

Same as `{{// A}}`, but the value **SHOULD** be used for matching lorebook entries if it is scanned recursively.

### `{{comment:A}}`

This CBS **MUST** be replaced with an empty string when it is sent as part of a prompt, and **SHOULD** be displayed to the user as an inline comment with the content A if it is in a message. This value **SHOULD NOT** be used for matching lorebook entries.

### `{{reverse:A}}`

This CBS **MUST** be replaced with the reversed version of the value of A. For example, `{{reverse:Hello}}` **MUST** be replaced with `olleH`.

## Appendix: Implementation notes (informative)

This appendix is informative. It records how widely used applications behaved when checked in December 2026, against the source revisions listed below. It adds no requirements. Where it differs from the normative text above, the normative text applies.

Sources checked:

- SillyTavern, `release` branch at `82b64a4` (2026-11-19): `src/character-card-parser.js`, `src/endpoints/characters.js`, `src/charx.js`, `public/scripts/world-info.js`, `public/scripts/PromptManager.js`. For `create_date`, also the older tags `1.10.0` (`server.js`) and `1.12.0` (`src/endpoints/characters.js`).
- RisuAI, `main` branch at `b50f29a` (2026-12-11): `src/ts/characterCards.ts`, `src/ts/characters.ts`, `src/ts/process/lorebook.svelte.ts`, `src/ts/cbs.ts`.
- `@risuai/ccardlib` 0.4.2 from npm (RisuAI's decorator parser, `CCardLib.decorator.parse` in `dist/index.js`).

### SillyTavern

- **No separate V3 format.** SillyTavern's PNG export writes a V2 object to the `chara` chunk, and an identical copy to the `ccv3` chunk with only `spec` and `spec_version` changed to `"chara_card_v3"` and `"3.0"` (`write()` in `src/character-card-parser.js`). Its JSON export is a V2 card (`"chara_card_v2"`; `/export` in `src/endpoints/characters.js`). When it reads a PNG file that has both chunks, it uses `ccv3`.
- **Imported fields are carried through.** The exported card is built from the stored card JSON (`charaFormatData()` keeps "all the foreign keys that ST doesn't care about"), and a lorebook that was imported from a card is written back verbatim. A re-exported card can therefore still contain `group_only_greetings`, `nickname`, a Lorebook `extensions` field and so on. The following points hold for characters created in SillyTavern:
  - **Root-level legacy fields.** Besides `spec`, `spec_version` and `data`, the root object carries copies of the V1 fields (`name`, `description`, `personality`, `scenario`, `first_mes`, `mes_example`) and the application fields `creatorcomment`, `avatar`, `talkativeness`, `fav`, `tags` and `create_date`. `create_date` is a string, not the numeric `creation_date`. It is ISO 8601 in current versions, but cards saved by older versions (tags `1.10.0` and `1.12.0`, `humanizedISO8601DateTime()`) use a non-ISO "humanized" format such as `2024-5-3 @14h 05m 09s 123ms`.
  - **No `group_only_greetings`.** SillyTavern does not use this field, so the `data` object has none.
  - **Lorebook fields.** The `character_book` is built as `{ entries, name }`, so it has no `extensions`, `description`, `scan_depth`, `token_budget` or `recursive_scanning`.
  - **Other optional fields omitted.** `nickname`, `creator_notes_multilingual`, `source`, `assets`, `creation_date` and `modification_date` are not written. Entries do not write `case_sensitive`, `name` or `priority` at the top level; case sensitivity is stored in the entry's `extensions.case_sensitive`.
  - **Entry fields written** (`convertWorldInfoToCharacterBook()` in `src/endpoints/characters.js`): `id` (SillyTavern's numeric `uid`), `keys`, `secondary_keys` (array of strings), `comment`, `content`, `constant`, `selective`, `insertion_order`, `enabled`, `position`, `use_regex` and `extensions`.
  - **`position`** is `"before_char"` for SillyTavern position 0 and `"after_char"` for every other position. SillyTavern's own numeric position is kept in `extensions.position`.
  - **`use_regex` is always `true`** (source comment: "ST keys are always regex"), even though SillyTavern keys are plain strings unless they are written in `/pattern/flags` form. An importer that applies the [`use_regex`](#use_regex) rule literally treats plain keys such as `Alice` as regex patterns that are invalid or never match. RisuAI handles this by resetting `use_regex` to `false` on import (see below).
  - **Un-namespaced `extensions` keys.** The card's `extensions` holds `talkativeness`, `fav`, `world` and `depth_prompt` without a namespace. Each entry's `extensions` holds application-specific keys such as `position`, `depth`, `probability`, `selectiveLogic`, `group`, `sticky`, `cooldown`, `delay` and `triggers`. These keys are application data and fall under the [`extensions`](#extensions) preservation rule.
- **Embedded lorebook.** SillyTavern does not use an embedded `character_book` until the user imports it into a World Info book; it shows a one-time prompt that asks whether to import it (`checkEmbeddedWorld()` in `public/scripts/world-info.js`).
- **CHARX asset URIs.** `src/charx.js` accepts `embeded://`, `embedded://` and `__asset:` as embedded-asset URI prefixes.
- **Decorators** (`parseDecorators()` in `public/scripts/world-info.js`). Decorators are recognized only when `content` starts with `@@`, and parsing stops at the first line that does not start with `@@`. `@@activate` is checked before `@@dont_activate`, so `@@activate` wins when both are present.
- **Post-history instructions.** The setting that the inherited V2 text calls SillyTavern's "Jailbreak" is named "Post-History Instructions" in current SillyTavern (`public/scripts/PromptManager.js`).

### RisuAI

- **`creation_date` in milliseconds.** `characterFormatUpdate()` in `src/ts/characters.ts` sets a missing `creation_date` to `Date.now()`, which is in milliseconds, and `createBaseV3()` in `src/ts/characterCards.ts` exports it unchanged. `modification_date` is exported in seconds.
- **Asset type `x-risu-asset`.** `createBaseV3()` writes this custom asset type, which uses a hyphen rather than the `x_` prefix.
- **Extra entry keys.** Exported lorebook entries carry the non-spec keys `mode` and `folder`.
- **PNG export.** The V3 PNG export writes a `ccv3` chunk and `chara-ext-asset_:{index}` chunks, with `__asset:{index}` URIs in `assets`. It writes no `chara` backfill (the separate V2 export writes `chara`). On import, both `chara-ext-asset_:` and `chara-ext-asset_` chunk names are accepted, and `ccv3` is used in preference to `chara`.
- **CHARX layout.** Assets are written to `assets/{type}/image/` and `assets/{type}/model/` instead of `images/` and `3d/`. Asset types other than `icon`, `background`, `emotion` and `user_icon` are written under `assets/other/`. The zip also contains `module.risum` (a binary RisuAI module, at the root) and `x_meta/<name>.json` metadata files.
- **CharX-JPEG.** RisuAI can export a JPEG image with the CHARX zip appended to it, and it imports `.jpg`/`.jpeg` files of this kind.
- **Standalone lorebooks.** A standalone lorebook is exported as `{ type: 'risu', … }` (`src/ts/process/lorebook.svelte.ts`), not as `{ spec: 'lorebook_v3', data }`. `@risuai/ccardlib` recognizes lorebooks whose `spec` is `chara_book_v2` or `chara_book_v3`. SillyTavern does not write `lorebook_v3` either.
- **Defaults for missing V3 fields.** When importing a card that lacks them, such as a V2 card, RisuAI uses `group_only_greetings: []` and `use_regex: false`.
- **`use_regex`.** On import, `use_regex` is reset to `false` when the first key does not start with `/`. When `use_regex` is true, the matcher treats any key that is not in `/pattern/flags` form as not matching. Regex matching is also applied to `secondary_keys` and to the values of `@@additional_keys` and `@@exclude_keys`, instead of ignoring them. Entries with `constant` set to true are activated without key matching, regardless of `use_regex`.
- **Decorator parsing** (`@risuai/ccardlib`). The content is trimmed, and decorators are recognized only in a contiguous block of lines at the start of `content`: parsing stops at the first line that does not start with `@@`. The decorator name ends at the first space. The value is split on commas, each value is trimmed, and empty values are dropped. A `@@@` fallback line is evaluated only when the decorator before it failed.
- **Forced activation.** `@@activate`, `@@dont_activate`, and `@@keep_activate_after_match` / `@@dont_activate_after_match` (once the entry has matched before) each set a single forced state. When several of them are present, the one parsed last wins. The first match is recorded in the chat variables `__internal_ka_<id>` and `__internal_da_<id>`, and the forced state applies on every later scan.
- **Other decorators.** `@@activate_only_after` deactivates the entry while the chat length is less than the value. `@@ignore_on_max_context` sets the entry's priority to -1000, so that it is trimmed first. `@@is_greeting` compares the value with the active greeting, where 0 means `first_mes`. There is no `@@after` decorator (there is an `@@end` decorator).
- **Curly braced syntaxes** (`src/ts/cbs.ts`). `{{char}}` (alias `{{bot}}`) returns the nickname if it is set, and otherwise the name. `{{roll}}` returns an integer from 1 to N, inclusive, and accepts only a lowercase `d`, so `{{roll:D6}}` is not read as dice notation. `{{pick}}` accepts both `{{pick:…}}` and `{{pick::…}}`. `\,` escapes a comma.
- **`{{hidden_key:…}}`.** Before matching lorebook keys against chat messages, RisuAI strips only `{{// …}}` and `{{comment:…}}`, so the values of `{{hidden_key:…}}` are matched in ordinary chat-message scans as well, not only in recursive scans.

### Importing cards from several applications

The following import behavior copes with the differences listed above:

- Resolve assets through their `uri` field rather than by assuming directory names, because CHARX layouts differ between writers.
- Ignore zip members that you do not know, such as `module.risum` and `x_meta/`.
- Ignore root-level fields other than `spec`, `spec_version` and `data`.
- Treat a missing `group_only_greetings` as `[]` and a missing Lorebook `extensions` as `{}`.
- Sanity-check timestamps: a `creation_date` or `modification_date` value greater than 10^11 is probably in milliseconds.

### Historical references

The names listed under [`description`](#description) and [`personality`](#personality), and the mentions of ZoltanAI, Agnai, SillyTavern, characterhub.org and the Pygmalion booru in the text inherited from V1 and V2, describe those projects as of May 2023. They are kept for historical reference.
