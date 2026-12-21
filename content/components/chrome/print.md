+++
title = "Print"
description = "How pages print: always in the light theme, with their title, and without floating controls."
template = "page.html"
weight = 97
+++

A page prints as dark text on white paper, whatever theme the reader uses.

**Source:**
[`static/js/print.js`](https://github.com/wheelofheaven/bifrost/blob/main/static/js/print.js)
· [`sass/components/_print.scss`](https://github.com/wheelofheaven/bifrost/blob/main/sass/components/_print.scss)

- `print.js` sets `data-theme="light"` on `beforeprint` and puts the reader's
  theme back on `afterprint`. Nothing is saved.
  It also opens the FAQ answers and the wiki infobox for the print.
- `_print.scss` hides the menu bar, footer, floating buttons, filters and
  dialogs, and sets the page margin.

A component that only makes sense on screen adds itself to the list in
`_print.scss`. Hide components by class. A bare `header` or `nav` rule in a page
stylesheet applies to the whole site, because every stylesheet ends up in one
file: a map rule for `header` removed the title from every printed page.

## Related

- [Back to top](../back-to-top/)
- [Focus indicators](../focus/)
