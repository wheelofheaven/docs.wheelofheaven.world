+++
title = "Architecture Overview"
description = "How the Wheel of Heaven sites, themes, content repos, and build pipeline fit together."
weight = 10
+++

The Wheel of Heaven ecosystem uses a modular architecture with Git submodules
to share content and themes across multiple sites.

## High-level architecture

```mermaid
flowchart TB
    subgraph CF["Cloudflare Pages"]
        www["www<br/>Static Site"]
        api["api<br/>JSON API<br/><i>REST endpoints</i>"]
        assets["assets<br/>CDN<br/><i>images / media</i>"]
    end

    subgraph BUILD["Build layer (Zola)"]
        wwwsrc["www.wheelofheaven.world<br/>+ themes/meridian<br/>+ content<br/>+ data/library"]
        apisrc["api.wheelofheaven.io<br/>+ data/content<br/>+ data/library<br/>+ templates/"]
        imgsrc["data-images<br/>sources / processed /<br/>scripts/"]
    end

    subgraph SUB["Shared submodules"]
        bifrost["<b>bifrost</b><br/>previous theme"]
        content["<b>data-content</b><br/>markdown"]
        library["<b>data-library</b><br/>books JSON"]
    end

    wwwsrc --> www
    apisrc --> api
    imgsrc --> assets

    bifrost -.previous theme.-> wwwsrc
    content --> wwwsrc
    library --> wwwsrc
    content --> apisrc
    library --> apisrc
```

## Data flow

```mermaid
flowchart LR
    author["Author<br/>(markdown)"] --> dc["data-content<br/>(Git repo)"]
    dc --> zola["Zola Build<br/>(static)"]
    zola --> cdn["Cloudflare<br/>(CDN)"]
    dc --> ci["Validation<br/>(CI/CD)"]
```

## Submodule relationships

```mermaid
flowchart LR
    subgraph www["www.wheelofheaven.world"]
        wcontent["content/"]
        wlibrary["data/library/"]
        wtheme["themes/bifrost/"]
    end
    subgraph api["api.wheelofheaven.io"]
        acontent["data/content/"]
        alibrary["data/library/"]
    end

    DC[("data-content")]
    DL[("data-library")]
    BF[("bifrost")]

    DC -.submodule.-> wcontent
    DL -.submodule.-> wlibrary
    BF -.submodule.-> wtheme
    DC -.submodule.-> acontent
    DL -.submodule.-> alibrary
```

## Key design decisions

The shape of the project follows from a small number of upstream
choices. Each section here is one of them, with the rationale that
should hold up as the system grows.

### Content as submodules

**Decision:** all canonical content lives in `data-content` (markdown)
and `data-library` (book JSON), pulled into the consumer repos
(`www`, `api`) as git submodules.

**Why:**

- Single source of truth — a content edit propagates to both surfaces
  by bumping a pointer. No risk of www and api diverging on what
  exists or what it says.
- Independent versioning — content can move forward on its own
  schedule; consumer sites bump pointers when they're ready to
  redeploy with new content.
- Authors edit one repo with one validation pipeline. They never need
  to touch site code to publish.

**Trade-off:** submodules are awkward (forgetting `--recurse-submodules`
is the most common new-contributor stumble). Mitigated by good
[Quickstart](@/getting-started/quickstart.md) docs and CI that catches
missing pointers.

### Theme extraction (Bifrost)

The main site tracks [Meridian](@/components/meridian.md) in
`themes/meridian/` alongside the templates’ data and build scripts.
The previous theme remains a separate submodule at `themes/bifrost/`.
The docs site pins Bifrost independently for its design tokens.

### Split book format

**Decision:** library books are stored as per-chapter JSON in
`data-library`, with stable paragraph refIds like `TBWTT-1:5`.

**Why:**

- Paragraph-level granularity enables deep linking (every paragraph
  is addressable) and stable citations across translations
- Multiple translations live in one source — each paragraph carries
  an `i18n` object keyed by language code
- Per-chapter files keep each load small and let translators work in
  smaller chunks

See [Library Book Format](@/reference/library-book-format.md) for the
full schema.

### Static-first

**Decision:** no server-side processing anywhere. Everything is built
statically at deploy time; Cloudflare Pages serves the build output
from edge caches.

**Why:**

- The whole corpus is essentially read-only at runtime — there's
  nothing to compute per request
- Edge caching makes the site fast globally without a paid CDN tier
- The "API" is just JSON files; same hosting, same cache behavior,
  same uptime as the reading site
- No servers to patch, no application code paths to monitor

**Trade-off:** anything that legitimately needs dynamic behavior
(search, theme toggle, library reader) has to live in client-side JS.
That's been fine so far.

## Component responsibilities

| Component | Responsibility |
|-----------|----------------|
| www | User-facing knowledge base and Meridian theme |
| api | Machine-readable JSON endpoints |
| assets | Image CDN with format optimization |
| bifrost | Previous theme and design tokens for the documentation site |
| core | Research corpus — framework claims, evidence, source notes, decisions ([details](@/architecture/research-core.md)) |
| data-content | Markdown content (1,330+ files) |
| data-library | Book data (catalog + chapters) |
| data-images | Image processing pipeline |

## Build process

1. **Content authored** in `data-content` (Markdown)
2. **Submodules updated** in www/api repos
3. **Zola builds** static HTML/JSON
4. **Cloudflare deploys** on git push
5. **CDN caches** at edge locations

See [Pipelines](@/contributing/dev/pipelines.md) for the full build,
content, and image pipeline details.
