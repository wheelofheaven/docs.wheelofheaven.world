+++
title = "Source Sheet"
description = "Writing a source sheet: passages from several books set side by side by address, each with a note, ending with what separates them."
weight = 42
+++

A **source sheet** (`/sheets/{slug}/`) sets passages that speak to one theme
from several books of the library side by side. It is a reading aid. It
quotes, places and annotates. It does not argue that the texts share an
origin. That argument, where the project makes it, belongs in an article
or a core claim.

## File

`content/sheets/{slug}.md`:

```toml
+++
title = "The Decision to Destroy Humankind"
description = "150–160 characters: which traditions, which moment."
template = "sheet-page.html"
weight = 10
date = 2026-12-06

[extra]
claim_type = "inferred"
editorial_pass = "2026-05"
passages = [
    { ref = "ATRA-WOH-II:vii.5", note = "*Atrahasis*, Old Babylonian. Enlil resolves on the flood." },
    { ref = "GEN-WOH-6:13", note = "Genesis. The Elohim give their reason to Noah." },
]
differences = """
**Who decides.** …

**Why.** …
"""
+++
One or two paragraphs: what the passages have in common, and why read
them together.
```

- `passages` are [passage addresses](@/reference/passages.md), in reading
  order. `note` is Markdown and optional, but nearly every passage needs
  one. Say what the text is, how old it is, and what happens at this
  point. Describe each text in its own terms.
- `differences` is required in practice. Set out, point by point, what
  separates the texts. Resemblance alone misleads.
- Comparative claims stay hedged (core ADR 0021). Canon passages are
  described as what the Messages report.
- Check every factual statement in a note against the passage in the
  library before publishing. Lacunae stay lacunae.

## Build

```sh
python3 scripts/build_sheets.py                       # data/sheets/{slug}.json
python3 scripts/build_connections.py --core ../core   # lists the sheet beside each passage
```

`build_sheets.py` fails on an address that does not resolve. Commit both
outputs: Cloudflare Pages runs Zola only.
