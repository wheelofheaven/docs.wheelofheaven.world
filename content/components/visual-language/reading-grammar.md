+++
title = "Reading grammar"
description = "The one visual grammar every reading page follows: ink and hairlines, one accent, a mono metadata voice, one pill, serif for citations, and the rainbow in four fixed placements."
template = "page.html"
weight = 5
+++

Articles, wiki entries, timeline chapters, newsroom dispatches and library
book pages share one grammar since 2026-10-25. It lives in
[`sass/pages/_grammar.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/pages/_grammar.scss)
(tokens, mixins and the component rules every reading page has in common)
and one `_<page>-grammar.scss` file per page that places those rules on
that page's layout. The files load last in `main.scss`, so they layer over
the page stylesheets rather than replacing them.

## The rules

| Rule | What it means on the page |
| --- | --- |
| **One accent** | The accent colour appears on inline links and on the "copied" state of a copy button. Nothing else. Rules, markers and controls are ink, muted ink or a hairline. |
| **One metadata voice** | Every label, kicker, byline, attribution and sidebar heading is the `grammar-eyebrow`: iA Writer Quattro, 0.6875rem, letter-spaced caps, muted. Values set in the same face without the caps. Labels carry no colon: templates strip it from the translation string with `\| trim_end_matches(pat=":") \| trim`. |
| **One control** | Every button is the `grammar-pill`: a 999px hairline pill in the mono face. Copy, Read, edit history, agent buttons, share, chapter navigation. |
| **Serif means quotation** | Pulled quotes, library quotes, reference lists and the citation panels set in the citation serif. A quotation is a 2px muted rule on the left, no tint, no radius; its attribution speaks in the metadata voice. |
| **Hairline rows, not cards** | Read Next, see also, sources, related books and chapter navigation are rows separated by subtle hairlines. The index pages keep their cards. |
| **Three radii** | 0 for everything flat, 0.5rem for a panel (code blocks, cite formats, topic tiles), 999px for a pill. |
| **The headline** | Space Grotesk at weight 500, tight tracking, at most 16 characters wide, with the lede large and light beneath it. |

## The rainbow, in four places

The Bifrost rainbow (the pastel 300 band of the navbar and footer) is a
single token, `$grammar-rainbow`, and appears exactly four times on a page:

1. **A dash under the headline** (`grammar-rainbow-dash`, 5rem by 4px), between title and lede.
2. **Its twin above the end matter**, placed by the shared `content + *::before` rule so the body is bookended.
3. **The current chapter in the contents rail**, a vertical slice on the active entry, driven by `toc-scroll-spy.js`.
4. **The reading progress bar**, edge to edge across the top.

Behind the header a prism wash (`grammar-prism`) carries the same hues as
atmosphere: three radial tints, the 400 shades on dark paper and the 300s
on light, running edge to edge past the page gutters.

## The contents rail

Article, wiki, timeline and library pages mark the chapter being read.
`toc-scroll-spy.js` takes a table of page roots and uses a reading line
(the last linked heading 120px below the top of the viewport) rather than
intersection callbacks, so short chapters and clicked entries resolve the
same way as long ones, and the last chapter stays marked once the page is
scrolled out. The library reader marks its own list.

## Pages on the grammar

| Page | File | Notes |
| --- | --- | --- |
| Articles | `_article-grammar.scss` | Reading column with the contents rail on the right. |
| Wiki entries | `_wiki-grammar.scss` | Sidebar: portrait, infobox, names, metadata, then the contents list, then share and agent controls. |
| Timeline chapters | `_timeline-grammar.scss` | Same sidebar order; the age badge becomes a mono line under the headline. |
| Newsroom dispatches | `_dispatch-grammar.scss` | Single column; canon links and sources as rows. |
| Library book pages | `_library-grammar.scss` | Page chrome only; the reader is untouched. Links in the page's own prose (the intro, the "About this translation" block and the dataset line) take the accent with a 1px underline; `text-decoration-line` keeps the dotted underline of glossary terms. |
| Wiki index | `_wiki-index-grammar.scss` | Header and controls only; the cards keep their design. |
| About, info pages, FAQ, Press Kit | `_meta-grammar.scss` | One centred column; the Press Kit lives inside the info page and takes its header. The FAQ adds a question search, an open/close-all button and open-on-link (`static/js/faq.js`); without JavaScript it is a plain list of disclosures. |
| Sources index and records | `_sources-grammar.scss` | Rows with an eyebrow for the kind; records with a hairline sidebar. |
| Author, contributors, contributor pages | `_people-grammar.scss` | Round portrait, role eyebrow, "At a glance" as mono rows; the contributors grid becomes rows. |
| Articles and Newsroom indexes | `_feeds-grammar.scss` | Index header and hairline rail; feed kickers lose the accent, the claim pill becomes the outline badge with a dot. The lead cover card keeps its design. |
| Tradition hubs and the generic section index | `_hubs-grammar.scss` | Hubs read like source records (kicker, headline, lede, dash, hairline sidebar, motifs as a comma list). `templates/section.html` lists its pages as hairline rows. |
| Dataset pages | `_dataset-grammar.scss` | Figures as a mono strip, downloads as rows with a format pill, BibTeX in the code face. Scoped to the article, so the `/datasets/` index is untouched. |

The [Equinox Observatory](../equinox-observatory/) uses the reading
grammar for its header, explanations and controls. Both drawings span the viewport
and follow the page palette when the reader changes themes.

The home page, the timeline landing, the map,
gallery, listen and `/read/` pages, Contact and the Datasets index are not
on the grammar: they are cinematic or app surfaces, and their heroes stay
as designed. On the index pages that are on it (wiki, library, Articles,
Newsroom) the grammar takes the header and controls; the cards keep their
production design.

### Where the contents list sits

On wiki entries and timeline chapters an inline script in the page
template places the contents list: inline after the summary on phones,
and on desktop below the metadata block in the sidebar, above the share
and agent controls. Library books do the same since 2026-12: on phones
an inline script in `library-book.html` moves the chapter list under the
lede, where `toc-compact.js` folds it to one "Contents · N" row. The template markup matches that desktop order. The
scroll-spy scrolls the sidebar, the list's real scroll container, so the
current chapter stays in view.

## Fonts

The grammar introduced one face: **iA Writer Mono S**, the strictly
monospaced sibling of the Quattro the theme already used for its tech voice.
It is `$font-family-code` and sets text that is code proper, today the
BibTeX citation panel. See [Typography](@/components/tokens/typography.md).

## Adding a page to the grammar

1. Add the page root to `$grammar-pages` and its reading column to `$grammar-content` in `_grammar.scss`.
2. Create `_<page>-grammar.scss`: `@include grammar.grammar-prism` on the root, the header sequence (`grammar-headline` for the title, `grammar-index-header` for a header with the dash at its foot), the rail mixins, the end-matter mixins.
3. If the page insets its sections with a margin rather than padding, set `&::before { left: 0 }` on that section so the dash sits on the text edge.
4. Buttons built on `glass-cloud-button` paint their clouds on `::before`/`::after`; set `content: none` on both when turning them into pills.
5. Add the page to the scroll-spy's `PAGES` table if it has a contents list, and rebuild the bundle.

## Text size

The body face has a low x-height: its lowercase letters are 0.46 of the
font size, against about 0.51 for the system faces on phones and
desktops. At the same nominal size it reads roughly a tenth smaller,
which is why the rem base is raised (17px on desktop, 19px on phones,
`base/_reset.scss`) and why the reading columns scale up again from
there.

The wiki, article and meta-page columns take their sizes from
`--grammar-body-size` (default 1.0625rem) and `--grammar-lede-size`
(default 1.375rem). Change a size by setting those variables near the top
of `sass/pages/_grammar.scss`, not by editing each page grammar.

A step down on phones was tried in 2026-11 to shorten long pages and
withdrawn the same week, after the founder reported the face reading
small at the existing sizes. Do not reduce these sizes to save scroll
length; shorten the page instead.

### Large text settings

Readers who raise the browser's text size get the same pages at up to
twice the size, and nothing may run off the side of a phone. Rules that
keep it so (checked at 200% on a 390px screen, 2026-12):

- A pill (`grammar-pill`, the translation badge, the Start chip) stays
  on one line while it fits and wraps inside the column when it does
  not: `max-width: 100%`, no `white-space: nowrap`.
- A single-column grid uses `minmax(0, 1fr)`, not a bare `1fr`, and a
  flexible text column next to a fixed one does the same; a bare `1fr`
  grows to its widest word and pushed the timeline age pages off screen.
- German may hyphenate on phones (`:lang(de)` with `hyphens: auto`,
  words of ten letters or more), so long compounds break at a syllable.
- Byline dates keep `nowrap` so a wrap never strands a separator; the
  translation badge in the byline is exempt.

The timeline overview opens on a video, so its title and eyebrow keep the
landing hero's light colours in both themes; an older override that set
them to the page text colour made them nearly invisible on light.
