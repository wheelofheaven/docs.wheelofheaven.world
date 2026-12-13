+++
title = "cite"
description = "Inline citation marker — a small superscript that anchors to the matching `#ref-<id>` entry in the references list."
template = "page.html"
weight = 30
+++

The `cite` shortcode renders an inline citation marker — a small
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
Genesis{{/* cite(id="sefaria", text="[1]", title="Genesis 2:7") */}}.
```

| Param   | Type    | Required | Default       | What                                                  |
|---------|---------|----------|---------------|-------------------------------------------------------|
| `id`    | string  | yes      | —             | Anchors to `#ref-<id>` — must match a reference entry, usually a stable source ID. |
| `text`  | string  | no       | `[<id>]`      | The visible marker label.                              |
| `title` | string  | no       | `"Reference"` | Tooltip text on hover.                                 |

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
- [`ref`](../ref/) — numbered-only variant.
- [`reference`](../reference/) — supports both key-based and number-based ids.
