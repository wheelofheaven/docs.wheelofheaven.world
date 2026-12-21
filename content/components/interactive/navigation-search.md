+++
title = "Navigation and search keyboard behavior"
description = "Keyboard behavior for Bifrost navigation menus, language selection, and site search across mobile and desktop viewports."
template = "page.html"
weight = 55
+++

Bifrost keeps the same navigation, language picker, and search surfaces at every input mode.
The mobile breakpoint is 999px, matching the navbar SCSS.

## Navigation

On desktop, Enter opens a dropdown and focuses its first link.
Arrow Down and Arrow Up open it at the first and last link respectively.
Tab follows the links; leaving the final link closes the dropdown and continues to the next navbar control.
Shift+Tab from the first link returns to the trigger.
Escape closes the dropdown and restores trigger focus.
Moving focus elsewhere also closes it.

The dropdown's scrolling container is bounded by the available viewport height below the navbar.
This keeps its final links reachable in short windows and at increased zoom.

On mobile, opening the burger menu focuses its first link.
Tab and Shift+Tab remain within the visible navigation controls while the menu is expanded.
Escape closes it, restores focus to the burger button, and releases the page scroll lock.
Changing to desktop width also clears the mobile scroll lock.
The Knowledge and Community triggers control their inline groups on mobile and the corresponding popovers on desktop.

## Language selection

Both language lists use a single tab stop and the existing listbox/option semantics.
Arrow Up and Arrow Down move between languages; Home and End move to the first and last option.
Enter or Space activates the focused language through the same navigation path as a click.

Opening the mobile language pane focuses its Back button and makes the obscured main menu inert.
Tab reaches the selected language.
Escape first returns to the main menu and restores the language trigger; a second Escape dismisses the burger menu.
The desktop picker focuses an option when opened, closes when focus leaves, and restores the trigger on Escape.

## Site search

The visible Search buttons, the existing `/` shortcut, and Ctrl+/ or Command+/ open the same search interface.
The modifier shortcut also works before the lazy search bundle has loaded.
The dormant navbar input is excluded from normal Tab order.

The search overlay is a named dialog.
Its input keeps the existing navbar position and is associated with the dialog using `aria-owns="site-search-input"`.
While search is open, background controls are inert and Tab cycles through the input, Close button, filters, suggestions, and results.
Arrow Down and Arrow Up navigate suggestions/results and return to the input.
Escape and Close restore the initiating control, the previous scroll position, and the background's interaction state.
The closed dialog is inert throughout its fade-out.

Opening an already-open search does not capture a new scroll position or install another background lock.
Search changes require rebuilding both bundles and advancing the manual cache version in `search-loader.js`.

### Language and matching

Each language has its own data file: `/search-index/` for English and `/<language>/search-index/` for the others.
They are written by `templates/search-index.html` from one stub page per language (`content/search-index.md`, `content/<language>/search-index.md`) and served as JSON through `static/_headers`.
A record holds the address, title, description, headings and the opening of the text; the questions of the FAQ and, in English, the bibliography are added as records of their own.
It also holds the other names of a page: the `alternative_names` of a wiki entry and the catalog code of a book.
They count for less than a title, unless one of them is exactly what was typed ("TBWTT", "Jehovah"); the result then shows that name under its title.
A reader downloads the file of their language, and the English one for the pages without a translation.

Every word of the query must occur in a page.
Where it occurs decides the order: title, heading, description, then text, with rare words counting for more.
If no page has all the words, the ones with most of them are shown.
A word that occurs nowhere on the site is taken as a misspelling of the closest one that does ("utnapishtm" finds Utnapishtim).
Names that are spelled differently from language to language ("Yahve", "Koran", "Henoch") are read as the spelling the site uses; the groups are in `SPELLINGS` in `search.js`.
A result whose best match is a heading links to that heading.
The address of a passage ("Genesis 1:26", "1. Mose 1,26", "創世記 1:26", "TBWTT-2:58") shows the passage itself above the results, and "Ezekiel 1" the chapter.
Book names work in every language of the site.
An edition with a page in the reader's language is preferred; a book without one is linked in English.
Enter opens the first result, and Show more adds the next ones.
Accents are ignored in both the query and the text ("raelism" finds Raëlism), and suggestions show the translated page titles.

`window.wohSearchFor(words)` opens the site search with the words filled in; the 404 page and the empty state of the index pages use it.

## Filtering an index page

The Encyclopedia, the Library and Sources share `static/js/section-filter.js` (`window.wohFilter`).
Every word must occur, and accents are ignored.
While a term is typed, the root has `.is-searching`, which hides the showcases above the list; the count reads "7 / 165".
The term is kept in the address as `?q=`, so Back returns to the same results.
Escape or a `[data-filter-clear]` button clears it; `[data-filter-site]` hands the words to the site search.
Library groups that a filter opened go back to how the reader had them.

## Focus and themes

Use the global [focus indicators](../../chrome/focus/) and `--color-focus` token.
Navbar controls and inline wiki/article links retain a visible outline in both themes.
Do not suppress that outline in component hover/focus rules.
Popover visibility changes immediately when opening so the first keyboard focus is not delayed by an opacity transition.

## Regression checklist

Check the home page, a wiki page with a wide table, and a comparison article at 320px, 390px, 820px, and 1440px widths, in both themes.
Include a short desktop viewport such as 1440 × 600.

1. Open each navbar group with Enter and arrow keys; exercise Tab, Shift+Tab, and Escape.
2. Open the burger, its language pane, and a language option using the keyboard; Escape one level at a time.
3. Resize an open mobile menu to desktop and verify page scrolling is restored.
4. Open search from its button and keyboard shortcut, enter a query, move through results, and close it from both the input and Close button.
5. Confirm focus cannot reach background controls while search is open and returns to the opener afterward.
6. Verify page width stays within the viewport; wide content tables should scroll locally.
7. Check visible keyboard rings on navigation controls and inline prose links in light and dark modes.

## Sources

- [Navbar controller](https://github.com/wheelofheaven/bifrost/blob/main/static/js/navbar.js)
- [Mobile navbar controller](https://github.com/wheelofheaven/bifrost/blob/main/static/js/navbar-mobile-toggle.js)
- [Navbar and language picker template](https://github.com/wheelofheaven/bifrost/blob/main/templates/partials/navbar.html)
- [Search controller](https://github.com/wheelofheaven/bifrost/blob/main/static/js/search.js)
- [Search loader](https://github.com/wheelofheaven/bifrost/blob/main/static/js/search-loader.js)
- [Dropdown layout](https://github.com/wheelofheaven/bifrost/blob/main/sass/layout/_navbar-dropdown.scss)

## Overlay layout (2026-11-07)

Desktop: one result column (section and path on a mono line, title,
two-line snippet) with the section filters as a rail on the right. Phones:
a full-height sheet under the navbar, filters on one swipeable row, the
corner FABs hidden while it is open. Matches take a quiet tinted
highlight. Opening search always brings the navbar (and its field) back
into view, and scroll is locked on the root element — never by pinning
`<body>`, which made iOS Safari stop painting the field after the reader
had scrolled. Styles: `sass/layout/_search-grammar.scss`.

