+++
title = "Study tools"
description = "Per-paragraph bookmark / highlight / note tools inside the Library book reader."
template = "page.html"
weight = 70
+++

`.study-tools` is the bookmark / highlight / note toolset that appears
beside paragraphs inside the Library book reader. Its buttons live in a
floating action pill (`.library-book__para-actions`) at the selected
paragraph's lower edge, without reserving a column of text width.

**Source:**
[`themes/bifrost/sass/components/_study-tools.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/components/_study-tools.scss)

| Class                            | What                                                            |
|----------------------------------|-----------------------------------------------------------------|
| `.study-tools__para-toolbar`     | The horizontal row of small icon buttons for a paragraph.       |
| `.study-tools__btn`              | One button — 1.75rem square, hairline border, tooltip on hover.  |
| `.study-tools__btn--bookmark`    | Bookmark toggle.                                                |
| `.study-tools__btn--highlight`   | Highlight on/off + colour picker.                               |
| `.study-tools__btn--note`        | Note editor trigger.                                            |

Visibility is gated by the parent `.library-book__para-actions` — buttons
appear on paragraph selection (`opacity: 0 → 1`).

The pill is empty in the page as built. `fillParagraphActions()` in
`library-book.html` copies the buttons from `#library-para-actions` the
first time a paragraph is selected, then fires `woh:para-actions` on
`document` with the paragraph as `detail`; `library-study-tools.js` and
`library-connections.js` add their buttons on that event. Any script that
selects a paragraph itself must call `window.fillParagraphActions(para)`
first. Building them for every verse cost Genesis 37,000 elements.

Saved passages stay recognisable without being selected:
`.library-book__paragraph--bookmarked` shows a ribbon beside the verse
number, `--noted` a small sheet. `markParagraphs()` keeps both in step
with storage.

The bookmark icon is outlined when unsaved and filled when bookmarked.
It uses the theme's text colour without a coloured circular background,
including on hover, so its shape remains clear in light and dark themes.
Pointer taps do not leave a focus ring; keyboard focus remains visible.

On phones up to 600px, selection uses a short 1px marker at 35% accent
opacity, with no paragraph background fill. Audio playback keeps its
distinct highlight.

On phones there is no number-and-portrait column beside the text (since
2026-11). The paragraph number sits in the page margin, small and faint,
and the speaker's portrait floats at the start of the speech, so only the
first line is indented; narration and speech share one left edge and the
left margin equals the right. The portrait is sized from the reader's font
size (`--speaker-size`, 1.1 times `--reader-font-size`) with a top offset
(`--speaker-drop`), which keeps it shorter than one line of text at every
reader size. Keep that relation if you change either: a float taller than
a line indents the second line as well. The rules are at the end of
`sass/pages/_library.scss` and cover both single paragraphs and reading
paragraphs (several reference units flowing as one). From 601px up the
number and portrait stay beside the text.
Book pages up to 900px use one layer of horizontal padding, owned by the
article; phones use a 0.625rem inset. The shared `main` padding must not
add another inset around the reader.

## Commentary marker (editorial Notes)

A verse that carries editorial notes (`notes.official` or
`notes.community`) gets a bracketed marker, `.library-book__commentary-link`,
at the end of its translated line. `render_verse` renders it as a real
`<button>` with `aria-label="Open notes for verse N"`, `aria-controls`
pointing at the verse's popover, and `aria-expanded` kept in sync by
`toggleCommentary()` / `closeCommentary()`.

The marker is the primary trigger and works at rest: it is always visible,
and a single click or tap opens the popover without selecting the paragraph
first. Do not gate it on `--selected`, `opacity` or `pointer-events`. The
notes button inside the action pill is a secondary trigger and appears only
on selection.

- **Colour:** `currentColor` mixed to 72%, so it follows the translation
  text on every surface (site light/dark, sepia and dark reader themes) and
  stays above 3:1. It turns `--color-accent-primary` on hover, while open
  (`aria-expanded="true"`), and on keyboard focus.
- **Focus:** a 2px `--color-focus` outline, shown only on `:focus-visible`.
- **Touch:** on `(pointer: coarse)` the padding grows the hit area, and
  negative block margins keep the line height unchanged.
- **Text hygiene:** the brackets are `::before` / `::after` content and the
  icon is an `aria-hidden` SVG. The button therefore adds no text to the
  translation's `textContent`, which copy, cite, in-book search, and
  word-level audio highlighting all read.

Opening a popover also selects its paragraph, for the URL fragment and the
visual anchor. Esc closes the popover first, then deselects the paragraph.

Per-paragraph Notes popovers use `chrome-glass` with `--color-menu-bg`,
including its reduced-transparency and unsupported-blur fallbacks.
The panel and its ancestors must remain transform-free for iOS blur.
On phones the popover fits the paragraph width and scrolls within 70dvh.

On screens below 1000px, opening My Study Notes hides the floating search,
reader-options, and back-to-top controls so they cannot cover Import or
Export.
The panel follows dynamic viewport height and safe-area insets; in short
landscape windows it uses the available height with a smaller top inset.
Its close button has a 44px touch target and its note list scrolls
independently without passing scroll gestures to the book.

## Mobile note editor

Below 1000px, adding or editing a personal note opens a full-screen native
modal dialog, with the paragraph reference and book title at the top.
The passage pane and note field scroll independently.
The footer keeps Save and Delete reachable without scrolling through the
passage or the note.
Published editorial Notes remain separate from these personal notes.

Opening the editor focuses Close rather than summoning the phone keyboard.
The dialog follows `visualViewport` height and offsets when the keyboard
opens and when the phone rotates, with safe-area padding for screen edges.
The background book is inert and its reading position is restored on close.
Keyboard shortcuts for the underlying reader do not run inside the dialog.

Closing with unsaved edits offers Keep editing or Discard changes.
Deleting an existing note also requires an explicit confirmation inside the
editor.
If browser storage fails, the text stays in the editor with an error.
Notes use the existing storage and export format; the desktop inline editor
is preserved.
Editing from My Study Notes returns to that list without jumping the book
to the paragraph first.

## Languages

The scripts are written in English, and the English words are the keys.
`data/reader-labels.json` in the website repository holds the other nine languages; `templates/library-book.html` prints the table of the page's language, and `wohLabel('Save note')` (`library-labels.js`) looks a word up in it.
A word without a translation stays English.
The template uses the same table: `{{ L["Licensing"] | default(value="Licensing") }}`.

## Live examples

- **Library book reader** — open any chapter, e.g.
  [/library/the-book-which-tells-the-truth/](https://www.wheelofheaven.world/library/the-book-which-tells-the-truth/),
  and hover any paragraph.

## Related

- [Reader controls → Continue panel](../reader-controls/) — the panel that surfaces these notes and bookmarks across sessions, from anywhere on the site.
