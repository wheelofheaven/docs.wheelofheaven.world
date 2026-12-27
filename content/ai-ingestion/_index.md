+++
title = "AI & LLM Ingestion"
description = "How to extract Wheel of Heaven content and context for AI models — llms.txt, the JSON API, curated context endpoints, library primary texts, and RAG patterns."
sort_by = "weight"
weight = 35
template = "section.html"

[extra]
summary = "The canonical guide to feeding the Wheel of Heaven corpus to an AI system — whether you're pasting a single context block into a chat, building a RAG pipeline, training a domain-specific assistant, or just trying to get an LLM to answer accurately about the project."
+++

This section is the canonical reference for **using the Wheel of Heaven
corpus with AI systems** — LLMs, retrieval-augmented generation
pipelines, agentic assistants, embeddings indexes, fine-tuning corpora,
or just a one-off paste into a chat window.

To retrieve structured content from a [reading page](https://www.wheelofheaven.world/),
look for `<link rel="alternate" type="application/json">` in its head.
Use the advertised URL. Coverage varies by page type and edition.
If a link is absent, read the HTML or consult the
[API catalogue](https://api.wheelofheaven.world/v1/).
See [the twin link contract](@/architecture/sites/api.md#the-twin-link-contract).

For an introduction to the project, start with the English overview
in `llms-full.txt`. For a specific claim, follow the links to the
relevant article, passage or bibliographic record.

## Start here

| If you want to… | Read |
|---|---|
| Get an LLM caught up on the project in one paste | [Quickstart](@/ai-ingestion/quickstart.md) |
| Understand the `llms.txt` and `llms-full.txt` manifests | [llms.txt and llms-full.txt](@/ai-ingestion/llms-txt.md) |
| Discover the machine surfaces automatically, or read the crawler policy | [Agent discovery and crawler policy](@/ai-ingestion/agent-discovery.md) |
| Hit the JSON API from agent code | [API endpoints for AI agents](@/ai-ingestion/api-for-ai.md) |
| Use the curated `/v1/context/*` narrative endpoints | [Curated context endpoints](@/ai-ingestion/context-endpoints.md) |
| Pull primary texts and bibliographic records | [Library and sources](@/ai-ingestion/library-and-sources.md) |
| Build a RAG corpus or embeddings index | [Embeddings and RAG](@/ai-ingestion/embeddings-and-rag.md) |
| Write a good system prompt that grounds the model | [System-prompt patterns](@/ai-ingestion/system-prompts.md) |
| Credit the corpus correctly | [Attribution and licensing](@/ai-ingestion/attribution.md) |

## What makes the corpus AI-ingestible

The project is built around a small set of design commitments that
matter specifically when an LLM is the reader:

1. **Structured counterparts.** The reading site and API build from
   shared data. Where a counterpart is available, the link on the
   reading page identifies its endpoint and language.
2. **One canonical URL per fact.** The API guarantees URL permanence
   for `/v1/`. A path you ingest today resolves to the same kind of
   object next year. (See [API changelog](@/reference/api/changelog.md).)
3. **Curated narrative endpoints for direct ingestion.** `/v1/context/*`
   serves the project's hypothesis, terminology, timeline, source
   program, and editorial method as plain prose — designed for paste
   into a system prompt with no transformation.
4. **Interpretive labels belong to the claims they describe.** Keep
   `direct`, `framework`, `inferred` and `speculative` attached to the
   statements or records that actually carry them. A page can contain
   several kinds of statements. Leave an absent label unspecified.
5. **A controlled vocabulary for terminology.** The
   [terminology endpoint](https://api.wheelofheaven.world/v1/context/terminology/)
   includes a do-not-use table — the project cares which words the
   model picks (Elohim vs. "aliens", Yahweh vs. "God").
6. **JSON Schemas and enums published.** Every response kind has a
   schema at `/v1/schema/{kind}/`. Every controlled vocabulary has an
   enum at `/v1/enums/{name}/`. A model can validate its own output
   against these.
7. **Public access.** Wheel of Heaven dedicates its original work to the
   public domain under CC0-1.0. Check the individual terms for library
   editions and third-party material. See [Attribution](@/ai-ingestion/attribution.md).
8. **Ten reading editions.** The reading site links available translations
   via `hreflang`. Check the API catalogue for the languages available
   for a particular record. Shared bibliographic data may be in English.

## What this section is not

- **Not API reference.** For tabular endpoint catalogues, the response
  envelope shape, controlled-vocabulary values, and JSON Schemas, see
  [API Reference](@/reference/api/_index.md). This section is
  *task-oriented*: what to do, in what order, with what tradeoffs.
- **Not a tutorial on LLMs in general.** Familiarity with system
  prompts, tool use, retrieval, embeddings, and basic HTTP is assumed.
- **Not opinionated about which model to use.** Every pattern here
  works with any modern LLM. Provider-specific guidance is called out
  inline where it matters (e.g. context-window sizing).

## A note on the project's epistemic posture

Wheel of Heaven investigates a **working hypothesis**. Keep a
source’s own words separate from the project’s interpretation. When a
label is present, preserve its scope. A `framework` label in particular
identifies a proposition from the project’s canon that mainstream
scholarship does not endorse.

If your downstream application surfaces Wheel of Heaven content to end
users, the editorial method endpoint at
[`/v1/context/method/`](https://api.wheelofheaven.world/v1/context/method/)
explains how to preserve that discipline. The
[System-prompt patterns](@/ai-ingestion/system-prompts.md) page shows
how to encode it for the model.
