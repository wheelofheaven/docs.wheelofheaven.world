+++
title = "fallback"
description = "Marks English text on a translated page, for screen readers and right-to-left layout."
template = "page.html"
weight = 97
+++

Library descriptions and subtitles are shown in English until a translation
exists. This macro marks such a text as English.

**Source:**
[`macros/fallback.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/fallback.html)

```tera
{%/* import "macros/fallback.html" as fallback */%}

<p{{ fallback::attrs(map=book_data.descriptions, lang=detected_lang) }}>{{ text }}</p>
```

`map` is the table of languages the text comes from. When it has no entry for
`lang`, the macro prints `lang="en" dir="ltr" data-fallback`; otherwise it prints
nothing. On a Hebrew page the text then keeps its punctuation in place and stays
on the right edge.

## Related

- [category](../category/)
- [Translations](@/contributing/content/translations.md)
