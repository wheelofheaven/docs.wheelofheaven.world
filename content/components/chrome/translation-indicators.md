+++
title = "Translation indicators"
description = "Two components that signal translation status on non-English pages: the inline translation-badge and the page-top translation-notice banner."
template = "page.html"
weight = 50
+++

Two related Bifrost components surface translation status on non-English
pages. They're documented together because they share the same data
source (`page.extra.translation_status`) and the same status taxonomy.

## `.translation-badge`

Small inline pill rendered next to article titles on non-English pages.

**Source:**
[`themes/bifrost/sass/components/_translation-badge.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/components/_translation-badge.scss)
&middot;
[`templates/macros/translation-badge.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/macros/translation-badge.html)

| Status            | Accent      | Reading                                        |
|-------------------|-------------|------------------------------------------------|
| `metadata-only`   | `$yellow`   | Title + description translated; body is English. |
| `machine`         | `$mauve`    | Body auto-translated, awaiting human pass.     |
| `ai-reviewed`     | `$teal`     | AI-translated, independently reviewed.         |
| `--lagging` (modifier) | dashed border, `$yellow` ring | English changed since, or structural parity < 95. |
| `human`           | `$mint`     | Full human translation.                        |
| `en-only`         | muted       | English fallback — no translation exists yet.  |

```tera
{%/* import "macros/translation-badge.html" as t */%}
{{ t::render(status=page.extra.translation_status) }}
```

## `.translation-notice`

Glassmorphic pill that docks under the navbar at the top of non-English
pages. Designed as a visual companion to the navbar — same pill geometry
and glass treatment.

**Source:**
[`themes/bifrost/sass/components/_translation-notice.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/components/_translation-notice.scss)
&middot;
[`templates/partials/translation-notice.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/partials/translation-notice.html)

Critically, the notice is `position: absolute` (not `fixed`), so it
scrolls with the document — slides up behind the fixed navbar as the
reader scrolls down and re-appears when they return to the top. The
navbar's `:has()` override keeps it fixed regardless.

## Live examples

- **Translation badge** — any non-English wiki entry, e.g.
  [www.wheelofheaven.world/de/wiki/elohim/](https://www.wheelofheaven.world/de/wiki/elohim/)
- **Translation notice** — top of any non-English page, scrolls with the document.

## Related

- [Macros → `translation-badge`](../../macros/translation-badge/) — the macro that renders the badge.
- [Contributing → Translations](../../../contributing/content/translations/) — the editorial side of translation status.

## The notice on phones

The "translation in progress" card (`.notification-card--translation`)
appears on every page of the nine translated languages until dismissed.
Up to 767px it is a strip: the text is clamped to two small lines beside
the "read in English" link and the close button, about 56px tall, where
it used to take about 150px above the navbar.
The full sentence stays in the markup.
When the text would get less than 8rem (large text settings), the actions
move under it instead of squeezing it.
On landing pages the top of the page is a scroll-snap point, so the page
opens with the notice in view instead of snapped to the first section.
The cards are `div`s with their own role (`status`, `alert` or a named
`region`); an `article` may not take those roles.

## Badge label contrast

Each badge carries its review tier's hue on the border and the dot.
On the light theme the label itself reads in `--color-text-muted`: as
text on white the tier hues measured between 2.4:1 and 3.9:1, under the
4.5:1 minimum. The dark theme's lighter shades pass and are unchanged.

## No jump while loading (2026-12-20)

`partials/notification-stack.html` ends with a small inline script on
translated pages. Before the first paint it hides the notice if it was
dismissed, or publishes its real height as `--notification-stack-h`.
`notification-stack.js` takes over once it has loaded. Without the inline
step the page was laid out on an estimate and moved afterwards.
