# Ninth Acre Flowers

A one-page website for Ninth Acre, a small flower farm on the stony ninth acre of an old pear orchard (est. 2016).

Open `index.html` in a browser to view it. It needs an internet connection for its fonts (Google Fonts) and motion libraries (GSAP 3.12.5 with ScrollTrigger, Lenis 1.1.13), which load from CDNs.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and scripts in one file |
| `flowers/` | The hero's "living bouquet": photo flower heads `FL1.webp` to `FL8.webp` (cut out of their white backgrounds, 640 px) and the watercolor sprigs and leaves (`a*.webp`) |
| `photos/` | Every photo on the site as WebP, named by its code (H1.webp, P1.webp and so on), sized for sharp screens |
| `photos/1x/` | Lighter copies of the same photos for ordinary screens |
| `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | The four-petal flower mark from the logo, for browser tabs and phone home screens |
| `notes/image-list.md` | Where each photo code goes on the site, with minimum sizes |
| `notes/image-prompts.md` | Image-generation prompts for every placeholder photo |

## Photos

Each image box has a code (H1, S1, P1 and so on), and the `IMAGES` map in the page script points each code at its file in `photos/`. A code that is missing from the map shows a labelled colour placeholder instead.

To swap a photo, replace both `photos/CODE.webp` and `photos/1x/CODE.webp`. Screens with a pixel ratio above 1.3 load the full file and the rest load the `1x` copy. Photos load shortly before they scroll into view, are decoded off the main thread, and then fade in over their placeholder. Only H1 (the big photo that grows as you scroll) loads straight away.

The bouquet's flowers are set in the `HEADS` (photo heads, by FL number) and `SPRIGS` (watercolor leaves) arrays in the same script. To swap a head, save a square, transparent WebP of about 640 px as `flowers/FLn.webp`.

## The moving parts

- **Season rope.** The prints hang from wooden pegs on one SVG rope that sags under each of them. Every print swings on a damped spring: it lags behind when the rope slides sideways, gets pushed by the cursor, kicks as it slides into view, and settles. Click or tap a print to turn it over and read the back.
- **Shop books.** Each product is a page in a small catalogue. On a computer the bottom corner peels back toward the cursor, and the book tilts with it. A click (or Enter) turns the page over the details underneath. On touch screens the corner stays slightly lifted as a hint.
- **Sections in and out.** Blocks slide in from different sides as they arrive and drift out again as they leave. The coloured bands grow from a smaller card.
- **Hover and click.** Buttons lean toward the cursor, photos drift inside their frames, and a click sends a few petals off from the cursor.

## Type and layout rules

- Headlines use one typeface and one style (Gloock, upright). Don't mix an italic or a second font into a headline.
- Fonts: Gloock for headlines and quotes, Instrument Sans for text, DM Mono for small labels, Caveat for handwriting (polaroid backs and journal notes).
- Section heads stack: the headline, then one short line under it. Small uppercase labels above a headline are kept to two on the page (Shop and the booking section).
- Corners: buttons, chips and tags are pills; panels are 10px; inputs 8px; photos 4px. Books, journal pages and polaroids keep their own paper corners.
- Ranges use a plain hyphen (Mar-Apr, 2-6 pm). No en or em dashes in the copy.
- Page background (light mode): a soft gradient from white into the lilac-grey `--bg`, with a little bright yellow at the top right. It lives on the fixed `.sky` layer behind the page; the journal band uses a matching gradient.

## Keeping it smooth

The motion is tuned so scrolling stays smooth. When you change it:

- Animate `transform` and `opacity`. Animating width, height, `filter` or `background-position` makes the browser redraw every frame. The grow section still resizes its frame, but the picture inside is a fixed-size layer that is scaled to match.
- Inside animation loops, don't read layout (`getBoundingClientRect`, `scrollWidth`, `scrollY`, `innerHeight`) after writing styles. Measure when the layout changes and reuse the numbers.
- Avoid `mix-blend-mode` and animated filters on large or full-screen elements.
- Looping CSS animations pause while off screen through the `.off` class.
- Don't scale or rotate a large box that has 3D parts or lots of text on every scroll frame: the browser has to redraw it at each new size. Slide it instead, or grow a plain layer behind it (that is how the coloured bands work).
- Don't animate `border-radius` or `clip-path` on large boxes while scrolling; both redraw every frame.
- Keep page-wide backgrounds on a fixed layer (like `.sky`). `background-attachment: fixed` looks the same but repaints the whole screen on every scroll step.

## Publishing

The site is static, so any static host works. On GitHub Pages: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
