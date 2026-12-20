+++
title = "dates and years"
description = "Dates and BCE/CE years written the way each site language writes them."
template = "page.html"
weight = 95
+++

Zola's `date` filter only knows English month names, so
`date(format="%b %d, %Y")` prints "Dec 16, 2026" on every translated page.
Use these macros for anything a reader sees. Machine-readable values
(`datetime` attributes, JSON-LD) keep the filter.

**Source:**
[`macros/dates.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/dates.html),
[`macros/years.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/years.html)

## Dates

```tera
{%/* import "macros/dates.html" as dates */%}

{{ dates::day(value=page.date, lang=detected_lang) }}
{{ dates::day(value=page.date, lang=detected_lang, long=true) }}
{{ dates::day(value=page.date, lang=detected_lang, year=false) }}
```

| Param | Default | What |
|---|---|---|
| `value` | required | A date, or a `YYYY-MM-DD` string. |
| `lang` | `"en"` | Site language. |
| `long` | `false` | Full month name in English; no effect elsewhere. |
| `year` | `true` | `false` prints day and month only. |

Output: `Dec 16, 2026`, `16. Dez. 2026`, `16 déc. 2026`, `2026年12月16日`,
`16 בדצמבר 2026`.

## Years

```tera
{%/* import "macros/years.html" as years */%}

{{ years::year(year="-21810", lang=detected_lang) }}
{{ years::span(from=age.start, to=age.end, lang=detected_lang) }}
```

Years are signed strings, with a hyphen or a minus sign. Output:
`8,850–6,690 BCE`, `8.850–6.690 v. Chr.`, `紀元前8,850–6,690年`.

## Import them last

Tera resolves `self::` only for the first macro file a page imports. A page
that imports `macros/library.html` or another file using `self::` must list it
first, or the build fails with "Macro `self::…` not found in template". For
the same reason `years.html` keeps its building blocks in
`macros/year-parts.html` and calls them by name.
