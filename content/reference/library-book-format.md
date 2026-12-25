+++
title = "Library Book Format"
description = "JSON schema for books in data-library — split-chapter layout, paragraph refIds, and i18n slots."
weight = 20
+++

The library uses a split-chapter JSON format for paragraph-level content
and deep linking.

## Directory structure

```
data-library/
├── catalog.json
└── the-book-which-tells-the-truth/
    ├── _meta.json           # book metadata
    ├── chapter-1.json       # chapter content
    ├── chapter-2.json
    ├── chapter-3.json
    ├── chapter-4.json
    ├── chapter-5.json
    ├── chapter-6.json
    └── chapter-7.json
```

## Book metadata (`_meta.json`)

```json
{
  "slug": "the-book-which-tells-the-truth",
  "code": "TBWTT",
  "refId": "TBWTT",
  "titles": {
    "fr": "Le Livre Qui Dit la Vérité",
    "en": "The Book Which Tells the Truth",
    "de": "Das Buch, das die Wahrheit verkündet"
  },
  "publicationYear": 1973,
  "primaryLang": "fr",
  "schema": ["book", "chapters", "paragraphs"],
  "revision": 1,
  "updated": "2026-01-24T08:57:31Z",
  "chapterCount": 7,
  "paragraphCount": 1029,
  "portraits": [
    { "id": "rael", "role": "recipient / narrator" },
    { "id": "yahweh", "role": "principal speaker" }
  ],
  "chapterFiles": [
    { "n": 1, "file": "chapter-1.json", "title": "La Rencontre", "paragraphs": 62 },
    { "n": 2, "file": "chapter-2.json", "title": "La Vérité", "paragraphs": 113 }
  ]
}
```

### Unpublished chapters

A chapter kept in the data but not published moves from `chapterFiles` to
`unpublishedChapterFiles` (same entry shape), with an `unpublished` note
giving the ruling and the reason. Everything that publishes reads
`chapterFiles` only: the reader, the API passage index and shards, the
connections and canon-citation builders, and the audio, ambient and
speech-text scripts. A reference to an unpublished chapter stays plain
text: the linker and the Genesis canon chips do not link it.
`chapterCount` and `paragraphCount` count the published chapters.

```json
{
  "chapterFiles": [
    { "n": 2, "file": "chapter-2.json", "title": "Nouvelles Révélations", "paragraphs": 168 },
    { "n": 3, "file": "chapter-3.json", "title": "Une Religion Athée", "paragraphs": 87 }
  ],
  "unpublishedChapterFiles": [
    { "n": 1, "file": "chapter-1.json", "title": "Questions Revenant le Plus Souvent", "paragraphs": 200 },
    { "n": 4, "file": "chapter-4.json", "title": "Commentaires et Témoignages de Raëliens", "paragraphs": 312 }
  ],
  "unpublished": { "chapters": [1, 4], "ruling": "founder, 2026-12-15", "reason": "…" }
}
```

