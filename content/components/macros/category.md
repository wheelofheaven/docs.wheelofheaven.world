+++
title = "category"
description = "Topic names of wiki entries and articles, in the language of the page."
template = "page.html"
weight = 96
+++

`[extra].category` is a key and stays English in every translation. This macro
prints the name a reader sees.

**Source:**
[`macros/category.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/category.html)

```tera
{%/* import "macros/category.html" as category_name */%}

{{ category_name::name(cat=page.extra.category, lang=detected_lang) }}
```

| Param | What |
|---|---|
| `cat` | The category key, as written in frontmatter. |
| `lang` | Site language. |

The names are in the site's `config.toml`:

```toml
[extra.category_names]
"Cosmology & Framework" = { de = "…", fr = "…" }
```

A category or language without a row prints the key. Add a row for all nine
translated languages when a new category is introduced.

Filters, groups and links keep comparing the key: `wiki-section.html` writes it
to `data-category` and the printed name to `data-category-label`.

## Related

- [Dates and years](../dates-years/)
- [Translations](@/contributing/content/translations.md)
