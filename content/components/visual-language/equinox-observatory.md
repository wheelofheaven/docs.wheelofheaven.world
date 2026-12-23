+++
title = "The Wheel and the Equinox Observatory"
description = "How the five-view prototype separates a diagram of precession from the twelve ages of the project chronology."
template = "page.html"
weight = 7
+++

The Wheel is the introductory figure on the English route
`/timeline/chronology/`. The page title comes from the content file, so
the heading, breadcrumb, browser tab and search all say Equinox
Observatory. Navigation uses the short name **Observatory**
(`navbarObservatory`, translated in every locale): in the Knowledge menu
under Explore, in the footer under Get started, on the Timeline
introduction and in the centre of the homepage clock. The individual
signs still open their chapters.

On each timeline chapter, the Earth image opens that age in the
Observatory. When the sidebar moves below the article, a shortcut next to
the chapter dates keeps the same destination within reach. Both use the
translated “Browse the Great Year” label. Other locales mark this English
destination with EN.

## Reading the figure

The view switch follows the Four Lenses reader. Choose a view directly
with a tap or use the arrow keys within the radio group. The desktop
headings shorten to Spin, Axis, Sky, Dawn and Ages on phones.

Tap the globe to play or pause. Drag horizontally to scrub. Vertical
scrolling stays available on touch screens. Reset returns the current
clock to its starting point. Use the forward button to
pull back and see the precession cone. The axis, polar chart and sunrise
share one elapsed time. The slider counts years **backwards** from J2000.
The chart marks the March equinox at the ascending intersection of the
celestial equator and ecliptic. The sunrise looks east from the equator.
The nearest figure uses the centre of the plotted stars and carries no
claim about formal constellation boundaries.