LWTE (*Let's Welcome the Extraterrestrials*) is the first book to use it.

### Portrait metadata

Books may declare a top-level `portraits` array when named people or
figures should be surfaced in the website sidebar. Each item references
an id from `www.wheelofheaven.world/data/personality_portraits.json` and
adds the book-specific role label.

```json
{
  "portraits": [
    { "id": "rael", "role": "recipient / narrator" },
    { "id": "yahweh", "role": "principal speaker" },
    { "id": "elohim", "role": "civilization described" }
  ]
}
```

Known paragraph-level `speaker` values are also matched against the same
registry, so Raelian books can show a compact speaker avatar beside
verses spoken by figures such as Yahweh or Rael.

## Version provenance metadata

Books may include a structured `version` object in `_meta.json`. This
describes the edition or translation being displayed, separately from the
work title. The public API exposes this object, and the website renders a
sidebar provenance panel when it is present.

```json
{
  "versionTitles": {
    "en": "Wheel of Heaven Translation"
  },
  "shortVersionTitles": {
    "en": "WoH, 2026"
  },
  "version": {
    "schemaVersion": 1,
    "title": "Wheel of Heaven Translation",
    "shortTitle": "WoH, 2026",
    "type": "curated-translation",
    "language": "en",
    "sourceLanguage": "grc",
    "refSystem": "chapter-verse",
    "scope": "1 Enoch 1-36 and 72-82",
    "license": {
      "status": "project-cc0",
      "spdx": "CC0-1.0",
      "url": "https://creativecommons.org/publicdomain/zero/1.0/"
    },
    "provenance": {
      "sourceRecordId": "book-of-enoch",
      "baseText": "Greek Codex Panopolitanus (chapters 1–32) and Ge'ez manuscript Gunda Gunde 151 (chapters 33–36 and 72–82)",
      "method": "Transcribed from photographs in two independent readings, translated, reviewed and signed off.",
      "citation": "See sourceCitation for bibliography.",
      "witnesses": [
        {
          "role": "primary",
          "language": "grc",
          "label": "Codex Panopolitanus, chapters 1–32"
        },
        {
          "role": "primary",
          "language": "gez",
          "label": "Gunda Gunde 151, chapters 33–36 and 72–82"
        }
      ]
    },
    "responsibility": {
      "translator": "Wheel of Heaven",
      "reviewer": "zarazinsfuss"
    }
  },
  "sourceCitation": "Copy texts: Codex Panopolitanus (Cairo, Egyptian Museum, CG 10759)..."
}
```

| Field | Type | Description |
|-------|------|-------------|
| `version.schemaVersion` | number | Version-provenance schema revision. Current value is `1`. |
| `version.title` | string | Human-readable edition or translation title. |
| `version.shortTitle` | string | Compact label for chips and dense UI. |
| `version.type` | string | Edition class, such as `translation` or `curated-translation`. |
| `version.language` | string | BCP-47 language code for the rendered version. |
| `version.sourceLanguage` | string | BCP-47 language code for the source language or primary source witness. |
| `version.refSystem` | string | Reference system used by the record, such as `chapter-verse`. |
| `version.scope` | string | Coverage statement for partial or staged editions. |
| `version.license` | object | License metadata. Prefer SPDX identifiers when available. |
| `version.provenance.sourceRecordId` | string | Library slug for the source or base record when one exists. |
| `version.provenance.sourceUrl` | string | External source URL when there is no internal source record, or when the record needs an upstream issue/source link. |
| `version.provenance.baseText` | string | Source text, critical edition, or witness stack used as the base. |
| `version.provenance.method` | string | Concise statement of how the version was produced. |
| `version.provenance.citation` | string | Short citation note. Long bibliography belongs in top-level `sourceCitation`. |
| `version.provenance.witnesses` | array | Ordered witness list for layered reconstructions. |
| `version.responsibility` | object | Translator, editor, reviewer, or other responsibility labels. |

## Licensing metadata

The library's default dedication is **CC0-1.0** — every Wheel of Heaven
text is public-domain unless a book declares otherwise. Books may add an
optional top-level `licensing` object to `_meta.json` to state their
rights explicitly and, when the underlying source text is not CC0, to
disclose the source licence and the reason the WoH text inherits it.

The website renders a **Licensing** section in the book sidebar for
*every* book. When no `licensing` object is present the output licence
resolves to `version.license` → flat `versionLicense` → CC0-1.0, so the
panel never goes silent. The `source` row and the "About this licence"
note appear only when declared.

```json
{
  "licensing": {
    "output": {
      "spdx": "CC-BY-NC-SA-4.0",
      "label": "CC BY-NC-SA 4.0",
      "url": "https://creativecommons.org/licenses/by-nc-sa/4.0/"
    },
    "source": {
      "spdx": "CC-BY-NC-SA-4.0",
      "label": "CC BY-NC-SA 4.0",
      "url": "https://creativecommons.org/licenses/by-nc-sa/4.0/",
      "attribution": "electronic Babylonian Library (eBL), LMU München"
    },
    "model": "share-alike-inherited",
    "note": "The Akkadian source transliteration is published by the electronic Babylonian Library under CC BY-NC-SA 4.0. Wheel of Heaven's use is non-commercial; under the source's ShareAlike term this translation inherits the same licence — a documented exception to the library's CC0 dedication. Attribution and non-commercial / share-alike terms pass to downstream reusers."
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `licensing.output` | object | Licence of the WoH text itself (`spdx`, optional `label`, optional `url`). Defaults to CC0-1.0 when the whole block is absent. |
| `licensing.source` | object | Licence of the underlying source text, when it differs from CC0. Adds `attribution` (who to credit). Renders a "Source text" row. |
| `licensing.model` | string | Machine-readable tag for the licensing situation, e.g. `cc0-default`, `public-domain-source`, `share-alike-inherited`. |
| `licensing.note` | string | Human-readable explanation, shown in an "About this licence" disclosure. Use for any non-CC0 exception so the reasoning is transparent to readers. |

**When to add it.** Most books need nothing — CC0 is the default and
renders automatically. Add a `licensing` block only when a book's source
text carries terms the WoH text must inherit (the first such case is the
Atrahasis translation, whose eBL source transliteration is CC-BY-NC-SA).
Be explicit and open: the `note` exists so a reader can see exactly why a
text departs from the library's public-domain norm.

**Rights-reserved texts reproduced with permission.** The Raëlian books
are copyrighted and hosted with the rights holders' permission, so they
are not CC0. Their `output` uses `"spdx": "LicenseRef-All-Rights-Reserved"`
with no `url`, and `source.label` carries the copyright notice as printed in
the edition (e.g. `© La Fondation Raëlienne 1998`). The `note` says whose
translation the page shows. A book whose flat `versionLicense` is
`Public Domain` gets the Creative Commons Public Domain Mark as its URL.

**One licence everywhere.** `library-book.html` resolves the output licence
once, before the Book JSON-LD. The same values feed the Licensing panel,
the JSON-LD (`license` when there is a URL, otherwise `copyrightNotice`
from `source.label`), the citation note (CC0 books keep `CC0-1.0`, others
show the output label) and the page's `ai.license` meta tag
(`licensing.output.spdx`; `LicenseRef-Public-Domain` for public-domain
editions; CC0-1.0 otherwise).

## Schema ladder (per-corpus structure)

`_meta.json.schema` declares the structural ladder of the book —
the names of the levels above the paragraph/verse leaf — and
`schemaLabels` maps each level to display strings per language.

The biblical default is `["book", "chapters", "verses"]`; other
corpora use different ladders to honour their native structure:

| Corpus | Ladder | Example book |
|---|---|---|
| Biblical / Christian / LDS / Apocrypha | `["book", "chapters", "verses"]` | `obadiah`, `book-of-abraham` |
| Akkadian epic | `["composition", "tablets", "lines"]` | `gilgamesh-woh` (Tablet XI) |
| Sumerian composition | `["composition", "lines"]` (or `["composition", "segments", "lines"]` for damaged compositions) | `song-of-the-hoe-woh`, `flood-story-woh` |
| Ugaritic | `["composition", "tablets", "lines"]` | `baal-cycle-woh` |
| Hittite myth | `["composition", "tablets", "lines"]` with CTH number in metadata | (planned) |
| Avestan | `["book", "fargards", "verses"]` for Vendidad; `["book", "yasna", "stanzas"]` for Yasna; `["book", "yashts", "stanzas"]` for Yashts | (planned) |
| Greek poetry | `["composition", "lines"]` | (planned) |
| Plato | `["dialogue", "stephanus"]` | (planned) |
| Coptic Thomas | `["book", "logia"]` | (planned) |
| Hidden Words | `["book", "parts", "words"]` | (planned) |
| Caodai messages | `["book", "messages", "paragraphs"]` | (planned) |

**Segment titles.** In `segments` books each segment may carry a `label`,
which the reader prints as the heading of that passage. Write it as
"place — title" (`§ 10, B i 13′ – B i 16′ — Hupashiya binds the serpent`):
the part before the first " — " is shown small above the title. Keep the title
short. Labels are English in every language version. Without a
`label` the reader falls back to "Segment" and the `id`.

```json
{
  "schema": ["composition", "tablets", "lines"],
  "schemaLabels": {
    "en": ["Composition", "Tablet", "Line"]
  }
}
```

## Refid conventions per corpus

The refId is the canonical citation identifier — stable across
versions and used by the website, the API, and downstream links.
Conventions per corpus:

| Corpus | Pattern | Example |
|---|---|---|
| Biblical chapter:verse | `{CODE}-{chapter}:{verse}` | `GEN-1:1`, `MAT-13:3` |
| Akkadian | `{CODE}-{tablet-roman}:{line}` | `GILG-XI:14`, `ATRA-I:1` |
| Sumerian | `{CODE}-{line}` (composite-text line) | `HOE-25`, `SKL-1` |
| Ugaritic | KTU-anchored `{CODE}-{tablet}:{col}:{line}` | `BAAL-1.3.i:5` |
| Hittite (with CTH number in meta) | `{CODE}-{tablet}:{line}` | `EMRG-1:18` (CTH 344) |
| Avestan Vendidad | `{CODE}-{fargard}:{verse}` | `VID-2:21` |
| Avestan Yasna | `YAS-{chapter}:{stanza}` | `YAS-30:3` |
| Avestan Yashts | `YT-{n}:{stanza}` | `YT-19:35` |
| Greek poetry | `{CODE}-{line}` | `THEO-116`, `ERGA-109` |
| Plato | `{CODE}-{stephanus-page+letter}` | `TIM-22b`, `CRI-113c` |
| Greek prose | `{CODE}-{book}.{chapter}.{section}` | `DIOD-1.10.1` |
| Fragment corpora | F-number + carrier locus in commentary | `BER-F1` (Berossus, FGrH 680) |
| Coptic NHC | `{CODE}-{page}.{line}` or `{CODE}-{logion}` | `THOM-77`, `AJOH-11:18` |
| Pyramid Texts | `{CODE}-{utterance}:{line}` | `PT-261:1` |
| Bahá'í aphoristic | `HWA-{n}` (Arabic), `HWP-{n}` (Persian) | `HWA-7` |
| Bahá'í treatises | `{CODE}-{paragraph}` | `IQAN-13` |
| Caodai messages | `{CODE}-{vol}:{paragraph}` | `TNHT-1:12` |
| Oomoto Shin'yu | `OSHIN-{year}:{n}` | `OSHIN-1892:1` |
| Oomoto Reikai Monogatari | `RM-{volume}:{chapter}:{n}` | `RM-1:4:7` |
| LDS | `{CODE}-{chapter}:{verse}` | `ABR-3:9`, `MOSES-1:33`, `DC-76:24` |
| Vedic | `RV-{maṇḍala}.{sūkta}:{ṛc}` | `RV-10.129:4` |

Book codes are stable: once a book's `code` is set in
`catalog.json` it is referenced by every external link and never
renamed.

## Source file format (Translation-track only)

For books in the WoH Translation track, the **source language
layer** lives in immutable `source-{lang}-{N}.json` files
alongside the translation chapter files. The source file is the
ground truth — never edited after commit; if the upstream edition
is updated, a new source file is created with a new fetch date.

```
data-library/vendidad-woh/
├── _meta.json
├── source-ave-2.json          # immutable Avestan source — Fargard 2
└── chapter-2.json             # the WoH English translation of fargard 2
```

```json
{
  "schemaVersion": 2,
  "bookSlug": "vendidad-woh",
  "chapter": 2,
  "source": {
    "type": "avestan-transliteration",
    "versionTitle": "Geldner Avesta (1886-96)",
    "license": "Public Domain (Geldner)…",
    "versionSource": "Geldner, Avesta…",
    "fetchedFrom": "https://www.avesta.org/vendidad/vd.htm#chapter2",
    "fetchedAt": "2026-06-12"
  },
  "verses": [
    {
      "n": 1,
      "refId": "VID-2:1",
      "ave": "<Avestan verbatim>"
    }
  ]
}
```

`source.type` should be one of the documented type strings (see
[Source acquisition](@/contributing/content/source-text-translation/source-acquisition.md#source-file-format)).
Free-form provenance fields (`witnessHeader`,
`lineNumberingNote`, `verseDivisionNote`, `transliterationNote`,
`editorialMarkupNote`, `siglaNote`, `fragmentationNote`,
`scriptNote`, `messages`, `entries`) are encouraged when they
help future readers reproduce or audit the file.

## Chapter format (`chapter-N.json`)

```json
{
  "n": 1,
  "bookSlug": "the-book-which-tells-the-truth",
  "bookCode": "TBWTT",
  "refId": "TBWTT-1",
  "title": "La Rencontre",
  "i18n": {
    "en": "The Encounter",
    "de": "Die Begegnung"
  },
  "paragraphs": [
    {
      "n": 1,
      "speaker": "Narrator",
      "text": "Depuis l'âge de neuf ans...",
      "i18n": {
        "en": "Since the age of nine...",
        "de": ""
      },
      "refId": "TBWTT-1:1"
    },
    {
      "n": 2,
      "speaker": "Narrator",
      "text": "Si j'allais, ce matin...",
      "i18n": {
        "en": "On the morning of...",
        "de": ""
      },
      "refId": "TBWTT-1:2"
    }
  ]
}
```

## Reference ID format

```
{BOOK_CODE}-{chapter}:{paragraph}
```

Examples:

- `TBWTT-1:5` — Book TBWTT, chapter 1, paragraph 5
- `TBWTT-3:100` — chapter 3, paragraph 100

## Paragraph schema

| Field | Type | Description |
|-------|------|-------------|
| `n` | number | Paragraph number (1-indexed) |
| `speaker` | string | Who is speaking (Narrator, Yahweh, etc.) |
| `text` | string | Original-language text |
| `i18n` | object | Translations keyed by language code. Plain text, except that `*word*` marks a word kept in the original language and is shown in italics; a lone `*` is a footnote mark |
| `refId` | string | Canonical reference ID |
| `kind` | string | Optional `body` (default), `title`, `continuation`, or `note` (an editorial caption or footnote: shown small, no portrait, not read aloud) |
| `attachTo` | number | Optional, with `kind: note`: the `n` of the unit the note explains; the reader shows the note right after that unit, while the note keeps its own address (TBWTT 5:44 → 5:40) |
| `preserveLineBreaks` | boolean | Optional; render each newline in this record's source and translations as a visible line break |
| `headingBefore` | object | Optional unnumbered heading before this reference: `{ "text": "Source heading", "i18n": { "en": "Translated heading" } }` |
| `reference` | object | Optional inline reference translation shown under the line: `{ "en": "…", "source": "Pickthall 1930" }`; the `source` string is the label |
| `referenceNote` | string | Optional note on how the inline reference aligns (e.g. a verse the reference edition numbers differently) |
| `through` | number | Optional: the last address a merged unit holds. A scripture quotation the edition cut across units is one unit (`n` 5, `through` 6, shown "5–6"); the absorbed addresses stay valid (see below) |
| `cites` | array | Optional: the citation marks of the unit, kept as metadata rather than prose (see below) |
| `parts` | array | Optional: the unit displayed as several paragraphs inside one address, `[{ "speaker": "Narrator", "text": "…", "i18n": { "en": "…" } }, …]`. Joined with spaces, the parts equal the unit's `text` and each `i18n` value |

A WoH translation can show a public-domain reference translation under each line in two ways.
An inline `reference` object on the paragraph wins; it suits a reference that lives only beside this book (the Qur'an's Pickthall 1930 layer, `quran-woh`).
Otherwise Bifrost looks up the paragraph with the same number in the book's reference edition (`referenceVerse`, or for segmented books such as `enuma-elish-woh` the same line `n` in the reference book's chapter).
Both paths render the same `library-book__para-reference` block, labelled with the reference's source.

The API's library chapter endpoints preserve `kind` when it is present, so
clients can reconstruct reading paragraphs without merging reference IDs.
They also preserve `preserveLineBreaks`, resolve `headingBefore` to a string in the requested language (falling back to the source heading), and give `parts` as `[{ "speaker", "text" }]` in the requested language when every part is translated.

Use `preserveLineBreaks` only for verified verse, stanzas, or line-separated lists.
Ordinary prose keeps its existing whitespace behavior.
Bifrost applies the flag in the translation, source, and parallel-reference views.
An unnumbered `headingBefore` renders as an `h3` with an anchor such as `c3p4-heading`, immediately before the existing `c3p4` reference.
It does not add a reference or renumber paragraphs.
Since the 2026-12 proofread the audio reads it: the narration sidecar carries it as `heading`, the Narrator speaks it after a title pause, and the unit's timing entry gains `heading: {start, end}` with no words of its own, so word highlighting still matches the paragraph on screen.

The ETTMTTP print-layout repair is recorded in `data-library/curation/2026-10-20-ett-print-layout.json`.
It restores the five stanzas at 1:41–45, the four list lines at 3:5, and the source headings before 1:41 and 3:4 in all ten languages.
Narration overrides kept the exact inputs of the earlier recordings until the 2026-12 render, which drops them: the poem and the list are read line by line, in every language.
The restored standalone headings were unspoken in those recordings; the 2026-12 render voices them (see above). All 475 reference targets stay unchanged.

### Paragraphs inside one address (`parts`)

When the edition prints as two or more paragraphs what our data holds as one
unit, the unit keeps its address and gains `parts`. Each part has its own
speaker (TBWTT 3:2: Raël's line, then Yahweh speaking), its source text and
its translations. The invariant: the parts, joined with single spaces, equal
the unit's `text`, and likewise in every language. Bifrost renders each part
as a block (`.library-book__part`) and adds a small portrait to a part whose
speaker differs from the unit's; the reader falls back to the whole text in a
language whose parts are missing. Audio reads each part in its speaker's voice,
with a short pause between parts; the unit's timing entry gains
`parts: [{speaker, start, end}, …]`, one range per part.
The splits of the 2026-12 proofread are recorded in
`data-library/curation/2026-12-12-messages-proofread.json`.

### Whole quotations and citation marks (`through`, `cites`)

Founder rulings of 2026-12-12, applied to TBWTT and ETTMTTP (LWTE follows later).

**A quotation is never cut.** A scripture quotation is one unit, unless a commentary stands between its pieces.
Where the 2005 edition's breaks cut one across two or three units, they are merged into the first: it keeps its `n` and `refId` and gains `through`, the last address it holds.
No unit is renumbered.
The reader shows the range ("5–6") and keeps a zero-size anchor (`.library-book__alias`, `id="c5p6"`) for each absorbed address, so `#c5p6`, `TBWTT-5:6`, `/ref/TBWTT-5:6`, bookmarks and the Genesis lens tables all land on the merged unit.
The API passage shards give the merged unit `through` and `aliases`, and the refs index maps every absorbed address to the unit's anchor.
The 23 merges are listed in `data-library/scripts/migrate_quotations_citations.py`.

**A citation mark is metadata, not prose.** The marks the edition prints after a quotation ("(Sophonie, I-10)") are no longer in the text of any language.
Each unit keeps them in `cites`, in reading order:

```json
"cites": [{
  "ref": [{"book": "Zephaniah", "chapter": 1, "verses": ["10"]}],
  "label": {"fr": "Sophonie, I-10", "en": "Zephaniah, I-10", "ja": "ゼパニヤ書 I-10", "…": "…"},
  "at": {"fr": 112, "en": 98, "…": "…"}
}]
```

- `ref`: the structured reference, one entry per cited passage (English book names; `verses` holds single verses or ranges such as `"20-21"`).
- `label`: the mark as the edition prints it, in each language, without brackets.
- `at`: only for a mark that stands inside the text, the character offset in each language where it belongs. Without `at` the mark follows the text.

The reader renders each mark where it stands, as a small reference (`.library-book__cite`) linked to the cited verse of our translation (built by `www/scripts/build_canon_citations.py` into `data/canon_citations/`).
Word highlighting, copy and the spoken text skip it.
Whether the audio reads the marks is the listener's setting: see [Audio-play pipeline](@/contributing/dev/audio-play-pipeline.md).
`data-library/scripts/test_citations.py` checks that no mark is left in any text, that every mark is complete and placed, and that no cited quotation is cut again.

### Reading paragraphs and reference units

Published reference numbers are stable, even when an OCR or ingestion error
split one source paragraph into several records. Mark the second and subsequent
records `kind: "continuation"` to join them to the preceding record in the reader.
For example, TBWTT 3:257–258 read as one paragraph, while both
`#c3p257` and `#c3p258` remain valid selection, bookmark, and audio targets.
(A cut scripture quotation is merged instead: see `through` above.)

Bifrost groups consecutive continuation records in
`.library-book__reading-paragraph`. Normal reading mode flows their text inline
and shows the first record's gutter. Interlinear mode keeps each translation
beside its own source record, with normal row spacing.

When a translated sentence belongs to the neighboring reference, move only
that sentence and retain the complete wording and order of each language.
Do not infer corresponding boundaries from relative character positions.
Use the reviewed manifests in `data-library/curation/` and
`scripts/repair_paragraph_boundaries.py` (dry-run by default, `--apply` to write).
It checks source text, reference identities, and wording conservation before
writing. Rebuild any tracked single-file book bundle after chapter edits.

Existing recordings may require regeneration after text moves between reference
units: keeping IDs preserves the targets, but does not update audio timestamps.

## Interlinear fields

The reader's interlinear always shows the **original script** on top and a
transliteration beneath, word by word. It reads these verse fields:

| Field | Holds |
| --- | --- |
| `text` | The original script (Hebrew, Greek, Geʿez, Coptic, Avestan, Arabic, …). |
| `translit` | A Latin transliteration with **the same number of space-separated words** as `text`, so each word pairs with its transliteration. For `lines`/`segments`/`tablets` cuneiform books it is the source transliteration. |
| `cuneiform` + `cuneiform_confidence` | Unicode cuneiform back-rendered from `translit` (`full` / `partial` / `low`); the reader badges partial and low lines. |
| `rasm` + `witness_label` | Oldest-witness books (e.g. `quran-woh`): the manuscript text as written, shown above the vocalised reading in `text` and labelled "Manuscript: {witness_label}" (e.g. "Paris, BnF Arabe 328(a), fol. 54r"). `text` is then the received reading, not the copy text. The datasets carry it as `manuscript_rasm`. |
| `he` | Legacy Hebrew original (Shiʿur Qomah); `text` is preferred. |
| `original` | The original-language text in **public-domain editions**, whose `text` is a translation (ASV Genesis, KJV Matthew). Added by `scripts/add_pd_originals.py` from the Westminster Leningrad Codex and SBLGNT, aligned to the English verse numbering. |
| `text_lang` | The line's own language in books that mix witnesses (1 Enoch, Daniel). It sets the line's `lang` and direction; otherwise the book's language applies. A book based on manuscripts in two languages also sets `secondOriginalLang` in `_meta.json` and `catalog.json`; the reader then names both. |

Whether `text` is the original is decided per book: `_meta.primaryLang ==
_meta.originalLang`. When they differ, `text` stays the reading line and only
`original` (or `he`) feeds the interlinear; `_meta.originalText`
(`edition`, `license`, `licenseUrl`, `url`) is credited in the Licensing panel.
Pages with no original-script block hide the interlinear control.

Right-to-left lines (`he`, `hbo`, `arc`, `ar`, `arb`, `fa`, `syr`, `sam`, `ave`) put
`dir="rtl"` on the original block, so the word row itself runs right to left; the
transliteration under each word stays left to right.

Generators in data-library `scripts/`: `fill_translit.py` fills any missing
`translit` from `text` (`hebrew_translit.py` for pointed Hebrew, SBL academic;
`script_translit.py` for Geʿez, Coptic and Greek, and for rendering an
avesta.org transliteration into Avestan script); `translit_to_cuneiform.py`
back-renders cuneiform. Books carrying generated material say so in
`_meta.interlinearNote`.

## Speaker types

- `Narrator` — narrative text
- `Raël` — Raël speaking within a scene (a spoken reply), as distinct from his narration
- `Yahweh` — Yahweh speaking
- `Yahweh through Rael` — Yahweh speaking through Raël (the Keys, ETTMTTP chapter 3, founder ruling 2026-12-12): a composite portrait, read in the narrator's voice
- `Robot` — Raël's robot companion (ETTMTTP chapter 2)
- `Editor` — an editorial note (with `kind: note`): a caption or footnote that is not part of the narrative (TBWTT 3:305, 5:44; founder ruling 2026-12-12)
- `Elohim` — Elohim (collective)
- `Claude` — Claude Vorilhon
- `Dialogue` — conversation marker

## URL deep-linking

The reader supports both refId and short-format anchors:

```
/library/the-book-which-tells-the-truth/#TBWTT-1:5    (refId)
/library/the-book-which-tells-the-truth/#c1p5         (short form)
```

## Translation status

Empty string `""` indicates a translation is not yet complete:

```json
"i18n": {
  "en": "Translated text here",
  "de": "",
  "es": ""
}
```

## Adding new content

### 1. Create metadata

Create `_meta.json` with book info and the chapter index.

### 2. Create chapters

Create `chapter-N.json` for each chapter with a paragraph array.

### 3. Update catalog

Add the book entry to `catalog.json`. See
[Library Book](@/contributing/content/library-book.md) for the catalog
schema.

### 4. Validate

```sh
python -m json.tool book-name/_meta.json
python -m json.tool book-name/chapter-1.json
```

### 5. Deploy

Update submodule pointers in `www` and `api`, then push.

## Alignment between published editions

A translation's paragraph boundaries can differ from the source's.
Keep `n` and `refId` stable; align by the passage's content, never by proportional paragraph counts.
`paragraph.alignment.en` records exceptional English correspondences:

```json
{"status": "group", "refIds": ["LWTE-4:34", "LWTE-4:35", "LWTE-4:36"]}
{"status": "covered-by", "refId": "LWTE-4:34"}
{"status": "not-in-witness", "note": "This passage is absent from the English edition."}
```

A `group` stores the shared English passage once in `i18n.en`.
A `covered-by` or `not-in-witness` unit has an empty `i18n.en`; it must not contain an invented translation or a neighboring passage.
The reader shows an explicit notice and keeps the French source accessible.
This metadata is optional; existing translation fallback remains unchanged for unannotated books.

Reviewed assignments live in `data-library/reviews/lwte-alignment-2026-10-18/`.
The application script verifies source-text conservation and exact before/after chapter hashes.
The first LWTE alignment retains all 836 French references and restores English headings and list items omitted by the retired importer.

Book metadata may also contain `audioHold`, a language-keyed map of public explanations.
A nonempty message withholds that language's Listen controls while recordings or reference timings are being corrected.
For example, `{"en": "English audio is being updated to match the corrected paragraph references."}` leaves French playback available.
Remove the entry after replacement recordings, timings, and ambient variants have been validated and published.

When published editions have different paragraph boundaries, `kindByLang` may override `kind` for a specific language (for example, `{"en": "continuation"}`).
The reader and audio assembler resolve this override before the shared `kind` value.
Book metadata `preserveParagraphBreaks` is an optional language-keyed boolean map; enabled languages render double newlines within their translation as visible paragraph breaks.
LWTE uses both fields to preserve English EPUB paragraph flow while keeping French reference units stable.

The localized API chapter endpoint resolves `kindByLang` into its returned `kind`.
For exceptional correspondences it exposes the requested language's `alignment` record and `sourceText`; missing counterparts return empty `text` instead of silently falling back to French.
