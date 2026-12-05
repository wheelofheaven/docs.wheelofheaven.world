+++
title = "Contributing Content"
description = "Writing wiki entries, Articles, Newsroom Dispatches, library entries, and translations for the Wheel of Heaven knowledge base."
sort_by = "weight"
weight = 10
template = "section.html"
+++

Everything you need to write or translate content for the main reading
site lives in this section. Content is markdown in the `data-content`
repository; this section is how to write that markdown.

## Pick the content type that matches what you're writing

The reading site has several distinct content types, each with its own
file location, frontmatter, and editorial conventions. Pick the one
that fits before you start writing — they're not interchangeable.

| Want to add… | Content type | Where it lives |
|---|---|---|
| A definition / reference entry | [Wiki Entry](@/contributing/content/wiki-entry.md) | `data-content/wiki/{slug}.md` |
| A long-form, evergreen argument | [Article](@/contributing/content/article.md) | `data-content/articles/{slug}.md` |
| A short, event-anchored read of current events | [Newsroom Dispatch](@/contributing/content/newsroom-dispatch.md) | `data-content/news/{slug}.md` |
| A book to the Library | [Library Book](@/contributing/content/library-book.md) | `data-library/` (catalog + chapter JSON) |
| A translation of an existing English page into another site language | [Translations (i18n localisation)](@/contributing/content/translations.md) | `data-content/{lang}/{section}/{slug}.md` |
| An original English translation of a religious/mythological source text (Hebrew, Greek, Akkadian, etc.) through the WoH lens | [Source-Text Translation](@/contributing/content/source-text-translation/_index.md) | `data-library/{book-slug}-woh/` (source + chapter JSON + glossary entries) |
| The Reading and Meaning lenses and passage notes of a Genesis chapter for the [Genesis four-lens reader](https://www.wheelofheaven.world/library/genesis-woh/lenses/) | [Genesis Lenses](@/contributing/content/genesis-lenses.md) | `data-library/genesis-woh/lenses/chapter-{N}.json` |

The decision behind *which* texts enter the Library at all — the
20 traditions, the original-language-first rule, the Edition vs
Translation tracks — is documented at the
[Library Acquisition Program](@/contributing/content/library-acquisition.md).

If you're not sure which one to write, the per-type guides each open
with a "when to write this" decision table.

## Required reading regardless of content type

- **[Content Overview](@/contributing/content/overview.md)** —
  directory layout, file-naming conventions, how sections work, how
  translations mirror English.
- **[Grounded Production](@/contributing/content/grounded-production.md)** —
  the derivation contract. New entries ground their load-bearing claims
  in the research core *before* the prose is written, and declare the
  binding when they publish.
- **[Editorial Passes](@/contributing/content/editorial-passes.md)** —
  what the `claim_type` and `editorial_pass` fields mean. Required on
  every new entry.
- **[Frontmatter Reference](@/reference/frontmatter.md)** — every TOML
  field a content file may use, with per-type defaults and worked
  examples.

## The editorial register, briefly

Wheel of Heaven independently investigates the parent-civilization hypothesis.
Raëlism is a major source and the founder's conviction; neither determines research results.
The [independent-inquiry guide](@/contributing/content/independent-inquiry.md) explains the stance adopted in core ADR 0021.
The register remains scholarly and accessible.

- Attribute source reports and keep them distinct from events.
- Identify adopted framework premises as revisable hypotheses.
- Preserve differences between traditions and the strongest alternative explanations.
- State scientific claims in proportion to their evidence.

The full editorial guide is in
[`.claude/rules/content-editing.md`](https://github.com/wheelofheaven/.claude/blob/main/rules/content-editing.md)
in the parent org's docs. Each content-type page below distills the
relevant slice.

## Sourcing floor

New wiki entries and articles require at least six relevant sources, with primary, scholarly, scientific or historical, comparative and critical coverage appropriate to the question.
A Raëlian source is relevant when it supplies a premise or is itself examined; it is not a compulsory citation for every subject.
Newsroom Dispatches retain their existing exemption: primary news sources plus a link to a relevant research topic or claim in the legacy `canon_links` field.
