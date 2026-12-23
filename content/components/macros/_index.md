+++
title = "Template components"
description = "Server-side render helpers in Bifrost: Tera components that templates call as `{{ <namespace.name arg={value} /> }}`, with nothing to import."
sort_by = "weight"
weight = 50

[extra]
summary = "Bifrost ships a set of Tera components that templates call to render breadcrumbs, claim badges, dispatch entries, library cards, wiki links, section icons, translation badges, and zodiac glyphs."
+++

Template components live in `themes/bifrost/templates/macros/`. (The folder
kept its name when Zola 0.23 replaced macros with components.) They are
server-side render helpers: Zola runs them at build time, with no client-side
runtime involved. Every component is available everywhere, so nothing is
imported; templates call them by namespace:

```tera
{{ <breadcrumbs.wiki page lang={detected_lang} /> }}
```

- `lang={detected_lang}` passes an expression, `slug="wiki"` a string.
- `page` on its own is short for `page={page}`.
- A component sees only its arguments. A definition can ask for a value from
  the page around it with `@name`: `{% component article.card(page, @config) %}`.
- A default sets the type: use `none` as the default when an argument can be
  either text or a flag.

This layer is where most of the consistency between templates lives:
breadcrumb structure, badge rendering, link wrapping. A change here reaches
every template that calls the component.
