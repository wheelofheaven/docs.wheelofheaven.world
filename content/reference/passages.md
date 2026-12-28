+++
title = "Passage Addresses"
description = "One stable address for every unit of every library book: the /ref/ resolver, anchors, connections data, reference layers and the parallels records."
weight = 22
+++

Every unit of every library book (a verse, a line of a tablet, a paragraph
of the Messages) has a **passage address**. The address is stable, short
enough to cite, and resolves on the site and in the API.

```
GEN-WOH-1:26        Genesis 1:26, Wheel of Heaven translation
TBWTT-2:58          The Book Which Tells the Truth, chapter 2, paragraph 58
ENUM-WOH-I:81       Enūma eliš, tablet I, line 81
ATRA-WOH-II:vii.391 Atra-ḫasīs, tablet II, column vii, line 391
BHC-WOH-2:V1        Book of the Heavenly Cow, caption V1
```

## Shape

An address is `{catalog code}-{locator}`.

- The **catalog code** is the book's `code` in `data-library/catalog.json`.
- The **locator** is the stored `refId` of the unit without its book
  prefix. Usually that is `chapter:n`. Tablet texts keep their own
  numbering (`II:vii.391`).
- A few books store a shorter prefix than their catalog code. All of
  isaiah-woh stores `ISA-6:1`, and 59 units of genesis-woh store `GEN-…`.
  The address always uses the catalog code: `ISA-WOH-6:1`.
- A locator without a chapter (hidden-words-woh) gets the chapter number
  in front: `HW-WOH-2:13`.

One rule computes this everywhere: `unit_address()` in
`api/scripts/build_passages.py` and `www/scripts/build_connections.py`,
and `canonical()` in bifrost `static/js/passage-refs.js` (and, with RFC
0011, `library_addresses()` in `core/scripts/check_parallels.py`). **Change
them together.**

## On the site

| URL | Shows |
|---|---|
| `/ref/GEN-WOH-1:26` | The passage page: translation (language pills), original, transliteration, reference lines, notes, connections, previous and next |
| `/ref/?Genesis 6:2` | A citation is resolved to its address first (Bible names and common abbreviations; the Wheel of Heaven translation wins over the parallel edition) |
| `/library/genesis-woh/#c1p26` | The unit in its book |

`/ref/*` is a `200` rewrite to `/ref/` in `static/_redirects`; the page
(`templates/ref-page.html`, `js/dist/passage.bundle.js`) reads the address
from the path and fetches the chapter from the API. The API base comes from
`config.extra.api_base`, defaulting to `https://api.wheelofheaven.world`.

## Anchors

A unit's element id in the reader is `c{chapter}p{n}`. Where `n` repeats
within a chapter (tablet columns in Atrahasis, the Baal Cycle, Adapa and
the Sumerian Flood Story), the unit carries an `anchor` field in its
chapter JSON (`c2pII-vii-5`) and the reader uses it. The refs index lists
every anchor that is not `c{chapter}p{n}`.

## Connections

`www/scripts/build_connections.py` writes
`static/data/connections/{slug}.json`, one file per book. For each
address it lists what points to that unit:

| Kind | Source |
|---|---|
| `parallel` | a core parallel record that names the unit |
| `canon` | a passage of the Messages that cites it (`data/canon_citations`) |
| `cited` | a page of the site that quotes it with the `library` Markdown component |
| `note` / `noteref` | an official note in another book that names it, and the reverse |
| `sheet` | a source sheet (`content/sheets/`) that includes it |

Each book named in a file carries `langs`, the languages it has a page in.
Links from any other language go to the English page.

The reader marks units that have connections; see
[Passages and connections](@/components/interactive/passages.md). Run the
script after changing the library, the canon
citations, a sheet or the parallels, and commit the output: Cloudflare
Pages runs Zola only.

## Reference layers

A book can carry extra reference translations beside its main reference
line. Each one is declared in `_meta.json`:

```json
"referenceLayers": [{
  "id": "jps-1917",
  "label": "JPS 1917",
  "title": "The Holy Scriptures According to the Masoretic Text (JPS, 1917)",
  "license": "Public Domain",
  "via": "Wikisource transcription of the 1917 printing, collated with Sefaria",
  "witness": "1917 printing",
  "transcription": "proofread on Wikisource",
  "fetched": "2026-12-06"
}]
```

and stored one file per chapter at `{book}/layers/{id}/chapter-{n}.json`:
`{"layer", "book", "chapter", "units": {storedRefId: text}}`.

A layer is **reference only, never copy text**. The Wheel of Heaven
translation is made from the oldest witness of the original
([library source rule](@/contributing/content/library-acquisition.md)). A
layer exists so that a reader can compare against an established
translation. The reader shows each layer as one more labelled reference
line, and the API includes it in the unit's `references` with a `layer`
key. Only public-domain or CC0 texts qualify. Transcribe from the earliest
printing that can be reached, and record the transcription state per book.

## Parallels

A parallel is a set of passages from different books that tell, quote or
answer the same thing. Parallels are research records in core
(`model/parallels/parallels.json`, RFC 0011, adopted by ADR 0022 on
2026-12-12, when the six seed records were reviewed): each one has an id
(`woh-par-0001`), a type (`shared-motif`, `quotation`, `retelling`,
`allusion`, `contrast`, `parallel`), a title, a summary, the
**differences**, the basis, its passages by address, and a status.

- `proposed` records are shown, labelled "Proposed, not yet reviewed".
- `reviewed` records are shown with their review date. Only the founder
  moves a record to `reviewed`.
- `rejected` records stay in core and are not served.

`core/scripts/check_parallels.py --library <data-library>` validates the
file and checks that every address resolves to a unit. Two projections
read it, and neither runs in a Cloudflare build (which has no core
checkout), so both outputs are committed:

- `www/scripts/build_connections.py` (default `--core ../core`) puts each
  record beside its passages in the connections data;
- `api/scripts/build_parallels.py` writes `/v1/parallels/` (the file is
  `static/v1/parallels/index.html`, JSON; `/v1/parallels/index.json`
  reaches it through the API's rewrite).

Rerun both after a record changes.
