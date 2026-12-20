+++
title = "Passages and Connections"
description = "The passage link and connections panel in the library reader, and the /ref/ passage page."
template = "page.html"
weight = 25
+++

The components that make the [passage addresses](@/reference/passages.md)
visible. Styles: `sass/components/_passage.scss`. Helpers shared by all of
them: `static/js/passage-refs.js` (`window.WohRefs`).

## Reader: passage link and connections marker

`static/js/library-connections.js` (in `library.bundle.js`) runs on every
library book page. The book's root carries `data-catalog-code`.

- Each unit gets `data-passage-ref` and a **Copy link** action
  (`.library-book__para-link-btn`) beside Share. It copies
  `https://www.wheelofheaven.world/ref/{address}`.
- Units that have connections get a small marker after the translated line
  (`.library-book__connections-link`, a nodes icon and a count).
- The marker opens one shared panel, `aside.passage-connections--panel`.
  It is a sheet on the right on desktop and from the bottom under 640px.
  It lists the connections in groups: Cited in the Messages, Quoted on
  this site, Notes in other books that refer here, This note refers to,
  In source sheets, with Parallels first. A parallel shows its type
  (Shared motif, Retelling, …), "Reviewed {date}" or "Proposed, not yet
  reviewed", its summary, its differences and the other passages. It closes on Escape, on a click outside and
  with its button; its footer links the passage page and copies the link.

Reference layers render in the same reader as extra
`.library-book__para-reference--layer` lines under the reference toggle.
The layer label carries the source, the route and the transcription state
as its title.

## The passage page (`/ref/`)

The page sits on the shared [page frame](../../visual-language/page-frame/):
same left edge, title size and 44rem measure as every text page.

`templates/ref-page.html` with `js/dist/passage.bundle.js`
(`passage-refs.js` + `ref-page.js`). Block `.passage`:

| Element | Use |
|---|---|
| `.passage__translation` | The translation in the chosen language |
| `.passage__langs`, `.passage__lang` | Language pills (`?lang=`) |
| `.passage__witness` | Manuscript rasm, where the unit has one |
| `.passage__original`, `.passage__translit` | Original and transliteration |
| `.passage__reference` | Reference lines, layers included |
| `.passage__actions` | Read in context · Copy link · Copy citation |
| `.passage__section` | Notes and Connections |
| `.passage__pager` | Previous and next unit |

The form `#passage-go` accepts an address or a citation.
