+++
title = "Meridian site theme"
description = "Review Meridian locally. Follow a passage across languages, check navigation and search, and use the shared typography, layout and accessibility patterns."
template = "page.html"
weight = 5
+++

[Wheel of Heaven](https://www.wheelofheaven.world/) uses Meridian for all ten editions. It lives in
`www.wheelofheaven.world/themes/meridian/`. The [Bifrost theme](@/contributing/dev/bifrost-theme.md)
remains a separate submodule. Keep Meridian changes in the site repository.

## Open the preview

From the Meridian checkout of `www.wheelofheaven.world`, follow
[Local Setup](@/contributing/dev/local-setup.md) for the tools and submodules.
Build the preview, then serve it on the loopback interface.

```sh
mise run meridian
mise run preview-meridian
```

Open `http://127.0.0.1:18348/`. All routes below refer to this preview.
For a guided review, leave the server running and open a second terminal
in the same checkout.

```sh
mise run review-meridian
```

Open `http://127.0.0.1:18349/`. Choose a language and follow a link to the
preview. The guide includes deep links into the library, a source sheet,
the footer and a missing page for checking error recovery. Both servers
are local. Run `mise run meridian` again after editing the theme.
If a review includes a **Test results** link, check the timestamp. The
snapshot records the last completed runs selected from
`tools/meridian/reports/`. The site’s `tools/meridian/README.md` describes
how to regenerate it.

Template, Sass and JavaScript paths start at `themes/meridian/`.
Paths under `data/` and `scripts/` start at the site root.

## Follow a passage

Two links lead to different ways of reading Genesis 1:26.

1. In the opening scene on the English home page, **Read Genesis 1:26** opens
   `/library/genesis-woh/lenses/1/?view=verse#v26`. Use
   [Four Lenses](@/contributing/content/genesis-lenses.md) to compare the
   Hebrew, the literal translation and the project's readings.
2. From **Start here**, go to `/start/#verse` and follow **Read** to
   `/library/genesis-woh/#c1p26`. In **Interlinear**, select **Ancient Hebrew**
   to compare the translation with the original. Switch the page language
   to Hebrew. The link keeps the verse anchor at `/he/library/genesis-woh/#c1p26`.

The [passage address](@/reference/passages.md) `GEN-WOH-1:26` identifies
the edition and verse. The reader uses `id="c1p26"` and
`data-ref-id="GEN-WOH-1:26"`. Preserve both when changing the layout.

Below the opening scene, `/#section-7` picks out one Hebrew word and its
transliteration from that same Library record. Follow the links to the
verse in the local edition, the four readings in English and the objection
at `/start/#against`. Keep English destinations marked **EN** in the other
editions.

### Compare two passages

Open `/sheets/the-decision-to-destroy-humankind/` or
`/sheets/the-first-human/`. Each selector chooses a passage. Choosing the
other column’s passage swaps the two. **English** adds the translations
below the readings. **Copy link** records the two Library addresses in
`pair` and the optional translation in `english=1`. Open the link in a new
tab and check both columns. The passage notes and the Library links
should follow their respective texts when the columns swap.

The full sheet remains available at `#full-sheet` with individual links
such as `#p2`. Printing and reading without JavaScript use this complete
edition. The comparison reuses the same text, language tags, writing
directions and manuscript labels. Preserve any partial or low-confidence
label on cuneiform derived from a transliteration.

After changing Library units or source sheets, run
`mise exec -- python3 scripts/build_sheets.py` in the website repository.
Review and commit the resulting `data/sheets/` files. The generator resolves
each passage by address, including tablet columns such as
`ATRA-WOH-I:o.iii.24`. Keep the default pair in
`partials/sheet-compare.html` in sync with the published passages.

A tablet can number its lines from one in each column. Earlier notes
can carry only a manuscript reference such as `APPU-WOH-1.1A.II:12`.
The verse template gives that reference to the line number as its HTML
ID. A saved or exported [note on Appu](https://www.wheelofheaven.world/library/appu-woh/#APPU-WOH-1.1A.II%3A12)
therefore reaches the same column with scripts disabled. Keep
`static/js/book-fragment.js` in both the core and library bundles. The
`from-bifrost` browser test creates sample records using the pinned
theme and checks that the reader can open them.

In `templates/library-book.html`, the book's `text` can supply the original
only when `primaryLang` matches `originalLang`. An English edition of a
Hebrew work can carry an English translation in that field. Keep the original
script, transliteration and reference translation distinct. Preserve each
passage's language, direction, line breaks and gaps in the witness.

`static/js/library-reader.js` aligns original words with their
transliterations. When the counts differ, it keeps both lines intact.
Forcing a word-by-word alignment could hide part of a damaged tablet's
transcription. The interlinear button exposes its state with `aria-pressed`.
Opening verse notes moves focus to the close button. Keep notes and
witnesses in the HTML so readers can consult them without scripts.

Tablet columns sometimes restart their line numbers. A plain verse link
selects the first matching line. A link to a note selects the first
matching line with a note. For example, in Appu, the first column has
line 12 and the second column has the first note on line 12. Opening
`/library/appu-woh/#commentary-c1p12` should bring up the note on
`APPU-WOH-1.1A.II:12`. Another line in the same chapter can use its
manuscript identifier as a suffix to keep the address unique.

## Navigate the site

Press Tab at the top of a page to reveal the skip links. Jump straight to
the main text, contents where available, search or the footer. The panel
stays within the viewport in both text directions. It scrolls at large
text sizes on short screens. Keep its first tab stop on the first link.

- **Header.** Library and Writing are direct links. Writing combines
  articles and dispatches at `/articles/`. Newsroom at `/news/` lists
  dispatches alone. The first link in Explore leads to the A–Z index.
  Explore, About and the language selector use native `details` disclosures.
  A short mouse hover on desktop previews a panel without moving focus.
  Move away or press Escape to dismiss the preview. Click, tap or press
  Enter to toggle a panel. When a reader opens one with the keyboard,
  moving the mouse across another control leaves it open.
- **Layout and motion.** From 87.5rem the section links and tools flank
  the wordmark. On smaller screens the wheel sits at the leading edge.
  The mark turns as the lettering folds away on scroll. Returning to
  the top restores the name. The home link keeps its accessible name
  and size throughout. With reduced motion, the full name stays in
  place wherever it fits. The capsule and icon backgrounds expand on
  hover while the labels and hit areas stay fixed.
- **Bifrost outlines.** Each header button reveals a slice of the same
  band across the viewport. Its colors stay aligned through the gaps,
  even when the reading direction is reversed. The band repeats at the
  scale of the footer lights on wide screens. The current section, open
  menus, hover and keyboard focus bring the full outline into view.
  The current section keeps a bold label when another outline lights up.
  Keyboard focus retains a separate solid ring. Forced colors use system
  borders and underline the current section.
- **Compact menu.** At 74rem and below, the menu button opens the same
  navigation and focuses its first link. Escape closes an open disclosure
  first, then the menu, returning focus to each control in turn. Resizing
  the window or enlarging text can switch layouts. The menu closes when
  the toggle appears or disappears. A resize observer tracks the toggle
  and the notices above the header. The menu, language list and reading
  tools share the space below the visible part of those notices. Test the
  last control in each panel with the translation notice still visible.
- **Phone insets.** The header row uses `--mast-row`. Use `--mast-height`
  for anything that must clear the header. It includes the space for the
  status bar. The browser supplies `--safe-top`, `--safe-side` and
  `--safe-bottom` through the safe area insets. Check the menu and the
  last item in each sheet with the phone upright and on its side.
- **Home page.** Open **Wheel of Heaven in brief** for the illustrated
  introduction. The original nine section addresses still work. The
  opening, reading paths and writing list have their own targets. The
  other addresses, such as `/#section-4`, reveal the corresponding
  passage inside a native disclosure. Edit the layout in
  `templates/partials/front-brief.html`. Keep the translated passages in
  the existing `landingS*` and `landingCoda*` entries. Stills from the
  earlier films only load as the illustrated passages come into view.
- **Footer.** The breadcrumb trail leads back through the current section.
  The footer and its JSON-LD share a single list in
  `templates/partials/page-trail.html`. It includes only one home link,
  which stays in the reader’s edition. A category link reopens the
  filtered index.
  Read, Explore, Reference and Project group the links. The groups start
  open in HTML. With scripts enabled they start collapsed at 48rem and
  below. Language, appearance and Back to top are available here too.

Edit `templates/partials/navbar.html` and `templates/partials/footer.html`
together with `static/js/navbar.js`. Keep the menu breakpoint in sync with
`sass/meridian/_mast.scss` and the footer layout with
`sass/meridian/_endpaper.scss`.

## Publishing and the paperback

The [Publishing page](https://www.wheelofheaven.world/publishing/)
introduces the English paperback and directs bookshops and reviewers to
the project. Find it in the footer of every edition, the English home
page, search and the A–Z index. The other editions mark the link **EN**.
The Library continues to house the source texts.

The [book page](https://www.wheelofheaven.world/publishing/wheel-of-heaven/)
opens a sample spread. Use its arrows, swipe sideways or enlarge it,
then press Escape to return. Readers without scripts can use direct links
to the individual pages and the table of contents.

Try [page 143](https://www.wheelofheaven.world/publishing/wheel-of-heaven/?page=143#companion)
in **Find a page**. The chapter link opens the relevant section of the
Timeline. Genesis 1:26 opens the selected verse in the Library. The
numbered links follow the source notes, whose online numbering can
differ from the printed numbering. At the end of the English chapter,
**Find this chapter in the paperback** returns to its first page.

The two Markdown files under `content/publishing/` hold the book details,
sample captions and descriptions. The site keeps the approved web images
in `static/images/publishing/wheel-of-heaven/`. Keep the printer’s files,
manuscript and production notes out of the website.

The companion uses the December 2026 proof. The chapter list, page finder
and links from the Timeline share `static/data/publishing/wheel-of-heaven.json`.
For a new proof, check the chapter boundaries, section anchors, notes,
references and back matter against the new pagination. Update the sample
pages, proof date and final page number together. Preserve the lookup
for each published edition when another edition changes the pagination.

Run the full Meridian audit to check the page ranges and link destinations.
Then run `publishing` and `publishing-noscript` in the browser checks.
Only add ordering details when the edition is available.

## Link across languages

English uses the root path. The other editions use `de`, `es`, `fr`, `he`,
`ja`, `ko`, `ru`, `zh` and `zh-Hant` prefixes. In `templates/base.html`,
`/he/wiki/elohim/` gives `detected_lang = "he"`, `route = "wiki/elohim"`
and `dir="rtl"`. Use logical spacing and isolate mixed-direction titles
with `<bdi>`.

The language menu uses `data/translations.json` to find other editions of
the page. If one is missing, the menu labels its destination as that
language's home page. For a link to a section with partial coverage, check
the route manifest using `detected_lang not in _routes["datasets"]`.
The helper in `templates/macros/meridian.html` links to English with
an **EN** label and `hreflang="en"` when the local page is missing.

```html
{{ <meridian.link path="read" suffix="#index" text={_ui.directory} lang={detected_lang} /> }}
{{ <meridian.link path="datasets" text={trans(key="navbarDatasets",lang=detected_lang)} lang={detected_lang} english={detected_lang not in _routes["datasets"]} /> }}
```

Use `meridian.prose_links` for published prose and `meridian.local_path`
for the internal destination of a portrait or diagram. They consult the
same route manifest. A German reader following a link to another essay,
a timeline chapter or a speaker’s biography should arrive at its German
edition when one exists. Preserve the addresses in formal citations,
press materials and links to a specific edition.

When the reader tabs to a wiki link or pauses the pointer over it, a
small note gives the term and its definition. The preview lives inside
`main` and takes no focus. Escape dismisses it and leaves the link in
focus. Touch follows the link directly. The first preview requests the
edition’s small JSON file in `static/data/wiki-previews/`. A link to an
English-only definition uses the English file and marks the text as
English. Rebuild these files with `mise run translations` when a title
or definition changes.

### Keep the reader's place

The graph, gallery, Observatory and passage lookup have interfaces in
all ten editions. `static/js/edition-links.js` updates the language links
in the header and footer when readers change their selection. Check a
second language with each of these examples.

| Start on | Switch to | Check |
|---|---|---|
| `/graph/#node=/wiki/elohim/` | German | The same node opens. Follow its link to the German article. |
| `/he/gallery/?show=timeline` | French | The timeline filter stays active. Open an image to reach the publications using it. |
| `/timeline/chronology/?view=ages&age=7` | Hebrew | The selected age stays in view. Arrow keys follow the right-to-left layout. |
| `/ref/GEN-WOH-1:26` | Japanese | The address becomes `/ja/ref/?r=GEN-WOH-1:26`. The original remains in Hebrew. |

An explicit `lang` parameter on a passage concerns the translation being
read. The route prefix sets the interface language. The canonical address
identifies the passage without the optional translation preference.
Keep the reader's stable anchors available for visits without JavaScript.

## Find a title or a passage

**A–Z index** in Explore or the footer opens `/read/#index`. Try finding
*Avesta* under Sources in the German index. The record opens at
`/de/sources/avesta/` with German navigation and English bibliographic
text. In the same index, **Datasets** links to `/datasets/` with an **EN**
label. `templates/partials/directory.html` renders one link per public
entry, preferring the current edition and marking English fallbacks.
Letter links work without JavaScript. Title and section filters narrow
the list and announce the count.

The bibliography uses each record’s `source_id` and explicit public
path. `scripts/build_sources.py` also writes a private section marker
in each `sources/_generated/` directory. Keep `render = false` and
`extra.noindex = true` together on that marker. Zola then groups the
records under a section, and site search lists only the records and
the public Sources page. The footer links to that public page.

The wiki and A–Z share the order computed at build time by
`scripts/meridian_alphabets.mjs`. Use the Node version pinned by mise with
full ICU data. Simplified Chinese groups titles by pinyin initial and
Traditional Chinese by stroke count, using
[Unicode collation boundaries](https://www.unicode.org/reports/tr35/tr35-collation.html).
Korean groups titles by initial consonant. Japanese uses kana rows.
`data/meridian-ja-index.json` supplies readings of title prefixes for
sorting alone. Review those hints when adding Japanese titles. An
unrecognized kanji prefix stays under 漢字. The visible title and address
stay the same.

The bibliography has its own letter links. Each opens the first record
under that initial with scripts disabled. Filtering updates the targets
to the first visible match and hides initials with no results.

**Search** opens with the search button, Ctrl+/ or Command+/.
`static/js/search-loader.js` loads the search code on demand.
`static/js/search.js` combines the local index with English results and
can resolve a passage such as `Genesis 1:26` through the passage API.
An English title can find a local edition. Exact title matches come
before partial matches. Japanese readers can type hiragana to find
katakana. Hebrew searches accept words
with or without vowel points. A translated title with English prose has a
localized **Text in English** cue on the index, search result and entry.
The article body and any English chapter headings use `lang="en" dir="ltr"`
even on a Hebrew page. The **EN** marker identifies a destination where
the entire page opens in English.

On phones, the search panel follows the visible area above the software
keyboard. Only the results scroll. When the keyboard leaves little height
in landscape, the first match sits alongside the section filters. Close
the panel and check that focus and the original scroll position return.
Give native single-choice filters an explicit height of at least 44px.
WebKit can ignore a minimum height on these controls.

Check arrow-key navigation, Enter to open a result and Escape to return
focus. Keep `templates/search-index.html` and `templates/macros/search-index.html`
in sync with new content types.

### Books and recordings

On `/library/`, search precedes the reading suggestions. **Read side by
side** opens a choice of three comparisons. **Selected texts** restores
the featured books. Both sets are links in the HTML. Open
`/library/#library-lenses` to test a direct link into the second group.
On a narrow screen **Filters** reveals the tradition, edition, sort,
recording and view controls. Filtering should leave search in place and
move matching titles above the suggestions. Clearing the query brings
back the selected group.

When `data/library-articles.json` lists a book, **About this work** links
its title to the corresponding wiki entry. The reader uses a local article
when available and marks an English fallback with **EN**.

A book’s header, sidebar and footer carry its active verse into an
equivalent edition. Open `/library/genesis-woh/#c1p26`, press J and
switch to German from the reader sidebar. The destination should end
in `#c1p27`. A note or warning must remain reachable by keyboard.

A visit to a numbered verse can begin while a long volume is still
downloading. `templates/partials/book-start.html` looks for the requested
line in the incoming text. `static/js/library-reader.js` takes over when
the book is available. If a reader scrolls away during the download,
finishing the book must leave them at their chosen position. Test both a
fresh link and a return to a saved position. The title starts the page.
The tradition link in the publication details opens the corresponding
catalogue shelf. The breadcrumb stays in the footer.

Open the note on Genesis 20:2 with
`/library/genesis-woh/#commentary-c20p2`. Follow the link to the
wife-sister type-scene. The English glossary opens in the same edition.
The return link reopens the note at verse 2. A glossary visit leaves
the reader’s saved position and the destination of language links at
the passage. `templates/partials/library-glossary.html` includes the
entries cited by the notes, preferring book-specific definitions.

The HTML contains the complete published text. On screen, the browser
can defer layout for distant chapters and groups of verses. Keep
paragraphs and their attached notes together. In dialogue, only the words
of an offscreen speech can use an estimated height. The template sets
`--speech-length` from the displayed language.

In dialogue books the paragraph number sits in the margin on phones.
The small portraits sit beside the first line. The second line returns
to the same edge as narration. The links stay with the number so the
browser can still find them when it defers the prose. A short float
inside the text reserves room for the first line only. In a quotation
with several addresses, only the first address needs this space.

Check a [single speaker](https://www.wheelofheaven.world/library/the-book-which-tells-the-truth/#c1p40)
and [two speakers](https://www.wheelofheaven.world/library/extraterrestrials-took-me-to-their-planet/#c3p133).
Run `speaker-flow` and `speaker-targets`. Both people must remain separately
selectable at twice the usual type size. Check that a tap still follows
the second link after tabbing back to the preceding speaker.

Groups of three or more portraits overlap slightly. Hover, tap, click
or press Enter on the group to spread the faces apart. Each portrait
then opens its own wiki entry. Escape closes the group and returns
keyboard focus to the control. A tap outside also closes it.
The names and roles in the book’s [People section](https://www.wheelofheaven.world/library/the-book-which-tells-the-truth/#book-people)
stay visible and linked throughout.

The paragraph reserves the full width of the open group on its first
line. Moving the portraits must leave the words in place. Respect reduced
motion and keep the links separate in print and without JavaScript.
Run `portrait-stack` to check both reading directions and keyboard focus.
The `speaker-stack` test adds a temporary example to the browser and checks
that the link still works after returning from print view.

On paper, the book uses
dark ink and keeps the full text, licence and witness credits. Print
layout must leave the reader's selected theme and position intact,
including when the current line differs from the URL. Run the
`book-print`, `print-return` and `print-noscript` checks in the site
repository after changing the reader or print styles. The catalogue’s
print view includes every matching title across pages.

The reader includes the audio script and stylesheet only for an
edition with a recording. Its heading reserves room for Play while
the chapter list loads. The browser checks the published paragraph
addresses first and only extracts the words when playback starts.
The `audio-arrival` test delays the response to check that the title
and selected line stay in place.

With scripting disabled, the Listen page explains how to reach chapter
audio. Open a recording in an available language, then expand the audio
links beneath the title. `templates/partials/chapter-audio.html` uses
the book’s actual chapter numbers and the inventory in
`data/audioplays.json`. With a complete `--assets` inventory, the site
audit checks these Opus links against the published filenames.

## Layout and typography

Start with `sass/meridian/_system.scss`. The `.m-frame` wrapper uses
`--frame`, capped at 84rem. Keep reading columns within the 44rem
`--measure`. Use `--gap` between columns and `--vspace` between sections.
The Sources index in `sass/meridian/_sources.scss` shows how to divide
rows with `--rule` and reserve the rainbow `--accent` for a short rule.

| Role | Token or selector | Default Latin face and size |
|---|---|---|
| Page title | `--type`, `--headline` | Space Grotesk, 2.65–4.7rem |
| Section heading | `--type`, `--subhead` | Space Grotesk, 1.875–3.8rem |
| Body | `--font-family-body` | Firmament Sans, 1.2rem with 1.46 line height |
| Small label | `.m-label`, `--meta` | iA Writer Quattro S, 0.76rem |
| Citation | `--quote` | IBM Plex Serif, sized by context |

Use the script-specific stacks in `sass/base/_typography.scss` and
`--biblical-hebrew` for pointed Hebrew. Pair `--ink` with `--paper` so
dark mode follows the same hierarchy. Put layout-specific styles in the
bundle chosen by `templates/partials/fonts-css.html`. For example,
`sass/indexes.scss` loads the Sources styles.

### Writing and Newsroom

On `/articles/`, **Search the archive** focuses the search field. The
illustration and Library link to paragraph 1:47 belong to *The Reporter
at the Razor’s Edge*. A different lead uses its own text and date.
On `/news/`, use the links to the press kit, contact page or the edition’s
Atom feed. **Library** and **PURSUE** filter dispatches by series and
combine with search, year and sort. Check a saved `/news/?series=library`
link and clear the filters before browsing the full archive.

### Article layouts

Most articles open with text. On a wide screen their side panel keeps
publication details, reading time and sharing above Contents. The
illustrated feature *The Reporter at the Razor’s Edge* makes room for
its photograph and puts Contents and publication details on opposite
sides of the text. On a phone both layouts use the same compact controls.
The breadcrumb stays in the footer. Keep the full introduction and its
links accessible on small screens.

Two essays pair an illustration with a source sheet. In
`/articles/the-flood-was-a-reset-not-a-punishment/` and
`/articles/anunnaki-and-the-elohim/`, follow the short link under the
image. Then visit `#related-content-title`. Check the Hebrew excerpt, its
transliteration, the companion account and the return link into the
essay. The Flood essay has a separate objection anchor for each language.
The interface copy lives in `themes/meridian/data/meridian-discovery.json`.

**More essays** reveals the same four recommendations that appear
directly on other essays. Run `mise run related` after updating the topic
graph or essay corpus. The generator weighs shared topics, references,
keywords and direct links in the original edition, then chooses published
siblings in the reader’s language. Non-essay sections keep their existing
category and section order.

On a phone, long Wiki and Timeline summaries can open with one complete
sentence. Where the first sentence is too long or the boundary is unclear,
**Show the full summary** opens the whole passage. Keep linked introductions
visible. Printing or reading without scripts must expose the full text.

Read halfway down an article, open a different page and come back.
The link in the publication details should take you to the last heading
you read and put keyboard focus there. The progress bar starts at the
right in Hebrew. It uses a transform as the reader scrolls and measures
the available reading distance again when the page changes size.

### Timeline notes

The [Timeline](https://www.wheelofheaven.world/timeline/) links to its
[bibliography](https://www.wheelofheaven.world/timeline/bibliography/).
A chapter with `extra.numbered_notes` or more than 26 notes uses numbers
throughout and folds the list under **Notes**. Both the marker and its
backlink keep the same number. A direct link such as
[the 27th note in Aquarius](https://www.wheelofheaven.world/timeline/age-of-aquarius/#fn-27)
opens the list. On touchscreens the first tap previews the note. Printing
expands all notes and then restores the previous state.

### Motion and fallbacks

Use `var(--accent)` for a horizontal Bifrost rule or a border and
`var(--accent-vertical)` for a chapter marker. A short underline shows
the entire spectrum. The header samples a wider band with a fixed
background. For both, `static/images/meridian/bifrost.svg` in the
Meridian theme carries the footer’s seven pastels. A full pass takes
50 seconds, with a faint reflection moving in the other direction.
Colors move within the stroke. The reading progress bar still changes
length only as the reader scrolls.

Keep the SVG stops in the same order as `--bifrost-stops` in
`sass/meridian/_system.scss`. The page uses static gradients for print,
reduced motion and system colors. The service worker saves the SVG on
installation so a reader can change motion preferences offline.

Keep the home page’s still image and the footer’s prismatic band in the
HTML and CSS. `static/js/meridian-sky.js` waits for the initial page to
load before attempting silent playback. Reduced motion or a connection
that requests less data leaves the picture still until the reader
chooses Play. If playback fails, keyboard focus on the disappearing
button returns to the preceding reading link.

`static/js/footer-aurora.js` waits until the band approaches the viewport
before requesting a graphics context. The animation stops when the
band leaves the screen or the tab is hidden. Check that switching to
reduced motion or forced colors also works after the page has loaded.

The Observatory reuses the last shaded globe while the Earth is still.
Changing time, light, orientation, resolution or the land mask updates
the image. `static/js/wheel.js` creates the relief and clouds on the
first globe view. Opening the other views directly skips this work.
Check the sky at `/timeline/chronology/` and the embedded diagram at
`/wiki/precession/` after changes.

## Indexing and structured data

Site search and the public sitemap serve different audiences.
`templates/partials/seo.html` supplies the title, description, canonical URL
and social preview. `templates/partials/language-alternates.html` uses the
same editions as the menu and points `x-default` to English. In
`templates/partials/schema/`, take a work's language and licence from the
edition. The footer's CC0 notice covers the project's original work.

Under the [indexing policy](@/architecture/indexing.md), English editorial
pages are eligible for indexing. Translated pages receive `noindex,follow`.
Generated source records, explicit exclusions and the error page take
precedence in every language with `noindex,nofollow`. The sitemap omits
excluded pages. If the policy changes, update both `config.toml` and
`templates/sitemap.xml`.

## Feeds and machine-readable editions

**Copy for LLMs** at the foot of a wiki entry, article, dispatch or timeline
chapter requests the public Markdown file on demand. It includes the
metadata and original shortcodes. The request uses the public main branch
of the content repository, so local edits can differ. It omits credentials
and the referrer. The source path in `static/_headers` must match
`templates/partials/reading-maintenance.html`. The adjacent Markdown link
works without scripts and remains available if copying fails.

In each edition the root RSS and Atom feeds select dated publications in
that language before applying the limit. Writing and News each keep their
own section feeds. The legacy `index.xml` route leads to that edition’s
RSS feed. An undated wiki or bibliography section has no feed link.

A page advertises an alternate JSON document only when a matching record
exists. The library route includes `library/books/` and a shared source
record uses its actual bibliography ID. On a change in API coverage,
regenerate `data/meridian-api.json` from a matching API build with
`scripts/build_meridian_api.py`. Supply its output directory to the
crawler using `--api` to check each link against the record and language.
The page retains its inline structured data when a separate record is
unavailable.

The reader’s JSON link and copy button prefer the record in the interface
language. If only an English record is available, both controls share a
visible **EN** marker. The reader checks the response language before
copying. A fallback record does not appear as a translated alternate.
HTML and structured data use the registered language tags for source
lines, including `pi` for Pali, `ae` for Avestan and `la` for Latin. Keep
the corresponding three-letter codes when looking up library data.

Browser tools load on demand from a fingerprinted bundle. After a change
to `static/js/webmcp.js`, run `mise run bundle`. The local browser tests
exercise registration in a test registry. `get_current_page` reports both
the page language and the languages of its text. When the passage changes
in place, its identity, witness and rights update together. `list_sections`
reads the footer links, including destinations that lead to English.
`search_site` uses the same local index as search in the header.

## Check a change

For a graph refresh, provide the matching research checkout at
`../core` or set `WOH_CORE_DIR`. The generator checks the catalogue and
every claim document before it writes. A normal preview uses the
checked-in graph.

After adding a page, translation or slug, run `mise run translations`
to regenerate the route manifest and A–Z entries. Rebuild the preview
and check its rendered links, headings, anchors, search records,
language alternates and JSON-LD from the site root.

```sh
mise run meridian
mise exec -- uv run scripts/audit_meridian.py public-meridian --origin http://127.0.0.1:18348 --strict
```

For a theme migration, keep a separate production build of the previous
site. Run the following comparison from the website repository to check
its working links and manuscript references against the new build.

```sh
mise exec -- uv run tools/meridian/verify_anchors.py /path/to/previous/public public --report
```

Use one `h1` and nest headings in order. Use links for destinations and
buttons for actions. Give icon buttons a localized name and preserve the
44px target of `.m-icon`.

Repeat the passage and index journeys with a keyboard on a narrow screen.
Check skip links, visible focus, zoom, dark mode and reduced motion.
After closing search or a menu with Escape, verify that focus returns to
the control that opened it.

The `phone-viewport` and `reading-summary` journeys in
`tools/meridian/controls.mjs` cover simulated insets, the software
keyboard, opening a long definition and the height of Writing filters.
Repeat the search with the iOS keyboard visible in both orientations.
