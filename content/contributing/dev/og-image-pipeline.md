+++
title = "Open Graph Image Pipeline"
description = "Render and check Meridian's social cards from the website's publication, review them at feed size and sync the JPEGs to the asset repository."
template = "page.html"
weight = 35
+++

A page's share card is the image a reader sees when a link expands in a
conversation or feed. Meridian declares the same image and alternative text
for Open Graph and Twitter. Its generated cards are 1200 × 630 JPEGs.
Publishing carries a separate cover image with the website.

## End-to-end picture

| Repository | Responsibility |
|---|---|
| [Website](https://github.com/wheelofheaven/www.wheelofheaven.world) | Page routes, pinned content and book editions, artwork, typefaces, social metadata and release audit |
| [Card renderer](https://github.com/wheelofheaven/data-images/tree/main/og) | Local page discovery, layout, capture, verification and contact sheet |
| [Assets](https://github.com/wheelofheaven/assets.wheelofheaven.world) | Original Wiki illustrations and the generated JPEGs served under `/images/og/` |

Keep these three checkouts side by side. The generator reads the website's
pinned `content` and `data/library` submodules. Use the same revisions for
the site build. For a general article illustration, see the
[image pipeline](@/contributing/dev/pipelines.md#image-pipeline).

## Inputs

The generator walks the site's Markdown files and reads TOML frontmatter.
Drafts, disabled pages, search data, translation data and Publishing do not
enter the generated set. `--www` and `--assets` accept alternate checkout
paths. Rendering stays offline.

| Input | What appears in the card |
|---|---|
| `title` and `extra.original_title` | Page title and an optional second title |
| `config.toml` | Localized section labels, including Sources |
| `data/meridian.json` and `data/meridian-reading.json` | Homepage question and Writing heading in each language |
| `extra.start_year` and `extra.end_year` | Timeline span in the local era notation |
| `extra.event_date` or `date` | Event or publication date on dispatches and articles |
| `data/meridian-editions.json` and the book's `_meta.json` | Reader title and edition credit, version name or source-language title |
| `extra.image` and `data/meridian-og-names.json` | Local artwork and original-script names for illustrated entries |
| `data/library/genesis-woh/chapter-N.json` | Complete opening verse of the selected chapter, with pointing preserved |

The publication supplies the dates and names. Changing a date in a demo
would leave other editions stale. `manifest.yaml` lists sample paths and can
supply optional custom entries with `section`, `slug` and `title`. A custom
entry cannot replace an existing page during ordinary discovery.
`--no-walk` selects only explicit custom entries. It still needs the site's
design assets when rendering.

The original-script names come from the descriptions and alternative names
of the corresponding Wiki entries. Update the shared name file in the
website when an editor changes a spelling. The generator uses it on the
image and Meridian uses it in `og:image:alt` and `twitter:image:alt`.

## Outputs

### Naming

The public prefix is `https://assets.wheelofheaven.world/images/og/`.
English has an explicit `en/` in the image path even though the English
page URL has no language prefix.

| Page | JPEG path below the prefix |
|---|---|
| `/` | `en/default/index.jpg` |
| `/de/graph/` | `de/section/graph.jpg` |
| `/fr/wiki/` | `fr/wiki/index.jpg` |
| `/he/wiki/abraham/` | `he/wiki/abraham.jpg` |
| `/library/genesis-woh/lenses/` | `en/library/genesis-woh/lenses/index.jpg` |
| `/library/genesis-woh/lenses/1/` | `en/library/genesis-woh/lenses/1.jpg` |
| `/sources/tradition/hebrew/` | `en/sources/tradition/hebrew.jpg` |

For a page, the renderer uses `extra.source_id`, then the declared `slug`,
then the filename stem. A source ID can end in a dash that Zola removes
from the page URL. Generated source and topic records use their public
paths. Preserve the source ID in the JPEG name. When in doubt, check the
actual `og:image` in the rendered document.

### Hash sidecars

Each JPEG has a local `.jpg.hash` file with two SHA-256 values. The first
covers the rendered markup, embedded brand SVGs, selected image bytes, CSS,
fit script, vendored fonts and encoder settings. The second covers the JPEG.
An absent, outdated or damaged image is regenerated on the next run.
`--check` checks the hashes without opening a browser or changing any JPEG.
After a change to the capture implementation, browser or host fonts, use
`--force` to refresh the output.

## Templates

`data-images/og/templates/_base.html.j2` and `_base.css` share a fixed
wordmark area and the Bifrost colour line. The six layouts use the following
visual cues.

| Layout | Treatment |
|---|---|
| Homepage | Localized question over the website's night sky |
| Timeline | Planetary horizon and a line drawing from the age slug. Keep `timeline.html.j2` aligned with Meridian's `macros/zodiac.html` |
| Portrait | The existing Wiki or author illustration beside a paper panel with the name |
| Source | Title and subtitle beside the reading desk. If the title would drop below 66 px, it gets the full width |
| Chapter | Hebrew opening verse and its reference over the landscape |
| Standard | Milky Way, section, title and at most one detail |

The body of a page, claim labels and chapter counts stay in the publication.
The card remains legible when a client displays it at a fraction of the
original size. At 360 px wide, each 40 px on the JPEG occupies 12 px.

The renderer uses Space Grotesk, Firmament Sans, iA Writer Quattro and IBM
Plex Serif from the site's font tree. Miriam Libre and Noto Serif Hebrew
supply the Hebrew text. Hebrew editions mirror the layout. Embedded titles
choose their own text direction. Ensure the host has the necessary system
fonts for East Asian and other scripts outside the vendored font coverage.

## Scripts

### Generate cards

Run these commands in `data-images/og`. The dedicated environment uses
Python 3.11, Jinja2, PyYAML, Pillow and Playwright. Setup installs Chromium.
The renderer tries the installed Chrome channel first. Set
`OG_BROWSER_CHANNEL=chromium` to choose the bundled browser.

```sh
mise run setup
mise run dry-run
mise run samples
mise run test
```

Open `contact-sheet.html` in that directory. It reads the most recent render
selection from `processed/gallery.js`. Check a short and a long title, a
mixed-script page, Hebrew, an East Asian language and both light and dark
backgrounds at feed size. Select any image to see the original JPEG.

Choose a specific page or language with the same virtual environment.

```sh
venv/bin/python scripts/generate_og.py --only wiki/abraham
venv/bin/python scripts/generate_og.py --only he/library/2-john
venv/bin/python scripts/generate_og.py --only library/genesis-woh/lenses/1
venv/bin/python scripts/generate_og.py --lang fr --dry-run -v
```

A selection without a language prefix includes every available edition.
Use `--jobs` to choose one to eight parallel pages. The default is three.
Once the samples look right, render and check the full selection.

```sh
mise run render
mise run check
```

### Sync to the local asset checkout

```sh
venv/bin/python scripts/sync_og_to_cdn.py --no-prune --dry-run
venv/bin/python scripts/sync_og_to_cdn.py --no-prune
venv/bin/python scripts/sync_og_to_cdn.py --no-prune --dry-run
```

The first command shows additions and replacements. The last should report
zero files to copy or update. Files present only in the destination are
retained with `--no-prune`. Review any deletions separately against a
complete render, especially after a partial run or a fresh checkout.
The normal sync excludes local hash files, the gallery, brand assets at
the root of the tree and older PNGs.

## Site consumption

`themes/meridian/templates/partials/seo.html` resolves both social tags.
An explicit `extra.social_image` wins. A page's `extra.image` or
`extra.header_image` can supply a share image. For Wiki and author
illustrations under `images/wiki/`, Meridian selects the generated wide
card and keeps the original image on the page and in the WebPage schema.
Publishing continues to serve `images/publishing/wheel-of-heaven/share.jpg`.

To supply a dedicated share image, pair it with its own description in the
existing `[extra]` table. This example uses the existing cover.

```toml
social_image = "images/publishing/wheel-of-heaven/share.jpg"
social_image_alt = "The Wheel of Heaven paperback by Zara Zinsfuss, with Earth on the cover."
```

The inventory in `data/meridian-og.json` records missing cards by route
and language. A missing page can use the matching section image. A
standalone tool without a card uses that edition's homepage image.

Each language and section also has a version derived from its JPEG names
and contents. The site appends `?v=…` to generated share URLs. Replacing a
German Wiki card refreshes the German Wiki previews while other sections
and languages keep their URLs. The Publishing cover and explicit social
images keep their supplied URLs.

### Check a release

From `www.wheelofheaven.world`, use a complete candidate asset tree.

```sh
python3 scripts/build_meridian_og.py ../assets.wheelofheaven.world
python3 scripts/build_meridian_og.py ../assets.wheelofheaven.world --check
mise run build-prod
mise exec -- uv run scripts/test_audit_meridian.py
mise exec -- uv run scripts/audit_meridian.py public --assets ../assets.wheelofheaven.world --strict
```

The full audit checks media and illustration paths as well as the cards.
For a sparse checkout, provide a complete Git tree JSON to `--assets`,
including the candidate changes. Check the release's homepage, at least
one illustrated page and the longest source titles before publishing.

Rendering and sync affect local files. Deploy the assets first and verify
the new JPEGs are available before releasing the website that links to
them. After deployment, fetch the page and its image and compare the
served file with the reviewed JPEG.

## Guardrails

`fit.js` waits for image decoding and font layout, then measures the title
and detail in the available region. Missing artwork, an unknown age,
overlapping text, an empty symbol or an incomplete wordmark fails the run.
The renderer decodes the captured file and checks the dimensions and ink
across the top and bottom of the logo. This catches partial frames that
a DOM measurement alone can miss.

The site audit checks the card language, the Open Graph and Twitter URL
and alternative text, and the dimensions and MIME type of the standard
cards. A page with a manually supplied image may use a different format.

## Failure modes

### The 2026-05 silent-render incident

A site rename left the content walker looking in the previous checkout.
The command appeared successful because it generated only the sample
manifest. New links could lead to a missing image. The correction in
`data-images@e72a27f` made a missing site or empty walk an error. If a
render has fewer pages than expected, check the website revision, the
content submodule and the dry-run counts by language.

### The 2026-10 stale-symlink incident

Persistent template symlinks still pointed to the renamed checkout. The
browser silently fell back to system typography and omitted the Milky Way.
The original repair was `data-images@0fabdd1`. The renderer now resolves
the actual files in a temporary working directory on each run. Check both
`static/fonts/vendor` and `themes/meridian/static/fonts/vendor` in the
selected website when a typeface is missing.

### A shared link still shows an old image

Copy the full `og:image` URL, including the version, from the deployed page.
Compare the served and local bytes. If the URL still has the old version,
refresh the inventory from the released assets and rebuild the website.
The asset repository's `_headers` specifies `public, max-age=86400,
must-revalidate` for `/images/og/*`. A social platform can retain a separate
cached copy. If the bytes served by the CDN are correct, review the
platform's cached preview before rebuilding the image.

## See also

- [Card renderer reference](https://github.com/wheelofheaven/data-images/blob/main/og/README.md)
- [Static asset site](@/architecture/sites/assets.md)
- [Social broadcast](@/contributing/dev/social-broadcast.md)
- [Typography](@/components/tokens/typography.md)
