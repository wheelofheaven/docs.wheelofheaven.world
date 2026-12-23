+++
title = "Markdown components"
description = "Tera components Bifrost offers to Markdown content, called as `{% <name arg=\"…\"> %}…{% </name> %}` (with a body) or `{{ <name arg=\"…\" /> }}` (without)."
sort_by = "weight"
weight = 60

[extra]
summary = "Bifrost's Markdown components — `wiki`, `library`, `cite`, `definition`, `info`, `figure`, `link`, `ref`, `reference`, `author` — invoked from inside markdown to render canon-internal links, library quotes, citations, and info boxes."
+++

Markdown components live in `themes/bifrost/templates/shortcodes/`. (The folder
kept its name when Zola 0.23 replaced shortcodes with components.) They let
authors call template logic from inside content files. They differ from
[template components](../macros/) in three ways:

1. **Called from Markdown**, not from templates.
2. **Two forms**: with a body, or without one:

   ```markdown
   {% <wiki slug="elohim"> %}Elohim{% </wiki> %}
   {{ <cite id="1" text="[1]" /> }}
   ```

3. **Stable contract**: argument names are part of the content contract.
   Renaming one breaks every Markdown file that uses it.

Text goes in quotes (`slug="elohim"`); numbers and flags go in braces
(`chapter={1}`, `hero={true}`).

## Converting older drafts

Before Zola 0.23 the same calls were written `wiki(slug="elohim")` inside the
braces and closed with `end`. Zola no longer accepts that. A draft in the old
form is converted in place, from the www repository:

```bash
python3 scripts/convert_shortcodes.py content/articles/my-draft.md
```

This layer is what content authors see. Adding a component here is a change to
how content is written, not only to a template, so document its arguments here.