This is a schematic illustration with a fixed obliquity of 23.44° and a
rounded [axial period of 25,772 years](https://science.nasa.gov/science-research/earth-science/milankovitch-orbital-cycles-and-their-role-in-earths-climate/).
It omits nutation, variations in obliquity and stellar proper motion.

In Rotation the camera follows part of a meridian’s motion. In Precession
it rises above the orbital plane and follows the changing direction of the
pole. The camera returns to its starting position after each cycle. The
same orientation projects the globe, its lighting, the axis and the sky.
The apparent motion comes from the camera. Star directions stay fixed
on a celestial sphere centred on the viewer. The sliders set the camera
position directly, so reversing the time slider retraces the view.

The last view changes to the project's convention of twelve equal sectors
of 2,160 years. It uses the selected narrative age independently of the
astronomical slider. Select a sign to update the central chapter link and
the stage below. The stage aligns its illustrated ages to constellation
figures and uses reconstructed Earth textures. Keep the model label
visible when reusing it.

## Where the figures appear

The [page frame](../page-frame/) keeps a wiki figure in the reading
column beside the sidebar. On a phone the drawing reaches the edges
and the controls stay with the prose.

| English page | Figure | Observatory link |
| --- | --- | --- |
| `/wiki/precession/` | Precession with a switch to daily rotation | `?view=precession#guide` or `?view=rotation#guide` |
| `/wiki/zodiac/` | Celestial sphere and the equinox crossing | `?view=sky#guide` |
| `/wiki/world-age/` | March sunrise and the background stars | `?view=horizon#guide` |
| `/wiki/great-year/` | Twelve equal ages with chapter links | `?view=ages&age=6#guide` for Leo |

The wiki template chooses the view by English page slug.
`partials/wheel-embed.html` and the full guide share
`partials/wheel-player.html`. The embed starts paused near the viewport.
The original Precession and Great Year diagrams remain under **View the
original diagram** once the interactive version is available. Without
JavaScript the original diagrams stay in the article.

On the English Timeline, **View the sky** opens the orbital player over
the landing page. Its markup lives in a template until the first click,
so the sky catalogue and Earth textures load on demand. Escape and the
exit button pause playback and return focus to the link. The link leads
to the full chronology when dialogs are unavailable.

In full screen and in the Timeline's sky the deck adds **Read this age**,
which follows the selected age, because the chapter text is out of view.

## Controls

The controls are the site's own, not browser defaults.

- **Play** buttons include `partials/play-icons.html`. Set
  `data-play-state` (`play`, `pause` or `replay`) on the button itself and
  the matching icon shows.
- **Time sliders** use the `time-range` mixin in `_wheel.scss`: a hairline
  that fills with ink up to the thumb. `wheel.js` sets `--fill`.
- **The age picker** is a native select styled as the Genesis reader's
  chapter pill. **Full screen** is the solid pill of the Graph page.
- The rule under the controls is a flex row of its own, so it keeps to the
  text edges at every width.
- **Canvas labels** use `--font-family-tech` in both figures. In the sky a
  halo in the page colour lifts names off the lines. Names stay inside the
  frame, and a neighbour that would collide with the active name is left
  out.
- **The sunrise** fades into the page at the top and bottom like the
  other scenes.

## Integration

- Bifrost renders `partials/wheel-guide.html` inside
  `partials/observatory.html` on the full chronology page.
  The guide is specific to the English prototype. Localize its text,
  canvas labels, time formatting and controls before adding a translated route.
- `static/js/chronology.js` shares the catalogue promise and age records with
  `static/js/wheel.js`. Both use the site’s `static/data/zodiac-sky.json`.
  The two globe views combine `stars` and `off_band` into unit directions
  and project them onto the canvas. The charts use only the zodiac band
  in `stars`. Regenerate both sets with `scripts/build_zodiac_sky.py` in
  the website repository.
  The first entry in `data/ages.json` is a prologue, outside the twelve sectors.
- `static/earth-land.bin` is the packed 1024 × 512 public-domain Natural Earth
  land mask from Genesis. Reproduce it with the Genesis script
  `scripts/build_earth_mask.py` and Natural Earth 110m land polygons.
  Lighting and clouds are illustrative. The canvas samples the mask in
  longitude and latitude with an orthographic projection.
- The Observatory uses the [page frame](../page-frame/) for the navbar
  gutters, title and lede, with the timeline breadcrumb in the footer.
  The globe and the sky extend to both edges of the viewport. Keep
  the view switch, player controls, explanations and chapter artwork
  inside `.chronology__frame`. The native age picker works at all widths.
- Both drawings use the page background with the reading page’s mauve,
  cyan and peach wash. The canvas colours come from the `--sky-*` tokens
  in `_chronology.scss`. The age hue uses Bifrost 300 on charcoal and
  900 on white. A theme change redraws both figures even when paused.
- The controls sit directly below each scene, followed by the caption.
  At 60rem and above, a strip of thirteen stops also gives direct access
  to each age and the prologue. The sky clock, selector and fallback list use
  the linked chapters’ `start_year` and `end_year`. Use `data/ages.json`
  for order and artwork. Its historical boundary for Aquarius differs
  from the chapter dates.
- Full screen moves the existing sky and controls into a modal dialog.
  Escape or the exit button returns the same player and restores focus
  to the full-screen button. The Great Year resumes where it paused.
  Offscreen time does not advance the clock.
- `?age=6` opens Leo. The zero-based index follows the order of
  `data/ages.json`. Use `#observatory` to skip to the sky and `#guide`
  to return to the view switch. Without JavaScript the static cone,
  five explanations and chapter list remain available.

## Review checks

Try keyboard stepping, dragging, pausing and resuming, changing the
reduced motion preference during play, switching star lines off, and
following the centre link after changing the age. Test the smallest phone
width and enlarged text. Make sure the diagram and its time control
remain close together. The guide must stop playing offscreen and offer
manual controls with reduced motion enabled.

Open Leo from a chapter, expand the sky, select another age and press
Escape. Check that the heading, dates, chapter link and selection in the
Twelve ages view still agree. Repeat on a phone using the exit button.

Switch themes while paused in the middle of a rotation. Check the axis,
star lines, active zodiac sign and labels against both backgrounds.
On wide screens the landscape should reach both edges without a seam.
