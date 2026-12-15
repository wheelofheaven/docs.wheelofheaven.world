+++
title = "Embeddable Linker"
description = "One script tag that turns passage addresses and Bible citations on any website into links to Wheel of Heaven, with a preview of the passage."
weight = 24
+++

`linker.js` turns passage addresses (`GEN-WOH-1:26`, `TBWTT-2:58`) and Bible
citations (`Genesis 6:2`, `1 Kings 8:27`, `Ps 104:2`) on any page into links
to their Wheel of Heaven [passage pages](@/reference/passages.md). On hover
or keyboard focus it shows a preview with the translation, the original and
links to the passage and to its book.

```html
<script src="https://www.wheelofheaven.world/linker.js" defer></script>
```

## Options

Set as attributes on the script tag.

| Attribute | Default | Effect |
|---|---|---|
| `data-scope` | `body` | Only link inside elements matching this CSS selector |
| `data-citations` | `true` | `false` links passage addresses only |
| `data-preview` | `true` | `false` adds links without previews |
| `data-lang` | the page's `<html lang>` | Preview language, where the passage has it; English otherwise |

To keep a passage of text unlinked, give its element the class
`woh-no-link`. The script never links inside `a`, `button`, `code`, `pre`,
`kbd`, form fields or editable regions. Links get the class `woh-ref` for
styling.

## What it matches

- **Addresses**: any catalog code from `/v1/refs/index.json`, in capitals,
  followed by a locator. An unknown code is left alone, and so is an
  address in a chapter the site does not publish (LWTE 1 and 4).
- **Citations**: a Bible book name or abbreviation from the index's
  `aliases`, starting with a capital or a number, then `chapter:verse`. A
  range (`6:1–4`) links its first verse. The Wheel of Heaven translation is
  preferred where the library has the chapter.

## Behaviour and privacy

The script fetches `/v1/refs/index.json` once and one chapter file per
previewed passage from `api.wheelofheaven.world` (CORS `*`). It sends no
credentials, sets no cookies and stores nothing. The preview lives in a
shadow root, so the host page's CSS does not reach it. It follows the
reader's light or dark preference.

`/linker.js` is cached for one day (`static/_headers`). The source is
bifrost `static/linker.js`, CC0. It is standalone: no bundle and no
dependencies, so it stays one file that embedders can also host themselves
(set `data-api` and `data-site` if they mirror the API).
