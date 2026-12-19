+++
title = "Knowledge graph (/graph/)"
description = "The /graph/ page — every page, topic, core claim and cited source as one canvas graph, distilled from the corpus by scripts/build_graph.py, with a controlled topic vocabulary."
template = "page.html"
weight = 95
+++

`/graph/` draws the whole corpus as one graph: **1,172 nodes and 5,879
links** at launch (2026-11-07) — every English page (wiki, articles,
timeline, news, library, datasets), every topic of the vocabulary, every
core claim record and every cited source. It replaced the second mode of
the map (`/map/?view=graph`, which now redirects here), a 167-node SVG
drawn from the API's page-only content graph.

**Source:**
[`templates/graph.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/graph.html)
· [`static/js/knowledge-graph.js`](https://github.com/wheelofheaven/bifrost/blob/main/static/js/knowledge-graph.js)
· [`sass/pages/_graph.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/pages/_graph.scss)
· www [`scripts/build_graph.py`](https://github.com/wheelofheaven/www.wheelofheaven.world/blob/main/scripts/build_graph.py)
· www [`scripts/layout_graph.mjs`](https://github.com/wheelofheaven/www.wheelofheaven.world/blob/main/scripts/layout_graph.mjs)
· www [`data/graph/topics.toml`](https://github.com/wheelofheaven/www.wheelofheaven.world/blob/main/data/graph/topics.toml)

## The data: `static/graph/graph.json`

`mise run graph` (part of `mise run build`) distils the graph. Since
2026-11-08 it also writes the [topic pages](../topics/) data and stubs.

| Nodes | From |
|---|---|
| page kinds `wiki`, `article`, `timeline`, `news`, `book`, `dataset` | `content/{section}/*.md` (English) |
| `topic` | `data/graph/topics.toml` |
| `claim` | the core repository beside www (`--core ../core`); skipped with a warning if absent |
| `source` | `data/sources.json` — only sources some page cites |

| Link type | Meaning |
|---|---|
| `about` | page → topic, by the topic's `match` terms against the page's title, alternative names, keywords, category, description and summary; library books also by catalog tradition |
| `broader` | topic → broader topic |
| `defines` | the wiki entry that defines a topic |
| `links` / `see_also` | body links (`{% wiki %}`, `{% library %}`, markdown) / curated see-also |
| `cites` | page → source |
| `binds` / `depends_on` | page → core claim (`core_claim_ids`) / claim → claim |
| `quotes` | Raëlian book → scripture book it quotes (`data/canon_citations`) |
| `precedes` | precessional age → next age |

Each run prints a coverage report — topics nothing is filed under, pages
that match no topic — which is the vocabulary's to-do list.

## The topic vocabulary

Defined in `data/graph/topics.toml`: one entry per slug, with `name`,
`kind` (theme, tradition, figure, method, science, future), a one-sentence
`description`, `broader` parents, an optional defining wiki `page`, and
lower-case `match` phrases (whole-word). Add the entry, run `mise run
graph`, read the report. Keep match terms specific: a bare "greek" or
"bible" files hundreds of pages under the wrong hub.

## The layout: `view.json` and `detail.json`

`build_graph.py` ends by running `scripts/layout_graph.mjs` (Node, no
dependencies, about two seconds). It works out every position at build time, so
the browser lays out nothing and the page opens settled, on a phone too. It is
deterministic: an unchanged graph gives an unchanged file.

1. Topics alone, spread by how many pages they share.
2. Pages, claims and sources cited at least twice settle around them.
3. Overlapping dots are pushed apart.
4. Anything with a single link is set around its one neighbour (a tradition
   wears a crown of its books). Sources only one page cites are set around that
   page and start hidden; showing them moves nothing.

| File | What |
|---|---|
| `static/graph/view.json` | The first frame: nodes with position, radius and icon; links as index triples. About 90 KB gzipped. |
| `static/graph/detail.json` | Fetched once the page is idle: descriptions, other names for the search, icon outlines. |

Both carry the same `build` stamp. The page ignores a `detail.json` from another
build and fetches it again. All three files in `static/graph/` are committed,
because the Cloudflare build runs Zola only.

Icons come from `data/icons.json`: a library book carries its tradition's, an
encyclopedia entry its category's, a topic its own (`bindings.topic`; add one
when adding a topic, or it falls back to a tag).

## The renderer

`knowledge-graph.js` only draws, on a canvas, with no libraries. On an upright
canvas the wide layout is turned on its side. Names sit under their dots, or
above or beside them where there is room, and never under a control.

| Gesture | Does |
|---|---|
| Drag, flick, pinch | Move and zoom |
| ⌘/Ctrl + wheel | Zoom (a plain wheel scrolls the page; in full screen any wheel zooms) |
| Click or tap a dot | Card with its neighbours grouped by relation; the view frames the neighbourhood |
| Double-click | Open the page; on empty ground, zoom in |
| Drag a dot (mouse) | Pull it; everything springs back |
| Show | A strip of the kinds' icons that opens into a list: switch a kind off, or rest on one to light it. *Every source* adds the sources only one page cites |
| Search | By title, other name or author, ignoring diacritics; arrow keys and Enter |
| `+` `-` `0` | Zoom and whole graph, while the figure has focus or is full screen |
| Escape | Close the card, then leave full screen |

`#node=<id>` deep-links to a dot. Each selection is a step in the browser
history. *Export* saves the graph as filtered and selected, as PNG or SVG, or
the data as JSON.

The controls sit on a busy canvas, so they bring their own surface, edge and
shadow (`--kg-raised`, `--kg-panel`, `--kg-line`, `--kg-shadow`): the site's
`--color-border` is nearly invisible in the dark theme. Each group has at most
one filled button. A kind's icon is its site section's, named by `section` in
`data/graph/ontology.toml`. Colours are CSS tokens (`--kg-<kind>`) per theme on
`.graph-page`. The site's corner FABs are hidden on this page.

## Distribution

Downloadable from the page (`wheel-of-heaven-graph.json`, CORS open), and
on Hugging Face as
[`wheelofheaven/knowledge-graph`](https://huggingface.co/datasets/wheelofheaven/knowledge-graph)
and on Kaggle as
[`zarazinsfuss/wheel-of-heaven-knowledge-graph`](https://www.kaggle.com/datasets/zarazinsfuss/wheel-of-heaven-knowledge-graph)
(graph.json + nodes.jsonl + links.jsonl + topics.json, CC0). Both mirrors
are refreshed by hand after a graph rebuild: regenerate the JSONL files from
`static/graph/graph.json`, copy `data/graph/topics.json`, then `hf upload`
and `kaggle datasets version`. The older page-only `content-graph` dataset
is unchanged.

## Related

- [Narrative map](../narrative-map/) — the poster view of the same corpus.
- [Datasets reference](../../../reference/datasets/)
- [Topic pages (/topics/)](../topics/) — the vocabulary as pages; topic nodes open them.
