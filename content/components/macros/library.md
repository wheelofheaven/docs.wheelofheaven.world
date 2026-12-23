+++
title = "library"
description = "Per-book metadata lookup components — language-aware title, subtitle, description accessors that fall back through (lang → en → primaryLang)."
template = "page.html"
weight = 50
+++

`macros/library.html` exposes accessor components that read a Library book's
metadata dictionary and return the right localized string for the current
language. The components encode a consistent fallback chain so callers never
need to write it manually.

**Source:**
[`themes/bifrost/templates/macros/library.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/library.html)

## Public API

```tera
{% set book = load_data(path="library/the-book-which-tells-the-truth/_meta.json") %}

{{ <library.get_book_title book_data={book} lang={detected_lang} /> }}
{{ <library.get_book_subtitle book_data={book} lang={detected_lang} /> }}
{{ <library.get_book_description book_data={book} lang={detected_lang} /> }}
{{ <library.get_book_blurb book_data={book} lang={detected_lang} /> }}
{{ <library.get_book_version_title book_data={book} lang={detected_lang} /> }}
{{ <library.get_book_short_version_title book_data={book} lang={detected_lang} /> }}
{{ <library.lang_name code={book.originalLang} lang={detected_lang} /> }}
{{ <library.render_verse
    verse
    chapter_n={chapter.n}
    lang={detected_lang}
    original_lang={book.originalLang}
    ref_paragraph_text=""
    ref_label=""
    portrait_registry
/> }}
```

`ref_label` names the source on the reference line, such as "World English
Bible". `library-book.html` falls back to "Reference translation" when the
parallel book has no `versionTitles`.

`lang_name` prints the name of a book's original language in the language of
the page. English names are in the component; the other nine come from the site's
`[extra.language_names]` table in `config.toml`. A code without a row falls
back to the English name, an unknown code to the code itself. Add both when a
book in a new language joins the library. The element around the name takes no
`lang` attribute: the word is in the page's language.

## Fallback chain

Every accessor walks the same chain so missing translations degrade
gracefully:

1. `book_data.<field>[<lang>]` — the requested language.
2. `book_data.<field>.en` — English fallback.
3. `book_data.<field>[book_data.primaryLang]` — the book's primary
   language (only for `get_book_title`).
4. Empty string — for missing translations.

`get_book_blurb` is the text of a card. It takes the description in the page's
language, then the subtitle in that language, then the English description.
Every book has its subtitle in all ten languages, so write one per language in
`_meta.json` when a book is added.

## Version labels

`get_book_version_title` and `get_book_short_version_title` read the
Sefaria-style `versionTitles` and `shortVersionTitles` fields from
`_meta.json`. These are edition labels, not work titles: for example,
`Genesis` is the book title and `Wheel of Heaven Translation` is the
version title.

The library book template also reads the structured `version` object from
`_meta.json` and renders a compact provenance panel when present. That
panel uses `lang_name` for source-language and witness labels, and surfaces
license, source record, base text, method, witness stack, and responsibility
metadata without changing older book records.

## Portrait registry

`render_verse` accepts an optional `portrait_registry` loaded from
`data/personality_portraits.json`. When a paragraph's `speaker` matches a
known alias in that registry, the component renders a compact linked avatar in
the verse gutter.

A registry entry with `composite: [front, behind]` renders two overlapping
portraits (`.library-book__speaker--pair`): the first in front, the second
behind it, up and to the left, each linking to its own wiki page. It is used
for `Yahweh through Rael`, where Raël's portrait sits in front of Yahweh's.
A unit with `parts` renders each part as `.library-book__part`; a part whose
speaker differs from the unit's carries a small inline portrait
(`.library-book__part-speaker`).

A unit of kind `note` gets `.library-book__paragraph--note`: smaller, muted
type and no portrait. `library-book.html` shows a note that has `attachTo`
right after the unit it names instead of at its own position.

The library book sidebar separately reads the book-level
`portraits` array from `_meta.json` to show people, speakers, and major
figures relevant to the book.

## Why these are components, not template helpers

Library book pages reuse these accessors in multiple positions
(title bar, breadcrumbs, related-books panel, OG meta tags). Centralising
the fallback logic in one component means every position renders the same
string for the same book in the same language.

## Related

- [Markdown components → library](../../shortcodes/library/) — the content-side Markdown component that uses the same metadata source.

## Edition alignment notices

`render_verse` and `get_paragraph_text` respect optional `alignment[lang]` metadata.
A shared English passage labels its covered reference IDs; later units link back to it.
An absent English counterpart displays an edition notice with an expandable French source instead of presenting French as an English translation.
The reference IDs, source text, and annotation controls remain available.
See [Library Book Format](@/reference/library-book-format.md#alignment-between-published-editions) for the data contract.

The book template also reads `book_data.audioHold[detected_lang]`.
While that message is set, both featured and sidebar Listen controls are withheld and the message is shown in the sidebar.
This allows a corrected reading edition to ship without exposing stale audio reference timings.

Edition notices use `library-book__edition-note`, which stays visible without the reference-translation toggle and inherits theme-aware link colors.
The reader resolves `kindByLang[detected_lang]` before `kind`, so translated paragraphs can flow across reference units without changing the source-language layout.
`render_verse` accepts optional `preserve_paragraph_breaks` (default false); the book template supplies `book_data.preserveParagraphBreaks[detected_lang]` to retain blank-line breaks within translated reference units.
Verses with notes render an always-visible bracketed commentary marker at the end of the translated line; see [Study tools → Commentary marker](@/components/interactive/study-tools.md#commentary-marker-editorial-notes).

## Original lines and their word pairs

`render_verse` writes the original line and its transliteration as two whole lines inside `.library-book__interlinear-row[data-pairs]`.
`splitInterlinear()` in `library-book.html` cuts them into `.library-book__interlinear-word` columns the first time the interlinear view is shown, then removes `data-pairs`.
Words are divided at the space; `data-pairs="uga"` divides at the Ugaritic word divider.
Code that needs the columns must call `splitInterlinear()` first.
Chinese, Japanese and Korean lines have no word pairs and keep their `--whole` form.

Opening or closing the interlinear view keeps the passage being read at its place on the screen (`keepReadingPlace()`).

## Words kept in the original language

A translation marks a word it keeps in the original language with asterisks: `the *tiyarit*`.
`formatted_text(..., emphasis=true)` escapes the text and turns each pair around a word or phrase into `<em>`; `render_verse` sets it for translations only.
A lone asterisk is a footnote mark ("Mammon*") and is printed as it stands.
Do not set `emphasis` for source text, where an asterisk is a sign of the edition.
The `library` and `scripture` Markdown components, the source-sheet page and the `/ref/` passage page (`WohRefs.line()`) follow the same rule.

## Canon scripture citations

The three Raëlian canon books cite scripture inline, for example "(Exodus, III-2)".
`render_verse` accepts an optional `citations` map, and `formatted_text` an optional `links` list, which wrap each such citation in a quiet link to the cited verse of the Wheel of Heaven translation (`/library/exodus-woh/#c3p2`).
`library-book.html` loads the map from `data/canon_citations/{book-slug}.json` (absent for every other book, so nothing changes there).

The map is generated by `scripts/build_canon_citations.py` in the www repo and committed, since Cloudflare Pages runs only Zola.
Re-run it whenever `data/library` changes, for instance after new translated chapters are published.
The script parses the French original for book, chapter and first verse, aligns each translation by the position of its citations, and parses English-edition citations of the form "Matthew 13: 5-9" from their own text.
A link is emitted only when the cited verse exists in a translated book, and only when the citation text occurs once in the paragraph, so the replacement is exact.

The text is escaped before the citations are replaced, so the output is as safe as the plain autoescaped branch.
The link class `library-book__canon-cite` keeps the text colour with a faint dotted underline and shows the accent colour only on hover or focus, so the reading line stays undisturbed; its `title` names the verse ("Exodus 3:2 — Wheel of Heaven translation").

### Citation marks kept as metadata (TBWTT, ETTMTTP)

Since 2026-12-12 the marks are not in the text of TBWTT and ETTMTTP; each unit carries them in `cites` (see [Library Book Format](@/reference/library-book-format.md)).
For these books `data/canon_citations/` gives, per unit and language, `{marks: [{label, href, title, after}], part_marks: [...]}`: `after` is a piece of the text that occurs once and ends where the mark stands (null: at the end); `part_marks` place the marks part by part for a unit shown as `parts`.
`formatted_text(..., marks=...)` escapes the text and inserts each mark after its `after` piece, so the output stays as safe as the autoescaped branch.

A mark renders as `.library-book__cite`: a small, muted, non-wrapping reference set slightly apart from the prose, a link to the cited verse when our translation has it and a plain span otherwise.
`.library-book__cite--reading` marks the citation the audio is reading (citation version only).
Word highlighting, copy and the spoken text skip the element.
LWTE keeps the printed parenthetical and the older `links` path until it is migrated.

A merged quotation (`through`) shows its range in the gutter (`.library-book__para-num--range`, "5–6", grown into the margin so the prose stays aligned; stacked on phones) and gets a zero-size `.library-book__alias` anchor per absorbed address (`id="c5p6"`), which the reader, the listen player and the study tools resolve to the unit.

