+++
title = "Gallery"
description = "The image wall at /gallery/: category filter, viewer with previous and next, and addresses that can be shared."
template = "page.html"
weight = 57
+++

`/gallery/` shows every rendering of the project as a wall of square tiles.
The data is `data/gallery.json` (`scripts/build_gallery.py` in www); the template puts all of it into the tiles, and `static/js/gallery.js` reads it from there.

## Filter

The chips are toggle buttons with `aria-pressed`.
The chosen category is kept in the address as `?show=wiki`.

## Viewer

A tile opens the viewer, a named dialog that is moved to the end of `<body>`; everything else is inert while it is open.

| Action | Result |
|---|---|
| Arrow keys, the side buttons, a sideways swipe | Previous or next image of the chosen category, round and round |
| Escape, the close button, a click beside the image, a downward swipe, Back | Closes the viewer |
| Tab | Stays inside the viewer |

Opening an image adds one entry to the history and puts its name in the address (`#age-of-leo-eden`), so an image can be shared and Back returns to the wall, not to the page before it.
Stepping replaces that entry.
On closing, focus goes to the image that was shown last, and the wall scrolls to it if needed.
The neighbours of the shown image are loaded ahead.

The viewer is dark in both themes, so its text and buttons use fixed light colours instead of the theme tokens.
On phones the arrows sit at the bottom, within reach of the thumb.

## Sources

- [Script](https://github.com/wheelofheaven/bifrost/blob/main/static/js/gallery.js)
- [Template](https://github.com/wheelofheaven/bifrost/blob/main/templates/gallery.html)
- [Styles](https://github.com/wheelofheaven/bifrost/blob/main/sass/pages/_gallery.scss)
