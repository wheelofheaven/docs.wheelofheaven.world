+++
title = "Tradition index"
description = "The grouped overview of traditions on /library/: five groups, one compact row per tradition with icon, name and count."
template = "page.html"
weight = 51
+++

`.tradition-index` shows every tradition that has a published book, sorted under the five groups of `catalog.json.groups`.
It replaced the horizontal [category rail](../category-rail/) on /library/ in 2026-12, when the library had 26 traditions with books and most of them were off screen.

**Source:**
[`themes/bifrost/sass/components/_tradition-index.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/components/_tradition-index.scss),
markup in [`templates/library-section.html`](https://github.com/wheelofheaven/bifrost/blob/main/templates/library-section.html)

## Anatomy

| Class | What |
|---|---|
| `.tradition-index__group` | One group: heading beside the list from 1024px, above it on smaller screens |
| `.tradition-index__group-title` | The group name from `catalog.json.groups[].name` |
| `.tradition-index__item` | Button with icon, name and count; at least 2.75rem high |
| `.tradition-group-title` | The same group names as headings in the list of books |

## Behaviour

- A click opens the section of that tradition and closes the others (`data-rail-jump`, `static/js/category-rail.js`).
- The accordion closes siblings only, so the group headings stand beside the tradition sections and do not wrap them.
- A group heading is hidden when the filter leaves none of its traditions.
- A group named like its only tradition (Raëlian Corpus) keeps its heading in the list for screen readers only.
