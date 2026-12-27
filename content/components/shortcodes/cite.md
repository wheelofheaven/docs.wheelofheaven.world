+++
title = "cite"
description = "Inline citation marker — a small superscript that anchors to the matching `#ref-<id>` entry in the references list."
template = "page.html"
weight = 30
+++

The `cite` Markdown component renders an inline citation marker — a small
superscript that links to the matching entry in the page's
references list.
On wiki pages, the `id` is usually a stable source ID from
`data/sources.json`, so the marker and the reference entry stay aligned
even when the list order changes.

**Source:**
[`themes/bifrost/templates/shortcodes/cite.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/shortcodes/cite.html)

## Syntax

```markdown
The Elohim created humanity in laboratories described in
Genesis{{ <cite id="sefaria" text="[1]" title="Genesis 2:7" /> }}.
```

| Param   | Type    | Required | Default       | What                                                  |
|---------|---------|----------|---------------|-------------------------------------------------------|
| `id`    | string  | yes      | —             | Anchors to `#ref-<id>` — must match a reference entry, usually a stable source ID. |
| `text`  | string  | no       | `[<id>]`      | Label for a source that is not in the page's reference list. Otherwise the number is looked up, so it always matches the list. |
| `title` | string  | no       | `"Reference"` | Tooltip text on hover.                                 |

## Numbering and links

The marker shows the position of the source in the page's `references`, whatever `text` says.
A source that the page cites but does not list links to its record at `/sources/<id>/` instead.

## Preview

With a mouse or the keyboard, the entry shows beside the marker (`static/js/note-peek.js`).
On a touch screen the first tap shows it, with a link to the list.
The way back from the list returns to the marker the reader came from.
A source cited more than once gives every marker the same `citeref-` id;
`note-peek.js` keeps it on the first and renames the others `-2`, `-3`, …,
so the plain link back lands on the first use.
Article reference lists show a `↩` link (`.article__source-backlink`) after
every reference the text cites; wiki and timeline lists lead with `[n]`.
Footnotes behave the same way.
Screen readers hear the marker as "Footnote" and its letter or number, in the page's language (`footnoteLabel` in `config.toml`).

## Footnotes: letters, numbers and the folded list

A footnote marker (the `footnote` component, whose `id` is an index into the page's `footnotes`) shows a letter, `[c]`, which keeps footnotes apart from the numbered citations.
A page with more than 26 footnotes shows numbers throughout, `[3]`, in the markers (`templates/shortcodes/footnote.html`) and in the list (`templates/timeline-page.html`): the letters would run out, and a page should not change its system halfway.
`numbered_notes = true` in the page's `[extra]` asks for numbers whatever the count, so that a series reads alike when one of its chapters has fewer notes.
The Timeline chapters set it.

On a numbered page the list opens folded.
Its heading is the switch (`.wiki__footnotes-summary` inside `details.wiki__footnotes-fold`), with the number of notes beside it (`.wiki__footnotes-count`), so that the references and the way to the next chapter stay near the end of the text.
Each note still shows beside its marker.
A link to a note (`#fn-<n>`) opens the list first, and the list opens for printing; the script for both is at the foot of `timeline-page.html`.
The heading keeps `id="notes"`, so the table of contents still leads to it.
Pages with up to 26 footnotes and no flag are unchanged: letters, and an open list.

## Output

```html
<sup class="wiki-cite" id="citeref-sefaria"><a href="#ref-sefaria" class="wiki-cite__link" title="Genesis 2:7">[1]</a></sup>
```

The output is emitted on one line with no surrounding whitespace, because the
marker usually follows punctuation directly; any newline would render as a
visible gap before or inside the marker.

Styled by [`.wiki-cite`](../../content/wiki-shortcodes/) — a small accent-coloured
superscript in `font-family-tech`, no chip or border, underlined only on hover.

### Back-links in the reference list

Each entry in a wiki or timeline reference list starts with its number.
That number links back to the in-text marker (`#citeref-<id>`) **only
when the page body actually contains that marker**. An entry nobody cites
in the text renders the number as plain text
(`.wiki__reference-backlink--uncited`, same styling, no link). Before
2026-12-05 every entry got a link, which left 451 dead `#citeref-` anchors
on 46 English pages. The check lives in `templates/wiki-page.html` and
`templates/timeline-page.html`.

## Related

- [Content → wiki-shortcodes](../../content/wiki-shortcodes/) — `.wiki-cite` styling.
- [`ref`](../ref-reference/) — numbered-only variant.
- [`reference`](../ref-reference/) — supports both key-based and number-based ids.
