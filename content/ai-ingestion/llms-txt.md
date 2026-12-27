+++
title = "llms.txt and llms-full.txt"
description = "The two top-level manifests the project publishes for LLM ingestion — what each contains, when to use which, and how they're maintained."
weight = 20
template = "page.html"

[extra]
summary = "Use the short English manifest to find a section or the longer English overview to understand the project’s method. Follow links to individual pages for full texts."
+++

The reading site publishes two curated English introductions using the
[`llms.txt` convention](https://llmstxt.org/). The files have stable URLs.
For individual articles, editions and passages, consult the reading
page or its linked JSON record.

## The two files

| URL | Purpose | Approximate size | When to use |
|---|---|---|---|
| [`/llms.txt`](https://www.wheelofheaven.world/llms.txt) | Navigation | 17 kB | Find a section, language or API endpoint |
| [`/llms-full.txt`](https://www.wheelofheaven.world/llms-full.txt) | Extended overview | 49 kB | Understand the method, timeline and terminology |

Sizes are for the uncompressed UTF-8 files. Token counts depend on the
model. The [API manifest](https://api.wheelofheaven.world/llms.txt)
describes the programmatic interface.

## `llms.txt` — the navigational manifest

The short manifest follows the `llms.txt` spec: a brief project
description, a `>` blockquote summarising what the project is, then
sections of links with one-line annotations.

It contains:

- A one-paragraph statement of the project's working hypothesis.
- An introduction to the project and its scope.
- A guide to the reading sections with short descriptions and live URLs.
- A "Twelve precessional ages" list — each age with its dates and a
  one-line summary.
- A "Key concepts" list — Elohim, precession, Great Year, World Age,
  Raëlism, *The Book Which Tells the Truth*, Genesis, *Hamlet's Mill*,
  Jean Sendy.
- A "How to route queries" block — for which kind of question, hit
  which section.
- A "Languages" block — per-language entry points.
- An "API access" block — discovery URLs for the JSON twin.
- A "Citing this source" block — CC0 + suggested citation format.
- Project information and optional sections.

The file is **handwritten and editorially curated**, not auto-generated.
It is the project's most carefully maintained AI-facing surface. When
the project's framing shifts (new editorial pass, new section, new key
concept), this file is updated as part of the same pass.

### Direct use

For a quick chat assistant:

```text
You are answering questions about the Wheel of Heaven project. The
manifest below is the project's own short description of itself.

<paste of https://www.wheelofheaven.world/llms.txt>
```

For an agent's tool description (e.g. a tool called `query_wheel_of_heaven`):

```text
This tool exposes the Wheel of Heaven project. The project's manifest:

<paste of https://www.wheelofheaven.world/llms.txt>

Use this tool when the user asks about ancient cosmology, the Elohim
hypothesis, the precessional ages, Raëlism, or related comparative
mythology. The tool returns either a URL to follow up on or a short
prose summary.
```

## `llms-full.txt` — the extended overview

The longer file explains the investigation, the editorial method and
the twelve ages in prose. It describes the source families, defines
key concepts and sets the project alongside related interpretations.
It includes common questions, bibliographic information and directions
for programmatic access.

Use this file for orientation. To check a quotation or identify a
witness, retrieve the specific passage and its edition.

### Direct use

```text
You answer questions about the Wheel of Heaven project. Below is the
project’s own overview. Attribute its interpretations to the project.

When you answer a substantive claim, surface the corpus's epistemic
labelling: "direct" (a source says this and the mainstream agrees),
"framework" (the project's canon states this, mainstream scholarship
does not endorse it), "inferred" (scholarship concludes this), or
"speculative" (the project proposes this).

When the document doesn't cover a specific detail, say so and point to
the relevant section URL.

<paste of https://www.wheelofheaven.world/llms-full.txt>
```

## How to keep your ingest fresh

The two files are edited in place. Store the retrieval time and URL
alongside any cached copy. Revalidate the resource itself with an
HTTP conditional request when a validator is available. A change to
the API sitemap need not mean that a manifest changed.

## Multilingual

Both files are in English. There are ten reading editions. Coverage
varies by title. Follow each page’s `hreflang` links to find available
editions and use the API catalogue for localized records under
`/v1/{lang}/`. See [Multilingual](@/reference/api/multilingual.md).

## How the files are generated

`llms.txt` is **handwritten** in
[`www.wheelofheaven.world/static/llms.txt`](https://github.com/wheelofheaven/www.wheelofheaven.world/blob/main/static/llms.txt).
It is treated as editorial content — owned by the editorial pass, not
the build pipeline. When the project's framing shifts or a section is
added/retired, the file is updated by hand in the same PR.

`llms-full.txt` is similarly **handwritten** in
[`www.wheelofheaven.world/static/llms-full.txt`](https://github.com/wheelofheaven/www.wheelofheaven.world/blob/main/static/llms-full.txt).
It is more time-consuming to keep in sync with the live corpus — each
of the twelve age summaries is its own paragraph of editorial work —
but the manual maintenance is what lets the file stay sharp,
opinionated, and stable in style. The trade-off is intentional.

Both files are served from `/static/` by Zola, which means they appear
at the root of `www.wheelofheaven.world`.

## What `llms.txt` deliberately does not contain

- **Per-page bodies.** The manifest is navigational. For full bodies,
  fetch the JSON API.
- **The project's full bibliography.** That lives at
  [`/v1/sources/`](https://api.wheelofheaven.world/v1/sources/). The
  manifest only mentions key reference works.
- **Schema or enum values.** Those are machine surfaces — the manifest
  is for a human-language-trained model. Schemas live at `/v1/schema/`
  and enums at `/v1/enums/`.
