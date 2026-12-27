+++
title = "www.wheelofheaven.world"
description = "The main public-facing knowledge base — Zola, Meridian theme, ten languages, Cloudflare Pages."
weight = 10
+++

The main public-facing knowledge base website.

## Overview

- **URL:** <https://www.wheelofheaven.world>
- **Generator:** Zola
- **Hosting:** Cloudflare Pages
- **Theme:** [Meridian](@/components/meridian.md)
- **Languages:** 10 (en, de, fr, es, ru, ja, zh, zh-Hant, ko, he — Hebrew renders RTL)

## Content sections

| Section | Path | Template | Notes |
|---------|------|----------|-------|
| Wiki | `/wiki/` | `wiki-page.html` | Encyclopedia of terms, figures, motifs |
| Timeline | `/timeline/` | `timeline-page.html` | Preamble + twelve precessional ages + outro, with a companion chronology page |
| Library | `/library/` | `library-book.html` | Sacred and primary texts with paragraph-level commentary |
| Articles | `/articles/` | `articles-page.html` | Long-form essays and explainers (idea-driven, evergreen) |
| News | `/news/` | `news-page.html` | Newsroom dispatches (event-driven, decays) |
| Sources | `/sources/` | `sources-section.html` | Living bibliography, JSON-driven from `data/sources.json`, with generated detail pages at `/sources/{id}/` |
| Press | `/press/` | `info-page.html` | Press kit — brand assets, palette, contact |

## Configuration

```toml
# config.toml
base_url = "https://www.wheelofheaven.world"
default_language = "en"
theme = "meridian"
compile_sass = true
build_search_index = false
generate_feeds = true

[extra]
cdn_url = "https://assets.wheelofheaven.world"
```

## Build commands

```sh
mise run meridian          # generate a local preview of all editions
mise run preview-meridian  # serve the preview on port 18348
mise run check-meridian    # validate references, links and scripts
mise run build-prod        # generate public/ and check source references
```

## Features

### Search

Each edition loads its own `/search-index/` on demand. See
[Meridian search](@/components/meridian.md) for query and fallback behavior.

### Language home pages

Every `[languages.<code>]` block in `config.toml` needs its own `title` and
`description`. Zola writes `/<code>/index.html` twice, once as the language
root and once as the section `content/<code>/_index.md`, in no fixed order;
without those two keys the home page can be published with an empty title.

### Dark/light mode

System-aware default, manual toggle in navbar, persisted in localStorage.

### Library reader

Paragraph-level navigation, keyboard shortcuts (j/k/n/p), bookmarks and
highlights, reading progress tracking, font size preferences.

### Version provenance

Library book pages surface a provenance panel so readers can inspect the
version/source context that backs the text they are reading.

### Timeline overview

The [Timeline](https://www.wheelofheaven.world/timeline/) pairs each
chapter with a gallery and links to the Observatory and bibliography.
The chapter sidebar links to the matching age in the Observatory.
Numbered notes open from the text or a direct link.

### Wiki references

Wiki citations resolve against stable source IDs from
`data/sources.json`. Unknown IDs fail the build before deploy, so the
rendered reference list and the inline citation markers stay aligned.
The same IDs also drive local source detail pages at `/sources/{id}/`
and localized shells at `/{lang}/sources/{id}/`, with reverse `Cited by`
blocks on every page. The source record itself remains single-sourced;
only the page shell and URL are language-aware.

### PWA support

Offline page, installable, service worker caching.

### SEO/AEO

JSON-LD schemas per content type, AI-extraction meta tags, speakable
content markup.

## Directory structure

```
www.wheelofheaven.world/
├── config.toml
├── mise.toml
├── content/                 # → data-content submodule
├── data/
│   └── library/             # → data-library submodule
├── themes/
│   ├── meridian/            # active theme, tracked in www
│   └── bifrost/             # previous theme, pinned submodule
├── static/
│   ├── brand/
│   ├── fonts/
│   └── map/
└── public/                  # build output (gitignored)
```

## Submodule management

```sh
# Check out the revisions recorded by the site.
git submodule update --init --recursive
```

## Deployment

Automatic deployment on push to `main`:

1. GitHub push triggers Cloudflare Pages
2. Zola builds the site from the committed templates, bundles and manifests.
3. Output directory: `public/`
4. Deployed to edge network

See [CI & Deploy](@/contributing/dev/ci-deploy.md) for details.
